# Tenant deployment

The deployed entry point is `app_fixed_final:app`. This code assumes the tenant
schema has already been migrated; it does not run schema migrations or create
tenants automatically. It also no longer performs request-time schema changes.

Before deploying, take and verify a restorable backup and test on a restored,
disposable PostgreSQL copy. Verify that every business table mapped in
`app_fixed_final.py`, except `usage_logs`, has a non-null `tenant_id` referencing
`tenants`, and that every existing row belongs to the correct tenant. Usage logs
are scoped through their product's tenant; verify every usage log references an
existing product belonging to the correct tenant. Logs with missing products
cannot be assigned a tenant and are excluded from tenant queries; investigate
them before deployment. Because ownership follows the current product, moving
a product to another tenant would move visibility of its historical logs too;
do not reassign product ownership without a separate data migration. Check
related rows have matching tenant IDs.
Existing rows and tokens are expected to belong to the `whitetap` tenant.

Before deploying the approval workflow, take a verified backup and run
`migrations/tenant_approval.sql` on a restored PostgreSQL copy first, then on
production as a controlled migration. On first run it marks all existing
organizations approved and active; new rows default to pending and inactive.
It preserves statuses on rerun and aborts if only one approval column exists
or existing values are null. It does not delete tenant data.

Before deploying staff management, run `migrations/tenant_user_active.sql` on a
restored PostgreSQL copy, then on production before deploying the application.
It adds an active flag to tenant users, defaulting existing and newly provisioned
accounts to active. Rerunning the migration preserves existing flags; it fails
if an existing flag contains NULL. The older application can continue to run
after the migration, but will not enforce staff disabling, so do not use the new
management features until all application instances have been updated.
Existing tenant sessions will need to sign in again after the update.

Verify database constraints independently: category names, normalized client
names, invoice numbers, quotation numbers and purchase order numbers must be
unique per tenant rather than globally; `tenant_users` must prevent duplicate
case-insensitive email addresses within a tenant. Tenant-aware foreign keys are
required for database-level isolation of related business rows. This code does not change existing
SKU uniqueness or repair existing duplicates. SQLAlchemy model declarations do
not modify constraints in an existing database.

Run `migrations/product_categories_tenant_name.sql` against a verified backup
or staging copy before deploying per-tenant categories, then apply it to
production during a controlled migration. It replaces the known global category
name constraint with `(tenant_id, name)` without deleting category rows. It also
removes the known legacy standalone unique index `ix_product_categories_name`
when that index uniquely covers only `name`. If another single-column global
unique index exists, it aborts and rolls back so
that the index can be inspected. Existing duplicate `(tenant_id, name)` pairs
also make the migration fail without changing the table.

New organizations start with no product categories; administrators create them
when adding or editing products. Existing category records are preserved,
including any previously created defaults. Products without a saved category
are shown as uncategorized rather than classified by SKU.
Staff can export an individual saved category from the inventory page; category
exports include all products in that category, regardless of inventory search.
The old paint and carpet export links redirect to inventory with a notice rather
than classify products by SKU. Uncategorized products remain available in the
full inventory export.

Set `DATABASE_URL` and a new, long, random `SECRET_KEY` in the hosting
environment. Changing the secret signs out existing sessions. HTTPS is required
by the default secure session cookie. For local HTTP development only, set
`SESSION_COOKIE_SECURE=false`. Configure login rate limiting at the reverse
proxy; account lockout, password reset and multi-factor authentication are not
implemented here.

Public organization signup is enabled by default. Set
`PUBLIC_SIGNUP_ENABLED=false` to disable signup while provisioning and
verifying the initial owner, or whenever public registrations should be paused.
The form at `/signup` creates an organization and its first administrator in one
transaction, generates a unique URL slug, and redirects to its login page.
New organizations cannot log in until the owner approves them.
The public landing page displays the signup form only when enabled. Existing
users can enter their organization's slug to reach its login page; organization
names are not publicly listed.
Signup rejects email addresses already used by any tenant, case-insensitively;
other provisioning paths continue to permit the same email in different tenants.
PostgreSQL application signup and the user-provisioning command use the same
transaction advisory lock. External writers must honor that lock or enforce
equivalent database constraints to avoid concurrent duplicate email creation.

Signup does not verify email addresses, implement recovery, CAPTCHA or rate
limits. Configure rate limiting and abuse protection
at the reverse proxy and consider email verification before exposing the signup
form to the public. Signup with an empty user table will prevent the initial-admin
bootstrap from running on subsequent startups; provision the owner first.

Provision accounts using the deployment environment after confirming the
`whitetap` tenant exists:

Alternatively, to bootstrap the first account automatically at startup, set
`INITIAL_ADMIN_PASSWORD` to a strong password of at least 12 characters and
optionally set `INITIAL_ADMIN_EMAIL` (defaults to `admin@whitetap.com`). The
bootstrap runs when importing the Gunicorn application, and only creates a user
when the entire `tenant_users` table is empty. It requires the `whitetap` tenant
to have ID 1 and fails startup if that tenant or the supplied credentials are
invalid. PostgreSQL startup workers coordinate with a transaction advisory lock;
do not provision users concurrently through another process that does not take
the same lock. If the password is absent, startup skips the bootstrap without a
database check. Remove the initial password from the deployment environment
after the account has been created and verified, so it cannot be reused if the
user table is later emptied. Never commit it or put it in a command-line argument.

For further accounts, use:

```shell
flask --app app_fixed_final create-tenant-user --tenant-slug whitetap --role admin
flask --app app_fixed_final create-tenant-user --tenant-slug whitetap --role staff
```

The command prompts for email and password; passwords are hashed with Werkzeug.
Create accounts for each company and staff member. It does not create companies.
Passwords must be at least 12 characters.
Do not pass passwords on the command line.

After signing in, an organization administrator can use **Manage staff &
password** to create separate staff accounts, view the organization sign-in
link, disable staff, reset staff passwords, or change their own password.
Passwords must contain 12 to 1024 characters; share initial or reset passwords
with staff separately over a secure channel. Accounts are not emailed
automatically. Disabling a staff account invalidates its current password and
sessions; re-enabling it requires a new password. A staff password reset or an
admin password change invalidates that user's other sessions on their next
request. Already-running requests cannot be cancelled. Changes take effect only
when all serving instances run the updated application.

### System owner approvals

Configure a unique, strong owner credential using `SUPER_ADMIN_PASSWORD`, or
run `flask --app app_fixed_final generate-super-admin-hash` in a trusted
environment and set its output as `SUPER_ADMIN_PASSWORD_HASH`. Do not commit
either credential. The selected credential is the first nonempty value in this
order: `SUPER_ADMIN_PASSWORD`, `SUPER_ADMIN_PASSWORD_HASH`, then
`INITIAL_ADMIN_PASSWORD`. The fallback grants system-wide access to anyone
who knows the initial tenant admin password; configure a separate owner
credential and remove the bootstrap password after provisioning. The owner
signs in at `/super-admin/owner-login` and manages organizations at
`/super-admin/dashboard` (the older `/super-admin/tenants` link also works).
The dashboard displays the earliest remaining administrator email per tenant,
not a verified owner: the schema does not record an owner separately. If no
administrator exists, it shows "No administrator". `/super-admin/login` remains
available to an organization whose slug is `super-admin`; it is not the owner
login. No email or username is required. Without any configured credential,
owner routes return 503. Changing the selected credential invalidates owner
sessions; sessions also expire after 30 minutes.
Configure strict reverse-proxy rate limiting and access restrictions for the
owner login before exposing it: the application does not implement rate
limiting, MFA, or centralized revocation of signed cookies. Rotate `SECRET_KEY`
to revoke all signed sessions if needed.

Approve activates pending organizations. Locking blocks tenant login, existing
tenant sessions on their next request, and supplier links; unlocking restores
access without deleting data. Unlock cannot bypass pending approval. This check
is application-level and cannot cancel requests already in progress.

Users sign in at `/<tenant_slug>/login`. All staff routes now require an account;
admin routes require the `admin` role. Old unprefixed application routes resolve
only to Whitetap and still require authentication. Existing supplier links
`/po/respond/<token>` continue to resolve only to Whitetap; new links use
`/po/respond/<tenant_slug>/<token>`. Unsafe requests require the CSRF token from
the form or the `X-CSRF-Token` header.

ORM queries and bulk deletes are scoped to the current tenant, while normal
business writes check tenant ownership and references. Raw SQL through the ORM
session is rejected during tenant requests, and bulk inserts and updates are
rejected. These are application-level controls, not PostgreSQL row-level
security: direct connections, SQL executed outside request handling, and future
code bypassing the ORM require their own protection. Use a restricted database
role and review all new code and database access paths.

Product and category routes also use explicit current-tenant predicates, and
tenant responses use `Cache-Control: no-store`. These controls use the tenant ID
already stored on each row; they cannot identify or repair records previously
assigned to the wrong company. Before deploying, inspect ownership on a
restored copy and reconcile any incorrect assignments only after confirming
their rightful owner; do not bulk-reassign records without a verified backup.
Ensure the hosting proxy and any external caches respect `no-store`.

Run `python -m unittest discover -s tests -v` to exercise the isolated SQLite
tests. They do not validate PostgreSQL migrations, actual production constraints,
or real production data.

For PostgreSQL smoke tests, create a disposable local database named `erp_test`,
set `ERP_TEST_DATABASE_URL` to its local PostgreSQL connection URL, and run
`python tests/postgres_smoke.py`. The test creates and removes its own schema;
it requires permission to create schemas and does not inspect the live database.

Usage-log `created_at` must be a native PostgreSQL timestamp without time zone;
verify the live schema before deployment. Dashboard and filtered usage reports
compare timestamps using inclusive start and exclusive end bounds without date
casts. Dates are based on the application server's local calendar day; usage-log
timestamps are stored as naive datetimes with a UTC default, so server time zone
configuration must be consistent with the intended reporting day. Filtered
reports exclude entries from tomorrow onward; all-time reports remain unbounded.
Added-products periods use a rolling interval ending at the current UTC time,
excluding future timestamps.

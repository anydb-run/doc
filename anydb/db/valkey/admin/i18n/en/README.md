# AnyDB Management Command Protocol

The [Valkey server](https://atomgit.com/anydb/anydb/tree/main/db/valkey/server) and the [Rust management API](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) share command names and usage keys. The platform executes management commands in logical database 0 at the system entry point. Application ports cannot obtain administrative privileges by switching databases.

## Organization

- `ANYDB.ORG.ENSURE <source> <binding>` idempotently creates an organization and returns the organization ID assigned by the engine.
- `ANYDB.ORG.GET <source> <binding>` queries the binding and returns an empty value if no binding exists. While the organization is deactivated, it still returns the original organization ID. The query does not create or restore an organization.
- `ANYDB.ORG.STOP <source> <binding>` deactivates the entire organization. A returned organization ID indicates that the state change has been submitted; existing connections are handled by each node after it receives the notification.
- `ANYDB.ORG.RESUME <source> <binding>` restores access to the organization. Roles, grants, and usage remain unchanged.
- When granting permissions by command, grant `ANYDB.ORG.STOP` and `ANYDB.ORG.RESUME` separately.

## Database

- `ANYDB.DB.CREATE <source> <binding> <space> <ticket> pg|valkey <display_name> <verifier>` creates a database and its default user. The space ID may be 0; all other IDs must be positive integers. PostgreSQL uses a SCRAM-SHA-256 verifier, while Valkey uses the lowercase hexadecimal representation of the password's SHA-256 hash.
- `ANYDB.DB.GET <source> <binding> <space> <ticket>` reads a historical provisioning receipt. An unknown binding returns `NOORG`, a missing ticket returns an empty value, an unpublished receipt returns `TRYAGAIN`, and a deactivated organization or disabled engine returns `NOPERM`. The query is read-only: it does not create or restore an organization, resend login credentials, or restore revoked login credentials. To resume provisioning, retry creation with the original parameters.
- A successful receipt contains, in order, the source ID, binding ID, space ID, ticket ID, organization ID, database ID, user ID, role ID, engine, display name, organization routing name, and login name. All IDs are transmitted as decimal strings.

## Usage

- `ANYDB.USAGE.DB <year_month> <engine> <database_id>` and `ANYDB.USAGE.USER <year_month> <engine> <database_id> <user_id>` resolve the organization using a read-only login at the usage entry point, then perform the standard hash read permission check.
- `usage_key(81, 202612, None)` returns `usage:81:202612`; when `Some(7)` is specified, `:user:7` is appended. The month is calculated in UTC.

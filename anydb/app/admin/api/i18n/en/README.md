# AnyDB Organization Management Interface

Reuse the password connection from [hivk](https://docs.rs/hivk/). The platform manages organizations, database provisioning, and grouping. Organizations query valid groups, per-database usage, and charges via independent read-only credentials. Organization administrators can independently provision databases and manage users and database access within their organization.

## Create a database

Assign a source number during deployment. Each binding number within a source corresponds to one business organization. First call `ensure_org` to obtain the engine organization number, then verify this number when saving subsequent receipts. Do not use the internal organization number directly for grouping or billing queries.

The following example provisions a database on the system port, connects to the business port with a dedicated login, and selects logical database 7. Set `SYS_PASSWORD` and `DB_PASSWORD` before running.

```rust
use std::env;

use anydb_admin::{
  DbRequest, DirectoryExt, connect,
  error::{Error, Result},
  valkey_verifier,
};
use hivk::Conf;

#[hio::main]
async fn main() -> Result<()> {
  let sys_password = env::var("SYS_PASSWORD").map_err(|_| Error::Credential)?;
  let password = env::var("DB_PASSWORD").map_err(|_| Error::Credential)?;
  let mut sys = Conf::new();
  sys.addr("127.0.0.1", 6380);
  let client = connect(sys, "default", sys_password.as_bytes()).await?;
  let org = client.ensure_org(17, 42).await?;
  let request = DbRequest {
    source: 17,
    namespace: 0,
    binding: 42,
    ticket: 8,
    engine: "valkey",
    name: "orders",
  };
  let verifier = valkey_verifier(password.as_bytes())?;
  let receipt = client.create_db(request, verifier.as_bytes()).await?;
  if receipt.org != org {
    return Err(Error::Order);
  }
  let mut business = Conf::new();
  business.addr("127.0.0.1", 6379);
  let db = receipt
    .connect_valkey(business, password.as_bytes())
    .await?;
  db.select_db(7).await?;
  Ok(())
}
```

Display names are unique within the same organization, namespace, and engine. Space 0 is the default. Different projects or users can be assigned different spaces to create databases with the same name. Space numbers do not grant data permissions.

- Use a new ticket number for each new creation. After a disconnection, retry with the original parameters and verification string; the server returns the same database. Use `get_org(17, 42)` to query the original organization number and `get_db(17, 42, 0, 8)` to query published activation records. A receipt only proves activation has occurred; reverify with the original request before re-delivery. Queries do not create or restore organizations or resend logins.
- PostgreSQL submits the SCRAM verification string. When connecting, use `pg_database()` from the receipt to obtain the physical name, and use `login@org_name` as the username. Other logins with the same name and number do not inherit permissions.
- Do not hand platform credentials to business users. For command parameters, return values, and deployment methods, see the [Management Protocol](https://atomgit.com/anydb/anydb/tree/main/db/valkey/admin).

## Deactivation and restoration

The platform calls `client.stop_org_account(17, 42, &identity).await?` to deactivate the bound organization, which simultaneously freezes the corresponding management account and disconnects old connections. Call `client.resume_org_account(17, 42, &identity).await?` to restore. Deactivation stops access only; it does not terminate the database process or delete data. The username, password, compute group, engine authorization, historical bills, and usage remain unchanged. Before restoration, reverify that the organization is enabled. Only accounts frozen due to organization deactivation are restored; accounts individually revoked or deactivated remain disabled, and no batch unblocking occurs. The frozen state is recorded in the management database's `account:frozen` hash (login name to organization number). The entry is written only when a freeze operation actually disables an enabled account; repeated freezes retain the marker. Restoration enables the account and clears the marker only when the marker matches the current organization number. If the organization number is inconsistent with the deactivation result, `Error::Org` is returned; if a parameter is zero, `Error::Id` is returned. Repeated deactivation, restoration, and retries produce consistent results.

`stop_org` and `resume_org` can still be called when only the directory is updated. Accounts in independently deployed management and usage databases must subsequently be frozen or restored using `freeze_org_account` and `restore_org_account`. The management account lifecycle is as follows: account opening, rotation, revocation, and deletion are all performed based on the persistent organization number and the bound login name. The login name does not generate or resolve the organization number:

```rust
use anydb_admin::{AdminExt, OrgIdentity, error::Result};

async fn manage_account(admin: &hivk::Client) -> Result<()> {
  let identity = OrgIdentity::new(42, "tenant-reader");
  admin.open_org_account(&identity, b"first-password").await?;
  admin.rotate_org_account(&identity, b"second-password").await?;
  admin.revoke_org_account(&identity).await?;
  admin.delete_org_account(&identity).await?;
  Ok(())
}
```

- `open_org_account` installs read-only view permissions and credentials after verifying the organization is enabled, clears old freeze markers, and disconnects existing sessions with the same name. `rotate_org_account` only replaces the credentials of an existing account and terminates old sessions; accounts currently frozen remain frozen with their markers intact. `revoke_org_account` clears credentials, permissions, and freeze markers, and denies reconnections. `delete_org_account` deletes the account record and freeze markers while retaining historical records in `usage`, `bill`, and `payment`.
- When deactivating an organization, first use `stop_org_account` or `stop_org` together with `freeze_org_account` to freeze the account and disconnect old connections. `restore_org_account` and `resume_org_account` re-read the organization status and restore only accounts whose `account:frozen` marker matches the current organization number and whose credentials are retained. Accounts individually disabled via `ACL SETUSER ... off`, as well as revoked or deleted accounts, are not restored. Opening, rotating, or deleting an account does not allow a same-name recreation to inherit old markers. The retained built-in accounts `default`, `policy`, `platform`, `publisher`, and `biller` cannot be overwritten or deleted.
- A successful call indicates the status has been committed. Upon receiving the change notification, the worker terminates old connections. Propagation delays may exist between different nodes. Independently deployed management and usage databases must call the lifecycle methods described above to freeze and disconnect old connections.

## Users and authorization

Organization administrators use `OrgUserExt` to manage users, login role bindings, and database access within their organization. The organization number is taken from the login identity and is not accepted from the client. The example reads only through management views and does not resolve the organization by login name. Before running the example, set `ORG_ADMIN_LOGIN`, `ORG_ADMIN_PASSWORD`, and `ROLE_PASSWORD` to provide the organization administrator's login name, password, and the password for the role to be rotated, respectively.

```rust
use std::{
  env,
  io::{Write, stdout},
};

use anydb_admin::{
  OrgUserExt, connect,
  error::{Error, Result},
  valkey_verifier,
};
use hivk::Conf;

const USER_NAME: &str = "member";
const DEDICATED_USER: &str = "owner";
const ENGINE: &str = "valkey";
const ROLE_ID: u64 = 200;
const DB_ID: u64 = 3;

#[hio::main]
async fn main() -> Result<()> {
  let login = env::var("ORG_ADMIN_LOGIN").map_err(|_| Error::Credential)?;
  let admin_password = env::var("ORG_ADMIN_PASSWORD").map_err(|_| Error::Credential)?;
  let role_password = env::var("ROLE_PASSWORD").map_err(|_| Error::Credential)?;
  let mut conf = Conf::new();
  conf.addr("127.0.0.1", 6380);
  let admin = connect(conf, &login, admin_password.as_bytes()).await?;

  let user = admin.create_user(USER_NAME, None).await?;
  let owner = admin.create_user(DEDICATED_USER, Some(DB_ID)).await?;
  admin.bind_user_role(user, ENGINE, ROLE_ID).await?;
  let verifier = valkey_verifier(role_password.as_bytes())?;
  admin
    .rotate_user_credential(ENGINE, ROLE_ID, verifier.as_bytes())
    .await?;
  admin.grant_db(DB_ID, user).await?;

  let mut cursor = 0;
  loop {
    let (next, page) = admin.db_user_page(DB_ID, cursor).await?;
    for row in page {
      writeln!(
        stdout(),
        "db user {} {} {}",
        row.user,
        row.name,
        row.enabled
      )?;
    }
    if next == 0 {
      break;
    }
    cursor = next;
  }

  let mut cursor = 0;
  loop {
    let (next, page) = admin.org_user_page(cursor).await?;
    for row in page {
      writeln!(stdout(), "org user {} {}", row.user, row.name)?;
    }
    if next == 0 {
      break;
    }
    cursor = next;
  }
  let user_db_li = admin.user_db_li(user).await?;
  let org_db_li = admin.org_db_li().await?;
  writeln!(
    stdout(),
    "dedicated {owner} user dbs {user_db_li:?} org dbs {org_db_li:?}"
  )?;

  admin.revoke_db(DB_ID, user).await?;
  admin.stop_user(user).await?;
  admin.resume_user(user).await?;
  Ok(())
}
```

- `create_user(name, dedicated_db)` returns a stable positive integer user number. Retrying with the same name and dedicated database returns the same user number. `Some(db)` indicates the user is the default user for this database; if the name is the same but the dedicated database differs, `USEREXISTS` is returned. `bind_user_role(user, engine, role)` binds an existing login role. Replaying the same binding is idempotent; if the role is already bound to another user, `BINDING` is returned; if the role does not exist, `NOROLE` is returned; if the role cannot log in, `NOPERM` is returned. `rotate_user_credential(engine, role, verifier)` replaces the verification string and invalidates old sessions for that role. `grant_db(db, user)` and `revoke_db(db, user)` idempotently update database access. If the database or user does not belong to the organization, granting returns `NODB` or `NOUSER`; revocation only cleans up the organization's own index and does not take effect across organization numbers.
- `stop_user(user)` only disables that user, without rewriting organization records, deleting bindings or access grants, and disconnects that user's existing sessions; `resume_user(user)` re-enables the user. Stopping the last effective organization administrator returns `NOPERM`; during organization deactivation, user and authorization write operations return `NOPERM`.
- Command mappings: `create_user` calls `ANYDB.USER.CREATE <user display name> [dedicated database ID]`; `bind_user_role` calls `ANYDB.USER.BIND <user ID> <engine> <role ID>`; `rotate_user_credential` calls `ANYDB.USER.ROTATE <engine> <role ID> <verification string>`; `stop_user` and `resume_user` call `ANYDB.USER.STOP <user ID>` and `ANYDB.USER.RESUME <user ID>`; `grant_db` and `revoke_db` call `ANYDB.DB.GRANT <database ID> <user ID>` and `ANYDB.DB.REVOKE <database ID> <user ID>`. The organization ID is always taken from the server-side authenticated identity. User, role, and database resolution is limited to the current organization; cross-organization IDs are treated as nonexistent or as no-ops.
- Paged reads: `db_user_page(db, cursor)` reads the `db:<database ID>:user` view to list users authorized for the database; `user_db_page(user, cursor)` reads the `user:<user ID>:db` view to list databases authorized for the user; `org_user_page(cursor)` and `org_db_page(cursor)` read the users and databases of the currently authenticated organization. The cursor starts at 0; a return value of 0 indicates the end. `db_user_li`, `user_db_li`, `org_user_li`, and `org_db_li` aggregate all pages and deduplicate by ID. `user_db_page` and `user_db_li` may return placeholder rows with empty fields for retired databases, whose `status` is `Retired`.
- Cursors are bound to the organization identity and view name; tampered or cross-organization cursors are rejected by the server. If an aggregation method detects that the cursor has not advanced, it returns `Error::Row`; if the paged content for the same ID changes, it returns `Error::RowConflict`. Normal scans do not guarantee snapshot consistency across pages; use aggregation methods when a complete list is required.
- Before sending, the client validates positive integer IDs, user display names (1 to 128 bytes, containing no `@` or control characters and with no leading or trailing whitespace), engine names `pg`/`mariadb`/`oracle`/`valkey` (case-insensitive), and verification strings of 1 to 1024 bytes; failures return `Error::Id`, `Error::Engine`, `Error::Verifier`, or `Error::UserName`; abnormal view row fields return `Error::Row`.
- Server rejections are returned through `Error::Valkey` with the error code preserved, such as `NOPERM`, `NOUSER`, `USEREXISTS`, `BINDING`, `NOROLE`, `NODB`, `OWNED`, `RETIRED`, `NAMEINUSE`, and `TRYAGAIN`. Cross-organization reads, unauthorized management commands, stopping the last administrator, and organization deactivation operations fail directly; callers must not proceed as if they succeeded.
- User IDs, database IDs, and organization IDs are stable identifiers; authorizations and views are associated by ID. Recreating a database with the same name or binding a login with the same name to a new organization yields a new ID that does not inherit the old ID's login bindings, database access grants, credentials, management account freeze flags, usage, or billing; user creation is idempotent for the same name and dedicated database and returns the original user ID, while the same name with different attributes returns `USEREXISTS`. Historical records remain under the original ID; integrators should save and use IDs.

## Compute Groups

The platform uses `GroupExt::init` to complete the initial configuration. Group 1 defaults to 1000 milliseconds, and Group 2 defaults to 30000 milliseconds. Only the CPU time actually consumed by statements or commands is counted.

`GroupExt` provides `set_group`, `grant_group`, `revoke_group`, `add_user_group`, and `remove_user_group`. Before calling these methods, the platform validates organization and user affiliation. The group ID must be a positive integer and must already be configured by the platform; the per-operation CPU limit must be a positive number; an unauthorized organization selecting a compute group returns `Error::NotGranted`, an unknown group returns `Error::Group`, and an invalid limit returns `Error::Budget`. Group names and prices are maintained by the integrator.

The platform uses `AdminExt::set_policy_password` to install read-only policy credentials. After connecting via `connect_policy(&socket, password)`, the service calls `cpu_ms(Some((42, 7)))` and returns the maximum per-operation CPU limit based on the intersection of organization authorization and the user's selection; an empty intersection uses the default group. Policy accounts are allowed to perform only read-only evaluations and cannot read organization, user, or usage views, nor can they modify groups or write data. Organization-side group management uses the authenticated organization management identity to call `ANYDB.GROUP.ADD <group ID> <user ID>` and `ANYDB.GROUP.REMOVE <group ID> <user ID>` and can only modify groups already authorized for the organization. Identities are not interchangeable, and credential rotation disconnects old connections.

## View Organization Usage

The platform uses `AdminExt::open_org_account(&OrgIdentity::new(org_id, login), password)` to open an account for a persistent organization ID and bound login and to install read-only credentials for the organization view; it subsequently uses `rotate_org_account`, `revoke_org_account`, and `delete_org_account` to rotate, revoke, or delete the account. The account name is provided by the caller and neither contains nor parses the organization ID; the organization ID is always stored in the role and user bindings in the server directory. The following example reads a database list for a UTC calendar month. The environment variables `ANYDB_ORG_ID`, `ANYDB_ORG_LOGIN`, and `ANYDB_ORG_PASSWORD` provide the organization ID, login name, and read-only password verified by the directory, respectively.

```rust
use std::{
  env,
  io::{Write, stdout},
};

use anydb_admin::{
  OrgIdentity,
  error::{Error, Result},
  usage::{Reader, Scope},
};
use hivk::Conf;

#[hio::main]
async fn main() -> Result<()> {
  let org_id = env::var("ANYDB_ORG_ID")
    .map_err(|_| Error::Id)?
    .parse::<u64>()
    .map_err(|_| Error::Id)?;
  let login = env::var("ANYDB_ORG_LOGIN").map_err(|_| Error::Credential)?;
  let password = env::var("ANYDB_ORG_PASSWORD").map_err(|_| Error::Credential)?;
  let mut conf = Conf::new();
  conf.addr("127.0.0.1", 6379);
  let org = Reader::connect(conf, OrgIdentity::new(org_id, login), password.as_bytes()).await?;

  let scope = Scope {
    month: 202612,
    user: None,
  };
  let mut cursor = 0;
  loop {
    let (next, page) = org.usage_page(scope, cursor).await?;
    for (db, usage) in page {
      writeln!(stdout(), "{db} {usage:?}")?;
    }
    if next == 0 {
      break;
    }
    cursor = next;
  }
  Ok(())
}
```

- `Reader::connect` uses explicit identity mapping to connect and verifies the server-side authenticated identity via the management view `HGET org <org_id>`. An incorrect organization ID, an unbound or deactivated login, incorrect credentials, platform or policy credentials, physical keys, and cross-organization access are all denied. During the management account lifecycle, organizations that do not exist, have been deactivated, or do not match the identity return `Error::Org`, while missing or revoked accounts return `Error::Account`. Read-only organization accounts are permitted to use only `HGET`, `HMGET`, and `HSCAN` to read organization view keys `org`, `db`, `user`, `db:<db_id>:user`, `user:<user_id>:db`, `usage:<year_month>`, `usage:<year_month>:user:<user_id>`, `bill:<year_month>`, and `payment:<year_month>`. They are not granted access to physical key ranges such as `usage:<org_id>:<year_month>`.
- `scope.query("pg", 1)` specifies the engine and database ID. Use `usage` for point queries or `usage_li` for batch reads. Unregistered entries return empty; if registered but not yet confirmed, `Database.usage` is empty. Both cases are distinct from zero usage.
- After setting `Scope.user`, you can query user details. Use `confirmed_user` when you need to verify the full database list and confirmation time. Paginated results are deduplicated by engine and database ID; ordinary scans do not guarantee snapshot consistency across pages.
- `as_of_ms` is the cutoff time for statistics. `cpu_us` is the monthly cumulative CPU time in microseconds, excluding network wait. `storage_byte` is the current logical capacity, while `storage_byte_day` is the monthly cumulative byte-days. The full database and user details must not be billed redundantly.

## View amounts

Read-only organization accounts use the same `Reader` to read published reconciliation amounts. Reading amounts requires `Scope.user` to be empty; requests that include user details return `Error::Snapshot`.

- `org.bill(scope, "pg", 1).await?` reads the full-database bill for a single database. If missing, it returns `None`, indicating that the settlement result has not yet been published; the confirmed usage view continues to be used for display. `bill_page(scope, cursor)` paginates through the `bill:<year_month>` view. `Bill.status` is `pending`, `zero`, or `priced`; `pending` has no amount, `zero` indicates that zero fees have been confirmed, and `priced` includes currency and amount. `Bill` references a confirmed usage version and includes `user_detail`, `upstream`, and `downstream`; the latter three must not be double-counted in the full-database amount.
- `org.bill_total(scope).await?` aggregates the full-database amount by currency, summing only `zero` and `priced` entries. Paginated results are deduplicated by resource ID; if the content of the same resource changes, `Error::Conflict` is returned.
- `org.payment(scope, "tx-1").await?` reads a single payment record by transaction ID. `payment_page(scope, cursor)` paginates through the `payment:<year_month>` view. Each payment is recorded only once and is not duplicated per database replica.

## Publish snapshots

The background process uses a separate identity to call `UsageExt::publish_database`, submitting trusted receipts, the billing period, and a complete set of cumulative readings sorted by user ID. It first writes the change details and then confirms the full database. Each database is managed by a single publisher; on failure, the same batch is retried first. The current capacity may decrease, but cumulative CPU and byte-day values must not regress.

The settlement service calls `BillExt::publish_bill(org, month, &resource, &bill)` to publish a full-database bill that references the currently confirmed usage version. It writes only when the content changes. Referencing an expired version, a content conflict within the same settlement version, or a timestamp that regresses all return errors; retrying with identical content returns `false`. `BillExt::publish_payment(org, month, &payment)` idempotently writes a payment record by transaction ID; if the content for the same transaction ID differs, `Error::Conflict` is returned. Pricing, currency conversion, and deductions are handled by the integrating party.

## Validate management interfaces

Run from the root directory of the AnyDB repository. Basic tests require only `valkey-server`, which uses a temporary socket and does not occupy any TCP ports. Parameterized tests also require `valkey-cli`. You can specify their paths via `VALKEY_SERVER` and `VALKEY_CLI`.

- `./app/admin/test.sh` checks groups, read-only permissions, usage snapshots, and reconciliation.
- `./app/admin/test.sh --policy` verifies only that the service can read calculation group policies.
- `./app/admin/test.sh --tikv` verifies only management commands, database opening, and login.
- `./app/admin/test.sh --ledger` verifies only the flow from usage writes to read-only queries.

A full check shares a single temporary TiKV instance. First, prepare the local Docker images `anydb/pd:latest` and `anydb/tikv:latest`, then run the following commands.

```bash
cargo build -p anydb_srv --bin anydbd --all-features
./app/admin/test.sh --all
```

The database-opening test defaults to `target/debug/anydbd`, but you can also set `ANYDBD_BIN`. The temporary cluster is automatically cleaned up after it exits. Setting `ANYDB_TEST_PD` makes it use the specified cluster and retains the written data; this option can only point to a test environment.

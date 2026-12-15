# AnyDB Organization Management Interface

Connect to the management and billing databases via [hivk](https://docs.rs/hivk/). The platform configures compute groups; organization admins assign database users to groups, and finance programs read only their own organization's usage.

For connection configuration, use `hivk::Conf` directly. `io_uring` is enabled by default on Linux. To let the application choose the backend, disable this library's default feature and enable the required [hio](https://docs.rs/hio/) backend in the application.

The organization number here comes from the current AnyDB source. Downstream sites of the software vendor can independently assign local organization numbers; the backend must cross-check both against the activation receipt. Site users can join multiple organizations; projects belong to organizations, and databases belong to projects. Project members query authorized projects through base0 and do not hold organization-level credentials.

## View Usage of Each Database in This Organization

Read by UTC calendar month. The example below supplies a read-only password via an environment variable and lists the registered databases for organization 42 in December 2026.

```rust
use std::{
  env,
  io::{Write, stdout},
};

use anydb_admin::{
  error::{Error, Result},
  usage::{Reader, Scope},
};
use hivk::Conf;

#[hio::main]
async fn main() -> Result<()> {
  let password = env::var("ANYDB_READER_PASSWORD").map_err(|_| Error::Credential)?;
  let mut conf = Conf::new();
  conf.addr("127.0.0.1", 6379);
  let org = Reader::connect(conf, 42, password.as_bytes()).await?;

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

- `usage_page` starts from cursor 0 and returns the next cursor along with the current page of data. Fields are engine and database ID, e.g., `pg:1` and `valkey:1`. Fields may duplicate during iteration; deduplicate by field, and never sum paginated results directly for billing.
- Use `let query = scope.query("pg", 1);` to specify the engine and database number. Call `org.usage(query).await?` to query a single database. Set `Scope.user` to `Some(7)` to view the published details for user 7. If the database is not registered, `None` is returned; if it is registered but pending synchronization, the returned `Database.usage` is `None`.
- `org.usage_li([query, scope.query("valkey", 1)]).await?` performs a batch point query; an iterator that yields queries can also be passed. The reader dispatches requests in `BATCH` groups. Results are returned in input order, preserving duplicates and empty slots for unregistered databases.
- `as_of_ms` is the data cutoff time, `cpu_ns` is cumulative compute nanoseconds for the current month, `storage_byte` is current logical bytes, and `storage_byte_sec` is cumulative byte-seconds for the current month. Storage accumulates based on actual usage over time; current capacity is for display only. CPU accepts execution time only; do not treat end-to-end latency including network wait as CPU.

## Platform Publishes Snapshots

The backend connects to `usage::Publisher` with a dedicated account restricted to `usage:*` keys in the billing database. Required commands are `HGET`, `HSET`, `HSETNX`, `EVAL`, and `EVALSHA`. Account configuration privileges are separately granted to the operations program.

`publisher.publish(42, scope.query("pg", 1), &row).await?` accepts a cumulative value for a single database. `Database { name, usage: None }` only registers a missing database and does not override existing usage. Afterwards, pass `Some(Usage { ... })` to publish the measured value.

For the same field, only a newer as-of timestamp is accepted; stale snapshots and retries with identical content return `false`, and content conflicts at the same timestamp raise an error. Publication is rejected when cumulative CPU or byte-seconds decrease, or when an existing snapshot cannot be decoded. Current capacity may decrease with deletion. The overview and user detail are two query perspectives and are not double-charged.

The backend validates integers in Rust and uses Lua to atomically compare and replace raw content, preventing precision loss with large integers. This process runs only in the backend. Customer relationships and pricing are handled by the site service in [base0](https://atomgit.com/net3/base0); business queries do not access the billing database.

## Services Read Group Time Limits

The platform configures a dedicated read-only account via `Admin::set_policy_password`. Services use `PolicyReader::local` to connect through a local socket; other programs can pass connection configuration to `PolicyReader::connect`.

`cpu_ms(Some((42, 7)))` uses a single read-only script to compute the intersection of organization 42's authorizations and user 7's selections, and returns the largest single CPU millisecond value among them. When the intersection is empty or `cpu_ms(None)` is called, the free tier is used. Missing configuration, invalid time limits, and connection failures all raise errors. This account cannot modify groupings or read usage.

## Admin Groups

- Use `Admin::connect` to connect to the admin database. `init` populates the initial groups; `set_group` adjusts the millisecond budget per request. `grant_group` and `revoke_group` enable or suspend the groups assignable to an organization.
- `set_org_password` configures the group account on the admin database; `set_reader_password` configures the read-only account on the billing database. Pass a `hivk::Conf` and a non-empty password to each connection respectively. Remote connections should configure `Conf::tls`. Deployments using access control files must persist privileges after any account change.
- `Org::connect` connects to the admin database. `group_li` lists assignable groups; `add_user_group` and `remove_user_group` modify the selection. `user_group_li` returns the intersection of the selection and the grants. `user_cpu_ms` takes the maximum across active groups, falling back to the free group when none is active. Query only at login or policy refresh.
- Callers must validate the organization, user, and database identifiers first. Admin accounts must never be exposed to regular login users, and downstream customers must not hold the vendor's org-wide read-only password.

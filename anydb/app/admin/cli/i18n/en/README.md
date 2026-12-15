# AnyDB Organization Management CLI

The platform maintains compute groups; organization administrators group database users; finance reads only the monthly usage published by this organization, per database and per user. The program uses [clap_args](https://docs.rs/clap_args/) to parse arguments and reuses the [admin API](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

The organization ID here comes from the current AnyDB source. Downstream sites of the software vendor can independently assign local organization IDs; the backend must cross-check both against the provisioning receipt. Users within the site can join multiple organizations; projects belong to organizations, and databases belong to projects. Project members obtain authorized projects via base0 queries and do not hold organization-level passwords.

## Installation

Run from the root directory of the main AnyDB repository.

```sh
cargo install --path app/admin/cli --locked
anydb-admin --help
```

## View Usage Per Database

A credential management tool injects `ANYDB_READER_PASSWORD` into the process. In the example, the billing database is on local port 6380. The first line views all databases for the entire month, the second line spot-checks a PostgreSQL database, and the third line views per-user details.

```sh
anydb-admin --port 6380 usage 42 202612
anydb-admin --port 6380 usage 42 202612 --engine pg --db 1
anydb-admin --port 6380 usage 42 202612 --user 7
```

The list outputs database identifier, name, and usage per line. A platform-published snapshot is required. When no databases are registered, the list is empty and spot-checks return `null`. For a registered database, if `usage` is `null` it means synchronization is pending and must not be treated as zero consumption.

## Backend Publishing

The backend process is separately injected with `ANYDB_PUBLISHER_PASSWORD`. The example publishes ledger-provided cumulative values to this month's PostgreSQL database 1. To publish per-user details, append `--user 7`. Read-only accounts have no publishing permissions.

```sh
anydb-admin --port 6380 publish 42 202612 pg 1 orders.json
```

`orders.json` times are in UTC milliseconds. Billing is based on CPU nanoseconds and storage byte-seconds. A decrease in current capacity does not offset prior storage consumption.

```json
{"name":"orders","usage":{"as_of_ms":1797000000000,"cpu_ns":28800000000000,"storage_byte":1073741824,"storage_byte_sec":2319282339840000}}
```

## Provisioning and Adjusting Compute Groups

The configuration database connects to local port 6379 by default. The platform account defaults to `platform` and can be overridden with `--admin`. Inject each target instance's `ANYDB_ADMIN_PASSWORD` separately. Provisioning a group account additionally requires `ANYDB_ORG_PASSWORD`; provisioning a billing read-only account additionally requires a separate `ANYDB_READER_PASSWORD`.

```sh
anydb-admin init
anydb-admin org-password 42
anydb-admin grant 42 paid
anydb-admin --port 6380 reader-password 42
```

The password command resets the corresponding account's permissions, replaces the password, and disconnects old connections. If disconnection fails, the password may have already changed; retry and check old connections. When using an access control file, have operations execute `ACL SAVE` and verify the restart result.

The organization only needs the group account password to select a platform-provisioned group for user 7. Add and remove operations return whether an actual change occurred.

```sh
anydb-admin groups 42
anydb-admin add 42 7 paid
anydb-admin groups 42 7
anydb-admin cpu 42 7
anydb-admin remove 42 7 paid
```

New admin databases default to a 100 ms free group and a 30000 ms paid group. Initialization preserves existing values. Existing instances can run `anydb-admin set-group free 100` to adjust. The platform can use `set-group paid 30000` to modify the per-request group time limit and `revoke 42 paid` to suspend authorization. Re-authorization restores the retained selection. The command displays the admin database's current configuration. The engine applies changes to new requests after the local cache is updated.

## Let Services Read Groups

Inject `ANYDB_ADMIN_PASSWORD` and a separate `ANYDB_POLICY_PASSWORD` for platform commands. The example below creates or rotates a service read-only account in the admin database.

```sh
export ANYDB_POLICY_SOCKET=/run/anydb/groups.sock
anydb-admin --socket "$ANYDB_POLICY_SOCKET" init
anydb-admin --socket "$ANYDB_POLICY_SOCKET" policy-password
```

Inject only `ANYDB_POLICY_SOCKET` and `ANYDB_POLICY_PASSWORD` into the service process. The admin database must support `EVAL_RO`. Group commands should use the user ID returned by the organization directory. Unbound logins use only the default group.

## Connection Methods

- For remote connections, specify `--host hostname --port port --tls` before the subcommand, using a trusted server certificate.
- For local connections, use `--socket path` instead. The admin database and billing database addresses are configured independently; business connections cannot switch into the admin database.
- Passwords are read from environment variables only. Read credentials have visibility into the entire organization's usage and are intended solely for vendor backends or authorized financial programs.

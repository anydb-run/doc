# anydb_cli

`anydb` is the unified command-line entry point for anydb: it is both a pure-Rust interactive client for PostgreSQL v3 and a comprehensive operations tool for organizations, databases, roles, replication, and billing. The binary is named `anydb`, the crate is named `anydb_cli`, and it deliberately avoids depending on `app/embed` so it can be built alongside the embedded engine.

The protocol layer directly reuses the frame format and TLS transport from [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), as well as the startup packet, SCRAM-SHA-256, and `RowDescription` / `DataRow` encoding/decoding from [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace and health-check commands access the PD HTTP API v2 without starting a TiKV client runtime.

## Features

- Under the single-core `hio` runtime, connections, TLS, and PD HTTP requests are all handled on the current core, with no state shared between threads.
- `clap_args` handles command-line parsing and automatically provides `--version` / `--help`; each subcommand has its own help page.
- `serde_nt` is used to read NestedText configuration; the precedence is fixed as: command line > environment variables > `.nt` file > defaults.
- Authentication supports cleartext, MD5, and SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` and `--no-tls` control transport security; `--no-tls` has the highest precedence.
- Results are output uniformly as aligned tables, CSV, or JSON; in JSON, integers, floats, and booleans retain their native types, while all other values are output as strings.
- When the server returns `42501`, the process exits with a non-zero status and prints an actionable HINT.

## Build and Run

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

You can also run directly:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Global Options

| Option | Description |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd address, default `127.0.0.1` |
| `--port <PORT>` | Port, default `5432` |
| `--user <USER>` | Login role, which can be written as `role@org` |
| `--password <PASSWORD>` | Password; if not provided, read from `PGPASSWORD` |
| `--database <DATABASE>` | Target database |
| `--org <ORG>` | Session organization; takes precedence over the organization in `role@org` |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace prefix, default `anydb` |
| `--pd <PD>` | PD HTTP address, default `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Force cleartext transport, ignoring `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; default `table` |
| `--config <PATH>` | Reads a `.nt` configuration file |

An explicitly provided `--keyspace-prefix` is passed to anydbd as the `keyspace` startup parameter and is also used by the `keyspace` / `doctor` subcommands to access the PD API v2.

Login routing is consistent with `pg/server`:

1. `--org` is passed via the `org` startup parameter and `options=-c org=...`.
2. `--user role@org` passes the composite role name directly to the server for parsing.
3. TLS SNI uses `--host`; when the certificate follows the `<org>.domain` convention, the server parses the org from the leftmost label.

## Configuration Files

NestedText configuration example:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` is used as the fallback for `statement_timeout` only when no timeout parameter is explicitly specified in `org create` / `org set-timeout`. The CLI sets no global hard cap; the effective limit is the smallest non-zero value among the org, database, role, and session levels.

## Subcommands

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` can be repeated. In interactive mode, statements end with `;`, and `\q`, `quit`, or `exit` ends the session. `RowDescription` and `DataRow` are parsed directly by the protocol layer; table mode collects rows to calculate column widths; CSV / JSON formats are also supported.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` performs only the load operation by default; if the keyspace does not exist, add `--auto-create` to issue a `POST /pd/api/v2/keyspaces` request. When the state is not `ENABLED`, `state` returns a non-zero exit code.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` executes `SET anydb.org` in the current session, but this setting is not retained after the process exits; subsequent commands should explicitly pass `--org acme`.

Timeout parameters support the `ms`, `s`, `m`, `h`, and `d` suffixes, generating `CREATE ORG ... WITH (...)` or `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

When `SET` exceeds the current organization limit, or when an organization-level limit is set to `0`, the server returns `42501`; the CLI displays the error as-is and suggests lowering the value or contacting `OrgAdmin`. `RESET` makes lower layers inherit the organization limit again.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roles are stored in `SYS_META_ROLE` (physical table 14) and isolated by organization; a role with the same name is not visible in other organizations. `--conn-limit` and timeout limits are likewise subject to organization limits.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` performs keyset pagination via `ORDER BY <pk>` (i.e., `WHERE (pk...) > (last_pk...)`), computing a 256-bit deterministic XOF hash (`ihash`) row by row in a streaming fashion with O(1) memory. For each chunk, it compares the row count and hash value; upon first detecting a difference, it outputs the number of verified rows and returns a non-zero exit code. `--sslmode` / `--no-tls` apply to both ends.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Read-only queries for `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, and `pg_billing_usage_daily`. When the global format is `table`, `export` automatically falls back to CSV; use `--format json` to export as JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Checks, in order, the PD version, API v2 key space status, Region count, Store list (and `slow_score` if provided by PD), and clear-text connections and `SSLRequest` responses on the PostgreSQL port. If PD, TiKV (Region count or Store status), or PostgreSQL probing fails, or if a key space is missing/disabled, a Store is offline/tombstoned, or `slow_score` exceeds 1, the program returns a non-zero exit code; a full diagnostic output is still generated.

## TLS Notes

- `disable`: Sends only a clear-text `StartupMessage`.
- `allow`: First sends a clear-text `StartupMessage`; if the server rejects it (e.g., returns `28000`), it reconnects and upgrades to TLS via `SSLRequest`. Behaves consistently with libpq.
- `prefer`: First sends `SSLRequest`; if the server accepts, it upgrades to TLS; if rejected or the handshake fails, it falls back to a clear-text connection.
- `require`: TLS upgrade is mandatory, but certificates are not verified (consistent with libpq semantics).
- `verify-ca`: Verifies the certificate chain but not the hostname; `verify-full`: verifies both the certificate chain and the hostname. Root certificates are first read from `SSL_CERT_FILE`; if not found, common system certificate bundles (Debian, RHEL, Alpine, and other paths) are tried in sequence, with a final fallback to the `SSL_CERT_DIR` directory.

## Known Limitations

- `repl slot-status` outputs the raw LSN from `pg_replication_slots`; end-to-end latency for `pgoutput` and TiKV `ResolvedTs` requires a direct connection to the TiKV/CDC runtime, which this CLI does not establish.
- `doctor` reports PD, key spaces, total Region count, Store health (including `slow_score` provided by PD), and PG port reachability; table-level Region distribution and hotspot detection require additional PD statistics interfaces.

## Tests

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Test coverage:

- `clap_args` parsing, `serde_nt` configuration priority, `--sslmode` / `--no-tls`, and the `role@org` target format.
- SQL generation, duration parsing, JSON/CSV formatting, and hash-chunking logic.
- A lightweight PG Wire mock responder built on the `pg/net` listener: supports clear-text and SCRAM-SHA-256 authentication, `shell -c`, `billing current`, DDL pass-through verification for `org create`, and `42501` pass-through.
- With `sslmode=allow`, a clear-text connection rejected with a `28000` error is reconnected and upgraded to TLS; even if a `hash_page` error occurs, the connection can still be reused.
- Simulates PD and PG endpoints to verify that `doctor` returns a non-zero exit code when a Store is offline or overloaded, Region counts are missing, or the required TLS is rejected.

# anydb_cli

`anydb` is the unified command-line entry point for anydb: it is both a pure-Rust interactive client for PostgreSQL v3 and a one-stop operations tool for tenants, databases, roles, replication, and billing. The binary is named `anydb`, the crate is named `anydb_cli`, and it deliberately avoids depending on `app/embed` so it can be built in parallel with the embedded engine.

The protocol layer directly reuses the framing and TLS transport from [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), and the startup packets, SCRAM-SHA-256, `RowDescription`, and `DataRow` encoding/decoding from [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace and health-check commands are accessed via the PD HTTP API v2 and do not require starting the TiKV client runtime.

## Features

- On a single-core `hio` runtime, connections, TLS, and PD HTTP requests are all handled on the current core, with no shared state across threads.
- `clap_args` handles command-line parsing and supports automatic `--version` / `--help`; every subcommand has its own dedicated help page.
- `serde_nt` reads NestedText configuration; priority is fixed as command line > environment variables > `.nt` > defaults.
- Authentication supports cleartext, MD5, and SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` and `--no-tls` control transport security; `--no-tls` has the highest priority.
- Results are uniformly output as aligned tables, CSV, or JSON; in JSON, integers, floating-point numbers, and booleans retain their native types, while all other values are emitted as strings.
- When `42501` is returned by the server, the process exits with a non-zero code and prints an actionable HINT.

## Build and Run

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

You can also run it directly:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Global Options

| Option | Description |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd address, default `127.0.0.1` |
| `--port <PORT>` | Port, default `5432` |
| `--user <USER>` | Login role, which can be written as `role@tenant` |
| `--password <PASSWORD>` | Password; if not provided, reads `PGPASSWORD` |
| `--database <DATABASE>` | Target database |
| `--tenant <TENANT>` | Session tenant; takes precedence over the tenant in `role@tenant` |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace prefix, default `anydb` |
| `--pd <PD>` | PD HTTP address, default `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Force cleartext, ignoring `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; default `table` |
| `--config <PATH>` | Reads a `.nt` configuration file |

A explicitly provided `--keyspace-prefix` is sent to anydbd as the `keyspace` startup parameter and is simultaneously used by the `keyspace` / `doctor` subcommands to access the PD API v2.

Login routing is aligned with `pg/server`:

1. `--tenant` is passed via the `tenant` startup parameter and `options=-c tenant=...`.
2. `--user role@tenant` passes the composite role name directly to the server for resolution.
3. TLS SNI uses `--host`; when a certificate overrides the `<tenant>.domain` convention, the server resolves the tenant from the leftmost label.

## Configuration Files

NestedText configuration example:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` serves as a fallback for `statement_timeout` only when no timeout parameters are explicitly specified in `tenant create` / `tenant set-timeout`. The CLI imposes no global hard cap; the effective limit is the smallest non-zero value across the tenant, database, role, and session layers.

## Subcommands

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` is repeatable. In interactive mode, statements terminate on `;`, and `\q`, `quit`, or `exit` end the session. `RowDescription` and `DataRow` are parsed directly by the protocol layer; table mode collects rows to compute column widths; CSV / JSON are also supported.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` performs a load-only by default; if the keyspace is missing, add `--auto-create` to issue a `POST /pd/api/v2/keyspaces` request. `state` returns a non-zero exit code when the state is not `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` executes `SET anydb.tenant` in the current session and does not persist after the process exits; subsequent commands should explicitly pass `--tenant acme`.

Timeout parameters support the `ms`, `s`, `m`, `h`, and `d` suffixes, generating `CREATE TENANT ... WITH (...)` or `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

When `SET` exceeds the current tenant cap or sets an intra-tenant cap to `0`, the server returns `42501`; the CLI displays it as-is and suggests lowering the value or contacting `TenantAdmin`. `RESET` causes the child layer to re-inherit the tenant cap.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roles are stored in `SYS_META_ROLE` (physical table 14) and are isolated by tenant; a role with the same name is invisible in other tenants. `--conn-limit` and timeout caps are likewise constrained by the tenant ceiling.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` performs keyset pagination via `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), computing a 256-bit deterministic XOF hash (`ihash`) streamingly row by row with O(1) memory. Each block compares row count and hash; the first discrepancy outputs the number of verified rows and returns a non-zero exit code. `--sslmode` / `--no-tls` apply to both ends simultaneously.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Read-only queries against `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly`, and `pg_billing_usage_daily`. `export` automatically falls back to CSV when the global format is `table`; use `--format json` to export as JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Sequentially checks PD version, API v2 keyspace status, Region count, Store list (including `slow_score` if provided by PD), and plaintext connectivity plus `SSLRequest` response on the PostgreSQL port. A non-zero exit code is returned when PD, TiKV (Region count or Store status), or PostgreSQL probes fail, or when a keyspace is missing or disabled, a Store is offline or tombstoned, or `slow_score` exceeds 1; the full diagnostic output is still produced.

## TLS notes

- `disable`: Sends only a plaintext `StartupMessage`.
- `allow`: Sends a plaintext `StartupMessage` first; if the server rejects it (e.g., `28000`), reconnects and upgrades to TLS via `SSLRequest`. Consistent with libpq.
- `prefer`: Sends `SSLRequest` first; upgrades to TLS if the server accepts, falls back to plaintext if rejected or the handshake fails.
- `require`: TLS upgrade is mandatory, but the certificate is not validated (consistent with libpq semantics).
- `verify-ca`: Validates the certificate chain but not the hostname; `verify-full`: validates both the chain and hostname. The root certificate is read from `SSL_CERT_FILE` first; otherwise, common system bundles (Debian, RHEL, Alpine, and other paths) are probed in sequence, with a final fallback to the `SSL_CERT_DIR` directory.

## Known limitations

- `repl slot-status` outputs the raw LSN from `pg_replication_slots`; end-to-end latency for `pgoutput` and TiKV `ResolvedTs` require a direct connection to the TiKV/CDC runtime, which this CLI does not establish.
- `doctor` reports PD, keyspace, total Region count, Store health (including the `slow_score` exposed by PD), and PG port reachability; per-table Region distribution and hotspot detection require additional PD statistics interfaces.

## Tests

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Test coverage:

- `clap_args` parsing, `serde_nt` configuration priority, `--sslmode` / `--no-tls`, and `role@tenant` target formatting.
- SQL generation, duration parsing, JSON/CSV formatting, and hash chunking logic.
- A lightweight mock PG Wire responder built on a `pg/net` listener: cleartext and SCRAM-SHA-256 authentication, `shell -c`, `billing current`, `tenant create` DDL pass-through validation, and `42501` passthrough.
- `sslmode=allow` reconnects and upgrades to TLS after plaintext is rejected with `28000`; the connection remains reusable after a `hash_page` error.
- Simulates PD and PG endpoints to verify that `doctor` returns a non-zero exit code when a Store is offline or overloaded, Region count is missing, or required TLS is rejected.

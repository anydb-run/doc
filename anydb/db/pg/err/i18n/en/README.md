# anydb_pg_err

PostgreSQL 19 diagnostics, the SQLSTATE directory, and the shared type and built-in function metadata under `db/pg/*`.

## Module structure

- `pg_err`: `PgDiag` is the diagnostic payload for PostgreSQL connections, aliased to the shared `anydb_base::SqlDiag`.
- `pg_err_gen`: Generated SQLSTATE constants, condition names, and message templates; exposes `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, and `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` maintains the OIDs and array OIDs from `pg_type`, serving as the single source of PostgreSQL type numbers across the entire workspace.
- `pg_type`: `PgTypeMeta` uniformly provides each type's `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, and `typelem`, while also offering extension type name mappings and type-name resolution.
- `builtin`: A complete registry of built-in function names, shared by the binder, deparser, and `pg_proc` dictionary.

## Features

No features are enabled by default. `errmsg-lookup` is only enabled when a tool or test needs to reverse-lookup PostgreSQL message templates by SQLSTATE; production images do not carry this table by default:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Type metadata

`OidMap` and `PgTypeMeta` are shared by `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, and `db/pg/sysview`. The `typlen` values in `pg_type` directory rows and row descriptions, as well as extension type announcements for logical replication, are all sourced from here to avoid each layer maintaining its own numeric table.

Extension types cover `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, and `clob`. The OIDs for both scalars and one-dimensional arrays fall within the reserved range following `OidMap::EXT_BASE`.

# anydb_pg_err

PostgreSQL 19 diagnostic information, SQLSTATE catalog, and shared types and built-in function metadata under `db/pg/*`.

## Module structure

- `pg_err`: `PgDiag` is the diagnostic payload for a PostgreSQL connection, aliased as the shared `anydb_base::SqlDiag`.
- `pg_err_gen`: Generated SQLSTATE constants, condition names, and message templates; provides `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, and `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` maintains OIDs and array OIDs from `pg_type`, serving as the single source of PostgreSQL type numbers across the entire workspace.
- `pg_type`: `PgTypeMeta` uniformly provides `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, and `typelem` for each type, along with extended type name mappings and type name resolution.
- `builtin`: The complete registry of built-in function names, shared by the binder, deparsers, and the `pg_proc` dictionary.

## Features

No features are enabled by default. `errmsg-lookup` is enabled only when a tool or test needs to look up PostgreSQL message templates by SQLSTATE in reverse; this table is not included in production images by default:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Type metadata

`OidMap` and `PgTypeMeta` are shared by `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, and `db/pg/sysview`. The `typlen` values in `pg_type` catalog rows and row descriptions, as well as logical replication extended type declarations, all derive from here to avoid each layer maintaining its own numeric tables.

Extended types include `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, and `clob`. OIDs for scalars and one-dimensional arrays all fall within the reserved range after `OidMap::EXT_BASE`.

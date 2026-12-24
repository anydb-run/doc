# anydb_pg_abi

PostgreSQL 19 native C-ABI dynamic extension-loading host.

Provides `dlopen`/`dlsym` loading, V1 `fmgr` calls, `palloc`/`MemoryContext`, `ereport`/`sigsetjmp` long jumps, `varlena`/array packaging, GUC, SRF, and SPI shims, allowing standard PostgreSQL C extensions to run in AnyDB without recompilation.

## Upstream extension real-world testing

Integration tests compile and dynamically load the following real extensions directly from upstream `contrib` source code, without replacing any C behavior stubs:

- `ltree`: `ltree`/`lquery`/`ltxtquery` type registration, V1 calls, `varlena` encoding/decoding, `pg_strfold` case folding, traditional CRC32 tables, `pq_sendtext`/`pq_endtypsend` binary sending, and `ereport` error paths.
- `citext`: Case-insensitive comparisons, `str_tolower`/`varstr_cmp`, `hash_bytes`/`hash_bytes_extended`.
- `isn`: `int8` storage type, `isn.weak` GUC registered via `DefineCustomBoolVariable`, `errsave` error codes, and `set_config_option`.
- `uuid-ossp`: `uuid_in`/`uuid_out`, MD5/SHA-1 incremental digests, verifying that v3/v5 results match upstream regression values.
- `earthdistance`: `point` parameter encoding/decoding and floating-point distance computation.
- `btree_gin`: Real GIN operator-class installation scripts, `gin_btree_consistent` calls, and core comparison functions for integers, floating points, text, date/time, `numeric`, `varbit`, `inet`, and others supplied by the host.
- `pg_stat_statements`: Complete upgrade script chain, GUC definition paths, `pg_stat_statements_reset`, and the upstream error path for the set-return entry point when `shared_preload_libraries` is missing.

Integration tests use a small SQL host to actually execute extension installation scripts, covering statements such as `CREATE TYPE`/`CREATE FUNCTION`/`CREATE OPERATOR`/`CREATE CAST`/`CREATE AGGREGATE`. Local C fixtures then verify `FuncCallContext` set-return behavior, SPI subqueries, GUC state, and the allocation/reset/deletion lifecycle of `palloc`/`MemoryContext`.

When the build script detects PostgreSQL 19 server header files, it compiles the upstream source code mirrored in `ref/protocol/postgres/contrib`. The header directory can be specified via `PG_ABI_PG19_INCLUDE`, and the source directory via `PG_ABI_PG19_CONTRIB`. Once the upstream build is enabled, any missing expected module or compilation failure immediately terminates the build; tests are skipped only when no PostgreSQL 19 header files are found at all.

To cover the extensions above, the host supplies ABI symbols for `hash_bytes`, `pg_strfold`/`str_tolower`/`varstr_cmp`, `pg_mblen_*`, `pg_crc32_table`, `pg_number_of_ones`, `pg_popcount_optimized`, `pq_*` binary send/receive, `pg_cryptohash_*`, `uuid_in`/`uuid_out`, `reloptions`, and overflow-safe allocation. Linux exports host symbols via `--export-dynamic`; macOS uses `-Wl,-undefined,dynamic_lookup`.

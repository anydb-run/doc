# anydb_pg_err

Mga impormasyong pang-diagnostiko ng PostgreSQL 19, direktoryo ng SQLSTATE, at metadata ng mga shared type at built-in function sa ilalim ng `db/pg/*`.

## Istraktura ng module

- `pg_err`: Ang `PgDiag` ay diagnostic payload para sa koneksyon sa PostgreSQL, na may alias na shared `anydb_base::SqlDiag`.
- `pg_err_gen`: Mga generated na SQLSTATE constant, pangalan ng kondisyon, at template ng mensahe; naglalaan ng `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, at `lookup_errmsg_sqlstate`.
- `oid`: Pinapanatili ng `OidMap` ang mga OID at array OID mula sa `pg_type`, bilang natatanging pinagmumulan ng mga type identifier ng PostgreSQL sa buong workspace.
- `pg_type`: Pinag-iisa ng `PgTypeMeta` ang pagbibigay ng `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, at `typelem` para sa bawat type, kasama ang mapping ng mga pangalan ng extension type at pag-resolve ng pangalan ng type.
- `builtin`: Kumpletong rehistro ng mga pangalan ng built-in function, na ibinabahagi ng binder, unparser, at diksyonaryo ng `pg_proc`.

## Mga feature

Walang feature na naka-enable sa default. Ang `errmsg-lookup` ay ine-enable lamang kapag kailangan ng tool o test na hanapin pabalik ang mga template ng mensahe ng PostgreSQL gamit ang SQLSTATE; hindi kasama ang table na ito sa default sa mga production image:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadata ng type

Ang `OidMap` at `PgTypeMeta` ay ibinabahagi ng `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, at `db/pg/sysview`. Ang mga value ng `typlen` sa mga row ng direktoryo ng `pg_type` at sa mga row description, pati na rin ang mga declaration ng extension type sa logical replication, ay nagmumula rito upang maiwasan na bawat layer ay magpanatili ng sariling numerical table.

Kasama sa mga extension type ang `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, at `clob`. Ang mga OID para sa mga scalar at one-dimensional array ay nasa reserved range pagkatapos ng `OidMap::EXT_BASE`.

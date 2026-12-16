# anydb_pg_err

Mga diagnostic ng PostgreSQL 19, ang direktoryo ng SQLSTATE, at ang shared type at built-in function metadata sa ilalim ng `db/pg/*`.

## Istraktura ng module

- `pg_err`: Ang `PgDiag` ay ang diagnostic payload para sa mga koneksyon ng PostgreSQL, na naka-alias sa shared `anydb_base::SqlDiag`.
- `pg_err_gen`: Mga generated na konstante ng SQLSTATE, mga pangalan ng kondisyon, at mga template ng mensahe; naglalantad ng `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, at `lookup_errmsg_sqlstate`.
- `oid`: Pinapanatili ng `OidMap` ang mga OID at array OID mula sa `pg_type`, na nagsisilbing iisang pinagmumulan ng mga numero ng type ng PostgreSQL sa buong workspace.
- `pg_type`: Ang `PgTypeMeta` ay pare-parehong nagbibigay ng `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, at `typelem` para sa bawat type, habang nag-aalok din ng mga mapping ng pangalan ng extension type at resolusyon ng pangalan ng type.
- `builtin`: Isang kumpletong rehistro ng mga pangalan ng built-in function, na pinagsasaluhan ng binder, deparser, at `pg_proc` dictionary.

## Mga feature

Walang feature na naka-enable sa default. Ang `errmsg-lookup` ay naka-enable lamang kapag kailangan ng isang tool o test na i-reverse-lookup ang mga template ng mensahe ng PostgreSQL gamit ang SQLSTATE; hindi kasama ang talahanayang ito sa mga production image sa default:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadata ng type

Ang `OidMap` at `PgTypeMeta` ay pinagsasaluhan ng `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, at `db/pg/sysview`. Ang mga halaga ng `typlen` sa mga row ng direktoryo ng `pg_type` at mga deskripsyon ng row, pati na rin ang mga anunsyo ng extension type para sa logical replication, ay lahat kinukuha mula rito upang maiwasan ang bawat layer na magpanatili ng sarili nitong numerikal na talahanayan.

Sumasaklaw ang mga extension type sa `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, at `clob`. Ang mga OID para sa parehong scalar at one-dimensional array ay nasa loob ng nakareserbang saklaw kasunod ng `OidMap::EXT_BASE`.

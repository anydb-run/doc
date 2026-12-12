# anydb_pg_err

Diagnosis ng PostgreSQL 19, direktoryo ng SQLSTATE, at metadata ng mga type at built-in function na pinagsasaluhan sa `db/pg/*`.

## Istraktura ng module

- `pg_err`: Ang `PgDiag` ay payload para sa diagnosis ng linya ng PostgreSQL, na naka-alias sa shared na `anydb_base::SqlDiag`.
- `pg_err_gen`: Nagbuong mga constant ng SQLSTATE, pangalan ng kondisyon, at template ng mensahe; inilalantad nito ang `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, at `lookup_errmsg_sqlstate`.
- `oid`: Pinapanatili ng `OidMap` ang mga OID at array OID ng `pg_type`, at ito ang nag-iisang pinagmumulan ng mga numero ng type ng PostgreSQL sa buong workspace.
- `pg_type`: Ang `PgTypeMeta` ay nagbibigay nang pormal na paraan ng `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, at `typelem` para sa bawat type; nagbibigay din ito ng mapping para sa mga pangalan ng extension type at pag-resolve ng pangalan ng type.
- `builtin`: Kumpletong listahan ng mga pangalan ng built-in function, na maaaring hanapin nang sabay-sabay ng binder, deparser, at diksyunaryo ng `pg_proc`.

## Mga feature

Walang feature na naka-enable bilang default. Ang `errmsg-lookup` ay i-e-enable lamang kapag kailangan ng tool o test na hanapin ang template ng mensahe ng PostgreSQL batay sa SQLSTATE; hindi kasama ang talahanayang ito sa production image bilang default:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadata ng type

Ang `OidMap` at `PgTypeMeta` ay pinagsasaluhan ng `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, at `db/pg/sysview`. Ang mga linya ng direktoryo ng `pg_type`, ang `typlen` sa deskripsyon ng bawat linya, at ang mga anunsyo ng extension type para sa logical replication ay kumukuha lahat ng data mula rito, upang maiwasan ang bawat layer na magpanatili ng sarili nitong talahanayan ng mga numero.

Sinasaklaw ng mga extension type ang `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, at `clob`; ang mga OID para sa mga scalar at one-dimensional array ay nasa reserved range pagkatapos ng `OidMap::EXT_BASE`.

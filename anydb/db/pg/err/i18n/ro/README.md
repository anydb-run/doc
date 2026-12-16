# anydb_pg_err

Diagnostice PostgreSQL 19, directorul SQLSTATE, precum și metadatele tipurilor partajate și ale funcțiilor încorporate din `db/pg/*`.

## Structura modulului

- `pg_err`: `PgDiag` este încărcătura de diagnostic pentru conexiunile PostgreSQL, aliasată la `anydb_base::SqlDiag` partajată.
- `pg_err_gen`: Constante SQLSTATE generate, nume de condiții și șabloane de mesaje; expune `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` și `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` menține OID-urile și OID-urile de tablou din `pg_type`, servind drept sursă unică pentru numerele de tip PostgreSQL în întregul spațiu de lucru.
- `pg_type`: `PgTypeMeta` furnizează în mod uniform `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` și `typelem` pentru fiecare tip, oferind totodată mapări ale numelor de tipuri extinse și rezolvarea numelor de tipuri.
- `builtin`: Un registru complet al numelor de funcții încorporate, partajat de legător, deparser și de dicționarul `pg_proc`.

## Funcționalități

Nicio funcționalitate nu este activată implicit. `errmsg-lookup` este activată doar atunci când un instrument sau un test necesită căutarea inversă a șabloanelor de mesaje PostgreSQL după SQLSTATE; imaginile de producție nu includ implicit acest tabel:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadate de tip

`OidMap` și `PgTypeMeta` sunt partajate de `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` și `db/pg/sysview`. Valorile `typlen` din rândurile directorului `pg_type` și din descrierile de rând, precum și anunțurile de tipuri extinse pentru replicarea logică, sunt toate extrase de aici pentru a evita ca fiecare strat să-și mențină propriul tabel numeric.

Tipurile extinse acoperă `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` și `clob`. OID-urile atât pentru scalari, cât și pentru tablouri unidimensionale se încadrează în intervalul rezervat de după `OidMap::EXT_BASE`.

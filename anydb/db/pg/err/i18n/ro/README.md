# anydb_pg_err

Diagnostice PostgreSQL 19, directorul SQLSTATE, precum și metadatele tipurilor și funcțiilor încorporate partajate din `db/pg/*`.

## Structura modulelor

- `pg_err`: `PgDiag` este un pachet de diagnostice al conexiunii PostgreSQL, alias pentru `anydb_base::SqlDiag` partajat.
- `pg_err_gen`: generează constante SQLSTATE, nume de condiții și șabloane de mesaje, expunând `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` și `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` menține OID-urile din `pg_type` și OID-urile de tablou, fiind singura sursă a numerelor de tip PostgreSQL pentru întregul spațiu de lucru.
- `pg_type`: `PgTypeMeta` oferă în mod unificat pentru fiecare tip `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` și `typelem`, precum și maparea numelor de tipuri extinse și rezolvarea numelor de tipuri.
- `builtin`: tabelul complet al numelor de funcții încorporate, interogat în comun de către legător, descompunător și dicționarul `pg_proc`.

## Caracteristici

Caracteristicile implicite sunt goale. `errmsg-lookup` este activat doar când un instrument sau un test trebuie să caute invers șabloanele de mesaje PostgreSQL pe baza SQLSTATE; imaginile de producție nu includ implicit acest tabel:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadate de tip

`OidMap` și `PgTypeMeta` sunt partajate de `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` și `db/pg/sysview`. Rândurile din directorul `pg_type`, `typlen` din descrierile de rând și anunțurile de tipuri extinse din replicarea logică preiau toate valorile de aici, pentru a evita ca fiecare strat să-și mențină propriul tabel numeric.

Tipurile extinse acoperă `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` și `clob`; OID-urile pentru scalari și tablouri unidimensionale se află toate în intervalul rezervat de după `OidMap::EXT_BASE`.

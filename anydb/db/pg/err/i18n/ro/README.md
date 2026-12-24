# anydb_pg_err

Informații de diagnosticare PostgreSQL 19, catalog SQLSTATE, precum și metadatele tipurilor partajate și ale funcțiilor integrate din `db/pg/*`.

## Structura modulului

- `pg_err`: `PgDiag` este încărcătura de diagnosticare a conexiunii PostgreSQL, fiind un alias al `anydb_base::SqlDiag` partajat.
- `pg_err_gen`: constante SQLSTATE generate, denumiri de condiții și șabloane de mesaje; oferă `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` și `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` menține OID-urile și OID-urile de matrice din `pg_type`, servind drept sursă unică a numerelor de tip PostgreSQL în întregul spațiu de lucru.
- `pg_type`: `PgTypeMeta` furnizează uniform, pentru fiecare tip, valorile `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` și `typelem`, oferind de asemenea cartografierea denumirilor de tipuri extinse și rezolvarea denumirilor de tip.
- `builtin`: registru complet al denumirilor de funcții integrate, partajat de binder, deparser și dicționarul `pg_proc`.

## Funcționalități

Nicio funcționalitate nu este activată implicit. `errmsg-lookup` este activat doar când uneltele sau testele necesită căutarea inversă a șabloanelor de mesaje PostgreSQL prin SQLSTATE; imaginile de producție nu includ implicit această tabelă:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadate de tip

`OidMap` și `PgTypeMeta` sunt partajate de `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` și `db/pg/sysview`. Valorile `typlen` din liniile catalogului și ale descrierii liniei pentru `pg_type`, precum și declarațiile de tipuri extinse pentru replicarea logică, provin de aici, pentru a evita menținerea independentă a tabelelor de valori la fiecare nivel.

Tipurile extinse includ `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` și `clob`. OID-urile pentru scalare și matrice unidimensionale se află în intervalul rezervat imediat după `OidMap::EXT_BASE`.

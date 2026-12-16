# anydb_pg_err

Dijagnostika PostgreSQL 19, direktorij SQLSTATE te zajednički metapodaci o tipovima i ugrađenim funkcijama u `db/pg/*`.

## Struktura modula

- `pg_err`: `PgDiag` je dijagnostički podatak za PostgreSQL veze, s aliasom na zajednički `anydb_base::SqlDiag`.
- `pg_err_gen`: Generirane konstante SQLSTATE, nazivi uvjeta i predlošci poruka; izlaže `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` i `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` održava OID-ove i OID-ove nizova iz `pg_type`, služeći kao jedini izvor PostgreSQLovih brojeva tipova u cijelom radnom prostoru.
- `pg_type`: `PgTypeMeta` ujednačeno pruža `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` i `typelem` za svaki tip, a također nudi preslikavanja naziva ekstenzijskih tipova i rješavanje naziva tipova.
- `builtin`: Potpuna registracija naziva ugrađenih funkcija, koju dijele vezač, deparser i rječnik `pg_proc`.

## Značajke

Nijedna značajka nije omogućena zadano. `errmsg-lookup` omogućuje se samo kada alatu ili testu treba obrnuto pronaći PostgreSQLove predloške poruka prema SQLSTATE-u; produkcijske slike zadano ne sadrže ovu tablicu:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metapodaci o tipovima

`OidMap` i `PgTypeMeta` dijele `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` i `db/pg/sysview`. Vrijednosti `typlen` u retcima direktorija `pg_type` i opisima redova, kao i najave ekstenzijskih tipova za logičku replikaciju, sve se preuzimaju odavde kako bi se izbjeglo da svaki sloj održava vlastitu tablicu brojeva.

Ekstenzijski tipovi obuhvaćaju `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` i `clob`. OID-ovi skalara i jednodimenzionalnih nizova nalaze se u rezerviranom rasponu nakon `OidMap::EXT_BASE`.

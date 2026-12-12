# anydb_pg_err

PostgreSQL 19 dijagnostika, SQLSTATE katalog te zajednički metapodaci o tipovima i ugrađenim funkcijama iz `db/pg/*`.

## Struktura modula

- `pg_err`: `PgDiag` je dijagnostičko opterećenje PostgreSQL veze, simbolički naziv (alias) za zajednički `anydb_base::SqlDiag`.
- `pg_err_gen`: generirane SQLSTATE konstante, nazivi uvjeta i predloške poruka; javni API izlaže `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` i `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` održava OID-ove iz `pg_type` te OID-ove nizova i jedini je izvor PostgreSQL oznaka tipova za cijelo radno područje.
- `pg_type`: `PgTypeMeta` objedinjeno navodi `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` i `typelem` za svaki tip, te pruža preslikavanje naziva proširenih tipova i rezoluciju naziva tipova.
- `builtin`: cjelovita tablica naziva ugrađenih funkcija, koju zajednički koriste veznik, deparser i rječnik `pg_proc`.

## Značajke

Zadani skup značajki prazan je. `errmsg-lookup` uključuje se tek kad alat ili test treba po SQLSTATE-u pretražiti unazad predložak PostgreSQL poruke; produkcijska slika tu tablicu zadanom ne sadrži:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metapodaci o tipovima

`OidMap` i `PgTypeMeta` dijele `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` i `db/pg/sysview`. Redci kataloga `pg_type`, `typlen` iz opisa redaka te obavijesti o proširenim tipovima za logičku replikaciju preuzimaju se odatle, kako svaki sloj ne bi zasebno održavao vlastitu tablicu brojeva.

Prošireni tipovi obuhvaćaju `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` i `clob`; OID-ovi skalara i jednodimenzionalnih nizova nalaze se u rezerviranom rasponu iza `OidMap::EXT_BASE`.

# anydb_pg_err

Informacije o dijagnostici PostgreSQLa 19, katalog SQLSTATE-a te metapodaci o zajedničkim tipovima i ugrađenim funkcijama u `db/pg/*`.

## Struktura modula

- `pg_err`: `PgDiag` predstavlja dijagnostički payload za veze s PostgreSQLom; sinonim je za zajednički `anydb_base::SqlDiag`.
- `pg_err_gen`: Generirane konstante SQLSTATE-a, nazivi uvjeta i predloške poruka; pruža `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` i `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` održava OID-ove i OID-ove nizova iz `pg_type` te služi kao jedinstveni izvor PostgreSQLovih oznaka tipova u cijelom radnom području.
- `pg_type`: `PgTypeMeta` objedinjeno pruža `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` i `typelem` za svaki tip, kao i preslikavanje naziva proširenih tipova te razrješavanje naziva tipova.
- `builtin`: Potpuni registar naziva ugrađenih funkcija, koji dijele veznik, deparser i rječnik `pg_proc`.

## Funkcionalnosti

Zadano nije omogućena nijedna funkcionalnost. `errmsg-lookup` omogućuje se samo kada alat ili test treba obrnutim traženjem kroz SQLSTATE pronaći predloške poruka PostgreSQLa; produkcijske slike zadano ne sadrže ovu tablicu:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metapodaci o tipovima

`OidMap` i `PgTypeMeta` dijele `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` i `db/pg/sysview`. Vrijednosti `typlen` u retcima kataloga `pg_type` i njihovim opisima, kao i deklaracije proširenih tipova za logičku replikaciju, potječu odavde kako bi se izbjeglo da svaki sloj zasebno održava vlastite tablice vrijednosti.

Prošireni tipovi uključuju `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` i `clob`. OID-ovi skalarne vrijednosti i jednodimenzionalnih nizova nalaze se u rezerviranom rasponu iza `OidMap::EXT_BASE`.

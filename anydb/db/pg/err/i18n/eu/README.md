# anydb_pg_err

PostgreSQL 19 diagnostikoak, SQLSTATE direktorioa eta `db/pg/*`-ren azpiko mota partekatu eta funtzio eraikituren metadatuak.

## Moduluaren egitura

- `pg_err`: `PgDiag` PostgreSQL konexioen diagnostiko-pausua da, `anydb_base::SqlDiag` partekatuekin baliokidetsua.
- `pg_err_gen`: Sortutako SQLSTATE konstanteak, baldintza-izenak eta mezu-ereduak; `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` eta `lookup_errmsg_sqlstate` eskaintzen ditu.
- `oid`: `OidMap`-ek `pg_type`-ko OIDak eta array-OIDak mantentzen ditu, eta espazio osoan PostgreSQL moten zenbaki-iturri bakarra da.
- `pg_type`: `PgTypeMeta`-k mota bakoitzaren `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` eta `typelem` uniformeki eskaintzen ditu, hedapen-moten izen-baliokidetzak eta mota-izenen ebazpena ere barne.
- `builtin`: Funtzio eraikituren izenen erregistro osoa da, bindatzaileak, deskonposatzaileak eta `pg_proc` hiztegiak partekatzen dutena.

## Ezaugarriak

Ezaugarririk ez dago aktibatuta lehenetsita. `errmsg-lookup` tresna edo proba batek SQLSTATEren bidez PostgreSQL mezu-ereduak alderantziz bilatu behar dituenean bakarrik aktibatzen da; ekoizpen-irudiek ez dute taula hori lehenetsita dakarte:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Mota-metadatuak

`OidMap` eta `PgTypeMeta` `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` eta `db/pg/sysview` modulu guztiek partekatzen dituzte. `pg_type` direktorioko errenkadetan eta errenkada-deskrribapenetan agertzen diren `typlen` balioak, baita erreplikazio logikorako hedapen-moten iragarkiak ere, hemendik ateratzen dira, geruza bakoitzak bere zenbakizko taula propioa mantendu behar ez izateko.

Hedapen-motek `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` eta `clob` hartzen dituzte barne. Eskalarren eta dimentsio bakarreko arrayen OIDak `OidMap::EXT_BASE`-ren ondorengo erreserbatutako tartean daude.

# anydb_pg_err

PostgreSQL 19 diagnostiko-informazioa, SQLSTATE katalogoa, eta `db/pg/*` azpiko mota partekatuen eta funtzio integratuen metadatuak.

## Moduluaren egitura

- `pg_err`: `PgDiag` PostgreSQL konexioetako diagnostiko-karga da, eta `anydb_base::SqlDiag` partekatuaren aliasa da.
- `pg_err_gen`: sortutako SQLSTATE konstanteak, baldintza-izenak eta mezu-ereduak; `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` eta `lookup_errmsg_sqlstate` eskaintzen ditu.
- `oid`: `OidMap`-ek `pg_type`-tik datozkeen OIDak eta array-OIDak mantentzen ditu, lan-eremu osoan PostgreSQL moten zenbakien iturri bakartzat.
- `pg_type`: `PgTypeMeta`-k mota bakoitzerako `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` eta `typelem` bateratuz eskaintzen ditu, baita mota hedatuen izenen mapaketa eta mota-izenen deskonposizioa ere.
- `builtin`: funtzio integratuen izenen erregistro osoa, bindatzaileak, deskonposatzaileak eta `pg_proc` hiztegiak partekatzeko.

## Funtzioak

Lehenetsiz, ez da inolako funtziorik aktibatzen. `errmsg-lookup` tresnek edo testek SQLSTATE bidez PostgreSQL mezu-ereduak alderantziz bilatu behar dituztenean bakarrik aktibatzen da; ekoizpen-irudiek ez dute taula hau barne hartzen lehenetsiz:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Mota-metadatuak

`OidMap` eta `PgTypeMeta` `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` eta `db/pg/sysview`-ek partekatzen dituzte. `pg_type` katalogoko errenkaden eta errenkada-deskrizioetako `typlen` balioak, baita erreplikazio logikoaren mota-hedapen-deklarazioak ere, hemendik datoz, geruza bakoitzak bere balio-taulak mantendu behar ez izateko.

Mota hedatuek `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` eta `clob` hartzen dituzte barne. Eskalarren eta dimentsio bakarreko arrayen OIDak `OidMap::EXT_BASE`-ren ondorengo erreserbatutako tartean daude.

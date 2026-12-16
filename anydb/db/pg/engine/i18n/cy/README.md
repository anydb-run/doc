# anydb_pg_engine

Peiriant PostgreSQL 19 mewn-proses. Mae'n cydosod catalog, sesiwn, DDL, DML, rutinâu, cyflwr ail-lefel a phlaniad rhesymegol i fodiwl statig a gyriwir gan y gweinydd protocol gwifren.

## Y Broblem y Mae'n ei Datrys

Mae stac gweithrediad PostgreSQL yn llawer fwy na'r protocol gwifren ei hun. Mae cymysgu'r peiriant a'r gweinydd protocol mewn un crate haen-apliasiwn yn gorfodi peiriannau eraill i gysylltu'r parswr a'r gweithredydd hwn, ac yn chwyddo'r haen-apliasiwn nes ei bod yn anodd ei archwilio.

Mae'r crate hwn yn cadw dim ond ran peiriant PostgreSQL:

- Parhausdod catalog, catalog sefydliadol a chach disgrifwyr
- Gweithrediad sesiwn: y llwyfr llawn `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, rhannu, mynegai, ysgogwyr a rutinâu PL/pgSQL
- Cyflwr ail-lefel (HNSW, GIN, chwilio testun llawn, gollwng)
- Planiad rhesymegol dwyochrog a gwesteiwr estyniad plwgin

Mae Keyspace sy'n annibynnol ar brotocol, tanysgrifiad newid catalog, GC a chonfigiadau yn dod o [`anydb_runtime`](https://crates.io/crates/anydb_runtime); mae'r gweinydd protocol gwifren yn dod o `anydb_pg_server`.

## Defnydd

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

Mae `PgModule` yn cysylltu dilysuo sefydliadol go iawn, repligiad mewnbwn, allbwn `pgoutput` a mathau gweinydd protocol gwifren; mae'r haen-apliasiwn yn ei gofrestru'n uniongyrchol—dim angen stubiau rhagofynol.

## Nodweddion

- Dim nodweddion wedi'u galluogi: craidd y peiriant
- `mock`: yn galluogi efelychydd TiKV/PD mewn-proses ar gyfer profi ac atgyweirio nod-unigol
- `pg_abi`: yn cysylltu gwesteiwr estyniad C brodorol
- `builtin_all` a nodweddion estyniad unigol (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): yn galluogi estyniadau mewnol

Mae `mock` wedi'i eithyr o adeiladau rhyddhau.

# anydb_pg_engine

Peiriant PostgreSQL 19 o fewn y broses. Mae'n cyfuno catalog, sesiynau, DDL, DML, rhutlenni, cyflwr haen ddeuol a chollediad rhesymegol i ffurfio modwl statig y gall gweinydd protocol llinell ei yrru.

## Pa broblem yw hi'n ei datrys?

Mae stac gweithrediad PostgreSQL yn llawer mwy na'r protocol llinell ei hun. Mae cymysgu'r peiriant a'r gweinydd protocol mewn un pecyn haen aplication yn gorfod peiriannau eraill i gysylltu â'r parser a'r gweithredydd hyn, ac yn chwyddo'r haen aplication i radd sy'n ei gwneud hi'n anodd ei ailwerthuso.

Mae'r crate hwn yn cadw dim ond rhan peiriant PostgreSQL:

- Parhad catalog, catalog tenantiaid a chach disgrifiwyr
- Gweithrediad sesiwn ar hyd y gadwyn gyfan: `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, rhannu, mynegai, trowchynnau a rhutlenni PL/pgSQL
- Cyflwr haen ddeuol (HNSW, GIN, chwiliad testun llawn, sgrio'n)
- Collediad rhesymegol deugyfeiriadol a gwesteiwr estyniadau plwgin

Mae Keyspace annibynnol ar brotool, tanysgrifiadau newid catalog, GC a gynllunio yn dod o [`anydb_runtime`](https://crates.io/crates/anydb_runtime); mae'r gweinydd protocol llinell yn dod o `anydb_pg_server`.

## Sut i'w ddefnyddio

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

Mae `PgModule` yn rhwymo dilysiant tenant go iawn, collediad mewnbwn, allbwn `pgoutput` a mathau gweinydd protocol llinell; mae'r haen aplication yn cofrestru'n uniongyrchol, heb angen gweithrediad lleoli.

## Nodweddion

- Nodwedd wag: corff y peiriant
- `mock`: yn galluogi efelychydd TiKV/PD o fewn y broses, ar gyfer profi ac atgyweirio ar un peiriant
- `pg_abi`: yn cysylltu gwesteiwr estyniad C brodorol
- `builtin_all` a nodweddion estyniad unigol (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): yn galluogi estyniadau mewnol

Ni fydd `mock` yn cael ei gynnwys mewn adeiladau rhyddhau.

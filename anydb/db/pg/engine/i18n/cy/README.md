# anydb_pg_engine

Peiriant PostgreSQL 19 mewnblanedig. Mae'n integreiddio cyfeiriaduron, sesiynau, DDL, DML, rhutinâu, cyflyrau ail-lefel a chollediad rhesymegol yn un modiwl sefydlog a yrrir gan weinydd protocol llinell.

## Problemau a ddatrysir

Mae stac gweithrediad PostgreSQL yn llawer mwy na'r protocol llinell ei hun. Mae cymysgu'r peiriant a'r gweinydd protocol i'r un crate haen-apliasiwn yn gorfodi peirian eraill i gysylltu â'r parser a'r gweithredydd hwn hefyd, gan wneud y haen-apliasiwn yn chwyddo'n barhaus ac yn anodd ei harchwilio.

Nid yw'r crate hwn yn cadw ond rhan peiriant PostgreSQL:

- Parhad cyfeiriaduron, trefnu cyfeiriaduron a chachio disgriptorau
- Gweithrediad sesiwn: llynell lawn `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, rhannu, mynegai, trowch a rhutinâu PL/pgSQL
- Cyflyrau ail-lefel (HNSW, GIN, chwilio testun llawn, gorlifio)
- Planiad rhesymegol dwyochrog a gwesteiwr estyniad plwgin

Mae'r Keyspace annibynnol ar brotocol, tanysgrifiadau newid cyfeiriaduron, GC a chydaddasiadau yn dod o [`anydb_runtime`](https://crates.io/crates/anydb_runtime); mae'r gweinydd protocol llinell yn dod o `anydb_pg_server`.

## Defnydd

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

Mae `PgModule` yn cysylltu â dilysiad trefnol go iawn, collediad mewnbwn, allbwn `pgoutput` a mathau gweinydd protocol llinell; gall y haen-apliasiwn gofrestru'n uniongyrchol — heb fod angen cod sbw.

## Nodweddion

- Heb nodweddion wedi'u hanrhuddio: craidd y peiriant
- `mock`: Anrhuddio efelychydd TiKV/PD mewnblanedig, ar gyfer profi a dadwario nod unigol
- `pg_abi`: yn cysylltu gwesteiwr estyniad C brodorol
- `builtin_all` a nodweddion estyniad unigol (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Anrhuddio estyniadau mewnol

Caiff `mock` ei eithrio mewn adeiladau rhyddhau.

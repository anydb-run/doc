# anydb_pg_engine

Inn í ferlinu vinnandi PostgreSQL 19 vélmælir. Hún sameinar skrárskrá, sess, DDL, DML, aðgerðir, annars stigs ástand og rökfræðilega endursölu í kyrra einingu sem stýrist af netmótþjóninum.

## Vandamálið sem hún leysir

Útfærslustakkur PostgreSQL er mun meiri en netmótið sjálft. Að blanda vélni og netmótþjóninum saman í eina forritslagseiningu (crate) þvingar aðrar vélnir til að tengja þennan greinara og útfærsluþátt, og þyngir forritslagið svo mikið að erfitt verður að yfirfara það.

Þessi eining (crate) varðveitir aðeins hluta PostgreSQL-vélnar:

- Varanleg skrárskrá, samtakaskrá og lýsingagrunnur
- Sessútfærsla: heildarferlið `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, skipting, vísar, atvik og PL/pgSQL-aðgerðir
- Annars stigs ástand (HNSW, GIN, fulltextaleit, spill)
- Tvíhliða rökfræðileg endursala og gestgjafi viðbótarviðmóts

Netmótsháð Keyspace, áskrift að breytingum á skrárskrá, ruslsöfnun (GC) og stillingar koma úr [`anydb_runtime`](https://crates.io/crates/anydb_runtime); netmótþjónninn kemur úr `anydb_pg_server`.

## Notkun

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` tengir saman raunverulega samtakavottun, innkomandi endursölu, `pgoutput`-útgang og netmótþjónstegundir; forritslagið skráir hana beint — engin staðgengilshúsnæði þarf.

## Eiginleikar

- Engir eiginleikar virkjaðir: kjarni vélnar
- `mock`: virkjar inn í ferlinu TiKV/PD-hermi fyrir prófanir og einhnútalega villuleit
- `pg_abi`: tengir innbyggðan C-viðbótargestgjafann
- `builtin_all` og einstakir viðbótar-eiginleikar (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): virkja innbyggðar viðbætur

`mock` er útilokað úr útgáfubyggingum.

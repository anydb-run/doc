# anydb_pg_engine

Innbyggður PostgreSQL 19 vélbúnaður. Hann sameinar möppur, sessa, DDL, DML, aðgerðir, aukastöðu og rökfræðilega endurtekningu í eina kyrrstæða einingu sem línuprótókolluþjóni knýir.

## Vandamál sem leyst eru

Framkvæmdastackurinn í PostgreSQL er mun umfangsmekri en línuprótókillinn sjálfur. Ef vélbúnaður og prótókolluþjónur eru blandaðir saman í sama forritunarlagscrate, eru aðrir vélbúnaðir skyldum að tengjast þessum greinara og framkvæmdara, sem veldur því að forritunarlagið stækkar stöðugt og verður erfiðara að yfirfara.

Þetta crate varðveitir aðeins PostgreSQL-vélbúnaðarhlutann:

- Varanleg geymsla möppu, skipulag möppu og skyndiminni lýsinga
- Framkvæmd sessa: heildstæð `parser -> plan -> exec -> sysview -> gen` vinnslulína
- DDL, DML, skipting, vísar, atvik og PL/pgSQL-aðgerðir
- Aukastöður (HNSW, GIN, textaleit, ofrgögn)
- Tvíhliða rökfræðileg endursala og gestgjafi viðbótarviðmóts

Prótókólóháð Keyspace, áskriftir að breytingum á möppum, GC og stillingar koma úr [`anydb_runtime`](https://crates.io/crates/anydb_runtime); línuprótókolluþjóninn kemur úr `anydb_pg_server`.

## Notkun

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` tengist raunverulegri samtakavottun, innkomandi endurtekningu, `pgoutput`-útgangi og gerðum línuprótókolluþjóna; forritunarlagið getur skráð það beint — án þess að þurfa staðgengilskóða.

## Eiginleikar

- Engin eiginleiki virkjaður: kjarni vélbúnaðarins
- `mock`: virkjar innbyggðan TiKV/PD-hermi fyrir prófanir og einhnútskönnun
- `pg_abi`: tengir innbyggðan C-viðbótargestgjafann
- `builtin_all` og hver einstakur viðbótarbúnaðareiginleiki (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): virkjar innbyggða viðbótarbúnað

`mock` er útilokað úr útgáfubyggingum.

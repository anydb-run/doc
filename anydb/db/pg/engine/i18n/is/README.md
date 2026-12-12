# anydb_pg_engine

PostgreSQL 19-vél í ferli. Hún sameinar mappur, sessa, DDL, DML, aðgerðir, ástand á öðru lagi og rökfræðilega afritun í kyrra einingu sem línuprótóki-server getur rekið.

## Hvaða vandamál leysir þetta

Keyrslustakkur PostgreSQL er mun meiri en línuprótókið sjálft. Ef vélin og prótókollserverinn eru settir saman í einn pakka á forritunarlaginu, neyðist önnur vélar til að tengjast þessum greinara og keyrslukerfi, og forritunarlagið þenjast út svo mikið að erfitt er að yfirfara það.

Þessi crate varðveitir aðeins PostgreSQL-vélarhlutann:

- Varanleg geymsla mappukerfis, leigjendamappur og skilgreiningargrunnur
- Heildarkeðja sesskeyrslu: `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, skipting, vísar, atvik og PL/pgSQL-aðgerðir
- Ástand á öðru lagi (HNSW, GIN, textaleit, spill á disk)
- Rökfræðileg afritun í báðum stefnum og hýsi fyrir viðbótaviðmót

Prótóki-óháð Keyspace, áskriftir að breytingum á mappum, GC og stillingar koma úr [`anydb_runtime`](https://crates.io/crates/anydb_runtime); línuprótóki-serverinn kemur úr `anydb_pg_server`.

## Notkun

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` tengir raunverulega leigjendavottun, innkomandi afritun, `pgoutput`-útgang og tegund línuprótóki-servers; forritunarlagið skráir þetta beint án staðgengilsútfærslu.

## Eiginleikar

- Enginn eiginleiki: vélin sjálf
- `mock`: Virkjar innbyggðan TiKV/PD-hermi fyrir prófanir og einnótsaðgerðir
- `pg_abi`: Tengist innbyggðu C-útvíkkunarhýsi
- `builtin_all` og einstakar útvíkkunareiginleikar (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): virkja innbyggðar útvíkkanir

`mock` kemur ekki með í útgáfubyggingum.

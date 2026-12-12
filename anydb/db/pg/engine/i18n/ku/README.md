# anydb_pg_engine

Motorê PostgreSQL 19 ê hundirî pêvajoyê ye. Ew peldank, rûniştin, DDL, DML, rutin, rewşa qata duyemîn û kopîkirina lojîkî kom dike û vediguherîne modulekî statîk ku ji aliyê servera protokola xêzî ve tê ajotin.

## Ew kîjan pirsgirêkê çareser dike?

Stacka pêkanînê ya PostgreSQL ji protokola xêzî bi xwe gelek mezintir e. Girêdana motorê û servera protokolê di paketeke qata sepandinê de, motorên din neçar dike ku bi vê analîzer û pêkînerê re girêdanê bikin, her wiha qata sepandinê ewqas mezin dibe ku kontrolkirina wê dijwar dibe.

Ev crate tenê beşa motora PostgreSQL diparêze:

- Parastina domdar a peldankan, peldankên kirêkaran û depoya desenderan
- Pêkanîna rûniştinê ya tevahî rêça `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, parçekirin, indeks, trigger û rutinên PL/pgSQL
- Rewşa qata duyemîn (HNSW, GIN, lêgerîna tevahî-tekstê, berdan)
- Kopîkirina lojîkî ya herdualî û hosteya berfirehkirinên pîlan

Keyspace-ya bêalîgir a protokolê, aboneya guhertinên peldankan, GC û mîheng ji [`anydb_runtime`](https://crates.io/crates/anydb_runtime) tên; servera protokola xêzî ji `anydb_pg_server` tê.

## Awayê bikaranînê

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` nasnameya kirêkarê rastîn, kopîkirina têketinê, derketina `pgoutput` û cureyên servera protokola xêzî girêdide; qata sepandinê rasterast tomar dike, bêyî pêdiviya pêkanînên cihgir.

## Taybetmendî

- Bê taybetmendî: bingeha motorê
- `mock`: simulatorka TiKV/PD ya hundirî pêvajoyê çalak dike, ji bo ceribandin û debugkirina li ser makîneyeke tenê
- `pg_abi`: hosteya berfirehkirinên C yên xwezayî girêdide
- `builtin_all` û taybetmendiyên berfirehkirinên takekesî (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): berfirehkirinên hundirîn çalak dike

`mock` di avakirina belavkirinê de nayê xistin.

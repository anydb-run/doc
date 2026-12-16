# anydb_pg_engine

Motora PostgreSQL 19 ya di nav pêvajoyê de. Ew katalog, rûniştin, DDL, DML, rutin, rewşa asta duyemîn û replîkasyona lojîkî di moduleke statîk de kom dike ku ji aliyê servera protokola têlê ve tê ajotin.

## Pirsgirêka ku ew çareser dike

Stacka pêkanînê ya PostgreSQL ji protokola têlê bi xwe gelek mezintir e. Têkelkirina motorê û servera protokolê di crateyekê yekgirê ya qata sepandinê de motorên din neçar dike ku ev parser û pêkanîner bi xwe re girêdin û qata sepandinê ewqas mezin dike ku kontrolkirina wê dijwar dibe.

Ev crate tenê beşa motora PostgreSQL diparêze:

- Parastina katalogê, kataloga organîzasyonê û cachea deskriptoran
- Pêkanîna rûniştinê: tevahiya rêza `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, parçekirin, indeks, trigger û rutinên PL/pgSQL
- Rewşa asta duyemîn (HNSW, GIN, lêgerîna tevahî-tekstê, spill)
- Replîkasyona lojîkî ya herdualî û hostê berfirehkirina pluginan

Keyspace-ya bêalîgir a protokolê, aboneya guhertinên katalogê, GC û mîheng ji [`anydb_runtime`](https://crates.io/crates/anydb_runtime) tên; servera protokola têlê jî ji `anydb_pg_server` tê.

## Bikaranîn

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` rastkirina nasnameyê ya organîzasyonê, replîkasyona têketinê, derketina `pgoutput` û cureyên servera protokola têlê bi hev ve girêdide; qata sepandinê wê rasterast qeyd dike—tu stubên cihgir ne hewce ne.

## Taybetmendî

- Tu taybetmendî nehatine çalak kirin: bingeha motorê
- `mock`: simûlatora TiKV/PD ya di nav pêvajoyê de ji bo ceribandin û debugkirina yek-girê çalak dike
- `pg_abi`: hostê berfirehkirina C ya xwezayî girêdide
- `builtin_all` û taybetmendiyên berfirehkirinê yên takekesî (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): berfirehkirinên hundirîn çalak dike

`mock` ji buildên weşanê tê derxistin.

# anydb_pg_engine

Motora PostgreSQL 19 a entegre. Ew pirtûkxaneyê, civîn, DDL, DML, prosedûr, rewşa duyemîn û kopîkirina lojîkî di moduleke statîk de yek dike ku ji aliyê servera protokola xêzî ve tê ajotin.

## Pirsgirêkên ku tên çareserkirin

Stacka pêkanînê ya PostgreSQL ji protokola xêzî bi xwe gelek mezintir e. Heke motor û servera protokolê di heman crate-a qata sepandinê de bên tevlihev kirin, motorên din jî neçar dimînin ku bi vê analîzer û pêkînerê ve bên girêdan; qata sepandinê jî her ku diçe fireh dibe û revîkirina wê dijwar dibe.

Ev crate tenê beşa motora PostgreSQL diparêze:

- Parastina domdar a pirtûkxaneyan, rêxistina pirtûkxaneyan û pêşkêşxaneya deskriptoran
- Pêkanîna civînê: xeta pêkanînê ya temam a `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, parçebandin, indeks, trigger û prosedûrên PL/pgSQL
- Rewşa duyemîn (HNSW, GIN, lêgerîna tevahî-tekstê, spill)
- Replîkasyona lojîkî ya herdualî û hostê berfirehkirina pluginan

Keyspace-ya serbixwe ji protokolê, aboneya guhertinên pirtûkxaneyan, GC û mîheng ji [`anydb_runtime`](https://crates.io/crates/anydb_runtime) tên; servera protokola xêzî ji `anydb_pg_server` tê.

## Bikaranîn

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` bi rastbîrkirina rêxistinê, kopîkirina têketinê, derketina `pgoutput` û cureyên servera protokola xêzî ve tê girêdan; qata sepandinê dikare rasterast qeyde bike—bêyî kodê cihgir.

## Taybetmendî

- Taybetmendî nehatine çalak kirin: bingeha motorê
- `mock`: Simulatoreke entegre ya TiKV/PD çalak dike, ji bo ceribandin û debugkirina yek nod
- `pg_abi`: hostê berfirehkirina C ya xwezayî girêdide
- `builtin_all` û taybetmendiyên berfirehkirinê yên serbixwe (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): berfirehkirinên hundirîn çalak dike

`mock` di avakirina belavkirinê de tê devijandin.

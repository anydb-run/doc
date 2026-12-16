# anydb_pg_engine

Enginei ya PostgreSQL 19 ya ndani ya programu. Inajumlisha katalogi, kikao, DDL, DML, taratibu, hali ya daraja la pili, na uigaji wa kimantiki katika moduli tuli inayoelekezwa na seva ya protokoli ya waya.

## Tatizo Inaliosuluhisha

Stack ya utekelezaji ya PostgreSQL ni kubwa zaidi kuliko protokoli ya waya yenyewe. Kuchanganya enginei na seva ya protokoli katika crate moja ya tabaka la programu hualizima enginei nyingine kufunga na parser na executor hii, na kuongeza ukubwa wa tabaka la programu hadi kiwango cha kutokuwa rahisi kukagua.

Crate hii huhifadhi sehemu ya enginei ya PostgreSQL pekee:

- Uhifadhi wa katalogi, katalogi ya shirika, na cache ya maelezo
- Utekelezaji wa kikao: mtoleo kamili wa `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, ugawaji, indeksi, triggers, na taratibu za PL/pgSQL
- Hali ya daraja la pili (HNSW, GIN, utafutaji wa maandishi yote, spill)
- Uigaji wa kimantiki wa pande mbili na mahali pa upanuzi wa plugin

Keyspace isiyotegemea protokoli, usajili wa mabadiliko ya katalogi, GC, na usanidi hutoka kwa [`anydb_runtime`](https://crates.io/crates/anydb_runtime); seva ya protokoli ya waya hutoka kwa `anydb_pg_server`.

## Matumizi

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` hufunganya uthibitishaji halisi wa shirika, uigaji wa kuingia, `pgoutput` wa kutoka, na aina za seva ya protokoli ya waya; tabaka la programu hurejista moja kwa moja—hakuna stub za mbadala zinazohitajika.

## Sifa

- Hakuna sifa zilizowashwa: kiini cha enginei
- `mock`: huwezesha simuleta ya TiKV/PD ya ndani ya programu kwa ajili ya ujaribani na utatuzi wa hitilafu kwenye nodi moja
- `pg_abi`: hufunga mahali pa upanuzi wa C asili
- `builtin_all` na sifa za upanuzi binafsi (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): huwezesha upanuzi uliojengwa ndani

`mock` haijumuishwi katika majengo ya toleo.

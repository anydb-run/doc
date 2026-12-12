# anydb_pg_engine

PostgreSQL 19 procesa dzinējs. Tas saliek katalogus, sesijas, DDL, DML, procedūras, otrā līmeņa stāvokli un loģisko replikāciju statiskā modulī, ko vadās līnijas protokola serveris.

## Kādu problēmu tas atrisina

PostgreSQL izpildes steks ir ievērojami lielāks par pašu līnijas protokolu. Ja dzinēju un protokola serveri sajauc vienā lietojumprogrammas slāņa paketē, citi dzinēji tiks piespiesti piesaistīt šo parsētāja un izpildītāja kopumu, savukārt lietojumprogrammas slānis izpleties tik ļoti, ka to kļūst grūti pārbaudīt.

Šajā crate saglabāts tikai PostgreSQL dzinēja daļa:

- Katalogu noturīgā glabāšana, īrnieku katalogi un deskriptoru kešatmiņa
- Sesijas pilnā izpildes ķēde: `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, šķirošana, indeksi, trigeri un PL/pgSQL procedūras
- Otrā līmeņa stāvoklis (HNSW, GIN, pilnteksta meklēšana, izplūde)
- Divvirzienu loģiskā replikācija un spraudņu paplašinājumu hosts

No protokola neatkarīgais Keyspace, katalogu izmaiņu abonementi, GC un konfigurācija nāk no [`anydb_runtime`](https://crates.io/crates/anydb_runtime); līnijas protokola serveris nāk no `anydb_pg_server`.

## Lietošanas veids

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` piesaista reālu īrnieku autentifikāciju, ienākošo replikāciju, `pgoutput` izeju un līnijas protokola servera tipu; lietojumprogrammas slānis to reģistrē tieši, aizstājējimplementācijas nav nepieciešamas.

## Funkcijas

- Tukša funkcija: dzinēja pamatdaļa
- `mock`: iespējo procesā darbojošos TiKV/PD simulatoru testēšanai un atkļūdošanai uz vienas mašīnas
- `pg_abi`: piesaista vietējo C paplašinājumu hostu
- `builtin_all` un atsevišķi paplašinājuma slēdzeņi (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): iespējo iebūvētos paplašinājumus

`mock` netiek iekļauts izlaides būvē.

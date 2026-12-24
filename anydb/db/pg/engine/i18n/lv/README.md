# anydb_pg_engine

Iegultais PostgreSQL 19 dzinējs. Tas apvieno katalogus, sesijas, DDL, DML, procedūras, sekundāro stāvokli un loģisko replikāciju vienā statiskā modulī, ko darbina līnijas protokola serveris.

## Atrisināmās problēmas

PostgreSQL izpildes steks ir daudz apjomīgāks par pašu līnijas protokolu. Ja dzinējs un protokola serveris tiek iekļauti vienā un tajā pašā lietojumprogrammu slāņa crate, citiem dzinējiem būs jāsaistās ar šo parsētāju un izpildītāju, izraisot nebeidzamu lietojumprogrammu slāņa paplašināšanos un apgrūtinot auditēšanu.

Šis crate saglabā tikai PostgreSQL dzinēja daļu:

- Katalogu noturīga glabāšana, katalogu organizēšana un deskriptoru kešatmiņa
- Sesijas izpilde: pilnīga `parser -> plan -> exec -> sysview -> gen` apstrādes līnija
- DDL, DML, nodalījumi, indeksi, trigeri un PL/pgSQL procedūras
- Sekundārais stāvoklis (HNSW, GIN, pilnteksta meklēšana, pārplūšana)
- Divvirzienu loģiskā replikācija un spraudņu paplašinājumu tvertne

Ar protokolu nesaistītie Keyspace, katalogu izmaiņu abonementi, GC un konfigurācija ir pārņemti no [`anydb_runtime`](https://crates.io/crates/anydb_runtime); līnijas protokola serveris ir no `anydb_pg_server`.

## Lietošana

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` nodrošina piekļuvi reālai organizācijas autentifikācijai, ienākošajai replikācijai, `pgoutput` izejai un līnijas protokola servera tipiem; lietojumprogrammu slānis to var reģistrēt tieši — nav nepieciešams stuba kods.

## Funkcijas

- Neviena funkcija nav iespējota: dzinēja pamatdaļa
- `mock`: iespējo iegulto TiKV/PD emulatoru testēšanai un viena mezgla atkļūdošanai
- `pg_abi`: piesaista vietējo C paplašinājumu tvertni
- `builtin_all` un atsevišķās paplašinājumu funkcijas (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): iespējo iebūvētos paplašinājumus

`mock` tiek izslēgts izlaidības būvējumos.

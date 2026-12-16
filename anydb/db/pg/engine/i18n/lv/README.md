# anydb_pg_engine

Procesā darbojošies PostgreSQL 19 dzinējs. Tas apvieno katalogu, sesiju, DDL, DML, rutīnas, otrā līmeņa stāvokli un loģisko replikāciju statiskā modulī, ko vadām ar pārsūtēšanas protokola serveri.

## Atrisinājamā problēma

PostgreSQL izpildes steks ir ievērojami lielāks par pašu pārsūtēšanas protokolu. Dzinēja un protokola servera apvienošana vienā lietojumslāņa modulī liek citiem dzinējiem piesaistīt šo parsētāju un izpildītāju, kā arī izpleš lietojumslāni līdz pakāpei, kad to kļūst grūti auditēt.

Šis modulis saglabā tikai PostgreSQL dzinēja daļu:

- Kataloga noturība, organizācijas katalogs un deskriptoru kešatmiņa
- Sesijas izpilde: pilnā `parser -> plan -> exec -> sysview -> gen` darbplūsma
- DDL, DML, šķirošana, indeksi, trigeri un PL/pgSQL rutīnas
- Otrā līmeņa stāvoklis (HNSW, GIN, pilnteksta meklēšana, datu izmešana)
- Divvirzienu loģiskā replikācija un spraudņu paplašinājumu tvertne

Protokola neatkarīgie Keyspace, kataloga izmaiņu abonēšana, GC un konfigurācija nāk no [`anydb_runtime`](https://crates.io/crates/anydb_runtime); pārsūtēšanas protokola serveris nāk no `anydb_pg_server`.

## Lietošana

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` pieslēdz reālu organizācijas autentifikāciju, ienākošo replikāciju, `pgoutput` izejošo replikāciju un pārsūtēšanas protokola servera tipus; lietojumslānis to reģistrē tieši — aizstājējstubs nav nepieciešami.

## Funkcijas

- Nekādas funkcijas nav iespējotas: dzinēja pamatmodulis
- `mock`: iespējo procesā darbojošos TiKV/PD simulatoru testēšanai un viena mezgala atkļūdošanai
- `pg_abi`: piesaista vietējo C paplašinājumu tvertni
- `builtin_all` un atsevišķi paplašinājumu funkcijas (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): iespējo iebūvētos paplašinājumus

`mock` tiek izslēgts izlaidījuma būvējumos.

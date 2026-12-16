# anydb_pg_engine

Įterptasis „PostgreSQL 19" variklis. Jis sujungia katalogą, sesiją, DDL, DML, procedūras, antrojo lygio būseną ir loginį replikavimą į statinį modulį, kurį valdo laidinio protokolo serveris.

## Išsprendžiama problema

„PostgreSQL" vykdymo krūva yra žymiai didesnė nei pats laidinis protokolas. Sujungus variklį ir protokolo serverį į vieną programinės įrangos sluoksnio modulį, kiti varikliai priverčiai susieti šį analizatorių ir vykdytuvą, o programinės įrangos sluoksnis išsipučia iki tokių matų, kad tampa sunku jį tikrinti.

Šis modulis išlaiko tik „PostgreSQL" variklio dalį:

- Katalogo išsaugojimas, organizacijos katalogas ir deskriptorių talpykla
- Sesijos vykdymas: visas `parser -> plan -> exec -> sysview -> gen` konvejeris
- DDL, DML, skaidymas, indeksai, trigeriai ir PL/pgSQL procedūros
- Antrojo lygio būsena (HNSW, GIN, visatekstė paieška, duomenų išpylimas)
- Dvikryptis loginis replikavimas ir papildinių plėtros priegloba

Protokolo nepriklausomas „Keyspace", katalogo pakeitimų prenumerata, šiukšlių rinkimas ir konfigūracija gaunami iš [`anydb_runtime`](https://crates.io/crates/anydb_runtime); laidinio protokolo serveris – iš `anydb_pg_server`.

## Naudojimas

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` prijungia tikrąją organizacijos autentifikaciją, įeinantį replikavimą, `pgoutput` išeinantį kanalą ir laidinio protokolo serverio tipus; programinės įrangos sluoksnis jį registruoja tiesiogiai – vietoje užimtų stubų nereikia.

## Funkcijos

- Nė viena funkcija neįjungta: variklio branduolys
- `mock`: įjungia įterptąjį TiKV/PD imitatorių testavimui ir vieno mazgo derinimui
- `pg_abi`: susieja vietinį C plėtros prieglobą
- `builtin_all` ir atskiros papildinių funkcijos (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): įjungia integruotus papildinius

`mock` neįtraukiama į išleidimo kompiliacijas.

# anydb_pg_engine

Įterptasis PostgreSQL 19 variklis. Jis sujungia katalogus, sesijas, DDL, DML, procedūras, antrinius būsenos duomenis ir loginį kopijavimą į vieną statinį modulį, varomą linijinio protokolo serverio.

## Išspręstos problemos

PostgreSQL vykdymo krūva yra žymiai didesnė už patį linijinį protokolą. Sujungus variklį su protokolo serveriu tame pačiame programinio sluoksnio crate, kiti varikliai būtų priversti susieti šį analizatorių ir vykdytuvą, todėl programinis sluoksnis nuolat didėtų ir jį būtų sunku audituoti.

Šiame crate palikta tik PostgreSQL variklio dalis:

- Katalogų išsaugojimas, katalogų organizavimas ir deskriptorių talpykla
- Sesijų vykdymas: visiška `parser -> plan -> exec -> sysview -> gen` grandinė
- DDL, DML, skaidymas, indeksai, trigeriai ir PL/pgSQL procedūros
- Antriniai būsenos duomenys (HNSW, GIN, visatekstė paieška, išpylimas)
- Dvikryptis loginis replikavimas ir papildinių plėtros priegloba

Nuo protokolo nepriklausomas Keyspace, katalogų pakeitimų prenumerata, šiukšlių rinkimas (GC) ir konfigūracija perimami iš [`anydb_runtime`](https://crates.io/crates/anydb_runtime); linijinio protokolo serveris – iš `anydb_pg_server`.

## Naudojimas

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` integruoja tikrą organizacijos autentifikaciją, įeinantį kopijavimą, `pgoutput` išeinantį ryšį ir linijinio protokolo serverio tipus; programinis sluoksnis gali juos registruoti tiesiogiai – papildomo stubo kodo nereikia.

## Funkcijos

- Nė viena funkcija neįjungta: pagrindinis variklio branduolys
- `mock`: įjungia įterptą TiKV/PD emuliatorių testavimui ir vieno mazgo derinimui
- `pg_abi`: susieja vietinį C plėtros prieglobą
- `builtin_all` ir atskiros plėtinių funkcijos (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): įjungia įskieptus plėtinius

`mock` išleidimo kompiliacijoje neįtraukiamas.

# anydb_pg_engine

In-procesio PostgreSQL 19 variklis. Jis surenka katalogą, sesijas, DDL, DML, rutinas, antrinio lygio būseną ir loginį kopijavimą į statinį modulį, valdomą laidinio protokolo serverio.

## Kokios problemos jis sprendžia

PostgreSQL vykdymo grandinė yra žymiai didesnė už patį laidinio protokolo kanalą. Variklio ir protokolo serverio sujungimas vienoje programų sluoksnio pakuotėje priveria kitus variklius siekti šiuos parserius ir vykdyklius, o patį programų sluoksnį padaro per didelį, kad jį būtų galima apžiūrėti.

Šiame krate išlaikoma tik PostgreSQL variklio dalis:

- katalogo išsaugojimas, nuomininkų katalogas ir deskriptorių talpykla
- sesijos `parser -> plan -> exec -> sysview -> gen` visos grandinės vykdymas
- DDL, DML, dalijimas, indeksai, triggeriai ir PL/pgSQL rutinos
- antrinio lygio būsenos (HNSW, GIN, visadalinė teksto paieška, persiuncimas)
- dvišalis loginis kopijavimas ir įskiepių plėtremių priimtukas

Protokolo nepriklausoma Raktų erdvė, katalogo pokyčių prenumerata, GC ir konfigūracija gaunami iš [`anydb_runtime`](https://crates.io/crates/anydb_runtime); laidinio protokolo serveris – iš `anydb_pg_server`.

## Naudojimas

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` sujungia tikrąjį nuomininkų tapatybės patvirtinimą, įeinantį kopijavimą, `pgoutput` išeinantį srautą ir laidinio protokolo serverio tipus; programų sluoksnis registruojamas tiesiogiai, be tuščių įgyvendinimų.

## Funkcionalumai

- Tuščias funkcionalumas: variklio pagrindas
- `mock`: įjungia in-proceso TiKV/PD imitatorių, skirtą testavimui ir vieno mazgo derinimui
- `pg_abi`: sieja natyvinių C plėtremių priimtuką
- `builtin_all` ir atskiros plėtremių funkcionalumai (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): įjungia įgultas plėtremes

`mock` nesiejamas su išleisto suradymo versija.

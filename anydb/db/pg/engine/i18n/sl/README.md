# anydb_pg_engine

Vgrajeni pogonski mehanizem PostgreSQL 19. Katalog, seje, DDL, DML, rutine, stanje druge stopnje in logično replikacijo združuje v statični modul, ki ga poganja strežnik žičnega protokola.

## Reševana težava

Izvršilni naložek PostgreSQLa je veliko širši od samega žičnega protokola. Združitev pogonskega mehanizma in strežnika protokola v eno samo gradivo aplikacijske plasti druge pogonske mehanizme prisili k povezovanju tega parserja in izvrševalnika ter raznese aplikacijsko plast do točke, ko postane težko pregledljiva.

To gradivo ohranja le del, ki pripada pogonskemu mehanizmu PostgreSQL:

- Vzdrževanje kataloga, katalog organizacije in predpomnilnik deskriptorjev
- Izvrševanje sej: celotna veriga `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, razdeljevanje, indeksi, sprožilci in rutine PL/pgSQL
- Stanje druge stopnje (HNSW, GIN, polno besedilno iskanje, izpust)
- Dvosmerna logična replikacija in gostitelj vtičnih razširitev

Protokolsko neodvisni Keyspace, naročnina na spremembe kataloga, GC in konfiguracija izvirajo iz [`anydb_runtime`](https://crates.io/crates/anydb_runtime); strežnik žičnega protokola pa iz `anydb_pg_server`.

## Uporaba

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` poveže resnično preverjanje pristnosti organizacije, vhodno replikacijo, izhodni `pgoutput` in tipe strežnika žičnega protokola; aplikacijska plast ga registrira neposredno – predhodne ovojnice niso potrebne.

## Značilnosti

- Brez vklopljenih značilnosti: jedro pogonskega mehanizma
- `mock`: omogoča simulator TiKV/PD v procesu za testiranje in odpravljanje napak na enem vozlišču
- `pg_abi`: poveže gostitelja izvornih razširitev v C
- `builtin_all` in posamezne značilnosti razširitev (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): omogočijo vgrajene razširitve

`mock` je izključen iz različic za izdajo.

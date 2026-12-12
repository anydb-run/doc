# anydb_pg_engine

Procesni mehanik PostgreSQL 19. Kataloge, seje, DDL, DML, rutine, stanje drugega nivoja in logično replikacijo združi v statične module, ki jih poganja strežnik linijskega protokola.

## Katero težavo rešuje

Izvršilna veriga PostgreSQLa je bistveno večja od samega linijskega protokola. Mehanik in strežnik protokola v istem paketu aplikacijske plasti prisilita druge mehanike k povezovanju tega parserja in izvrševalnika ter aplikacijsko plast napuhtata do meje, ko pregledovanje postane težavno.

Ta crate ohranja le del mehanika PostgreSQL:

- Trajno shranjevanje katalogov, katalogi najemnikov in predpomnilnik deskriptorjev
- Izvedba seje po celotni verigi `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, particioniranje, indeksi, sprožilci in rutine PL/pgSQL
- Stanje drugega nivoja (HNSW, GIN, polno besedilno iskanje, izpis)
- Dvosmerna logična replikacija in gostitelj razširitev vtičnikov

Protokolsko neodvisni Keyspace, naročila na spremembe katalogov, GC in konfiguracija izvirajo iz [`anydb_runtime`](https://crates.io/crates/anydb_runtime); strežnik linijskega protokola pa iz `anydb_pg_server`.

## Uporaba

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` poveže resnično avtentikacijo najemnikov, vhodno replikacijo, izhodni `pgoutput` in vrsto strežnika linijskega protokola; aplikacijska plast ga registrira neposredno, brez potrebe po nadomestni implementaciji.

## Značilnosti

- Brez značilnosti: samo jedro mehanika
- `mock`: omogoči procesni simulator TiKV/PD za testiranje in odpravljanje napak na eni napravi
- `pg_abi`: poveže gostitelja izvornih razširitev v C
- `builtin_all` in posamezne značilnosti razširitev (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): omogoči vgrajene razširitve

`mock` se ne vključi v objavljene gradnje.

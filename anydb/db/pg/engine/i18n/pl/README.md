# anydb_pg_engine

Silnik PostgreSQL 19 działający wewnątrz procesu. Łączy katalog, sesję, DDL, DML, procedury, stan drugiego poziomu oraz replikację logiczną w statyczny moduł sterowany przez serwer protokołu sieciowego.

## Rozwiązywany problem

Stos wykonawczy PostgreSQL jest znacznie większy niż sam protokół sieciowy. Włączenie silnika i serwera protokołu do jednej skrzynki warstwy aplikacji zmusza inne silniki do linkowania tego parsera i wykonawcy oraz powoduje rozrost warstwy aplikacji do stopnia utrudniającego audyt.

Niniejsza skrzynka zawiera wyłącznie część silnika PostgreSQL:

- Trwałość katalogu, katalog organizacji oraz pamięć podręczna deskryptorów
- Wykonywanie sesji: pełny potok `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partycjonowanie, indeksy, wyzwalacze oraz procedury PL/pgSQL
- Stan drugiego poziomu (HNSW, GIN, wyszukiwanie pełnotekstowe, spill)
- Dwukierunkowa replikacja logiczna oraz host rozszerzeń wtyczkowych

Niezależne od protokołu Keyspace, subskrypcja zmian katalogu, GC oraz konfiguracja pochodzą z [`anydb_runtime`](https://crates.io/crates/anydb_runtime); serwer protokołu sieciowego pochodzi z `anydb_pg_server`.

## Użycie

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` konfiguruje rzeczywistą uwierzytelnianie organizacji, replikację przychodzącą, wyjście `pgoutput` oraz typy serwera protokołu sieciowego; warstwa aplikacji rejestruje go bezpośrednio — nie są potrzebne zastępcze szkielety.

## Funkcje

- Brak włączonych funkcji: rdzeń silnika
- `mock`: włącza symulator TiKV/PD działający wewnątrz procesu do testowania i debugowania na pojedynczym węźle
- `pg_abi`: linkuje natywny host rozszerzeń C
- `builtin_all` oraz poszczególne funkcje rozszerzeń (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): włączają wbudowane rozszerzenia

`mock` jest wykluczane z wersji wydawniczych.

# anydb_pg_engine

Silnik PostgreSQL 19 działający wewnątrz procesu. Łączy katalogi, sesje, DDL, DML, procedury, stan warstwy drugiej oraz replikację logiczną w statyczny moduł sterowany przez serwer protokołu liniowego.

## Jaki problem rozwiązuje

Stos wykonawczy PostgreSQL jest znacznie większy niż sam protokół liniowy. Umieszczenie silnika i serwera protokołu w jednym pakiecie warstwy aplikacji zmusza inne silniki do linkowania z tym parserem i wykonawcą oraz powoduje, że warstwa aplikacji rozrasta się do nieprzeglądalności.

Niniejszy crate zawiera jedynie część silnika PostgreSQL:

- Trwałe przechowywanie katalogów, katalogi najemców oraz pamięć podręczna deskryptorów
- Pełny łańcuch wykonawczy sesji: `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partycjonowanie, indeksy, wyzwalacze oraz procedury PL/pgSQL
- Stan warstwy drugiej (HNSW, GIN, wyszukiwanie pełnotekstowe, zrzuty)
- Dwukierunkowa replikacja logiczna oraz host rozszerzeń wtyczkowych

Niezależne od protokołu Keyspace, subskrypcje zmian katalogów, GC oraz konfiguracja pochodzą z [`anydb_runtime`](https://crates.io/crates/anydb_runtime); serwer protokołu liniowego pochodzi z `anydb_pg_server`.

## Sposób użycia

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` wiąże rzeczywistą autentykację najemców, replikację przychodzącą, wyjście `pgoutput` oraz typ serwera protokołu liniowego; warstwa aplikacji rejestruje go bezpośrednio, bez implementacji zastępczej.

## Funkcjonalności

- Brak funkcjonalności: sam silnik
- `mock`: Włącza symulator TiKV/PD działający wewnątrz procesu, do testów i debugowania na pojedynczej maszynie
- `pg_abi`: Linkuje natywnego hosta rozszerzeń C
- `builtin_all` oraz pojedyncze funkcjonalności rozszerzeń (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Włączają wbudowane rozszerzenia

`mock` nie jest włączany do wersji wydawniczych.

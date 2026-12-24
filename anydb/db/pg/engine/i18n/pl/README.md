# anydb_pg_engine

Osadzony silnik PostgreSQL 19. Integruje katalogi, sesje, DDL, DML, procedury, stany drugiego poziomu oraz replikację logiczną w jeden statyczny moduł sterowany przez serwer protokołu liniowego.

## Rozwiązane problemy

Stos wykonawczy PostgreSQL jest znacznie obszerniejszy niż sam protokół liniowy. Włączenie silnika i serwera protokołu do tego samego crate'a warstwy aplikacji zmusiłoby inne silniki do linkowania z tym parserem i wykonawcą, co prowadziłoby do ciągłego rozrostu warstwy aplikacji i utrudniało jej audyt.

Niniejszy crate zachowuje jedynie część silnika PostgreSQL:

- Trwałe przechowywanie katalogów, organizacja katalogów oraz pamięć podręczna deskryptorów
- Wykonywanie sesji: pełny potok `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partycjonowanie, indeksy, wyzwalacze oraz procedury PL/pgSQL
- Stany drugiego poziomu (HNSW, GIN, wyszukiwanie pełnotekstowe, przełanie)
- Dwukierunkowa replikacja logiczna oraz host rozszerzeń wtyczkowych

Niezależne od protokołu: Keyspace, subskrypcje zmian katalogów, GC oraz konfiguracja pochodzą z [`anydb_runtime`](https://crates.io/crates/anydb_runtime); serwer protokołu liniowego pochodzi z `anydb_pg_server`.

## Użycie

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` integruje się z rzeczywistym uwierzytelnianiem organizacyjnym, replikacją przychodzącą, wyjściem `pgoutput` oraz typami serwerów protokołu liniowego; warstwa aplikacji może je bezpośrednio zarejestrować — bez potrzeby kodu szkieletowego.

## Funkcje

- Brak włączonych funkcji: rdzeń silnika
- `mock`: włącza osadzony emulator TiKV/PD do testów i debugowania pojedynczego węzła
- `pg_abi`: linkuje natywny host rozszerzeń C
- `builtin_all` oraz poszczególne funkcje rozszerzeń (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): włącza wbudowane rozszerzenia

`mock` jest wykluczana w kompilacjach wydawniczych.

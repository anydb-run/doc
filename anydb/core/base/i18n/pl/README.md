# anydb_base

Podstawowe typy współdzielone przez wszystkie warstwy anydb: identyfikatory najemców i obiektów, bity uprawnień, przedziały kluczy, znaczniki wersji, wartości numeryczne PostgreSQL, zerokopiowe `Datum`, mikrobatche kolumnowe oraz ujednolicony mechanizm błędów.

Zależy wyłącznie od `anydb_int` i nie wykonuje operacji wejścia/wyjścia. Warstwy wyższe wykorzystują go do opisu izolacji najemców, granic przestrzeni kluczy, typów online oraz semantyki błędów.

`OwnedDatum`, `SqlDecimal` oraz typy znaczników czasu są jednocześnie używane przez silnik SQL, kodowanie wierszy w `core/tuple` oraz ścieżkę dekodowania `kv/tikv`, dlatego zależności dotyczące dziesiętnych o wysokiej precyzji i czasu są współdzielone na poziomie crate, a funkcjonalności nie są dzielone według dialektów SQL.

## Użycie

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Najemca o identyfikatorze 0 jest zarezerwowany dla katalogu systemowego; najemcy biznesowi muszą mieć identyfikator różny od zera.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Przedział półotwarty [prefix, strinc(prefix)); prefiks składający się wyłącznie z 0xFF rozciąga się aż do końca przestrzeni kluczy.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Typ numeric w PostgreSQL obsługuje NaN oraz dodatnią i ujemną nieskończoność.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Mikrobatche kolumnowe przechowują kolumny o stałej szerokości i używają oddzielnego bitmapu do oznaczania wartości null.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfejs

### Identyfikatory i uprawnienia

- `TenantId`: identyfikator najemcy typu `u64`; `SYS` ma wartość 0 i jest zarezerwowany dla katalogu systemowego; `check_user` odrzuca najemców systemowych.
- Identyfikatory obiektów w czteropoziomowej przestrzeni nazw i katalogu (`ScopeId` służy do izolacji prefiksu szablonów współdzielonych w trybie Mode A, a `ColId` jest jednocześnie używany jako Fory Tag ID).
- Zakres administracyjny roli: `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`; jedyna definicja w całym repozytorium; `to_u8` / `from_u8` służą do kodowania i dekodowania metadanych.
- Generacja pamięci masowej; `advance` służy do obcinania i izolacji starych zadań w czasie O(1).
- Bity uprawnień: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`; obsługują operacje bitowe oraz kombinację `ALL`.

### Warstwiczenie pamięci masowej

- `Hot`, `Hybrid`, `Cold`; domyślna warstwa dla gorącej ścieżki to `Hot`.
- `ReadWrite`, `AppendOnly`, `ReadOnly`.
- Warstwowanie i polityka zapisu dla `Copy`; `HOT_ONLY` to domyślna wartość bez dodatkowych kosztów; `is_hot_only` i `allows_write` to `const fn`; `Cold` oraz `ReadOnly` odrzucają zapis.

### Przedziały kluczy

- Trzy rodzaje punktów końcowych: `Unbounded`, `Included`, `Excluded`.
- Przedział półotwarty `[begin, end)`; udostępnia `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` oraz `fingerprint`.
- Bezpośredni następca leksykograficzny prefiksu; pusty prefiks lub prefiks składający się wyłącznie z `0xFF` zwraca `None`.

### Wersje i przestrzenie kluczy

- 64-bitowy monotoniczny Timestamp Oracle przydzielany przez TiKV PD (46 wyższych bitów – milisekundy fizyczne + 18 niższych bitów – licznik logiczny); udostępnia `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- Walidacja 24-bitowego identyfikatora keyspace klastera dla TiKV API v2 (limit `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` zwraca 4 bajty `[b'x', b2, b1, b0]`; `api_v2_upper_bound` podaje wyłączną granicę górną, a dla ostatniego keyspace zwraca `[b'y']` w celu dopasowania do reguły niepustego `end_key` w TiKV.
- Fizyczny prefiks klucza przechowywany w pamięci inline na stosie (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); udostępnia `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` oraz `range`.
- Izolowany obszar root na poziomie klastera TiKV; obejmuje `Default` (`"anydb"`), `Named` (konstruowany przez `named`, walidowany pod kątem niezerowości i braku znaku `'/'`) oraz `Id(KeyspaceId)`.

### Wartości liczbowe i typy

- Dziesiętne liczby o skończonej precyzji wraz z `NaN`, `Infinity`, `-Infinity`; sortowanie zgodne z PostgreSQL; obsługuje parsowanie, formatowanie oraz zaokrąglenie półoddalone od zera.
- Wbudowane typy PostgreSQL 19, typy bez znaku i rozszerzone o dużą szerokość (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`) oraz typy MariaDB i Oracle: `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` zapewniają obustronne mapowanie, a typy rozszerzone oferują również odwrotne i bezpośrednie mapowanie OID tablic.
- Natywne OID PostgreSQL oraz stały zakres rozszerzeń `EXT_BASE`.

### Model danych

- Zapożycza tekst, ciągi bajtów i wartości liczbowe, umożliwiając dekodowanie bez kopiowania; dostępne są również `Date` (liczba dni od epoki Unix), `Time` / `TimeTz` (mikrosekundy), `Interval`, `Vector`, `Oid` oraz `Jsonb`.
- Posiada tekst, ciągi bajtów i wektory; może ponownie udostępniać je jako `Datum`.
- Trójdzielna reprezentacja typu `interval` w PostgreSQL – miesiące, dni i mikrosekundy; miesiące i dni są miarami kalendarzowymi, a nie stałym czasem.
- `RowSlice<'a>`: wiersz przechowujący 16 wartości inline wewnątrz `SmallVec`.
- `BatchChunk`: bufor kolumn o stałej szerokości, mapa bitowa wartości null oraz selekcja aktywnych wierszy za pomocą `SelVec`; `SelVec` obsługuje zaznaczenie wszystkich wierszy i maski bitowe.

### Przekroczenie czasu oczekiwania

- `TimeoutKind`: pięć rodzajów przekroczenia czasu: instrukcja, transakcja, bezczynność w ramach transakcji, oczekiwanie na blokadę oraz bezczynność sesji; `sqlstate` i `message` odpowiadają SQLSTATE i oryginalnym komunikatom PostgreSQL 19, a `is_fatal` rozróżnia `ERROR` i `FATAL`.
- `TimeoutCeiling`: sztywny limit górny nałożony na poziomie najemcy, bazy danych lub roli; `strict_multi_tenant` określa domyślną wartość dla izolacji wielonajemcowej; `0` oznacza, że dany poziom nie ma limitu. `validate_child` odrzuca konfiguracje podpoziomów luźniejsze niż poziom nadrzędny, `validate_explicit_set` — gdy poziom nadrzędny ma wartość różną od zera — odrzuca zarówno wartości przekraczające limit, jak i jawne `0` (zamiast tego stosuje `RESET` w celu odziedziczenia), a `clamp_to` w czasie wykonywania dostosowuje istniejącą konfigurację do poziomu nadrzędnego.
- `TimeoutCfg`: żądane przez sesję wartości przekroczenia czasu; `0` oznacza brak żądania i nie można nim obejść żadnego niezerowego limitu.
- `EffectiveTimeout`: `resolve` zwraca najmniejszą niezerową wartość spośród żądania sesji oraz czterech poziomów — najemcy, bazy danych i roli; `lock_ttl_cap_ms` jest określany wyłącznie przez ostatnie trzy poziomy i nie istnieje globalny limit na poziomie procesu.
- `resolve_conn_limit`: zwraca najmniejszy skuteczny limit połączeń spośród trzech poziomów — najemcy, bazy danych i roli; `0` i liczby ujemne oznaczają brak limitu lub dziedziczenie na danym poziomie; jeśli żaden z trzech poziomów nie ustawia limitu, zwracany jest `0`.
- `TimeoutBudget`: trzy zestawy terminów końcowych typu `Instant` dla instrukcji, transakcji i blokad; udostępnia `effective_deadline`, `remaining_ms`, `remaining_dur` oraz `expired_kind`; w przypadku remisu pierwszeństwo mają blokady, a przekroczenie czasu transakcji jest zgłaszane jako pierwsze, ponieważ ma status `FATAL`.

### Błędy i narzędzia

- `Error`: kategoryzowane błędy; `sqlstate` mapuje SQLSTATE PostgreSQL, `is_retryable` oznacza konflikty, które można ponowić, a `to_pg_diag` przekształca błąd w diagnostykę online.
- `PgDiag`: mapuje pola `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` z `ErrorResponse` PostgreSQL v3; udostępnia `with_detail`, `with_hint`, `with_position`, `with_object` oraz konstruktory dla najczęściej występujących błędów.
- `pg_err`: 269 stałych SQLSTATE i 3603 szablony komunikatów o błędach wygenerowane przez `tool/pgErrSync.js` na podstawie PostgreSQL 19; `lookup_errmsg_sqlstate` dopasowuje komunikat na podstawie fragmentu dosłownego i zwraca SQLSTATE.
- `Result<T>`: alias typu wyniku, który zawsze używa `Error`.
- `crc32`, `now_us`: odpowiednio suma kontrolna do weryfikacji zapisów oraz zegar o grubej precyzji na poziomie mikrosekund.

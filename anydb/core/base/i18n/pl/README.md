# anydb_base

Typy bazowe współdzielone we wszystkich warstwach anydb: identyfikatory organizacji i obiektów, bity uprawnień, zakresy kluczy, znaczniki wersji, typy numeryczne PostgreSQL, `Datum` bez kopiowania danych, mikropartycje kolumnowe oraz ujednolicone błędy.

Moduł zależy wyłącznie od `anydb_int` i nie wykonuje żadnych operacji wejścia/wyjścia. Wyższe warstwy wykorzystują go do opisu izolacji organizacji, granic przestrzeni kluczy, typów protokołu oraz semantyki błędów.

Typy `OwnedDatum`, `SqlDecimal` oraz znaczniki czasu są współużytkowane przez silnik SQL, kodowanie wierszy w `core/tuple` oraz ścieżkę dekodowania `kv/tikv`. Zależności związane z dziesiętnymi o wysokiej precyzji i czasem pozostają więc współdzielone na poziomie crate i nie są dzielone na funkcjonalności dla poszczególnych dialektów SQL.

## Użycie

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organizacja 0 jest zarezerwowana dla katalogu systemowego; organizacje biznesowe muszą mieć identyfikator różny od zera.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Przedział półotwarty [prefix, strinc(prefix)); prefiks składający się wyłącznie z 0xFF rozszerza się do końca przestrzeni kluczy.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Typ numeryczny PostgreSQL obsługuje NaN oraz dodatnią i ujemną nieskończoność.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Mikropartycje kolumnowe przechowują kolumny o stałej szerokości i wykorzystują oddzielną mapę bitową do oznaczania wartości null.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfejs

### Tożsamość i uprawnienia

- `OrgId`: identyfikator organizacji typu `u64`; `SYS` to 0 i jest zarezerwowany dla katalogu systemowego. Metoda `check_user` odrzuca organizację systemową.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identyfikatory obiektów katalogu i przestrzeni nazw na czterech poziomach (`ScopeId` zapewnia wiodącą izolację dla szablonów współdzielonych w trybie A; `ColId` pełni również rolę identyfikatora tagu Fory).
- `RoleScope`: zakres administracyjny roli — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Jest to jedyna definicja w całym repozytorium; funkcje `to_u8` / `from_u8` służą do kodowania i dekodowania metadanych.
- `StorageEpoch`: generacja magazynu. Metoda `advance` służy do cięcia danych w czasie O(1) oraz izolowania przestarzałych zadań.
- `PrivFlag`: bity uprawnień dla `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` oraz `MAINTAIN`, z obsługą operacji bitowych i kombinacji `ALL`.

### Warstwowanie magazynu

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; ścieżka gorąca domyślnie używa `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: warstwowanie i polityka zapisu dla `Copy`; `HOT_ONLY` jest domyślną wartością bez dodatkowego narzutu; `is_hot_only` i `allows_write` to `const fn`; zarówno `Cold`, jak i `ReadOnly` odrzucają zapisy.

### Zakresy kluczy

- `KeyBound`: trzy typy punktów końcowych — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: przedział półotwarty `[begin, end)`; udostępnia `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` oraz `fingerprint`.
- `strinc`: bezpośredni następca prefiksu; zwraca `None` dla pustego prefiksu lub prefiksu składającego się wyłącznie z `0xFF`.

### Wersja i przestrzeń kluczy

- `Tso`: 64-bitowy monotoniczny Timestamp Oracle przydzielany przez TiKV PD (46 wyższych bitów milisekund fizycznych + 18 niższych bitów licznika logicznego); udostępnia `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: waliduje 24-bitowy identyfikator przestrzeni kluczy klastra dla TiKV API v2 (górna granica `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` wyprowadza 4 bajty `[b'x', b2, b1, b0]`; `api_v2_upper_bound` podaje wyłączną górną granicę, zwracając `[b'y']` dla ostatniej przestrzeni kluczy, aby zgodzić się z regułą TiKV dotyczącą niepustego `end_key`.
- `KeyPrefix`: fizyczny prefiks klucza w stosie inline (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); udostępnia `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` oraz `range`.
- `RootScope`: zakres izolacji korzenia na poziomie klastra TiKV, zawierający `Default` (`"anydb"`), `Named` (tworzony przez `named`; walidowany jako niepusty i pozbawiony `'/'`) oraz `Id(KeyspaceId)`.

### Typy numeryczne i inne

- `PgNumeric`: skończone liczby dziesiętne oraz `NaN`, `Infinity`, `-Infinity`; porządkowanie zgodne z PostgreSQL; obsługuje parsowanie, formatowanie oraz zaokrąglanie w połowie od zera.
- `SqlType`: wbudowane typy PostgreSQL 19, typy bez znaku i rozszerzone typy szerokie (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), a także MariaDB i Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` działają dwukierunkowo, a typy rozszerzone zawierają również mapowania OID tablic w przód i w tył.
- `OidMap`: natywny OID PostgreSQL oraz stały zakres rozszerzeń `EXT_BASE`.

### Model danych

- `Datum<'a>`: pożycza tekst, ciągi bajtów i wartości numeryczne w celu dekodowania bez kopiowania; zawiera również `Date` (liczba dni od epoki Unix), `Time` / `TimeTz` (mikrosekundy), `Interval`, `Vector`, `Oid` oraz `Jsonb`.
- `OwnedDatum`: posiada tekst, ciągi bajtów i wektory, a może być ponownie pożyczany jako `Datum`.
- Trójskładnikowa reprezentacja typu `interval` w PostgreSQL, obejmująca miesiące, dni i mikrosekundy, przy czym miesiące i dni są wielkościami kalendarzowymi, a nie stałymi przedziałami czasu.
- Wiersz, który przechowuje 16 wartości bezpośrednio wewnątrz `SmallVec`.
- Bufor kolumny o stałej szerokości, mapa wartości null oraz `SelVec` do wyboru aktywnych wierszy; `SelVec` obsługuje zaznaczenie wszystkich elementów oraz maskę bitową.

### Przekroczenie czasu oczekiwania

- Pięć kategorii przekroczenia czasu: instrukcji, transakcji, bezczynności w transakcji, oczekiwania na blokadę oraz bezczynności sesji. Pola `sqlstate` i `message` odpowiadają odpowiednio SQLSTATE i oryginalnej treści komunikatu z PostgreSQL 19; `is_fatal` rozróżnia `ERROR` od `FATAL`.
- Górny limit narzucony na poziomie organizacji, bazy danych lub roli. `strict_multi_org` określa domyślną wartość dla izolacji wieloorganizacyjnej; `0` oznacza brak limitu na danym poziomie. `validate_child` odrzuca ustawienie na poziomie podrzędnym, jeśli jest luźniejsze niż ustawienie nadrzędne; `validate_explicit_set` odrzuca zarówno wartości spoza zakresu, jak i jawne `0`, gdy wartość nadrzędna jest różna od zera (zamiast tego należy użyć `RESET`, aby odziedziczyć ustawienie); `clamp_to` w trakcie działania systemu zaostrza istniejące ustawienia do poziomu limitu nadrzędnego.
- Wartość limitu czasu żądana przez sesję; `0` oznacza, że żądanie nie zostało wysłane i nie można ominąć żadnego niezerowego limitu nadrzędnego.
- Metoda `resolve` wybiera najmniejszą niezerową wartość spośród czterech poziomów: żądania sesji, organizacji, bazy danych i roli; `lock_ttl_cap_ms` jest określany wyłącznie przez ostatnie trzy poziomy, bez globalnego limitu na poziomie procesu.
- `resolve_conn_limit`: Wybiera najmniejszy efektywny limit połączeń spośród poziomów organizacji, bazy danych i roli; `0` lub wartość ujemna oznacza brak limitu lub dziedziczenie na danym poziomie. Jeśli żaden z trzech poziomów nie określa limitu, zwracana jest wartość `0`.
- Trzy zestawy terminów `Instant` dla instrukcji, transakcji i blokad, udostępniające `effective_deadline`, `remaining_ms`, `remaining_dur` oraz `expired_kind`. W przypadku równości priorytet mają przekroczenia czasu dla blokad; przekroczenia czasu dla transakcji są zgłaszane jako pierwsze, ponieważ mają status `FATAL`.

### Błędy i narzędzia pomocnicze

- Błędy sklasyfikowane według kategorii. `sqlstate` odpowiada SQLSTATE w PostgreSQL, `is_retryable` oznacza konflikty nadające się do ponownego wykonania, a `to_pg_diag` konwertuje błąd na komunikat diagnostyczny przesyłany w protokole.
- Mapuje pola `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` w komunikacie `ErrorResponse` PostgreSQL wersji 3; udostępnia metody `with_detail`, `with_hint`, `with_position`, `with_object` oraz konstruktory dla typowych przypadków błędów.
- `pg_err`: 269 stałych SQLSTATE i 3 603 szablonów komunikatów o błędach wygenerowanych z PostgreSQL 19 przez `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` dopasowuje komunikaty na podstawie dosłownych fragmentów i zwraca SQLSTATE.
- `Result<T>`: Alias typu wynikowego, który zawsze używa `Error`.
- `crc32`, `now_us`: Rejestrują sumy kontrolne oraz zegar o grubej ziarnistości z rozdzielczością mikrosekundową.

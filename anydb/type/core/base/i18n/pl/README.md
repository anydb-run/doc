# anydb_base

Podstawowe typy współdzielone przez wszystkie warstwy anydb: identyfikatory organizacji i obiektów, bity uprawnień, zakresy kluczy, znaczniki czasu wersji, typy numeryczne PostgreSQL, zerokopiowe `Datum`, kolumnowe mikro-batche oraz zjednolicony błąd.

Ten moduł zależy wyłącznie od `anydb_int` i nie zawiera żadnych operacji I/O. Moduły wyższych poziomów używają go do opisu izolacji organizacji, granic przestrzeni kluczy, typów transmisji sieciowej oraz semantyki awarii.

Typy `OwnedDatum`, `SqlDecimal` i znacznik czasu są używane równolegle przez silnik SQL, enkodowanie wierszy w `core/tuple` oraz ścieżki dekodowania w `kv/tikv`. Dlatego zależności dotyczące liczb dziesiętnych wysokiej precyzji i czasu pozostają współdzielone na poziomie crate i nie są dzielone na różne cechy według dialekt SQL.

## Pomiar CPU per żądanie

`cpu::CpuMeter` odczytuje zegar CPU wątku w momencie rozpoczęcia i zakończenia pracy asynchronicznego zadania. Czas zawieszenia w oczekiwaniu na sieć i blokady nie jest rozliczany. Jednorazowy limit CPU dla domyślnej grupy usługi hostowanej wynosi 1 sekundę.

`UsageSlice` to stały, 128-bajtowy rekord przekazywany przez jądro robocze do kolektora. `user_id` to stabilny identyfikator użytkownika bazy danych z momentu uwierzytelnienia; zero oznacza brak przypisania. `cpu_ns` przechowuje nanosekundy CPU wątku, sumowane per użytkownik przed konwersją. Role logowania i diagnostyczne liczniki w mikrosekundach nie uczestniczą w rozliczaniu.

## Przykłady użycia

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organizacja 0 jest zarezerwowana dla katalogów systemowych; organizacje biznesowe muszą mieć wartość różną od zera.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Przedział lewo-zamknięty, prawe-otwarty [prefix, strinc(prefix)); prefiks w całości 0xFF można rozszerzyć do końca przestrzeni kluczy.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Numeryczny typ PostgreSQL obsługuje NaN oraz dodatnią i ujemną nieskończoność.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolumnowe mikro-batche przechowują kolumny o stałej szerokości i używają niezależnej mapy bitowej do zapisu wartości pustych.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfejs

### Tożsamość i uprawnienia

- `OrgId`: identyfikator organizacji typu `u64`; `SYS` odpowiada 0 i jest zarezerwowany dla katalogów systemowych. `check_user` odrzuca organizacje systemowe.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identyfikatory obiektów w czteropoziomowej przestrzeni nazw i katalogach.
- `RoleScope`: zakres administracyjny roli — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Ta definicja jest jedyna w całym bazie kodu; metody `to_u8` / `from_u8` służą do kodowania i dekodowania metadanych.
- `StorageEpoch`: epoka magazynowa. Metoda `advance` służy do obcinania w O(1) i izolacji przeterminowanych zadań.
- `PrivFlag`: bity uprawnień odpowiadające `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` i `MAINTAIN`, obsługujące operacje bitowe oraz kombinację `ALL`.

### Warstwowanie magazynu

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; ścieżka gorąca domyślnie używa `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: strategia warstw i zapisu dla `Copy`; `HOT_ONLY` to wartość domyślna o zerowym nakładzie; `is_hot_only` i `allows_write` to `const fn`; `Cold` lub `ReadOnly` odrzucają zapis.

### Zakresy kluczy

- `KeyBound`: trzy typy końcówki — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: przedział półotwarty `[begin, end)`; oferuje `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` oraz `fingerprint`.
- `strinc`: bezpośredni następca prefiksu; pusty prefiks lub prefiks w całości `0xFF` zwraca `None`.

### Wersja i przestrzeń kluczy

- `Tso`: 64-bitowy monotonnie rosnący orakul znacznika czasu przydzielany przez TiKV PD (46-bitowa górna część fizycznych milisekund + 18-bitowy dolny licznik logiczny); oferuje `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: walidacja 24-bitowego identyfikatora przestrzeni kluczy klastra w TiKV API v2 (górna granica `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` zwraca 4 bajty `[b'x', b2, b1, b0]`; `api_v2_upper_bound` zwraca wykluczoną górną granicę, ostatnia przestrzeń kluczy zwraca `[b'y']`, aby spełnić zasadę TiKV dla niepustego `end_key`.
- `KeyPrefix`: prefiks klucza fizycznego osadzony na stosie (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); oferuje `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` oraz `range`.
- `RootScope`: zakres izolacji głównego poziomu klastra TiKV, obejmujący `Default` (`"anydb"`), `Named` (konstruowany przez `named`; walidowany jako niepusty i nie zawierający `'/'`) oraz `Id(KeyspaceId)`.

### Typy numeryczne i inne

- `PgNumeric`: skończone liczby dziesiętne oraz `NaN`, `Infinity`, `-Infinity`; sortowanie zgodne z PostgreSQL; obsługuje parsowanie, formatowanie oraz zaokrąglanie pół na zewnątrz od zera.
- `SqlType`: 19 wbudowanych typów PostgreSQL, typy bezsignowe i szeroki zakres rozszerzeń (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`) oraz `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` z MariaDB i Oracle; dwukierunkowa konwersja `oid` / `from_oid`; typy rozszerzone dodatkowo niosą mapowanie OID tablicy w obu kierunkach.
- `OidMap`: natywne OID PostgreSQL oraz stały zakres rozszerzeń `EXT_BASE`.

### Model danych

- `Datum<'a>`: umożliwia deserializację bez kopiowania tekstów, ciągów bajtów i wartości numerycznych; obejmuje również `Date` (liczba dni od ery Unix), `Time` / `TimeTz` (mikrosekundy), `Interval`, `Vector`, `Oid` oraz `Jsonb`.
- `OwnedDatum`: przechowuje teksty, ciągi bajtów i wektory; można je ponownie pożyczyć jako `Datum`.
- Typ `interval` w PostgreSQL, reprezentowany przez trzy składowe: miesiące, dni i mikrosekundy; miesiące i dni są wartościami opartymi na kalendarzu, a nie stałymi przedziałami czasu.
- Struktura wiersza, która w `SmallVec` bezpośrednio zawiera 16 wartości inline.
- Zawiera bufor kolumn o stałej szerokości, bitmapę wartości null oraz `SelVec` służący do wyboru aktywnych wierszy; `SelVec` obsługuje zaznaczenie wszystkich oraz maski bitowe.

### Przekroczenie czasu oczekiwania

- Pięć kategorii przekroczenia czasu oczekiwania: instrukcji, transakcji, bezczynności w transakcji, oczekiwania na blokadę oraz bezczynności sesji. `sqlstate` i `message` odpowiadają odpowiednio SQLSTATE i oryginalnemu tekstowi komunikatu w PostgreSQL 19; `is_fatal` służy do rozróżnienia `ERROR` od `FATAL`.
- Twarde limity nakładane na poziomie organizacji, bazy danych lub roli. `strict_multi_org` określa domyślną wartość dla izolacji wieloorganizacyjnej; `0` oznacza brak ograniczeń na danym poziomie. `validate_child` odrzuca konfiguracje podrzędne mniej restrykcyjne niż nadrzędne; `validate_explicit_set` odrzuca wartości poza zakresem oraz jawnie ustawione `0`, gdy wartość nadrzędna jest różna od zera (w celu odziedziczenia należy użyć `RESET`); `clamp_to` w czasie wykonania dostosowuje istniejącą konfigurację do limitu nadrzędnego.
- Wartość przekroczenia czasu żądana przez sesję; `0` oznacza brak żądania i nie można obejść żadnego niezerowego limitu.
- `resolve` wybiera najmniejszą niezerową wartość spośród czterech poziomów: żądania sesji, organizacji, bazy danych i roli; `lock_ttl_cap_ms` jest określany wyłącznie przez ostatnie trzy poziomy, bez globalnego limitu na poziomie procesu.
- `resolve_conn_limit`: wybiera najmniejszy prawidłowy limit liczby połączeń spośród poziomów organizacji, bazy danych i roli; `0` lub wartość ujemna oznacza brak limitu na danym poziomie lub odziedziczenie z poziomu nadrzędnego. Jeśli żaden z trzech poziomów nie ma ustawionego limitu, zwracane jest `0`.
- Zawiera trzy zestawy terminów typu `Instant` dla instrukcji, transakcji i blokad; udostępnia `effective_deadline`, `remaining_ms`, `remaining_dur` i `expired_kind`. W przypadku zbieżności pierwszeństwo ma przekroczenie czasu oczekiwania na blokadę; przekroczenie czasu transakcji jest wyzwalane jako pierwsze, ponieważ ma poziom `FATAL`.

### Błędy i narzędzia pomocnicze

- Błąd klasyfikacyjny. `sqlstate` odpowiada SQLSTATE w PostgreSQL, `is_retryable` oznacza powtarzalny konflikt, a `to_pg_diag` przekształca go w informacje diagnostyczne do transmisji sieciowej.
- Mapuje pola `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` w `ErrorResponse` PostgreSQL v3; udostępnia `with_detail`, `with_hint`, `with_position`, `with_object` oraz konstruktory dla typowych scenariuszy błędów.
- `pg_err`: 269 stałych SQLSTATE i 3 603 szablony komunikatów o błędach wygenerowane przez `tool/pgErrSync.js` z PostgreSQL 19; `lookup_errmsg_sqlstate` dopasowuje komunikaty na podstawie dosłownych fragmentów i zwraca SQLSTATE.
- `Result<T>`: alias wyniku, który zawsze używa `Error`.
- `crc32`, `now_us`: sumy kontrolne oraz zegar o gruboziarnistej rozdzielczości z dokładnością do mikrosekundy.

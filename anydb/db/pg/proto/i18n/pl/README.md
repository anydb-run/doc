# anydb_pg_proto

Czysty Rustowy enkoder/decoder protokołu liniowego PostgreSQL v3: komunikaty front-endu i back-endu, dwukierunkowe uzgadnianie SCRAM-SHA-256, integracja z formatami tekstowymi i binarnymi `anydb_base::Datum` oraz kodowanie `CopyBoth` i `pgoutput` v1–v4 wymagane do replikacji logicznej.

Bez zależności od asynchronicznego środowiska wykonawczego i bez trzymania gniazda. Komunikaty bezpośrednio pożyczają otrzymane bajty; kodowanie zapisuje do `WireBuf` implementowanego przez wywołującego, a warstwa sieciowa może bezpośrednio zapisywać do buforów wysyłania z puli i uzupełniać w miejscu czterobajtową długość. Fragmentowanie i łączenie pakietów obsługuje warstwa sieciowa; ten crate weryfikuje jedynie liczbę bajtów w pojedynczej ramce i liczbę parametrów.

OID parametrów `Parse` w rozszerzonych zapytaniach oraz wartości i kody formatu parametrów `Bind` są w typowych rozmiarach przechowywane bezpośrednio inline (8 parametrów, 2 kody formatu); dla każdej wiadomości nie alokuje się osobnej pamięci na stercie pod te listy. Do sterty przechodzi się dopiero po przekroczeniu pojemności inline.

Faza inicjalizacji obsługuje wersje od v3.0 do v3.2: długość klucza w `CancelRequest` i `BackendKeyData` jest interpretowana zgodnie z długością na poziomie sieci; w v3.2 klucz może mieć od 4 do 256 bajtów. `PG19_PARAMETER_STATUS` określa standardowe parametry, które należy odesłać po zakończeniu inicjalizacji PG 19.

## Użycie

### Komunikaty i ramki

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parametry inicjalizacji pożyczają builder; muszą pozostać żywe do zakończenia kodowania
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Zapytanie i Sync to dwa sąsiadujące komunikaty; parser pobiera je kolejno z tego samego fragmentu bajtów
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Rozszerzone liczby całkowite używają stałego OID i formatu binarnego big-endian
  let mut binary = Vec::new();
  encode_datum_binary(Datum::Int128(i128::MIN), &mut binary)?;
  let mut buf = DecodeBuf::new();
  assert_eq!(
    buf.decode_binary(SqlType::Int128, &binary)?,
    Datum::Int128(i128::MIN)
  );

  Ok(())
}
```

Pełny przykład znajduje się w `examples/wire_round_trip.rs`.

Wynik dekodowania pożycza bajty wejściowe, dlatego poprzedni komunikat należy odrzucić przed następnym parsowaniem.

### Uwierzytelnianie

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // W rzeczywistym wdrożeniu verifier pochodzi z pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Stały nonce ułatwia reprodukcję; serwer może zamiast tego użyć ServerExchange::random
  let mut server = ServerExchange::with_nonce_text(&secret, "server-nonce")?;
  let mut client = ClientExchange::with_nonce_text("alice", "pencil", "client-nonce")?;

  let client_first = client.first();
  let server_first = server.client_first(&client_first)?;
  let client_final = client.final_message(&server_first)?;
  let server_final = server.client_final(&client_final)?;
  client.verify_server_final(&server_final)?;

  Ok(())
}
```

Pełny przykład znajduje się w `examples/scram_handshake.rs`.

## Interfejsy

### Inicjalizacja i front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` w `CancelRequest` jest wypożyczonym wycinkiem o długości od 4 do 256 bajtów. Parametry inicjalizacji udostępniają akcesory `user`, `database`, `options` i `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: numery wersji protokołu; `SslRequest { direct }` oznacza połączenie TLS, w którym pierwszy bajt to bezpośredni ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametry negocjacji inicjalizacyjnej PG 19.
- `StartupParamBuilder`: łączy pary parametrów `name\0value`; `StartupParam` pożycza iterację po ich bajtach.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: określa, czy współdzielony znacznik `p` ma być interpretowany jako hasło jawne/MD5, czy jako odpowiedź SASL.

### Back-end

- `BeMessage`: wszystkie `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: pełne pola `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: pięciobajtowy kod SQLSTATE; popularne warunki są udostępniane jako powiązane stałe; obejmują przekroczenie limitu czasu transakcji `25P04`, przekroczenie limitu czasu transakcji bezczynnej `25P03`, brak dostępności blokady `55P03`, przekroczenie limitu czasu sesji bezczynnej `57P05`, niepowodzenie transakcji `25P02`, zakleszczenie `40P01` oraz niedozwolone operacje w aktywnej transakcji `25001`.
- `FieldDescription`: nazwa kolumny, OID tabeli, numer atrybutu, OID typu, szerokość, modyfikator typu i format; `new_array` tworzy jednowymiarową kolumnę tablicową, a gdy typ elementu nie posiada OID tablicy, zwraca `None`.

### Kodowanie i ograniczenia

- `WireBuf`: interfejs docelowy kodowania; domyślną implementacją jest `Vec<u8>`; warstwa sieciowa może zaimplementować go dla buforów wysyłania z puli, aby bezpośrednio zapisywać komunikaty do buforów wysyłania.
- `MAX_FRAME_LEN`: domyślny limit rozmiaru pojedynczej ramki wynosi 64 MiB; długość przekraczająca ten limit jest odrzucana.
- `MAX_UNAUTH_FRAME_LEN`: limit rozmiaru pojedynczej ramki przed zakończeniem uwierzytelniania wynosi 16 KiB, aby zapobiec rozszerzaniu buforów przez nieuwierzytelnione połączenia.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: górne granice liczby parametrów, kolumn wyników i elementów tablicy.
- `MAX_SASL_METHOD`: górna granica liczby mechanizmów SASL deklarowanych w jednym żądaniu uwierzytelniania.
- `MAX_STARTUP_PACKET_LEN`: maksymalna długość pakietu startowego, zgodna z wartością 10000 bajtów w PostgreSQL.

### Typy OID i Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ujednolicone mapowanie OID skalarów i tablic, bezpośrednio wykorzystujące `anydb_pg_err::OidMap` oraz `SqlType`, bez utrzymywania powielonej tabeli OID tablic; `typlen` nadpisuje typy o stałej długości, `cstring` ma wartość `-2`, a `vector` jest typu o zmiennej długości.
- `DynamicOidMap`: na podstawie `Type ('Y')` w strumieniu replikacji uczy się dynamicznych OID po stronie publikatora i umożliwia dwukierunkowe wyszukiwanie `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` oraz `vector` po OID lub nazwie typu.
- `encode_datum_text`, `encode_datum_binary`: liczby całkowite są zapisywane w buforze wyjściowym za pomocą `itoa`, a liczby zmiennoprzecinkowe za pomocą `zmij`.
- `encode_datum_typed`: w zależności od typu kolumny rozróżnia prefiksy tekstowe oraz flagę binarną `is_cidr` dla `inet` i `cidr`; do tekstu `timestamptz` dołączane jest przesunięcie `+00`.
- `DecodeBuf`: dekodowanie tekstu i formatu binarnego; tekst i ciągi bajtów pożyczają dane z wejścia, natomiast `numeric`, escaped `bytea`, `vector` oraz binarny `varbit` pożyczają wewnętrzny bufor.
- Nadpisania dla `bool`, wszystkich szerokości liczb całkowitych, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` oraz `numeric`.
- `pg_lsn` jest dekodowane jako `Uint8`, a tekstowy `varbit` jako `Text`; oba typy nie posiadają odrębnych wariantów w `Datum`.
- `infinity` dla `timestamp` oraz tablice wielowymiarowe nie mieszczą się w zakresie reprezentacji `Datum`, w związku z czym zwracany jest błąd `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formaty tekstowe i binarne tablic jednowymiarowych, w których każdy element jest kodowany zgodnie z jego typem deklarowanym.
- `encode_record_binary`, `decode_record_binary`: binarna sekwencja pól anonimowego rekordu złożonego `record` (OID 2249); ładunki pól są zachowywane w niezmienionej formie zgodnie z ich typami, a struktura może zawierać zagnieżdżone tablice, takie jak `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: dwukierunkowa transmisja binarna tablicy `_record` (OID 2287); nagłówek tablicy oraz długość każdego elementu są parsowane za pomocą struktury o stałej długości.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: struktury o stałej długości wykorzystujące `zerocopy`, z `I32`/`U32` w formacie big-endian; prefiksy tablic i rekordów złożonych nie są już ręcznie wycinane na podstawie przesunięć bajtowych.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standardowe stałe OID dla `record`, `_record` oraz `unknown`; parametr `unknown` jest w formatach tekstowym i binarnym wiązany jako tekst.

### SCRAM i MD5

- `ServerSecret`: parsowanie, generowanie i wypisywanie wartości `SCRAM-SHA-256$<liczba_iteracji>:<sól>$<StoredKey>:<ServerKey>`.
- Klient i serwer stosują SASLprep (RFC 4013) do hasła przed PBKDF2; w przypadku braku możliwości normalizacji powracają do oryginalnych bajtów, zgodnie z PostgreSQL.
- `ServerExchange`: trzystopniowy uścisk dłoni po stronie serwera; `client_first` zwraca `server-first-message`, a `client_final` weryfikuje dowód i zwraca `server-final-message`.
- `ClientExchange`: uścisk dłoni po stronie klienta; `first`, `final_message`, `verify_server_final`.
- `md5_password`: generowanie odpowiedzi w starym formacie PostgreSQL: `md5(md5(password || user) || salt)`.

### Replikacja logiczna

- `ReplMsg`: na strumieniu `CopyBoth` komunikaty `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) oraz `HotStandbyFeedback` (`'h'`); podczas kodowania nie dołączany jest zewnętrzny znacznik `CopyData`, a `parse` również przyjmuje jedynie ich ładunek.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, a także transakcje strumieniowe v2, `BeginPrepare ('b')`/dwufazowe w v3 oraz rozszerzony `StreamAbort` w v4; `Prepare` i `StreamPrepare` mają identyczną strukturę, w obu na początku znajduje się `flag`. Od v2 transakcje strumieniowe umieszczają `xid` bezpośrednio po bajtach znaczników `Message`/`Type`/`Relation` i udostępniają `parse_in_stream`.
- `PgOutputVersion`: od `V1` do `V4`; w v2/v3 `StreamAbort` zawiera jedynie `xid` i `subxid`, natomiast v4 dodaje `abort_lsn` i `abort_time`; kodowanie i dekodowanie ściśle dobierają układ w zależności od wersji.
- `TupleData`, `TupleValue`, `OldTuple`: cztery typy wartości kolumn — `'n'`, `'u'`, `'t'`, `'b'` — pożyczone z bajtów ramki bez kopiowania.
- `PgLsn`: wyświetlanie i parsowanie w formacie szesnastkowym `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` i `PG_EPOCH_UNIX_DAY` podają przesunięcie epoki od 2000-01-01.

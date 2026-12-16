# anydb_pg_proto

Puryst Rust codec dla protokołu magistrali PostgreSQL v3: wiadomości front-endu i back-endu, dwukierunkowy handshake SCRAM-SHA-256, formaty tekstowe i binarne interoperujące z `anydb_base::Datum` oraz kodeki `CopyBoth` i `pgoutput` v1–v4 dla replikacji logicznej.

Brak zależności od asynchronicznej czasami, brak własności gniazda. Wiadomości pożyczają bezpośrednio otrzymane bajty; kodowanie zapisuje do `WireBuf` implementowanego przez wywołującego, co pozwala warstwie sieciowej zapisać bezpośrednio w buforach wysyłki z puli i uzupełnić w miejscu czterobajtową długość. Kadrowanie i łączenie obsługuje warstwa sieciowa; ten crate jedynie waliduje liczbę bajtów na ramę i liczbę parametrów.

W przypadku rozszerzonych zapytań OID-y parametrów `Parse`, wartości parametrów `Bind` oraz kody formatu są przechowywane inline do typowych rozmiarów (8 parametrów, 2 kody formatu); dla tych list nie wykonuje się alokacji stosowej per wiadomość. Alokacja stosowa następuje dopiero po przekroczeniu inline'owej pojemności.

Faza uruchomienia wspiera v3.0 do v3.2: długość klucza dla `CancelRequest` i `BackendKeyData` jest analizowana z długości na magistrali, a v3.2 może przenosić klucze o długości od 4 do 256 bajtów. `PG19_PARAMETER_STATUS` wymienia standardowe parametry, które serwer powinien zgłosić po zakończeniu uruchamiania PG 19.

## Użycie

### Wiadomości i ramy

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parametry startowe pożyczają od buildera; muszą pozostać żywe do zakończenia kodowania
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query i Sync to dwie sąsiednie wiadomości; parser wyciąga je sekwencyjnie z tego samego wycinka bajtów
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Rozszerzone liczby całkowite używają stałego OID i binarnego formatu big-endian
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

Zobacz `examples/wire_round_trip.rs` dla kompletnego przykładu.

Zdekodowane wyniki pożyczają dane z bajtów wejściowych, więc poprzednia wiadomość musi zostać odrzucona przed następnym parsowaniem.

### Uwierzytelnianie

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // W produkcji weryfikator pochodzi z pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Stały nonce zapewnia powtarzalność; serwery mogą przełączyć się na ServerExchange::random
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

Zobacz `examples/scram_handshake.rs`, aby uzyskać pełny przykład.

## API

### Uruchomienie i interfejs przedni

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; pole `secret` w `CancelRequest` to pożyczony wycinek o ograniczeniu długości od 4 do 256 bajtów. Parametry uruchamiania udostępniają akcesory `user`, `database`, `options` oraz `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: numery wersji protokołu; `SslRequest { direct }` oznacza bezpośrednie połączenie TLS, w którym pierwszy bajt to TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametry negocjacji uruchamiania PG 19.
- `StartupParamBuilder`: łączy pary parametrów `name\0value`; `StartupParam` pożycza swój iterador bajtów.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: określa, czy współdzielony marker `p` jest interpretowany jako hasło plain/MD5, czy odpowiedź SASL.

### Interfejs tylny

- `BeMessage`: wszystkie `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: pełne pola `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: pięciobajtowy SQLSTATE; typowe stany dostępne jako stałe skojarzone; zawiera limit czasu transakcji `25P04`, limit czasu bezczynności w transakcji `25P03`, niedostępna blokada `55P03`, limit czasu bezczynnej sesji `57P05`, niepowodzenie transakcji `25P02`, konflikt `40P01` oraz operacja niedozwolona w aktywnej transakcji `25001`.
- `FieldDescription`: nazwa kolumny, OID tabeli, numer atrybutu, OID typu, szerokość, modyfikator typu i format; `new_array` tworzy jednowymiarową kolumnę tablicową, zwracając `None`, gdy typ elementów nie posiada OID tablicy.

### Kodowanie i limity

- `WireBuf`: interfejs celu kodowania; `Vec<u8>` jest domyślną implementacją; warstwa sieciowa może go zaimplementować dla buforów z puli nadawania, aby zapisywać wiadomości bezpośrednio do bufora.
- `MAX_FRAME_LEN`: domyślny limit 64 MiB na kadr; zadeklarowana długość przekraczająca ten limit jest odrzucana.
- `MAX_UNAUTH_FRAME_LEN`: limit 16 KiB na kadr przed ukończeniem uwierzytelniania, zapobiegający nieuwierzytelnionym połączeniom w rozszerzaniu użycia bufora.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: górne limity liczby parametrów, liczby kolumn wyników oraz liczby elementów tablicy.
- `MAX_SASL_METHOD`: górny limit liczby mechanizmów SASL ogłaszanych w pojedynczym żądaniu uwierzytelniania.
- `MAX_STARTUP_PACKET_LEN`: Maksymalny rozmiar pakietu startowego, zgodny z wartością 10000 bajtów w PostgreSQL.

### OID typów i Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: zjednoczone mapowanie między OID typów skalarnych i tablicowych, bezpośrednio ponownie wykorzystujące `anydb_pg_err::OidMap` oraz `SqlType` bez utrzymywania odrębnej tablicy OID tablic; `typlen` obejmuje typy o stałej szerokości, `cstring` ma wartość `-2`, `vector` ma zmienną długość.
- `DynamicOidMap`: uczy się dynamicznych OID od wydawcy na podstawie wpisu `Type ('Y')` w strumieniu replikacji; wspiera dwukierunkowe wyszukiwanie po OID lub nazwie typu dla `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` oraz `vector`.
- `encode_datum_text`, `encode_datum_binary`: liczby całkowite są zapisywane za pomocą `itoa`, a liczby zmiennoprzecinkowe za pomocą `zmij` bezpośrednio do bufora wyjściowego.
- `encode_datum_typed`: rozróżnia prefiks tekstowy oraz binarną flagę `is_cidr` między `inet` a `cidr` w oparciu o typ kolumny; dodaje przesunięcie `+00` do tekstu `timestamptz`.
- `DecodeBuf`: dekodowanie tekstowe i binarne; ciągi znaków i bajtów pożyczają dane z wejścia, natomiast `numeric`, escaped `bytea`, `vector` oraz binarny `varbit` pożyczają z bufora wewnętrznego.
- Obejmuje `bool`, wszystkie szerokości liczb całkowitych, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` oraz `numeric`.
- `pg_lsn` dekoduje do `Uint8`, a tekst `varbit` dekoduje do `Text`; żaden z nich nie ma dedykowanej wariantu w `Datum`.
- Wartość `infinity` dla `timestamp` oraz tablice wielowymiarowe wykraczają poza zakres reprezentowalny przez `Datum`; zwracany jest błąd `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formaty tekstowy i binarny dla jednowymiarowych tablic, kodowanie każdego elementu zgodnie z jego zadeklarowanym typem.
- `encode_record_binary`, `decode_record_binary`: binarna sekwencja pól dla anoniemowego kompozytowego `record` (OID 2249); zawartość pól jest zachowywana bez zmian zgodnie z ich typami, a tablice takie jak `text[]` mogą być zagnieżdżone.
- `encode_record_array_binary`, `decode_record_array_binary`: binarny round-trip dla tablic `_record` (OID 2287); nagłówek tablicy i długość każdego elementu są parsowane jednorodnie za pomocą struktury o stałym rozmiarze.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: struktury o stałym rozmiarze w stylu `zerocopy` z `I32`/`U32` w formacie big-endian; prefiksy tablic i kompozytowych rekordów nie są już wycinane ręcznie wg przesunięcia bajtowego.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standardowe stałe OID dla `record`, `_record` i `unknown`; parametry `unknown` są przypisywane jako tekst w obu formatach: tekstowym i binarnym.

### SCRAM i MD5

- `ServerSecret`: parsowanie, generowanie i emisja `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Zarówno klient, jak i serwer stosują SASLprep (RFC 4013) do hasła przed PBKDF2; jeśli normalizacja nie jest możliwa, stosuje się surowe bajty, spójnie z PostgreSQL.
- `ServerExchange`: trójfazowy handshake po stronie serwera; `client_first` zwraca `server-first-message`, `client_final` weryfikuje dowód i zwraca `server-final-message`.
- `ClientExchange`: handshake po stronie klienta; `first`, `final_message`, `verify_server_final`.
- `md5_password`: tworzy starszą odpowiedź PostgreSQL `md5(md5(password || user) || salt)`.

### Replikacja logiczna

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) oraz `HotStandbyFeedback` (`'h'`) w strumieniu `CopyBoth`; kodowanie pomija zewnętrzny znacznik `CopyData`, a `parse` analogicznie akceptuje obciążenie.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, oraz strumieniowe transakcje w v2, v3 `BeginPrepare ('b')`/dwufazowe oraz rozszerzone w v4 `StreamAbort`; `Prepare` i `StreamPrepare` współdzielą ten sam układ, obie zaczynając się od `flag`. Od v2 wzwyż strumieniowe transakcje umieszczają `xid` bezpośrednio po bajcie znacznika `Message`/`Type`/`Relation`, a `parse_in_stream` jest dostarczona.
- `PgOutputVersion`: od `V1` do `V4`; `StreamAbort` w v2/v3 zawiera tylko `xid` i `subxid`, w v4 dodano `abort_lsn` i `abort_time`; kodowanie i dekodowanie ściśle wybierają układ według wersji.
- `TupleData`, `TupleValue`, `OldTuple`: pożyczanie bajtów ramki bez kopiowania dla czterech typów wartości kolumny `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: wyświetlanie i parsowanie w formacie szesnastkowym `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` i `PG_EPOCH_UNIX_DAY` zapewniają przesunięcia względem epoki 2000-01-01.

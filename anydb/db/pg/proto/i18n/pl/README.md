# anydb_pg_proto

Implementacja w czystym Rustie kodera i dekodera protokołu liniowego PostgreSQL v3: obsługuje komunikaty front-endu i back-endu, dwukierunkowy handshake SCRAM-SHA-256, formaty tekstowy i binarny współpracujące z `anydb_base::Datum`, a także kodery i dekodery `CopyBoth` oraz `pgoutput` v1–v4 do replikacji logicznej.

Brak zależności od asynchronicznego środowiska wykonawczego, brak przejmowania własności gniazda. Komunikaty bezpośrednio pożyczają otrzymane bajty; kodowanie zapisuje dane do interfejsu `WireBuf` implementowanego przez wywołującego, a warstwa sieciowa może zapisać je bezpośrednio w buforze wysyłającym z puli, wypełniając w miejscu czterobajtowe pole długości. Ramkowanie i łączenie obsługuje warstwa sieciowa; ten crate jedynie weryfikuje liczbę bajtów i parametrów w każdej ramce.

W przypadku rozszerzonych zapytań identyfikatory OID parametrów w `Parse`, wartości parametrów w `Bind` oraz kody formatu są przechowywane w trybie inline dla typowych rozmiarów (8 parametrów, 2 kody formatu); listy te nie są alokowane na stercie dla każdego komunikatu. Alokacja na stercie jest wykonywana tylko w przypadku przekroczenia pojemności inline.

Faza inicjalizacji obsługuje wersje od v3.0 do v3.2: długość klucza w `CancelRequest` i `BackendKeyData` jest odczytywana z długości przesłanej w pakiecie; v3.2 obsługuje klucze o długości od 4 do 256 bajtów. `PG19_PARAMETER_STATUS` wymienia standardowe parametry, które serwer powinien zgłosić po zakończeniu inicjalizacji PG 19.

## Usage

### Messages and Frames

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parametry inicjalizacji pożyczane są od buildera; muszą pozostać żywe do zakończenia kodowania
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query i Sync to dwa sąsiednie komunikaty; parser kolejno wyciąga je z tego samego wycinka bajtów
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

Wyniki dekodowania pożyczane są z wejściowych bajtów, dlatego poprzedni komunikat musi zostać odrzucony przed następnym parsowaniem.

### Uwierzytelnianie

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // W środowisku produkcyjnym walidator pochodzi z pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Stały nonce zapewnia powtarzalność; serwer może przełączyć się na ServerExchange::random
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

## API

### Uruchomienie i interfejs przedni

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` w `CancelRequest` to pożyczony wycinek o długości od 4 do 256 bajtów. Parametry inicjalizacji udostępniają akcesory `user`, `database`, `options` i `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: numery wersji protokołu; `SslRequest { direct }` oznacza bezpośrednie połączenie TLS, którego pierwszy bajt to TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametry negocjacji uruchamiania PG 19.
- `StartupParamBuilder`: łączy pary parametrów `name\0value`; `StartupParam` pożycza ich iterator bajtów.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: decyduje, czy współdzielony znacznik `p` ma być interpretowany jako hasło w tekście jawnym/MD5, czy jako odpowiedź SASL.

### Interfejs tylny

- `BeMessage`: zawiera wszystkie komunikaty `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: kompletne pola `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: pięciobajtowy kod SQLSTATE; typowe warunki udostępniane są jako powiązane stałe; obejmują przekroczenie czasu oczekiwania transakcji `25P04`, przekroczenie czasu oczekiwania transakcji bezczynnej `25P03`, brak dostępu do blokady `55P03`, przekroczenie czasu oczekiwania sesji bezczynnej `57P05`, błąd transakcji `25P02`, zakleszczenie `40P01` oraz operacje niedozwolone w aktywnej transakcji `25001`.
- `FieldDescription`: nazwa kolumny, OID tabeli, numer atrybutu, OID typu, szerokość, modyfikator typu i format; `new_array` generuje jednowymiarową kolumnę tablicową i zwraca `None`, gdy typ elementu nie posiada OID tablicy.

### Kodowanie i limity

- `WireBuf`: interfejs docelowy kodowania; domyślną implementacją jest `Vec<u8>`; warstwa sieciowa może zaimplementować ten interfejs dla bufora wysyłającego z puli, zapisując komunikaty bezpośrednio w buforze.
- `MAX_FRAME_LEN`: domyślny limit na ramkę wynosi 64 MiB; deklaracje przekraczające ten limit zostaną odrzucone.
- `MAX_UNAUTH_FRAME_LEN`: limit na ramkę przed zakończeniem uwierzytelniania wynosi 16 KiB, co zapobiega nadmiernemu wykorzystaniu bufora przez nieuwierzytelnione połączenia.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: górne granice liczby parametrów, kolumn wyników i elementów tablicy.
- `MAX_SASL_METHOD`: górna granica liczby mechanizmów SASL deklarowanych w pojedynczym żądaniu uwierzytelniania.
- `MAX_STARTUP_PACKET_LEN`: maksymalny rozmiar pakietu inicjalizacyjnego, zgodny z limitem 10000 bajtów w PostgreSQL.

### OID typów i Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ujednolicone mapowanie między OID skalarów a tablic, bezpośrednio wykorzystujące `anydb_pg_err::OidMap` i `SqlType` bez konieczności utrzymywania powielonych tabel OID tablic; `typlen` obsługuje typy o stałej długości, `cstring` ma wartość `-2`, a `vector` jest typu o zmiennej długości.
- `DynamicOidMap`: uczy się dynamicznych OID od publikującego na podstawie `Type ('Y')` w strumieniu replikacji; obsługuje dwukierunkowe wyszukiwanie według OID lub nazwy typu dla `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` oraz `vector`.
- `encode_datum_text`, `encode_datum_binary`: liczby całkowite są bezpośrednio zapisywane w buforze wyjściowym za pomocą `itoa`, a liczby zmiennoprzecinkowe za pomocą `zmij`.
- `encode_datum_typed`: w zależności od typu kolumny rozróżnia tekstowe prefiksy dla `inet` i `cidr` oraz binarną flagę `is_cidr`; do tekstu `timestamptz` dokłada przesunięcie `+00`.
- `DecodeBuf`: deserializacja w formacie tekstowym i binarnym; tekst i ciągi bajtów są zapożyczane z danych wejściowych, natomiast `numeric`, escape'owany `bytea`, `vector` oraz binarny `varbit` są zapożyczane z wewnętrznego bufora.
- Obsługuje `bool`, wszystkie szerokości liczb całkowitych, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` oraz `numeric`.
- `pg_lsn` jest deserializowany jako `Uint8`, a tekstowy `varbit` jako `Text`; żaden z nich nie posiada dedykowanego wariantu w `Datum`.
- Wartość `infinity` dla `timestamp` oraz tablice wielowymiarowe wykraczają poza zakres możliwy do wyrażenia w `Datum`; zwracany jest błąd `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formaty tekstowe i binarne tablic jednowymiarowych, kodowane element po elemencie zgodnie z typem deklarowanym dla każdego z nich.
- `encode_record_binary`, `decode_record_binary`: binarna sekwencja pól dla anonimowego typu złożonego `record` (OID 2249); dane każdego pola są zachowywane w niezmienionej formie zgodnie z jego typem, a tablice takie jak `text[]` mogą być zagnieżdżane.
- `encode_record_array_binary`, `decode_record_array_binary`: dwukierunkowa serializacja binarna tablicy `_record` (OID 2287); nagłówek tablicy oraz długość każdego elementu są jednolicie analizowane za pomocą struktur o stałym rozmiarze.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: wielobajtowe (big-endian), o stałym rozmiarze struktury `zerocopy` na `I32`/`U32`; prefiksy tablic i złożonych rekordów nie są już ręcznie wycinane za pomocą przesunięć bajtowych.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standardowe stałe OID dla `record`, `_record` i `unknown`; parametr `unknown` jest wiązany jako tekst zarówno w formacie tekstowym, jak i binarnym.

### SCRAM i MD5

- `ServerSecret`: analiza, generowanie i zapis formatu `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Zarówno klient, jak i serwer stosują normalizację SASLprep (RFC 4013) do hasła przed wykonaniem PBKDF2; gdy normalizacja nie jest możliwa, stosowane są surowe bajty, zgodnie z zachowaniem PostgreSQL.
- `ServerExchange`: trójfazowy handshake po stronie serwera; `client_first` zwraca `server-first-message`, a `client_final` weryfikuje dowód i zwraca `server-final-message`.
- `ClientExchange`: handshake po stronie klienta; `first`, `final_message`, `verify_server_final`.
- `md5_password`: generowanie odpowiedzi `md5(md5(password || user) || salt)` w starszym formacie PostgreSQL.

### Replikacja logiczna

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) oraz `HotStandbyFeedback` (`'h'`) na strumieniu `CopyBoth`; przy kodowaniu pomijana jest zewnętrzna metka `CopyData`, a `parse` również akceptuje taki ładunek.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, a także strumieniowe transakcje v2, `BeginPrepare ('b')`/dwufazowy commit v3 oraz rozszerzenie `StreamAbort` w v4; `Prepare` i `StreamPrepare` dzielą ten sam układ, oba zaczynają się od `flag`. Od v2 strumieniowe transakcje umieszczają `xid` bezpośrednio po bajcie metki `Message`/`Type`/`Relation`, z dostępnym `parse_in_stream`.
- `PgOutputVersion`: od `V1` do `V4`; `StreamAbort` w v2/v3 zawiera jedynie `xid` i `subxid`, w v4 dodano `abort_lsn` i `abort_time`; kodowanie i dekoderowanie ściśle dobierają układ w zależności od wersji.
- `TupleData`, `TupleValue`, `OldTuple`: wypożyczenie bez kopiowania (zero-copy) bajtów ramki dla czterech typów wartości kolumn: `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: wyświetlanie i analiza w formacie szesnastkowym `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` i `PG_EPOCH_UNIX_DAY` dostarczają przesunięcie względem epoki 2000-01-01.

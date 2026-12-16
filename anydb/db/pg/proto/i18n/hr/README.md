# anydb_pg_proto

Čisti Rust codec za PostgreSQL v3 žični protokol: poruke prednje i pozadinske, dvostruko SCRAM-SHA-256 rukovanje, tekstualni i binarni formati koji interoperiraju s `anydb_base::Datum`, te `CopyBoth` i `pgoutput` v1–v4 koderi za logičku replikaciju.

Bez ovisnosti o asinhronom izvršnom okruženju, bez vlasništva nad soketom. Poruke posuđuju primljene bajtove izravno; kodiranje piše u `WireBuf` koji implementira pozivač, a sloj mreže može izravno pisati u grupirane sljedne bufere i in-place popunjavati četiri-bajtnu duljinu. Okvirenje i spajanje obrađuje sloj mreže; ovaj crate samo provjerava broj bajtova po okviru i broj parametara.

Za proširene upite, OID-ovi parametara za `Parse`, vrijednosti parametara za `Bind` i formatni kodovi pohranjuju se inline do uobičajenih veličina (8 parametara, 2 formatna koda); ne izvodi se dodela s grupiranjem po poruci za ove liste. Dodela s grupiranjem uključi se tek kada se pretkorači inline kapacitet.

Faza pokretanja podržava verzije od v3.0 do v3.2: duljina ključa za `CancelRequest` i `BackendKeyData` analizira se iz duljine na žici, a v3.2 može nositi ključeve od 4 do 256 bajtova. `PG19_PARAMETER_STATUS` navodi standardne parametre koje poslužitelj treba prijaviti nakon završetka pokretanja PG 19.

## Korištenje

### Poruke i okviri

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parametri pokretanja posuđeni su iz graditelja; moraju ostati živi do završetka kodiranja
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query i Sync su dvije susjedne poruke; analizator ih izvlači uzastopno iz istog odrezka bajtova
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Prošireni cijeli brovi koriste fiksni OID i veliki-endijanski binarni format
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

Pogledajte `examples/wire_round_trip.rs` za potpuni primjer.

Otkodirani rezultati posuđuju ulazne bajtove, pa prethodna poruka mora biti odbačena prije sljedećeg parsiranja.

### Autentifikacija

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // U produkciji provjeritelj dolazi iz pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fiksni nonce osigurava reproduktibilnost; poslužitelji mogu preći na ServerExchange::random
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

Pogledajte `examples/scram_handshake.rs` za potpuni primjer.

## API

### Pokretanje i prednji dio

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` u `CancelRequest` je posuđeni rez s ograničenjem duljine od 4 do 256 bajtova. Parametri pokretanja pružaju pristupnice `user`, `database`, `options` i `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: brojevi verzija protokola; `SslRequest { direct }` označava izravnu TLS vezu u kojoj je prvi bajt TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametri pregovaranja o pokretanju u PG 19.
- `StartupParamBuilder`: spaja parove parametara `name\0value`; `StartupParam` posuđuje svoj bajtni iterador.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: određuje je li zajednička oznaka `p` parsirana kao obična/MD5 lozinka ili kao SASL odgovor.

### Stražnji dio

- `BeMessage`: svi `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: kompletna polja `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE od pet byteova; češći uvjeti dostupni su kao asocijirane konstante; uključuje istek vremena transakcije `25P04`, istek vremena neaktivne transakcije `25P03`, nedostupno zaključavanje `55P03`, istek vremena neaktivne sesije `57P05`, neuspjela transakcija `25P02`, mrtva blokada `40P01` i operacija nedopuštena u aktivnoj transakciji `25001`.
- `FieldDescription`: naziv stupca, OID tablice, broj atributa, OID tipa, širina, modifikator tipa i format; `new_array` stvara stupac jedimenzionalnog niza i vraća `None` kada tip elementa nema OID niza.

### Kodiranje i ograničenja

- `WireBuf`: sučelje za ciljno kodiranje; `Vec<u8>` je zadana implementacija; mrežni sloj može ga implementirati za poolane buferove za slanje, čime se poruke pišu izravno u bufer.
- `MAX_FRAME_LEN`: zadano ograničenje po okviru od 64 MiB; najavljena duljina koja prelazi ovo ograničenje odbija se.
- `MAX_UNAUTH_FRAME_LEN`: ograničenje po okviru od 16 KiB prije završetka autenticacije, koje sprečava neautentificirane veze da povećaju trošenje buffera.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: gornje granice za broj parametara, broj stupaca rezultata i broj elemenata niza.
- `MAX_SASL_METHOD`: gornja granica za broj SASL mehanizama anonsiranih u jedinstvenom zahtjevu autenticacije.
- `MAX_STARTUP_PACKET_LEN`: Maksimalna veličina startnog paketa, usklađ

### OID-ovi tipova i Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ujedinjena mapiranja između skalarnih i poljnih OID-ova, izravno ponovno korištenje `anydb_pg_err::OidMap` i `SqlType` bez održavanja duplicirane tablice poljnih OID-ova; `typlen` pokriva tipove fiksne širine, `cstring` je `-2`, `vector` je tip promjenjive dužine.
- `DynamicOidMap`: uči dinamičke OID-ove od izdavača na temelju `Type ('Y')` u toku replikacije; podržava dvosmjerno traženje po OID-u ili imenu tipa za `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` i `vector`.
- `encode_datum_text`, `encode_datum_binary`: cijeli brojevi upisuju se pomoću `itoa`, a decimalni brojevi pomoću `zmij` izravno u izlazni međuspremnik.
- `encode_datum_typed`: razlikuje tekstualni prefiks i binarnu `is_cidr` zastavicu između `inet` i `cidr` prema vrsti stupca; dodaje `+00` pomak na tekst `timestamptz`.
- `DecodeBuf`: tekstualno i binarno dekodiranje; tekstualni i bajtni nizovi posuđuju se iz ulaza, dok `numeric`, eskapirani `bytea`, `vector` i binarni `varbit` posuđuju se iz internog međuspremika.
- Obuhvaća `bool`, sve širine cijelih brojeva, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` i `numeric`.
- `pg_lsn` dekodira se u `Uint8`, a tekst `varbit` u `Text`; nijedan od njih nema posvećenu varijantu u `Datum`.
- `infinity` za `timestamp` i višedimenzionalni nizovi izvan su opsega kojeg `Datum` može izraziti; vraća se pogreška `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: tekstualni i binarni formati za jednodimenzionalne nizove, kodiranje svakog elementa prema njegovoj deklariranoj vrsti.
- `encode_record_binary`, `decode_record_binary`: binarni slijed polja za anonimni kompozitni `record` (OID 2249); sadržaji polja zadržavaju se nepromijenjeni prema svojim vrstama, a nizovi poput `text[]` mogu biti ugniježdeni.
- `encode_record_array_binary`, `decode_record_array_binary`: binarni povratni prolaz za nizove `_record` (OID 2287); zaglavlje niza i duljina svakog elementa parsiraju se uniformno putem strukture fiksne veličine.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` strukture fiksne veličine koje koriste big-endian `I32`/`U32`; prefiksi nizova i kompozitnih zapisa više se ne isecaju ručno po bajtnom pomaku.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standardne OID konstante za `record`, `_record` i `unknown`; `unknown` parametri vezuju se kao tekst u oba formata, tekstualnom i binarnom.

### SCRAM i MD5

- `ServerSecret`: parsiranje, generiranje i emitiranje `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- I klijent i poslužitelj primjenjuju SASLprep (RFC 4013) na lozinku prije PBKDF2; ako normalizacija nije moguća, vraća se na sirove bajtove, u skladu s PostgreSQLom.
- `ServerExchange`: trokorak rukovanje na poslužiteljskoj strani; `client_first` vraća `server-first-message`, `client_final` provjerava dokaz i vraća `server-final-message`.
- `ClientExchange`: rukovanje na klientskoj strani; `first`, `final_message`, `verify_server_final`.
- `md5_password`: proizvodi naslijeđeni PostgreSQL odgovor `md5(md5(password || user) || salt)`.

### Logička replikacija

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) i `HotStandbyFeedback` (`'h'`) na `CopyBoth` toku; kodiranje izostavlja vanjski `CopyData` marker, a `parse` također prihvaća payload.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, plus streaming transakcije v2, v3 `BeginPrepare ('b')`/dvofazne, i v4-prošireni `StreamAbort`; `Prepare` i `StreamPrepare` dijele isti raspored, oba započinju s `flag`. Od v2 nadalje, streaming transakcije smještaju `xid` odmah nakon marker bajta `Message`/`Type`/`Relation`, a `parse_in_stream` je osiguran.
- `PgOutputVersion`: `V1` do `V4`; `StreamAbort` nosi samo `xid` i `subxid` u v2/v3, v4 dodaje `abort_lsn` i `abort_time`; kodiranje i dekodiranje strogo odabiru raspored prema verziji.
- `TupleData`, `TupleValue`, `OldTuple`: zero-copy posuđivanje bajtova okvira za četiri tipa vrijednosti stupca `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: heksadecimalni prikaz i parsiranje `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` i `PG_EPOCH_UNIX_DAY` pružaju pomake od epohe 2000-01-01.

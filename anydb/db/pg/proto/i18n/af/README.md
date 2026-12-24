# anydb_pg_proto

In pure Rust-geïmplementeerde PostgreSQL v3-draadprotokol-kodeerder/ontkodeerder: ondersteun voor- en agterkant-boodskappe, bidireksionele SCRAM-SHA-256-handdruk, teks- en binêre formate wat met `anydb_base::Datum` interoperabel is, asook `CopyBoth` en `pgoutput` v1–v4 kodeerders/ontkodeerders vir logiese replikasie.

Geen asinkrone uitvoeringstyd-afhanklikheid nie; hou nie sokkie-eienaarskap nie. Boodskappe kers die ontvangste bytes direk; kodering skryf na die roeper-geïmplementeerde `WireBuf`, en die netwerklaag kan dit direk in gepooide stuurbuffers skryf en die vier-tee-lengteveld in plaas terugvul. Rammewerking en samevoeging word deur die netwerklaag hanteer; hierdie crate geld slegs die te-aantal per raam en die parameteraantal.

Vir uitgebreide opvraggings word `Parse`-parameter-OIDs, `Bind`-parameters se waardes en formaatkodes inlyn gestoor vir gangbare groottes (8 parameters, 2 formaatkodes); hierdie lysse word nie per boodskap op die hoop toegewees nie. Hoop-toewysing word slegs getrig wanneer die inlyn-kapasiteit oorskry word.

Die opstartfasie ondersteun v3.0 tot v3.2: die sleutellengte van `CancelRequest` en `BackendKeyData` word uit die draadlengte ontleed; v3.2 kan sleutels van 4 tot 256 bytes dra. `PG19_PARAMETER_STATUS` lys die standaardparameters wat die bediener nadat PG 19 se opstart voltooi is moet rapporteer.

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
  // Opstartparameters word van die bouwer gekers; moet tot kodering voltooi is lewe bly
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query en Sync is twee naburige boodskappe; die ontleder trek hulle opeenvolgend uit dieselfde bytsny uit
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Uitgebreide heelgetalle gebruik 'n vasgestelde OID en groot-eind-biniêre formaat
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

Sien `examples/wire_round_trip.rs` vir 'n volledige voorbeeld.

Die ontkode-uitslag word van die ingangsbytes gekers, dus moet die vorige boodskap verwerp word voordat die volgende ontleiding plaasvind.

### Outentikasi

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // In produksie kom die gelder van pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // 'n Vaste nonce verseker herhaalbaarheid; die bediener kan oorskakel na ServerExchange::random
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

Sien `examples/scram_handshake.rs` vir 'n volledige voorbeeld.

## API

### Opstart en Voorkant

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` in `CancelRequest` is 'n gekerde sny, met 'n lengtebeperking van 4 tot 256 bytes. Opstartparameters stel `user`, `database`, `options` en `application_name`-toegangsfunksies bloot.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokolweergawenummers; `SslRequest { direct }` merk 'n direkte TLS-verbinding aan, waarvan die eerste byte 'n TLS ClientHello is.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 opstartonderhandelingsparameters.
- `StartupParamBuilder`: voeg `name\0value`-parameterpare saam; `StartupParam` kers sy bytes-iterator.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: bepaal of die gedeelde `p`-merk as 'n platteks/MD5-wagwoord of 'n SASL-antwoord ontleed word.

### Agterkant

- `BeMessage`: bevat alle `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: volledige `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`-velde.
- `SqlState`: vyf-tee SQLSTATE; gangbare voorwaardes word as geassosieerde konstantes verskaf; sluit transaksietydout `25P04`, onaktiewe transaksietydout `25P03`, lous onbeskikbaar `55P03`, onaktiewe sessietydout `57P05`, transaksiefaal `25P02`, doodte `40P01`, en in 'n aktiewe transaksie verbode operasie `25001` in.
- `FieldDescription`: kolomnaam, tabel-OID, attribuutnommer, tipe-OID, breedte, tipemodifikateur en formaat; `new_array` genereer 'n een-dimensionele kolom en verskaf `None` as die elementtipe geen reeks-OID het nie.

### Enkodering en Beperkinge

- `WireBuf`: koderingsteiken-koppelvlak; `Vec<u8>` as verstek-implementasie; die netwerklaag kan hierdie koppelvlak vir gepooide stuurbuffers implementeer en boodskappe direk in die buffer skryf.
- `MAX_FRAME_LEN`: verstek-per-raam-beperking 64 MiB; 'n verklaarde lengte wat hierdie beperking oorskry word afgewys.
- `MAX_UNAUTH_FRAME_LEN`: per-raam-beperking van 16 KiB voor outentifikasie voltooi is, om onoutentiseerde verbindings te verhinder om buffergebruik te vergroot.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: beperkings op parameteraantal, resultaatkolomaantal en reekselement-aantal.
- `MAX_SASL_METHOD`: beperking op die aantal SASL-meganismes wat in 'n enkele outentifikasie-aanvraag aangekondig word.
- `MAX_STARTUP_PACKET_LEN`: maksimum opstartpakketafmeting, ooreenstemmend met PostgreSQL se 10 000 bytes.

### Tipe OIDs en Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: 'n verenigde toewysing tussen skalêre en reeks-OIDs, wat `anydb_pg_err::OidMap` en `SqlType` direk hergebruik sonder om dubbele reeks-OID-tae te handhaaf; `typlen` dek vaslengte-tipes, `cstring` is `-2`, `vector` is verslengte.
- `DynamicOidMap`: Leer dinamiese OID's van die uitgewer af op grond van `Type ('Y')` in die replikasiestroom; ondersteun tweerigtingsoekopdragte volgens OID of tydnaam vir `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` en `vector`.
- `encode_datum_text`, `encode_datum_binary`: Heelgetalle word direk met `itoa` in die uitvoerbuffer geskryf, en dryfpuntgetalle met `zmij`.
- `encode_datum_typed`: Maak onderskeid tussen die teksvoorvoegsel van `inet` versus `cidr` en die binêre `is_cidr`-vlag volgens die kolomtipe; voeg `+00`-verskuiwing by die `timestamptz`-teks.
- `DecodeBuf`: Dekodering van teks en binêre data; teks en bytestrengte word uit die invoer geleen, terwyl `numeric`, geëscapete `bytea`, `vector` en binêre `varbit` uit die interne buffer geleen word.
- Omvat `bool`, alle heelgetalbreedtes, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` en `numeric`.
- `pg_lsn` word as `Uint8` gedekodeer, en `varbit`-teks word as `Text` gedekodeer; geen van die twee het 'n eie variant in `Datum` nie.
- Die `infinity`-waarde van `timestamp` en multidimensionele arrays val buite `Datum` se uitdrukbare reikswye; 'n `Unsupported`-fout word teruggegee.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Teks- en binêre formate vir eendimensionele arrays, waar elke element volgens sy verklaarde tipe gekodeer word.
- `encode_record_binary`, `decode_record_binary`: Die binêre veldvolgorde van die anonieme saamgestelde tipe `record` (OID 2249); elke veldlading word volgens sy tipe onveranderd behou, en arrays soos `text[]` kan genest word.
- `encode_record_array_binary`, `decode_record_array_binary`: Binêre heen-en-weer-omsetting van `_record`-arrays (OID 2287); die arraykop en die lengte van elke element word eenvormig deur vaste-grootte-strukture ontleed.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-vaste-grootte-strukture wat groot-endianness `I32`/`U32` gebruik; die voorvoegsels van arrays en saamgestelde rekords word nie langer met die hand deur byteverskuiwings afgesny nie.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Standaard-OID-konstantes vir `record`, `_record` en `unknown`; `unknown`-parameters word in beide teks- en binêre formate aan teks gekoppel.

### SCRAM en MD5

- `ServerSecret`: Ontleed, genereer en lewer `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Sowel die kliënt as die bediener pas SASLprep (RFC 4013)-normalisering op die wagwoord toe voordat PBKDF2 uitgevoer word; indien normalisering misluk, word teruggevalla op die rou bytes, ooreenstemmend met PostgreSQL se gedrag.
- `ServerExchange`: 'n Driefase-bedienerhanddruk; `client_first` gee `server-first-message` terug, en `client_final` verifieer die bewys en gee `server-final-message` terug.
- `ClientExchange`: Kliëntkant-handdruk; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Genereer die ouerweergawe-PostgreSQL-respons `md5(md5(password || user) || salt)`.

### Logiese Replikasie

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) en `HotStandbyFeedback` (`'h'`) op `CopyBoth`-strome; die buitenste `CopyData`-merker word tydens kodering weggelaat, en `parse` aanvaar hierdie lading eweneens.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, asook v2-stroomtransaksies, v3 se `BeginPrepare ('b')`/tweefase-kommit en v4 se uitbreiding se `StreamAbort`; `Prepare` en `StreamPrepare` deel dieselfde uitleg en begin albei met `flag`. Sedert v2 plaas stroomtransaksies `xid` direk ná die `Message`/`Type`/`Relation`-merkbaitjie, en verskaf `parse_in_stream`.
- `PgOutputVersion`: `V1` tot `V4`; `StreamAbort` dra in v2/v3 slegs `xid` en `subxid`, v4 voeg `abort_lsn` en `abort_time` by; kodering en dekodering kies die uitleg streng volgens weergawe.
- `TupleData`, `TupleValue`, `OldTuple`: Zero-copy-leen van raambajte vir die vier kolomwaardetipes `'n'`, `'u'`, `'t'` en `'b'`.
- `PgLsn`: Heksadesimale vertoning en ontleiding van `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` en `PG_EPOCH_UNIX_DAY` verskaf verskuiwings relatief tot die 2000-01-01-epog.

# anydb_pg_proto

Puur Rust-kodek vir die PostgreSQL v3-geleidingsprotokol: voorkant- en agterkant-boodskappe, bidireksionele SCRAM-SHA-256-handdruk, teks- en binêre formate wat met `anydb_base::Datum` saamwerk, en `CopyBoth`- en `pgoutput` v1–v4-kodeks vir logiese replikasie.

Geen asinhroonste-runtime-afhanklikheid, geen sokketeiendom nie. Boodskappe leen die ontvangte bytes direk uit; kodering skryf na 'n deur die aanroeper geïmplementeerde `WireBuf`, wat die netwerklaag direk na gepoelde stuurbuffels kan skryf en die vier-teepte lengte op die plek kan invul. Raamwerk en samevoeging word deur die netwerklaag hanteer; hierdie krate valideer slegs per-ram bytaantalle en parametertellings.

Vir uitgebreide navrae word `Parse`-parameter-OID's, `Bind`-parameterwaardes en formakodes binne-in gestoor tot algemene groottes (8 parameters, 2 formakodes); geen per-boodskap-stapeltoewysing word vir hierdie lyste gemaak nie. Stapeltoewysing begin slegs wanneer die binne-in kapasiteit oorskry word.

Die beginfase ondersteun v3.0 tot v3.2: die sleutellengte vir `CancelRequest` en `BackendKeyData` word uit die op-geleide lengte ontleed, en v3.2 kan sleutels van 4 tot 256 bytes dra. `PG19_PARAMETER_STATUS` lys die standaardparameters wat 'n bediener moet rapporteer nadat PG 19 se begin voltooi het.

## Gebruik

### Boodskappe en Rame

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Beginparams leen van die bouwer; hulle moet lewensblywend bly totdat kodering voltooi is
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query en Sync is twee aangrensende boodskappe; die ontleerder onttrek hulle opeenvolgend van dieselfde byte-sny
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Uitgebreide heelgetalle gebruik 'n vaste OID en groot-endiand binêre formaat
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

Gedekodeerde resultate len van die invoeblikse, dus moet die vorige boodskap weggegooi word voor die volgende ontleding.

### Outentikasi

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // In produksie kom die verifier van pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // 'n Vaste nonce hou dinge herhaalbaar; bedieners kan oorskakel na ServerExchange::random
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

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; die `secret` in `CancelRequest` is 'n geleende sny met 'n lengtebeperking van 4 tot 256 blae. Opstartparameters blootstel `user`, `database`, `options` en `application_name`-toegangsmiddele.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokolversienummers; `SslRequest { direct }` fleg 'n direkte TLS-verbinding waar die eerste bliek die TLS ClientHello is.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 opstartonderhandelingsparameters.
- `StartupParamBuilder`: koppel `name\0value`-parameterspanne saam; `StartupParam` len sy bliek-iterator.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: kies of die gedeelde `p`-merkie as 'n plat/MD5-wagwoord of 'n SASL-respons ontleed word.

### Agterkant

- `BeMessage`: alle `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: volledige `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`-velde.
- `SqlState`: vyf-byte SQLSTATE; algemene toestande is beskikbaar as geassosieerde konstantes; sluit transaksietempo-out `25P04`, idle-in-transaksietempo-out `25P03`, slot nie beskikbaar nie `55P03`, idle sessietempo-out `57P05`, mislukte transaksie `25P02`, doodloop `40P01`, en operasie nie toegelaat in aktiewe transaksie nie `25001` in.
- `FieldDescription`: kolomnaam, tabel-OID, attribuutnommer, tipe-OID, breedte, tipemodifikator en formaat; `new_array` produseer 'n een-dimensionele reekskolom en retourneer `None` wanneer die elementtipe geen reeks-OID het nie.

### Enkodering en Beperkinge

- `WireBuf`: enkoderingsteikeninterfasie; `Vec<u8>` is die verstelde implementasie; die netwerflaag kan dit implementeer vir gepooide stuurbuffers om boodskappe direk in die buffer te skryf.
- `MAX_FRAME_LEN`: verstelde per-raamlimiet van 64 MiB; 'n verklaarde lengte wat hierdie limiet oorskry word afgewys.
- `MAX_UNAUTH_FRAME_LEN`: per-raamlimiet van 16 KiB voordat outentifikasie voltooi, om te voorkom dat onoutentifieerde verbindings buffergebruik vergroot.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: bo-geleentegrense vir parametersaam, resultaat-kolomgetal en reeselmentegetal.
- `MAX_SASL_METHOD`: bo-geleentegrens vir die aantal SASL-meganismes wat in 'n enkele outentifikasievraag aangekondig word.
- `MAX_STARTUP_PACKET_LEN`: Maksimum ontruimingspakketaamte, ooreenstemmend met PostgreSQL se 10000 byte.

### Tipe OIDs en Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: geenigde kartering tussen skaalre- en ree OID's, wat `anydb_pg_err::OidMap` en `SqlType` direk hergebruik sonder om 'n duplicatereeks-OID-tabel te handhaaf; `typlen` deks vaste-breedtetipes, `cstring` is `-2`, `vector` is veranderlike lengte.
- `DynamicOidMap`: leer dinamiese OIDs van die uitgewer op basis van `Type ('Y')` in die replicasie-strook; ondersteun tweerigtingsopsoek per OID of tipesnaam vir `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` en `vector`.
- `encode_datum_text`, `encode_datum_binary`: Heelgetalle word via `itoa` en komma-getalle via `zmij` direk in die uitvoerbuffer geskryf.
- `encode_datum_typed`: Ken die teksvoorvoegsel en binaêre `is_cidr`-vlag tussen `inet` en `cidr` op basis van die kolomtipe; voeg 'n `+00`-verskuiwing by die `timestamptz`-teks.
- `DecodeBuf`: Teks- en binaêre dekodering; teks- en tekenreeksstrengte len van die invoer, terwyl `numeric`, ontsnapte `bytea`, `vector` en binaêre `varbit` van 'n interne buffer len.
- Bedek `bool`, alle heelgetal-breedtes, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` en `numeric`.
- `pg_lsn` dekodeer na `Uint8` en `varbit`-teks dekodeer na `Text`; geen van beide het 'n gewyde variantasie in `Datum` nie.
- `infinity` vir `timestamp` en multidimensionele arrays is buite `Datum` se uitdragbare reeks; 'n `Unsupported`-fout word teruggegee.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Teks- en binaêre formatte vir een-dimensionele arrays; elke element word volgens sy verklaarde tipe gekodeer.
- `encode_record_binary`, `decode_record_binary`: Binaêre veldvolgorde vir 'n anonieme saamgestelde `record` (OID 2249); veldbelaste bly ongewysig volgens hul onderskeie tipes, en arrays soos `text[]` kan ingebed word.
- `encode_record_array_binary`, `decode_record_array_binary`: Binaêre rondrit vir `_record`-arrays (OID 2287); die array-kop en elke elementlengte word eenvormig via 'n vaste-grootte struktuur ontleed.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-vaste-grootte strukture wat big-endian `I32`/`U32` gebruik; array- en saamgestelde-recordvoorvoegsels word nie meer handmatig per byteskuiwing gesny nie.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Standaard OID-konstantes vir `record`, `_record` en `unknown`; `unknown`-parameters word as teks gekoppel in beide teks- en binaêre formatte.

### SCRAM en MD5

- `ServerSecret`: Ontleed, genereer en stuur `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Beska die kliënt as die bediener pas SASLprep (RFC 4013) op die wagwoord voor PBKDF2 toe; indien normalisering nie moontlik is nie, word terugevalla na die ruwe bytes, ooreenstemmend met PostgreSQL.
- `ServerExchange`: Driedraads bedienerkant-handdruk; `client_first` stuur `server-first-message` terug, `client_final` verifieer die bewys en stuur `server-final-message` terug.
- `ClientExchange`: Kliëntkant-handdruk; `first`, `final_message`, `verify_server_final`.
- `md5_password`: lewer die erfgenaam-PostgreSQL `md5(md5(password || user) || salt)`-respons.

### Logiese Replikasie

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), en `HotStandbyFeedback` (`'h'`) op 'n `CopyBoth`-stroom; kodering laat die buiterste `CopyData`-marker weg, en `parse` aanvaar die payload op dieselfde manier.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, plus v2-stroomtransaksies, v3 `BeginPrepare ('b')`/twee-fasies, en v4-geuitbreide `StreamAbort`; `Prepare` en `StreamPrepare` deel dieselfde uitleg, begin allebei met `flag`. Vanaf v2 aan plaas stroomtransaksies `xid` direk na die `Message`/`Type`/`Relation`-markerbyte, en `parse_in_stream` word verskaf.
- `PgOutputVersion`: `V1` tot `V4`; `StreamAbort` dra slegs `xid` en `subxid` in v2/v3, v4 voeg `abort_lsn` en `abort_time` by; kodering en ontkodering kies streng die uitleg per weergawe.
- `TupleData`, `TupleValue`, `OldTuple`: nul-kopies-borgen van raambytes vir die vier kolom-waardetipes `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: siksadecimale vertoning en ontleiding van `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` en `PG_EPOCH_UNIX_DAY` verskaf afwykings vanaf die 2000-01-01-epoog.

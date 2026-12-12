# anydb_pg_proto

’n Suiwer Rust-kodeerder/ontkodeerder vir die PostgreSQL v3-lynprotokol: voor- en agterkant-boodskappe, SCRAM-SHA-256 tweerigting-handdruk, koppeling aan die teks- en binêre formate van `anydb_base::Datum`, asook die `CopyBoth`- en `pgoutput`-kodeering/ontkoding vir v1–v4 wat vir logiese replikasie vereis word.

Geen afhanklikheid van ’n asynchrone tydraamwerk nie, en geen sokkel word gehou nie. Boodskappe leen die ontvangde grepe direk; kodering word geskryf in die aanroeper se `WireBuf`, en die netwerklaag kan direk na gepoolde stuurblokke skryf en die viergreplengte ter plaatse invul. Fragmentering en saamgevoegde pakkette is die netwerklaag se saak; hierdie crate verifieer slegs die grepaantal per raam en die parameteraantal.

Die `Parse`-parameter-OID’s, `Bind`-parameterwaardes en formaatkodes vir uitgebreide navrae word binne tipiese groottes direk ingelynk gestoor (8 parameters, 2 formaatkodes). Geen afsonderlike hoopgeheue word vir hierdie lyste in elke boodskap toegewys nie; slegs wanneer die ingelynde kapasiteit oorskry word, val dit terug na die hoop.

Die opstartfase ondersteun v3.0 tot v3.2: die sleutellengtes van `CancelRequest` en `BackendKeyData` word volgens die draadlengte ontleed; v3.2 kan sleutels van 4 tot 256 grepe dra. `PG19_PARAMETER_STATUS` verskaf die standaardparameters wat na PG 19 se opstartvoltooiing teruggestuur moet word.

## Gebruik

### Boodskappe en rame

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Opstartparameters leen die bouer; hulle moet bly bestaan totdat die kodering voltooi is
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Navrae en Sync is twee aangrensende boodskappe; die ontleder haal hulle opeenvolgend uit dieselfde greepsegment
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Uitgebreide heelgetalle gebruik ’n vaste OID en groot-einde-binêre formaat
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

Volledige voorbeelde is in `examples/wire_round_trip.rs` te vind.

Gedekodeerde resultate leen invoegte, dus moet die vorige boodskap weggewerp word voor die volgende ontleed.

### Outentisering

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // In werklike implementasie kom die verifier van pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Vaste nonce vir herhaalbaarheid; die bediener kan eerder ServerExchange::random gebruik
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

Volledige voorbeelde is in `examples/scram_handshake.rs` te vind.

## Koppelvlak

### Opstart en voorblad

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; die `secret` van `CancelRequest` is 'n geleene snit, met 'n lengtebeperking van 4 tot 256 bte. Opstartparameters bied `user`, `database`, `options` en `application_name` toegangsfunksies.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokolveernummers; `SslRequest { direct }` merk 'n direkte TLS-verbinding waar die eerste bte 'n TLS ClientHello is.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 opstartverhandelingsparameters.
- `StartupParamBuilder`: koppel `name\0value` parameterpare saam; `StartupParam` leen sy bte vir iterasie.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: kies die gedeelde `p`-vlag om as platteks/MD5-wagwoord of SASL-respons te ontleed.

### Agterblad

- `BeMessage`: al `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: volledige `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` velde.
- `SqlState`: vyfbte SQLSTATE; algemene kondisies word as geassosieerde konstantes verskaf; sluit transaksietydsverstreke `25P04`, onttrekkings-transaksietydsverstreke `25P03`, onbeskikbare slotte `55P03`, onttrekkingsessie-tydsverstreke `57P05`, mislukte transaksie `25P02`, doodsblokkering `40P01` en ongeskikte operasies binne 'n aktiewe transaksie `25001` in.
- `FieldDescription`: kolomnaam, tabel-OID, eienskapsnommer, tipe-OID, breedte, tipe-modifiseerder en formaats; `new_array` genereer 'n een-dimensionele kolom-lys, gee `None` terug wanneer die elementetipe geen kolom-lys-OID het nie.

### Kodering en beperkings

- `WireBuf`: koderingsdoel-koppelvlak, `Vec<u8>` is die verstekimplementasie; die netwerklaag kan dit vir gepoolde stuurblokke implementeer, sodat boodskappe direk in die stuurblokke geskryf word.
- `MAX_FRAME_LEN`: verstek boonste limiet per enkele raam 64 MiB; 'n verklaarde lengte wat die limiet oortref word geweier.
- `MAX_UNAUTH_FRAME_LEN`: boonste limiet per enkele raam 16 KiB vóór outentisering voltooi, om te vermy dat onoutentiseerde verbindinge die buffer vergroot.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: boonste limiete vir parameter-, resultaatkolom- en array-elementtelsels.
- `MAX_SASL_METHOD`: boonste limiet op die aantal SASL-meganismes wat in 'n enkele outentiseringsversoeke aangekondig word.
- `MAX_STARTUP_PACKET_LEN`: maksimum grootte van die aanvangspakket, ooreenstemmend met PostgreSQL se 10 000 grepe.

### Tipes, OID's en Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: 'n eenvormige toewysing tussen skalêre OID's en skikking-OID's; `anydb_pg_err::OidMap` en `SqlType` word direk hergebruik sonder om 'n dupliseerde skikking-OID-tabel te onderhou; `typlen` oorskry vaste-grootte-tipes, `cstring` is `-2`, en `vector` is van veranderlike grootte.
- `DynamicOidMap`: leer dinamiese OID's van die uitreiker volgens `Type ('Y')` in die replika-stroom; soek tweerigting volgens OID of tydnaam na `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` en `vector`.
- `encode_datum_text`, `encode_datum_binary`: heelgetalle word met `itoa` en dryfpuntgetalle met `zmij` direk in die uitvoerbuffer geskryf.
- `encode_datum_typed`: onderskei volgens kolomtipe die teksvoorvoegsels en binêre `is_cidr`-vlag vir `inet` en `cidr`; `timestamptz`-teks kry die `+00`-verskuiwing bygevoeg.
- `DecodeBuf`: ontsluit teks en binêre data; teks en bytestrings leen die invoer, terwyl `numeric`, ontsnapte `bytea`, `vector` en binêre `varbit` interne buffers leen.
- Oorskry `bool`, alle heelgetalbreedtes, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` en `numeric`.
- `pg_lsn` word as `Uint8` ontsluit, en `varbit`-teks word as `Text` ontsluit; geen van die twee het 'n afsonderlike variant in `Datum` nie.
- `timestamp` se `infinity` en multidimensionele skikkings val buite die bereik van `Datum`-representasies en lewer 'n `Unsupported`-fout.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: teks- en binêre formate vir eendimensionele skikkings; elke element word volgens sy verklaarde tipe gekodeer.
- `encode_record_binary`, `decode_record_binary`: die binêre veldvolgorde van anonieme saamgestelde `record` (OID 2249); die veldlading word volgens sy eie tipe onveranderd behou, en skikkings soos `text[]` kan genest word.
- `encode_record_array_binary`, `decode_record_array_binary`: binêre heen-en-weer-verwerking van `_record`-skikkings (OID 2287); die skikkingskop en die lengte van elke element word almal deur 'n vaste-grootte-struktuur ontleed.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: vaste-grootte `zerocopy`-strukture wat big-endian `I32`/`U32` gebruik; die voorvoegsels van skikkings en saamgestelde rekords word nie langer handmatig volgens byteverskuiwings opgesny nie.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standaard-OID-konstantes vir `record`, `_record` en `unknown`; `unknown`-parameters word in sowel teks- as binêre formate as teks gekoppel.

### SCRAM en MD5

- `ServerSecret`: ontleed, genereer en lewer `SCRAM-SHA-256$<iterasieaantal>:<sout>$<StoredKey>:<ServerKey>`.
- Die kliënt en bediener pas SASLprep (RFC 4013) op die wagwoord toe voor PBKDF2; as normalisering nie moontlik is nie, val dit terug op die oorspronklike grepe, ooreenstemmend met PostgreSQL.
- `ServerExchange`: die bediener se driestap-handdruk; `client_first` lewer `server-first-message` terug, en `client_final` verifieer die bewys en lewer `server-final-message` terug.
- `ClientExchange`: die kliënt se handdruk; `first`, `final_message` en `verify_server_final`.
- `md5_password`: genereer PostgreSQL se ou `md5(md5(password || user) || salt)`-antwoord.

### Logiese replikasie

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) en `HotStandbyFeedback` (`'h'`) op `CopyBoth`-stroming; tydens kodeering word die buitenste `CopyData`-merk weggelaat, en `parse` ontvang eweneens die lading.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, asook v2-stroomtransaksies, v3 `BeginPrepare ('b')`/tweefase en v4-uitbreiding `StreamAbort`; `Prepare` en `StreamPrepare` het dieselfde uitleg en begin albei met `flag`. Vanaf v2 volg die `xid` onmiddellik na die merkbajette van `Message`/`Type`/`Relation` in stroomtransaksies, en `parse_in_stream` word verskaf.
- `PgOutputVersion`: `V1` tot `V4`; `StreamAbort` bevat in v2/v3 slegs `xid` en `subxid`, terwyl v4 `abort_lsn` en `abort_time` byvoeg; kodeer- en ontsluitingsuitleg word streng volgens die weergawe gekies.
- `TupleData`, `TupleValue`, `OldTuple`: die vier kolomwaardes `'n'`, `'u'`, `'t'`, `'b'` nul-kopieer leen raambytes.
- `PgLsn`: `X/YYYYYYYY`-hexadecimale vertoning en ontleed; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` verskaf die 2000-01-01-epog-verskuiwing.

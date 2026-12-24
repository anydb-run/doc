# anydb_pg_proto

Gweithredu pur Rust o godwr/degodiwr protocol llinell PostgreSQL v3: mae'n cefnogi negeseuon blaen a gwaedd, lygru dwy-llif SCRAM-SHA-256, fformatiau testun a binari sy'n cydweithredio â `anydb_base::Datum`, a chodwr/degodiwr `CopyBoth` a `pgoutput` v1–v4 ar gyfer copïo gweithredol.

Dim dibyniaeth ar gyfnaint gweithredu asyncron; nid yw'n dal perchnogaeth stocet. Mae negeseuon yn borio'r bytiau a dderbynnir yn uniongyrchol; mae codiad yn ysgrifennu i `WireBuf` a weithredir gan y galwyr, gall haen y rhwydwaith ei ysgrifennu'n uniongyrchol i bwyll gyrru clydredig a chwestiwn y maes hyd pedair byt ar y safle. Cynull a chasglu wedi eu gweithredu gan haen y rhwydwaith; mae'r crate hyn yn dilysa dim ond nifer bytiau a nifer paramwrau pob frame.

Ar gyfer ceisiadau ehangu, OID paramwrau `Parse`, gwerthoedd paramwrau `Bind` a chodau fformat yn cael eu cadw mewn-llinell ar gyfer maint cyffredinol (8 paramwr, 2 god fformat); nid yw'r rhestrau hyn yn achodi bodleoliad stach y gweithrediad fesul neges. Dim ond pan fydd capasiti mewn-llinell yn cael ei gororfwynnu y mae bodleoliad stach yn cael ei achosi.

Mae cam cychwyn yn cefnogi v3.0 hyd v3.2: mae hyd allwedd `CancelRequest` a `BackendKeyData` yn cael ei ddarganfod o hyd y llinell, gall v3.2 gludio allweddau 4 hyd 256 byt. Mae `PG19_PARAMETER_STATUS` yn rhestru paramwrau safonol y dylai'r gweithredydd eu hysbysu ar ddiwedd cychwyn PG 19.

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
  // Paramwrau cychwyn a boriad o'r adeiladydd; rhaid iddynt aros byw hyd at cwblhau codiad
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query a Sync yw ddau neges cyfagos; mae'r darllunydd yn eu tynnu'n dilynol o'r un tranc bytiau
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Mae niferoedd estynedig yn defnyddio OID ficed a fformat binari mawr-genyn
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

Gweld `examples/wire_round_trip.rs` ar gyfer enghraifft lawn.

Mae canlyniadau degodiad yn cael eu poriad o'r bytiau mewnbwn, felly rhaid gollwng y neges flaenorol cyn y darluniad nesaf.

### Dibysgu

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Yn yr amgylchedd cynhyrchu, mae dilyswyr yn dod o pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Mae nonce sefydlog yn sicrhad atgynhyrchadwyedd; gall y gweithredydd newid i ServerExchange::random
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

Gweld `examples/scram_handshake.rs` ar gyfer enghraifft lawn.

## API

### Lansiadau a'r Rhan Flaen

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; mae `secret` yn `CancelRequest` yn tranc a boriad, hyd terfynedig i 4 hyd 256 byt. Mae paramwrau cychwyn yn esblygu hydrysodwyr `user`, `database`, `options` a `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: rhifau fersiwn y protocol; mae `SslRequest { direct }` yn nodi cysylltiad TLS uniongyrchol, ei chyntef byt yw TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: paramedrau cydsyniad lansiadu PG 19.
- `StartupParamBuilder`: yn casglu paryau paramwrau `name\0value`; mae `StartupParam` yn borio ei gytgwrnydd bytiau.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: yn penderfynu a yw'r `p` flag cyfannol yn cael ei darllen fel cyfrìn testun plaen/MD5 neu ateb SASL.

### Cefndir

- `BeMessage`: yn cynnwys pob `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: meysydd `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` cyflawn.
- `SqlState`: SQLSTATE pumpum byt; mae amodau cyffredin yn cael eu darparu fel cysonion cysylltiedig; mae'n cynnwys amser terfyn gweithrediad `25P04`, amser terfyn gweithrediad tregus `25P03`, clo annhysg `55P03`, amser terfyn sesiwn tregus `57P05`, gwall gweithrediad `25P02`, rhwygwastad `40P01`, a gweithrediad wedi'i wrthod mewn gweithrediad weithredol `25001`.
- `FieldDescription`: enw colofn, OID tabl, rhif atribwt, OID math, lled, moddydd math a fformat; mae `new_array` yn cynhyrchu colofn array un-dimensiwn, yn dychwelyd `None` pan nad oes OID array gan y math elfen.

### Codio a Ffiniau

- `WireBuf`: rhyngwyneb nodwedd codiad; `Vec<u8>` fel gweithrediad diofyn; gall haen y rhwydwaith weithredu'r rhyngwyneb hwn ar gyfer pwyll gyrru clydredig, yn ysgrifennu negeseuon yn uniongyrchol i'r pwyll.
- `MAX_FRAME_LEN`: terfyn dronfesul 64 MiB; bydd hyd datgannedig sy'n eithaf i'r terfyn hwn yn cael ei wrthod.
- `MAX_UNAUTH_FRAME_LEN`: terfyn dronfesul cyn penderfynu dilyswchyd 16 KiB, yn atal cysylltiad heb ei dderbynu o ehangu defnydd pwylliau.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: terfynau ar nifer paramwrau, nifer colofnau canlyniad a nifer elfennau array.
- `MAX_SASL_METHOD`: terfyn ar nifer mecanyddion SASL a hysbyseir mewn cais dilyswchyd unigol.
- `MAX_STARTUP_PACKET_LEN`: maint mwyaf pecyn cychwyn, cyson â 10000 byt PostgreSQL.

### OIDau Math a Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapio unedig rhwng OIDau sgwlaidd a array, yn ailddefnyddio `anydb_pg_err::OidMap` a `SqlType` yn uniongyrchol, dim angen cadw tabl OID array cyfannol arall; mae `typlen` yn gorwedd ar fathau hyd ficed, mae `cstring` yn `-2`, mae `vector` yn newidiol hyd.
- `DynamicOidMap`: dysgu OIDau ddeinamig o'r cyhodrydd ar sail `Type ('Y')` yn y llif ailgopïo; cefnoga `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` a `vector` gyda hledlawn ddwyol yn ôl OID neu enw math.
- `encode_datum_text`, `encode_datum_binary`: ysgrifennir cyfanrifau'n uniongyrchol i'r byffr allbwr gyda `itoa`, tymorwyr gyda `zmij`.
- `encode_datum_typed`: gwahanu rhagddodiad testun `inet` a `cidr` a rhagorod `is_cidr` cyfnodol yn ôl math colofn; ychwanegu cyfferyd `+00` i destun `timestamptz`.
- `DecodeBuf`: dadcodi testun a chyfnodol; borir strwyngau testun a strwyngau byth o'r mewnllinell, tra bod `numeric`, `bytea` wedi esciwnio, `vector` a `varbit` cyfnodol wedi eu bori o'r byffr mewnol.
- Mae'n cwmpasu `bool`, pob lled cyfanrif, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` a `numeric`.
- Dadcodir `pg_lsn` fel `Uint8`, testun `varbit` fel `Text`; nid oes amrywiad penodol iddynt mewn `Datum`.
- Mae `infinity` ar gyfer `timestamp` a threfedi lluosog-dimensiynol y tu hwnt i'r ystod y gall `Datum` ei mynegu; caiff gwall `Unsupported` ei darganfod.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: fformat testun a chyfnodol trefedi un dimensiwn, codiwyd un elfennig ar ôl un yn ôl y math a ddatgannwyd.
- `encode_record_binary`, `decode_record_binary`: dilyniant meudrefn cyfnodol ar gyfer y math cyfansoddiol anenw `record` (OID 2249); cadw gwarthefnau meudrefn fel y maent yn ôl math, gall trefedi fel `text[]` gollwng.
- `encode_record_array_binary`, `decode_record_array_binary`: taith-ôl cyfnodol ar gyfer trefedi `_record` (OID 2287); pennawd y trefad a hyd pob elfennig eu dadansoddi'n gyson trwy strwythur maint-sefydlog.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: strwythurau `zerocopy` maint-sefydlog sy'n defnyddio `I32`/`U32` big-endian; nid yw rhagddodiadau trefedi a chofnodion cyfansoddiadol yn cael eu hollenni'n llaw trwy leoliadau byth bellach.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: cysonion OID safonol ar gyfer `record`, `_record` a `unknown`; caiff paramedrau `unknown` eu rheol fel testun yn y ddwy fformat (testun a chyfnodol).

### SCRAM a MD5

- `ServerSecret`: dadansoddi, cynhyrchu a chadwyni `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Mae'r cliciant a'r gweinydd yn gweithredu SASLprep (RFC 4013) ar y cyfrinair cyn PBKDF2; os na ellir cyfaddwno, caiff y bythiau gwreiddiol eu ddefnyddio, yn gyson â chynllun PostgreSQL.
- `ServerExchange`: llaw-llinell gweinydd tri phroses; mae `client_first` yn darganfod `server-first-message`, mae `client_final` yn dilysu'r tystiolaeth ac yn darganfod `server-final-message`.
- `ClientExchange`: llwybr y clyllunwr; `first`, `final_message`, `verify_server_final`.
- `md5_password`: cynhyrchu ateb `md5(md5(password || user) || salt)` PostgreSQL hynafol.

### Deiladwaith Lleol

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) a `HotStandbyFeedback` (`'h'`) ar y llif `CopyBoth`; caiff y marc allanol `CopyData` ei beidio wrth godi, mae `parse` hefyd yn derbyn y gwarthefn honno.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, a hefyd masnachion llifol v2, `BeginPrepare ('b')`/masnach ddwy-ffase v3 a `StreamAbort` wedi ei ymestyn v4; mae `Prepare` a `StreamPrepare` yn rhannu'r un fformat, pob un yn dechrau â `flag`. O v2, mae masnachion llifol yn gosod `xid` yn syth ar ôl y bythiau marc `Message`/`Type`/`Relation`, ac yn darparu `parse_in_stream`.
- `PgOutputVersion`: `V1` hyd at `V4`; mae `StreamAbort` yn v2/v3 yn cario `xid` a `subxid` yn unig, mae v4 yn ychwanegu `abort_lsn` a `abort_time`; mae codi a dadcodi yn dewis y fformat yn gryf yn ôl fersiwn.
- `TupleData`, `TupleValue`, `OldTuple`: bori ffram bythiau copïau sero ar gyfer pedwar math gwerth colofn `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: dangos a dadansoddi hexadegol `X/YYYYYYYY`; mae `PG_EPOCH_UNIX_MICRO` a `PG_EPOCH_UNIX_DAY` yn darparu gwahanion gwerth yn nherm o epoch 2000-01-01.

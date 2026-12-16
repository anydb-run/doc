# anydb_pg_proto

Codect Rust pur ar gyfer protocol gwifff PostgreSQL v3: negeseuon blaen-ddolen a chefnddin, llawgrym SCRAM-SHA-256 deu-gyfeiriadol, fformatiau testun a binodeiddiol sy'n cyfleo â `anydb_base::Datum`, a chodeciau `CopyBoth` a `pgoutput` v1–v4 ar gyfer ailadroddiad rhesymegol.

Dim dibyniaeth ar rynewidyn anhynryddol, dim deallbyddiad sôc. Mae negeseuon yn eisiau'r bythysau a dderifyd yn uniongyrchol; mae codi yn ysgrifennu i `WireBuf` a weithredir gan yr alwadwr, y gall haen rhwydwaith ei ysgrifennu'n uniongyrchol i ffwirddoedd anfon cledred ac adlenwi'r hyd pedair bythysg yn lle. Mae fframio a chydleihau yn cael eu trin gan haen rhwydwaith; nid yw'r crate hon ond yn dilysu cyfrifau bythysg fesul ffram a chyfrifau paramedrau.

Ar gyfer ymholiadau estynedig, caiff OIDs paramedrau `Parse`, gwerthoedd paramedrau `Bind`, a chodau fformat eu cadw mewn llinell hyd at faintiau cyffredin (8 paramedrau, 2 gôd fformat); nid yw allweddolyn heap fesul neges yn cael ei wneud ar gyfer y rhestrau hyn. Mae allweddolyn heap yn dechrau dim ond pan fydd cynhwysedd mewn llinell wedi'i orfu.

Mae'r cam cychwyrthol yn cynnal o v3.0 i v3.2: caiff hyd yr allwedd ar gyfer `CancelRequest` a `BackendKeyData` ei parsio o hyd ar y wifff, ac gall v3.2 gario allweddau o 4 i 256 o bythysg. Mae `PG19_PARAMETER_STATUS` yn rhestru'r paramedrau safonol y dylea gweinydd eu hadrodd ar ôl i gychwyn PG 19 orffen.

## Defnydd

### Negeseuon a Fframau

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Mae paramedrau cychwyrthol yn eisiau o'r adeiladwr; maent yn gorfod aros yn fyw tan i godi orffen
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Mae Query a Sync yn ddau neges gyfagos; mae'r parsewr yn eu tynnu'n dilynol o'r un tranc bythysg
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Mae cyfanrifau estynedig yn defnyddio OID sefydlog a fformat binodeiddiol mawr-endian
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

Gweler `examples/wire_round_trip.rs` er enghraifft lawn.

Mae canlyniadau dadgwylio'n bori o'r bytiau mewnbwedd, felly rhaid i'r neges flaenorol gael ei hebrwydd cyn yr adran ddadansoddi nesaf.

### Dibysgu

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Yn y cynhyrchiad, daw'r gwirio o pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Mae nonce sefydus yn cadw pethau'n adroddadwy; gellir i weithfynhonnau newid i ServerExchange::random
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

Gweler `examples/scram_handshake.rs` er enghraifft lawn.

## API

### Lansiadau a'r Rhan Flaen

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; mae `secret` yn `CancelRequest` yn slis a borir gydag terfyn hyd o 4 i 256 o bythau. Mae paramedrau lansiadu'n datgelu hygyrchwyr ar gyfer `user`, `database`, `options`, ac `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: rhifau fersiwn y protocol; `SslRequest { direct }` yn nodi cysylltiad TLS union lle mae'r byt cyntaf yn TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: paramedrau cydsyniad lansiadu PG 19.
- `StartupParamBuilder`: yn cyfuno parau paramedrau `name\0value`; mae `StartupParam` yn bori ei iteradur byta.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: yn dewis a yw ymarwr `p` a rannir yn cael ei dadansoddi fel cyfrinair plaen/MD5 neu ateb SASL.

### Cefndir

- `BeMessage`: pob `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: pob maes `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE pump-e; mae amodau cyffredin ar gael fel cysonion cysylltiedig; mae terfyn amser gweithgaredd `25P04`, terfyn amser tawel mewn gweithgaredd `25P03`, gloi ddim ar gael `55P03`, terfyn amser sesiwn tawel `57P05`, gweithgaredd methiedig `25P02`, gwrthdalo `40P01`, a gweithred ddim yn cael ei chadw mewn gweithgaredd gweithgareddol `25001`.
- `FieldDescription`: enw colofn, OID tabl, rhif elfen, OID math, lled, moddydd math, a fformat; mae `new_array` yn cynhyrchu colofn arae un-dimensiwn, yn dychwelyd `None` pan nad oes OID arae i fath yr elfen.

### Codio a Ffiniau

- `WireBuf`: rhyngwyneb targed codio; mae `Vec<u8>` yw'r gweithreddiad rhagosodedig; gall haen y rhwydwaith ei weithredu ar gyfer bwfferau anfon gwelyddol i ysgrifennu negeseuon yn uniongyrchol i'r pwffr.
- `MAX_FRAME_LEN`: terfyn fesul ffrâm rhagosodedig o 64 MiB; mae hyd a dderbynnir yn eithafol at y terfyn hwn yn cael ei wrthod.
- `MAX_UNAUTH_FRAME_LEN`: terfyn fesul ffrâm o 16 KiB cyn llawn gwiriad, atal cysylltiadau anghofrestredol o gynyddu defnydd pwffr.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: terfynau uchaf ar nifer paramedr, nifer colofnau canlyniad, a nifer elfennau arae.
- `MAX_SASL_METHOD`: terfyn uchaf ar nifer mecanweithiau SASL a gyhoeddir mewn cais gwirio unigol.
- `MAX_STARTUP_PACKET_LEN`: maint mwyaf pacêt cychwyn, yn cyfateb i 10000 byted PostgreSQL.

### OIDau Math a Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapio unedig rhwng OIDau sgwlar a arae, yn ailddefnyddio `anydb_pg_err::OidMap` a `SqlType` yn uniongyrchol heb gynnal tabl OID arae duplog; mae `typlen` yn gorwedd ar fathau lled sefydlog, mae `cstring` yn `-2`, mae `vector` yn lled newidol.
- `DynamicOidMap`: yn dysgu OIDau dynamig o'r cyhoeddwyr yn seiliedig ar `Type ('Y')` yn y llif adlen; yn cefnogi chwiliu dwygyfeiriadol gan OID neu enw math ar gyfer `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, a `vector`.
- `encode_datum_text`, `encode_datum_binary`: cyfanrifau yn cael eu ysgrifennu trwy `itoa` a rhifau deg trwy `zmij` yn uniongyrchol i'r cwpan allbwynt.
- `encode_datum_typed`: gwahaniaethir rhwng y rhagosodiad testun a'r rhagor binodeu `is_cidr` rhwng `inet` a `cidr` yn seiliedig ar fath y golum; mae iawndal `+00` yn cael ei ychwanegu at destun `timestamptz`.
- `DecodeBuf`: dad-degoding testun a binodeu; mae noddau testun a bythynau yn borio o'r mewnbwn, tra bod `numeric`, `bytea` mewn ffurf ffugfug, `vector`, a `varbit` binodeu yn borio o gwan internau.
- Mae'n cwmpasu `bool`, pob lled cyfanrhif, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, a `numeric`.
- Dad-degodes `pg_lsn` i `Uint8` a thext `varbit` i `Text`; nid oes amrywiad penodol ar y ddau yn `Datum`.
- Mae `infinity` ar gyfer `timestamp` a chyfwbradau lluosog ddim o fewn ystod `Datum`; dychelyir gwall `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: fformatau testun a binodeu ar gyfer cyfwbradau un-dimensiwn, gan godi pob elfen yn ôl ei math a ddatgansoddir.
- `encode_record_binary`, `decode_record_binary`: dilyniad maed binodeu ar gyfer `record` cyfansawdd an-enwyn (OID 2249); mae cynyrrau'r maed yn cael eu cadw fel maed yn ôl eu mathau priodol, a gall cyfwbradau fel `text[]` fod wedi'u nyddio.
- `encode_record_array_binary`, `decode_record_array_binary`: taith dro binodeu ar gyfer cyfwbradau `_record` (OID 2287); mae pennawd y gwythryd a hyd pob elfen yn cael eu dad-llunio'n unffurfol trwy strwythur maint sefydlog.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: strwythurau `zerocopy` maint sefydlog sy'n defnyddio `I32`/`U32` mawr-oedd; nid yw rhagosodiadau cyfwbradau a recordau cyfansawdd yn cael eu torri'n llawel trwy leoliad beit heddiw.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: cysonion OID safonol ar gyfer `record`, `_record`, a `unknown`; mae paramwdr `unknown` yn cael eu rhwymo fel testun mewn y ddau fformat testun a binodeu.

### SCRAM a MD5

- `ServerSecret`: dad-llunio, cynhyrchu, ac allynnu `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Mae'r clyllunwr a'r gweinydd yn cymhlygu SASLprep (RFC 4013) i'r cyfrinair cyn PBKDF2; os nad yw normaleiddio'n bosib, disgynwch i'r beidynau craidd, yn gyson â PostgreSQL.
- `ServerExchange`: llwybr gweinydd tair cam; dychwela `client_first` y `server-first-message`, a chywir `client_final` y dystian ac yn dychwelyd `server-final-message`.
- `ClientExchange`: llwybr y clyllunwr; `first`, `final_message`, `verify_server_final`.
- `md5_password`: cynhyrchir ymateb traddodiadol PostgreSQL `md5(md5(password || user) || salt)`.

### Deiladwaith Lleol

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), a `HotStandbyFeedback` (`'h'`) ar lyn `CopyBoth`; mae'r amgodiad yn gadael y marcyn `CopyData` allanol, ac mae `parse` hefyd yn derbyn y cwt.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, yn ogystal â thranzactiynau llifo v2, `BeginPrepare ('b')`/dwy-ffased v3, ac `StreamAbort` v4-ehangu; mae `Prepare` a `StreamPrepare` yn rhannu'r un finiad, maent bob un yn dechrau gyda `flag`. O v2 ymlaen, mae tranzactiynau llifo yn gosod `xid` yn union ar ôl y beit marcyn `Message`/`Type`/`Relation`, ac mae `parse_in_stream` yn cael ei ddarparu.
- `PgOutputVersion`: o `V1` i `V4`; mae `StreamAbort` yn cario `xid` a `subxid` yn unig yn v2/v3, mae v4 yn ychwanegu `abort_lsn` ac `abort_time`; mae amgodiad a datgodiad yn dewis y finiad yn llym yn ôl fersiwn.
- `TupleData`, `TupleValue`, `OldTuple`: benthyciaeth copin-sero o fityrau ffrâm ar gyfer y pedwar math werth colofn `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: dangos a pharseio hexa o `X/YYYYYYYY`; mae `PG_EPOCH_UNIX_MICRO` a `PG_EPOCH_UNIX_DAY` yn darparu gwahaniaethau o'r epoc 2000-01-01.

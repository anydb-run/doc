# anydb_pg_proto

Codec pur Rust ar gyfer protocol llinell PostgreSQL v3: negesau blaen a chefn, cydweithrediad deugyfeiriadol SCRAM-SHA-256, fformatau testun a deunyddol yn rhyngweithio â `anydb_base::Datum`, yn ogystal â chodydd a ddechodydd `CopyBoth` a `pgoutput` v1–v4 sydd eu hangen ar gyfer gopio rhesymegol.

Ddim yn dibynnu ar amserlen weithredol asyncronaidd, ac nid yw'n dal socket. Mae'r negesau'n benthygu'r bythau a dderbynnir yn uniongyrchol; mae codio'n ysgrifennu i `WireBuf` a weithredir gan y galw, ac mae haen y rhwydwaith yn gallu ysgrifennu'n uniongyrchol i flociau anfon wedi'u poolio a llenwi hyd pedair byth yn ei lle. Mae haen y rhwydwaith yn gyfrifol am rannu a chlymu negesau; dim ond nifer y bythau fesul ffrâm a nifer y paramedrau yw'r crate hwn yn eu gwirio.

Mae OIDau paramedrau `Parse` ymholiadau estynedig, gwerthoedd paramedrau `Bind` a chodau fformat yn cael eu storio'n llinol uniongyrchol (8 paramedr, 2 god fformat) ar y graddfa gyffredin; nid yw pob neges yn neilltuo cof ystod ar wahân i'r rhestrau hyn. Dim ond pan fydd y capasiti linol yn cael ei gorwyo y troir yn ôl i'r ystod.

Mae'r cam cychwyn yn cefnogi v3.0 i v3.2: mae hyd allwedd `CancelRequest` a `BackendKeyData` yn cael ei ddehongli yn ôl hyd y llinell; gall v3.2 gario allwedd o 4 i 256 byth. Mae `PG19_PARAMETER_STATUS` yn rhoi'r paramedrau safonol y dylid eu hanfon yn ôl ar ôl i PG 19 gwblhau'r cam cychwyn.

## Defnydd

### Negesau a fframiau

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Mae paramedrau cychwyn yn benthygu'r adeiladwr, felly rhaid eu cadw'n fyw hyd nes i'r codio orffen
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Mae ymholiad a Sync yn ddau neges gyfagos, ac mae'r dehonglydd yn eu tynnu'n dilynol o'r un darn o fiau
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Mae rhifau cyfan estynedig yn defnyddio OID sefydlog a fformat deunyddol mawr-bend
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

Gweler `examples/wire_round_trip.rs` am enghraifft gyflawn.

Mae canlyniadau'r ddechodydd yn benthygu'r bythau mewnbwn, felly rhaid dileu'r neges flaenorol cyn y dehongliad nesaf.

### Dilysiad

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Mewn gweithrediad go iawn, mae'r gwirhyddwr yn dod o pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Mae nonce sefydlog yn ei gwneud hi'n haws ail-greu'r sefyllfa; gall y gweinydd ddefnyddio ServerExchange::random yn lle hynny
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

Gweler `examples/scram_handshake.rs` am enghraifft gyflawn.

## Rhyngwynebau

### Cychwyn a blaen

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; mae `secret` `CancelRequest` yn slice benthyg, gyda hyd o 4 i 256 byth. Mae paramedrau cychwyn yn darparu mynedwyr ar gyfer `user`, `database`, `options` ac `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: rhifau fersiwn y protocol; mae `SslRequest { direct }` yn nodi cysylltiad TLS uniongyrchol lle mae'r byth cyntaf yn TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: paramedrau cyfarch cychwyn PG 19.
- `StartupParamBuilder`: yn atodi parau paramedr `name\0value`; mae `StartupParam` yn defnyddio ei iteriadau bythau benthyg.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: yn dewis a yw'r marc `p` a rennir yn cael ei ddehongli fel cyfrinair testun clir/MD5 neu fel ymateb SASL.

### Cefn

- `BeMessage`: pob `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: pob maes `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` yn llawn.
- `SqlState`: SQLSTATE pump byth; mae amodau cyffredin ar gael fel cysonion cysylltiedig; cynhwysir amser terfyn trafodyn `25P04`, amser terfyn trafodyn gwag `25P03`, clo ddim ar gael `55P03`, amser terfyn sesiwn wag `57P05`, trafodyn methus `25P02`, fflwch `40P01` a gweithredwriaethau wedi'u gwahardd o fewn trafodyn gweithredol `25001`.
- `FieldDescription`: enw colofn, OID tabl, rhif prioddeb, OID math, lled, addasu math a fformat; mae `new_array` yn cynhyrchu colofn rhestr un-dimensiwn, ac os nad oes gan y math elfennau OID rhestr, mae'n dychwelyd `None`.

### Codio a chyfyngiadau

- `WireBuf`: rhyngwyneb targed codio; `Vec<u8>` yw gweithrediad rhagosodedig. Gall haen y rhwydwaith ei weithredu ar gyfer blociau anfon wedi'u poolio, gan alluogi negesau i'w hysgrifennu'n uniongyrchol i'r blociau anfon.
- `MAX_FRAME_LEN`: terfyn rhagosodedig un ffrâm o 64 MiB; os yw'r hyd a ddatganir yn fwy na'r terfyn, caiff ei wrthod.
- `MAX_UNAUTH_FRAME_LEN`: terfyn un ffrâm o 16 KiB cyn gwblhau dilysiad, i atal cysylltiadau heb eu dilysu rhag ehangu'r byffer.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: terfynau cyfrif paramedrau, colofnau canlyniad ac elfennau rhestr.
- `MAX_SASL_METHOD`: terfyn ar nifer y mecanweithiau SASL a gyhoeddir mewn cais dilysiad unigol.
- `MAX_STARTUP_PACKET_LEN`: uchafswm maint y pecyn cychwyn, yn gyson â 10000 bait PostgreSQL.

### Mathau OID a Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapio unedig ar gyfer OID sgalar a OID array, gan aildefnyddio `anydb_pg_err::OidMap` a `SqlType` yn uniongyrchol heb gynnal tabl ailadroddus o OID array; mae `typlen` yn gorchuddio mathau lled sefydlog, mae `cstring` yn `-2`, ac mae `vector` yn newidol.
- `DynamicOidMap`: dysgu OIDau dynamig y rhyddhwr yn ôl `Type ('Y')` yn y llif copi, a chwilio'n ddeuol yn ôl OID neu enw math am `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` a `vector`.
- `encode_datum_text`, `encode_datum_binary`: ysgrifennu cyfanrifau'n uniongyrchol i'r bwffer allbynnol gan ddefnyddio `itoa`, a rhifau ffloat gan ddefnyddio `zmij`.
- `encode_datum_typed`: gwahaniaethu rhwng rhagflaenyn testun `inet` a `cidr` a'r fanwyd `is_cidr` binwrol yn ôl math y golofn; ychwanegu symudiad `+00` at destun `timestamptz`.
- `DecodeBuf`: dadgodiad testun a binwrol; mae testun a strigau bait yn benthygu'r mewnbwn, tra bod `numeric`, `bytea` wedi'i ymddangos, `vector` a `varbit` binwrol yn benthygu'r bwffer mewnol.
- Gorchuddio `bool`, pob lled cyfanrif, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` a `numeric`.
- Dadgodi `pg_lsn` yn `Uint8`, a dadgodi testun `varbit` yn `Text`; nid oes gan y ddau amrywiad annibynnol yn `Datum`.
- Nid yw `infinity` `timestamp` na chyfresi aml-dimensiwn o fewn cwmpas mynegiad `Datum`, felly dychwelir gwall `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: fformatiau testun a binwrol ar gyfer array un-dimensiwn, gan godio pob elfen yn ôl ei fath ymgynhwysedig.
- `encode_record_binary`, `decode_record_binary`: dilyniant meysydd binwrol ar gyfer `record` cymhleth di-enw (OID 2249), gan gadw llwyth pob maes yn ei fformat gwreiddiol yn ôl ei fath, a gallu cynnwys array fel `text[]` yn nyfnach.
- `encode_record_array_binary`, `decode_record_array_binary`: mynd a dod binwrol ar gyfer array `_record` (OID 2287), lle dadansoddir pennyn yr array a hyd pob elfen yn unigol gan strwythurau lled sefydlog.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: strwythurau lled sefydlog `zerocopy` sy'n defnyddio `I32`/`U32` mawr-end; nid oes angen torri rhagflaenynau array a recordiau cymhleth yn llaw yn ôl offset bait bellach.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: cysonion OID safonol ar gyfer `record`, `_record` a `unknown`; mae paramedr `unknown` yn cael ei gysylltu fel testun mewn fformatiau testun a binwrol.

### SCRAM a MD5

- `ServerSecret`: dadansoddi, cynhyrchu a allbynnu `SCRAM-SHA-256$<nifer yr ailadroddiadau>:<halen>$<StoredKey>:<ServerKey>`.
- Mae'r cleient a'r gweinydd yn cymhwyso SASLprep (RFC 4013) i'r cyfrinair cyn PBKDF2; os na ellir ei normaleiddio, dychwelir y baitiau gwreiddiol, yn gyson â PostgreSQL.
- `ServerExchange`: ymddeall tri cham y gweinydd; mae `client_first` yn dychwelyd `server-first-message`, ac mae `client_final` yn gwirio'r prawf ac yn dychwelyd `server-final-message`.
- `ClientExchange`: ymddeall y cleient; `first`, `final_message`, `verify_server_final`.
- `md5_password`: cynhyrchu ymateb hen ffasiwn PostgreSQL `md5(md5(password || user) || salt)`.

### Copi Logig

- `ReplMsg`: ar y llif `CopyBoth`, `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) a `HotStandbyFeedback` (`'h'`); wrth godio, dim label `CopyData` allanol yw'r rhan, ac mae `parse` hefyd yn derbyn ei llwyth.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, yn ogystal â thrafodion llifol fersiwn 2, `BeginPrepare ('b')`/dwy gam fersiwn 3 a `StreamAbort` estynedig fersiwn 4; mae `Prepare` a `StreamPrepare` yn defnyddio'r un llwyfan, gan ddechrau â `flag` y ddau. O fersiwn 2 ymlaen, mae trafodion llifol yn dilyn y nodiadau `Message`/`Type`/`Relation` yn syth ag `xid`, ac maent yn darparu `parse_in_stream`.
- `PgOutputVersion`: `V1` i `V4`; mae `StreamAbort` yn fersiynau 2/3 yn cynnwys dim ond `xid` a `subxid`, tra bod fersiwn 4 yn ychwanegu `abort_lsn` a `abort_time`; mae codio a dadgodiad yn dilyn y llwyfan sy'n briodol i'r fersiwn yn fanwl.
- `TupleData`、`TupleValue`、`OldTuple`：`'n'`、`'u'`、`'t'`、`'b'` pedair math o werthoedd colofn sy'n benthyci baitiau ffrâm heb gopïo.
- `PgLsn`：arddangos a dadansoddi `X/YYYYYYYY` mewn system ddegol；`PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` yn rhoi ystum yr epoc 2000-01-01.

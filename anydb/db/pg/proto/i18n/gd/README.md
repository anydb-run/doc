# anydb_pg_proto

Codec protokol sreath PostgreSQL v3 air a dhèanamh gu tur ann an Rust: a' cur taic ris na teachdairean ogha is cùil, làmh-sgrìobhaidh SCRAM-SHA-256 dà-thaobhach, foirmlean teacsa is binaraid a' cur an còmhla ri `anydb_base::Datum`, agus codec `CopyBoth` agus `pgoutput` v1–v4 airson lìonrarach leasachaidh.

Gun earrachd air runtime asynchronach, gun sheilbh air socket. Tha teachdairean a' toirt a-steach bytes gu dìreach mar a tha iad air fhaighinn; sgrìobhaidh còdadh a-steach do `WireBuf` a chur an gnìomh leis an neach-gairm, far am faod an ceàrd-lìn a shuidheachadh gu dìreach a-steach don bhùffar-seinn poolaichte agus an rann fhad cheithir-byte a lìonadh air an àite. Ní an ceàrd-lìn frèamachd is aonachd; chan eil am crate seo ach a' dearbhadh àireamh bytes gach frèam is àireamh pharamadair.

Airson càis-faighne leudachaidh, stòraich OID paramadair `Parse`, luachan paramadair `Bind` is còdaichean foirme ann an dòigh in-line a rèir meudan cumanta (8 paramadair, 2 còd foirme); chan eil na liostaichean seo a' dèanamh allocation heap airson gach teachdaire. Chan eil allocation heap a' tachairt ach nuair a bhithear thar a' chomas in-line.

Tha an ìre tòisich a' cur taic ris v3.0 gu v3.2: bidh fad iuchair `CancelRequest` is `BackendKeyData` air a phàrsadh bhon fhad air an sreath, faodaidh v3.2 iuchraichean 4 gu 256 byte a chumail. Tha `PG19_PARAMETER_STATUS` a' liostadh nam paramadair stannardach a bu chòir don fhrithealaiche a chur an cèil nuair a bhios tòiseachadh PG 19 deiseil.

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
  // Tha paramadairean tòisich air an toirt bho builder; feumaidh iad a bhith beò gus a bheil còdadh crìochnaichte
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Tha Query is Sync na dhà theachdaire ri taobh a chèile; nì an parser iad a thoirt a-mach gu sreathach bhon aon sliotan de bhratan
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Bidh àireamhan leudachaidh a' cleachdadh OID sgiathanach is foirm binaraid big-endian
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

Faic `examples/wire_round_trip.rs` airson an t-sampla slàn.

Tha toradh dhe-chòdadh air a thòir bho bhratan ionnsaigh, mar sin feumaidh an teachdaire roimhe a bhith air a leaghadh ro an ath phàrsadh.

### Dearbhadh

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Ann an co-theacsa toraidh, tha an dearbhadair a' tighinn bho pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Bidh nonce seasmhach a' gealltainn ath-ghinealachd; faodaidh an frithealaiche atharrachadh gu ServerExchange::random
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

Faic `examples/scram_handshake.rs` airson an t-sampla slàn.

## API

### Tòiseachadh agus Air a' Mhullach

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` ann an `CancelRequest` na sliotan air a thòir, le fad 4 gu 256 byte. Tha na paramadairean tòisich a' nochdadh luchd-ruigsigid airson `user`, `database`, `options` is `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: àireamhan-tionndaidh protokol; `SslRequest { direct }` a' comharrachadh ceangal TLS dìreach, le a chiad byte na TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: paraimheadan conaltradh tòiseachaidh PG 19.
- `StartupParamBuilder`: a' ceangal paidheanan paramadair `name\0value`; `StartupParam` a' toirt a-steach an iterator de bhratan aige.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: a' cinneadh a bheil a' chomharr `p` co-roinneil air a phàrsadh mar fhacal-faire plain/MD5 no mar fhreagairt SASL.

### Air a' Cùl

- `BeMessage`: a' gabhail a-steach a h-uile `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: na raonnean slàn `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE còig-byte; tha suimean cumanta ri fhaighinn mar sheasmhachdan co-cheangailte; 's ann an sin a tha ùine-thruas trannsa `25P04`, ùine-thruas trannsa-sàmhach `25P03`, lùb nach eil ri fhaighinn `55P03`, ùine-thruas suidheachaidh-sàmhach `57P05`, teip trannsa `25P02`, dà-lùb `40P01`, is gnìomh nach eil ceadaichte taobh a-staigh trannsa bheò `25001`.
- `FieldDescription`: ainm colbhan, OID clàr, àireamh feart, OID seòrsa, fad, modifier seòrsa is foirm; cruthaichidh `new_array` colbh toraidh aon-thaobh, is airson nach eil OID toraidh aig seòrsa an eileamaid, air ais `None`.

### Còd agus Crìochan

- `WireBuf`: eadar-aghaidh targaid còdadh; `Vec<u8>` mar chur an gnìomh san asgaidh; faodaidh an ceàrd-lìn an eadar-aghaidh seo a chur an gnìomh airson bùffar-seinn poolaichte, a' sgrìobhadh teachdairean gu dìreach a-steach don bhùffar.
- `MAX_FRAME_LEN`: uachdar san asgaidh 64 MiB gach frèam; bidh fad mu chòir a bhith air a dhiùltadh.
- `MAX_UNAUTH_FRAME_LEN`: uachdar gach frèam 16 KiB mus crìochnaich dearbhadh, a' cur bacadh air ceanglaichean neo-dheimhnichte leudachadh a chleachdadh bùffair.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: uachdaran airson àireamh pharamadair, àireamh cholbhan toraidh is àireamh de eileamaidean toraidh.
- `MAX_SASL_METHOD`: uachdar airson àireamh mhodh-an-lùibh SASL air a chur an cèil ann an aon iarrtas dearbhaidh.
- `MAX_STARTUP_PACKET_LEN`: meud as motha pacaidean tòisich, a' freagairt ri 10000 byte aig PostgreSQL.

### OIDs Seòrsa is Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapadh aon-ghnìomh eadar OID sgiathanach is OID toraidh, a' re-chleachdadh `anydb_pg_err::OidMap` is `SqlType` gu dìreach, gun deasaireachd oid toraidh dhùblachaidh; tha `typlen` a' còmhdach seòrsan fad seasmhach, `cstring` na `-2`, is `vector` na fad atharrachail.
- `DynamicOidMap`: a' ionnsachadh OIDean dinimigeach bho an fhoillsichear stèidhichte air `Type ('Y')` ann an sruth copaidh; a' toirt taic do lorg dà-ghrèineach a rèir OID no ainm seòrsa airson `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` agus `vector`
- `encode_datum_text`, `encode_datum_binary`: sgrìobhar slànu-àireamhan gu dìreach dhan bhufair às-thuarraing tro `itoa`, agus àireamhan deàrrsach tro `zmij`
- `encode_datum_typed`: a rèir seòrsa na colbh, a' dèanamh eadar-dhealachadh eadar ro-ràdhain theacsa airson `inet` agus `cidr`, agus comharra `is_cidr` an dàta bhinèirich; a' cur an t-suidheachadh `+00` ri teacsa `timestamptz`
- `DecodeBuf`: de-chòdachadh teacsa agus bhinèirich; thathar a' fàgail teacsa agus sreathan baithean bho chur-a-steach, ach thathar a' fàgail `numeric`, `bytea` air a chòdachadh gu teicnigeach, `vector` agus `varbit` bhinèirich bhon bhufair a-staigh
- a' còmhdach `bool`, gach leudachd shlànu-àireimh, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` agus `numeric`
- de-chòdaichear `pg_lsn` gu `Uint8`, agus de-chòdaichear teacsa `varbit` gu `Text`; chan eil caochladh sònraichte aig gin dhiubh ann an `Datum`
- tha `infinity` ann an `timestamp` agus iarrtasan ioma-mheudach taobh a-muigh raon a ghabhas riochdachadh le `Datum`; thèid mearachd `Unsupported` a thilleadh
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: cruthan teacsa agus bhinèirich airson iarrtasan aon-mheudach, air an còdachadh aon às dèidh a chèile a rèir seòrsa dearbhaidh gach eileamaid
- `encode_record_binary`, `decode_record_binary`: sreath fheartan bhinèirich airson an seòrsa co-cheangailte gun ainm `record` (OID 2249); thathar a' gleidheadh luchdan gach feart mar a tha iad a rèir an seòrsa, agus faodar iarrtasan leithid `text[]` a chur a-steach gu h-ìre
- `encode_record_array_binary`, `decode_record_array_binary`: còdachadh is de-chòdachadh bhinèirich airson iarrtas `_record` (OID 2287); thathar a' mìneachadh ceann an iarrtais agus fad gach eileamaid gu coitcheann tro structaran le meud stèidhichte
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: structaran meud stèidhichte `zerocopy` a' cleachdadh `I32`/`U32` mòr-endian; chan eil ro-ràdhain iarrtasan agus chlàran co-cheangailte air an gearradh tuilleadh le làimh tro shuidheachaidhean baithean
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: cunbhalan OID àbhaisteach airson `record`, `_record` agus `unknown`; thathar a' ceangal paramadairean `unknown` ri teacsa ann an cruthan teacsa agus bhinèirich

### SCRAM agus MD5

- `ServerSecret`: a' mìneachadh, a' cruthachadh agus a' cur a-mach `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`
- roimhe PBKDF2, nì an neach-dèiligidh agus an frithealaiche aon-ghnèitheachadh SASLprep (RFC 4013) air an fhacal-faire; mura gabh sin a dhèanamh, thèid tilleadh chun na baithean tùsail, co-ionann ri giùlan PostgreSQL
- `ServerExchange`: làmh-shàthadh trì-cheum an fhrithealaiche; thilleas `client_first` `server-first-message`, agus dearbhaichidh `client_final` an dearbhadh agus thilleas e `server-final-message`
- `ClientExchange`: làmh-choilltearachd air taobh an teachdaiche; `first`, `final_message`, `verify_server_final`.
- `md5_password`: a' cruthachadh freagairt seann PostgreSQL `md5(md5(password || user) || salt)`

### Ath-riochdachadh Loidsigeach

- `ReplMsg`: air sruth `CopyBoth`, `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) agus `HotStandbyFeedback` (`'h'`); nuair a thèid an còdachadh, thèid comharra `CopyData` a-muigh a leigeil seachad, agus gabhaidh `parse` ris an luchd seo cuideachd
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, agus gnìomhan srutha v2, `BeginPrepare ('b')`/cur-dìle dà-ìre v3, agus `StreamAbort` a chaidh a leudachadh ann an v4; tha an aon chumadh aig `Prepare` agus `StreamPrepare`, agus tòisichidh iad le `flag`. Bho v2 air adhart, cuiridh gnìomhan srutha `xid` dìreach às dèidh bhaithean comharra `Message`/`Type`/`Relation`, agus thèid `parse_in_stream` a thoirt seachad
- `PgOutputVersion`: `V1` gu `V4`; ann an v2/v3, chan eil `StreamAbort` a' giùlan ach `xid` agus `subxid`, agus chaidh `abort_lsn` agus `abort_time` a chur ris ann an v4; thèid an cumadh a thaghadh gu teann a rèir an tionndaidh nuair a thèid an còdachadh no a dhe-chòdachadh
- `TupleData`, `TupleValue`, `OldTuple`: a' fàgail bhaithean frèam airson nan ceithir seòrsaichean luach colbh `'n'`, `'u'`, `'t'`, `'b'` tro zerocopy
- `PgLsn`: taisbeanadh agus mìneachadh heicseadamaid de `X/YYYYYYYY`; tha `PG_EPOCH_UNIX_MICRO` agus `PG_EPOCH_UNIX_DAY` a' toirt seachad suimean-tionndaidh bho latha-bunaiteach 2000-01-01

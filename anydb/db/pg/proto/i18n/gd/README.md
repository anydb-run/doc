# anydb_pg_proto

Codec Rust glan airson pròtacal uèir PostgreSQL v3: tursainn taobh aghaidh is cùil, taigheadas-làimh dà-thaobhach SCRAM-SHA-256, foirmleann teacsa is binir a' co-obraich ri `anydb_base::Datum`, agus codecs `CopyBoth` agus `pgoutput` v1–v4 airson dàtharrachadh loidsicheil.

Gun eas-mheas air runtime asynch, gun seilbheachd air socket. Bidh na teachdaireachdan a' fàs na bytes a chaidh a ghlacadh gu dìreach; sgrìobhaidh an codachadh gu `WireBuf` a chaidh a chur an gnìomh leis an neach-gairm, faodaidh an t-adhar-lìn sgrìobhadh gu dìreach do bhufragan curraim pòlaichte agus na h-ùine ceithir-byte a lìonadh air ais ann an àite. Bidh an t-adhar-lìn a' dèiligeadh ri framing agus coalescing; chan eil a' chrate seo ach a' dearbhadh àireamhan bytes gach frame agus àireamhan paramadair.

Airson iarrtasan leudaichte, thathar a' stòradh OIDs paramadair `Parse`, luachan paramadair `Bind`, agus co-deaman cruth gu inline suas ri meudan cumanta (8 paramadairean, 2 co-deaman cruth); chan eil sònrachadh heap gach teachdaireachd air a dhèanamh airson nan liostaichean seo. Bidh sònrachadh heap a' tòir a-steach a-mhàin nuair a thathar a' dol thairis air an comas inline.

Taicealas an ìre tòiseachaidh v3.0 gu v3.2: tha fad an iuchair airson `CancelRequest` agus `BackendKeyData` air a phasgadh bhon fhad on-wire, agus faodaidh v3.2 iuchraichean de 4 gu 256 bytes a chumail. Liostaich `PG19_PARAMETER_STATUS` na paramadairean stannardach a bu chòir do sheirbheis a chur an cèil às dèidh tòiseachadh PG 19 a chrìochnachadh.

## Cleachdadh

### Teachdaireachdan is Fraiman

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Bidh paramadairean tòiseachaidh a' fàs bhon neach-togail; feumaidh iad a bhith beò gus a bheir an codachadh crìoch
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Tha Query agus Sync na dhà theaghad teachdaireachd; bidh an parser a' toirt a-mach iad gu seachamhaidh bhon aon t-srath bytes
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Bidh slàn-àireamhan leudaichte a' cleachdadh OID seasmhach agus cruth binr big-endian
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

Faic `examples/wire_round_trip.rs` airson eisimpleir slàn.

Bheir toraidhean an dhì-chòdachaidh oirbh bho bhytayan an ionndrainn, mar sin feumaidh an teachd roimhe a bhith air a leigeil às mus tèid a' phàrsaidh eile a dhèanamh.

### Dearbhadh

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Ann an cinneas, tha an dearbhaiche a' tighinn bho phg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Tha nonce stèidhichte a' cumail cùisean ath-riochdaichte; faodaidh searbhagan atharrachadh gu ServerExchange::random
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

Faic `examples/scram_handshake.rs` airson eisimpleir slàn.

## API

### Tòiseachadh agus Air a' Mhullach

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; 's e gearran oirbhte a th' ann an `secret` ann an `CancelRequest` le crìoch-fhadais bho 4 gu 256 byte. Tha paraimheadan an tòiseachaidh a' nochdadh `user`, `database`, `options`, agus `application_name` mar luchd-frithealaidh.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: àireamhan dreach nan pròtacolan; `SslRequest { direct }` a' comharrachadh ceangal TLS dìreach far a bheil am prìomh byte na dh'fhaighne TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: paraimheadan conaltradh tòiseachaidh PG 19.
- `StartupParamBuilder`: a' còmhla-phasgadh paidhirean paraimhead `name\0value`; `StartupParam` a' faighinn oirbh air an àirteachair byte aige.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: a' taghadh an tèid an comharra `p` roinnte a phàrsadh mar phas gan àbhaisteach/MD5 no mar fhreagairt SASL.

### Air a' Cùl

- `BeMessage`: gach `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: na raonnan `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` gu lèir.
- `SqlState`: SQLSTATE de chòig bhaitean; tha cumhaichean cumanta rim faighinn mar chunbhalan co-cheangailte; 's ann as a' gheilleadh timeout trannsaich `25P04`, timeout trannsaich falamh `25P03`, glas nach eil rim faighinn `55P03`, timeout seisean falamh `57P05`, trannsa a dh'fhailligh `25P02`, bàs-sèid `40P01`, agus gnìomh nach eil ceadail ann an trannsa gnìomhach `25001`.
- `FieldDescription`: ainm na coloinne, OID an chlàir, àireamh an aonaid, OID a' sheòrsa, leud, modaireadair a' sheòrsa, agus cruth; bidh `new_array` a' gineadh coloinn array aon-atharrais, a' tilleadh `None` nuair nach eil OID array aig seòrsa an aonaid.

### Còd agus Crìochan

- `WireBuf`: eadar-aghaidh targaid còdaidh; 's e `Vec<u8>` an t-eadar-obrachadh dà-ghnàthach; faodas an t-ìre lìonra eadar-obrachadh airson buinn sgiobaidh fìon-ghinnte gus teachdaireachdan a sgrìobhadh gu dìreach a-steach don bhufs.
- `MAX_FRAME_LEN`: an crìoch dhà-ghnàthach gach frèim 64 MiB; bidh fad air a mhìneachadh a thàrasgairt a' chrìoch seo air a dhiùraidh.
- `MAX_UNAUTH_FRAME_LEN`: crìoch gach frèim 16 KiB mus crìochnaich an dearbhadh, a' cur às do cheanglaichean gun dearbhadh a bhith a' meudachadh cleachdadh nan bufsa.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: crìochan as àirde air àireamh nam paramadairean, àireamh nan coloinnean toraidh, agus àireamh nan aonadan array.
- `MAX_SASL_METHOD`: a' chrìoch as àirde air àireamh nan meacanaismean SASL a chithear ann an aon iarrtas dearbhaidh.
- `MAX_STARTUP_PACKET_LEN`: An meud as motha pacaig tòiseachaidh, a' buntainn ri 10000 bhaite de PostgreSQL.

### OIDs Seòrsa is Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: lèirmheas aonaichte eadar OIDs sgalar is OIDs array, ag ath-chleachdadh `anydb_pg_err::OidMap` agus `SqlType` gu dìreach gun bhith a' cumail clàr OIDs array dùblaichte; cuimsicheas `typlen` seòrsaichean leathan-shaor chuingealaichte, 's e `-2` aig `cstring`, agus le fad caochlaideach aig `vector`.
- `DynamicOidMap`: ag ionnsachadh OIDs dinimigeach bhon fhoillseadaiche stèidhichte air `Type ('Y')` san sruth dàtharraing; a' cur taic ri lorg dà-thaobhach le OID no le ainm seòrsa airson `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, agus `vector`.
- `encode_datum_text`, `encode_datum_binary`: sgrìobhar na h-àireamhan slàn tro `itoa` agus na h-àireamhan flótaidh tro `zmij` gu dìreach a-steach don bhufar toraidh.
- `encode_datum_typed`: nì e eadar-dhealachadh air an ro-leasachan teacsa agus a' bhratach dhàna `is_cidr` eadar `inet` agus `cidr` a rèir seòrsa na colbh; cuiridh e oifset `+00` ri teacsa `timestamptz`.
- `DecodeBuf`: dì-chòdachadh teacsa agus dàna; gheibh teudan teacsa is teudan baidht iasad bhon ion-chur, ach gheibh `numeric`, `bytea` le teicheadh, `vector`, agus `varbit` dàna iasad bho bhufar a-staigh.
- A' còmhdach `bool`, a h-uile leud iomlan, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, agus `numeric`.
- Bidh `pg_lsn` a' dì-chòdachadh gu `Uint8` agus bidh teacsa `varbit` a' dì-chòdachadh gu `Text`; chan eil caochladh coisrigte aig aon dhiubh ann an `Datum`.
- Tha `infinity` airson `timestamp` agus arrays ioma-thaobhach taobh a-muigh raon a ghabhas cur an cèill le `Datum`; thèid mearachd `Unsupported` a thilleadh.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: cruthan teacsa agus dàna airson arrays aon-thaobhach, a' còdachadh gach eileamaid a rèir an seòrsa ainmichte aice.
- `encode_record_binary`, `decode_record_binary`: sreath raointean dàna airson `record` co-dhèanta neo-ainmichte (OID 2249); thèid pacaidean raointean a chumail mar a tha iad a rèir an seòrsa fa leth, agus faodaidh arrays mar `text[]` a bhith neadaichte.
- `encode_record_array_binary`, `decode_record_array_binary`: cuairt dàna airson arrays `_record` (OID 2287); thèid ceann-array agus fad gach eileamaid a mhìneachadh gu co-ionann tro struct de mheud stèidhichte.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: structs de mheud stèidhichte `zerocopy` a' cleachdadh `I32`/`U32` big-endian; chan eilear a-nis a' gearradh ro-leasachain array agus record co-dhèanta le làimh a rèir oifset baidht.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: seasmhachan OID àbhaisteach airson `record`, `_record`, agus `unknown`; ceanglar paramadairean `unknown` mar teacsa anns gach cuid de chruthan teacsa agus dàna.

### SCRAM agus MD5

- `ServerSecret`: mìneachadh, gineadh, agus sgaoileadh `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Bidh an dà chuid teachdaiche agus frithealaiche a' cur SASLprep (RFC 4013) an sàs air an fhacal-faire mus dèanar PBKDF2; mura h-urrainnear gnàthachadh, tèid air ais gu na bytes amh, a rèir PostgreSQL.
- `ServerExchange`: làmh-choilltearachd trì-cheumann air taobh an fhrithealaiche; tillidh `client_first` `server-first-message`, dearbhaidh `client_final` a' chruth-fianais agus tillidh e `server-final-message`.
- `ClientExchange`: làmh-choilltearachd air taobh an teachdaiche; `first`, `final_message`, `verify_server_final`.
- `md5_password`: a' gineadh freagairt seann-sgoile PostgreSQL `md5(md5(password || user) || salt)`.

### Ath-riochdachadh Loidsigeach

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), agus `HotStandbyFeedback` (`'h'`) air sruth `CopyBoth`; chan eil an còdachadh a' gabhail a-steach an comharra `CopyData` a-muigh, agus gabhaidh `parse` an luchd san aon dòigh cuideachd.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, a bharrachd air gnothaichean sruthachaidh v2, `BeginPrepare ('b')`/dà-ìre v3, agus `StreamAbort` leudaichte v4; tha an aon chumadh aig `Prepare` agus `StreamPrepare`, agus a' tòiseachadh le `flag` an dà chuid. Bho v2 air adhart, cuiridh gnothaichean sruthachaidh `xid` dìreach às deidh a' bhàit chomharra `Message`/`Type`/`Relation`, agus tha `parse_in_stream` ri fhaighinn.
- `PgOutputVersion`: `V1` gu `V4`; chan eil `StreamAbort` a' giùlan ach `xid` agus `subxid` ann an v2/v3, agus tha v4 a' cur `abort_lsn` agus `abort_time` ris; bidh an còdachadh agus an dhì-chòdachadh a' taghadh an cumadh gu teann a rèir tionndaidh.
- `TupleData`, `TupleValue`, `OldTuple`: glacadh gun leth-bhreac de bhaiten frèim airson nan ceithir seòrsa luach colbh `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: taisbeanadh agus parseadh deiche-sheachd de `X/YYYYYYYY`; bidh `PG_EPOCH_UNIX_MICRO` agus `PG_EPOCH_UNIX_DAY` a' toirt seachad eadar-amannan bhon eipòch 2000-01-01.

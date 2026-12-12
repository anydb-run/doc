# anydb_pg_proto

Deacòdaiche is còdaiche Rust glan airson pròtacal loidhne PostgreSQL v3: pacaidhean a' chùil is a' chliant, dà-ghreim-làimhe SCRAM-SHA-256, cruthan teacsa is binèir co-chòrd ri `anydb_base::Datum`, agus còdachadh `CopyBoth` is `pgoutput` v1–v4 a tha riatanach airson leth-bhreacachd loidsigeach.

Chan eil e an urra ri àrainneachd-obair asioncronach agus chan eil e a' cumail socket. Tha na pacaidhean ag iasad dìreach na baithean a chaidh fhaighinn; nuair a thèid còdachadh, sgrìobhar gu `WireBuf` a chuireas an neach-gairt an sàs, agus faodaidh an t-sreath-lìn sgrìobhadh gu blocaichean cur co-chomais agus an fhad ceithir-bhait a chur an àite san àite fhèin. Tha an t-sreath-lìn os cionn sgaradh is ceangal pacaidhean; chan eil an crate seo ach a' dearbhadh àireamh bhaithean gach frèam agus àireamh nam paramadairean.

Ann an ceistean leudaichte, tha OID paramadairean `Parse`, luachan paramadairean `Bind` agus còdan cruth air an stòradh gu loidhneach ann an cruth cumanta (8 paramadairean, 2 chòd cruth); chan eil cuimhne-ghrèine fa leth air a thoirt seachad airson nan liostaichean sin ann am gach teachdaireachd. Chan eil e a' tilleadh don ghruis ach ma thèid an comas loidhneach a dhìol seachad.

Aig ìre a' tòiseachaidh, tha taic ann airson v3.0 gu v3.2: thèid fhad iuchair `CancelRequest` is `BackendKeyData` a mhìneachadh a rèir an fhaid a chaidh a chur seachad air-loidhne; faodaidh v3.2 iuchair eadar 4 is 256 bhait a ghiùlan. Bheir `PG19_PARAMETER_STATUS` na h-àbhaistean a bu chòir a chur air ais às dèidh do PG 19 crìochnachadh a' tòiseachaidh.

## Cleachdadh

### Pacaidhean is frèaman

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Tha paramadairean tòiseachaidh ag iasad an togair; feumar an cumail beò gus an tèid an còdachadh gu tur
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Tha ceist agus Sync nan dà phacaid ri taobh a chèile; bheir am mìneachadair iad às an aon mhapa bhaithean an dèidh a chèile
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Tha àireamhan leudaichte a' cleachdadh OID stèidhichte agus cruth binèir mòr-cheann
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

Chì thu eisimpleir iomlan ann an `examples/wire_round_trip.rs`.

Tha toradh a' mhìneachaidh ag iasad na baithean a-steach, agus mar sin feumar am pacaid roimhe a chur às mus tèid mìneachadh eile a dhèanamh.

### Dearbhadh

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Ann an cur an gnìomh fìor, thig an verifier bho pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Tha an nonce stèidhichte a' dèanamh ath-riochdachadh nas fhasa; faodaidh an frithealaiche ServerExchange::random a chleachdadh an àite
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

Chì thu eisimpleir iomlan ann an `examples/scram_handshake.rs`.

## Eadar-aghaidhean

### Tòiseachadh is a' chliant

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; tha `secret` ann an `CancelRequest` na shliosan iasaid, le fhad eadar 4 is 256 bhait. Bheir paramadairean tòiseachaidh luchd-fachdachadh `user`, `database`, `options` is `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: àireamhan dreach a' phròtacail; comharraichidh `SslRequest { direct }` ceangal TLS dìreach far a bheil an ciad bhait fhèin na TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: paramadairean co-chòrdaidh tòiseachaidh PG 19.
- `StartupParamBuilder`: ceangal pàirtean paramadairean `name\0value`; iasaidh `StartupParam` an t-sreath bhaithean aige mar thursan.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: tagh an tèid an comharra `p` co-roinnte a mhìneachadh mar fhacal-faire teacsa-shoilleir/MD5 no mar fhreagairt SASL.

### A' chùil

- `BeMessage`: a h-uile `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: na h-àiteachan iomlan `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: còd SQLSTATE còig-bhait; thèid cumhachan cumanta a thoirt seachad mar chomharran co-cheangailte; gabhaidh a-steach `25P04` airson crìoch-ùine ghnìomhachais, `25P03` airson crìoch-ùine ghnìomhachais neo-ghnìomhach, `55P03` nuair nach eil glas rim faighinn, `57P05` airson crìoch-ùine seisein neo-ghnìomhach, `25P02` airson gnìomhachas a thillte gu teip, `40P01` airson sàmhachadh, agus `25001` airson obrachaidhean nach eil ceadachail taobh a-staigh gnìomhachais ghnìomhach.
- `FieldDescription`: ainm colbh, OID an t-suidheachain, àireamh a' fheart, OID an t-seòrsa, leud, modhachadh an t-seòrsa agus cruth; cruthaichidh `new_array` colbh array aon-mheudach, agus mura h-eil OID array aig seòrsa nam buadhan, thillidh e `None`.

### Còdachadh is crìochan

- `WireBuf`: eadar-aghaidh airson còdachadh; `Vec<u8>` is e an coileanadh àbhaisteach; faodaidh an t-sreath-lìn a choileanadh airson blocaichean cur co-chomais, agus mar sin sgrìobhadh nan pacaidhean dìreach dhaibh.
- `MAX_FRAME_LEN`: an crìoch àbhaisteach airson aon fhrèam, 64 MiB; ma tha an fhad a chaidh ainmeachadh nas motha na an crìoch, tèid a dhiùltadh.
- `MAX_UNAUTH_FRAME_LEN`: an crìoch airson aon fhrèam mus tèid dearbhadh a chrìochnachadh, 16 KiB, gus casg a chur air ceanglaichean gun dhearbhadh na buffers a leudachadh gu cus.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: na crìochan airson àireamh nam paramadairean, nam colbhan toraidh agus nam buadhan array.
- `MAX_SASL_METHOD`: an àireamh as motha de dhòighean SASL a ghabhas ainmeachadh ann an iarrtas dearbhaidh aon.
- `MAX_STARTUP_PACKET_LEN`: uachdar àirde phacaid tòiseachaidh, co-ionann ri 10000 bait aig PostgreSQL.

### OID seòrsa agus Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapaigeadh aon-ghnèitheach airson OID scalar agus OID iarrainn; a' cleachdadh `anydb_pg_err::OidMap` agus `SqlType` gu dìreach gun chlàr-dùblach de OID iarrainn a chumail; còmhdaichidh `typlen` seòrsaichean leud seasmhach, tha `cstring` air `-2`, agus tha `vector` de leud caochlaideach.
- `DynamicOidMap`: ionnsaichidh e OID dinimigeach an taobh foillseachaidh bho `Type ('Y')` ann an sruth an leasachaidh, agus ceasnachaidh e dà-thaobhach a rèir OID no ainm seòrsa airson `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` agus `vector`.
- `encode_datum_text`, `encode_datum_binary`: sgrìobhaidh e slàn-àireamhan le `itoa` agus àireamhan deàrrsach le `zmij` gu dìreach dhan bhufair às-tharraing.
- `encode_datum_typed`: a rèir seòrsa na colbh, nì e eadar-dhealachadh eadar ro-ràdh teacsa `inet` agus `cidr` is comharra `is_cidr` dàrna-bhith; a bharrachd air sin, cuiridh e suim-ùine `+00` ri teacsa `timestamptz`.
- `DecodeBuf`: de-chòdachadh teacsa is dàrna-bhith; gabhaidh teacsa is sreathan bait an t-inntracadh mar iasaid, agus gabhaidh `numeric`, `bytea` air a thionndainn gu cruth teaghlach, `vector` is `varbit` dàrna-bhith an bufair a-staigh mar iasaid.
- Còmhdaichidh e `bool`, gach leud slàn-àireimh, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` agus `numeric`.
- De-chòdaichidh e `pg_lsn` gu `Uint8`, agus de-chòdaichidh e teacsa `varbit` gu `Text`; chan eil caochlaidhean fa leth aig an dà chuid ann an `Datum`.
- Chan eil `infinity` airson `timestamp` no iarrainn ioma-mheudach taobh a-staigh raon riochdachaidh `Datum`; tilleidh e mearachd `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: foirm teacsa is dàrna-bhith airson iarrainn aon-mheudach, a' còdachadh gach eileamaid fa leth a rèir a seòrsa ainmichte.
- `encode_record_binary`, `decode_record_binary`: sreath phàirtean dàrna-bhith airson `record` gun ainm (OID 2249); cumaidh lànachd nam pàirtean a rèir an seòrsa fhèin, agus faodar iarrainn leithid `text[]` a chur a-steach dhaibh.
- `encode_record_array_binary`, `decode_record_array_binary`: turas-dhùinte dàrna-bhith airson iarrainn `_record` (OID 2287); nì structar leud seasmhach mìneachadh aig a chèile air ceann an iarrainn is leud gach eileamaid.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: structaran leud seasmhach `zerocopy` a' cleachdadh `I32`/`U32` mòr-endian; cha tèil e ro-ràdh iarrainn is clàran co-dhèinte le bhith a' tomhas suim-bhaidse tuilleadh.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: cunbhalan OID àbhaisteach airson `record`, `_record` agus `unknown`; thèid paramadairean `unknown` a cheangal mar theacsa ann an foirm teacsa is dàrna-bhith.

### SCRAM agus MD5

- `ServerSecret`: mìneachadh, cruthachadh is às-tharraing `SCRAM-SHA-256$<àireamh nan ath-aithrisean>:<salta>$<StoredKey>:<ServerKey>`.
- Ro-PBKDF2, cuiridh an neach-ceangail is an frithealaiche SASLprep (RFC 4013) an sàs anns an fhacal-faire; mura gabh e normalachadh, tilleadh air na baitsean tùsail, co-ionann ri PostgreSQL.
- `ServerExchange`: trì-cheum làmh-shàlaidh an fhrithealaiche; thilleas `client_first` `server-first-message`, agus dearbhaichidh `client_final` an dearbhadh is tilleas e `server-final-message`.
- `ClientExchange`: làmh-shàlaidh an neach-ceangail; `first`, `final_message`, `verify_server_final`.
- `md5_password`: cruthaichidh e freagairt seann-stoidhle PostgreSQL `md5(md5(password || user) || salt)`.

### Leasachadh loidsigeach

- `ReplMsg`: air sruth `CopyBoth`, `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) is `HotStandbyFeedback` (`'h'`); nuair a thèid an còdachadh, chan eil comharra `CopyData` taobh-mu-thaobh aca, agus gabhaidh `parse` an lànachd aca cuideachd.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, a bharrachd air gnothaichean srutha v2, `BeginPrepare ('b')` dà-cheum v3 is `StreamAbort` leudachaidh v4; tha an aon chumadh aig `Prepare` agus `StreamPrepare`, agus tòisichidh iad le `flag`. Bho v2 air adhart, an dèidh bhaidsean comharra `Message`/`Type`/`Relation`, nochdaidh `xid` sa bhad ann an gnothaichean srutha, agus thèid `parse_in_stream` a thoirt seachad.
- `PgOutputVersion`: `V1` gu `V4`; ann an v2/v3, chan eil `StreamAbort` ach le `xid` is `subxid`, ach ann an v4 thèid `abort_lsn` is `abort_time` a chur ris; nì an còdachadh is an de-chòdachadh an cumadh a rèir an tionndaidh gu teann.
- `TupleData`, `TupleValue`, `OldTuple`: ceithir sheòrsa luachan colbh `'n'`, `'u'`, `'t'`, `'b'` – iasad gun leth-bhreac bho bhaidsean frèim.
- `PgLsn`: taisbeanadh is parsadh heicsideamach `X/YYYYYYYY`; bheir `PG_EPOCH_UNIX_MICRO` agus `PG_EPOCH_UNIX_DAY` an t-eadar-dhealaichte eòin 2000-01-01.

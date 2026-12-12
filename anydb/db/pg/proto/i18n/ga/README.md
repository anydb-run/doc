# anydb_pg_proto

Dechóideoir agus cóideoir iomlán Rust don phrótacal líne PostgreSQL v3: pacáistí tosaigh agus cúl, láimhseáil dhá-threo SCRAM-SHA-256, formáidí téacsúla agus dhéachúla a dhéanann ceangal le `anydb_base::Datum`, chomh maith le `CopyBoth` agus códú/díchódú `pgoutput` v1–v4 a theastaíonn don chóipeáil loighciúil.

Ní bhraitheann sé ar rithsheasmhach asioncrónach, ní choinníonn sé socket. Iaschtóir na pacáistí na bearta a fhaightear go díreach; scríobhtar an códú chuig `WireBuf` a chuireann an ghlaoiteoir ar fáil, agus féadfaidh an tsraith líonra scríobh go díreach i mbloic sheolta poolaithe agus an fhad ceithre-bhearta a chur in áit sa bhloc féin. Is freagrachtaí na sraithe líonra iad an roinnt agus an pacáiste leaithne; ní dhéanann an crate seo ach fad aon fhrama i nbearta agus líon na bparaiméadar a bhrú.

Stóráiltear OIDanna pharaiméadair `Parse` do chuardaigh leathnaithe, luachanna pharaiméadair `Bind` agus cóid formáide inlíne go díreach laistigh de mhéid ghinearálta (8 bparaiméadar, 2 chóid formáide); ní dhíolann gach teachtaireacht cuimhne chruaigh go neamhspleách don gcliste seo; ní thitfidh sé ar an gcruach ach nuair a sháraítear an t-ábhar inlíne.

Tacaíonn an céim tosaithe le v3.0 go v3.2: déantar fad eochair `CancelRequest` agus `BackendKeyData` a pharsáil de réir an fhad a fhaightear ar an líne; féadann v3.2 eochair ó 4 go 256 bheart a iompar. Soláthraíonn `PG19_PARAMETER_STATUS` na paraiméadair chaighdeánacha a cheadaítear a sheoladh ar ais nuair a bhíonn PG 19 tosaithe.

## Úsáid

### Pacáistí agus frámaí

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Iaschtóir na paraiméadair tosaigh an tógálaí; caithfear iad a choinneáil beo go dtí go mbeidh an chódeáil críochnaithe
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Is dhá phacáiste comharsanacha iad Cuardach agus Sync; toigheann an parsálaóir iad as an mbeart céanna go seiceadach
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Úsáidtear OID sheasta agus formáid dhéachúil mhórcheann le haghaidh slánuimhreacha leathnaithe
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

Féach ar `examples/wire_round_trip.rs` le haghaidh sampla iomláin.

Iaschtóir toradh an dhíchódaithe na bearta ionchuir, mar sin caithfear an pacáiste roimhe a dhiúltú sula ndéantar an chéad pharsáil eile.

### Fíordheimhniú

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // I bhfeidhmiú fíor, tagann an verifier ó pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Úsáidtear nonce seasta chun é a athchruthú; féadfaidh an freastalaí ServerExchange::random a úsáid ina ionad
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

Féach ar `examples/scram_handshake.rs` le haghaidh sampla iomláin.

## Comhéadain

### Tosú agus an tsoic

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; is snáithe iasachta é `secret` i `CancelRequest`, agus tá a fhad teoranta ó 4 go 256 bheart. Soláthraíonn na paraiméadair tosaigh rochtana ar `user`, `database`, `options` agus `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: uimhreacha leagain an phrótacail; marcóidh `SslRequest { direct }` nasc TLS díreach, áit a bhfuil TLS ClientHello sa chéad bhite.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: paraiméadair chomhaontaithe tosaithe PG 19.
- `StartupParamBuilder`: comhcheanglaíonn sé péirí paraiméadair `name\0value`; iaschtóidh `StartupParam` a bhearta a ite.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: roghnaíonn sé an mbeidh an marc `p` comhroinnte á pharsáil mar fhocal faire téacs shoiléir/MD5 nó mar fhreagra SASL.

### An cúl

- `BeMessage`: gach `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: na réimsí iomlána `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: cúig bheart SQLSTATE; soláthraítear coinníollacha coitianta mar thairisigh aonaithe; áirítear amharc trádála `25P04`, amharc trádála neamhghníomhach `25P03`, gan glas ar fáil `55P03`, amharc seoltaí neamhghníomhacha `57P05`, trádáil theipthe `25P02`, dúlmharbhadh `40P01` agus oibríocht mhícheadaithe laistigh de thrádáil ghníomhach `25001`.
- `FieldDescription`: ainm colúin, OID an tábla, uimhir airí, OID an chineáil, leithead, modhnóir cineáil agus formáid; gineann `new_array` colún arrachta aon-toiseach, agus má dhíolann an cineál eiliminte gan OID arrachta, aisíonn sé `None`.

### Códú agus teorainneacha

- `WireBuf`: comhéadan don sprioc chóidithe; is é `Vec<u8>` an chur chun feidhme réamhshocraithe; féadfaidh an tsraith líonra í a chur chun feidhme ar bhloic sheolta poolaithe, rud a ligeann do phacáistí a scríobh go díreach isteach sna bloic seolta.
- `MAX_FRAME_LEN`: an teorainn réamhshocraithe do fhad aon fhrama, 64 MiB; diúltaítear nuair a sháraíonn an fhad a mhíniúítear an teorainn sin.
- `MAX_UNAUTH_FRAME_LEN`: an teorainn do fhad aon fhrama sula gcomhlíontar an fíordheimhniú, 16 KiB, chun méadú ar bhuafaireacht ar naisc neamhfhíordheimhnithe a sheachaint.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: na teorainneacha ar líon na bparaiméadar, na gcolún toraidh agus na n-eilimintí arrachta.
- `MAX_SASL_METHOD`: an teorainn ar líon na meicníochtaí SASL a fhógraítear i gceist fíordheimhnithe amháin.
- `MAX_STARTUP_PACKET_LEN`: uasteoir an phacáid thosaithe, comhsheasmhach le 10000 bhit de chuid PostgreSQL.

### OID cineáil agus Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapáil aontaithe do OID scálaithe agus OID arrachtaí, ag athúsáid go díreach `anydb_pg_err::OidMap` agus `SqlType`, gan tábla dúbailte OID arrachtaí a choinneáil; clúdaíonn `typlen` cineálacha le fad seasta, bíonn `cstring` ar `-2`, agus bíonn `vector` fad-athraitheach.
- `DynamicOidMap`: foghlaíonn sé OID dinimiciúil an fhoilsitheóra de réir `Type ('Y')` sa sruth cóipeála, agus déanann sé cuardach dhá-threo de réir OID nó ainm cineáil ar `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` agus `vector`.
- `encode_datum_text`, `encode_datum_binary`: scríobhtar slánuimhreacha le `itoa` agus uimhreacha snasta le `zmij` go díreach isteach sa bhuafair aschuir.
- `encode_datum_typed`: idirdhealaíonn sé réamhfhocail theacsta agus comhartha `is_cidr` bhíseach do `inet` agus `cidr` de réir cineál na colúine; cuirtear imbhoghdhó `+00` leis an gceann `timestamptz` i dteacst.
- `DecodeBuf`: dechódú teacsta agus bíseachais; iarrann teacst agus slabhraí baithe isteach ón nuachta, agus iarrann `numeric`, `bytea` tar éis éalaithe, `vector` agus `varbit` bíseachas ó bhuafair inmheánach.
- Clúdaíonn sé `bool`, gach leithead slánuimhreacha, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` agus `numeric`.
- Dechódúitear `pg_lsn` mar `Uint8` agus dechódúitear teacst `varbit` mar `Text`; níl aon leagan neamhspleách acu sa `Datum`.
- Níl `infinity` do `timestamp` ná arrachtaí ilthoiseacha laistigh de raon léirithe `Datum`; fírichtear earráid `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formáidí teacsta agus bíseachais do shrutháin aon-thoise, ag códú gach eilimint de réir a chineál dhíreach.
- `encode_record_binary`, `decode_record_binary`: seicheamh réimsí bíseachais do `record` comhchomhcheangailte gan ainm (OID 2249); coinnítear lucht na réimsí mar atá de réir a chineál féin, agus is féidir arrachtaí ar nós `text[]` a neadú iontu.
- `encode_record_array_binary`, `decode_record_array_binary`: dul ar aghaidh agus ar ais bíseachais do shrutháin `_record` (OID 2287); parsáiltear ceann an tshrutháin agus fad gach eilimint go haonfhoirmeach le struchtúr fadseasta.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: struchtúir fadseasta `zerocopy` a úsáideann `I32`/`U32` mórchinn; ní dhéantar réamhfhocail shruthán agus taifeadta comhchomhcheangailte a ghearradh go lámhach de réir i bhfilleadh baithe a thuilleadh.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: tairisigh OID chaighdeánacha do `record`, `_record` agus `unknown`; baintear paraiméadar `unknown` leis mar theacst i bhformáidí teacsta agus bíseachais araon.

### SCRAM agus MD5

- `ServerSecret`: parsáiltear, cruthaítear agus aschuirtear `SCRAM-SHA-256$<iterateáil>:<salann>$<StoredKey>:<ServerKey>`.
- Feidhmíonn an cliant agus an freastalaí SASLprep (RFC 4013) ar an bhfocal faire roimh PBKDF2; mura féidir é a chaighdeanú, filítear ar na baitheanna bunaidh, ar aon dul le PostgreSQL.
- `ServerExchange`: lámhsháil trí chéim an fhreastalaí; fírichtear `server-first-message` le `client_first`, agus deimhníonn `client_final` an cruthúnas agus fírichtear `server-final-message`.
- `ClientExchange`: lámhsháil an chliaint; `first`, `final_message`, `verify_server_final`.
- `md5_password`: cruthaíonn sé freagra sean-stíle PostgreSQL `md5(md5(password || user) || salt)`.

### Cóipeáil loighciúil

- `ReplMsg`: ar shruth `CopyBoth`, `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) agus `HotStandbyFeedback` (`'h'`); nuair a chódúítear iad, ní bhíonn marc `CopyData` seachtrach acu, agus glacann `parse` a gcuid lucht freisin.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, chomh maith le trádálacha sruthaithe v2, `BeginPrepare ('b')` v3/tráthnónta dhá chéim agus `StreamAbort` leathnaithe v4; tá leagan amach `Prepare` agus `StreamPrepare` mar an gcéanna, agus tosaíonn siad araon le `flag`. Ó v2 ar aghaidh, tar éis bhaitheanna marcála `Message`/`Type`/`Relation`, leanann `xid` láithreach i dtrádálacha sruthaithe, agus soláthraítear `parse_in_stream`.
- `PgOutputVersion`: ó `V1` go `V4`; i v2/v3, níl in `StreamAbort` ach `xid` agus `subxid`, agus i v4 cuirtear `abort_lsn` agus `abort_time` leis; roghnaítear an leagan amach go docht de réir an leagain le linn chódú agus dechódú.
- `TupleData`、`TupleValue`、`OldTuple`：ceithre chineál luach colúin `'n'`、`'u'`、`'t'`、`'b'` a n-iasaíonn báiteanna fráma gan cóipeáil.
- `PgLsn`：taispeáint agus parsáil heicseadach `X/YYYYYYYY`；soláithríonn `PG_EPOCH_UNIX_MICRO` agus `PG_EPOCH_UNIX_DAY` easnamh eipoice 2000-01-01.

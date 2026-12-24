# anydb_pg_proto

Codach prótacóil shreinge PostgreSQL v3 curtha i bhfeidhm i Rust glan: tacaíonn sé le teachtaireachtaí ceann tosaigh agus ceann cúl, lámhsháraithe dhéthreosach SCRAM-SHA-256, cruthanna téacsúla agus bithchruthacha idirghabhtha le `anydb_base::Datum`, agus codach `CopyBoth` agus `pgoutput` v1–v4 le haghaidh cóipeála loighciúil.

Gan spleachas ar am-rith asionach, ní choinníonn sé ceannas ar shocad. Iarrann na teachtaireachtaí na bithe arna nglacadh go díreach; scríobhann an códú isteach i `WireBuf` atá curtha i bhfeidhm ag an nglaoscóir, is féidir leis an sraith neais é a scríobh díreach isteach i mbufar seoladh painéilte agus an réimse faid ceithre bhite a chúl-líonadh ar an áit. Déanann an sraith neais an frámhú agus an meascadh; ní bhailíonn an crate seo ach líon na mbithe agus líon na n-athróg in aghaidh an fhráimh.

I gcás ceisteanna leathnaithe, stóráiltear OID na d-athróg `Parse`, luachanna agus códacha cruthanna `Bind` inlín do mhéideanna coitianta (8 athróg, 2 cód crutha); ní dhéanann na liostaí seo aicmiú stac in aghaidh gach teachtaireachta. Ní spriocann aicmiú stac ach nuair a bhítear thar toille inlín.

Tacaíonn an chéim tosúcháin le v3.0 go v3.2: díorthaítear faid na heochraí `CancelRequest` agus `BackendKeyData` ón mhadhaimh fad ar an sreang, is féidir le v3.2 eochracha 4 go 256 bhi a iompar. Liostaíonn `PG19_PARAMETER_STATUS` na paraiméid chaighdeánacha a mbaineann an t-úsc tuairisciú uathu tar éir don PG 19 tosú a bheith críochnaithe.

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
  // Paraiméid an tosúcháin iarrtha ón gcomhcruthaí; ní mór dóibh fanacht beo go dtí go mbíonn an códú críochnaithe
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Is dhá theachtair chomharsánaí iad Query agus Sync; tógann an díchódóir iad go seachanta as an nglais bhi chéanna
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Úsáideann slán-uimhreacha leathnaithe OID seasta agus cruth bithchruthach dearccán ar thosach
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

Iarrann toraidh an díchóda ón mbhi ionchur, mar sin ní mór an teachtaireacht roimhe a scaoileadh sula ndéanann an chéad díchódú eile é.

### Aithint

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // I gcomharthaíocht táirgthe, tagann na bailíochtóirí ó pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Cinntíonn nonce seasta ath-chruthaitheacht; is féidir leis an bhfreastalaí a bhrath ar ServerExchange::random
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

## API

### Túsú agus Tulra

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; is glais iarraithe é `secret` i `CancelRequest`, faid teorantach 4 go 256 bhi. Soláthraíonn paraiméid an tosúcháin rochtanairí `user`, `database`, `options` agus `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: uimhreacha leagan prótacóil; marcálann `SslRequest { direct }` ceangal TLS díreach, is é TLS ClientHello an chéad bhi.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: paraiméid dídhearbaithe túsú PG 19.
- `StartupParamBuilder`: nascann paraiméid `name\0value`; iarrann `StartupParam` a ngluaisneoir bhi féin.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: cinneann an gciallaítear an marc `p` choiteann mar phas téacs pian/MD5 nó mar fhreagra SASL.

### Cúl-Dealra

- `BeMessage`: áiríonn gach ceann de `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: réimsí iomlána `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE cúig bhite; soláthraítear coinníollacha coitianta mar thairisigh comhainne; áirítear am-imeartha trasnois `25P04`, am-imeartha trasnois in imill `25P03`, leabhairn gan bhlíne `55P03`, am-imeartha seisiúin in imill `57P05`, teip trasnois `25P02`, buaic-ghream `40P01`, agus oibríochtaí déanta i n-ghlan trasnois ghníomhach `25001`.
- `FieldDescription`: ainm collúin, OID tábla, uimhir airdríochta, OID cineáil, leithead, minicí cineáil agus cruth; cruthaíonn `new_array` collún easarn aon threoigh, filleann `None` nuair nach bhfuil OID easarn ag an gcineál eiliminte.

### Códú agus Srian

- `WireBuf`: comhéagán spáis an chóda; is é `Vec<u8>` an cur i bhfeidhm réamhshocraithe; is féidir leis an sraith neais an chomhéagán seo a chur i bhfeidhm do bhar seoladh painéilte, na teachtaireachtaí a scríobh díreach isteach sa bhufar.
- `MAX_FRAME_LEN`: teorainn uachtarach réamhshocraithe 64 MiB in aghaidh an fhráimh; diúltófar faid ábhartha a bhítear thar an teorainn seo.
- `MAX_UNAUTH_FRAME_LEN`: teorainn uachtarach in aghaidh an fhráimh roimh ghabháil an aithintigh 16 KiB, chun cosc a chur ar cheangail gan aithintigh úsáid an bhufar a mheadú.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: teorainneacha ar líon na n-athróg, líon na gcollúin toraidh agus líon eilimintí easarn.
- `MAX_SASL_METHOD`: teorainn ar líon meicníochtaí SASL a fhograítear iarrach aon iarratais aithintigh.
- `MAX_STARTUP_PACKET_LEN`: méid is mó pacáid tosúcháin, comhshóthaí le 10000 bhi ag PostgreSQL.

### OIDs Cineálacha agus Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: léarscáil aonair idir OID scalar agus OID easarn, áth-úsáidtear `anydb_pg_err::OidMap` agus `SqlType` go díreach, gan gá le tábla OID easarn athráite a choimeád; clúdaíonn `typlen` cineálacha faid seasta, is é `-2` é `cstring`, is é `vector` faid athraitheach.
- `DynamicOidMap`: tógann sé OIDanna dinimiciúla ón bhfógróir bunaithe ar `Type ('Y')` sa sruth athshreabhaithe; tacaíonn sé le cuardach dhá-threo de réir OID nó ainm cineáil do `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` agus `vector`.
- `encode_datum_text`, `encode_datum_binary`: scríobhtar slánuimhreacha go díreach isteach sa bhufar aschuir trí `itoa`, agus uimhreacha snámhphointe trí `zmij`.
- `encode_datum_typed`: de réir chineál na colúine, idirdhealaíonn sé roimhré theanga `inet` ó `cidr` chomh maith le flah dhíreach `is_cidr`; cuireann sé an t-eagair `+00` leis an ngné theanga `timestamptz`.
- `DecodeBuf`: dechódú teanga agus díreach; iompraítear teanga agus slabhraí baitséad ón ionchur, agus iompraítear `numeric`, `bytea` eiseachtaithe, `vector` agus `varbit` dhíreach ón mbufar inmheánach.
- Clúdaíonn sé `bool`, gach leithead slánuimhreacha, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` agus `numeric`.
- Dechódar `pg_lsn` mar `Uint8`, agus dechódar teanga `varbit` mar `Text`; níl leagan sainiúil ag an dá cheann i `Datum`.
- Ní féidir `infinity` do `timestamp` ná arrachtaí ilthoiseacha a léiriú laistigh de réimsí `Datum`; fillfear botún `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: foirmeacha teanga agus díreach do arrachtaí aon thoise, códaithe gach eilimint faoi seach de réir a chineáil dearbhaithe.
- `encode_record_binary`, `decode_record_binary`: seicheamh réimsí dhíreach den chineál chomhshuaithe gan ainm `record` (OID 2249); coinnítear lucht gach réimse mar atá de réir a chineáil, agus féadfar arrachtaí ar nós `text[]` a neadú.
- `encode_record_array_binary`, `decode_record_array_binary`: dul isteach agus amach dhíreach do `array` `_record` (OID 2287); parsáiltear ceann an arrachta agus fad gach eilimint go haonfhoirmeach trí struchtúir ar mhéid seasta.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: struchtúir ar mhéid seasta `zerocopy` a úsáideann `I32`/`U32` mórchinn; ní dhéantar roimhré arrachtaí agus taifid chomhshuaithe a ghearradh go lámhach trí shleamhnú baitséad a thuilleadh.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: tairisigh OID chaighdeánacha do `record`, `_record` agus `unknown`; ceanglaítear an paraiméadar `unknown` le teanga i bhfoirmeacha teanga agus díreach araon.

### SCRAM agus MD5

- `ServerSecret`: parsáil, giniúint agus aschur `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Roimh PBKDF2 a chur chun feidhme, cuimsítear normalú SASLprep (RFC 4013) ar an bpasfhocal ag an gcliant agus ag an bhfreastalaí araon; mura féidir é a normalú, filltear ar na baitséid bhunaidh, ag teacht le hiompar PostgreSQL.
- `ServerExchange`: lámhscúil trí chéim an fhreastalaí; faigheann `client_first` an `server-first-message` ar ais, agus fíoróidh `client_final` an cruthúnas agus faigheann sé an `server-final-message`.
- Cumarsáid ar thaobh an éileachtaí; `first`, `final_message`, `verify_server_final`.
- `md5_password`: gineann sé freagra PostgreSQL seanleagain `md5(md5(password || user) || salt)`.

### Atáirgtiú Loighciúil

- `ReplMsg`: ar shruth `CopyBoth`, tá `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) agus `HotStandbyFeedback` (`'h'`); nuair a chódú, fhágfar marc seachtrach `CopyData` as, agus glacann `parse` leis an lucht sin freisin.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, chomh maith le déanta sruthaíocha v2, `BeginPrepare ('b')`/comhlánú dhá chéim v3 agus `StreamAbort` leathnaithe v4; roinneann `Prepare` agus `StreamPrepare` an chéanna leagan amach, agus tosaíonn siad araon le `flag`. Ó v2 ar aghaidh, cuirtear an `xid` i bhfolach díreach i ndiaidh baitséid mharcanna `Message`/`Type`/`Relation` sa chás déantach sruthaíoch, agus soláthraítear `parse_in_stream`.
- `PgOutputVersion`: ó `V1` go `V4`; i v2/v3, níl ach `xid` agus `subxid` ag `StreamAbort`, agus cuirtear `abort_lsn` agus `abort_time` le v4; roghnaítear an leagan amach go docht de réir leagain agus iad á gcódú agus á ndechódú.
- `TupleData`, `TupleValue`, `OldTuple`: iompraíonn siad baitséid frámaí na gceithre chineál luach colúin `'n'`, `'u'`, `'t'` agus `'b'` gan cóipeáil.
- `PgLsn`: léiriú agus parsáil sheicseadach `X/YYYYYYYY`; soláthraíonn `PG_EPOCH_UNIX_MICRO` agus `PG_EPOCH_UNIX_DAY` eagair i gcomparáid le heagars 2000-01-01.

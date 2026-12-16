# anydb_pg_proto

Codeac Rost glan don phrótacail snáith PostgreSQL v3: teachtaireacha tosaigh agus cúlaidh, lámhdhíoláil SCRAM-SHA-256 díchuthach, foirmáidí téacs agus bhinéidúla ag idirghníomhú le `anydb_base::Datum`, agus codeaca `CopyBoth` agus `pgoutput` v1–v4 do dhúbláil loighciúil.

Gan spleachas ar rith n-asionnach, gan seilbh ar shocáid. Empermáiltear na bithí a ghlacadh go díreach ag na teachtaireacha; scríobhann an codeáil isteach i `WireBuf` a chuirtear in iarbhír ag an g_glaoigh_, agus is féidir leis an tsraith ghreille scríobh go díreach isteach i mbúfaí seolta a bhíonn i bpóla agus an fhad ceithre-bhith a athrú in áit. Déanann an tsraith ghreille an frámaíocht agus an chomhcheangal; ní dhéanann an crat seo ach bailíochtú líon na mbithí in aghaidh an fháma agus líon na n-athróg.

I ngearrú leathana, stóraithear OIDs pharaiméadair `Parse`, luachanna paraiméadair `Bind`, agus cóid fhórmáite ar an áit istigh go dtí meáchain ghéar (8 paraiméadar, 2 chód fórmáide); ní dhéantar alocáil stóir in aghaidh an teachtaire do na liostacha seo. Ní thosaíonn alocáil stóir ach nuair a sháraítear acmhainn na háite istigh.

Tacaíonn an céim tosúcháin le v3.0 go v3.2: déantar an fhad eochrach do `CancelRequest` agus `BackendKeyData` a pharsáil ón fhad ar an snáith, agus is féidir le v3.2 eochraí ó 4 go 256 bith a iompar. Sonraíonn `PG19_PARAMETER_STATUS` na paraiméadair chaighdeánacha ba cheart d'fhreastalaí a thuairisciú tar éis don tosúchán PG 19 críochnú.

## Úsáid

### Teachtaireacha agus Frámaí

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Empermáiltear paraiméadair an tosúcháin ón tógthaí; ní mór dóibh maireachtáil go dtí go gcríochnaíonn an codeáil
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Is é Gearú agus Sync dhá theachtaire atá in aice a chéile; tóinseann an parséir iad go seicheamhach ón gcise bithí céanna
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Úsáideann slánuimhriú leathana OID seasta agus foirmáid bhinéiduil big-endian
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

Féach ar `examples/wire_round_trip.rs` mar shampla iomlán.

Tagann toraisc dhíchódaithe in iasacht ón mbiaithe ionchuir, mar sin caithfear an teachair roimhe seo a scaoileadh sula dtosaítear ar an gcódec eile.

### Aithint

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // I n-áiseamh táirgthe, tagann an tseiceálaí ó pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Coinníonn nonce seasta rudaí in-atléirsithe; is féidir le freastalaíochtaí athrú chuig ServerExchange::random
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

Féach ar `examples/scram_handshake.rs` mar shampla iomlán.

## API

### Túsú agus Tulra

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; is é `secret` i `CancelRequest` slise in iasacht le teorainn fad de 4 go 256 bheith. Taispeánann paraiméid túsú rochtainéirí ar `user`, `database`, `options`, agus `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: uimhreacha leagan an tsiopail; léimh `SslRequest { direct }` ceangal TLS díreach ina bhfuil an chéad bheith ná TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: paraiméid dídhearbaithe túsú PG 19.
- `StartupParamBuilder`: ceanglaigh péirí paraiméad `name\0value`; glacann `StartupParam` iasacht de a ithréimheoir biaithe.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: roghnaíonn an bhfuil an comhartha `p` roinnithe á ríomh mar fhocal slán/MD5 nó mar fhreagra SASL.

### Cúl-Dealra

- `BeMessage`: gach `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: na réimse `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` iomlána.
- `SqlState`: SQLSTATE cúig-théid; tá coinníollacha coitianta ar fáil mar thairisigh choigilte; áirítear earráid trasnaithe `25P04`, earráid inéifeachta i dtrasnit `25P03`, sionc nach bhfuil ar fáil `55P03`, earráid seisiúin inéifeachta `57P05`, trasnit theipthe `25P02`, bréagchar `40P01`, agus gníomh neamhcheadaithe i ngníomh trasnaithe gníomhach `25001`.
- `FieldDescription`: ainm na colúine, OID an tábla, uimhir an airdrí, OID an chineáil, leithead, leasaitheoir an chineáil, agus formáid; cruthaíonn `new_array` colún ailtéire aon-thoiseach, ag fill `None` nuair nach bhfuil OID ailtéire ag an gcineál eiliminte.

### Códú agus Srian

- `WireBuf`: eangair chinn sprioc chódú; is é `Vec<u8>` an t-ullmhúchán réamhshocraithe; is féidir leis an sraith naidheachta é a chur i bhfeidhm ar bhuafraí seoláin iolracha chun teachtacha a scríobh díreach isteach sa bhfuafar.
- `MAX_FRAME_LEN`: srian réamhshocraithe in aghaidh an fhráma de 64 MiB; ghearrtar fad ráithe nach bhfuil níos mó ná an srian seo.
- `MAX_UNAUTH_FRAME_LEN`: srian in aghaidh an fhráma de 16 KiB sula n-eiríonn fíorscaoileadh déanta, chun cosc a chur ar cheangal neamhfhíorscaoilte forbairt úsáide bhufair.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: srianta uachtaracha ar líon na n-ardúirí, líon na gcolún toraidh, agus líon na n-eilimintí ailtéire.
- `MAX_SASL_METHOD`: srian uachtarach ar líon mheicníochtaí SASL a fhoilsítear i gceist fhíorscaoilte amháin.
- `MAX_STARTUP_PACKET_LEN`: Méid uastaic an phacáiste tosúcháin, ag cur le 10000 bithe de PostgreSQL.

### OIDs Cineálacha agus Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: máipíocht aonadach idir OIDs scálacha agus ailtéire, ag athúsáid `anydb_pg_err::OidMap` agus `SqlType` go díreach gan tábla OID ailtéire dhúbailte a choinneáil; cuimsíonn `typlen` cineálacha leathan seasta, is é `-2` do `cstring`, agus is cineál leathan athraitheach é `vector`.
- `DynamicOidMap`: ionascann OIDs dinimiciúla ón bhfoilsícheoir bunaithe ar `Type ('Y')` i sruth roinnte; tacaíonn le lorga dhéphheirteach de réir OID nó ainm cineáil do `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, agus `vector`.
- `encode_datum_text`, `encode_datum_binary`: scríobhtar slánuimhridh tríd `itoa` agus tuimthua tríd `zmij` díreach isteach sa mhaolascall aschuir.
- `encode_datum_typed`: idirdhealaíonn sé réamhshonraí teacsa agus clipe déanaí `is_cidr` idir `inet` agus `cidr` de réir típe an cholúin; cuitear díochomh `+00` leis an téacs `timestamptz`.
- Díchlúdú teacsa agus déanaí; glacann sreanganna teacsa agus beiteanna ón istreama, ach glacann `numeric`, `bytea` eascaiste, `vector`, agus `varbit` déanaí ón mhaolascall inmheánach.
- Cuimsíonn sé `bool`, gach leithead slánuimhreacha, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, agus `numeric`.
- Díchlúntar `pg_lsn` go `Uint8` agus téacs `varbit` go `Text`; níl leagan ar leith ag aon cheann acu i `Datum`.
- Tá `infinity` do `timestamp` agus aicrithe ilthoise thar raon inléirithe `Datum`; ceartaithear earráid `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formáidí teacsa agus déanaí do shreanga aonthoise, ag codáil gach eilimh de réir a típe dírthe.
- `encode_record_binary`, `decode_record_binary`: ordú réimsí déanaí do `record` ilchodach neamhainmnithe (OID 2249); coimeádtaíonn áicéit na réimsí mar atá iad de réir a dtíopaí ar leith, agus d'fhéadfadh aicrithe mar `text[]` a bheith neistithe.
- `encode_record_array_binary`, `decode_record_array_binary`: turas dé-úsáide déanaí do haghaidheacha `_record` (OID 2287); parsáltaíonn ceannta an aicrithe agus fad gach eilimh go coibhneasta trí struchtúr méide seasta.
- Struchtúir `zerocopy` méide seasta ag úsáid `I32`/`U32` big-endian; ní dhéanar réamhroghainn aicrithe agus ilchod-ábhar a chéanú de láimh de réir oibheara beata níos mó.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: tairisigh OID caighnéadacha do `record`, `_record`, agus `unknown`; nódtaítear paraiméadair `unknown` mar théacs i bhformáid teacsa agus i bhformáid déanaí araon.

### SCRAM agus MD5

- Parsáil, giniúna, agus scaoileadh `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Cuirfeadh an t-éileachtaí agus an freastalaí araon SASLprep (RFC 4013) i bhfeidhm ar an bhfocal slán sula n-úsáidtear PBKDF2; má ní féidir normalú, téann siad ar ais chuig na bearta ársa, comhsheasmhach le PostgreSQL.
- Cumarsáid thriú chéime ar thaobh an fhreastalaí; ceartaíonn `client_first` `server-first-message` a fheachtáil, agus `client_final` dearbhaíonn an cruthúnas agus ceartaíonn `server-final-message` a fheachtáil.
- Cumarsáid ar thaobh an éileachtaí; `first`, `final_message`, `verify_server_final`.
- `md5_password`: ginneann an freagra traidisiúil PostgreSQL `md5(md5(password || user) || salt)`.

### Atáirgtiú Loighciúil

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), agus `HotStandbyFeedback` (`'h'`) ar shreabhadh `CopyBoth`; himhliúnn an códecán an marc sheachtrach `CopyData`, agus glacann `parse` le maiseacht ar an gcaoi chéanna.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, chomh maith le tras-sreafaí v2, v3 `BeginPrepare ('b')`/dhá-phas, agus v4-leathnaithe `StreamAbort`; roinneann `Prepare` agus `StreamPrepare` an chéad chumraíocht chéanna, ag tosú le `flag` sa dá chás. Ó v2 anuas, cuimsíonn tras-sreafaí sreabhthacha `xid` díreach i ndiaidh an bhairille comhartha `Message`/`Type`/`Relation`, agus soláthraítear `parse_in_stream`.
- `PgOutputVersion`: `V1` go `V4`; i v2/v3, iompraíonn `StreamAbort` `xid` agus `subxid` amháin; i v4, cuirtear `abort_lsn` agus `abort_time` leis; roghnaíonn an códecán agus an dhíchódecán an chumraíocht go docht de réir leagan.
- `TupleData`, `TupleValue`, `OldTuple`: glacadh gan chópáil de bháite fráma don ceithre chineál luach colainne `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: taispeáint agus parsáil deachúil `X/YYYYYYYY`; soláthraíonn `PG_EPOCH_UNIX_MICRO` agus `PG_EPOCH_UNIX_DAY` oifseacha ón gceannúip 2000-01-01.

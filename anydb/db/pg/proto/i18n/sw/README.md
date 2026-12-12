# anydb_pg_proto

Kidekodaji na kidekodaji halisi cha Rust cha protokoli ya waya ya PostgreSQL v3: ujumbe wa upande wa mbele na wa nyuma, makubaliano ya pande mbili ya SCRAM-SHA-256, muundo wa maandishi na wa binary uneunganishwa na `anydb_base::Datum`, pamoja na `CopyBoth` na kidekodaji cha `pgoutput` v1–v4 zinazohitajika kwa nakala ya kimantiki.

Haitegemezi mzunguko wa asynchrone na haishikii socket. Ujumbe huchukua moja kwa moja byte zilizopokelewa; uandishi huandika ndani ya `WireBuf` inayotekelezwa na mteja, na tabaka la mtandao linaweza kuandika moja kwa moja katika vizuizi vya kutuma vilivyohifadhiwa na kurejesha urefu wa byte nne mahali pake. Ugawaji wa vipande na kuunganishwa kwa vipande katika paka moja ni jukumu la tabaka la mtandao; crate hii inakagua tu idadi ya byte za fremu moja na idadi ya vigezo.

OID za vigezo vya `Parse`, thamani za vigezo vya `Bind` na misimbo ya muundo katika ombi lililotegemeza huhifadhiwa moja kwa moja ndani ya nafasi (vigezo 8 na misimbo 2 ya muundo); ujumbe kila mmoja haugawii kumbukumbu ya heap mahsusi kwa orodha hizi; urejelewano kwenda heap hufanyika tu wakati uwezo wa ndani unapozidiwa.

Hatua ya kuanza inasaidia v3.0 hadi v3.2: urefu wa ufichu wa `CancelRequest` na `BackendKeyData` huchanganuliwa kulingana na urefu wa kwaya; v3.2 inaweza kubeba ufichu wa byte 4 hadi 256. `PG19_PARAMETER_STATUS` huleta orodha ya vigezo vya kawaida vinavyopaswa kutumwa baada ya kuanzishwa kwa PG 19 kukamilika.

## Matumizi

### Ujumbe na fremu

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Vigezo vya kuanza huchukuliwa kutoka kwa builder; lazima vibaki hai hadi uandishi ukamilike
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query na Sync ni ujumbe wawili wapambanuko; kichanganuzi huchukulia mfululuo kutoka katika sehemu ileile ya byte
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Nambari kamili zilizowekwa ziunda zinatumia OID thabiti na muundo wa binary wa big-endian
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

Mfano kamili upo katika `examples/wire_round_trip.rs`.

Matokeo ya kidekodaji huchukua byte za ingizo; kwa hiyo ujumbe uliopita lazima uondolewe kabla ya uchanganuzi unaofuata.

### Uthibitishaji

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Katika uwekaji halisi, verifier hutolewa na pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Nonce thabiti hurahisisha kuzalisha tena matokeo; seva inaweza kutumia badala yake ServerExchange::random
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

Mfano kamili upo katika `examples/scram_handshake.rs`.

## Vizio

### Kuanzisha na upande wa mbele

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` ya `CancelRequest` ni sehemu inayochukuliwa (borrowed slice), na urefu wake unaweza kuwa kati ya byte 4 na 256. Vigezo vya kuanza hutoa vifungu vya kufikia `user`, `database`, `options` na `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: nambari za toleo la protokoli; `SslRequest { direct }` huashiria muunganisho wa TLS wa moja kwa moja ambapo byte ya kwanza ni TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: vigezo vya mazungumzo ya kuanzisha vya PG 19.
- `StartupParamBuilder`: huunganisha jozi za vigezo za `name\0value`; `StartupParam` huchukua byte zake kwa kutumia iteration.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: huchagua kama alama ya pamoja `p` itachanganuliwa kama nenosiri la maandishi safi/MD5 au jibu la SASL.

### Upande wa nyuma

- `BeMessage`: `Authentication*` zote, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: fursa zote kamili za `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE ya byte tano; hali zinazotumiwa mara kwa mara hutolewa kupitia konstanti zinazohusiana; zinajumisha muda wa subira wa shughuli `25P04`, muda wa subira wa shughuli isiyo na shughuli `25P03`, kutoruhusiwa kwa kufungwa `55P03`, muda wa subira wa mkao `57P05`, shughuli iliyoshindwa `25P02`, kuzuiana `40P01` na kuzuiliwa kwa vitendo ndani ya shughuli inayofanya kazi `25001`.
- `FieldDescription`: jina la safu, OID ya jedwali, nambari ya sifa, OID ya aina, upana, marekebisho ya aina na muundo; `new_array` huzalisha safu ya array ya mwelekeo mmoja, na iwapo aina ya kipengele haina OID ya array, hurejesha `None`.

### Uandishi na vikomo

- `WireBuf`: kiolesura cha lengo la uandishi; `Vec<u8>` ndiyo utekelezaji wa chaguo-msingi; tabaka la mtandao linaweza kuitekeleza kwa vizuizi vya kutuma vilivyohifadhiwa, hivyo kuandika ujumbe moja kwa moja katika vizuizi hivyo.
- `MAX_FRAME_LEN`: kikomo cha chaguo-msingi cha fremu moja ni 64 MiB; urefu wowote uliotangazwa unaozidi kikomo hiki hukataliwa.
- `MAX_UNAUTH_FRAME_LEN`: kikomo cha fremu moja kabla ya uthibitishaji kukamilika ni 16 KiB, ili kuepuka kuongezeka kwa kumbukumbu ya muunganisho usiethibitishwa.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: vikomo vya idadi ya vigezo, safu za matokeo na vipengele vya array.
- `MAX_SASL_METHOD`: kikomo cha idadi ya mifumo ya SASL inayotangazwa katika ombi moja la uthibitishaji.
- `MAX_STARTUP_PACKET_LEN`: kikomo cha ukubwa wa pakiti ya uzinduzi, kinalingana na baiti 10000 za PostgreSQL.

### OID za aina na Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ramani uliojumuisha ya OID za skala na OID za orodha; inarudia moja kwa moja `anydb_pg_err::OidMap` na `SqlType`, bila kudumisha jedwali la ziada la OID za orodha; `typlen` huziba aina zenye urefu thabiti, `cstring` ni `-2`, na `vector` ni yenye urefu unaobadilika.
- `DynamicOidMap`: hujifunza OID za dinamik za upande wa kutuma kwa kufuata `Type ('Y')` katika mtiririko wa nakala; inatafuta kwa pande mbili kwa OID au jina la aina kupata `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` na `vector`.
- `encode_datum_text`, `encode_datum_binary`: namba kamili huandikwa moja kwa moja kwenye kioo cha pato kwa `itoa`, namba za elea kwa `zmij`.
- `encode_datum_typed`: hutofautisha viambishi vya maandishi na alama ya `is_cidr` ya binary kwa `inet` na `cidr` kulingana na aina ya safu; maandishi ya `timestamptz` huongezewa uhamisho wa `+00`.
- `DecodeBuf`: mchakato wa kudekodi maandishi na binary; maandishi na mifuanyo ya baiti hutumia pembejeo moja kwa moja, huku `numeric`, `bytea` iliyoeiwa, `vector` na `varbit` ya binary zikitumia kioo cha ndani.
- Huziba `bool`, vipimo vyote vya namba kamili, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` na `numeric`.
- `pg_lsn` hudekodwa kuwa `Uint8`, na maandishi ya `varbit` hudekodwa kuwa `Text`; zote mbili hazina aina tofauti katika `Datum`.
- `infinity` ya `timestamp` na orodha zenye vipimo vingi haziko ndani ya uwezo wa kuwakilisha wa `Datum`; hitilafu ya `Unsupported` hurudishwa.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: maumbo ya maandishi na binary ya orodha ya dimensia moja, yakiweka kila elementi kwa kufuata aina yake iliyotangazwa.
- `encode_record_binary`, `decode_record_binary`: mfuatano wa viwanja vya binary wa `record` isiyo na jina (OID 2249); mizigo ya viwanja huhifadhiwa kama ilivyo kulingana na aina zake, na inaweza kujaa orodha kama `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: mchakato wa kuhamisha kwa binary wa orodha ya `_record` (OID 2287); kichwa cha orodha na urefu wa kila elementi huchanganuliwa kwa muundo thabiti.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: miundo thabiti ya `zerocopy` inayotumia `I32`/`U32` ya big-endian; viambishi vya awali vya orodha na rekodi changamano havikatanwa tena kwa mkono kwa ofseti za baiti.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: viwango vya kawaida vya OID kwa `record`, `_record` na `unknown`; parameta ya `unknown` hushikamana kama maandishi katika maumbo ya maandishi na binary.

### SCRAM na MD5

- `ServerSecret`: huchanganua, huzalisha na hutoa `SCRAM-SHA-256$<迭代数>:<盐>$<StoredKey>:<ServerKey>`.
- Wateja na vibodi hutumia SASLprep (RFC 4013) kwenye maneno ya siri kabla ya PBKDF2; iwapo haiwezi kurekebishwa, hurudi kwenye baiti asili, sawa na PostgreSQL.
- `ServerExchange`: mkabiliano wa hatua tatu wa upande wa kibodi; `client_first` hurudisha `server-first-message`, na `client_final` huhakikisha uthibitisho na kurudisha `server-final-message`.
- `ClientExchange`: mkabiliano wa upande wa mteja; `first`, `final_message`, `verify_server_final`.
- `md5_password`: huzalisha jibu la zamani la PostgreSQL la `md5(md5(password || user) || salt)`.

### Nakala ya kimantiki

- `ReplMsg`: kwenye mtiririko wa `CopyBoth`, hujumuisha `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) na `HotStandbyFeedback` (`'h'`); wakati wa kuweka, haitumii lebo ya nje ya `CopyData`, na `parse` pia hupokea mizigo yake.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, pamoja na miamala ya mtiririko ya v2, `BeginPrepare ('b')` ya v3/miamala ya hatua mbili, na `StreamAbort` ya ziada ya v4; `Prepare` na `StreamPrepare` zina mpangilio uleule, zote zikianza kwa `flag`. Tangu v2, miamala ya mtiririko hufuata baada ya baiti za lebo za `Message`/`Type`/`Relation` na `xid`, huku zikitoa `parse_in_stream`.
- `PgOutputVersion`: kutoka `V1` hadi `V4`; `StreamAbort` katika v2/v3 ina `xid` na `subxid` pekee, huku v4 ikiongeza `abort_lsn` na `abort_time`; uwekaji na utenganishaji hufuata mpangilio wa toleo husika kwa ukali.
- `TupleData`、`TupleValue`、`OldTuple`：thamani za safu aina nne (`'n'`、`'u'`、`'t'`、`'b'`) zinakataa baiti za fremu bila kuziga.
- `PgLsn`：maonyesho na uchanganuzi wa `X/YYYYYYYY` kwa hesabu ya 16; `PG_EPOCH_UNIX_MICRO` na `PG_EPOCH_UNIX_DAY` zinatoa ofseti ya enzi ya 2000-01-01.

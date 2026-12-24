# anydb_pg_proto

Kifasiri na kufasiri cha protokoli ya mstari ya PostgreSQL v3 kilichoandikwa kwa Rust pekee: kinachoidhinisha ujumbe wa mbele na wa nyuma, mikakuo ya SCRAM-SHA-256 ya pande zote mbili, maumbo ya maandishi na ya binary yanayoweza kushirikiana na `anydb_base::Datum`, pamoja na vifasiri vya `CopyBoth` na `pgoutput` v1–v4 kwa ajili ya nakala ya kimantiki.

Hakuna utegemezi wa mzunguko wa wakati halisi usio wa mnyingilio; hushikili umiliki wa socket. Ujumbe hutumia moja kwa moja byte zilizopokelewa; ufasiri huandikwa kwenye `WireBuf` inayotekelezwa na mteja, ambapo tabaka la mtandao linaweza kuiandika moja kwa moja kwenye kiolesura cha kutuma kilichohifadhiwa na kujaza nyuma eneo la urefu wa byte nne mahali pake. Uundaji wa fremu na upangaji hushughulikiwa na tabaka la mtandao; crate hii inathibitisha tu idadi ya byte na idadi ya vigezo katika kila fremu.

Kwa ombi lililoopanuliwa, OID za vigezo vya `Parse`, thamani za vigezo vya `Bind` na misimbo ya muundo huhifadhiwa kwa njia ya ndani kwa ukubwa unaotumika mara nyingi (vigezo 8, misimbo 2 ya muundo); orodha hizi hazitengenezwi kwenye heap kwa kila ujumbe. Heap hutumiwa tu ikiwa uwezo wa ndani unazidiwa.

Hatua ya kuanza inaitakila v3.0 hadi v3.2: urefu wa ufichu wa `CancelRequest` na `BackendKeyData` hutolewa kutoka kwa urefu uliomo kwenye mstari; v3.2 inaweza kubeba ufichu wa byte 4 hadi 256. `PG19_PARAMETER_STATUS` inataja vigezo vya kawaida ambavyo seva inapaswa kuripoti baada ya kuanza kwa PG 19 kukamilika.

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
  // Vigezo vya kuanza hutumia data kutoka kwa builder; lazima vilibaki hai kabla ufasiri haujakamilika
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query na Sync ni ujumbe wawili waliopambanuka; kifasiri huchukua kwa mfululizo kutoka kwenye kipande kilekile cha byte
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Nambari kamili zilizopanuliwa hutumia OID thabiti na muundo wa binary wa byte kubwa kwanza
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

Angalia `examples/wire_round_trip.rs` kwa mfano kamili.

Matokeo ya ufasiri hutumia data kutoka kwenye byte za ingizo; kwa hiyo, ujumbe uliopita lazima uondolewe kabla ya ufasiri unaofuata.

### Uthibitishaji

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Katika mazingira ya uzalishaji, vyanzo vya uthibitishaji hutoka kwenye pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonce thabiti huhakikisha matokeo yanayoweza kurejea; seva inaweza kubadilishwa kuitumia ServerExchange::random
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

Angalia `examples/scram_handshake.rs` kwa mfano kamili.

## API

### Anzisho na Mbele

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` iliyo ndani ya `CancelRequest` ni kipande kilichotumika, chenye ukomo wa byte 4 hadi 256. Vigezo vya kuanza vinatoa vifungu vya kufikia `user`, `database`, `options` na `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: nambari za toleo la protokoli; `SslRequest { direct }` huashiria muunganisho wa TLS wa moja kwa moja, ambapo byte yake ya kwanza ni TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: vigezo vya mazungumzo ya anzisho vya PG 19.
- `StartupParamBuilder`: huunganisha jozi za vigezo za `name\0value`; `StartupParam` hutumia itereta yake ya byte.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: huamua kama alama `p` inayoshirikiwa itafasiriwa kama nenosiri la maandishi safi/MD5 au jibu la SASL.

### Nyuma

- `BeMessage`: inajumuisha zote `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone` na `CopyFail`.
- `ErrorResponse`: inajumuisha nguzo zote za `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE ya byte tano; hali zinazotumika mara nyingi zinapatikana kama konstanti zinazohusishwa; zikiwemo muda wa subira wa shughuli `25P04`, muda wa subira wa shughuli isiyo na shughuli `25P03`, kufungwa kutopatikana `55P03`, muda wa subira wa mkao usio na shughuli `57P05`, kushindwa kwa shughuli `25P02`, kuzuilia `40P01`, na matendo yaliyozuiliwa wakati wa shughuli inayoendelea `25001`.
- `FieldDescription`: jina la safu, OID ya jedwali, nambari ya sifa, OID ya aina, upana, marekebisho ya aina na muundo; `new_array` huzalisha safu ya dimenshi moja, na kurudisha `None` ikiwa aina ya kipengele haina OID ya array.

### Ufungaji na Mipaka

- `WireBuf`: kiolesura cha lengo la ufasiri; `Vec<u8>` ndiyo utekelezaji wa kawaida; tabaka la mtandao linaweza kuitumia kwa kiolesura cha kutuma kilichohifadhiwa, na kuandika ujumbe moja kwa moja ndani yake.
- `MAX_FRAME_LEN`: kikomo cha kawaida cha kila fremu ni 64 MiB; urefu ulioliniwa uliopita kikomo hiki utakataliwa.
- `MAX_UNAUTH_FRAME_LEN`: kikomo cha kila fremu kabla ya uthibitishaji kukamilika ni 16 KiB, ili kuzuia muunganisho usio na uthibitishaji kuongeza matumizi ya kiolesura.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: vikomo vya idadi ya vigezo, idadi ya safu za matokeo na idadi ya vipengele vya array.
- `MAX_SASL_METHOD`: kikomo cha idadi ya mbinu za SASL zinazotangazwa katika ombi moja la uthibitishaji.
- `MAX_STARTUP_PACKET_LEN`: ukubwa wa juu wa kifurushi cha kuanza, unaolingana na byte 10000 za PostgreSQL.

### OID za Aya na Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ulinganisho mmoja wa OID kati ya aina za kawaida na za array, ukiwasilia moja kwa moja kwenye `anydb_pg_err::OidMap` na `SqlType`, bila kuhitaji kudumisha jedwali la OID za array mara nyingi; `typlen` huzidi aina zenye urefu thabiti, `cstring` ni `-2`, na `vector` ni ya urefu unaobadilika.
- `DynamicOidMap`: Hujifunza OID sawaibi kutoka kwa mtoji kupitia `Type ('Y')` katika mtiririko wa nakala; inaruhusu utatuzi wa pandi mbili wa `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` na `vector` kwa kutumia OID au jina la aina.
- `encode_datum_text`, `encode_datum_binary`: Namba kamili zinaandikwa moja kwa moja kwenye bufaa ya matokeo kupitia `itoa`, namba za desimali kupitia `zmij`.
- `encode_datum_typed`: Huchambua kichwa cha maandishi na kielezo cha `is_cidr` cha `inet` na `cidr` kulingana na aina ya nguzwa; huongeza mtoano wa `+00` kwa maandishi ya `timestamptz`.
- `DecodeBuf`: Ufichuli wa maandishi na binari; maandishi na mfululizo wa baiti hutumiwa kutoka kwa ingizo, wakati `numeric`, `bytea` iliyodhoofishwa, `vector` na `varbit` ya binari hutumiwa kutoka kwa bufaa ya ndani.
- Yanayojumuisha `bool`, urefu wote wa namba kamili, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` na `numeric`.
- `pg_lsn` inafichuliwa kama `Uint8`, `varbit` ya maandishi inafichuliwa kama `Text`; zote mbili hazina toleo la kipekee ndani ya `Datum`.
- `infinity` ya `timestamp` na array za vipimo vingi zinatoa nje ya mpaka wa uwezo wa `Datum`; kosa la `Unsupported` litarudishwa.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Muundo wa maandishi na binari wa array za mstari mmoja, kila kipengele kinakiundwa kulingana na aina yake iliyozinduliwa.
- `encode_record_binary`, `decode_record_binary`: Mfululizo wa sehemu za binari ya aina ya pamoja isiyonajulikani `record` (OID 2249); mizigo ya kila sehemu inabaki kama ni kwa aina yake, array kama `text[]` zinaweza kuongezwa ndani.
- `encode_record_array_binary`, `decode_record_array_binary`: Mzunguko wa binari wa array ya `_record` (OID 2287); kichwa cha array na urefu wa kila kipengele vinachambuliwa kwa pamoja kupitia muundo wa urefu sawa.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: Muundo wa urefu sawa wa `zerocopy` unaoendeshwa kwa `I32`/`U32` za mguu mkubwa; awali ya array na rekodi za pamoja haisikupunguzwa tena kwa kufagia mabadiliko ya baiti kwa mkono.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Namba za OID za kawaida za `record`, `_record` na `unknown`; vigezo vya `unknown` huunganishwa kama maandishi katika muundo wa maandishi na binari zote.

### SCRAM na MD5

- `ServerSecret`: Huchambua, husaga na hutolea `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Mvuto na mwenyeji wote huweka SASLprep (RFC 4013) kwenye nywila kabla ya kuteleza PBKDF2; ikiwa haiwezekani kufanikisha, inarudi kwenye baiti asilia, kufanana na mtendekozaji wa PostgreSQL.
- `ServerExchange`: Mvitano wa hatua tatu za mwenyeji; `client_first` hurudisha `server-first-message`, `client_final` huuhakiki ushahada na hurudisha `server-final-message`.
- `ClientExchange`: ushirikiano kwa upande wa mteja; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Husaga jibu la `md5(md5(password || user) || salt)` la toleo la zamani la PostgreSQL.

### Utefuzi wa Mantiki

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) na `HotStandbyFeedback` (`'h'`) kwenye mtiririko wa `CopyBoth`; wakati wa kuunda, alama ya nje ya `CopyData` inachukwa, na `parse` pia hukubali mizigo huo.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, pamoja na matukio ya mtiririko v2, `BeginPrepare ('b')`/uhakiki wa awamu mbili wa v3 na `StreamAbort` ya kupanua v4; `Prepare` na `StreamPrepare` zina umeme sawa, zote zikizinduliwa na `flag`. Kuanzia v2, matukio ya mtiririko huweka `xid` karibu na baiti za alama za `Message`/`Type`/`Relation`, na kutoa `parse_in_stream`.
- `PgOutputVersion`: `V1` hadi `V4`; `StreamAbort` kwenye v2/v3 huwa na `xid` na `subxid` tu, v4 huzungusha `abort_lsn` na `abort_time`; uundaji na ufichuli hukusanya muundo kwa kina kulingana na toleo.
- `TupleData`, `TupleValue`, `OldTuple`: Kutumia baiti za fremu za aina nne ya thamani ya nguzwa `'n'`, `'u'`, `'t'`, `'b'` bila nakala.
- `PgLsn`: Onyesho na uchambuzi wa hexadesimali wa `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` na `PG_EPOCH_UNIX_DAY` hutoa mtoano kutoka kwa kipindi cha 2000-01-01.

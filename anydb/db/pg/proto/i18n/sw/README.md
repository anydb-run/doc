# anydb_pg_proto

Kodi ya Rust safi ya protokoli ya waya ya PostgreSQL v3: ujumbe wa mbele na nyuma, mkutano wa SCRAM-SHA-256 wa mwelewano mbili, muundo wa maandishi na binari unaochanganyika na `anydb_base::Datum`, na kodi za `CopyBoth` na `pgoutput` v1–v4 kwa replike ya mantiki.

Hakuna utegemezi wa mf

Kwa nyakati za kutofautiana, OIDs za vipengele vya `Parse`, thamani za vipengele vya `Bind`, na maelezo ya aina hufungwa ndani kwa ukubwa wa kawaida (vipengele 8, maelezo ya aina 2); hakuna usafirishaji wa heap kwa kila ujumbe wa orodha hizi. Usafirishaji wa heap huathiriwa tu ukubwa wa ndani unapotimizwa.

Hatua ya kuanzisha hufaa v3.0 hadi v3.2: urefu wa ufunguo wa `CancelRequest` na `BackendKeyData` humfumwa kutoka urefu wa kwenye mstari, na v3.2 inaweza kubeba vifunguo vya 4 hadi 256 baibiti. `PG19_PARAMETER_STATUS` huorodhesha vigezo vya kawaida ambavyo seva inapaswa kuripoti baada ya kuanzisha PG 19 kukamilika.

## Matumizi

### Ujumbe na Freimu

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Vipele vya kuanzisha hufanya ombi kutoka kwa mjenisha; lazima vibaki hai hadi mfululizo wa kuandika ukakamilika
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query na Sync ni ujumbe mbili wa mkongoni; mfumui huzitolea kwa mfululizo kutoka kwenye kipande kimoja cha baibiti
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Namba za kutofautiana zinatumia OID imara na muundo wa binari wa big-endian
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

Matokeo ya kufichua huchukua mkopo kutoka kwa baiti za kuingiza, hivyo ujumbe wa awali lazima uachwe kabla ya uchanganuzi ujao.

### Uthibitishaji

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Katika uzalishaji, kithibiti kinatoka kwenye pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Nonce iliyo thabiti hufanya matokeo ya wezeka kufanywa upya; huduma zinaweza kubadilisha kwenda ServerExchange::random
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

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` kwenye `CancelRequest` ni sehemu inayochukua mkopo yenye ukomo wa urefu wa baiti 4 hadi 256. Vigezo vya anzisho hutoa mabao ya `user`, `database`, `options`, na `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: namba za toleo la protokoli; `SslRequest { direct }` hualika uunganisho wa moja kwa moja wa TLS ambapo baiti ya kwanza ni TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: vigezo vya mazungumzo ya anzisho vya PG 19.
- `StartupParamBuilder`: inachanganya jozi za vigezo `name\0value`; `StartupParam` huchukua mkopo wa mtiririko wake wa baiti.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: inagusa ikiwa alama ya pamoja `p` itafumanywa kama nenosiri la kawaida/MD5 au kama jibu la SASL.

### Nyuma

- `BeMessage`: zote `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: sehemu zote za `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE ya bayeti tano; hali za kawaida zipo kama vigezo vilivyounganishwa; inajumuisha muda unaisha wa mamlano `25P04`, muda unaisha wa kupumzika ndani ya mamlano `25P03`, vidhibiti havipatikani `55P03`, muda unaisha wa kikao kilichopumzika `57P05`, mamlano ulioshindikana `25P02`, kujikanda `40P01`, na vitendo vyang'apiwa kwenye mamlano uliohai `25001`.
- `FieldDescription`: jina la safu, OID ya jedwali, namba ya sifa, OID ya aya, upanishi, mabadilisho ya aya, na muundo; `new_array` inatengeneza safu ya mfululizo wa ukubwa mmoja, ikirudisha `None` wakati aya ya elementi haina OID ya mfululizo.

### Ufungaji na Mipaka

- `WireBuf`: kipengele cha kufungia; `Vec<u8>` ni utendaji wa chaguo-msingi; tabaka ya mtandao linaweza kuitumia kwa vifurushi vya kutuma vilivyo na mzunguko ili kuandika ujumbe moja kwa moja kwenye kifuu.
- `MAX_FRAME_LEN`: mpaka wa chaguo-msingi wa fremu kila moja wa MiB 64; urefu ulioelezwa unaozidi mpaka huu hukataliwa.
- `MAX_UNAUTH_FRAME_LEN`: mpaka wa fremu kila moja wa KiB 16 kabla ya uthibitisho haikamilika, inazuia viunganisho visivyothibitishwa kuongeza matumizi ya kifuu.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: mipaka ya juu ya idadi ya vigeu, idadi ya safu za matokeo, na idadi ya elementi za mfululizo.
- `MAX_SASL_METHOD`: mpaka wa juu wa idadi ya vyanzo vya SASL vinavyotangazwa katika ombi moja la uthibitisho.
- `MAX_STARTUP_PACKET_LEN`: Ukubwa wa juu wa kichwa cha kuanzisha, unalingana na bayeti 10000 za PostgreSQL.

### OID za Aya na Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: muungano wa ramani kati ya OID za skala na mfululizo, inatumia upya moja kwa moja `anydb_pg_err::OidMap` na `SqlType` bila kuweka jedwali la OID za mfululizo lenye mifano; `typlen` inajumuisha aya zenye upanishi thabiti, `cstring` ni `-2`, `vector` ni urefu unaobadilika.
- `DynamicOidMap`: huandika OID za utendaji kutoka kwa mtambuli kulingana na Aya ('Y') katika mstari wa nakala; huunga mkono utafutaji wa pande mbili kwa OID au jina la aya kwa `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, na `vector`.
- `encode_datum_text`, `encode_datum_binary`: namba kamili zandikwa kupitia `itoa` na namba za desimali kupitia `zmij` moja kwa moja ndani ya buffer ya matokeo.
- `encode_datum_typed`: inatofautisha agano la maandishi na alamisho la binari la `is_cidr` kati ya `inet` na `cidr` kulingana na aina ya safu; inongeza nafasi ya `+00` kwenye maandishi ya `timestamptz`.
- `DecodeBuf`: uchanganuzi wa maandishi na binari; msneno wa maandishi na msneno wa baiti huchukuliwa kutoka kwenye input, wakati `numeric`, `bytea` ya escapist, `vector`, na `varbit` ya binari huchukuliwa kutoka kwenye buffer ya ndani.
- Inajumuisha `bool`, upana wote wa namba kamili, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, na `numeric`.
- `pg_lsn` huuchanganuliwa hadi `Uint8` na maandishi ya `varbit` huuchanganuliwa hadi `Text`; yote hayo hayana kipengele cha kipekee katika `Datum`.
- `infinity` kwa ajili ya `timestamp` na array za pande nyingi zipo nje ya uwiano unaoelezewa na `Datum`; kosa la `Unsupported` linarudishwa.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: muundo wa maandishi na binari kwa array za kipimo kimoja, kila sehemu inachanganuliwa kulingana na aina yake iliyoangaziwa.
- `encode_record_binary`, `decode_record_binary`: mfululuo wa binari wa sehemu kwa `record` ya muundo usioshikiwa jina (OID 2249); mizigo ya sehemu huhifadhiwa kama iliyo kulingana na aina zao, na array kama `text[]` zinaweza kuwekwa ndani.
- `encode_record_array_binary`, `decode_record_array_binary`: uzungusho wa binari kwa array za `_record` (OID 2287); kichwa cha array na urefu wa kila sehemu huigwa kwa usawa kupitia muundo wa ukubwa imara.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: muundo wa ukubwa imara wa `zerocopy` unaoatumia `I32`/`U32` ya neno kwanza; maeneo ya mwanzoni mwa array na record ya muundo sasa hayatajagwa kwa mkono kwa nafasi ya baiti.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: namba za OID za kawaida kwa `record`, `_record`, na `unknown`; vigezo vya `unknown` hazakundwa kama maandishi katika muundo wa maandishi na binari.

### SCRAM na MD5

- `ServerSecret`: kufungua, kutengeneza, na kutoa `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Mteja na seva wote wanatumia SASLprep (RFC 4013) kwenye nenosiri kabla ya PBKDF2; ikiwa usadisi hauwezekani, rudi kwenye baiti za asili, kulingana na PostgreSQL.
- `ServerExchange`: ushirikiano wa hatua tatu kwa upande wa seva; `client_first` hurudisha `server-first-message`, `client_final` huhakiki ushahidi na hurudisha `server-final-message`.
- `ClientExchange`: ushirikiano kwa upande wa mteja; `first`, `final_message`, `verify_server_final`.
- `md5_password`: inatengeneza jibu la PostgreSQL ya zamani la `md5(md5(password || user) || salt)`.

### Utefuzi wa Mantiki

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), na `HotStandbyFeedback` (`'h'`) kwenye mtiririko wa `CopyBoth`; uunganishaji haichukui alama ya nje ya `CopyData`, na `parse` pia inakubali beba.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, pamoja na mikamilisho ya mtiririko ya v2, v3 `BeginPrepare ('b')`/hatua mbili, na v4 iliyopanuliwa `StreamAbort`; `Prepare` na `StreamPrepare` zina mpangilio mmoja, zote zikianza na `flag`. Kuanzia v2, mikamilisho ya mtiririko inaweka `xid` moja kwa moja baada ya baiti ya alama ya `Message`/`Type`/`Relation`, na `parse_in_stream` inapatikana.
- `PgOutputVersion`: kutoka `V1` hadi `V4`; `StreamAbort` inalobeba tu `xid` na `subxid` katika v2/v3, v4 inalongeza `abort_lsn` na `abort_time`; uunganishaji na uchambuzi vinachagulia mpangilio kwa makazi kwa kila toleo.
- `TupleData`, `TupleValue`, `OldTuple`: kukodisha bila kunakili baiti za fremu kwa aina nne za thamani za nguzo `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: maonyesho na uchambuzi wa kisa-sadishi wa `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` na `PG_EPOCH_UNIX_DAY` zinatoa tofauti kutoka msingi wa 2000-01-01.

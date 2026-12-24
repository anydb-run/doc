# anydb_pg_proto

ឧបករណ៍កូដនិងដេកូដពិធីការខ្សែ PostgreSQL v3 ដែលសរសេរដោយ Rust ឥតជិត៖ គាំទ្រសារផ្នែកមុខ និងផ្នែកក្រោយ ការផ្គូផ្គង SCRAM-SHA-256 ទ្វេទិស ទម្រង់អក្សរ និងទ្រង់ទ្រាយទ្វេភាគដែលអាចធ្វើការរួមគ្នាជាមួយ `anydb_base::Datum` ព្រមទាំងឧបករណ៍កូដនិងដេកូដ `CopyBoth` និង `pgoutput` v1–v4 សម្រាប់ការចម្លងតាមតក្កវិជ្ជា។

មិនមានអាស្រ័យលើ runtime អស៊ីន មិនកាន់សិទ្ធិជាកម្មក្នុង socket ទេ។ សារខ្ចីយืมបៃតដែលទទួលបានដោយផ្ទាល់; ការកូដសរសេរទៅកាន់ `WireBuf` ដែលភាគីហៅបានអនុវត្ត ហើយស្រទាប់បណ្ដាញអាចសរសេរវាដោយផ្ទាល់ទៅក្នុងប៊ូហ្វើផ្ញើដែលបានបង្កក់ ហើយបំពេញវិញនូវវាលប្រវែងបួនបៃតនៅកន្លែង។ ការបែងចែកជាហ្វ្រេម និងការរួមបញ្ចូលដោះស្រាយដោយស្រទាប់បណ្ដាញ; crate នេះត្រឹមផ្ទៀងផ្ទាត់ចំនួនបៃត និងចំនួនប៉ារ៉ាម៉ែត្រនៃហ្វ្រេមនីមួយៗប៉ុណ្ណោះ។

សម្រាប់សំណួរពង្រីក ប៉ារ៉ាម៉ែត្រ OID ក្នុង `Parse` តម្លៃប៉ារ៉ាម៉ែត្រ និងកូដទម្រង់ក្នុង `Bind` ត្រូវបានផ្ទុកតាមរបៀប inline តាមទំហំធម្មតា (ប៉ារ៉ាម៉ែត្រ 8 និងកូដទម្រង់ 2); បញ្ជីទាំងនេះមិនចែកចាយលើ heap សម្រាប់សារនីមួយៗទេ។ តែងតែចែកចាយលើ heap តែនៅពេលលើសសមត្ថភាព inline ប៉ុណ្ណោះ។

ដំណាក់កាលចាប់ផ្ដើមគាំទ្រពី v3.0 ដល់ v3.2៖ ប្រវែងសោស្រៀមរបស់ `CancelRequest` និង `BackendKeyData` ត្រូវបានវិភាគពីប្រវែងលើខ្សែ v3.2 អាចផ្ទុកសោស្រៀមពី 4 ដល់ 256 បៃត។ `PG19_PARAMETER_STATUS` រាយបញ្ជីប៉ារ៉ាម៉ែត្រស្តង់ដារដែលម៉ាស៊ីនមេគួររាយការណ៍បន្ទាប់ពីការចាប់ផ្ដើម PG 19 បានបញ្ចប់។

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
  // ប៉ារ៉ាម៉ែត្រចាប់ផ្ដើមខ្ចីយืมពី builder; ត្រូវតែនៅរស់រហូតដល់ការកូដបញ្ចប់
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query និង Sync ជាសារពីរដែលនៅជាប់គ្នា; អ្នកវិភាគដកវាតាមលំដាប់ពី slice បៃតតែមួយ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ចំនួនគត់ពង្រីកប្រើ OID ថេរ និងទម្រង់ទ្រាយទ្វេភាគ big-endian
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

សូមមើល `examples/wire_round_trip.rs` សម្រាប់ឧទាហរណ៍ពេញលេញ។

លទ្ធផលដេកូដខ្ចីយืมពីបៃតបញ្ចូល ដូច្នេះត្រូវបោះចោលសារមុនមុនពេលវិភាគលើកក្រោយ។

### ការផ្តល់អាជ្ញា

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ក្នុងបរិយាកាសផលិត អ្នកផ្ទៀងផ្ទាត់មកពី pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonce ថេរធានាបង្កើតឡើងវិញបាន; ម៉ាស៊ីនមេអាចប្ដូរទៅ ServerExchange::random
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

សូមមើល `examples/scram_handshake.rs` សម្រាប់ឧទាហរណ៍ពេញលេញ។

## API

### ការចាប់ផ្តើម និង Front-End

- `FeStartupPacket`៖ `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` ក្នុង `CancelRequest` ជា slice ខ្ចីយืม ដែលមានប្រវែងកំណត់ពី 4 ដល់ 256 បៃត។ ប៉ារ៉ាម៉ែត្រចាប់ផ្ដើមបង្ហាញ accessor សម្រាប់ `user`, `database`, `options` និង `application_name`។
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`៖ លេខកំណែពិធីការ; `SslRequest { direct }` ដាក់ស្លាកកាតភ្ជាប់ TLS ដោយផ្ទាល់ ដែលបៃតដំបូងជា TLS ClientHello។
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parameters សម្រាប់ការឈរសម្រេច PG 19 នៅពេលចាប់ផ្តើម។
- `StartupParamBuilder`៖ បន្តក់គូប៉ារ៉ាម៉ែត្រ `name\0value`; `StartupParam` ខ្ចីយืม iterator បៃតរបស់វា។
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`។
- `AuthKind`៖ កំណត់ថាស្លាក `p` ដែលចែករំលែកត្រូវបានវិភាគជាពាក្យសម្ងាត់អក្សរសាស្ត្រសាមញ្ញ/MD5 ឬជា response SASL។

### Back-End

- `BeMessage`៖ រួមមាន `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` ទាំងអស់។
- `ErrorResponse`៖ វាល `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ពេញលេញ។
- `SqlState`៖ SQLSTATE ប្រាំបៃត; លក្ខខណ្ឌជាធម្មតាផ្ដល់ជា constant ដែលភ្ជាប់គ្នា; រួមមានការផុតពេលវេលា transaction `25P04` ការផុតពេលវេលា transaction ស្ងាត់ `25P03` lock មិនអាចប្រើបាន `55P03` ការផុតពេលវេលា session ស្ងាត់ `57P05` ការបរាជ័យ transaction `25P02` ការជាប់គាំង `40P01` និងប្រតិបត្តិការដែលហាមឃាត់ក្នុង transaction កំពុងដំណើរការ `25001`។
- `FieldDescription`៖ ឈ្មោះក្បួន table OID លេខលក្ខណៈ type OID ទទឹង type modifier និងទម្រង់; `new_array` បង្កើតក្បួន array មួយវិមាត្រ និងប្រគល់ `None` ប្រសិនបើ type ធាតុគ្មាន array OID។

### ការកូដ និងដែនកំណត់

- `WireBuf`៖ អ៊ីនធឺហ្វេសគោលដៅកូដ; `Vec<u8>` ជាការអនុវត្តស្តង់ដារ; ស្រទាប់បណ្ដាញអាចអនុវត្តអ៊ីនធឺហ្វេសនេះសម្រាប់ប៊ូហ្វើផ្ញើដែលបានបង្កក់ ដើម្បីសរសេរសារដោយផ្ទាល់ទៅក្នុងប៊ូហ្វើ។
- `MAX_FRAME_LEN`៖ ដែនកំណត់ស្តង់ដារនៃហ្វ្រេមនីមួយៗគឺ 64 MiB; ប្រវែងដែលប្រកាសលើសកម្រិតនេះនឹងត្រូវបានបដិសេធ។
- `MAX_UNAUTH_FRAME_LEN`៖ ដែនកំណត់ហ្វ្រេមនីមួយៗមុនពេលផ្ទៀងផ្ទាត់បញ្ចប់គឺ 16 KiB ដើម្បីទប់ស្កាត់ការពង្រីកការប្រើប្រាស់ប៊ូហ្វើដោយការតភ្ជាប់ដែលមិនទាន់ផ្ទៀងផ្ទាត់។
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`៖ ដែនកំណត់អតិបរមាសម្រាប់ចំនួនប៉ារ៉ាម៉ែត្រ ចំនួនក្បួនលទ្ធផល និងចំនួនធាតុក្នុង array។
- `MAX_SASL_METHOD`៖ ដែនកំណត់អតិបរមាសម្រាប់ចំនួន mechanism SASL ដែលបានប្រកាសក្នុងសំណើផ្ទៀងផ្ទាត់មួយ។
- `MAX_STARTUP_PACKET_LEN`៖ ទំហំអតិបរមារបស់ startup packet ដែលត្រូវគ្នានឹង 10000 បៃតរបស់ PostgreSQL។

### Type OIDs និង Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`៖ ការផ្គូផ្គងឯកភាពរវាង OID របស់ scalar និង array ដោយប្រើវិញ `anydb_pg_err::OidMap` និង `SqlType` ដោយផ្ទាល់ ដោយមិនចាំបាច់រក្សាតារាង array OID ដែលដដែលៗ; `typlen` ជំនួស type ប្រវែងថេរ `cstring` គឺ `-2` និង `vector` ជាប្រវែងប្រែប្រួល។
- `DynamicOidMap`៖ រៀន OID ឌីណាមិកពីអ្នកប្រកាសដោយផ្អែកលើ `Type ('Y')` ក្នុងស្ទ្រីមចម្លង; គាំទ្រការស្វែងរកទ្វេទិសតាម OID ឬឈ្មោះប�
- `encode_datum_text` និង `encode_datum_binary` ៖ ចំណុចគត់ត្រូវបានដាក់ចូលតង្ហទទួលដោយផ្ទាល់តាមរយៈ `itoa` ចំណុចស្វិចតាមរយៈ `zmij`។
- `encode_datum_typed` ៖ បែងបែងមុខអត្ថសម្ពាធ និងចង្អុំ `is_cidr` binary រវាង `inet` ជាមួយ `cidr` ដោយផ្អែកលើប្រភេទជារដ្ឋ បន្ថែមការប្តូរ `+00` ទៅអត្ថសម្ពាធ `timestamptz`។
- `DecodeBuf` ៖ ដោះសក្សិកាអត្ថសម្ពាធ និង binary ៖ អត្ថសម្ពាធ និងខ្សែ byte ត្រូវបានពារពីការបញ្ចូល ខណៈដែល `numeric` `bytea` ដែលបានបញ្ច្រាស់ `vector` និង binary `varbit` ត្រូវបានពារពីតង្ហខាងក្នុង។
- គ្របដណ្តប់លើ `bool` ទំហំចំណុចគត់ទាំងអស់ `float4`/`float8` `text` `bytea` `uuid` `timestamp` `timestamptz` `date` `time` `timetz` `interval` `vector` `jsonb` `pg_lsn` `bit`/`varbit` `inet`/`cidr` និង `numeric`។
- `pg_lsn` ដោះសក្សិកាទៅ `Uint8` អត្ថសម្ពាធ `varbit` ដោះសក្សិកាទៅ `Text` ទាំងពីរមិនមានប្រភេទពិសេសនៅក្នុង `Datum` ទេ។
- `infinity` នៅក្នុង `timestamp` និងចំណាត់ថ្នាក់ក្រុមច្រើនវិមាត្រ លើសចេញពីជួរក្នុងដែល `Datum` អាចបញ្ជាក់បាន នឹងត្រឡប់កំហុស `Unsupported`។
- `encode_array_text` `decode_array_text` `encode_array_binary` `decode_array_binary` ៖ ទម្រង់អត្ថសម្ពាធ និង binary សម្រាប់ចំណាត់ថ្នាក់ក្រុមមួយវិមាត្រ បញ្ចូលលេខកូដធាតុនីមួយៗតាមប្រភេទដែលបានប្រកាស។
- `encode_record_binary` និង `decode_record_binary` ៖ គណៈក្រុមទំនេរ binary របស់ប្រភេទសាមញ្ញរួមគ្មានឈ្មោះ `record` (OID 2249) ទិន្នន័យផ្ទាក់នីមួយៗត្រូវបានរក្សាដូចដើមតាមប្រភេទរបស់វា ចំណាត់ថ្នាក់ក្រុមដូចជា `text[]` អាចស្ទង់បាន។
- `encode_record_array_binary` និង `decode_record_array_binary` ៖ រត់ទៅមក binary សម្រាប់ចំណាត់ថ្នាក់ក្រុម `_record` (OID 2287) ក្បាលចំណាត់ថ្នាក់ក្រុម និងប្រវែងនៃធាតុនីមួយៗ ត្រូវបានដោះសក្សិកាជាមួយគ្នាតាមរយៈស្ថាប័នទំហំថេរ។
- `ArrayHead` `ArrayDimHead` `RecordHead` `RecordFieldHead` ៖ ស្ថាប័នទំហំថេរ `zerocopy` ដែលប្រើ `I32`/`U32` ប្រឈមធំ មុខ binary របស់ចំណាត់ថ្នាក់ក្រុម និងកំណត់សរុបមិនត្រូវបានកាត់ដោយដៃតាមរយៈកំហុស byte ទៀតឡើយ។
- `RECORD_OID` `RECORD_ARRAY_OID` `UNKNOWN_OID` ៖ ថេរ OID ស្តង់ដារសម្រាប់ `record` `_record` និង `unknown` ប៉ារ៉ាម៉ែត្រ `unknown` ត្រូវបានភ្ជាប់ជាអត្ថសម្ពាធទាំងក្នុងទម្រង់អត្ថសម្ពាធ និង binary។

### SCRAM និង MD5

- `ServerSecret` ៖ ដោះសក្សិកា បង្កើត និងទទួល `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`។
- ក្នុងម៉ាស៊ីនគ្រប់គ្រង និងម៉ាស៊ីនបម្រើ ទាំងពីរអនុវត្តនីតិវិធី SASLprep (RFC 4013) មកលើពាក្យស្រមក មុនពេលអនុវត្ត PBKDF2 ប្រសិនបើមិនអាចធ្វើនីតិវិធីបាន នឹងត្រឡប់ទៅ byte ដើម ដែលស្របនឹងការរក្សាទម្លងរបស់ PostgreSQL។
- `ServerExchange` ៖ ការគិតប្រកបដោយបីជំហានខាងម៉ាស៊ីនបម្រើ ៖ `client_first` ត្រឡប់ `server-first-message` ហើយ `client_final` បញ្ជាក់ភស្តុតាង រួចត្រឡប់ `server-final-message`។
- `ClientExchange`: ដំណើរការផ្ទៀងផ្ទាត់ខាង client; `first`, `final_message`, `verify_server_final`។
- `md5_password` ៖ បង្កើតឆ្លើយតប `md5(md5(password || user) || salt)` របស់ PostgreSQL កំណែចាស់។

### ការចម្លងឡូជិច

- `ReplMsg` ៖ `XLogData` (`'w'`) `PrimaryKeepalive` (`'k'`) `StandbyStatusUpdate` (`'r'`) និង `HotStandbyFeedback` (`'h'`) នៅលើស្ត្រីម `CopyBoth` នៅពេលបញ្ចូលលេខកូដ មិនរាប់ចង្អុំ `CopyData` ខាងក្រៅទេ ហើយ `parse` ក៏ទទួលទិន្នន័យនេះផងដែរ។
- `PgOutputMsg` ៖ `Begin` `Commit` `Origin` `Message ('M')` `Type` `Relation` `Insert` `Update` `Delete` `Truncate` ព្រមទាំងប្រតិបត្តិការស្ត្រីម v2 `BeginPrepare ('b')`/បញ្ចូលពីរជំហាន v3 និង `StreamAbort` ពង្រីក v4 ៖ `Prepare` និង `StreamPrepare` ចែករំលែកការរៀបចំដូចគ្នា ទាំងពីរចាប់ផ្តើមដោយ `flag`។ ចាប់ពី v2 ប្រតិបត្តិការស្ត្រីមដាក់ `xid` ជិតបន្ទាប់ពី byte ចង្អុំ `Message`/`Type`/`Relation` និងផ្តល់ `parse_in_stream`។
- `PgOutputVersion` ៖ `V1` ដល់ `V4` ៖ `StreamAbort` នៅ v2/v3 ដឹកនាំត្រឹម `xid` និង `subxid` ប៉ុណ្ណោះ v4 បន្ថែម `abort_lsn` និង `abort_time` ៖ បញ្ចូលលេខកូដ និងដោះសក្សិកាជ្រើសរើសការរៀបចំតាមកំណែដោយខ្ពង់ឆ្អែត។
- `TupleData` `TupleValue` `OldTuple` ៖ ពារ byte ហ្វ្រែមនៃប្រភេទតម្លៃជារដ្ឋបួន `'n'` `'u'` `'t'` `'b'` ដោយមិនចម្លង។
- `PgLsn` ៖ ការបង្ហាញ និងដោះសក្សិកាជាអ៊ិចសេឌេសីម៉ាល់សម្រាប់ `X/YYYYYYYY` ៖ `PG_EPOCH_UNIX_MICRO` និង `PG_EPOCH_UNIX_DAY` ផ្តល់ការប្តូរធៀបនឹង epoch 2000-01-01។

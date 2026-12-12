# anydb_pg_proto

ឧបករណ៍កូដ និងឌីកូដសម្រាប់ពិធីការខ្សែ PostgreSQL v3 សរសេរដោយ Rust សុទ្ធ៖ សារពីផ្នែកខាងមុខ និងខាងក្រោយ, ការចាប់ដៃទ្វេទិស SCRAM-SHA-256, ទម្រង់អក្សរ និងទ្រង់ទ្រាយទ្វេភាគដែលតភ្ជាប់ទៅ `anydb_base::Datum`, ព្រមទាំងការកូដ និងឌីកូដ `CopyBoth` និង `pgoutput` v1–v4 ដែលចាំបាច់សម្រាប់ការចម្លងតក្កវិជ្ជា។

មិនពឹងផ្អែកលើអកម្មអនុវត្ត ហើយមិនរក្សា socket ទេ។ សារយកប៊ីតដែលទទួលបានមកប្រើដោយផ្ទាល់; ការកូដសរសេរទៅ `WireBuf` ដែលភាគីហៅប្រើអនុវត្ត, ស្រទាប់បណ្ដាញអាចសរសេរដោយផ្ទាល់ទៅក្នុងប្លុកផ្ញើដែលបានបង្កក់ រួចបំពេញវិញនូវប្រវែង 4 ប៊ីតនៅកន្លែងដដែល។ ការបំបែកផ្នែក និងការភ្ជាប់ក្នុងតំណាង ត្រូវបានទទួលខុសត្រូវដោយស្រទាប់បណ្ដាញ, crate នេះត្រឹមតែផ្ទៀងផ្ទាត់ចំនួនប៊ីតក្នុងមួយហ្វ្រេម និងចំនួនប៉ារ៉ាម៉ែត្រប៉ុណ្ណោះ។

OID របស់ប៉ារ៉ាម៉ែត្រ `Parse` ក្នុងស្វែងរកពង្រីក, តម្លៃប៉ារ៉ាម៉ែត្រ `Bind` និងកូដទ្រង់ទ្រាយ ត្រូវបានរក្សាទុកដោយផ្ទាល់ក្នុងករណីទំហំធម្មតា (ប៉ារ៉ាម៉ែត្រ 8, កូដទ្រង់ទ្រាយ 2), សារនីមួយៗមិនបំណែងចែកអង្គចងចាំ heap ដាច់ដោយឡែកសម្រាប់បញ្ជីទាំងនេះទេ; វាត្រឡប់ទៅប្រើ heap តែនៅពេលលើសសមត្ថភាពក្នុងក្របខ័ណ្ឌប៉ុណ្ណោះ។

ដំណាក់កាលចាប់ផ្ដើមគាំទ្រពី v3.0 ដល់ v3.2: ប្រវែងសោស្យារបស់ `CancelRequest` និង `BackendKeyData` ត្រូវបានវិភាគតាមប្រវែងនៅលើខ្សែ, v3.2 អាចផ្ទុកសោស្យា 4 ដល់ 256 ប៊ីត។ `PG19_PARAMETER_STATUS` ផ្ដល់ប៉ារ៉ាម៉ែត្រស្តង់ដារដែលគួរត្រឡប់មកវិញក្រោយពេល PG 19 ចាប់ផ្ដើមរួចរាល់។

## ការប្រើប្រាស់

### សារ និងហ្វ្រេម

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // ប៉ារ៉ាម៉ែត្រចាប់ផ្ដើមយក builder មកប្រើ, វាត្រូវនៅរស់រហូតដល់ការកូដបញ្ចប់
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query និង Sync ជាសារពីរដែលនៅជាប់គ្នា, ឧបករណ៍វិភាគយកវាចេញម្ដងម្ខានពីប៊ីតដដែល
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ចំនួនគត់ពង្រីកប្រើ OID ថេរ និងទ្រង់ទ្រាយទ្វេភាគ big-endian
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

ឧទាហរណ៍ពេញលេញមើលនៅ `examples/wire_round_trip.rs`។

លទ្ធផលឌីកូដយកប៊ីតបញ្ចូលមកប្រើ ដូច្នេះត្រូវដាសសារមុនចោលមុនពេលវិភាគលើកក្រោយ។

### ការផ្ទៀងផ្ទាត់អត្តសញ្ញាណ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ក្នុងការដាក់ឱ្យប្រើជាក់ស្ដែង verifier មកពី pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonce ថេរជួយឱ្យអាចផលិតឡើងវិញបាន; ភាគីមេអាចប្រើ ServerExchange::random ជំនួស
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

ឧទាហរណ៍ពេញលេញមើលនៅ `examples/scram_handshake.rs`។

## ចំណុចប្រទាក់

### ការចាប់ផ្ដើម និងផ្នែកខាងមុខ

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` របស់ `CancelRequest` ជា slice ដែលយកមកប្រើ, ប្រវែងកំណត់ពី 4 ដល់ 256 ប៊ីត។ ប៉ារ៉ាម៉ែត្រចាប់ផ្ដើមផ្ដល់ accessors សម្រាប់ `user`, `database`, `options`, `application_name`។
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: លេខកំណែពិធីការ; `SslRequest { direct }` ចង្អុលថាប៊ីតដំបូងជា TLS ClientHello ដោយផ្ទាល់សម្រាប់ការតភ្ជាប់ TLS។
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: ប៉ារ៉ាម៉ែត្រចរចាពេលចាប់ផ្ដើម PG 19។
- `StartupParamBuilder`: បន្តក់គូប៉ារ៉ាម៉ែត្រ `name\0value`; `StartupParam` យក iterator ពីប៊ីតរបស់វាមកប្រើ។
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`។
- `AuthKind`: ជ្រើសរើសថាសម្គាល់ `p` រួមត្រូវវិភាគជាពាក្យសម្ងាត់អក្សរសាស្ត្រសាមញ្ញ/MD5 ឬជាឆ្លើយតប SASL។

### ផ្នែកខាងក្រោយ

- `BeMessage`: រួម `Authentication*` ទាំងអស់, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`។
- `ErrorResponse`: វាល `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ពេញលេញ។
- `SqlState`: SQLSTATE ប្រាំប៊ីត, លក្ខខណ្ឌដែលប្រើញឹកញាប់ផ្ដល់ជា associated constants; រួមមាន transaction timeout `25P04`, idle transaction timeout `25P03`, lock unavailable `55P03`, idle session timeout `57P05`, failed transaction `25P02`, deadlock `40P01` និងការហាមប្រើប្រាស់ប្រតិបត្តិករក្នុង transaction កំពុងដំណើរការ `25001`។
- `FieldDescription`: ឈ្មោះកូឡុម, តារាង OID, លេខលក្ខណៈ, ប្រភេទ OID, ទទឹង, កំណត់ប្រភេទ និងទ្រង់ទ្រាយ; `new_array` បង្កើតកូឡុមអារេមួយវិមាត្រ, ប្រសិនបើប្រភេទធាតុគ្មាន array OID វានឹងប្រគល់ `None`។

### ការកូដ និងការដាក់កំណត់

- `WireBuf`: ចំណុចប្រទាក់គោលដៅសម្រាប់ការកូដ, `Vec<u8>` ជាការអនុវត្តលើកម្រិតស្តង់ដារ; ស្រទាប់បណ្ដាញអាចអនុវត្តវាសម្រាប់ប្លុកផ្ញើដែលបានបង្កក់ ដើម្បីសរសេរសារដោយផ្ទាល់ទៅកាន់ប្លុកផ្ញើ។
- `MAX_FRAME_LEN`: ដោយលើកម្រិតខ្ពស់បំផុតសម្រាប់មួយហ្វ្រេមគឺ 64 MiB; ប្រវែងដែលប្រកាសលើសកម្រិតនេះនឹងត្រូវបានបដិសេធ។
- `MAX_UNAUTH_FRAME_LEN`: កម្រិតខ្ពស់បំផុតសម្រាប់មួយហ្វ្រេមមុនពេលការផ្ទៀងផ្ទាត់អត្តសញ្ញាណបញ្ចប់គឺ 16 KiB, ដើម្បីទប់ស្កាត់ការពង្រីក buffer ដោយការតភ្ជាប់ដែលមិនទាន់ផ្ទៀងផ្ទាត់អត្តសញ្ញាណ។
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: កម្រិតខ្ពស់បំផុតសម្រាប់ចំនួនប៉ារ៉ាម៉ែត្រ, កូឡុមលទ្ធផល និងធាតុអារេ។
- `MAX_SASL_METHOD`: កម្រិតខ្ពស់បំផុតនៃយន្តការ SASL ដែលប្រកាសក្នុងសំណើផ្ទៀងផ្ទាត់អត្តសញ្ញាណមួយ។
- `MAX_STARTUP_PACKET_LEN`៖ ដែនកំណត់អតិបរមារបស់កញ្ចប់ចាប់ផ្តើម ដែលស្របគ្នានឹង 10000 បៃត៍របស់ PostgreSQL។

### ប្រភេទ OID និង Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`៖ ការផ្គូផ្គងរួបរួមរវាង OID ស្កាលារ និង OID អារេ ដោយប្រើត្រង់ៗ `anydb_pg_err::OidMap` និង `SqlType` ដោយមិនរក្សាតារាង OID អារេដែលមានការបង្កើតឡើងវិញទៀត；`typlen` គ្របដណ្តប់លើប្រភេទទំហំថេរ ខណៈ `cstring` មានតម្លៃ `-2` និង `vector` មានទំហំប្រែប្រួល។
- `DynamicOidMap`៖ រៀន OID ឌីណាមិកពីខាងផ្សាយតាម `Type ('Y')` ក្នុងហូរចម្លង ហើយស្វែងរកទ្វេទិសតាម OID ឬឈ្មោះប្រភេទទៅកាន់ `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128` និង `vector`។
- `encode_datum_text`、`encode_datum_binary`៖ លេខបុរាណប្រើ `itoa` ចំណែកលេខទសភាគប្រើ `zmij` ដើម្បីសរសេរផ្ទាល់ទៅក្នុងប៊ុហ្វឺរផ្ទុកចេញ។
- `encode_datum_typed`៖ បែងចែកមុខដើមអត្ថបទ និងសញ្ញាសម្គាល់ប៊ីណារី `is_cidr` សម្រាប់ `inet` និង `cidr` តាមប្រភេទជួរ；អត្ថបទ `timestamptz` ត្រូវបន្ថែមអូហ្វសេត `+00`។
- `DecodeBuf`៖ ការដកស្រង់ទិន្នន័យទម្រង់អត្ថបទ និងប៊ីណារី；អត្ថបទ និងខ្សែបៃត៍ យืมពីទិន្នន័យចូល ខណៈ `numeric`、`bytea` ដែលបានដោះស្រាយសញ្ញាសម្គាល់、`vector` និង `varbit` ប៊ីណារី យืมពីប៊ុហ្វឺរផ្ទៃក្នុង។
- គ្របដណ្តប់លើ `bool`、ទំហំលេខបុរាណទាំងអស់、`float4`/`float8`、`text`、`bytea`、`uuid`、`timestamp`、`timestamptz`、`date`、`time`、`timetz`、`interval`、`vector`、`jsonb`、`pg_lsn`、`bit`/`varbit`、`inet`/`cidr` និង `numeric`។
- `pg_lsn` ត្រូវបានដកស្រង់ជា `Uint8` ចំណែក `varbit` ទម្រង់អត្ថបទត្រូវបានដកស្រង់ជា `Text` ដោយទាំងពីរមិនមានទម្រង់ឯករាជ្យក្នុង `Datum` ទេ។
- `infinity` របស់ `timestamp` និងអារេច្រើនវិមាត្រ មិនស្ថិតក្នុងដែនតំណាងរបស់ `Datum` ទេ ដូច្នេះវាត្រឡប់កំហុស `Unsupported`។
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`៖ ទម្រង់អត្ថបទ និងប៊ីណារីសម្រាប់អារេមួយវិមាត្រ ដោយកូដធាតុមួយៗតាមប្រភេទដែលបានប្រកាស។
- `encode_record_binary`、`decode_record_binary`៖ លំដាប់វាលប៊ីណារីរបស់ `record` មិនមានឈ្មោះ (OID 2249) ដែលផ្ទុកវាលតាមប្រភេទដើមរបស់វា ហើយអាចបង្កប់អារេដូចជា `text[]` បាន។
- `encode_record_array_binary`、`decode_record_array_binary`៖ ការផ្លាស់ទិន្នន័យទៅមកទម្រង់ប៊ីណារីរបស់អារេ `_record` (OID 2287) ដែលក្បាលអារេ និងទំហំធាតុនីមួយៗត្រូវបានវិភាគដោយរចនាសម្ព័ន្ធទំហំថេរ។
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`៖ រចនាសម្ព័ន្ធទំហំថេរ `zerocopy` ដែលប្រើ `I32`/`U32` ប្រព័ន្ធក្បាលធំ ដូច្នេះមុខដើមអារេ និងកំណត់ត្រាស្មុគស្មាញមិនចាំបាច់កាត់ផ្នែកដោយដៃតាមអូហ្វសេតបៃត៍ទៀតទេ។
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`៖ ថេរ OID ស្តង់ដារសម្រាប់ `record`、`_record` និង `unknown`；ប៉ារ៉ាម៉ែត្រ `unknown` ត្រូវបានភ្ជាប់ជាអត្ថបទទាំងក្នុងទម្រង់អត្ថបទ និងប៊ីណារី។

### SCRAM និង MD5

- `ServerSecret`៖ វិភាគ បង្កើត និងបញ្ចេញ `SCRAM-SHA-256$<ចំនួនវគ្គ>:<អំបិល>$<StoredKey>:<ServerKey>`។
- មុន PBKDF2 កម្មវិធីភ្ជាប់ និងម៉ាស៊ីនមេ ត្រូវអនុវត្ត SASLprep (RFC 4013) លើពាក្យសម្ងាត់；បើមិនអាចធ្វើឱ្យស្តង់ដារបានទេ វាត្រឡប់ទៅប៊ីតដើមវិញ ដែលស្របគ្នានឹង PostgreSQL។
- `ServerExchange`៖ ការចាប់ដៃបីជំហានរបស់ម៉ាស៊ីនមេ；`client_first` ត្រឡប់ `server-first-message` ចំណែក `client_final` ផ្ទៀងផ្ទាត់ភស្តុតាង ហើយត្រឡប់ `server-final-message`។
- `ClientExchange`៖ ការចាប់ដៃរបស់កម្មវិធីភ្ជាប់；`first`、`final_message`、`verify_server_final`។
- `md5_password`៖ បង្កើតឆ្លើយតបទម្រង់ចាស់របស់ PostgreSQL គឺ `md5(md5(password || user) || salt)`។

### ការចម្លងតក្កវិជ្ជា

- `ReplMsg`៖ `XLogData` (`'w'`)、`PrimaryKeepalive` (`'k'`)、`StandbyStatusUpdate` (`'r'`) និង `HotStandbyFeedback` (`'h'`) លើហូរ `CopyBoth`；ពេលកូដ វាមិនរួមមានស្លាក `CopyData` ខាងក្រៅទេ ហើយ `parse` ក៏ទទួលតែផ្នែកផ្ទុករបស់វាដែរ។
- `PgOutputMsg`៖ `Begin`、`Commit`、`Origin`、`Message ('M')`、`Type`、`Relation`、`Insert`、`Update`、`Delete`、`Truncate` ព្រមទាំងប្រតិបត្តិការហូរ v2、`BeginPrepare ('b')`/ការត្រៀមពីរដំណាក់កាល v3 និង `StreamAbort` ពង្រីក v4；`Prepare` និង `StreamPrepare` មានរចនាសម្ព័ន្ធដូចគ្នា ដោយទាំងពីរចាប់ផ្តើមដោយ `flag`។ ចាប់ពី v2 ឡើង ប្រតិបត្តិការហូរត្រូវបានដាក់ `xid` តាមបន្ទាប់ពីបៃត់ស្លាក `Message`/`Type`/`Relation` ហើយផ្តល់ `parse_in_stream`។
- `PgOutputVersion`៖ `V1` ដល់ `V4`；`StreamAbort` ក្នុង v2/v3 មានតែ `xid` និង `subxid` ប៉ុណ្ណោះ ខណៈ v4 បន្ថែម `abort_lsn` និង `abort_time` ដោយការកូដ និងដកស្រង់ត្រូវជ្រើសរើសរចនាសម្ព័ន្ធតាមកំណែយ៉ាងតឹងរឹង។
- `TupleData`、`TupleValue`、`OldTuple`៖ តម្លៃឈរ ៤ ប្រភេទ `'n'`、`'u'`、`'t'`、`'b'` ខ្ចីយំប៊ីតហ្វ្រេមដោយមិនចម្លងទិន្នន័យ។
- `PgLsn`៖ ការបង្ហាញ និងវិភាគទម្រង់ hex `X/YYYYYYYY`；`PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` ផ្តល់ចម្ងាយផ្លាស់ពីសម័យកាល 2000-01-01។

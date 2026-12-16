# anydb_pg_proto

កូឌិកសរសេរជា Rust សុទ្ធតសម្រាប់សន្និស្ញន៍ខ្សែ v3 នៃ PostgreSQL៖ សារផ្នែកមុខ និងផ្នែកក្រោយ, ការស្របចេដកដងម្នាក់ SCRAM-SHA-256 ពីរទិស, ទម្រង់អក្សរ និងទម្រង់ binary ដែលសហការជាមួយ `anydb_base::Datum`, និងកូឌិក `CopyBoth` និង `pgoutput` v1–v4 សម្រាប់ការចម្លងលោជីក។

មិនពឹងផ្អែកលើ async runtime មិនមែនជាម្ចាស់ socket សទ។ សារពិច័យ bytes ដែលទទួលបានដោយផ្ទាល់; ការប្រកូដសរសេរទៅក្នុង `WireBuf` ដែលអ្នកហៅអនុវត្ត, ដែលស្រទាប់បណ្ដាញអាចសរសេរដោយផ្ទាល់ទៅក្នុង pooled send buffers និងបំពេញប្រវែង 4 bytes នៅត្រង់កន្លែង។ ការរៀបក្រឡា និងការបញ្ចូលគ្នាត្រូវបានចាត់ចែងដោយស្រទាប់បណ្ដាញ; crate នេះត្រឹមតែផ្ទៀងផ្ទាត់ចំនួន bytes ក្នុងមួយក្រឡា និងចំនួនប៉ារ៉ាម៉ែត្រប៉ុណ្ណោះ។

សម្រាប់ extended queries, OIDs ប៉ារ៉ាម៉ែត្ររបស់ `Parse`, តម្លៃប៉ារ៉ាម៉ែត្ររបស់ `Bind`, និងកូដទម្រង់ត្រូវបានរក្សាទុក inline រហូតដល់ទំហំទូទៅ (ប៉ារ៉ាម៉ែត្រ 8, កូដទម្រង់ 2); មិនមានការចែកដើម heap សម្រាប់សារមួយៗសម្រាប់បញ្ជីទាំងនេះទេ។ ការចែកដើម heap ចាប់ផ្តើមតែនៅពេលដែលសមត្ថភាព inline ត្រូវបានលើស។

ដំណាក់កាលចាប់ផ្តើមគាំទ្រ v3.0 ដល់ v3.2: ប្រវែង key សម្រាប់ `CancelRequest` និង `BackendKeyData` ត្រូវបានបកស្រាយពីប្រវែងនៅលើខ្សែ, ហើយ v3.2 អាចឯកទាត់ keys 4 ដល់ 256 bytes។ `PG19_PARAMETER_STATUS` រៀបរាប់ប៉ារ៉ាម៉ែត្រស្តង់ដារដែល server គួរបើកប្រកាសបន្ទាប់ពីការចាប់ផ្តើម PG 19 រួចរាល់។

## ការប្រើប្រាស់

### សារ និងក្រឡា

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // ប៉ារ៉ាម៉ែត្រចាប់ផ្តើមពិច័យពី builder; វាត្រូវប្រកាន់រស់រានរហូតដល់ការប្រកូដបញ្ចប់
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query និង Sync ជាសារជិតគ្នាពីរ; parser ចាប់យកវាជាបន្តបន្ទាប់ពី byte slice តែមួយ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ចំនួនពណ៌នៅក្នុង extended queries ប្រើ OID ថេរ និងទម្រង់ binary big-endian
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

មើល `examples/wire_round_trip.rs` ដើម្បីមើលឧទាហរណ៍ពេញលេញ។

លទ្ធផលដែលបានដោះស្រាយនឹងក្លាពី byte របស់បញ្ចូល ដូច្នេះសារមុនត្រូវតែដកចេញមុនការដោះស្រាយបន្ត។

### ការផ្តល់អាជ្ញា

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ក្នុងការប្រើប្រាស់ពិតប្រាកដ ការពិនិត្យពិតមកពី pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Nonce ថេរជួយឱ្យអាចប្រតិទូរសរសេរឡើងវិញបាន; server អាចប្តូរទៅ ServerExchange::random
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

មើល `examples/scram_handshake.rs` ដើម្បីមើលឧទាហរណ៍ពេញលេញ។

## API

### ការចាប់ផ្តើម និង Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; ក្នុង `CancelRequest`, អថេរ `secret` ជា slice ដែលបានក្លា ដែលមានកម្រិតប្រវែងពី 4 ទៅ 256 bytes។ Parameters របស់ការចាប់ផ្តើមបង្ហាញ accessors របស់ `user`, `database`, `options`, និង `application_name`។
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: លេខជម្រើស protocol; `SslRequest { direct }` ចំណាំការតភ្ជាប់ TLS ផ្ទាល់ ដែល byte ដំបូងជា TLS ClientHello។
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parameters សម្រាប់ការឈរសម្រេច PG 19 នៅពេលចាប់ផ្តើម។
- `StartupParamBuilder`: ភ្ជាប់ pairs របស់ `name\0value`; `StartupParam` ក្លា byte iterator របស់វា។
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`។
- `AuthKind`: ជ្រើសរើសថា marker រួម `p` ត្រូវបានដោះស្រាយជា password ធម្មតា/MD5 ឬជា SASL response។

### Back-End

- `BeMessage`: រាល់ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`។
- `ErrorResponse`: វាល `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ពេញលេញ។
- `SqlState`: SQLSTATE ប្រាំ byte; ករណីទូទៅមានជា associated constants; រួមមាន timeout មុខងារ `25P04`, timeout នៅស្ងៀមក្នុង មុខងារ `25P03`, lock មិនអាចបាន `55P03`, timeout មិនធ្វើសកម្មភាព `57P05`, មុខងារបរាជ័យ `25P02`, deadlock `40P01`, និង សកម្មភាពមិនអនុញ្ញាតក្នុង មុខងារកំពុងដំណើរការ `25001`។
- `FieldDescription`: ឈ្មោះបង, OID តារាង, លេខ attribute, OID ប្រភេទ, ទទឹង, modifier ប្រភេទ, និង format; `new_array` បង្កើតសជ្ជីយ៍មួយវិមាត្រ, ត្រឡប់ `None` នៅពេលប្រភេទធាតុគ្មាន array OID។

### ការកូដ និងដែនកំណត់

- `WireBuf`: interface កូដទីបំណង; `Vec<u8>` ជា implementation លំនាំដើម; ស្រទាប់បណ្តាញអាច implement វាសម្រាប់ pooled send buffers ដើម្បីសរសេរ messages ចូលទៅក្នុង buffer ដោយផ្ទាល់។
- `MAX_FRAME_LEN`: ដែនកំណត់ per-frame លំនាំដើម 64 MiB; length ដែលប្រកាសលើសពីដែនកំណត់នេះត្រូវបានបដិសេធ។
- `MAX_UNAUTH_FRAME_LEN`: ដែនកំណត់ per-frame 16 KiB មុនពេល authentication បញ្ចប់, ទប់ស្កាត់ការភ្ជាប់មិនមានសម្គាល់អត្តសញ្ញាណ ពីពង្រីកការប្រើ buffer។
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ដែនកំណត់ខាងលើនូវចំនួន parameter, ចំនួនបងលទ្ធផល, និងចំនួនធាតុ array។
- `MAX_SASL_METHOD`: ដែនកំណត់ខាងលើនូវចំនួន SASL mechanisms ដែលប្រកាសក្នុង authentication request មួយ។
- `MAX_STARTUP_PACKET_LEN`: ទំហំ startup packet អតិបរមា, ត្រូវគ្នាជាមួយ 10000 bytes របស់ PostgreSQL។

### Type OIDs និង Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapping រួមគ្នារវាង scalar និង array OIDs, ប្រើឡើងវិញ `anydb_pg_err::OidMap` និង `SqlType` ដោយផ្ទាល់ដោយមិនរក្សា array OID table ដែលផ្តូរសាច់; `typlen` គ្របដណ្តត់ប្រភេទទទឹងថេរ, `cstring` គឺ `-2`, `vector` គឺប្រវែងប្រែប្រួល។
- `DynamicOidMap`: សិក្សា dynamic OIDs ពី publisher ផ្អែកលើ `Type ('Y')` នៅក្នុង replication stream; គាំទ្រការស្វែងរកទ្វេទិសដោយ OID ឬ type name សម្រាប់ `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, និង `vector`។
- `encode_datum_text`, `encode_datum_binary`: ចំនួនគត់ត្រូវបានសរសេរដោយប្រើ `itoa` និងចំនួនអនិមិត្តដោយប្រើ `zmij` ដាក់ផ្ទាល់ទៅក្នុង buffer ចម្លើយ។
- `encode_datum_typed`: បែងចែកមុខពណ៌អក្សរ និងប្លង់ `is_cidr` ប្រភេទ binary រវាង `inet` និង `cidr` ផ្អែកលើប្រភេទ column; បន្ថែម offset `+00` ទៅអក្សរ `timestamptz`។
- ការបំបែកអក្សរ និង binary; ខ្សែអក្សរ និងខ្សែ byte ខ្ចីពី input រឺវា `numeric`, escaped `bytea`, `vector`, និង binary `varbit` ខ្ចីពី buffer ខាងក្នុង។
- គ្របដណ្តប់ `bool`, ទទឹងចំនួនគត់ទាំងអស់, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, និង `numeric`។
- `pg_lsn` បំបែកទៅ `Uint8` និងអក្សរ `varbit` បំបែកទៅ `Text`; មិនមាន variant ជាក់លាក់នៅក្នុង `Datum` នោះទេ។
- `infinity` សម្រាប់ `timestamp` និង arrays ពហុវិមាត្រ ស្ថិតក្រៅដែនសកម្មភាពរបស់ `Datum`; error `Unsupported` ត្រូវបានផ្តល់ចម្លើយ។
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ទម្រង់អក្សរ និង binary សម្រាប់ arrays មួយវិមាត្រ ដែល encode ធាតុនីមួយ្យតាមប្រភេទដែលបានរាយឈ្មោះ។
- `encode_record_binary`, `decode_record_binary`: លំដាប់វាល binary សម្រាប់ `record` ប្រព្រួញអានុប្បរិមាណ (OID 2249); payload វាលនីមួយ្យត្រូវបានរក្សាដូចដើមតាមប្រភេទរបស់វា ហើយ arrays ដូចជា `text[]` អាចត្រូវបានដាក់ជានested។
- `encode_record_array_binary`, `decode_record_array_binary`: round-trip binary សម្រាប់ `_record` arrays (OID 2287); header នៃ array និងប្រវែងធាតុនីមួយ្យត្រូវបាន parse ដោយស្តង់ដារតាមរយៈ struct ទំហំស្តង់ដារ។
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: struct ទំហំស្តង់ដារ `zerocopy` ប្រើ `I32`/`U32` big-endian; មុខដើម array និង composite-record មិនត្រូវបាន slice ដោយដៃតាម byte offset ទៀតទេ។
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: ចំនួនថេរ OID ស្តង់ដារសម្រាប់ `record`, `_record`, និង `unknown`; ប៉ារ៉ាម៉ែត្រ `unknown` ត្រូវបាន bind ជាអក្សរក្នុងទម្រង់អក្សរ និង binary ទាំងពីរ។

### SCRAM និង MD5

- `ServerSecret`: parse, បង្កើត, និងបញ្ចេញ `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`។
- ទាំង client និង server អនុវត្ត SASLprep (RFC 4013) ទៅលើពាក្យសម្ងាត់មុន PBKDF2; ប្រសិនបើមិនអាច normalize បាន ឆ្លៀតទៅ bytes ស្រាល ដូច PostgreSQL។
- `ServerExchange`: ដំណើរការផ្ទៀងផ្ទាត់ 3 ជំហានខាង server; `client_first` ត្រឡប់ `server-first-message`, `client_final` ផ្ទៀងផ្ទាត់ proof និងត្រឡប់ `server-final-message`។
- `ClientExchange`: ដំណើរការផ្ទៀងផ្ទាត់ខាង client; `first`, `final_message`, `verify_server_final`។
- `md5_password` បង្កើតការឆ្លើយតប `md5(md5(password || user) || salt)` បែបបុរាណនៃ PostgreSQL។

### ការចម្លងឡូជិច

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), ហើយ `HotStandbyFeedback` (`'h'`) នៅលើលំហូរ `CopyBoth`; ការប្រមូលផ្តុំមិនរួមបញ្ចូលសញ្ញា `CopyData` ខាងក្រៅទេ ហើយ `parse` ក៏ទទួលទិន្នន័យ payload ដូចគ្នា។
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, បន្ថែមពីលើប្រតិបត្តិការប្រព្រឹត្តការណ៍ប្រភេទស្ត្រីម v2, ប្រភេទ v3 `BeginPrepare ('b')`/ទ្វដំណាក់កាល ហើយ `StreamAbort` បង្កើនទ្វេ v4; `Prepare` និង `StreamPrepare` រួមរចនាប័ត្រដូចគ្នា ទាំងពីរចាប់ផ្តើមដោយ `flag`។ ចាប់ពី v2 ទៅ ប្រតិបត្តិការប្រព្រឹត្តការណ៍ប្រភេទស្ត្រីមដាក់ `xid` ភ្លាមៗបន្ទាប់ពី byte សញ្ញា `Message`/`Type`/`Relation` ហើយ `parse_in_stream` ត្រូវបានផ្តល់ជូន។
- `PgOutputVersion`: ពី `V1` ដល់ `V4`; `StreamAbort` រក្សាតែ `xid` និង `subxid` ក្នុង v2/v3 ដោយ v4 បន្ថែម `abort_lsn` និង `abort_time`; ការប្រមូលផ្តុំ និងការបកស្រាយជ្រើសរើសរចនាប័ត្រតាមជួរលេខដោយជាក់លាក់។
- `TupleData`, `TupleValue`, `OldTuple`: ការទោលយក byte ក្របខ័ណ្ឌដោយគ្មានចម្លងសម្រាប់ប្រភេទតម្លៃសជ្ចាទាំងបួន `'n'`, `'u'`, `'t'`, `'b'`។
- `PgLsn`: ការបង្ហាញ និងការបកស្រាយតាមប្រព័ន្ធសុដមួយនៃ `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` និង `PG_EPOCH_UNIX_DAY` ផ្តល់ផលសរពីចំណុច epoch 2000-01-01។

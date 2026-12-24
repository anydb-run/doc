# anydb_pg_proto

Rust ဖြင့်သာ အကောင်အထည်ဖော်ထားသော PostgreSQL v3 wire protocol codec ဖြစ်သည်။ ဖရန့်အင်းနှင့် ဘက်အင်း message များ၊ နှစ်ဖက်သွား SCRAM-SHA-256 handshake၊ `anydb_base::Datum` နှင့် အပြန်အလှန်လုပ်ဆောင်နိုင်သည့် စာသားနှင့် binary format များ၊ ထို့ပြင် logical replication အတွက် `CopyBoth` နှင့် `pgoutput` v1–v4 codec များကို ပံ့ပိုးသည်။

async runtime မှ independence မရှိဘဲ socket ownership ကိုလည်း မထိန်းသိမ်းပါ။ Message များသည် လက်ခံရရှိသည့် byte များကို တိုက်ရိုက် borrow လုပ်သည်။ Encode လုပ်ရာတွင် caller က အကောင်အထည်ဖော်ထားသည့် `WireBuf` သို့ ရေးသွင်းပြီး network layer က ယင်းကို pooled send buffer ထဲသို့ တိုက်ရိုက်ရေးနိုင်ကာ လေးဘိုင်တ length ဖီးလ်ကို နေရာတင်ပြန်ဖြည့်နိုင်သည်။ Framing နှင့် merging ကို network layer က ကိုင်တွယ်ပြီး ဤ crate က frame တစ်ခုစီ၏ byte အရေအတွက်နှင့် parameter အရေအတွက်ကိုသာ စစ်ဆေးသည်။

extended query များအတွက် `Parse` ၏ parameter OID များ၊ `Bind` ၏ parameter value များနှင့် format code များကို ယေဘုယျအရွယ်အစားများအလိုက် inline သိမ်းဆည်းထားသည် (parameter 8 ခု၊ format code 2 ခု)။ ဤစာရင်းများကို message တစ်ခုစီအတွက် heap allocation မပြုလုပ်ပါ။ inline capacity ကျော်လွန်သည့်အခါတွင်သာ heap allocation ဖြစ်ပေါ်သည်။

startup အဆင့်တွင် v3.0 မှ v3.2 အထိ ပံ့ပိုးသည်။ `CancelRequest` နှင့် `BackendKeyData` တို့၏ key အလျားကို wire မှ length parse လုပ်ယူပြီး v3.2 တွင် ဘိုင်တ 4 မှ 256 အထိ key ကို ထည့်သွင်းနိုင်သည်။ `PG19_PARAMETER_STATUS` တွင် PG 19 startup ပြီးဆုံးပြီးနောက် server က အစီရင်သင့်သော standard parameter များကို ဖော်ပြထားသည်။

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
  // startup parameter များကို builder မှ borrow လုပ်ထားသဖြင့် encode မပြီးဆုံးမီ အသက်ရှင်နေရန် လိုအပ်သည်
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query နှင့် Sync သည် adjoine ခroက် message နှစ်ခုဖြစ်ပြီး parser က byte slice တစ်ခုတည်းမှ အစဉ်လိုက် ဆွဲယူသည်
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // extended integer များသည် fixed OID နှင့် big-endian binary format ကို အသုံးပြုသည်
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

အပြည့်အစုံ example အတွက် `examples/wire_round_trip.rs` ကို ကြည့်ရှုပါ။

decode ရလဒ်များသည် input byte များကို borrow လုပ်ထားသဖြင့် နောက်တစ်ကြိမ် parse မပြုလုပ်မီ ယခင် message ကို drop လုပ်ရမည်။

### အသိအမှတ်ပြုခြင်း

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // production environment တွင် validator ကို pg_authid မှ ရယူသည်
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // fixed nonce က reproducibility ကို အာမခံပေးသည်။ server က ServerExchange::random သို့ ပြောင်းသုံးနိုင်သည်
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

အပြည့်အစုံ example အတွက် `examples/scram_handshake.rs` ကို ကြည့်ရှုပါ။

## API

### Startup နှင့် Front-End

- `FeStartupPacket` တွင် `StartupMessage`၊ `SSLRequest`၊ `GSSENCRequest` နှင့် `CancelRequest` ပါဝင်သည်။ `CancelRequest` အတွင်းရှိ `secret` သည် borrow လုပ်ထားသည့် slice ဖြစ်ပြီး အလျားကို ဘိုင်တ 4 မှ 256 အထိ ကန့်သတ်ထားသည်။ startup parameter များတွင် `user`၊ `database`၊ `options` နှင့် `application_name` accessor များကို ဖော်ပြထားသည်။
- `PROTOCOL_VERSION_3` နှင့် `PROTOCOL_VERSION_3_2` တို့သည် protocol version number များဖြစ်သည်။ `SslRequest { direct }` သည် direct TLS connection ကို သတ်မှတ်ပြီး ၎င်း၏ ပထမဘိုင်တသည် TLS ClientHello ဖြစ်သည်။
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 startup negotiation parameters များ။
- `StartupParamBuilder` သည် `name\0value` parameter pair များကို ပေါင်းစပ်ပေးသည်။ `StartupParam` သည် ၎င်း၏ byte iterator ကို borrow လုပ်သည်။
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`။
- `AuthKind` သည် shared `p` marker ကို plaintext/MD5 password သို့မဟုတ် SASL response အဖြစ် parse လုပ်မည်ကို ဆုံးဖြတ်သည်။

### Back-End

- `BeMessage` တွင် `Authentication*`၊ `ParameterStatus`၊ `BackendKeyData`၊ `ReadyForQuery`၊ `RowDescription`၊ `DataRow`၊ `CommandComplete`၊ `ParseComplete`၊ `BindComplete`၊ `CloseComplete`၊ `NoData`၊ `ParameterDescription`၊ `EmptyQueryResponse`၊ `NegotiateProtocolVersion`၊ `ErrorResponse`၊ `NoticeResponse`၊ `NotificationResponse`၊ `CopyInResponse`၊ `CopyOutResponse`၊ `CopyBothResponse`၊ `CopyData`၊ `CopyDone` နှင့် `CopyFail` အားလုံး ပါဝင်သည်။
- `ErrorResponse` တွင် `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ဖီးလ်အားလုံး ပြည့်စုံစွာ ပါဝင်သည်။
- `SqlState` သည် ဘိုင်ငါးခုပါ SQLSTATE ဖြစ်သည်။ ယေဘုယျ condition များကို associated constant အနေဖြင့် ပံ့ပိုးပေးထားသည်။ transaction timeout `25P04`၊ idle transaction timeout `25P03`၊ lock unavailable `55P03`၊ idle session timeout `57P05`၊ transaction failure `25P02`၊ deadlock `40P01` နှင့် active transaction အတွင်း တားမြစ်ထားသော operation `25001` တို့ ပါဝင်သည်။
- `FieldDescription` တွင် column name၊ table OID၊ attribute number၊ type OID၊ width၊ type modifier နှင့် format ပါဝင်သည်။ `new_array` သည် one-dimensional array column ကို ဖန်တီးပြီး element type တွင် array OID မရှိပါက `None` ကို ပြန်ပေးသည်။

### Encoding နှင့် အကန့်အသတ်များ

- `WireBuf` သည် encode target interface ဖြစ်သည်။ `Vec<u8>` သည် default implementation ဖြစ်ပြီး network layer က pooled send buffer အတွက် ဤ interface ကို အကောင်အထည်ဖော်ကာ message များကို buffer ထဲသို့ တိုက်ရိုက်ရေးနိုင်သည်။
- `MAX_FRAME_LEN` သည် frame တစ်ခုစီ၏ default upper limit 64 MiB ဖြစ်သည်။ ဤ limit ကျော်လွန်သော declared length များကို reject လုပ်မည်။
- `MAX_UNAUTH_FRAME_LEN` သည် authentication ပြီးဆုံးမီ frame တစ်ခုစီ၏ upper limit 16 KiB ဖြစ်ပြီး unauthenticated connection များက buffer usage ကို အလွန်အကျွံ တိုးမြှင့်နိုင်ခြင်းကို ကာကွယ်ပေးသည်။
- `MAX_PARAM_COUNT`၊ `MAX_FIELD_COUNT` နှင့် `MAX_ARRAY_LEN` တို့သည် parameter အရေအတွက်၊ result column အရေအတွက်နှင့် array element အရေအတွက်တို့၏ upper limit များဖြစ်သည်။
- `MAX_SASL_METHOD` သည် authentication request တစ်ခုတည်းတွင် advertise လုပ်နိုင်သော SASL mechanism အရေအတွက်၏ upper limit ဖြစ်သည်။
- `MAX_STARTUP_PACKET_LEN` သည် startup packet ၏ အမြင့်ဆုံးအရွယ်အစားဖြစ်ပြီး PostgreSQL ၏ ဘိုင်တ 10000 နှင့် ကိုက်ညီသည်။

### Type OIDs နှင့် Datum

- `array_oid`၊ `element_oid`၊ `is_array_oid` နှင့် `type_len` တို့သည် scalar နှင့် array OID များကြားတွင် unified mapping ကို ပံ့ပိုးပြီး `anydb_pg_err::OidMap` နှင့် `SqlType` ကို တိုက်ရိုက် ပြန်လည်အသုံးပြုသဖြင့် ထပ်တလဲလဲ array OID table များကို ထိန်းသိမ်းစရာမလိုပါ။ `typlen` သည် fixed-length type များကို cover လုပ်ပြီး `cstring` သည် `-2`၊ `vector` သည် variable-length ဖြစ်သည်။
- `DynamicOidMap`：replication stream ထဲရှိ `Type ('Y')` မှ publisher ကိုအခြေခံ၍ dynamic OID များကို အလိုအလျောက် သိရှိလေ့လာသည်။ `i8`၊ `u8`၊ `u16`၊ `u32`၊ `u64`၊ `i128`၊ `u128` နှင့် `vector` အတွက် OID သို့မဟုတ် အမျိုးအစားအမည်အရ two-way lookup အား ပံ့ပိုးပေးသည်။
- `encode_datum_text`၊ `encode_datum_binary`：integer များကို `itoa` မှတစ်ဆင့်၊ floating-point များကို `zmij` မှတစ်ဆင့် output buffer သို့ တိုက်ရိုက် ရိုက်ထည့်သည်။
- `encode_datum_typed`：column type အလိုက် `inet` နှင့် `cidr` ၏ text prefix တို့နှင့် binary `is_cidr` flag ကို ခွဲခြားသည်။ `timestamptz` text အတွက် `+00` offset ကို ထပ်ဖြည့်လွှင့်သည်။
- `DecodeBuf`：text နှင့် binary decode။ text နှင့် byte string များကို input မှ borrow လုပ်ပြီး၊ `numeric`၊ escaped `bytea`၊ `vector` နှင့် binary `varbit` များကို internal buffer မှ borrow လုပ်သည်။
- `bool`၊ integer width များအားလုံး၊ `float4`/`float8`၊ `text`၊ `bytea`၊ `uuid`၊ `timestamp`၊ `timestamptz`၊ `date`၊ `time`၊ `timetz`၊ `interval`၊ `vector`၊ `jsonb`၊ `pg_lsn`၊ `bit`/`varbit`၊ `inet`/`cidr` နှင့် `numeric` များကို ပေါင်းသွင်းပါသည်။
- `pg_lsn` ကို `Uint8` အဖြစ် decode လုပ်ပြီး၊ `varbit` text ကို `Text` အဖြစ် decode လုပ်သည်။ နှစ်ခုလုံးသည် `Datum` တွင် dedicated variant မရှိပါ။
- `timestamp` ၏ `infinity` နှင့် multidimensional array များသည် `Datum` ၏ expressible range ကို ဝန်ဆန်းလွန်သဖြင့် `Unsupported` error ကို return လုပ်သည်။
- `encode_array_text`၊ `decode_array_text`၊ `encode_array_binary`၊ `decode_array_binary`：one-dimensional array ၏ text နှင့် binary format များ၊ element တစ်ခုစီ၏ declared type အလိုက် တစ်လျှောက်စီ encode လုပ်သည်။
- `encode_record_binary`၊ `decode_record_binary`：anonymous composite type `record` (OID 2249) ၏ binary field sequence။ Field payload တစ်ခုစီကို ၎င်း type အလိုက် မူရင်းအတိုင်း ထိန်းသိမ်းထားပြီး၊ `text[]` စသည့် array များကို nested ပြုလုပ်နိုင်သည်။
- `encode_record_array_binary`၊ `decode_record_array_binary`：`_record` array (OID 2287) ၏ binary round-trip။ array header နှင့် element တစ်ခုစီ၏ length ကို fixed-size struct များဖြင့် တစ်ပြိုင်နက် parse လုပ်သည်။
- `ArrayHead`၊ `ArrayDimHead`၊ `RecordHead`၊ `RecordFieldHead`：big-endian `I32`/`U32` အသုံးပြုသော `zerocopy` fixed-size struct များ။ array နှင့် composite record ၏ prefix များကို byte offset ဖြင့် manual slicing လုပ်စရာ မရှိတော့ပါ။
- `RECORD_OID`၊ `RECORD_ARRAY_OID`၊ `UNKNOWN_OID`：`record`၊ `_record` နှင့် `unknown` ၏ standard OID constant များ။ `unknown` parameter များကို text နှင့် binary format နှစ်မျိုးလုံးတွင် text အဖြစ် bind လုပ်သည်။

### SCRAM နှင့် MD5

- `ServerSecret`：`SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` ကို parse၊ generate၊ output လုပ်သည်။
- client နှင့် server နှစ်ဖက်လုံး PBKDF2 တွက်ချက်မှု မိမိတို့၏အနီးကပ် မှ password ကို SASLprep (RFC 4013) normalization ပြုလုပ်သည်။ normalize မလုပ်နိုင်ပါက raw bytes သို့ fallback လုပ်ပြီး၊ PostgreSQL ၏ behavior နှင့် ကိုက်ညီသည်။
- `ServerExchange`：3-step server-side handshake။ `client_first` မှ `server-first-message` ကို return၊ `client_final` သည် proof ကို verify ပြီး `server-final-message` ကို return လုပ်သည်။
- `ClientExchange`：ကလိယင့်ဘက် handshake။ `first`၊ `final_message`၊ `verify_server_final`။
- `md5_password`：legacy PostgreSQL ၏ `md5(md5(password || user) || salt)` response ကို generate လုပ်သည်။

### လော့ဂျစ်ကယ် ထပ်တူပြုခြင်း

- `ReplMsg`：`CopyBoth` stream ပေါ်ရှိ `XLogData` (`'w'`)၊ `PrimaryKeepalive` (`'k'`)၊ `StandbyStatusUpdate` (`'r'`) နှင့် `HotStandbyFeedback` (`'h'`)။ encode ပါသောအခါ outer `CopyData` marker ကို ထည့်သွင်းမထားပါ၊ `parse` သည်လည်း payload ထိုသို့ accept လုပ်သည်။
- `PgOutputMsg`：`Begin`၊ `Commit`၊ `Origin`၊ `Message ('M')`၊ `Type`၊ `Relation`၊ `Insert`၊ `Update`၊ `Delete`၊ `Truncate`၊ v2 streaming transaction၊ v3 `BeginPrepare ('b')`/two-phase commit နှင့် v4 extension `StreamAbort`။ `Prepare` နှင့် `StreamPrepare` တို့သည် layout အလွှာတူညီပြီး၊ `flag` ဖြင့် စတင်သည်။ v2 မှစ၍ streaming transaction သည် `xid` ကို `Message`/`Type`/`Relation` marker byte ၏ နောက်တွင် ထည့်သွင်းထားပြီး၊ `parse_in_stream` ကို ပံ့ပိုးပေးသည်။
- `PgOutputVersion`：`V1` မှ `V4`။ `StreamAbort` သည် v2/v3 တွင် `xid` နှင့် `subxid` တို့ကိုသာ သယ်ဆောင်ပြီး၊ v4 တွင် `abort_lsn` နှင့် `abort_time` ကို ထပ်ဖြည့်ထားသည်။ encode နှင့် decode သည် version အလိုက် layout ကို တိကျစွာ ရွေးချယ်သည်။
- `TupleData`၊ `TupleValue`၊ `OldTuple`：column value type 4 မျိုး `'n'`၊ `'u'`၊ `'t'`၊ `'b'` ၏ frame bytes များကို zero-copy borrow လုပ်သည်။
- `PgLsn`：`X/YYYYYYYY` ၏ hex display နှင့် parse။ `PG_EPOCH_UNIX_MICRO` နှင့် `PG_EPOCH_UNIX_DAY` သည် 2000-01-01 epoch အားလွန်၍ offset များကို ဖြေရှင်းပေးသည်။

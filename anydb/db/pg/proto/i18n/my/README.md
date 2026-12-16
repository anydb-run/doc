# anydb_pg_proto

PostgreSQL v3 wire protocol အတွက် Pure Rust codec: front-end နှင့် back-end messages၊ bidirectional SCRAM-SHA-256 handshake၊ `anydb_base::Datum` နှင့် interoperable ဖြစ်သော text နှင့် binary formats၊ logical replication အတွက် `CopyBoth` နှင့် `pgoutput` v1–v4 codec များ။

async runtime dependency မရှိ၊ socket ownership မရှိ။ Messages များက လက်ခံရရှိသော bytes များကို တိုက်ရိုက် borrow လုပ်သည်; encoding သည် caller မှ implement လုပ်ထားသော `WireBuf` သို့ ရေးသားပြီး၊ network layer က pooled send buffers သို့ တိုက်ရိုက် ရေးသားနိုင်ကာ four-byte length ကို in-place ဖြင့် backfill လုပ်နိုင်သည်။ Framing နှင့် coalescing ကို network layer က စီမံခန့်ခွဲသည်; ဤ crate သည် per-frame byte counts နှင့် parameter counts များကို စစ်ဆေးခြင်းသာ ပြုလုပ်သည်။

Extended queries အတွက် `Parse` parameter OIDs၊ `Bind` parameter values၊ format codes များကို common sizes (8 parameters၊ 2 format codes) အထိ inline တွင် သိမ်းဆည်းထားသည်; ဤ lists များအတွက် per-message heap allocation မပြုလုပ်ပါ။ Inline capacity ကျော်လွန်သည့်အခါသာ heap allocation စတင်ဖြစ်ပေါ်သည်။

Startup phase သည် v3.0 မှ v3.2 အထိ support လုပ်သည်: `CancelRequest` နှင့် `BackendKeyData` အတွက် key length ကို on-wire length မှ parse လုပ်ပြီး၊ v3.2 သည် 4 မှ 256 bytes အထိ keys များကို carry လုပ်နိုင်သည်။ `PG19_PARAMETER_STATUS` သည် PG 19 startup ပြီးဆုံးပြီးနောက် server သည် report လုပ်သင့်သော standard parameters များကို စာရင်းပြသထားသည်။

## အသုံးပြုနည်း

### Messages နှင့် Frames

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Startup params များက builder မှ borrow လုပ်သည်; encoding ပြီးဆုံးမချင်း အသက်ရှင်နေရမည်
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query နှင့် Sync သည် အနီးစပ်ဆုံး message နှစ်ခုဖြစ်သည်; parser သည် အလားတူ byte slice မှ စီတစ်ချက်စီ ထုတ်ယူသည်
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Extended integers သည် fixed OID နှင့် big-endian binary format ကို အသုံးပြုသည်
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

`examples/wire_round_trip.rs` တွင် ပြည့်စုံသော ဥပမာကို ကြည့်ပါ။

Decode လုပ်ပြီးသော ရလဒ်များသည် input bytes မှ borrow လုပ်ထားသောကြောင့် နောက်တစ်ကြိမ် parse လုပ်မည်ဆိုပါက အရင် message ကို drop လုပ်ရပါမည်။

### အသိအမှတ်ပြုခြင်း

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Production environment တွင် verifier သည် pg_authid မှ လာပါသည်
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fixed nonce သုံးခြင်းဖြင့် reproducible ဖြစ်စေသည်; server များသည် ServerExchange::random သို့ ကူးပြောင်းနိုင်ပါသည်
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

`examples/scram_handshake.rs` တွင် ပြည့်စုံသော ဥပမာကို ကြည့်ပါ။

## API

### Startup နှင့် Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` ထဲက `secret` သည် 4 မှ 256 bytes အထိ length limit ဖြစ်သော borrowed slice ဖြစ်ပါသည်။ Startup parameters မှ `user`, `database`, `options`, နှင့် `application_name` accessors များကို expose လုပ်ထားပါသည်။
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protocol version numbers; `SslRequest { direct }` သည် ပထမ byte သည် TLS ClientHello ဖြစ်သော direct TLS connection ကို flag ပေးပါသည်။
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 startup negotiation parameters များ။
- `StartupParamBuilder`: `name\0value` parameter pairs များကို concatenate လုပ်သည်; `StartupParam` သည် ၎င်း byte iterator ကို borrow လုပ်သည်။
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`။
- `AuthKind`: shared `p` marker ကို plain/MD5 password တစ်ခုအဖြစ် သို့မဟုတ် SASL response တစ်ခုအဖြစ် parse လုပ်မည်ကို select လုပ်သည်။

### Back-End

- `BeMessage` : `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` ဆိုသည့် စာရင်းအားလုံး ပါဝင်ပါသည်။
- `ErrorResponse` : `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ကိုယ်လုံးများအားလုံး ပါဝင်ပါသည်။
- `SqlState` : ၅-အက္ခရာ SQLSTATE; ယေဘုယျ အခြေအနေများကို associated constants အဖြစ် ရရှိနိုင်ပါသည်; transaction timeout `25P04`, idle-in-transaction timeout `25P03`, lock not available `55P03`, idle session timeout `57P05`, failed transaction `25P02`, deadlock `40P01`, နှင့် active transaction တွင် operation disallowed `25001` တို့ ပါဝင်ပါသည်။
- `FieldDescription` : ကော်လံအမည်, table OID, attribute number, type OID, width, type modifier, နှင့် format; `new_array` သည် တစ်-တြစ် array ကော်လံကို ဖန်တီးပြီး element type တွင် array OID မရှိပါက `None` ကို ပြန်ပေးပါသည်။

### Encoding နှင့် အကန့်အသတ်များ

- `WireBuf` : encoding target interface; `Vec<u8>` သည် default implementation ဖြစ်သည်; network layer သည် pooled send buffers အတွက် message များကို buffer တွင် တိုက်ရိုက်ရေးသားရန် implement လုပ်နိုင်ပါသည်။
- `MAX_FRAME_LEN` : default per-frame အကန့်အသတ် ၆၄ MiB; သတ်မှတ်ထားသော length ဤ အကန့်အသတ် ထက် ကျော်လွန်ပါက reject လုပ်ပါသည်။
- `MAX_UNAUTH_FRAME_LEN` : authentication ပြီးစီးမီ per-frame အကန့်အသတ် ၁၆ KiB; unauthenticated connections များက buffer အသုံးပြုမှုကို မြှင့်တင်စေခြင်းကို ကာကွယ်ရန်။
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN` : parameter count, result column count, နှင့် array element count အတွက် အမြင့်ဆုံး အကန့်အသတ်များ။
- `MAX_SASL_METHOD` : authentication request တစ်ခုတွင် advertise လုပ်သော SASL mechanisms အရေအတွက်၏ အမြင့်ဆုံး အကန့်အသတ်။
- `MAX_STARTUP_PACKET_LEN` : startup packet အကြီးဆုံး အရွယ်အစား; PostgreSQL ၏ ၁၀,၀၀၀ bytes နှင့် တူညီသည်။

### Type OIDs နှင့် Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len` : scalar နှင့် array OIDs အကြား unified mapping; array OID table ကို ထပ်ခါ ထပ်ခါ မထိန်းသိမ်းဘဲ `anydb_pg_err::OidMap` နှင့် `SqlType` ကို တိုက်ရိုက် ပြန်အသုံးပြုသည်; `typlen` သည် fixed-width types ကို ကြည့်ရှုသည်၊ `cstring` သည် `-2` ဖြစ်ပြီး၊ `vector` သည် variable-length ဖြစ်သည်။
- `DynamicOidMap` : replication stream တွင် `Type ('Y')` အပေါ် အခြေခံ၍ publisher ကနေ dynamic OIDs ကို သင်ယူသည်; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, နှင့် `vector` အတွက် OID သို့မဟုတ် type name ဖြင့် bidirectional lookup ကို ပံ့ပိုးပေးသည်။
- `encode_datum_text`, `encode_datum_binary`: ဂဏန်းကိန်းများကို `itoa` ဖြင့်၊ ကိန်းဒဿမကိန်းများကို `zmij` ဖြင့် တိုက်ရိုက် output buffer ထဲသို့ ရေးမိမည်။
- `encode_datum_typed`: ကော်လံအမျိုးအစားအရ `inet` နှင့် `cidr` ကြားတွင် text prefix နှင့် binary `is_cidr` flag ကို ခွဲခြားသတ်မှတ်သည်; `timestamptz` text တွင် `+00` offset ထည့်သွင်းမိမည်။
- text နှင့် binary decoding; text နှင့် byte string များသည် input မှ borrow လုပ်ပြီး၊ `numeric`, escaped `bytea`, `vector` နှင့် binary `varbit` များသည် internal buffer မှ borrow လုပ်မိမည်။
- `bool`, အားလုံးသော integer width များ၊ `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, နှင့် `numeric` များကို ပါဝင်အဖုံးလွှမ်းသည်။
- `pg_lsn` ကို `Uint8` သို့ decode လုပ်ပြီး `varbit` text ကို `Text` သို့ decode လုပ်သည်; နှစ်မျိုးလုံးအတွက် `Datum` တွင် သီးသန့် variant မရှိပါ။
- `timestamp` အတွက် `infinity` နှင့် multidimensional array များသည် `Datum` ၏ ပေါင်းသယ်နိုင်သော အကန့်အသတ် နอกဘက်တွင် ဖြစ်သောကြောင့် `Unsupported` error ပြန်လွှင့်မိမည်။
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: one-dimensional array များအတွက် text နှင့် binary format များ; element တစ်ခုချင်းစီကို မှတ်တမ်းတင်ထားသော အမျိုးအစားအရ encode လုပ်မိမည်။
- `encode_record_binary`, `decode_record_binary`: anonymous composite `record` (OID 2249) အတွက် binary field sequence; field payload များကို သက်ဆိုင်ရာ အမျိုးအစားအရ အတိုင်းအတာအတိုင်း ထားရှိပြီး၊ `text[]` ကဲ့သို့သော array များကို nesting ပြုလုပ်နိုင်သည်။
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` array များ (OID 2287) အတွက် binary round-trip; array header နှင့် element တစ်ခုချင်းစီ၏ length ကို fixed-size struct တစ်ခုဖြင့် ညီညာစွာ parse လုပ်မိမည်။
- `zerocopy` fixed-size struct များ၊ big-endian `I32`/`U32` အသုံးပြုသည်; array နှင့် composite-record prefix များကို ထပ်မံ byte offset ဖြင့် ခွဲထုတ်မလုပ်တော့ပါ။
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record`, နှင့် `unknown` အတွက် စံ OID constant များ; `unknown` parameter များကို text နှင့် binary format နှစ်မျိုးလုံးတွင် text အဖြစ် bind လုပ်မိမည်။

### SCRAM နှင့် MD5

- `ServerSecret`: parse၊ generate၊ နှင့် `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` ပြန်လွှင့်မိမည်။
- client နှင့် server နှစ်မျိုးလုံးသည် PBKDF2 မတိုင်မီ password ပေါ်တွင် SASLprep (RFC 4013) ပြုလုပ်မိမည်; normalization ပြုလုပ်၍မရပါက raw bytes သို့ နောက်မပါ ပြန်သွားမိမည်၊ PostgreSQL နှင့် ကိုက်ညီသည်။
- အဆင့်သုံးဆင့် server-side handshake; `client_first` မှ `server-first-message` ပြန်လွှင့်သည်၊ `client_final` တွင် proof ကို verify လုပ်ပြီး `server-final-message` ပြန်လွှင့်မိမည်။
- client-side handshake; `first`, `final_message`, `verify_server_final`။
- `md5_password`: PostgreSQL ၏ ရှေးဟောင်း `md5(md5(password || user) || salt)` တုံ့ပြန်မှုကို ထုတ်ပေးသည်။

### လော့ဂျစ်ကယ် ထပ်တူပြုခြင်း

- `ReplMsg`: `CopyBoth` စီးဆင်းမှုတစ်ခုပေါ်ရှိ `XLogData` (`'w'`)၊ `PrimaryKeepalive` (`'k'`)၊ `StandbyStatusUpdate` (`'r'`) နှင့် `HotStandbyFeedback` (`'h'`) တို့ဖြစ်သည်။ ကုဒ်ပြောင်းခြင်းသည် အပြင်ဘက် `CopyData` အမှတ်အသားကို ချန်လှပ်ထားပြီး `parse` ကလည်း payload ကို အလားတူ လက်ခံသည်။
- `PgOutputMsg`: `Begin`၊ `Commit`၊ `Origin`၊ `Message ('M')`၊ `Type`၊ `Relation`၊ `Insert`၊ `Update`၊ `Delete`၊ `Truncate` တို့အပြင် v2 စီးဆင်းသော transaction များ၊ v3 `BeginPrepare ('b')`/နှစ်အဆင့်နှင့် v4 ဖြင့် တိုးချဲ့ထားသော `StreamAbort` တို့ ပါဝင်သည်။ `Prepare` နှင့် `StreamPrepare` တို့သည် တူညီသော layout ကို မျှဝေပြီး နှစ်ခုစလုံးသည် `flag` ဖြင့် စတင်သည်။ v2 မှစ၍ စီးဆင်းသော transaction များသည် `Message`/`Type`/`Relation` အမှတ်အသားဘိုက်၏ နောက်တွင် `xid` ကို ချက်ချင်းထည့်သွင်းပြီး `parse_in_stream` ကိုလည်း ပံ့ပိုးထားသည်။
- `PgOutputVersion`: `V1` မှ `V4` အထိဖြစ်သည်။ `StreamAbort` သည် v2/v3 တွင် `xid` နှင့် `subxid` ကိုသာ သယ်ဆောင်ပြီး v4 တွင် `abort_lsn` နှင့် `abort_time` တို့ကို ထပ်မံထည့်သွင်းထားသည်။ encoding နှင့် decoding တို့သည် version တစ်ခုစီအလိုက် layout ကို တင်းကျပ်စွာ ရွေးချယ်သည်။
- `TupleData`၊ `TupleValue`၊ `OldTuple`: ကော်လံတန်ဖိုးအမျိုးအစားလေးမျိုးဖြစ်သော `'n'`၊ `'u'`၊ `'t'`၊ `'b'` တို့အတွက် frame ဘိုက်များကို copy မလုပ်ဘဲ ငှားရမ်းအသုံးပြုခြင်းဖြစ်သည်။
- `PgLsn`: `X/YYYYYYYY` ကို hexadecimal ဖြင့် ပြသခြင်းနှင့် ဖတ်ရှုခြင်း၊ `PG_EPOCH_UNIX_MICRO` နှင့် `PG_EPOCH_UNIX_DAY` တို့သည် 2000-01-01 epoch မှ offset များကို ပံ့ပိုးပေးသည်။

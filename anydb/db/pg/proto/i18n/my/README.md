# anydb_pg_proto

PostgreSQL v3 wire protocol အတွက် Rust သန့်သန့် encoder/decoder—front-end နှင့် back-end မက်ဆေ့စ်များ၊ SCRAM-SHA-256 နှစ်ဘက် handshake၊ `anydb_base::Datum` နှင့် ချိတ်ဆက်သော text နှင့် binary format များ၊ ပေါ်လောဂီ replication အတွက် လိုအပ်သော `CopyBoth` နှင့် `pgoutput` v1–v4 encode/decode များ။

Async runtime ကို မမှီခိုဘဲ socket ကို မထိန်းထားပါ။ မက်ဆေ့စ်များသည် ရရှိထားသော byte များကို တိုက်ရိုက် borrow ယူသည်။ Encode ပြီးသော အချက်အလက်ကို caller က implement လုပ်ထားသော `WireBuf` သို့ ရေးသွင်းသည်။ Network layer က pooled send block သို့ တိုက်ရိုက်ရေးသွင်းနိုင်ပြီး မူ

ချဲ့ထွင်ရှာဖွေမှုတွင် `Parse` ပါရာမီတာ OID၊ `Bind` ပါရာမီတာတန်ဖိုးများနှင့် ပုံစံကုဒ်များကို ပုံမှန်အရွယ်အစားအတွင်း တိုက်ရိုက် inline သိမ်းဆည်းထားသည် (ပါရာမီတာ ၈ ခု၊ ပုံစံကုဒ် ၂ ခု)။ မက်ဆေ့တစ်ခုစီသည် ဤစာရင်းများအတွက် heap memory ကို သီးသန့်မခွဲဝေပါ။ inline capacity ကို ကျော်လွန်သည့်အခါသာ heap သို့ ပြန်လည်ဆုတ်ယူသည်။

စတင်မှုအဆင့်တွင် v3.0 မှ v3.2 အထိ ထောက်ပံ့သည်: `CancelRequest` နှင့် `BackendKeyData` ၏ key အလျားကို wire length အတိုင်း ဖတ်ရှုသည်။ v3.2 သည် ဘိုက် ၄ မှ ၂၅၆ အထိ key များကို သယ်ဆောင်နိုင်သည်။ `PG19_PARAMETER_STATUS` သည် PG 19 စတင်မှုပြီးဆုံးပြီးနောက် ပြန်လည်ပို့သင့်သော စံပါရာမီတာများကို ဖော်ပြသည်။

## အသုံးပြုပုံ

### မက်ဆေ့နှင့် ဖရိမ်များ

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // စတင်မှုပါရာမီတာများသည် builder ကို borrow လုပ်ထားသဖြင့် encoding ပြီးဆုံးမီ အသက်ရှင်နေရန် လိုအပ်သည်
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query နှင့် Sync သည် အနီးစပ်ဆုံး မက်ဆေ့နှစ်ခုဖြစ်ပြီး parser သည် ဘိုက်အစုတစ်ခုတည်းမှ အစဉ်လိုက် ယူဆောင်သည်
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ချဲ့ထွင်ကိန်းပြည့်များသည် ပုံသေ OID နှင့် big-endian binary ပုံစံကို အသုံးပြုသည်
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

အပြည့်အစုံဥပမာကို `examples/wire_round_trip.rs` တွင် ကြည့်နိုင်သည်။

Decode ရလဒ်သည် input ဘိုက်များကို borrow လုပ်ထားသဖြင့် နောက်တစ်ကြိမ် ဖတ်ရှုမှုမပြုလုပ်မီ ယခင်မက်ဆေ့ကို ပယ်ချရမည်။

### အတည်ပြုမှု

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // လက်တွေ့တပ်ဆင်မှုတွင် verifier သည် pg_authid မှ ရရှိသည်
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ပုံသေ nonce သည် ထပ်တလဲလဲဖန်တီးနိုင်စေရန် အထောက်အကူပြုသည်။ server ထဲတွင် ServerExchange::random ကို အသုံးပြုနိုင်သည်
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

အပြည့်အစုံဥပမာကို `examples/scram_handshake.rs` တွင် ကြည့်နိုင်သည်။

## အင်တာဖေ့စ်များ

### စတင်မှုနှင့် front-end

- `FeStartupPacket`: `StartupMessage`၊ `SSLRequest`၊ `GSSENCRequest`၊ `CancelRequest`။ `CancelRequest` ၏ `secret` သည် borrowed slice ဖြစ်ပြီး အလျားကို ဘိုက် ၄ မှ ၂၅၆ အထိ ကန့်သတ်ထားသည်။ စတင်မှုပါရာမီတာများတွင် `user`၊ `database`၊ `options` နှင့် `application_name` accessors ပါဝင်သည်။
- `PROTOCOL_VERSION_3`၊ `PROTOCOL_VERSION_3_2`: protocol ဗားရှင်းနံပါတ်များ။ `SslRequest { direct }` သည် ပထမဘိုက်မှစ၍ TLS ClientHello ဖြစ်သော direct TLS ဆက်သွယ်မှုကို သတ်မှတ်သည်။
- `PG19_PARAMETER_STATUS`၊ `SERVER_VERSION`၊ `SERVER_VERSION_NUM`၊ `CLIENT_ENCODING`၊ `DATE_STYLE`၊ `TIME_ZONE`: PG 19 စတင်မှုညှိနှိုင်းမှုပါရာမီတာများ။
- `StartupParamBuilder`: `name\0value` ပါရာမီတာတွဲများကို ဆက်စပ်တည်ဆောက်သည်။ `StartupParam` သည် ၎င်း၏ ဘိုက်များကို borrow လုပ်ပြီး iterate လုပ်သည်။
- `FeMessage`: `Query`၊ `Parse`၊ `Bind`၊ `Describe`၊ `Execute`၊ `Close`၊ `Sync`၊ `Flush`၊ `Terminate`၊ `CopyData`၊ `CopyDone`၊ `CopyFail`၊ `PasswordMessage`၊ `SaslInitialResponse`၊ `SaslResponse`။
- `AuthKind`: မျှဝေထားသော `p` marker ကို plaintext/MD5 password သို့မဟုတ် SASL response အဖြစ် ဖတ်ရှုရန် ရွေးချယ်သည်။

### backend

- `BeMessage`: `Authentication*`၊ `ParameterStatus`၊ `BackendKeyData`၊ `ReadyForQuery`၊ `RowDescription`၊ `DataRow`၊ `CommandComplete`၊ `ParseComplete`၊ `BindComplete`၊ `CloseComplete`၊ `NoData`၊ `ParameterDescription`၊ `EmptyQueryResponse`၊ `NegotiateProtocolVersion`၊ `ErrorResponse`၊ `NoticeResponse`၊ `NotificationResponse`၊ `CopyInResponse`၊ `CopyOutResponse`၊ `CopyBothResponse`၊ `CopyData`၊ `CopyDone`၊ `CopyFail` အားလုံး ပါဝင်သည်။
- `ErrorResponse`: အပြည့်အစုံ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` fields များ။
- `SqlState`: ဘိုက် ၅ ခုပါ SQLSTATE ဖြစ်ပြီး အသုံးများသော conditions များကို associated constants များဖြင့် ပံ့ပိုးထားသည်။ transaction timeout `25P04`၊ idle transaction timeout `25P03`၊ lock unavailable `55P03`၊ idle session timeout `57P05`၊ failed transaction `25P02`၊ deadlock `40P01` နှင့် active transaction အတွင်း ချုပ်ပပိတ်ထားသော operations `25001` တို့ ပါဝင်သည်။
- `FieldDescription`: column name၊ table OID၊ attribute number၊ type OID၊ width၊ type modifier နှင့် format တို့ ပါဝင်သည်။ `new_array` သည် 1-dimensional array column ကို ဖန်တီးပြီး element type တွင် array OID မရှိပါက `None` ကို ပြန်ပေးသည်။

### Encoding နှင့် ကန့်သတ်ချက်များ

- `WireBuf`: encoding target interface ဖြစ်ပြီး `Vec<u8>` သည် default implementation ဖြစ်သည်။ network layer သည် pooled send blocks အတွက် ၎င်းကို implement လုပ်နိုင်ပြီး မက်ဆေ့များကို send block ထဲသို့ တိုက်ရိုက်ရေးသွင်းနိုင်သည်။
- `MAX_FRAME_LEN`: default တစ်ဖရိမ်အမြင့်ဆုံး 64 MiB။ ကြေညာထားသော အလျားသည် အမြင့်ဆုံးကို ကျော်လွန်ပါက ပယ်ချမည်။
- `MAX_UNAUTH_FRAME_LEN`: authentication မပြီးဆုံးမီ တစ်ဖရိမ်အမြင့်ဆုံး 16 KiB ဖြစ်ပြီး unauthenticated connections မှ buffer ကို အလွန်အကျွံမစွဲထွက်စေရန် ကာကွယ်သည်။
- `MAX_PARAM_COUNT`၊ `MAX_FIELD_COUNT`၊ `MAX_ARRAY_LEN`: parameters၊ result columns နှင့် array elements ၏ count အမြင့်ဆုံးများ။
- `MAX_SASL_METHOD`: တစ်ကြိမ်သော authentication request တွင် ကြေညာနိုင်သော SASL mechanisms အရေအတွက်၏ အမြင့်ဆုံး။
- `MAX_STARTUP_PACKET_LEN`：စတင်ချိတ်ဆက်မှု ပါကက်အရွယ်အစား အများဆုံးကန့်သတ်ချက်ဖြစ်ပြီး PostgreSQL ၏ ဘိုက် ၁၀,၀၀၀ နှင့် ကိုက်ညီသည်။

### အမျိုးအစား OID နှင့် Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`：စကေလာ OID နှင့် အာရေဖ် OID တို့ကို တစ်သမတ်တည်း မြေပုံချရန် `anydb_pg_err::OidMap` နှင့် `SqlType` တို့ကို တိုက်ရိုက်ပြန်လည်အသုံးပြုပြီး ထပ်တလဲလဲ အာရေဖ် OID ဇယားများကို ထိန်းသိမ်းမည်မဟုတ်ပေ။ `typlen` သည် ကိန်းသေအလျားရှိသော အမျိုးအစားများကို ဖုံးကွယ်ပေးပြီး `cstring` သည် `-2`၊ `vector` သည် အလျားပြောင်းလဲနိုင်သော အမျိုးအစားဖြစ်သည်။
- `DynamicOidMap`：ပုံကူးစီးဆင်းမှုထဲရှိ `Type ('Y')` ကို အခြေခံ၍ ထုတ်လွှင့်ဘက်၏ ဒိုင်းနမစ် OID များကို သင်ယူပြီး OID သို့မဟုတ် အမျိုးအစားအမည်အရ `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128` နှင့် `vector` တို့ကို နှစ်ဖက်သတ်မှတ် ရှာဖွေနိုင်သည်။
- `encode_datum_text`、`encode_datum_binary`：ပြည့်ကိန်းများကို `itoa` ဖြင့်၊ ပုံမှန်ကိန်းများကို `zmij` ဖြင့် ထုတ်လွှတ်ဘတ်ဖ်ဖာထဲသို့ တိုက်ရိုက်ရေးသွင်းသည်။
- `encode_datum_typed`：ကော်လံအမျိုးအစားအလိုက် `inet` နှင့် `cidr` တို့၏ စာသားရှေ့ဆက်ပိုင်းနှင့် ဘိုင်နာရီ `is_cidr` အလံတို့ကို ခွဲခြားသည်။ `timestamptz` စာသားတွင် `+00` ရွေ့လျားမှုကို ထပ်ဆောင်းသည်။
- `DecodeBuf`：စာသားနှင့် ဘိုင်နာရီ ဖတ်ဖွင့်မှုများကို ဆောင်ရွက်သည်။ စာသားနှင့် ဘိုက်စီးရီးများသည် ဝင်ရိုးမှ အသုံးပြုခွင့်ယူပြီး `numeric`၊ escape ပြုလုပ်ပြီးသော `bytea`၊ `vector` နှင့် ဘိုင်နာရီ `varbit` တို့သည် အတွင်းဘတ်ဖ်ဖာမှ အသုံးပြုခွင့်ယူသည်။
- `bool`၊ ပြည့်ကိန်းအလျားအားလုံး၊ `float4`/`float8`၊ `text`၊ `bytea`၊ `uuid`၊ `timestamp`၊ `timestamptz`၊ `date`၊ `time`၊ `timetz`၊ `interval`၊ `vector`၊ `jsonb`၊ `pg_lsn`၊ `bit`/`varbit`၊ `inet`/`cidr` နှင့် `numeric` တို့ကို ဖုံးကွယ်သည်။
- `pg_lsn` ကို `Uint8` အဖြစ် ဖတ်ဖွင့်ပြီး `varbit` စာသားကို `Text` အဖြစ် ဖတ်ဖွင့်သည်။ ဤနှစ်မျိုးစလုံးသည် `Datum` တွင် သီးခြားပုံစံမရှိပေ။
- `timestamp` ၏ `infinity` နှင့် အဆင့်မြင့်အာရေဖ်များသည် `Datum` ၏ ဖော်ပြနိုင်သည့် အကျုံးဝင်မှုအတွင်း မပါဝင်သဖြင့် `Unsupported` အမှားကို ပြန်ပို့သည်။
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`：တစ်ဖက်သတ်အာရေဖ်များ၏ စာသားနှင့် ဘိုင်နာရီပုံစံများဖြစ်ပြီး အစိတ်အပိုင်းတစ်ခုစီကို ကြေညာထားသော အမျိုးအစားအလိုက် ကုဒ်ပြုလုပ်သည်။
- `encode_record_binary`、`decode_record_binary`：OID 2249 ရှိသော အမည်မဲ့ composite `record` ၏ ဘိုင်နာရီ ဖီးလ်အစဉ်ဖြစ်ပြီး ဖီးလ်အကျိုးအကျေးများကို ၎င်းတို့၏ အမျိုးအစားအတိုင်း မပြောင်းလဲဘဲ ထိန်းသိမ်းထားနိုင်ကာ `text[]` ကဲ့သို့သော အာရေဖ်များကိုလည်း အလွှာခွဲ ဖွဲ့စည်းနိုင်သည်။
- `encode_record_array_binary`、`decode_record_array_binary`：OID 2287 ရှိသော `_record` အာရေဖ်၏ ဘိုင်နာရီ သွား-လာပုံစံဖြစ်ပြီး အာရေဖ်ခေါင်းစဉ်နှင့် အစိတ်အပိုင်းတစ်ခုစီ၏ အလျားတို့ကို ကိန်းသေဖွဲ့စည်းပုံမှ တစ်သမတ်တည်း ဖတ်ဖွင့်သည်။
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`：`zerocopy` ကိန်းသေဖွဲ့စည်းပုံများဖြစ်ပြီး big-endian `I32`/`U32` ကို အသုံးပြုသည်။ အာရေဖ်နှင့် composite record များ၏ ရှေ့ဆက်ပိုင်းကို ဘိုက်ရွေ့လျားမှုအရ လက်ဖြင့် ခွဲယူတော့မည်မဟုတ်ပေ။
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`：`record`၊ `_record` နှင့် `unknown` တို့၏ စံ OID ကိန်းသတ်များဖြစ်သည်။ `unknown` ပါရာမီတာသည် စာသားနှင့် ဘိုင်နာရီပုံစံနှစ်မျိုးစလုံးတွင် စာသားအဖြစ် ချိတ်ဆက်သည်။

### SCRAM နှင့် MD5

- `ServerSecret`：`SCRAM-SHA-256$<လှည့်ပတ်အရေအတွက်>:<နမ့်>$<StoredKey>:<ServerKey>` ကို ဖတ်ဖွင့်၊ ဖန်တီးနှင့် ထုတ်လွှတ်သည်။
- ဖောက်သည်ဘက်နှင့် ဝန်ဆောင်မှုပေးဘက်တို့သည် PBKDF2 မပြုလုပ်မီ ငွေစက္ကူကို SASLprep (RFC 4013) ဖြင့် ကိုင်တွယ်ကြသည်။ စံပြုမဖြစ်နိုင်ပါက PostgreSQL နှင့်အညီ မူလဘိုက်များသို့ ပြန်လည်ဆုတ်ယူသည်။
- `ServerExchange`：ဝန်ဆောင်မှုပေးဘက်၏ အဆင့်သုံးဆင့် ချိတ်ဆက်မှုဖြစ်သည်။ `client_first` က `server-first-message` ကို ပြန်ပို့ပြီး `client_final` က သက်သေခံချက်ကို စစ်ဆေးကာ `server-final-message` ကို ပြန်ပို့သည်။
- `ClientExchange`：ဖောက်သည်ဘက်၏ ချိတ်ဆက်မှုဖြစ်ပြီး `first`၊ `final_message` နှင့် `verify_server_final` တို့ပါဝင်သည်။
- `md5_password`：PostgreSQL ၏ ရှေးပုံစံ `md5(md5(password || user) || salt)` တုံ့ပြန်ချက်ကို ဖန်တီးသည်။

### လောဂျစ်ကော်ပီ

- `ReplMsg`：`CopyBoth` စီးဆင်းမှုပေါ်ရှိ `XLogData` (`'w'`)၊ `PrimaryKeepalive` (`'k'`)၊ `StandbyStatusUpdate` (`'r'`) နှင့် `HotStandbyFeedback` (`'h'`) တို့ဖြစ်သည်။ ကုဒ်ပြုလုပ်ရာတွင် အပြင်ဘက် `CopyData` တံဆိပ်ကို မထည့်သွင်းဘဲ `parse` ကလည်း ၎င်းတို့၏ အကျိုးအကျေးကို တိုက်ရိုက် လက်ခံသည်။
- `PgOutputMsg`：`Begin`၊ `Commit`၊ `Origin`၊ `Message ('M')`၊ `Type`၊ `Relation`၊ `Insert`၊ `Update`၊ `Delete`၊ `Truncate` နှင့် v2 စီးဆင်းမှု transaction များ၊ v3 `BeginPrepare ('b')`/အဆင့်နှစ်ဆင့် transaction များ၊ v4 တိုးချဲ့ထားသော `StreamAbort` တို့ပါဝင်သည်။ `Prepare` နှင့် `StreamPrepare` တို့၏ ဖွဲ့စည်းပုံသည် တစ်မျိုးတည်းဖြစ်ပြီး နှစ်မျိုးစလုံးသည် `flag` ဖြင့် စတင်သည်။ v2 မှစ၍ စီးဆင်းမှု transaction များသည် `Message`/`Type`/`Relation` တံဆိပ်ဘိုက်များနောက်တွင် `xid` ကို ချက်ချင်းထည့်သွင်းပြီး `parse_in_stream` ကိုလည်း ပံ့ပိုးပေးသည်။
- `PgOutputVersion`：`V1` မှ `V4` အထိ ဖြစ်သည်။ `StreamAbort` သည် v2/v3 တွင် `xid` နှင့် `subxid` သာပါဝင်ပြီး v4 တွင် `abort_lsn` နှင့် `abort_time` တို့ကို ထပ်ဆောင်းထားသည်။ ကုဒ်ပြုလုပ်ခြင်းနှင့် ဖတ်ဖွင့်ခြင်းတို့သည် ဗားရှင်းအလိုက် ဖွဲ့စည်းပုံကို တိတိကျကျ ရွေးချယ်သည်။
- `TupleData`၊ `TupleValue`၊ `OldTuple` - `'n'`၊ `'u'`၊ `'t'`၊ `'b'` ကော်လံတန်ဖိုးလေးမျိုးကို ဖရိမ်ဘိုင်တစ်များမှ သုညကူးယူမှုဖြင့် ယူသုံးသည်။
- `PgLsn` - `X/YYYYYYYY` ဆဋ္ဌမနံပါတ်ဖြင့် ပြသခြင်းနှင့် ဖတ်ရှုခြင်း；`PG_EPOCH_UNIX_MICRO`၊ `PG_EPOCH_UNIX_DAY` တို့သည် 2000-01-01 ခေတ်အစမှ အကွာအဝေးကို ဖော်ပြသည်။

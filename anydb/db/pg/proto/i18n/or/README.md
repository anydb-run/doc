# anydb_pg_proto

PostgreSQL v3 ଲାଇନ୍ ପ୍ରୋଟୋକଲ୍ ପାଇଁ ଶୁଦ୍ଧ Rust ଏନକୋଡର-ଡିକୋଡର: ଫ୍ରଣ୍ଟଏଣ୍ଡ ଓ ବ୍ୟାକଏଣ୍ଡ ମେସେଜ୍, SCRAM-SHA-256 ଦ୍ୱି-ଦିଗ ହ୍ୟାଣ୍ଡଶେକ୍, `anydb_base::Datum` ସହ ଯୋଡ଼ାଯାଇଥିବା ଟେକ୍ସଟ୍ ଓ ବାଇନେରୀ ଫର୍ମାଟ୍, ଏବଂ ଲଞ୍ଜିକାଲ୍ ରେପ୍ଲିକେସନ୍ ପାଇଁ ଆବଶ୍ୟକ `CopyBoth` ଓ `pgoutput` v1–v4 ଏନକୋଡିଂ-ଡିକୋଡିଂ।

ଏସିଙ୍କ୍ରୋନସ୍ ରଣ୍ଟାଇମ୍ ଉପରେ ନିର୍ଭର କରେ ନାହିଁ, socket ଧରି ରଖେ ନାହିଁ। ମେସେଜ୍ ଗ୍ରହଣ କରିଥିବା ବାଇଟକୁ ସିଧାସଳଖ ବୋରୋ ନେଇଥାଏ; ଏନକୋଡିଂ କଲର୍-କର୍ ଅଭିବ୍ୟାଖ୍ୟା କରିଥିବା `WireBuf` ରେ ଲେଖାଯାଏ, ନେଟୱର୍କ ଲେୟାର ସିଧାସଳଖ ପୁଲଡ୍ ସେଣ୍ଡ ବ୍ଲକ୍‌ରେ ଲେଖି ସେହି ସ୍ଥାନରେ ଚାର୍-ବାଇଟ୍ ଲେଞ୍ଗ୍ଥ ପୁନଃଲେଖନ କରିପାରେ। ଫ୍ରାଗମେଣ୍ଟେସନ୍ ଓ ପ୍ୟାକେଟ୍ ଯୋଡ଼ାଯିବା ନେଟୱର୍କ ଲେୟାରର ଦାୟିତ୍ୱ; ଏହି crate କେବଳ ଏକ ଫ୍ରେମ୍‌ର ବାଇଟ୍ ସଂଖ୍ୟା ଓ ପାରାମିଟର୍ ସଂଖ୍ୟା ପ୍ରମାଣିତ କରେ।

ଏକ୍ସଟେଣ୍ଡେଡ୍ କ୍ୱେରୀର `Parse` ପାରାମିଟର୍ OID, `Bind` ପାରାମିଟର୍ ମୂଲ୍ୟ ଓ ଫର୍ମାଟ୍ କୋଡ୍ ସାଧାରଣ ପରିମାଣରେ ସିଧାସଳଖ ଇନଲାଇନ୍ ରଖାଯାଏ (8 ଟି ପାରାମିଟର୍, 2 ଟି ଫର୍ମାଟ୍ କୋଡ୍), ପ୍ରତ୍ୟେକ ମେସେଜ୍ ଏହି ତାଲିକା ପାଇଁ ଅଲଗା ହିପ୍ ମେମୋରୀ ଆବଣ୍ଟନ କରେ ନାହିଁ; ଇନଲାଇନ୍ କ୍ଷମତା ଅତିକ୍ରମ ହେଲେ ହିଁ ହିପ୍‌କୁ ଫେରିଯାଏ।

ଷ୍ଟାର୍ଟଅପ୍ ଚରଣରେ v3.0 ରୁ v3.2 ପର୍ଯ୍ୟନ୍ତ ସମର୍ଥନ: `CancelRequest` ଓ `BackendKeyData`ର କି ଲେଞ୍ଗ୍ଥ ନେଟ୍-ଅନ୍-ବାୟର୍ ଲେଞ୍ଗ୍ଥ ଅନୁସାରେ ପାର୍ସ୍ ହୁଏ, v3.2 ରେ 4 ରୁ 256 ବାଇଟ୍ ପର୍ଯ୍ୟନ୍ତ କି ରହିପାରେ। `PG19_PARAMETER_STATUS` PG 19 ଷ୍ଟାର୍ଟଅପ୍ ସମ୍ପୂର୍ଣ୍ଣ ହେବା ପରେ ଫେରାଇ ଦେବାକୁ ଥିବା ମାନକ ପାରାମିଟର୍ ଦିଏ।

## ବ୍ୟବହାର

### ମେସେଜ୍ ଓ ଫ୍ରେମ୍

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // ଷ୍ଟାର୍ଟଅପ୍ ପାରାମିଟର୍ builder କୁ ବୋରୋ ନେଇଥାଏ; ଏନକୋଡିଂ ସମ୍ପୂର୍ଣ୍ଣ ହେବା ପୂର୍ବରୁ ଏହାକୁ ଜୀବିତ ରଖିବା ଆବଶ୍ୟକ
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // କ୍ୱେରୀ ଓ Sync ପରସ୍ପରର ପାଖାପାଖି ଦୁଇଟି ମେସେଜ୍; ପାର୍ସର୍ ସେମାନଙ୍କୁ ସମାନ ବାଇଟ୍ ଖଣ୍ଡରୁ କ୍ରମାନ୍ୱୟରେ ନିଏ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ଏକ୍ସଟେଣ୍ଡେଡ୍ ଇଣ୍ଟେଜର୍ ନିର୍ଦ୍ଦିଷ୍ଟ OID ଓ ବାଇଗଣ୍-ଏଣ୍ଡିଆନ୍ ବାଇନେରୀ ଫର୍ମାଟ୍ ବ୍ୟବହାର କରେ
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

ସମ୍ପୂର୍ଣ୍ଣ ଉଦାହରଣ ପାଇଁ `examples/wire_round_trip.rs` ଦେଖନ୍ତୁ।

ଡିକୋଡିଂ ଫଳାଫଳ ଇନପୁଟ୍ ବାଇଟକୁ ବୋରୋ ନେଇଥାଏ, ତେଣୁ ପରବର୍ତ୍ତୀ ପାର୍ସିଂ ପୂର୍ବରୁ ପୂର୍ବ ମେସେଜ୍‌ଟିକୁ ଛାଡ଼ିଦେବା ଆବଶ୍ୟକ।

### ପ୍ରମାଣିକରଣ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ବାସ୍ତବ ଡିପ୍ଲଏମେଣ୍ଟରେ verifier pg_authid ରୁ ଆସେ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ନିର୍ଦ୍ଦିଷ୍ଟ nonce ପୁନର୍ଉତ୍ପାଦନ ସହଜ କରେ; ସର୍ଭର ପକ୍ଷ ServerExchange::random ବ୍ୟବହାର କରିପାରେ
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

ସମ୍ପୂର୍ଣ୍ଣ ଉଦାହରଣ ପାଇଁ `examples/scram_handshake.rs` ଦେଖନ୍ତୁ।

## ଇଣ୍ଟରଫେସ୍

### ଷ୍ଟାର୍ଟଅପ୍ ଓ ଫ୍ରଣ୍ଟଏଣ୍ଡ

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`ର `secret` ଏକ ବୋରୋ ସ୍ଲାଇସ୍, ଲେଞ୍ଗ୍ଥ ସୀମା 4 ରୁ 256 ବାଇଟ୍। ଷ୍ଟାର୍ଟଅପ୍ ପାରାମିଟର୍ `user`, `database`, `options`, `application_name` ଅକ୍ସେସର ପ୍ରଦାନ କରେ।
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: ପ୍ରୋଟୋକଲ୍ ଭର୍ସନ୍ ନମ୍ବର୍; `SslRequest { direct }` ପ୍ରଥମ ବାଇଟ୍ ହିଁ TLS ClientHello ଥିବା ପ୍ରତ୍ୟକ୍ଷ TLS ସଂଯୋଗକୁ ଚିହ୍ନଟ କରେ।
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 ଷ୍ଟାର୍ଟଅପ୍ ନେଗୋସିଏସନ୍ ପାରାମିଟର୍।
- `StartupParamBuilder`: `name\0value` ପାରାମିଟର୍ ଯୁଗଳ ଗଠନ କରେ; `StartupParam` ଏହାର ବାଇଟ୍ ଇଟେରେଟର୍ ବୋରୋ ନେଇଥାଏ।
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`।
- `AuthKind`: ସାଧାରଣ `p` ଟ୍ୟାଗ୍‌କୁ ପ୍ଲେଇନ୍-ଟେକ୍ସଟ୍/MD5 ପାସୱାର୍ଡ କିମ୍ବା SASL ରେସ୍ପନ୍ସ ଭାବରେ ପାର୍ସ୍ କରିବାର ଚୟନ କରେ।

### ବ୍ୟାକଏଣ୍ଡ

- `BeMessage`: ସମସ୍ତ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`।
- `ErrorResponse`: ସମ୍ପୂର୍ଣ୍ଣ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ଫିଲ୍ଡ।
- `SqlState`: ପାଞ୍ଚ-ବାଇଟ୍ SQLSTATE, ସାଧାରଣତଃ ବ୍ୟବହୃତ ଅବସ୍ଥାଗୁଡ଼ିକ ସମ୍ବନ୍ଧୀୟ କନଷ୍ଟାଣ୍ଟ୍ ଭାବରେ ପ୍ରଦାନ କରାଯାଏ; ଏଥିରେ ଟ୍ରାଞ୍ଜାକ୍ସନ୍ ଟାଇମଆଉଟ୍ `25P04`, ଆଇଡଲ୍ ଟ୍ରାଞ୍ଜାକ୍ସନ୍ ଟାଇମଆଉଟ୍ `25P03`, ଲକ୍ ଅଲଗଲେବଲ୍ `55P03`, ଆଇଡଲ୍ ସେସନ୍ ଟାଇମଆଉଟ୍ `57P05`, ବିଫଳ ଟ୍ରାଞ୍ଜାକ୍ସନ୍ `25P02`, ଡେଡଲକ୍ `40P01` ଓ ସକ୍ରିୟ ଟ୍ରାଞ୍ଜାକ୍ସନ୍ ଭିତରେ ନିଷିଦ୍ଧ ଅପରେସନ୍ `25001` ଅଛି।
- `FieldDescription`: କଲମ୍ ନାମ, ଟେବୁଲ୍ OID, ଆଟ୍ରିବ୍ୟୁଟ୍ ନମ୍ବର, ଟାଇପ୍ OID, ଓସ୍ତ୍ର, ଟାଇପ୍ ମଡିଫାୟର୍ ଓ ଫର୍ମାଟ୍; `new_array` ଏକ-ମାତ୍ରିକ ଆରେ କଲମ୍ ସୃଷ୍ଟି କରେ, ଉପାଦାନ ଟାଇପ୍‌ରେ ଆରେ OID ନଥିଲେ `None` ଫେରାଏ।

### ଏନକୋଡିଂ ଓ ସୀମା

- `WireBuf`: ଏନକୋଡିଂ ଟାର୍ଗେଟ୍ ଇଣ୍ଟରଫେସ୍, `Vec<u8>` ହେଉଛି ଡିଫଲ୍ଟ ଆଇମ୍ପଲିମେଣ୍ଟେସନ୍; ନେଟୱର୍କ ଲେୟାର ପୁଲଡ୍ ସେଣ୍ଡ ବ୍ଲକ୍ ପାଇଁ ଏହାକୁ ଆଇମ୍ପଲିମେଣ୍ଟ କରିପାରେ, ଯାହାଦ୍ୱାରା ସିଧାସଳଖ ମେସେଜ୍‌କୁ ସେଣ୍ଡ ବ୍ଲକ୍‌ରେ ଲେଖାଯାଇପାରେ।
- `MAX_FRAME_LEN`: ଡିଫଲ୍ଟ ଏକ-ଫ୍ରେମ୍ ସର୍ବାଧିକ 64 MiB; ଘୋଷିତ ଲେଞ୍ଗ୍ଥ ସୀମା ଅତିକ୍ରମ କଲେ ପ୍ରତ୍ୟାଖ୍ୟାନ କରାଯାଏ।
- `MAX_UNAUTH_FRAME_LEN`: ପ୍ରମାଣିକରଣ ସମ୍ପୂର୍ଣ୍ଣ ହେବା ପୂର୍ବରୁ ଏକ-ଫ୍ରେମ୍ ସର୍ବାଧିକ 16 KiB, ଅପ୍ରମାଣିତ ସଂଯୋଗ ଦ୍ୱାରା ବଫର୍ ଆମ୍ପ୍ଲିଫିକେସନ୍କୁ ରୋକିବା ପାଇଁ।
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ପାରାମିଟର୍, ରେଜଲ୍ଟ କଲମ୍ ଓ ଆରେ ଉପାଦାନ ଗଣନାର ସର୍ବାଧିକ ସୀମା।
- `MAX_SASL_METHOD`: ଏକ ପ୍ରମାଣିକରଣ ରିକୱେଷ୍ଟରେ ଘୋଷଣା କରାଯାଇପାରୁଥିବା SASL ମେକାନିଜମ୍ ସଂଖ୍ୟାର ସର୍ବାଧିକ ସୀମା।
- `MAX_STARTUP_PACKET_LEN`：ଷ୍ଟାର୍ଟଅପ୍ ପ୍ୟାକେଟ୍‌ର ସର୍ବାଧିକ ଆକାର, PostgreSQLର 10000 ବାଇଟ୍ ସହ ସମାନ।

### ପ୍ରକାର OID ଓ Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`：ସ୍କେଲାର OID ଓ ଆରେ OIDର ଏକୀକୃତ ମ୍ୟାପିଂ, `anydb_pg_err::OidMap` ଓ `SqlType`କୁ ସିଧାସଳଖ ପୁନଃବ୍ୟବହାର କରାଯାଏ, ପୁନରାବୃତ୍ତ ଆରେ OID ତାଲିକା ରଖାଯାଏ ନାହିଁ; `typlen` ସ୍ଥିର-ଆକାର ପ୍ରକାରକୁ ଆବରଣ କରେ, `cstring` ପାଇଁ `-2`, `vector` ପାଇଁ ପରିବର୍ତ୍ତନଶୀଳ ଆକାର।
- `DynamicOidMap`：କପି ଫ୍ଲୋର `Type ('Y')` ଆଧାରରେ ପ୍ରକାଶକ-ପକ୍ଷର ଡାଇନାମିକ OID ଶିଖେ, OID କିମ୍ବା ପ୍ରକାର ନାମ ଅନୁସାରେ `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128` ଓ `vector`କୁ ଦ୍ୱିମୁଖୀ ଭାବେ ଖୋଜେ।
- `encode_datum_text`、`encode_datum_binary`：ପୂର୍ଣ୍ଣାଙ୍କ ପାଇଁ `itoa`, ଫ୍ଲୋଟିଂ ପଏଣ୍ଟ ପାଇଁ `zmij` ବ୍ୟବହାର କରି ସିଧାସଳଖ ଆଉଟ୍‌ପୁଟ୍ ବଫର୍‌ରେ ଲେଖେ।
- `encode_datum_typed`：କଲମ୍ ପ୍ରକାର ଅନୁସାରେ `inet` ଓ `cidr`ର ଟେକ୍ସଟ୍ ପ୍ରିଫିକ୍ସ ଏବଂ ବାଇନାରି `is_cidr` ଫ୍ଲାଗ୍‌କୁ ପୃଥକ କରେ; `timestamptz` ଟେକ୍ସଟ୍‌ରେ `+00` ଅଫସେଟ୍ ଯୋଡ଼େ।
- `DecodeBuf`：ଟେକ୍ସଟ୍ ଓ ବାଇନାରି ଡିକୋଡିଂ; ଟେକ୍ସଟ୍ ଓ ବାଇଟ୍‌ଷ୍ଟ୍ରିଙ୍ଗ୍ ଇନ୍‌ପୁଟ୍‌କୁ ଋଣ ନେଇ ବ୍ୟବହାର କରେ, `numeric`、ଏସ୍କେପ୍ କରାଯାଇଥିବା `bytea`、`vector` ଓ ବାଇନାରି `varbit` ପାଇଁ ଆଭ୍ୟନ୍ତରୀଣ ବଫର୍‌କୁ ଋଣ ନେଇ ବ୍ୟବହାର କରେ।
- `bool`、ସମସ୍ତ ପୂର୍ଣ୍ଣାଙ୍କ ପ୍ରସ୍ଥ、`float4`/`float8`、`text`、`bytea`、`uuid`、`timestamp`、`timestamptz`、`date`、`time`、`timetz`、`interval`、`vector`、`jsonb`、`pg_lsn`、`bit`/`varbit`、`inet`/`cidr` ଓ `numeric`କୁ ଆବରଣ କରେ।
- `pg_lsn`କୁ `Uint8` ଭାବେ ଡିକୋଡ୍ କରାଯାଏ, `varbit` ଟେକ୍ସଟ୍‌କୁ `Text` ଭାବେ ଡିକୋଡ୍ କରାଯାଏ; `Datum`ରେ ଏହି ଦୁଇଟିର ସ୍ୱତନ୍ତ୍ର ଭେଦ ନାହିଁ।
- `timestamp`ର `infinity` ଏବଂ ବହୁ-ଆୟାମୀୟ ଆରେ `Datum` ପ୍ରକାଶ ପରିସରରେ ନାହିଁ; `Unsupported` ତ୍ରୁଟି ଫେରାଯାଏ।
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`：ଏକ-ଆୟାମୀୟ ଆରେର ଟେକ୍ସଟ୍ ଓ ବାଇନାରି ଫର୍ମାଟ୍; ପ୍ରତ୍ୟେକ ଉପାଦାନକୁ ଘୋଷଣା କରାଯାଇଥିବା ପ୍ରକାର ଅନୁସାରେ ଏନ୍‌କୋଡ୍ କରାଯାଏ।
- `encode_record_binary`、`decode_record_binary`：ଅନାମିତ କମ୍ପୋଜିଟ୍ `record`（OID 2249）ର ବାଇନାରି ଫିଲ୍ଡ ଅନୁକ୍ରମ; ଫିଲ୍ଡ ପେଲୋଡ୍‌କୁ ସେମାନଙ୍କ ନିଜ ପ୍ରକାର ଅନୁସାରେ ଯଥାବସ୍ଥାରେ ରଖାଯାଏ ଏବଂ `text[]` ଭଳି ଆରେକୁ ନେଷ୍ଟ କରାଯାଇପାରେ।
- `encode_record_array_binary`、`decode_record_array_binary`：`_record` ଆରେ（OID 2287）ର ବାଇନାରି ଇନ୍-ଆଉଟ୍; ଆରେ ହେଡ୍ ଓ ପ୍ରତ୍ୟେକ ଉପାଦାନର ଦୈର୍ଘ୍ୟକୁ ସ୍ଥିର-ଆକାର ଢାଞ୍ଚା ଦ୍ୱାରା ଏକକ ଭାବେ ବିଶ୍ଳେଷଣ କରାଯାଏ।
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`：`zerocopy` ସ୍ଥିର-ଆକାର ଢାଞ୍ଚା; ବଡ଼-ଅନ୍ତ `I32`/`U32` ବ୍ୟବହାର କରେ, ଆରେ ଓ କମ୍ପୋଜିଟ୍ ରେକର୍ଡର ପ୍ରିଫିକ୍ସକୁ ଆଉ ହାତରେ ବାଇଟ୍ ଅଫସେଟ୍ ଅନୁସାରେ ସ୍ଲାଇସ୍ କରାଯାଏ ନାହିଁ।
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`：`record`、`_record` ଓ `unknown`ର ମାନକ OID ସ୍ଥିରାଙ୍କ; `unknown` ପାରାମିଟର୍‌କୁ ଟେକ୍ସଟ୍ ଓ ବାଇନାରି ଫର୍ମାଟ୍ ଉଭୟରେ ଟେକ୍ସଟ୍ ଭାବେ ବାଇଣ୍ଡ କରାଯାଏ।

### SCRAM ଓ MD5

- `ServerSecret`：ବିଶ୍ଳେଷଣ, ଗଣନା ଓ ନିର୍ଗତ କରେ `SCRAM-SHA-256$<ପୁନରାବୃତ୍ତି ସଂଖ୍ୟା>:<ଲବଣ>$<StoredKey>:<ServerKey>`।
- କ୍ଲାଏଣ୍ଟ ଓ ସର୍ଭର PBKDF2 ପୂର୍ବରୁ ପାସୱାର୍ଡରେ SASLprep (RFC 4013) ପ୍ରୟୋଗ କରନ୍ତି; ସ୍ୱାଭାବୀକରଣ ଅସମ୍ଭବ ହେଲେ ମୂଳ ବାଇଟ୍‌କୁ ପ୍ରତିସ୍ଥାପନ କରାଯାଏ, PostgreSQL ସହ ସମାନ।
- `ServerExchange`：ସର୍ଭର ତିନି-ପଦକ୍ଷେପ ହ୍ୟାଣ୍ଡସ୍‌ହେକ୍; `client_first` ରୁ `server-first-message` ଫେରାଯାଏ, `client_final` ପ୍ରମାଣିକରଣ ଯାଞ୍ଚ କରି `server-final-message` ଫେରାଏ।
- `ClientExchange`：କ୍ଲାଏଣ୍ଟ ହ୍ୟାଣ୍ଡସ୍‌ହେକ୍; `first`, `final_message`, `verify_server_final`।
- `md5_password`：PostgreSQLର ପୁରୁଣା ଶୈଳୀର `md5(md5(password || user) || salt)` ପ୍ରତିକ୍ରିୟା ଉତ୍ପାଦନ କରେ।

### ଲୋଗିକାତ୍ମକ ପ୍ରତିଲିପି

- `ReplMsg`：`CopyBoth` ଧାରାରେ `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ଓ `HotStandbyFeedback` (`'h'`); ଏନ୍କୋଡିଂ ସମୟରେ ବାହ୍ୟ `CopyData` ଚିହ୍ନ ନଥାଏ, `parse` ମଧ୍ୟ ସମାନ ଭାବେ ଏହାର ପେଲୋଡ୍ ଗ୍ରହଣ କରେ।
- `PgOutputMsg`：`Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ଏହାସହ v2 ଧାରାବାହିକ ଟ୍ରାଞ୍ଜାକ୍ସନ୍, v3 `BeginPrepare ('b')`/ଦ୍ୱି-ପର୍ଯ୍ୟାୟ ଓ v4 ବିସ୍ତାରିତ `StreamAbort`; `Prepare` ଓ `StreamPrepare`ର ଲେଆଉଟ୍ ସମାନ, ଉଭୟ `flag` ରୁ ଆରମ୍ଭ ହୁଏ। v2ରୁ ଧାରାବାହିକ ଟ୍ରାଞ୍ଜାକ୍ସନ୍ `Message`/`Type`/`Relation` ଚିହ୍ନ ବାଇଟ୍ ପରେ ତୁରନ୍ତ `xid` ଥାଏ, ଏବଂ `parse_in_stream` ପ୍ରଦାନ କରାଯାଏ।
- `PgOutputVersion`：`V1` ରୁ `V4`; `StreamAbort` v2/v3ରେ କେବଳ `xid` ଓ `subxid` ରଖେ, v4ରେ `abort_lsn` ଓ `abort_time` ଯୋଡ଼ାଯାଏ, ଏନ୍କୋଡିଂ-ଡିକୋଡିଂ ସଂସ୍କରଣ ଅନୁସାରେ ଲେଆଉଟ୍ ଚୟନ କରେ।
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` ଚାରୁ ପ୍ରକାରର କଲମ୍ ମୂଲ୍ୟ ଜିରୋ-କପି ଭାବରେ ଫ୍ରେମ୍ ବାଇଟ୍ ବ୍ୟବହାର କରେ।
- `PgLsn`: `X/YYYYYYYY` ହେକ୍ସାଡେସିମାଲ୍ ପ୍ରଦର୍ଶନ ଓ ବିଶ୍ଳେଷଣ; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` 2000-01-01 ଯୁଗ ଅଫସେଟ୍ ଦର୍ଶାଏ।

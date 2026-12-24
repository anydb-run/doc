# anydb_pg_proto

ଶୁଦ୍ଧ Rustରେ ତିଆରି PostgreSQL v3 ୱାୟର ପ୍ରୋଟୋକଲ୍ ଏନ୍‌କୋଡିଂ/ଡିକୋଡିଂ: ଫ୍ରଣ୍ଟଏଣ୍ଡ ଓ ବ୍ୟାକଏଣ୍ଡ ସନ୍ଦେଶ, ଦ୍ୱି-ମୁଖୀ SCRAM-SHA-256 ହ୍ୟାଣ୍ଡସେକ୍, `anydb_base::Datum` ସହ ପାରସ୍ପରିକ କାର୍ଯ୍ୟକ୍ଷମତା ଥିବା ଟେକ୍ସଟ୍ ଓ ବାଇନାରି ଫର୍ମାଟ୍, ଏବଂ ଲଜିକାଲ୍ ରେପ୍ଲିକେସନ୍ ପାଇଁ `CopyBoth` ଓ `pgoutput` v1–v4 ଏନ୍‌କୋଡିଂ/ଡିକୋଡିଂକୁ ସମର୍ଥନ କରେ।

ଏସିଙ୍କ୍ରୋନସ୍ ରନ୍‌ଟାଇମ୍ ନିର୍ଭରତା ନାହିଁ, socketର ମାଲିକାନା ଧାରଣ କରେ ନାହିଁ। ସନ୍ଦେଶ ଗ୍ରହଣ କରାଯାଇଥିବା ବାଇଟ୍‌କୁ ସିଧାସଳଖ ଋଣ ନିଏ; ଏନ୍‌କୋଡିଂ କଲର୍‌ ଦ୍ୱାରା କାର୍ଯ୍ୟାନ୍ୱିତ `WireBuf`ରେ ଲେଖାଯାଏ, ନେଟୱର୍କ ସ୍ତର ଏହାକୁ ସିଧାସଳଖ ପୁଲ୍‌କରାଯାଇଥିବା ସେଣ୍ଡ ବଫର୍‌ରେ ଲେଖିପାରେ ଏବଂ ସେହି ସ୍ଥାନରେ ଚାରି-ବାଇଟ୍ ଲମ୍ବ ଫିଲ୍ଡ ପୁନର୍ଲେଖନ କରିପାରେ। ଫ୍ରେମିଂ ଓ ସଂଯୋଜନ ନେଟୱର୍କ ସ୍ତର ଦ୍ୱାରା ପରିଚାଳିତ; ଏହି crate କେବଳ ପ୍ରତ୍ୟେକ ଫ୍ରେମ୍‌ର ବାଇଟ୍ ସଂଖ୍ୟା ଓ ପାରାମିଟର୍ ସଂଖ୍ୟା ଯାଞ୍ଚ କରେ।

ଏକ୍ସଟେନ୍ଡେଡ୍ କ୍ୱେରି ପାଇଁ, `Parse`ର ପାରାମିଟର୍ OID, `Bind`ର ପାରାମିଟର୍ ମୂଲ୍ୟ ଓ ଫର୍ମାଟ୍ କୋଡ୍‌କୁ ସାଧାରଣ ଆକାର ସୀମା ମଧ୍ୟରେ ଇନ୍‌ଲାଇନ୍ ଭାବେ ସଂରକ୍ଷଣ କରାଯାଏ (8ଟି ପାରାମିଟର୍, 2ଟି ଫର୍ମାଟ୍ କୋଡ୍); ପ୍ରତ୍ୟେକ ସନ୍ଦେଶ ପାଇଁ ଏହି ତାଲିକାଗୁଡ଼ିକୁ ହିପ୍‌ରେ ଆବଣ୍ଟନ କରାଯାଏ ନାହିଁ। ଇନ୍‌ଲାଇନ୍ କ୍ଷମତା ଅତିକ୍ରମ ହେଲେ ହିଁ ହିପ୍ ଆବଣ୍ଟନ ଘଟେ।

ଷ୍ଟାର୍ଟଅପ୍ ପର୍ଯ୍ୟାୟରେ v3.0ରୁ v3.2 ପର୍ଯ୍ୟନ୍ତ ସମର୍ଥନ ରହିଛି: `CancelRequest` ଓ `BackendKeyData`ର କୀ ଲମ୍ବ ଅନଲାଇନ୍ ଲମ୍ବରୁ ବିଶ୍ଳେଷଣ କରାଯାଏ, v3.2ରେ 4ରୁ 256 ବାଇଟ୍ ପର୍ଯ୍ୟନ୍ତ କୀ ରଖାଯାଇପାରେ। `PG19_PARAMETER_STATUS`ରେ PG 19 ଷ୍ଟାର୍ଟଅପ୍ ସମ୍ପୂର୍ଣ୍ଣ ହେବା ପରେ ସର୍ଭର୍‌କୁ ରିପୋର୍ଟ କରିବାକୁ ଥିବା ମାନକ ପାରାମିଟର୍‌ଗୁଡ଼ିକ ତାଲିକାଭୁକ୍ତ।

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
  // ଷ୍ଟାର୍ଟଅପ୍ ପାରାମିଟର୍‌ଗୁଡ଼ିକ builderରୁ ଋଣ ନିଏ; ଏନ୍‌କୋଡିଂ ସମ୍ପୂର୍ଣ୍ଣ ହେବା ପୂର୍ବରୁ ସେଗୁଡ଼ିକୁ ଜୀବିତ ରଖିବା ଆବଶ୍ୟକ
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ଓ Sync ପରସ୍ପର ପାଖାପାଖି ଦୁଇଟି ସନ୍ଦେଶ; ପାର୍ସର୍ ସେଗୁଡ଼ିକୁ ସମାନ ବାଇଟ୍ ସ୍ଲାଇସ୍‌ରୁ କ୍ରମାନୁସାରେ ନିଷ୍କାସନ କରେ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ଏକ୍ସଟେନ୍ଡେଡ୍ ପୂର୍ଣ୍ଣାଙ୍କଗୁଡ଼ିକ ସ୍ଥିର OID ଓ ବିଗ୍-ଏଣ୍ଡିଆନ୍ ବାଇନାରି ଫର୍ମାଟ୍ ବ୍ୟବହାର କରେ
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

ଡିକୋଡିଂ ଫଳାଫଳ ଇନ୍‌ପୁଟ୍ ବାଇଟ୍‌ରୁ ଋଣ ନିଏ, ତେଣୁ ପରବର୍ତ୍ତୀ ପାର୍ସିଂ ପୂର୍ବରୁ ପୂର୍ବ ସନ୍ଦେଶଟିକୁ ଛାଡ଼ିଦେବା ଆବଶ୍ୟକ।

### ପ୍ରମାଣୀକରଣ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ଉତ୍ପାଦନ ପରିବେଶରେ ଭେରିଫାୟର୍ pg_authidରୁ ଆସେ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ସ୍ଥିତ nonce ପୁନରୁତ୍ପାଦନୀୟତା ସୁନିଶ୍ଚିତ କରେ; ସର୍ଭର୍ ServerExchange::randomକୁ ସ୍ୱିଚ୍ କରିପାରେ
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

## API

### ଷ୍ଟାର୍ଟଅପ୍ ଏବଂ ଫ୍ରଣ୍ଟ-ଏଣ୍ଡ୍

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`ର `secret` ଏକ ଋଣ-ନିଆ ସ୍ଲାଇସ୍, ଯାହାର ଲମ୍ବ ସୀମା 4ରୁ 256 ବାଇଟ୍। ଷ୍ଟାର୍ଟଅପ୍ ପାରାମିଟର୍‌ଗୁଡ଼ିକ `user`, `database`, `options` ଓ `application_name` ଆକ୍ସେସର୍ ପ୍ରଦାନ କରେ।
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: ପ୍ରୋଟୋକଲ୍ ସଂସ୍କରଣ ସଂଖ୍ୟା; `SslRequest { direct }` ସିଧାସଳଖ TLS ସଂଯୋଗକୁ ସୂଚାଏ, ଯାହାର ପ୍ରଥମ ବାଇଟ୍ ହେଉଛି TLS ClientHello।
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 ଷ୍ଟାର୍ଟଅପ୍ କ୍ରମାଗତ ପ୍ରାମାଣିକ।
- `StartupParamBuilder`: `name\0value` ପାରାମିଟର୍ ଯୁଗଳଗୁଡ଼ିକୁ ସଂଯୋଜନ କରେ; `StartupParam` ଏହାର ବାଇଟ୍ ଇଟରେଟର୍‌କୁ ଋଣ ନିଏ।
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`।
- `AuthKind`: ସାଧାରଣ `p` ଟ୍ୟାଗ୍‌କୁ ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍/MD5 ପାସୱାର୍ଡ କିମ୍ବା SASL ପ୍ରତିକ୍ରିୟା ଭାବେ ପାର୍ସ କରାଯିବ କି ନାହିଁ ତାହା ନିର୍ଦ୍ଧାରଣ କରେ।

### ବ୍ୟାକ୍-ଏଣ୍ଡ୍

- `BeMessage`: ସମସ୍ତ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`କୁ ଅନ୍ତର୍ଭୁକ୍ତ କରେ।
- `ErrorResponse`: ସମ୍ପୂର୍ଣ୍ଣ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ଫିଲ୍ଡ।
- `SqlState`: ପାଞ୍ଚ-ବାଇଟ୍ SQLSTATE; ସାଧାରଣ ପରିସ୍ଥିତିଗୁଡ଼ିକ ସଂପୃକ୍ତ ସ୍ଥିରାଙ୍କ ରୂପେ ଉପଲବ୍ଧ; ଏଥିରେ ଟ୍ରାନ୍ସାକ୍ସନ୍ ଟାଇମ୍‌ଆଉଟ୍ `25P04`, ଇନ୍‌ଆକ୍ଟିଭ୍ ଟ୍ରାନ୍ସାକ୍ସନ୍ ଟାଇମ୍‌ଆଉଟ୍ `25P03`, ଲକ୍ ଅନୁପଲବ୍ଧ `55P03`, ଇନ୍‌ଆକ୍ଟିଭ୍ ସେସନ୍ ଟାଇମ୍‌ଆଉଟ୍ `57P05`, ଟ୍ରାନ୍ସାକ୍ସନ୍ ବିଫଳତା `25P02`, ଡେଡ୍‌ଲକ୍ `40P01`, ଏବଂ ସକ୍ରିୟ ଟ୍ରାନ୍ସାକ୍ସନ୍‌ରେ ନିଷିଦ୍ଧ କାର୍ଯ୍ୟ `25001` ଅନ୍ତର୍ଭୁକ୍ତ।
- `FieldDescription`: କଲମ୍ ନାମ, ଟେବୁଲ୍ OID, ଆଟ୍ରିବ୍ୟୁଟ୍ ନମ୍ବର, ଟାଇପ୍ OID, ଓସ୍ତ, ଟାଇପ୍ ମଡିଫାୟର୍ ଓ ଫର୍ମାଟ୍; `new_array` ଏକ-ମାତ୍ରିକ ଆରେ କଲମ୍ ସୃଷ୍ଟି କରେ, ଯେତେବେଳେ ଏଲିମେଣ୍ଟ ଟାଇପ୍‌ର ଆରେ OID ନାହିଁ ତେବେ `None` ଫେରାଏ।

### ଏନ୍‌କୋଡିଂ ଏବଂ ସୀମା

- `WireBuf`: ଏନ୍‌କୋଡିଂ ଲକ୍ଷ୍ୟ ଇଣ୍ଟରଫେସ୍; `Vec<u8>` ହେଉଛି ଡିଫଲ୍ଟ କାର୍ଯ୍ୟାନ୍ୱୟନ; ନେଟୱର୍କ ସ୍ତର ପୁଲ୍‌କରାଯାଇଥିବା ସେଣ୍ଡ ବଫର୍ ପାଇଁ ଏହି ଇଣ୍ଟରଫେସ୍‌କୁ କାର୍ଯ୍ୟାନ୍ୱିତ କରି ସନ୍ଦେଶଗୁଡ଼ିକୁ ସିଧାସଳଖ ବଫର୍‌ରେ ଲେଖିପାରେ।
- `MAX_FRAME_LEN`: ପ୍ରତ୍ୟେକ ଫ୍ରେମ୍‌ର ଡିଫଲ୍ଟ ସର୍ବାଧିକ ସୀମା 64 MiB; ଏହି ସୀମା ଅତିକ୍ରମ କରୁଥିବା ଘୋଷିତ ଲମ୍ବ ପ୍ରତ୍ୟାଖ୍ୟାନ କରାଯିବ।
- `MAX_UNAUTH_FRAME_LEN`: ପ୍ରମାଣୀକରଣ ସମ୍ପୂର୍ଣ୍ଣ ହେବା ପୂର୍ବରୁ ପ୍ରତ୍ୟେକ ଫ୍ରେମ୍‌ର ସର୍ବାଧିକ ସୀମା 16 KiB, ଯାହା ଅପ୍ରମାଣୀକୃତ ସଂଯୋଗ ଦ୍ୱାରା ବଫର୍ ବ୍ୟବହାର ବୃଦ୍ଧିକୁ ରୋକେ।
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ପାରାମିଟର୍ ସଂଖ୍ୟା, ଫଳାଫଳ କଲମ୍ ସଂଖ୍ୟା ଓ ଆରେ ଏଲିମେଣ୍ଟ ସଂଖ୍ୟାର ସର୍ବାଧିକ ସୀମା।
- `MAX_SASL_METHOD`: ଏକ ପ୍ରମାଣୀକରଣ ଅନୁରୋଧରେ ଘୋଷଣା କରାଯାଇପାରୁଥିବା SASL ମେକାନିଜମ୍‌ର ସର୍ବାଧିକ ସଂଖ୍ୟା।
- `MAX_STARTUP_PACKET_LEN`: ଷ୍ଟାର୍ଟଅପ୍ ପ୍ୟାକେଟ୍‌ର ସର୍ବାଧିକ ଆକାର, ଯାହା PostgreSQLର 10000 ବାଇଟ୍ ସହ ସମାନ।

### ଟାଇପ୍ OID ଏବଂ Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ସ୍କାଲାର୍ ଓ ଆରେ OID ମଧ୍ୟରେ ଏକକ ମ୍ୟାପିଂ; `anydb_pg_err::OidMap` ଓ `SqlType`କୁ ସିଧାସଳଖ ପୁନଃବ୍ୟବହାର କରେ, ଯାହାଦ୍ୱାରା ପୁନରାବୃତ୍ତ ଆରେ OID ତାଲିକା ରକ୍ଷଣାବେକ୍ଷଣ ଆବଶ୍ୟକ ନଥାଏ; `typlen` ସ୍ଥିର-ଲମ୍ବ ଟାଇପ୍‌କୁ ଓଭରରାଇଟ୍ କରେ, `cstring`ର ମୂଲ୍ୟ `-2` ଏବଂ `vector` ପରିବର୍ତ୍ତନଶୀଳ-ଲମ୍ବ।
- `DynamicOidMap`: କପି ଷ୍ଟ୍ରିମ୍‌ରେ ଥିବା `Type ('Y')` ଆଧାରରେ ପ୍ରକାଶକଠାରୁ ଡାଇନାମିକ OID ଶିଖିତ ହୁଏ; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ଏବଂ `vector` ପାଇଁ OID କିମ୍ବା ଟାଇପ୍ ନାମ ଅନୁସାରେ ଦ୍ୱିମୁଖୀ ଖୋଜାକୁ ସମର୍ଥନ କରେ।
- `encode_datum_text`, `encode_datum_binary`: ପୂର୍ଣ୍ଣାଙ୍କଗୁଡ଼ିକୁ `itoa` ମାଧ୍ୟମରେ ଏବଂ ଫ୍ଲୋଟିଂ-ପଏଣ୍ଟଗୁଡ଼ିକୁ `zmij` ମାଧ୍ୟମରେ ସିଧାସଳଖ ଆଉଟପୁଟ୍ ବଫର୍‌ରେ ଲେଖାଯାଏ।
- `encode_datum_typed`: କଲମ୍ ଟାଇପ୍ ଅନୁସାରେ `inet` ଏବଂ `cidr`ର ଟେକ୍ସଟ୍ ପ୍ରିଫିକ୍ସ ଓ ବାଇନାରି `is_cidr` ଫ୍ଲାଗ୍‌କୁ ପୃଥକ କରେ; `timestamptz` ଟେକ୍ସଟ୍‌ରେ `+00` ଅଫସେଟ୍ ଯୋଡ଼େ।
- `DecodeBuf`: ଟେକ୍ସଟ୍ ଓ ବାଇନାରି ଡିକୋଡିଂ; ଟେକ୍ସଟ୍ ଏବଂ ବାଇଟ୍‌ଷ୍ଟ୍ରିଙ୍ଗ୍ ଇନପୁଟ୍‌ରୁ ଋଣ ନିଆଯାଏ, ଯେତେବେଳେ `numeric`, ଏସ୍କେପ୍ କରାଯାଇଥିବା `bytea`, `vector` ଏବଂ ବାଇନାରି `varbit` ଆଭ୍ୟନ୍ତରୀଣ ବଫର୍‌ରୁ ଋଣ ନିଆଯାଏ।
- `bool`, ସମସ୍ତ ପୂର୍ଣ୍ଣାଙ୍କ ପ୍ରସ୍ଥ, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ଏବଂ `numeric`କୁ ଅନ୍ତର୍ଭୁକ୍ତ କରେ।
- `pg_lsn`କୁ `Uint8`ରେ ଡିକୋଡ୍ କରାଯାଏ ଏବଂ `varbit` ଟେକ୍ସଟ୍‌କୁ `Text`ରେ ଡିକୋଡ୍ କରାଯାଏ; `Datum`ରେ ଏହି ଦୁଇଟିର କୌଣସି ସ୍ୱତନ୍ତ୍ର ଭ୍ୟାରିଆଣ୍ଟ ନାହିଁ।
- `timestamp`ର `infinity` ଏବଂ ବହୁ-ଆୟାମୀ ଆରେ `Datum`ର ଅଭିବ୍ୟକ୍ତି ସୀମା ବାହାରେ; ଏହା `Unsupported` ତ୍ରୁଟି ଫେରାଇବ।
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ଏକ-ଆୟାମୀ ଆରେର ଟେକ୍ସଟ୍ ଓ ବାଇନାରି ଫର୍ମାଟ୍; ପ୍ରତ୍ୟେକ ଉପାଦାନକୁ ତାହାର ଘୋଷଣା କରାଯାଇଥିବା ଟାଇପ୍ ଅନୁସାରେ ଏକାକୀ ଏନ୍କୋଡ୍ କରାଯାଏ।
- `encode_record_binary`, `decode_record_binary`: ଅନାମିତ କମ୍ପୋଜିଟ୍ ଟାଇପ୍ `record` (OID 2249)ର ବାଇନାରି ଫିଲ୍ଡ କ୍ରମ; ପ୍ରତ୍ୟେକ ଫିଲ୍ଡର ପେଲୋଡ୍ ତାହାର ଟାଇପ୍ ଅନୁସାରେ ଯଥାବସ୍ଥାରେ ରହେ, ଏବଂ `text[]` ଭଳି ଆରେ ନେଷ୍ଟ୍ କରାଯାଇପାରେ।
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` ଆରେ (OID 2287)ର ବାଇନାରି ଇନ୍-ଆଉଟ୍; ଆରେ ହେଡ୍ ଏବଂ ପ୍ରତ୍ୟେକ ଉପାଦାନର ଦୈର୍ଘ୍ୟକୁ ସ୍ଥିର-ଆକାରର ସ୍ଟ୍ରକ୍ଚର୍ ମାଧ୍ୟମରେ ଏକକ ଭାବେ ବିଶ୍ଳେଷଣ କରାଯାଏ।
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: ବଡ଼-ଅନ୍ତ `I32`/`U32` ବ୍ୟବହାର କରୁଥିବା `zerocopy` ସ୍ଥିର-ଆକାରର ସ୍ଟ୍ରକ୍ଚର୍; ଆରେ ଓ କମ୍ପୋଜିଟ୍ ରେକର୍ଡର ପ୍ରିଫିକ୍ସକୁ ଆଉ ବାଇଟ୍ ଅଫସେଟ୍ ଦ୍ୱାରା ହାତରେ ସ୍ଲାଇସ୍ କରାଯାଏ ନାହିଁ।
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` ଏବଂ `unknown`ର ମାନକ OID କନ୍‌ସ୍ଟାଣ୍ଟ୍; `unknown` ପାରାମିଟର୍ ଟେକ୍ସଟ୍ ଓ ବାଇନାରି ଫର୍ମାଟ୍—ଉଭୟରେ ଟେକ୍ସଟ୍‌ରେ ବାଇଣ୍ଡ ହୁଏ।

### SCRAM ଏବଂ MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`କୁ ପାର୍ସ, ଜେନେରେଟ୍ ଓ ଆଉଟପୁଟ୍ କରେ।
- କ୍ଲାଏଣ୍ଟ୍ ଓ ସର୍ଭର୍ PBKDF2 କାର୍ଯ୍ୟାନ୍ୱୟନ ପୂର୍ବରୁ ପାସୱାର୍ଡରେ SASLprep (RFC 4013) ନର୍ମାଲାଇଜେସନ୍ ପ୍ରୟୋଗ କରନ୍ତି; ନର୍ମାଲାଇଜ୍ କରିହେଲେ ନାହିଁ, ମୂଳ ବାଇଟ୍‌କୁ ଫେରି ବ୍ୟବହାର କରାଯାଏ, ଯାହା PostgreSQLର ଆଚରଣ ସହ ସମାନ।
- `ServerExchange`: ତିନି-ପର୍ଯ୍ୟାୟର ସର୍ଭର୍ ହ୍ୟାଣ୍ଡଶେକ୍; `client_first` `server-first-message` ଫେରାଏ, ଏବଂ `client_final` ପ୍ରମାଣକୁ ଯାଞ୍ଚ କରି `server-final-message` ଫେରାଏ।
- `ClientExchange`: କ୍ଲାଏଣ୍ଟ୍ ହ୍ୟାଣ୍ଡଶେକ୍; `first`, `final_message`, `verify_server_final`।
- `md5_password`: ପୁରୁଣା PostgreSQLର `md5(md5(password || user) || salt)` ରେସ୍ପନ୍ସ୍ ଜେନେରେଟ୍ କରେ।

### ଲଘିକ ପ୍ରତିଧାରଣ

- `ReplMsg`: `CopyBoth` ଷ୍ଟ୍ରିମ୍‌ରେ `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ଏବଂ `HotStandbyFeedback` (`'h'`); ଏନ୍କୋଡିଂ ସମୟରେ ବାହ୍ୟ `CopyData` ଟ୍ୟାଗ୍ ବାଦ୍ ଦିଆଯାଏ, ଏବଂ `parse` ମଧ୍ୟ ଏହି ପେଲୋଡ୍‌କୁ ଗ୍ରହଣ କରେ।
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ଏବଂ v2 ଷ୍ଟ୍ରିମ୍‌ଡ୍ ଟ୍ରାଞ୍ଜାକ୍ସନ୍, v3ର `BeginPrepare ('b')`/ଦୁଇ-ପର୍ଯ୍ୟାୟ ସବ୍‌ମିଟ୍ ଏବଂ v4ରେ ଯୋଡ଼ାଯାଇଥିବା `StreamAbort`; `Prepare` ଓ `StreamPrepare` ସମାନ ଲେଆଉଟ୍ ସେୟାର୍ କରନ୍ତି ଏବଂ ଉଭୟ `flag`ରୁ ଆରମ୍ଭ ହୁଏ। v2ରୁ ଷ୍ଟ୍ରିମ୍‌ଡ୍ ଟ୍ରାଞ୍ଜାକ୍ସନ୍ `xid`କୁ `Message`/`Type`/`Relation` ଟ୍ୟାଗ୍ ବାଇଟ୍‌ଗୁଡ଼ିକ ପରେ ରଖେ ଏବଂ `parse_in_stream` ପ୍ରଦାନ କରେ।
- `PgOutputVersion`: `V1`ରୁ `V4`; v2/v3ରେ `StreamAbort` କେବଳ `xid` ଓ `subxid` ବହନ କରେ, v4ରେ `abort_lsn` ଏବଂ `abort_time` ଯୋଡ଼ାଯାଇଛି; ଏନ୍କୋଡିଂ ଓ ଡିକୋଡିଂ ସଂସ୍କରଣ ଅନୁସାରେ ଲେଆଉଟ୍‌କୁ କଠୋର ଭାବେ ଚୟନ କରେ।
- `TupleData`, `TupleValue`, `OldTuple`: ଚାରିଟି କଲମ୍-ମୂଲ୍ୟ ଟାଇପ୍ `'n'`, `'u'`, `'t'`, `'b'`ର ଫ୍ରେମ୍ ବାଇଟ୍‌କୁ ଶୂନ୍ୟ-କପି ଭାବେ ଋଣ ନିଏ।
- `PgLsn`: `X/YYYYYYYY`ର ହେକ୍ସାଡେସିମାଲ୍ ପ୍ରଦର୍ଶନ ଓ ପାର୍ସିଂ; `PG_EPOCH_UNIX_MICRO` ଏବଂ `PG_EPOCH_UNIX_DAY` 2000-01-01 ଯୁଗ ଆଧାରରେ ଅଫସେଟ୍ ପ୍ରଦାନ କରେ।

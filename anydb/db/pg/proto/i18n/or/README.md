# anydb_pg_proto

ପ୍ରାୟୋଜିକ୍ ରଷ୍ଟ କୋଡ଼େକ, PostgreSQL v3 ୱାଇର ପ୍ରୋଟୋକଲ୍ ପାଇଁ: ଫ୍ରଣ୍ଟ-ଏଣ୍ଡ୍ ଏବଂ ବ୍ୟାକ୍-ଏଣ୍ଡ୍ ବାର୍ତ୍ତା, ଦ୍ୱିଦିଗମୁଖୀ SCRAM-SHA-256 ହ୍ୟାଣ୍ଡସେକ, `anydb_base::Datum` ସହିତ ସମ୍ବନ୍ଧିତ ପାଠ୍ୟ ଏବଂ ବାଇନରୀ ଫରମାଟ୍, ଏବଂ ଲୋଜିକାଲ୍ ରିପ୍ଲିକେସନ ପାଇଁ `CopyBoth` ଏବଂ `pgoutput` v1–v4 କୋଡ଼େକ୍।

ଅସିଙ୍କ୍ରନ ରଣଟାଇମ୍ ନିର୍ଭରତା ନାହିଁ, ସୋକେଟ୍ ମାଲିକୀ ନାହିଁ। ବାର୍ତ୍ତାଗୁଡ଼ିକ ପ୍ରାପ୍ତ ବାଇଟ୍‌କୁ ସିଧାସଳଖ ଭାବରେ ବ୍ୟବହାର କରେ; ଏନକୋଡିଙ୍ଗ କଲର-ଅପଲିମେଣ୍ଟେଡ୍ `WireBuf` ରେ ଲେଖେ, ଯାହା ନେଟୱାର୍କ ସ୍ତର ପୁଲ୍ଡ ସେଣ୍ଡ ବାଫର୍‌ରେ ସିଧାସଳଖ ଲେଖିପାରେ ଏବଂ ଚାରୁ-ବାଇଟ୍ ଲମ୍ବକୁ ସ୍ଥାନାନ୍ତର କରିପାରେ। ଫ୍ରେମିଂ ଏବଂ କୋଆଲେସିଂ ନେଟୱାର୍କ ସ୍ତର ଦ୍ୱାରା ସମାଧାନ ହୁଏ; ଏହି କ୍ରେଟ୍ କେବଳ ପ୍ରତ୍ୟେକ ଫ୍ରେମ୍‌ର ବାଇଟ୍ ଗଣନା ଏବଂ ପାରାମିଟର ଗଣନା ପ୍ରମାଣୀକରଣ କରେ।

ପ୍ରସାରୀତ କ୍ୱେରି ପାଇଁ, `Parse` ପାରାମିଟର OIDs, `Bind` ପାରାମିଟର ମୂଲ୍ୟ, ଏବଂ ଫରମାଟ୍ କୋଡ୍‌ଗୁଡ଼ିକ ସାଧାରଣ ଆକାର (୮ ପାରାମିଟର, ୨ ଫରମାଟ୍ କୋଡ୍) ପର୍ଯ୍ୟନ୍ତ ଇଣଲାଇନ୍‌ରେ ସଂରକ୍ଷିତ ହୁଏ; ଏହି ତାଲିକା ପାଇଁ ପ୍ରତ୍ୟେକ ବାର୍ତ୍ତାରେ ହିଅପ୍ ଆଲୋକେସନ ହୁଏ ନାହିଁ। ହିଅପ୍ ଆଲୋକେସନ କେବଳ ଇଣଲାଇନ୍ କ୍ଷମତା ଅତିକ୍ରମ ହେଲେ ଆରମ୍ଭ ହୁଏ।

ସ୍ଟାର୍ଟଅପ୍ ପର୍ଯ୍ୟାୟ v3.0 ରୁ v3.2 ପର୍ଯ୍ୟନ୍ତ ସମର୍ଥିତ: `CancelRequest` ଏବଂ `BackendKeyData` ପାଇଁ କି ଲମ୍ବ on-wire ଲମ୍ବରୁ ପାର୍ସ କରାଯାଏ, ଏବଂ v3.2 ଚାରୁ ୨୫୬ ବାଇଟ୍ ଲମ୍ବର କି ବହନ କରିପାରେ। `PG19_PARAMETER_STATUS` ସାଧାରଣ ପାରାମିଟରଗୁଡ଼ିକୁ ସୂଚାଏ ଯାହା ସର୍ଭର PG 19 ସ୍ଟାର୍ଟଅପ୍ ପୂର୍ଣ୍ଣ ହେବା ପରେ ରିପୋର୍ଟ କରିବା ଉଚିତ।

## ବ୍ୟବହାର

### ବାର୍ତ୍ତା ଏବଂ ଫ୍ରେମ୍

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // ସ୍ଟାର୍ଟଅପ୍ ପାରାମିଟରଗୁଡ଼ିକ ବିଲ୍ଡରଠାରୁ ବୋରୋ କରିଥାଆନ୍ତି; ଏନ୍କୋଡ଼ିଂ ସମ୍ପୂର୍ଣ୍ଣ ହେବା ପର୍ଯ୍ୟନ୍ତ ସେଗୁଡ଼ିକ ଜୀବନ୍ତ ରହିବା ଆବଶ୍ୟକ
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ଏବଂ Sync ହେଉଛି ଦୁଇଟି କ୍ରମାଗତ ସଂକେତ; ପାର୍ସର ସେଗୁଡ଼ିକୁ କ୍ରମାନୁସାରେ ସମାନ ବାଇଟ୍ ସ୍ଲାଇସରୁ ନିସ୍କାସିତ କରେ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ପ୍ରସରିତ ପୂର୍ଣ୍ଣସଂଖ୍ୟାଗୁଡ଼ିକ ଏକ ନିର୍ଦ୍ଦିଷ୍ଟ OID ଏବଂ ବିଗ-ଏଣ୍ଡିଆନ୍ ବାଇନେରୀ ଫର୍ମାଟ୍ ବ୍ୟବହାର କରେ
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

ଡିକୋଡ୍‌ଡ୍ ଫଳାଫଳଗୁଡ଼ିକ ଇନପୁଟ ବାଇଟ୍‌ଗୁଡ଼ିକରୁ ବୋରୋ କରିଥାଆନ୍ତି, ତେଣୁ ପରବର୍ତ୍ତୀ ପାର୍ସ୍ କରିବା ପୂର୍ବରୁ ପୂର୍ବ ସନ୍ଦେଶକୁ ଡ୍ରପ୍ କରିବା ଚାହୀଁ।

### ପ୍ରମାଣୀକରଣ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ଉତ୍ପାଦନରେ, ଭରିଫାୟର pg_authid ରୁ ଆସେ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ଏକ ନିର୍ଦ୍ଦିଷ୍ଟ ନନ୍ସ ବସ୍ତୁଗୁଡ଼ିକୁ ପୁନରୁତ୍ପାଦନଯୋଗ୍ୟ ରଖେ; ସର୍ଭରଗୁଡ଼ିକ ServerExchange::random କୁ ସ୍ୱିଚ୍ କରିପାରିବେ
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

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` ରେ ଥିବା `secret` ଏକ ବୋରୋଡ୍ ସ୍ଲାଇସ୍ ଯାହାର ଦୈର୍ଘ୍ୟ ସୀମା 4 ରୁ 256 ବାଇଟ୍। ଷ୍ଟାର୍ଟଅପ୍ ପ୍ରାମାଣିକଗୁଡ଼ିକ `user`, `database`, `options`, ଏବଂ `application_name` ଅକ୍ସେସରର ପ୍ରଦାନ କରନ୍ତି।
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: ପ୍ରୋଟୋକଲ୍ ସଂସ୍କରଣ ନମ୍ବର; `SslRequest { direct }` ଏକ ସିଧାସଳ୍ଳ TLS ସଂଯୋଗକୁ ଚିହ୍ନଟ କରେ ଯେଉଁଠାରେ ପ୍ରଥମ ବାଇଟ୍ TLS ClientHello ଅଟେ।
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 ଷ୍ଟାର୍ଟଅପ୍ କ୍ରମାଗତ ପ୍ରାମାଣିକ।
- `StartupParamBuilder`: `name\0value` ପ୍ରାମାଣିକ ଯୁଗଳଗୁଡ଼ିକୁ ଯୋଗ କରେ; `StartupParam` ଏହାର ବାଇଟ୍ ଇଟେରେଟରକୁ ବୋରୋ କରେ।
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`।
- `AuthKind`: ଚୟନ କରେ ଯେ ସେୟାର୍ଡ `p` ମାର୍କରଟି ଏକ ସାଧାରଣ/MD5 ପାସୱାର୍ଡ କିମ୍ବା SASL ପ୍ରତିକ୍ରିୟା ଭାବେ ପାର୍ସ୍ ହେବ।

### ବ୍ୟାକ୍-ଏଣ୍ଡ୍

- `BeMessage`: ସମସ୍ତ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`।
- `ErrorResponse`: ସମ୍ପୂର୍ଣ୍ଣ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ଫିଲ୍ଡ।
- `SqlState`: ପାଞ୍ଚ-ବାଇଟ୍ SQLSTATE; ସାଧାରଣ ପରିସ୍ଥିତିଗୁଡ଼ିକ ସଂପୃକ୍ତ ସ୍ଥିରାଙ୍କ ଭାବରେ ଉପଲବ୍ଧ; ଏଥିରେ ଟ୍ରାଞ୍ଜାକ୍ସନ୍ ଟାଇମ୍‌ଆଉଟ୍ `25P04`, ଟ୍ରାଞ୍ଜାକ୍ସନ୍‌ରେ ନିଷ୍କ୍ରିୟ ଟାଇମ୍‌ଆଉଟ୍ `25P03`, ଲକ୍ ଅଲଭ୍ଧ ନୁହେଁ `55P03`, ନିଷ୍କ୍ରିୟ ସେସନ୍ ଟାଇମ୍‌ଆଉଟ୍ `57P05`, ବିଫଳ ଟ୍ରାଞ୍ଜାକ୍ସନ୍ `25P02`, ଡେଡ୍‌ଲକ୍ `40P01`, ଏବଂ ସକ୍ରିୟ ଟ୍ରାଞ୍ଜାକ୍ସନ୍‌ରେ ଅନୁମତି ନଥିବା ଅପରେସନ୍ `25001` ଅନ୍ତର୍ଭୁକ୍ତ।
- `FieldDescription`: କଲମ୍ ନାମ, ଟେବୁଲ୍ OID, ଆଟ୍ରିବ୍ୟୁଟ୍ ନମ୍ବର, ଟାଇପ୍ OID, ଓଜନ, ଟାଇପ୍ ମଡିଫାୟର୍, ଏବଂ ଫର୍ମାଟ୍; `new_array` ଏକ ଏକମାତ୍ରିକ ଆରେ କଲମ୍ ତିଆରି କରେ, ଏବଂ ଯଦି ଏଲିମେଣ୍ଟ ଟାଇପ୍‌ର ଆରେ OID ନଥାଏ ତେବେ `None` ଫେରାଏ।

### ଏନ୍‌କୋଡିଂ ଏବଂ ସୀମା

- `WireBuf`: ଏନ୍‌କୋଡିଂ ଲକ୍ଷ୍ୟ ଇଣ୍ଟରଫେସ୍; `Vec<u8>` ହେଉଛି ଡିଫଲ୍ଟ କାର୍ଯ୍ୟାନ୍ୱୟନ; ନେଟୱର୍କ ଲେୟର୍ ପୁଲ୍‌କୃତ ସେଣ୍ଡ ବଫର୍ ପାଇଁ ଏହାକୁ କାର୍ଯ୍ୟାନ୍ୱୟନ କରି ସିଧାସଳଖ ବଫର୍‌ରେ ମେସେଜ୍ ଲେଖିପାରେ।
- `MAX_FRAME_LEN`: ପ୍ରତି-ଫ୍ରେମ୍ ଡିଫଲ୍ଟ ସୀମା 64 MiB; ଏହି ସୀମା ଅତିକ୍ରମ କରୁଥିବା ଘୋଷିତ ଲମ୍ବ ପ୍ରତ୍ୟାଖ୍ୟାନ କରାଯାଏ।
- `MAX_UNAUTH_FRAME_LEN`: ଅଥେଣ୍ଟିକେସନ୍ ସମ୍ପୂର୍ଣ୍ଣ ହେବା ପୂର୍ବରୁ ପ୍ରତି-ଫ୍ରେମ୍ ସୀମା 16 KiB, ଯାହା ଅଥେଣ୍ଟିକେଟ୍‌ ନୁହେଁ ଥିବା କନେକ୍ସନ୍‌ଗୁଡ଼ିକୁ ବଫର୍ ବ୍ୟବହାର ବୃଦ୍ଧି କରିବାରୁ ରୋକେ।
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ପାରାମିଟର୍ ସଂଖ୍ୟା, ଫଳାଫଳ କଲମ୍ ସଂଖ୍ୟା, ଏବଂ ଆରେ ଏଲିମେଣ୍ଟ ସଂଖ୍ୟାର ଉପର ସୀମା।
- `MAX_SASL_METHOD`: ଏକକ ଅଥେଣ୍ଟିକେସନ୍ ଅନୁରୋଧରେ ବିଜ୍ଞାପିତ SASL ମେକାନିଜମ୍‌ର ସଂଖ୍ୟାର ଉପର ସୀମା।
- `MAX_STARTUP_PACKET_LEN`: ସର୍ବାଧିକ ଷ୍ଟାର୍ଟଅପ୍ ପ୍ୟାକେଟ୍ ଆକାର, PostgreSQLର 10000 ବାଇଟ୍ ସହ ମେଳ ଖାଏ।

### ଟାଇପ୍ OID ଏବଂ Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ସ୍କେଲାର୍ ଏବଂ ଆରେ OID ମଧ୍ୟରେ ଏକୀକୃତ ମ୍ୟାପିଂ, ଯାହା `anydb_pg_err::OidMap` ଏବଂ `SqlType`କୁ ସିଧାସଳଖ ପୁନଃବ୍ୟବହାର କରେ ଏବଂ ଆରେ OIDର ଏକ ଅଲଗା ଟେବୁଲ୍ ରଖେ ନାହିଁ; `typlen` ସ୍ଥିର-ଓଜନ ଟାଇପ୍‌ଗୁଡ଼ିକୁ ଅନ୍ତର୍ଭୁକ୍ତ କରେ, `cstring` ହେଉଛି `-2`, ଏବଂ `vector` ହେଉଛି ପରିବର୍ତ୍ତନଶୀଳ-ଲମ୍ବର।
- `DynamicOidMap`: ରେପ୍ଲିକେସନ୍ ଷ୍ଟ୍ରିମ୍‌ରେ `Type ('Y')` ଆଧାରରେ ପବ୍ଲିଶର୍‌ଠାରୁ ଡାଇନାମିକ୍ OIDଗୁଡ଼ିକୁ ଶିଖେ; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, ଏବଂ `vector` ପାଇଁ OID କିମ୍ବା ଟାଇପ୍ ନାମ ଦ୍ୱାରା ଦ୍ୱିମୁଖୀ ଲୁକଅପ୍ ସମର୍ଥନ କରେ।
- `encode_datum_text`, `encode_datum_binary`: integers `itoa` ମାଧ୍ୟମରେ ଏବଂ floats `zmij` ମାଧ୍ୟମରେ output buffer ରେ ସିଧାସଳଖ ଲେଖାଯାଏ.
- `encode_datum_typed`: column type ଅନୁସାରେ `inet` ଏବଂ `cidr` ମଧ୍ୟରେ text prefix ଏବଂ binary `is_cidr` flag ପୃଥକୀକରଣ କରେ; `timestamptz` text ରେ `+00` offset append କରେ.
- `DecodeBuf`: text ଏବଂ binary decoding; text ଏବଂ byte strings input ରୁ borrow କରେ, ତେବେ `numeric`, escaped `bytea`, `vector`, ଏବଂ binary `varbit` internal buffer ରୁ borrow କରେ.
- `bool`, ସମସ୍ତ integer widths, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, ଏବଂ `numeric` ଅବଗୁଣ୍ଠ ଧରା ହୋଇଛି.
- `pg_lsn` `Uint8` ରେ ଏବଂ `varbit` text `Text` ରେ decode ହୁଏ; `Datum` ରେ ଏହି ଦୁଇଟି ପାଇଁ କୌଣସି dedicated variant ନାହିଁ.
- `timestamp` ପାଇଁ `infinity` ଏବଂ multidimensional arrays `Datum` ର expressible range ବ୍ୟତୀତରେ ଅଛି; ଏକ `Unsupported` error return କରାଯାଏ.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: one-dimensional arrays ପାଇଁ text ଏବଂ binary formats, ପ୍ରତ୍ୟେକ element କୁ ଏହାର declared type ଅନୁସାରେ encode କରେ.
- `encode_record_binary`, `decode_record_binary`: anonymous composite `record` (OID 2249) ପାଇଁ binary field sequence; field payloads ନିଜ ନିଜ type ଅନୁସାରେ as-is ରଖାଯାଏ, ଏବଂ `text[]` ଭଳି arrays nested ହୋଇପାରେ.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` arrays (OID 2287) ପାଇଁ binary round-trip; array header ଏବଂ ପ୍ରତ୍ୟେକ element length fixed-size struct ମାଧ୍ୟମରେ uniformly parse ହୁଏ.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: big-endian `I32`/`U32` ବ୍ୟବହାର କରୁଥିବା `zerocopy` fixed-size structs; array ଏବଂ composite-record prefixes ଆଉ manually byte offset ଦ୍ୱାରା slice କରାଯାଏ ନାହିଁ.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record`, ଏବଂ `unknown` ପାଇଁ standard OID constants; `unknown` parameters text ଏବଂ binary formats ଉଭୟରେ text ଭାବରେ bind କରାଯାଏ.

### SCRAM ଏବଂ MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` parse, generate, ଏବଂ emit କରେ.
- client ଏବଂ server ଉଭୟ PBKDF2 ପୂର୍ବରୁ password କୁ SASLprep (RFC 4013) apply କରେ; normalization ସମ୍ଭବ ନ ହେଲେ, raw bytes ରେ fallback କରାଯାଏ, ଯାହା PostgreSQL ସହିତ consistent.
- `ServerExchange`: three-step server-side handshake; `client_first` `server-first-message` return କରେ, `client_final` proof verify କରି `server-final-message` return କରେ.
- `ClientExchange`: client-side handshake; `first`, `final_message`, `verify_server_final`.
- `md5_password`: legacy PostgreSQL ର `md5(md5(password || user) || salt)` ଉତ୍ତର ସୃଷ୍ଟି କରେ।

### ଲଘିକ ପ୍ରତିଧାରଣ

- `ReplMsg`: `CopyBoth` ଷ୍ଟ୍ରିମ୍‌ରେ `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), ଏବଂ `HotStandbyFeedback` (`'h'`); ଏନ୍କୋଡିଙ୍ଗ ବାହ୍ୟର `CopyData` ମାର୍କର୍‌କୁ ଅବମୁଖ୍ୟ କରେ, ଏବଂ `parse` ସେହିପରି ପେଲୋଡ୍‌କୁ ଗ୍ରହଣ କରେ।
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ସହିତ v2 ସ୍ଟ୍ରିମିଂ ଟ୍ରାଞ୍‌ଜାକ୍ସନ, v3 `BeginPrepare ('b')`/ଦ୍ୱି-ପର୍ଯ୍ୟାୟ, ଏବଂ v4-ବିସ୍ତୃତ `StreamAbort`; `Prepare` ଏବଂ `StreamPrepare` ସମାନ ଲେଆଉଟ୍‌କୁ ଅନୁସରଣ କରେ, ଉଭୟ `flag` ଠାରୁ ଆରମ୍ଭ ହୁଏ। v2 ରୁ ଆଗକୁ, ସ୍ଟ୍ରିମିଂ ଟ୍ରାଞ୍‌ଜାକ୍ସନ `Message`/`Type`/`Relation` ମାର୍କର୍ ବାଇଟ୍‌ର ତୁରନ୍ତ ପରେ `xid` ରଖେ, ଏବଂ `parse_in_stream` ପ୍ରଦାନ କରାଯାଇଛି।
- `PgOutputVersion`: `V1` ରୁ `V4` ପର୍ଯ୍ୟନ୍ତ; `StreamAbort` v2/v3 ରେ କେବଳ `xid` ଏବଂ `subxid` ବହନ କରେ, v4 ରେ `abort_lsn` ଏବଂ `abort_time` ଯୋଡ଼ି ହୁଏ; ଏନ୍କୋଡିଙ୍ଗ ଏବଂ ଡିକୋଡିଙ୍ଗ ପ୍ରତି ସଂସ୍କରଣ ପାଇଁ ସଠିକ ଭାବେ ଲେଆଉଟ୍ ଚୟନ କରେ।
- `TupleData`, `TupleValue`, `OldTuple`: ଚାରଟି କଲମ୍ ମୂଲ୍ୟ ପ୍ରକାର `'n'`, `'u'`, `'t'`, `'b'` ପାଇଁ ଫ୍ରେମ୍ ବାଇଟ୍‌ର ଶୂନ୍ୟ-କପ୍ ବୂରୋଂ ହାର।
- `PgLsn`: `X/YYYYYYYY` ର ହେକ୍ସାଡେସିମାଲ ପ୍ରଦର୍ଶନ ଏବଂ ପାର୍ସିଂ; `PG_EPOCH_UNIX_MICRO` ଏବଂ `PG_EPOCH_UNIX_DAY` 2000-01-01 ଇପୋକ୍‌ଠାରୁ ଅଫ୍ସେଟ୍ ପ୍ରଦାନ କରେ।

# anydb_pg_proto

ਪੌਰ ਰਸਟ ਕੋਡਿਕ ਪੋਸਟਗ੍ਰੀਸਕੁਲ v3 ਵਾਇਰ ਪ੍ਰੋਟੋਕੋਲ ਲਈ: ਫਰੰਟ-ਐਂਡ ਅਤੇ ਬੈਕ-ਐਂਡ ਮੁਹਿਮੇ, ਦੋ-ਦਿਸ਼ਾਵੀ SCRAM-SHA-256 ਹੈਂਡਸ਼ੇਕ, ਟੈਕਸਟ ਅਤੇ ਬਾਈਨਰੀ ਫਾਰਮੈਟ ਜੋ `anydb_base::Datum` ਨਾਲ ਇੰਟਰ-ਆਪਰੇਟ ਕਰਦੇ ਹਨ, ਅਤੇ ਲੌਜਿਕਲ ਰਿਪਲੀਕੇਸ਼ਨ ਲਈ `CopyBoth` ਅਤੇ `pgoutput` v1–v4 ਕੋਡਿਕਸ।

ਕੋਈ ਐਸਿੰਕ ਰਨਟਾਈਮ ਨਿਰਭਰਤਾ ਨਹੀਂ, ਕੋਈ ਸੌਕਟ ਮਲਕਿਅਤ ਨਹੀਂ। ਮੁਹਿਮੇ ਪ੍ਰਾਪਤ ਬਾਈਟਾਂ ਨੂੰ ਸਿੱਧਾ ਉਡਾਉਂਦੇ ਹਨ; ਐਨਕੋਡਿੰਗ ਕਾਲਰ-ਅਮਲਸ਼ੀਲ ਕਰੇ ਹੋਏ `WireBuf` ਵਿੱਚ ਲਿਖਦੀ ਹੈ, ਜਿਸਨੂੰ ਨੈੱਟਵਰਕ ਪੱਧਰ ਸਿੱਧੇ ਪੂਲਡ ਸੈਂਡ ਬਫ਼ਰਾਂ ਵਿੱਚ ਲਿਖ ਸਕਦਾ ਹੈ ਅਤੇ ਚਾਰ-ਬਾਈਟ ਲੰਬਾਈ ਨੂੰ ਜਗ੍ਹਾ 'ਤੇ ਫਿਲ ਕਰ ਸਕਦਾ ਹੈ। ਫ੍ਰੇਮਿੰਗ ਅਤੇ ਕੋਆਲੈਸਿੰਗ ਨੈੱਟਵਰਕ ਪੱਧਰ ਦੁਆਰਾ ਸੰਭਾਲੇ ਜਾਂਦੇ ਹਨ; ਇਹ ਕ੍ਰੇਟ ਸਿਰਫ਼ ਪ੍ਰਤੀ-ਫ੍ਰੇਮ ਬਾਈਟ ਗਿਣਤੀਆਂ ਅਤੇ ਪੈਰਾਮੀਟਰ ਗਿਣਤੀਆਂ ਦੀ ਪੁਸ਼ਟੀ ਕਰਦਾ ਹੈ।

ਵਿਸਥਾਰਿਤ ਕੁਆਰੀਆਂ ਲਈ, `Parse` ਪੈਰਾਮੀਟਰ OIDs, `Bind` ਪੈਰਾਮੀਟਰ ਮੁੱਲ, ਅਤੇ ਫਾਰਮੈਟ ਕੋਡ ਕਮਾਂ ਸਾਈਜ਼ਾਂ (8 ਪੈਰਾਮੀਟਰ, 2 ਫਾਰਮੈਟ ਕੋਡ) ਤੱਕ ਇਨਲਾਈਨ ਸੁੰਭਿਤ ਹੁੰਦੇ ਹਨ; ਇਹਨਾਂ ਸੂਚੀਆਂ ਲਈ ਪ੍ਰਤੀ-ਮੁਹਿਮਾ ਹੈਪ ਅਲੋਕੇਸ਼ਨ ਨਹੀਂ ਹੁੰਦੀ। ਹੈਪ ਅਲੋਕੇਸ਼ਨ ਸਿਰਫ਼ ਤਾਂ ਚਾਲੂ ਹੁੰਦੀ ਹੈ ਜਦੋਂ ਇਨਲਾਈਨ ਕਾਪੈਸਿਟੀ ਓਵਰ ਐਕਸੈਡ ਹੋਵੇ।

ਸਟਾਰਟਅੱਪ ਪੜਾਅ v3.0 ਤੋਂ v3.2 ਤੱਕ ਸਮਰਥਿਤ ਹੈ: `CancelRequest` ਅਤੇ `BackendKeyData` ਲਈ ਕੀ ਲੰਬਾਈ ਵਾਇਰ-ਤੇ ਲੰਬਾਈ ਤੋਂ ਪਾਰਸ ਕੀਤੀ ਜਾਂਦੀ ਹੈ, ਅਤੇ v3.2 4 ਤੋਂ 256 ਬਾਈਟਸ ਦੇ ਕੀਆਂ ਨੂੰ ਸੰਭਾਲ ਸਕਦਾ ਹੈ। `PG19_PARAMETER_STATUS` ਮਿਆਰੀ ਪੈਰਾਮੀਟਰਾਂ ਦੀ ਸੂਚੀ ਦਿੰਦਾ ਹੈ ਜੋ ਸਰਵਰ ਨੂੰ PG 19 ਸਟਾਰਟਅੱਪ ਪੂਰਾ ਹੋਣ ਤੋਂ ਬਾਅਦ ਰਿਪੋਰਟ ਕਰਨੇ ਚਾਹੀਦੇ ਹਨ।

## ਵਰਤੋਂ

### ਮੁਹਿਮੇ ਅਤੇ ਫ੍ਰੇਮ

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // ਸਟਾਰਟਅੱਪ ਪੈਰਾਮੀਟਰ ਬਿਲਡਰ ਤੋਂ ਉਡਾਏ ਜਾਂਦੇ ਹਨ; ਐਨਕੋਡਿੰਗ ਪੂਰੀ ਹੋਣ ਤੱਕ ਉਨ੍ਹਾਂ ਦਾ ਜ਼ਿੰਦਾ ਰਹਿਣਾ ਜ਼ਰੂਰੀ ਹੈ
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ਅਤੇ Sync ਦੋ ਲਾਗ੍ਰਗ ਮੁਹਿਮੇ ਹਨ; ਪਾਰਸਰ ਉਨ੍ਹਾਂ ਨੂੰ ਇਸੇ ਬਾਈਟ ਸਲਾਈਸ ਤੋਂ ਅਨੁਕ੍ਰਮਿਕ ਤੌਰ 'ਤੇ ਕੱਢਦਾ ਹੈ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ਵਿਸਥਾਰਿਤ ਇੰਟੀਜ਼ਰ ਇੱਕ ਫਿਕਸਡ OID ਅਤੇ ਬਿੱਗ-ਐਂਡੀਅਨ ਬਾਈਨਰੀ ਫਾਰਮੈਟ ਵਰਤਦੇ ਹਨ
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

ਪੂਰਾ ਉਦਾਹਰਣ ਲਈ `examples/wire_round_trip.rs` ਵੇਖੋ।

ਡੀਕੋਡ ਕੀਤੇ ਨਤੀਜੇ input bytes ਤੋਂ borrow ਕਰਦੇ ਹਨ, ਇਸ ਲਈ ਅਗਲੇ parse ਤੋਂ ਪਹਿਲਾਂ ਪਿਛਲਾ message drop ਕਰਨਾ ਯਕੀਨੀ ਬਣਾਓ।

### ਪ੍ਰਮਾਣੀਕਰਨ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ਪ੍ਰੋਡਕਸ਼ਨ ਵਿੱਚ, verifier pg_authid ਤੋਂ ਆਉਂਦਾ ਹੈ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ਇੱਕ fixed nonce ਚੀਜ਼ਾਂ ਨੂੰ reproducible ਰੱਖਦਾ ਹੈ; servers ServerExchange::random ਉੱਤੇ switch ਕਰ ਸਕਦੇ ਹਨ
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

ਪੂਰਾ ਉਦਾਹਰਣ ਲਈ `examples/scram_handshake.rs` ਵੇਖੋ।

## API

### ਸਟਾਰਟਅੱਪ ਅਤੇ ਫਰੰਟ-ਐਂਡ

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` ਵਿੱਚ `secret` ਇੱਕ borrowed slice ਹੈ ਜਿਸਦੀ ਲੰਬਾਈ ਦੀ ਹੱਦ 4 ਤੋਂ 256 bytes ਹੈ। Startup parameters ਵਿੱਚ `user`, `database`, `options`, ਅਤੇ `application_name` accessors ਉਪਲਬਧ ਹਨ।
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protocol version ਨੰਬਰ; `SslRequest { direct }` ਇੱਕ direct TLS connection ਨੂੰ flag ਕਰਦਾ ਹੈ ਜਿੱਥੇ ਪਹਿਲਾ byte TLS ClientHello ਹੁੰਦਾ ਹੈ।
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 ਸਟਾਰਟਅੱਪ ਨੈਗੋਸ਼ੀਏਸ਼ਨ parameters।
- `StartupParamBuilder`: `name\0value` parameter pairs ਨੂੰ concatenate ਕਰਦਾ ਹੈ; `StartupParam` ਆਪਣੇ byte iterator ਨੂੰ borrow ਕਰਦਾ ਹੈ।
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`।
- `AuthKind`: ਚੁਣਦਾ ਹੈ ਕਿ shared `p` marker ਨੂੰ plain/MD5 password ਦੇ ਤੌਰ 'ਤੇ parse ਕੀਤਾ ਜਾਵੇ ਜਾਂ SASL response ਦੇ ਤੌਰ 'ਤੇ।

### ਬੈਕ-ਐਂਡ

- `BeMessage`: ਸਭੇ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`।
- `ErrorResponse`: ਸੰਪੂਰਨ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ਖੇਤਰ।
- `SqlState`: ਚਾਰ-ਬਾਈਟ SQLSTATE; ਆਮ ਸਥਿਤੀਆਂ ਸੰਬੰਧਿਤ ਕਨਸਟੈਂਟਸ ਵਜੋਂ ਉਪਲਬਧ ਹਨ; ਵਿੱਚ ਟ੍ਰੈਂਜ਼ੈਕਸ਼ਨ ਟਾਈਮਆਊਟ `25P04`, ਆਈਡਲ-ਇਨ-ਟ੍ਰੈਂਜ਼ੈਕਸ਼ਨ ਟਾਈਮਆਊਟ `25P03`, ਲੌਕ ਉਪਲਬਧ ਨਹੀਂ `55P03`, ਆਈਡਲ ਸੈਸ਼ਨ ਟਾਈਮਆਊਟ `57P05`, ਅਸਫਲ ਟ੍ਰੈਂਜ਼ੈਕਸ਼ਨ `25P02`, ਡੈਡਲੌਕ `40P01`, ਅਤੇ ਸਰਗਰਮ ਟ੍ਰੈਂਜ਼ੈਕਸ਼ਨ ਵਿੱਚ ਕਾਰਜ ਮਨਾ `25001` ਸ਼ਾਮਲ ਹੈ।
- `FieldDescription`: ਕਾਲਮ ਨਾਮ, ਟੇਬਲ OID, ਐਟ੍ਰਿਬਿਊਟ ਨੰਬਰ, ਟਾਈਪ OID, ਚੌੜਾਈ, ਟਾਈਪ ਮੋਡੀਫਾਇਰ, ਅਤੇ ਫਾਰਮੈਟ; `new_array` ਇੱਕ-ਅਧਿਕਾਰੀ ਐਰੇ ਕਾਲਮ ਪੈਦਾ ਕਰਦੀ ਹੈ, ਜਦੋਂ ਤੱਤ ਟਾਈਪ ਦਾ ਕੋਈ ਐਰੇ OID ਉਪਲਬਧ ਨਹੀਂ ਹੁੰਦਾ ਤਾਂ `None` ਮੋੜਦੀ ਹੈ।

### ਐਨਕੋਡਿੰਗ ਅਤੇ ਸੀਮਾਵਾਂ

- `WireBuf`: ਐਨਕੋਡਿੰਗ ਟਾਰਗੇਟ ਇੰਟਰਫ਼ੇਸ; `Vec<u8>` ਮੂਲ ਅੰਨ੍ਹਿਕ ਵਿਵਸਥਾ ਹੈ; ਨੈੱਟਵਰਕ ਪਰਤ ਆਹਰਿਤ ਭੇਜਣ ਬਫ਼ਰਾਂ ਲਈ ਇਸਦਾ ਅਮਲ ਕਰ ਸਕਦੀ ਹੈ ਤਾਂ ਜੋ ਸੁਨੇਹੇ ਸਿੱਧੇ ਬਫ਼ਰ ਵਿੱਚ ਲਿਖੇ ਜਾਣ।
- `MAX_FRAME_LEN`: ਪ੍ਰਤੀ-ਫਰੇਮ ਮੂਲ ਅੰਨ੍ਹਿਕ ਸੀਮਾ 64 MiB; ਇਹ ਸੀਮਾ ਤੋਂ ਵੱਧ ਐਲਾਨਿਆ ਆਸਾਰ ਰੱਦ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- `MAX_UNAUTH_FRAME_LEN`: ਪ੍ਰਮਾਣੀਕਰਨ ਪੂਰਾ ਹੋਣ ਤੋਂ ਪਹਿਲਾਂ ਪ੍ਰਤੀ-ਫਰੇਮ ਸੀਮਾ 16 KiB, ਜੋ ਅਪ੍ਰਮਾਣਿਤ ਜੋੜਿਆਂ ਨੂੰ ਬਫ਼ਰ ਵਰਤੋਂ ਵਿੱਚ ਵਾਧਾ ਕਰਨ ਤੋਂ ਰੋਕਦੀ ਹੈ।
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ਪੈਰਾਮੀਟਰ ਗਿਣਤੀ, ਨਤੀਜਾ ਕਾਲਮ ਗਿਣਤੀ, ਅਤੇ ਐਰੇ ਤੱਤ ਗਿਣਤੀ ਦੀਆਂ ਉੱਪਰਲੀਆਂ ਸੀਮਾਵਾਂ।
- `MAX_SASL_METHOD`: ਇੱਕ ਪ੍ਰਮਾਣੀਕਰਨ ਬੇਹਾਰਾ ਵਿੱਚ ਦੱਸੇ ਗਏ SASL ਤਰੀਕਿਆਂ ਦੀ ਗਿਣਤੀ ਦੀ ਉੱਪਰਲੀ ਸੀਮਾ।
- `MAX_STARTUP_PACKET_LEN`: ਅੱਧਾ ਸਟਾਰਟਅੱਪ ਪੈਕਟ ਆਸਾਰ, PostgreSQL ਦੇ 10000 ਬਾਈਟ ਨਾਲ ਮੇਲ ਖਾਂਦਾ।

### ਟਾਈਪ OIDs ਅਤੇ Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ਸਕਾਲਰ ਅਤੇ ਐਰੇ OIDs ਵਿਚਕਾਰ ਸਰੂਪ ਅੰਕਾਗੀ, ਸਿੱਧੇ ਜ਼ਹਿਰੋਂ `anydb_pg_err::OidMap` ਅਤੇ `SqlType` ਦਾ ਵਰਤੋਂ ਕਰਦੀ ਹੈ ਬਿਨਾਂ ਦੁਹਰਾ ਐਰੇ OID ਟੇਬਲ ਰੱਖੇ; `typlen` ਠੋਸ-ਚੌੜਾਈ ਟਾਈਪਾਂ ਨੂੰ ਢਕਦੀ ਹੈ, `cstring` ਦਾ ਮੁੱਲ `-2` ਹੈ, `vector` ਵਿਕਸਿਤ-ਚੌੜਾਈ ਹੈ।
- `DynamicOidMap`: ਰੈਪਲੀਕੇਸ਼ਨ ਸਟ੍ਰੀਮ ਵਿੱਚ `Type ('Y')` ਦੇ ਆਧਾਰ 'ਤੇ ਪ੍ਰਕਾਸ਼ਕ ਤੋਂ ਗਤੀਲ OIDs ਸਿੱਖਦੀ ਹੈ; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, ਅਤੇ `vector` ਲਈ OID ਜਾਂ ਟਾਈਪ ਨਾਮ ਨਾਲ ਦੋ-ਦਿਸ਼ਾਈ ਖੋਜ ਦਾ ਸਮਰਥਨ ਕਰਦੀ ਹੈ।
- `encode_datum_text`, `encode_datum_binary`: ਇੰਟੀਜਰ `itoa` ਰਾਹੀਂ ਅਤੇ ਫਲੋਟ `zmij` ਰਾਹੀਂ ਸਿੱਧਾ ਆਉਟਪੁੱਟ ਬੱਫਰ ਵਿੱਚ ਲਿਖੇ ਜਾਂਦੇ ਹਨ।
- `encode_datum_typed`: ਕਾਲਮ ਕਿਸਮ ਦੇ ਆਧਾਰ 'ਤੇ `inet` ਅਤੇ `cidr` ਵਿਚਕਾਰ ਟੈਕਸਟ ਪ੍ਰਿਫਿਕਸ ਅਤੇ ਬਾਈਨਰੀ `is_cidr` ਫਲੈਗ ਵਿੱਚ ਅੰਤਰ ਪੂਰਜਾ ਕਰਦਾ ਹੈ; `timestamptz` ਟੈਕਸਟ ਵਿੱਚ `+00` ਆਫ਼ਸੈਟ ਸ਼ਾਮਲ ਕਰਦਾ ਹੈ।
- `DecodeBuf`: ਟੈਕਸਟ ਅਤੇ ਬਾਈਨਰੀ ਡੀਕੋਡਿੰਗ; ਟੈਕਸਟ ਅਤੇ ਬਾਈਟ ਸਤਰ ਇਨਪੁੱਟ ਤੋਂ ਰਿਫਰੈਂਸ ਕਰਦੇ ਹਨ, ਜਦਕਿ `numeric`, ਐਸਕੇਪਡ `bytea`, `vector`, ਅਤੇ ਬਾਈਨਰੀ `varbit` ਅੰਦਰੂਨੀ ਬੱਫਰ ਤੋਂ ਰਿਫਰੈਂਸ ਕਰਦੇ ਹਨ।
- `bool`, ਸਾਰੇ ਇੰਟੀਜਰ ਵਿੱਡਥ, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, ਅਤੇ `numeric` 'ਤੇ ਕਵਰੇਜ਼।
- `pg_lsn` `Uint8` ਵਿੱਚ ਡੀਕੋਡ ਹੁੰਦਾ ਹੈ ਅਤੇ `varbit` ਟੈਕਸਟ `Text` ਵਿੱਚ ਡੀਕੋਡ ਹੁੰਦਾ ਹੈ; `Datum` ਵਿੱਚ ਇਨ੍ਹਾਂ ਦੋਾਂ ਵਿੱਚੋਂ ਕਿਸੇ ਲਈ ਵੀ ਕੋਈ ਵਿਸ਼ੇਸ਼ ਵੇਰੀਐਂਟ ਨਹੀਂ ਹੈ।
- `timestamp` ਲਈ `infinity` ਅਤੇ ਮਲਟੀਡਾਈਮੈਨਸ਼ਨਲ ਐਰੇ `Datum` ਦੇ ਘੋਸ਼ਣ ਕੀਤੇ ਸ਼ੇਅਰ ਦੇ ਵਿੱਚ ਨਹੀਂ ਹਨ; ਇੱਕ `Unsupported` ਐਰਰ ਮੋੜਿਆ ਜਾਂਦਾ ਹੈ।
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ਇੱਕ-ਅਭਿਘਾਤਾ ਐਰੇਆਂ ਲਈ ਟੈਕਸਟ ਅਤੇ ਬਾਈਨਰੀ ਫਾਰਮੇਟ, ਹਰੇਕ ਤੱਤ ਨੂੰ ਇਸ ਦੀ ਘੋਸ਼ਿਤ ਕਿਸਮ ਅਨੁਸਾਰ ਐਂਕੋਡ ਕਰਦੇ ਹਨ।
- `encode_record_binary`, `decode_record_binary`: ਅਨੋਨਿਮਸ ਕੰਪੋਜ਼ਿਟ `record` (OID 2249) ਲਈ ਬਾਈਨਰੀ ਫੀਲਡ ਕ੍ਰਮ; ਫੀਲਡ ਭਰਾਵਾਂ ਨੂੰ ਉਹਨਾਂ ਦੀਆਂ ਹੁਣ ਤੱਕ ਦੀਆਂ ਕਿਸਮਾਂ ਅਨੁਸਾਰ ਦੇਰਜ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਅਤੇ `text[]` ਵਰਗੇ ਐਰੇ ਨੈਸਟਡ ਹੋ ਸਕਦੇ ਹਨ।
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` ਐਰੇਆਂ (OID 2287) ਲਈ ਬਾਈਨਰੀ ਰਾਊਂਡ-ਟ੍ਰਿਪ; ਐਰੇ ਹੈਡਰ ਅਤੇ ਹਰੇਕ ਤੱਤ ਦੀ ਲੰਬਾਈ ਇੱਕ ਫਿਕਸਡ-ਸਾਈਜ਼ ਯੂਨਿਫਾਰਮ ਭਾਸ਼ਣ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` ਫਿਕਸਡ-ਸਾਈਜ਼ ਸਟਰਕਟ, ਜੋ ਬਿਗ-ਏਂਡੀਅਨ `I32`/`U32` ਦੀ ਵਰਤੋਂ ਕਰਦੇ ਹਨ; ਐਰੇ ਅਤੇ ਕੰਪੋਜ਼ਿਟ-ਰਿਕਾਰਡ ਪ੍ਰੀਫਿਕਸ ਹੁਣ ਮੈਨੁਅਲੀ ਬਾਈਟ ਆਫ਼ਸੈਟ ਨਾਲ ਸਲਾਈਸ ਨਹੀਂ ਕੀਤੇ ਜਾਂਦੇ।
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record`, ਅਤੇ `unknown` ਲਈ ਮਿਆਰੀ OID ਸਥਿਰਾਂਕ; `unknown` ਪੈਰਾਮੀਟਰ ਟੈਕਸਟ ਅਤੇ ਬਾਈਨਰੀ ਦੋਾਂ ਫਾਰਮੇਟਾਂ ਵਿੱਚ ਟੈਕਸਟ ਵਜੋਂ ਬੰਡ ਕੀਤੇ ਜਾਂਦੇ ਹਨ।

### SCRAM ਅਤੇ MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` ਦਾ ਪਾਰਸ, ਜਨਰੇਟ, ਅਤੇ ਆਉਟਪੁੱਟ।
- ਕਲਾਈਂਟ ਅਤੇ ਸਰਵਰ ਦੋਾਂ PBKDF2 ਤੋਂ ਪਹਿਲਾਂ ਪੈਸਵਰਡ 'ਤੇ SASLprep (RFC 4013) ਲਾਗੂ ਕਰਦੇ ਹਨ; ਜੇਕਰ ਨਾਰਮਲਾਈਜ਼ੇਸ਼ਨ ਸੰਭਵ ਨਾ ਹੋਵੇ, ਤਾਂ ਕੱਚੇ ਬਾਈਟ 'ਤੇ ਫੌਲਬੈਕ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, PostgreSQL ਨਾਲ ਇੱਕਰਿਕ।
- `ServerExchange`: ਤਿੰਨ-ਕਦਮ ਸਰਵਰ-ਪੱਖੀ ਹੈਂਡਸ਼ੇਕ; `client_first` `server-first-message` ਮੋੜਦਾ ਹੈ, `client_final` ਪ੍ਰੂਫ਼ ਦੀ ਪੁਸ਼ਟੀ ਕਰਦਾ ਹੈ ਅਤੇ `server-final-message` ਮੋੜਦਾ ਹੈ।
- `ClientExchange`: ਕਲਾਈਂਟ-ਪੱਖੀ ਹੈਂਡਸ਼ੇਕ; `first`, `final_message`, `verify_server_final`।
- `md5_password`: legacy PostgreSQL ਦਾ `md5(md5(password || user) || salt)` response ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।

### ਲੌਜੀਕਲ ਰਿਪਲੀਕੇਸ਼ਨ

- `ReplMsg`: `CopyBoth` stream 'ਤੇ `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), ਅਤੇ `HotStandbyFeedback` (`'h'`); encoding ਬਾਹਰੀ `CopyData` marker ਨੂੰ ਬਹਿਸ਼ ਕਰਦੀ ਹੈ, ਅਤੇ `parse` ਵੀ ਇਸੇ ਤਰ੍ਹਾਂ payload ਨੂੰ ਸਵੀਕਾਰ ਕਰਦਾ ਹੈ।
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ਨਾਲ v2 streaming transactions, v3 `BeginPrepare ('b')`/two-phase, ਅਤੇ v4-extended `StreamAbort`; `Prepare` ਅਤੇ `StreamPrepare` ਦੋਵੇਂ ਇੱਕੋ layout ਸਾਂਝਾ ਕਰਦੇ ਹਨ, ਦੋਵੇਂ `flag` ਨਾਲ ਸ਼ੁਰੂ ਹੁੰਦੇ ਹਨ। v2 ਤੋਂ ਬਾਅਦ, streaming transactions `xid` ਨੂੰ `Message`/`Type`/`Relation` marker byte ਤੱਤੋ-ਤਲ ਲੱਗੋਂ ਰੱਖਦੇ ਹਨ, ਅਤੇ `parse_in_stream` ਉਪਲਬਧ ਹੈ।
- `PgOutputVersion`: `V1` ਤੋਂ ਲੈ ਕੇ `V4`; `StreamAbort` v2/v3 ਵਿੱਚ ਸਿਰਫ਼ `xid` ਅਤੇ `subxid` ਰੱਖਦਾ ਹੈ, v4 ਵਿੱਚ `abort_lsn` ਅਤੇ `abort_time` ਜੋੜੇ ਜਾਂਦੇ ਹਨ; encoding ਅਤੇ decoding version ਅਨੁਸਾਰ layout ਨੂੰ ਸਖਤੀ ਨਾਲ ਚੁਣਦੇ ਹਨ।
- `TupleData`, `TupleValue`, `OldTuple`: ਚਾਰ column value types `'n'`, `'u'`, `'t'`, `'b'` ਲਈ frame bytes ਦੀ zero-copy borrowing।
- `PgLsn`: `X/YYYYYYYY` ਦਾ hexadecimal display ਅਤੇ parsing; `PG_EPOCH_UNIX_MICRO` ਅਤੇ `PG_EPOCH_UNIX_DAY` 2000-01-01 epoch ਤੋਂ offsets ਪ੍ਰਦਾਨ ਕਰਦੇ ਹਨ।

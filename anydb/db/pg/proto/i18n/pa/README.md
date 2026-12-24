# anydb_pg_proto

ਸ਼ੁੱਧ Rust ਵਿੱਚ ਲਿਖਿਆ PostgreSQL v3 ਵਾਇਰ ਪ੍ਰੋਟੋਕੋਲ ਕੋਡ-ਡੀਕੋਡਰ: ਫਰੰਟ-ਐਂਡ ਅਤੇ ਬੈਕ-ਐਂਡ ਸੰਦੇਸ਼ਿਆਂ ਦਾ ਸਮਰਥਨ, ਦੋ-ਦਿਸ਼ਾਤਮਕ SCRAM-SHA-256 ਹੈਂਡਸ਼ੇਕ, `anydb_base::Datum` ਨਾਲ ਅੰਤਰਕਾਰਜ ਕਰਨ ਵਾਲੇ ਟੈਕਸਟ ਅਤੇ ਬਾਈਨਰੀ ਫਾਰਮੈਟ, ਅਤੇ ਲੌਜਿਕਲ ਰਿਪਲੀਕੇਸ਼ਨ ਲਈ `CopyBoth` ਅਤੇ `pgoutput` v1–v4 ਕੋਡ-ਡੀਕੋਡਰ।

ਕੋਈ ਐਸਿੰਕਰਨ ਰੱਨਟਾਈਮ ਨਿਰਭਰਤਾ ਨਹੀਂ, ਸੌਕਟ ਦੀ ਮਾਲਕੀ ਨਹੀਂ ਰੱਖੀ ਜਾਂਦੀ। ਸੰਦੇਸ਼ੇ ਪ੍ਰਾਪਤ ਬਾਈਟਸ ਤੋਂ ਸਿੱਧੇ ਭਾਈਲੋ (borrow) ਹੁੰਦੇ ਹਨ; ਕੋਡਿੰਗ ਕਾਲਰ-ਆਫ਼ ਦੁਆਰਾ ਅਮਲ ਕੀਤੇ ਗਏ `WireBuf` ਵਿੱਚ ਲਿਖੀ ਜਾਂਦੀ ਹੈ, ਨੈਟਵਰਕ ਲੈਅਰ ਇਸਨੂੰ ਸਿੱਧਾ ਪੂਲਡ ਸੈਂਡ ਬਫਰ ਵਿੱਚ ਲਿਖ ਸਕਦਾ ਹੈ ਅਤੇ ਚਾਰ-ਬਾਈਟ ਲੰਬਾਈ ਫੀਲਡ ਨੂੰ ਥਾਣੇ ਹੀ ਭਰ ਸਕਦਾ ਹੈ। ਫ੍ਰੇਮਿੰਗ ਅਤੇ ਮਰਜ਼ਰ ਨੈਟਵਰਕ ਲੈਅਰ ਕਰਦਾ ਹੈ; ਇਹ crate ਸਿਰਫ਼ ਹਰ ਫ੍ਰੇਮ ਦੇ ਬਾਈਟਾਂ ਦੀ ਗਿਣਤੀ ਅਤੇ ਪੈਰਾਮੀਟਰਾਂ ਦੀ ਗਿਣਤੀ ਦੀ ਪਰਖ ਕਰਦਾ ਹੈ।

ਵਿਸਥਾਰਿਤ ਪੁੱਛਗੱਛ ਲਈ, `Parse` ਦੇ ਪੈਰਾਮੀਟਰ OID, `Bind` ਦੇ ਪੈਰਾਮੀਟਰ ਮੁੱਲ ਅਤੇ ਫਾਰਮੈਟ ਕੋਡ ਆਮ ਸਾਈਜ਼ ਅਨੁਸਾਰ ਇਨਲਾਈਨ ਢੰਗ ਨਾਲ ਸਟੋਰ ਕੀਤੇ ਜਾਂਦੇ ਹਨ (8 ਪੈਰਾਮੀਟਰ, 2 ਫਾਰਮੈਟ ਕੋਡ); ਇਹ ਡਾਹਰ ਹਰ ਸੰਦੇਸ਼ ਲਈ ਹੀਫ ਆਲੋਕੇਸ਼ਨ ਨਹੀਂ ਕਰਦੇ। ਸਿਰਫ਼ ਜਦੋਂ ਇਨਲਾਈਨ ਸਮਰੱਥਾ ਤੋਂ ਬਾਹਰ ਜਾਂਦਾ ਹੈ ਤਾਂ ਹੀ ਹੀਫ ਆਲੋਕੇਸ਼ਨ ਹੁੰਦੀ ਹੈ।

ਸਟਾਰਟਅੱਪ ਪੜਾਅ ਵਿੱਚ v3.0 ਤੋਂ v3.2 ਦਾ ਸਮਰਥਨ: `CancelRequest` ਅਤੇ `BackendKeyData` ਦਾ ਕੀ ਲੰਬਾਈ ਵਾਇਰ 'ਤੇ ਲੰਬਾਈ ਤੋਂ ਪ੍ਰਤੀਕਿਰਤਾ ਕੀਤੀ ਜਾਂਦੀ ਹੈ, v3.2 ਵਿੱਚ 4 ਤੋਂ 256 ਬਾਈਟਾਂ ਦਾ ਕੀ ਸਮਾਵੇਗਾ। `PG19_PARAMETER_STATUS` ਵਿੱਚ PG 19 ਸਟਾਰਟਅੱਪ ਪੂਰਾ ਹੋਣ ਤੋਂ ਬਾਅਦ ਸਰਵਰ ਦੇ ਰਿਪੋਰਤ ਕਰਨ ਲਈ ਅੰਦਾਜ਼ੀ ਪੈਰਾਮੀਟਰਾਂ ਦੀ ਸੂਚੀ ਹੈ।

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
  // ਸਟਾਰਟਅੱਪ ਪੈਰਾਮੀਟਰ ਬੁੱਡਲਰ ਤੋਂ ਭਾਈਲੋ ਕੀਤੇ ਜਾਂਦੇ ਹਨ; ਕੋਡਿੰਗ ਪੂਰੀ ਹੋਣ ਤੋਂ ਪਹਿਲਾਂ ਉਹ ਜ਼ਿੰਦਾ ਰਹਿਣੇ ਚਾਹੀਦੇ ਹਨ
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ਅਤੇ Sync ਦੋ ਗੜ੍ਹਦੇ ਸੰਦੇਸ਼ੇ ਹਨ; ਪਾਰਸਰ ਇੱਕੋ ਬਾਈਟ ਸਲਾਈਸ ਤੋਂ ਕ੍ਰਮਵਾਰ ਖਿੱਚਦਾ ਹੈ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ਵਿਸਥਾਰਿਤ ਅੰਕੜੇ ਨਿਰਧਿਸ਼ਟ OID ਅਤੇ ਬਿਗ-ਐਂਡੀਅਨ ਬਾਈਨਰੀ ਫਾਰਮੈਟ ਵਰਤਦੇ ਹਨ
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

ਪੂਰੇ ਉਦਾਹਰਨ ਲਈ `examples/wire_round_trip.rs` ਦੇਖੋ।

ਡੀਕੋਡ ਕੀਤਾ ਨਤੀਜਾ ਇਨਪੁਟ ਬਾਈਟਸ ਤੋਂ ਭਾਈਲੋ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਇਸਲਈ ਅਗਲੇ ਪਾਰਸਿੰਗ ਤੋਂ ਪਹਿਲਾਂ ਪਿਛਲੇ ਸੰਦੇਸ਼ੇ ਨੂੰ ਛੱਡਣਾ ਲਾਜ਼ਮੀ ਹੈ।

### ਪ੍ਰਮਾਣੀਕਰਨ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ਪ੍ਰੋਡਕਸ਼ਨ ਮਹੌਲ ਵਿੱਚ, ਵੈਰੀਫਾਇਰ pg_authid ਤੋਂ ਆਉਂਦਾ ਹੈ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ਨਿਰਧਿਸ਼ਟ nonce ਪ੍ਰਤੀ-ਸੰਰਚਨਾ ਯਕੀਨੀ ਬਣਾਉਂਦਾ ਹੈ; ਸਰਵਰ ਨੂੰ ServerExchange::random ਵੱਲ ਬਦਲਿਆ ਜਾ ਸਕਦਾ ਹੈ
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

ਪੂਰੇ ਉਦਾਹਰਨ ਲਈ `examples/scram_handshake.rs` ਦੇਖੋ।

## API

### ਸਟਾਰਟਅੱਪ ਅਤੇ ਫਰੰਟ-ਐਂਡ

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` ਵਿੱਚ `secret` ਇੱਕ ਭਾਈਲੋ ਕੀਤਾ ਸਲਾਈਸ ਹੈ, ਲੰਬਾਈ ਦੀ ਮੱਦ 4 ਤੋਂ 256 ਬਾਈਟ ਹੈ। ਸਟਾਰਟਅੱਪ ਪੈਰਾਮੀਟਰਾਂ ਨੇ `user`, `database`, `options` ਅਤੇ `application_name` ਐਕਸੈਸਰ ਖੋਲ੍ਹੇ ਹਨ।
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: ਪ੍ਰੋਟੋਕੋਲ ਵਰਜਨ ਸੰਖਿਆਵਾਂ; `SslRequest { direct }` ਸਿੱਧੇ TLS ਕਨੈਕਸ਼ਨ ਨੂੰ ਚਿੰਨ੍ਹਿਤ ਕਰਦਾ ਹੈ, ਜਿਸ ਦੀ ਪਹਿਲੀ ਬਾਈਟ TLS ClientHello ਹੁੰਦੀ ਹੈ।
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 ਸਟਾਰਟਅੱਪ ਨੈਗੋਸ਼ੀਏਸ਼ਨ parameters।
- `StartupParamBuilder`: `name\0value` ਪੈਰਾਮੀਟਰ ਜੋੜੇ ਜੋੜਦਾ ਹੈ; `StartupParam` ਇਸਦਾ ਬਾਈਟ ਇਟੇਰੇਟਰ ਭਾਈਲੋ ਕਰਦਾ ਹੈ।
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`।
- `AuthKind`: ਸਾਂਝੇ `p` ਚਿੰਨ੍ਹ ਦਾ ਫੈਸਲਾ ਕਰਦਾ ਹੈ ਕਿ ਇਹ ਪਲੇਨਟੈਕਸਟ/MD5 ਪਾਸਵਰਡ ਵਜੋਂ ਪਾਰਸ ਹੋਵੇ ਜਾਂ SASL ਰਿਸਪੌਂਸ ਵਜੋਂ।

### ਬੈਕ-ਐਂਡ

- `BeMessage`: ਸਾਰੇ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` ਸ਼ਾਮਲ ਹੈ।
- `ErrorResponse`: ਪੂਰੇ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ਫੀਲਡ।
- `SqlState`: ਪੰਜ-ਬਾਈਟ SQLSTATE; ਆਮ ਹਾਲਤਾਂ ਸੰਬੰਧਿਤ ਕੰਸਟੈਂਟ ਰੂਪ ਵਿੱਚ ਪੇਸ਼ ਕੀਤੀਆਂ ਗਈਆਂ ਹਨ; ਇਸ ਵਿੱਚ ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਟਾਈਮਆਊਟ `25P04`, ਖਾਲੀ ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਟਾਈਮਆਊਟ `25P03`, ਲੌਕ ਅਪ੍ਰਾਪ੍ਯ `55P03`, ਖਾਲੀ ਸੇਸ਼ਨ ਟਾਈਮਆਊਟ `57P05`, ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਫੇਲ `25P02`, ਡੈਡਲੌਕ `40P01`, ਅਤੇ ਸਰਗਰਮ ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਵਿੱਚ ਪਰਿਹਤ ਕੀਤੀ ਗਈ ਗਤੀਵਿਧੀ `25001` ਸ਼ਾਮਲ ਹਨ।
- `FieldDescription`: ਕਾਲਮ ਨਾਮ, ਟੇਬਲ OID, ਗੁਣ ਸੰਖਿਆ, ਕਿਸਮ OID, ਚੌੜਾਈ, ਕਿਸਮ ਮੋਡੀਫਾਇਰ ਅਤੇ ਫਾਰਮੈਟ; `new_array` ਇੱਕ-ਔਂਚ ਐਰੇ ਕਾਲਮ ਬਣਾਉਂਦਾ ਹੈ, ਜਦੋਂ ਤੱਤ ਕਿਸਮ ਦਾ ਐਰੇ OID ਨਾ ਹੋਵੇ ਤਾਂ `None` ਮੋੜਦਾ ਹੈ।

### ਐਨਕੋਡਿੰਗ ਅਤੇ ਸੀਮਾਵਾਂ

- `WireBuf`: ਕੋਡਿੰਗ ਟੀਚਾ ਇੰਟਰਫੇਸ; `Vec<u8>` ਡਿਫਾਲਟ ਅਮਲ ਹੈ; ਨੈਟਵਰਕ ਲੈਅਰ ਪੂਲਡ ਸੈਂਡ ਬਫਰ ਲਈ ਇਹ ਇੰਟਰਫੇਸ ਅਮਲ ਕਰ ਸਕਦਾ ਹੈ, ਸੰਦੇਸ਼ੇ ਨੂੰ ਸਿੱਧਾ ਬਫਰ ਵਿੱਚ ਲਿਖਣਾ।
- `MAX_FRAME_LEN`: ਹਰ ਫ੍ਰੇਮ ਲਈ ਡਿਫਾਲਟ ਊਚਿਤ ਸੀਮਾ 64 MiB; ਐਲਾਨੀ ਲੰਬਾਈ ਇਸ ਸੀਮਾ ਤੋਂ ਵੱਧ ਹੋਣ 'ਤੇ ਖਾਰਜ ਕੀਤੀ ਜਾਵੇਗੀ।
- `MAX_UNAUTH_FRAME_LEN`: ਪ੍ਰਮਾਣੀਕਰਣ ਪੂਰਾ ਹੋਣ ਤੋਂ ਪਹਿਲਾਂ ਹਰ ਫ੍ਰੇਮ ਦੀ ਊਚਿਤ ਸੀਮਾ 16 KiB, ਅ-ਪ੍ਰਮਾਣਿਤ ਕਨੈਕਸ਼ਨ ਦੁਆਰਾ ਬਫਰ ਵਰਤੋਂ ਵਿੱਚ ਵਾਧਾ ਰੋਕਣ ਲਈ।
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ਪੈਰਾਮੀਟਰਾਂ ਦੀ ਗਿਣਤੀ, ਨਤੀਜੇ ਕਾਲਮਾਂ ਦੀ ਗਿਣਤੀ ਅਤੇ ਐਰੇ ਤੱਤਾਂ ਦੀ ਗਿਣਤੀ ਦੀ ਊਚਿਤ ਸੀਮਾ।
- `MAX_SASL_METHOD`: ਇੱਕੋ ਪ੍ਰਮਾਣੀਕਰਣ ਬੇਨਤੀ ਵਿੱਚ ਘੋਸ਼ਿਤ SASL ਮਕੈਨਿਜ਼ਮਾਂ ਦੀ ਗਿਣਤੀ ਦੀ ਊਚਿਤ ਸੀਮਾ।
- `MAX_STARTUP_PACKET_LEN`: ਸਟਾਰਟਅੱਪ ਪੈਕਟ ਦਾ ਅਧਿਕਤਮ ਆਕਾਰ, PostgreSQL ਦੇ 10000 ਬਾਈਟ ਨਾਲ ਸੰਗਤ।

### ਟਾਈਪ OIDs ਅਤੇ Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ਸਕੇਲਰ ਅਤੇ ਐਰੇ OID ਵਿਚਕਾਰ ਇਕਸਾਰ ਨਕਸ਼ਾ, ਸਿੱਧਾ `anydb_pg_err::OidMap` ਅਤੇ `SqlType` ਦੁਬਾਰਾ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ, ਦੁਹਰਾਅ ਐਰੇ OID ਟੇਬਲ ਬਣਾਉਣ ਦੀ ਲੋੜ ਨਹੀਂ; `typlen` ਨਿਰਧਿਸ਼ਟ-ਲੰਬਾਈ ਕਿਸਮਾਂ ਨੂੰ ਢੱਕਦਾ ਹੈ, `cstring` ਲਈ `-2`, `vector` ਲਈ ਬੀ-ਲੰਬਾਈ।
- `DynamicOidMap`: ਕਾਪੀ ਫਲੋ ਵਿੱਚੋਂ `Type ('Y')` ਰਾਹੀਂ ਪ੍ਰਕਾਸ਼ਕ ਤੋਂ ਡਾਇਨਾਮਿਕ OID ਸਿੱਖਦਾ ਹੈ; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ਅਤੇ `vector` ਲਈ OID ਜਾਂ ਟਾਈਪ ਨਾਮ ਰਾਹੀਂ ਦੋ-ਤਰਫ਼ਾ ਖੋਜ ਸਮਰਥਿਤ ਹੈ।
- `encode_datum_text`, `encode_datum_binary`: ਪੂਰਨ ਅੰਕ `itoa` ਰਾਹੀਂ ਅਤੇ ਫਲੋਟਿੰਗ `zmij` ਰਾਹੀਂ ਸਿੱਧੇ ਆਉਟਪੁੱਟ ਬਫ਼ਰ ਵਿੱਚ ਲਿਖੇ ਜਾਂਦੇ ਹਨ।
- `encode_datum_typed`: ਕਾਲਮ ਟਾਈਪ ਅਨੁਸਾਰ `inet` ਅਤੇ `cidr` ਦਾ ਟੈਕਸਟ ਪ੍ਰੀਫਿਕਸ ਅਤੇ ਬਾਈਨਰੀ `is_cidr` ਫਲੈਗ ਵੱਖ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; `timestamptz` ਟੈਕਸਟ ਵਿੱਚ `+00` ਓਫ਼ਸੈਟ ਜੋੜਿਆ ਜਾਂਦਾ ਹੈ।
- `DecodeBuf`: ਟੈਕਸਟ ਅਤੇ ਬਾਈਨਰੀ ਡੀਕੋਡਿੰਗ; ਟੈਕਸਟ ਅਤੇ ਬਾਈਟ ਸਟ੍ਰਿੰਗ ਇਨਪੁੱਟ ਤੋਂ ਬੋਰੋਵ ਤੜਦੇ ਹਨ, ਜਦਕਿ `numeric`, ਐਸਕੇਪਡ `bytea`, `vector` ਅਤੇ ਬਾਈਨਰੀ `varbit` ਅੰਦਰੂਨੀ ਬਫ਼ਰ ਤੋਂ ਬੋਰੋਵ ਤੜਦੇ ਹਨ।
- `bool`, ਸਾਰੇ ਅੰਕ-ਗਤਰੀਆਂ, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ਅਤੇ `numeric` ਸ਼ਾਮਲ ਹਨ।
- `pg_lsn` ਨੂੰ `Uint8` ਵਿੱਚ ਡੀਕੋਡ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, `varbit` ਟੈਕਸਟ `Text` ਵਿੱਚ ਡੀਕੋਡ ਹੁੰਦਾ ਹੈ; ਦੋਵੇਂ `Datum` ਵਿੱਚ ਕੋਈ ਵਿਸ਼ੇਸ਼ ਵੇਰੀਐਂਟ ਨਹੀਂ ਰਖਦੇ।
- `timestamp` ਦਾ `infinity` ਅਤੇ ਮਲਟੀ-ਆਯਾਮੀ ਐਰੇ `Datum` ਦੇ ਪ੍ਰਗਟ ਕਰਨ ਦੇ ਖੇਤਰ ਤੋਂ ਬਾਹਰ ਹਨ; ਇਹ `Unsupported` ਏਰਰ ਵਾਪਸ ਕਰੇਗਾ।
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ਇਕ-ਆਯਾਮੀ ਐਰੇ ਦਾ ਟੈਕਸਟ ਅਤੇ ਬਾਈਨਰੀ ਫਾਰਮੈਟ, ਹਰੇਕ ਤੱਤ ਦੀ ਘੋਸ਼ਿਤ ਟਾਈਪ ਅਨੁਸਾਰ ਤਾਲਮੇਲ ਨਾਲ ਐਂਕੋਡ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- `encode_record_binary`, `decode_record_binary`: ਅਨੋਨਿਮ ਕੰਪਾਉਂਡ ਟਾਈਪ `record` (OID 2249) ਦਾ ਬਾਈਨਰੀ ਫੀਲਡ ਸੀਕੁਐਂਸ; ਹਰ ਫੀਲਡ ਦਾ ਪੇਲੋਡ ਉਸਦੀ ਟਾਈਪ ਅਨੁਸਾਰ ਅਸਰਲੇ ਰੱਖਿਆ ਜਾਂਦਾ ਹੈ, `text[]` ਵਗ਼ੈਰਾ ਐਰੇ ਨੈਸਟ ਹੋ ਸਕਦੇ ਹਨ।
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` ਐਰੇ (OID 2287) ਦਾ ਬਾਈਨਰੀ ਰਾਊਂਡ-ਟ੍ਰਿੱਪ; ਐਰੇ ਹੈਡ ਅਤੇ ਹਰ ਤੱਤ ਦੀ ਲੰਬਾਈ ਦੋਵੇਂ ਫਿਕਸਡ-ਸਾਈਜ਼ ਸਟ੍ਰਕਚਰ ਰਾਹੀਂ ਯੂਨੀਫਾਰਮਲੀ ਪਾਰਸ ਕੀਤੀ ਜਾਂਦੀ ਹੈ।
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: ਵੱਡੇ-ਅੰਡ `I32`/`U32` ਵਾਲੇ `zerocopy` ਫਿਕਸਡ-ਸਾਈਜ਼ ਸਟ੍ਰਕਚਰ; ਐਰੇ ਅਤੇ ਕੰਪਾਉਂਡ ਰਿਕਾਰਡ ਦੇ ਪ੍ਰੀਫਿਕਸ ਹੁਣ ਬਾਈਟ ਓਫ਼ਸੈਟ ਰਾਹੀਂ ਹੱਥ ਨਾਲ ਸਲਾਈਸ ਨਹੀਂ ਕੀਤੇ ਜਾਂਦੇ।
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` ਅਤੇ `unknown` ਦੇ ਸਟੈਂਡਰਡ OID ਕਾਨਸਟੈਂਟ; `unknown` ਪੈਰਾਮੀਟਰ ਟੈਕਸਟ ਅਤੇ ਬਾਈਨਰੀ ਫਾਰਮੈਟ ਦੋਵਾਂ ਵਿੱਚ ਟੈਕਸਟ ਨਾਲ ਬਾਈਂਡ ਹੁੰਦਾ ਹੈ।

### SCRAM ਅਤੇ MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` ਦਾ ਪਾਰਸਿੰਗ, ਜਨਰੇਸ਼ਨ ਅਤੇ ਆਉਟਪੁੱਟ।
- ਕਲਾਇੰਟ ਅਤੇ ਸਰਵਰ ਦੋਵੇਂ PBKDF2 ਤੋਂ ਪਹਿਲਾਂ ਪਾਸਵਰਡ ਉੱਤੇ SASLprep (RFC 4013) ਨਾਰਮਲਾਈਜ਼ੇਸ਼ਨ ਲਾਗੂ ਕਰਦੇ ਹਨ; ਜੇ ਨਾਰਮਲਾਈਜ਼ ਕਰਨਾ ਅਸੰਭਵ ਹੋਵੇ, ਤਾਂ ਮੂਲ ਬਾਈਟਾਂ ਉੱਤੇ ਵਾਪਸ ਹੋ ਜਾਂਦਾ ਹੈ, ਜੋ PostgreSQL ਦੇ ਵਿਵਹਾਰ ਨਾਲ ਮੇਲ ਖਾਂਦਾ ਹੈ।
- `ServerExchange`: ਤਿੰਨ-ਕਦਮ ਸਰਵਰ-ਸਾਈਡ ਹੈਂਡਸ਼ੇਕ; `client_first` `server-first-message` ਵਾਪਸ ਕਰਦਾ ਹੈ, `client_final` ਪ੍ਰੂਫ਼ ਦੀ ਧਰਮਤਾ ਦੀ ਜਾਂਚ ਕਰਕੇ `server-final-message` ਵਾਪਸ ਕਰਦਾ ਹੈ।
- `ClientExchange`: ਕਲਾਈਂਟ-ਪੱਖੀ ਹੈਂਡਸ਼ੇਕ; `first`, `final_message`, `verify_server_final`।
- `md5_password`: ਪੁਰਾਣੇ PostgreSQL ਦਾ `md5(md5(password || user) || salt)` ਰੈਸਪਾਂਸ ਜਨਰੇਟ ਕਰਦਾ ਹੈ।

### ਲੌਜੀਕਲ ਰਿਪਲੀਕੇਸ਼ਨ

- `ReplMsg`: `CopyBoth` ਸਟ੍ਰਿੱਮ ਉੱਤੇ `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ਅਤੇ `HotStandbyFeedback` (`'h'`); ਐਂਕੋਡਿੰਗ ਵੇਲੇ ਬਾਹਰੀ `CopyData` ਮਾਰਕਰ ਛੁੱਟਿਆ ਜਾਂਦਾ ਹੈ, `parse` ਵੀ ਉਸਦਾ ਪੇਲੋਡ ਸਵੀਕਾਰ ਕਰਦਾ ਹੈ।
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ਅਤੇ v2 ਸਟ੍ਰਿੱਮਿੰਗ ਟ੍ਰਾਂਜ਼ੈਕਸ਼ਨ, v3 `BeginPrepare ('b')`/ਟਵੋ-ਫੇਜ਼ ਕੰਮਿਟ, ਅਤੇ v4 ਐਕਸਟੈਂਸ਼ਨ ਵਾਲੇ `StreamAbort`; `Prepare` ਅਤੇ `StreamPrepare` ਇੱਕੋ ਲੇਆਊਟ ਸਾਂਝਾ ਕਰਦੇ ਹਨ, ਦੋਵੇਂ `flag` ਨਾਲ ਸ਼ੁਰੂ ਹੁੰਦੇ ਹਨ। v2 ਤੋਂ, ਸਟ੍ਰਿੱਮਿੰਗ ਟ੍ਰਾਂਜ਼ੈਕਸ਼ਨ `xid` ਨੂੰ `Message`/`Type`/`Relation` ਮਾਰਕਰ ਬਾਈਟਾਂ ਦੇ ਤੁਰੰਤ ਬਾਅਦ ਰੱਖਦਾ ਹੈ, ਅਤੇ `parse_in_stream` ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।
- `PgOutputVersion`: `V1` ਤੋਂ `V4`; `StreamAbort` v2/v3 ਵਿੱਚ ਸਿਰਫ਼ `xid` ਅਤੇ `subxid` ਸੰਭਾਲਦਾ ਹੈ, v4 ਵਿੱਚ `abort_lsn` ਅਤੇ `abort_time` ਨਵੇਂ ਜੋੜੇ ਗਏ ਹਨ; ਐਂਕੋਡਿੰਗ ਅਤੇ ਡੀਕੋਡਿੰਗ ਚੋਖੀ ਤੌਰ ਉੱਤੇ ਵਰਜ਼ਨ ਅਨੁਸਾਰ ਲੇਆਊਟ ਚੁਣਦੇ ਹਨ।
- `TupleData`, `TupleValue`, `OldTuple`: ਚਾਰ ਕਾਲਮ-ਵੈਲੂ ਟਾਈਪਾਂ `'n'`, `'u'`, `'t'`, `'b'` ਦੀਆਂ ਫ੍ਰੇਮ ਬਾਈਟਾਂ ਦਾ ਜ਼ੀਰੋ-ਕਾਪੀ ਬੋਰੋਵ।
- `PgLsn`: `X/YYYYYYYY` ਦਾ ਹੈਕਸਡੈਸੀਮਲ ਡਿਸਪਲੇਅ ਅਤੇ ਪਾਰਸਿੰਗ; `PG_EPOCH_UNIX_MICRO` ਅਤੇ `PG_EPOCH_UNIX_DAY` 2000-01-01 ਏਪੋਖ ਦੇ ਹਿਸਾਬ ਨਾਲ ਓਫ਼ਸੈਟ ਪ੍ਰਦਾਨ ਕਰਦੇ ਹਨ।

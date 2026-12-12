# anydb_pg_proto

PostgreSQL v3 ਲਾਈਨ ਪ੍ਰੋਟੋਕੋਲ ਲਈ ਸ਼ੁੱਧ Rust ਡੀਕੋਡਰ/ਕੋਡਰ: ਫਰੰਟ- ਅਤੇ ਬੈਕਐਂਡ ਸੰਦੇਸ਼, SCRAM-SHA-256 ਦੋ-ਤਰਫ਼ਾ ਹੈਂਡਸ਼ੇਕ, `anydb_base::Datum` ਨਾਲ ਜੁੜੇ ਟੈਕਸਟ ਅਤੇ ਬਾਈਨਰੀ ਫਾਰਮੈਟ, ਅਤੇ ਲੌਜਿਕਲ ਰਿਪਲੀਕੇਸ਼ਨ ਲਈ ਲੋੜੀਂਦੇ `CopyBoth` ਅਤੇ `pgoutput` v1–v4 ਡੀਕੋਡਿੰਗ/ਕੋਡਿੰਗ।

ਇਹ ਐਸਿੰਕਰਨਾਸ ਰਨਟਾਈਮ 'ਤੇ ਨਿਰਭਰ ਨਹੀਂ ਕਰਦਾ ਅਤੇ ਕੋਈ socket ਨਹੀਂ ਰੱਖਦਾ। ਸੰਦੇਸ਼ ਸਿੱਧੇ ਪ੍ਰਾਪਤ ਬਾਈਟਾਂ ਨੂੰ ਬੋਰੋ ਕਰਦੇ ਹਨ; ਕੋਡਿੰਗ ਦਾ ਆਉਟਪੁੱਟ ਕਾਲਰ ਦੁਆਰਾ ਲਾਗੂ ਕੀਤੇ `WireBuf` ਵਿੱਚ ਲਿਖਿਆ ਜਾਂਦਾ ਹੈ, ਨੈੱਟਵਰਕ ਲੇਅਰ ਸਿੱਧੇ ਪੂਲ ਕੀਤੇ ਸੰਦੇਸ਼-ਬਲਾਕਾਂ ਵਿੱਚ ਲਿਖ ਸਕਦੀ ਹੈ ਅਤੇ ਉਸੇ ਥਾਂ 'ਤੇ ਚਾਰ-ਬਾਈਟ ਲੰਬਾਈ ਭਰ ਸਕਦੀ ਹੈ। ਫ੍ਰੈਗਮੈਂਟੇਸ਼ਨ ਅਤੇ ਪੈਕੇਟ-ਜੋੜਨ ਦੀ ਜ਼ਿੰਮੇਵਾਰੀ ਨੈੱਟਵਰਕ ਲੇਅਰ ਦੀ ਹੈ; ਇਹ crate ਕੇਵਲ ਇੱਕ ਫ੍ਰੇਮ ਦੇ ਬਾਈਟਾਂ ਦੀ ਗਿਣਤੀ ਅਤੇ ਪੈਰਾਮੀਟਰਾਂ ਦੀ ਗਿਣਤੀ ਦੀ ਜਾਂਚ ਕਰਦਾ ਹੈ।

ਐਕਸਟੈਂਡ ਕੀਤੇ ਕਵੇਰੀ ਦੇ `Parse` ਪੈਰਾਮੀਟਰ OID, `Bind` ਪੈਰਾਮੀਟਰ ਮੁੱਲ ਅਤੇ ਫਾਰਮੈਟ ਕੋਡ ਆਮ ਪੈਮਾਨੇ ਦੇ ਅੰਦਰ ਸਿੱਧੇ ਇਨਲਾਈਨ ਸਟੋਰ ਕੀਤੇ ਜਾਂਦੇ ਹਨ (8 ਪੈਰਾਮੀਟਰ, 2 ਫਾਰਮੈਟ ਕੋਡ); ਹਰੇਕ ਸੰਦੇਸ਼ ਇਨ੍ਹਾਂ ਸੂਚੀਆਂ ਲਈ ਵੱਖਰੀ ਹੀਪ ਮੈਮੋਰੀ ਐਲੋਕੇਟ ਨਹੀਂ ਕਰਦਾ। ਇਨਲਾਈਨ ਸਮਰੱਥਾ ਪਾਰ ਹੋਣ 'ਤੇ ਹੀ ਹੀਪ ਵੱਲ ਵਾਪਸ ਜਾਇਆ ਜਾਂਦਾ ਹੈ।

ਸ਼ੁਰੂਆਤੀ ਪੜਾਅ ਵਿੱਚ v3.0 ਤੋਂ v3.2 ਤੱਕ ਦਾ ਸਮਰਥਨ ਹੈ: `CancelRequest` ਅਤੇ `BackendKeyData` ਦੀ ਕੁੰਜੀ ਲੰਬਾਈ ਆਨਲਾਈਨ ਲੰਬਾਈ ਅਨੁਸਾਰ ਪਾਰਸ ਕੀਤੀ ਜਾਂਦੀ ਹੈ; v3.2 ਵਿੱਚ 4 ਤੋਂ 256 ਬਾਈਟਾਂ ਦੀ ਕੁੰਜੀ ਹੋ ਸਕਦੀ ਹੈ। `PG19_PARAMETER_STATUS` ਉਹ ਮਿਆਰੀ ਪੈਰਾਮੀਟਰ ਦਿੰਦਾ ਹੈ ਜੋ PG 19 ਦੀ ਸ਼ੁਰੂਆਤ ਪੂਰੀ ਹੋਣ ਤੋਂ ਬਾਅਦ ਵਾਪਸ ਭੇਜੇ ਜਾਣੇ ਚਾਹੀਦੇ ਹਨ।

## ਵਰਤੋਂ

### ਸੰਦੇਸ਼ ਅਤੇ ਫ੍ਰੇਮ

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // ਸ਼ੁਰੂਆਤੀ ਪੈਰਾਮੀਟਰ ਬਿਲਡਰ ਨੂੰ ਬੋਰੋ ਕਰਦੇ ਹਨ; ਕੋਡਿੰਗ ਪੂਰੀ ਹੋਣ ਤੋਂ ਪਹਿਲਾਂ ਉਨ੍ਹਾਂ ਨੂੰ ਜੀਵਿਤ ਰੱਖਣਾ ਲਾਜ਼ਮੀ ਹੈ
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // ਕਵੇਰੀ ਅਤੇ Sync ਲਗਾਤਾਰ ਦੋ ਸੰਦੇਸ਼ ਹਨ; ਪਾਰਸਰ ਉਨ੍ਹਾਂ ਨੂੰ ਬਾਈਟਾਂ ਦੇ ਇੱਕੋ ਖੰਡ ਵਿੱਚੋਂ ਕ੍ਰਮਵਾਰ ਕੱਢਦਾ ਹੈ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ਐਕਸਟੈਂਡ ਕੀਤੇ ਪੂਰਨ ਅੰਕ ਸਥਿਰ OID ਅਤੇ ਬਿਗ-ਐਂਡੀਅਨ ਬਾਈਨਰੀ ਫਾਰਮੈਟ ਦੀ ਵਰਤੋਂ ਕਰਦੇ ਹਨ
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

ਪੂਰਾ ਉਦਾਹਰਨ `examples/wire_round_trip.rs` ਵਿੱਚ ਹੈ।

ਡੀਕੋਡਿੰਗ ਦਾ ਨਤੀਜਾ ਇਨਪੁੱਟ ਬਾਈਟਾਂ ਨੂੰ ਬੋਰੋ ਕਰਦਾ ਹੈ, ਇਸ ਲਈ ਅਗਲੀ ਪਾਰਸਿੰਗ ਤੋਂ ਪਹਿਲਾਂ ਪਿਛਲੇ ਸੰਦੇਸ਼ ਨੂੰ ਛੱਡਣਾ ਪੈਂਦਾ ਹੈ।

### ਪ੍ਰਮਾਣੀਕਰਨ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ਅਸਲ ਡਿਪਲਾਇਮੈਂਟ ਵਿੱਚ verifier, pg_authid ਤੋਂ ਆਉਂਦਾ ਹੈ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ਸਥਿਰ nonce ਨਾਲ ਪੁਨਰੁਤਪਾਦਨ ਸੌਖਾ ਹੁੰਦਾ ਹੈ; ਸਰਵਰ ServerExchange::random ਵਰਤ ਸਕਦਾ ਹੈ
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

ਪੂਰਾ ਉਦਾਹਰਨ `examples/scram_handshake.rs` ਵਿੱਚ ਹੈ।

## ਇੰਟਰਫੇਸ

### ਸ਼ੁਰੂਆਤ ਅਤੇ ਫਰੰਟਐਂਡ

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` ਦਾ `secret` ਇੱਕ ਬੋਰੋ ਕੀਤਾ ਸਲਾਈਸ ਹੈ, ਜਿਸ ਦੀ ਲੰਬਾਈ 4 ਤੋਂ 256 ਬਾਈਟਾਂ ਤੱਕ ਸੀਮਿਤ ਹੈ। ਸ਼ੁਰੂਆਤੀ ਪੈਰਾਮੀਟਰ `user`, `database`, `options` ਅਤੇ `application_name` ਐਕਸੈਸਰ ਪ੍ਰਦਾਨ ਕਰਦੇ ਹਨ।
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: ਪ੍ਰੋਟੋਕੋਲ ਸੰਸਕਰਣ ਨੰਬਰ; `SslRequest { direct }` ਦਰਸਾਉਂਦਾ ਹੈ ਕਿ ਪਹਿਲਾ ਬਾਈਟ ਹੀ TLS ClientHello ਹੈ ਅਤੇ ਸਿੱਧਾ TLS ਕਨੈਕਸ਼ਨ ਹੈ।
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 ਸ਼ੁਰੂਆਤੀ ਸਮਝੌਤੇ ਦੇ ਪੈਰਾਮੀਟਰ।
- `StartupParamBuilder`: `name\0value` ਪੈਰਾਮੀਟਰ ਜੋੜੇ ਜੋੜਦਾ ਹੈ; `StartupParam` ਇਸ ਦੇ ਬਾਈਟ ਇਟਰੇਸ਼ਨ ਨੂੰ ਬੋਰੋ ਕਰਦਾ ਹੈ।
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`।
- `AuthKind`: ਚੁਣਦਾ ਹੈ ਕਿ ਸਾਂਝੇ `p` ਟੈਗ ਨੂੰ ਪਲੇਨ-ਟੈਕਸਟ/MD5 ਪਾਸਵਰਡ ਜਾਂ SASL ਰਿਸਪਾਂਸ ਵਜੋਂ ਪਾਰਸ ਕਰਨਾ ਹੈ।

### ਬੈਕਐਂਡ

- `BeMessage`: ਸਾਰੇ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`।
- `ErrorResponse`: ਪੂਰੇ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ਫੀਲਡ।
- `SqlState`: ਪੰਜ-ਬਾਈਟ SQLSTATE; ਆਮ ਸਥਿਤੀਆਂ ਲਈ ਸੰਬੰਧਿਤ ਕਾਨਸਟੈਂਟ ਪ੍ਰਦਾਨ ਕੀਤੇ ਗਏ ਹਨ; ਇਸ ਵਿੱਚ ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਟਾਈਮਆਉਟ `25P04`, ਇਨਐਕਟਿਵ ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਟਾਈਮਆਉਟ `25P03`, ਲੌਕ ਉਪਲਬਧ ਨਹੀਂ `55P03`, ਇਨਐਕਟਿਵ ਸੈਸ਼ਨ ਟਾਈਮਆਉਟ `57P05`, ਅਸਫਲ ਟ੍ਰਾਂਜੈਕਸ਼ਨ `25P02`, ਡੈੱਡਲੌਕ `40P01` ਅਤੇ ਸਰਗਰਮ ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਅੰਦਰ ਨਿਰੋਧਿਤ ਓਪਰੇਸ਼ਨ `25001` ਸ਼ਾਮਲ ਹਨ।
- `FieldDescription`: ਕਾਲਮ ਨਾਮ, ਟੇਬਲ OID, ਐਟ੍ਰਿਬਿਊਟ ਨੰਬਰ, ਟਾਈਪ OID, ਚੌੜਾਈ, ਟਾਈਪ ਮੋਡੀਫਾਇਅਰ ਅਤੇ ਫਾਰਮੈਟ; `new_array` ਇੱਕ-ਅਯਾਮੀ ਐਰੇ ਕਾਲਮ ਬਣਾਉਂਦਾ ਹੈ; ਜਦੋਂ ਐਲੀਮੈਂਟ ਟਾਈਪ ਦਾ ਕੋਈ ਐਰੇ OID ਨਾ ਹੋਵੇ ਤਾਂ `None` ਵਾਪਸ ਕਰਦਾ ਹੈ।

### ਕੋਡਿੰਗ ਅਤੇ ਸੀਮਾਵਾਂ

- `WireBuf`: ਕੋਡਿੰਗ ਟਾਰਗੇਟ ਇੰਟਰਫੇਸ; `Vec<u8>` ਡਿਫਾਲਟ ਲਾਗੂਕਰਨ ਹੈ; ਨੈੱਟਵਰਕ ਲੇਅਰ ਇਸ ਨੂੰ ਪੂਲ ਕੀਤੇ ਸੰਦੇਸ਼-ਬਲਾਕਾਂ ਲਈ ਲਾਗੂ ਕਰ ਸਕਦੀ ਹੈ, ਤਾਂ ਜੋ ਸੰਦੇਸ਼ ਸਿੱਧੇ ਸੰਦੇਸ਼-ਬਲਾਕਾਂ ਵਿੱਚ ਲਿਖੇ ਜਾ ਸਕਣ।
- `MAX_FRAME_LEN`: ਡਿਫਾਲਟ ਤੌਰ 'ਤੇ ਇੱਕ ਫ੍ਰੇਮ ਦੀ ਵੱਧ ਤੋਂ ਵੱਧ ਹੱਦ 64 MiB ਹੈ; ਨਿਰਧਾਰਤ ਲੰਬਾਈ ਇਸ ਹੱਦ ਤੋਂ ਵੱਧ ਹੋਣ 'ਤੇ ਠੁਕਰਾ ਦਿੱਤੀ ਜਾਂਦੀ ਹੈ।
- `MAX_UNAUTH_FRAME_LEN`: ਪ੍ਰਮਾਣੀਕਰਨ ਪੂਰਾ ਹੋਣ ਤੋਂ ਪਹਿਲਾਂ ਇੱਕ ਫ੍ਰੇਮ ਦੀ ਵੱਧ ਤੋਂ ਵੱਧ ਹੱਦ 16 KiB ਹੈ, ਤਾਂ ਜੋ ਅਪ੍ਰਮਾਣਿਤ ਕਨੈਕਸ਼ਨ ਬਫ਼ਰ ਨੂੰ ਵੱਡਾ ਨਾ ਕਰ ਸਕਣ।
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ਪੈਰਾਮੀਟਰਾਂ, ਨਤੀਜਾ ਕਾਲਮਾਂ ਅਤੇ ਐਰੇ ਐਲੀਮੈਂਟਾਂ ਦੀ ਗਿਣਤੀ ਦੀਆਂ ਵੱਧ ਤੋਂ ਵੱਧ ਹੱਦਾਂ।
- `MAX_SASL_METHOD`: ਇੱਕ ਪ੍ਰਮਾਣੀਕਰਨ ਅਨੁਰੋਧ ਵਿੱਚ ਘੋਸ਼ਿਤ ਕੀਤੇ ਜਾ ਸਕਣ ਵਾਲੇ SASL ਮਕੈਨਿਜ਼ਮਾਂ ਦੀ ਵੱਧ ਤੋਂ ਵੱਧ ਗਿਣਤੀ।
- `MAX_STARTUP_PACKET_LEN`: ਸਟਾਰਟਅੱਪ ਪੈਕੇਟ ਦੀ ਅਧਿਕਤਮ ਲੰਬਾਈ, PostgreSQL ਦੇ 10000 ਬਾਈਟਾਂ ਨਾਲ ਮੇਲ ਖਾਂਦੀ ਹੈ।

### ਕਿਸਮ OID ਅਤੇ Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`: ਸਕੇਲਰ OID ਅਤੇ ਐਰੇ OID ਦਾ ਇਕਸਾਰ ਮੈਪਿੰਗ; `anydb_pg_err::OidMap` ਅਤੇ `SqlType` ਨੂੰ ਸਿੱਧਾ ਮੁੜ-ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ, ਦੁਹਰਾਏ ਗਏ ਐਰੇ OID ਟੇਬਲ ਕਾਇਮ ਨਹੀਂ ਰੱਖਿਆ ਜਾਂਦਾ; `typlen` ਨਿਸ਼ਚਿਤ-ਚੌੜਾਈ ਵਾਲੀਆਂ ਕਿਸਮਾਂ ਨੂੰ ਛੁਪਾਉਂਦਾ ਹੈ, `cstring` ਲਈ `-2`, ਅਤੇ `vector` ਬਦਲਣਯੋਗ-ਲੰਬਾਈ ਹੈ।
- `DynamicOidMap`: ਕਾਪੀ ਸਟ੍ਰੀਮ ਵਿੱਚਲੇ `Type ('Y')` ਦਾ ਅਨੁਸਰਣ ਕਰਕੇ ਪਬਲਿਸ਼ਰ ਪਾਸੇ ਦੇ ਗਤੀਸ਼ੀਲ OID ਸਿੱਖਦਾ ਹੈ, ਅਤੇ OID ਜਾਂ ਕਿਸਮ-ਨਾਮ ਰਾਹੀਂ `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128` ਅਤੇ `vector` ਲਈ ਦੋ-ਦਿਸ਼ਾਵੀ ਖੋਜ ਕਰਦਾ ਹੈ।
- `encode_datum_text`、`encode_datum_binary`: ਪੂਰਨ ਅੰਕਾਂ ਲਈ `itoa` ਅਤੇ ਫਲੋਟਿੰਗ-ਪੁਆਇੰਟ ਲਈ `zmij` ਰਾਹੀਂ ਸਿੱਧਾ ਆਉਟਪੁੱਟ ਬਫ਼ਰ ਵਿੱਚ ਲਿਖਦੇ ਹਨ।
- `encode_datum_typed`: ਕਾਲਮ ਦੀ ਕਿਸਮ ਅਨੁਸਾਰ `inet` ਅਤੇ `cidr` ਦੇ ਟੈਕਸਟ ਪ੍ਰੀਫਿਕਸ ਅਤੇ ਬਾਈਨਰੀ `is_cidr` ਫਲੈਗ ਵਿੱਚ ਫ਼ਰਕ ਕਰਦਾ ਹੈ; `timestamptz` ਦੇ ਟੈਕਸਟ ਵਿੱਚ `+00` ਆਫਸੈੱਟ ਸ਼ਾਮਲ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- `DecodeBuf`: ਟੈਕਸਟ ਅਤੇ ਬਾਈਨਰੀ ਡੀਕੋਡਿੰਗ; ਟੈਕਸਟ ਅਤੇ ਬਾਈਟ-ਸਟ੍ਰਿੰਗ ਇਨਪੁੱਟ ਨੂੰ ਬੋਰੋ ਕਰਦੇ ਹਨ, ਜਦਕਿ `numeric`, ਐਸਕੇਪ ਕੀਤਾ `bytea`, `vector` ਅਤੇ ਬਾਈਨਰੀ `varbit` ਅੰਦਰੂਨੀ ਬਫ਼ਰ ਨੂੰ ਬੋਰੋ ਕਰਦੇ ਹਨ।
- `bool`、ਸਾਰੀਆਂ ਪੂਰਨ-ਅੰਕ ਚੌੜਾਈਆਂ、`float4`/`float8`、`text`、`bytea`、`uuid`、`timestamp`、`timestamptz`、`date`、`time`、`timetz`、`interval`、`vector`、`jsonb`、`pg_lsn`、`bit`/`varbit`、`inet`/`cidr` ਅਤੇ `numeric` ਨੂੰ ਓਵਰਰਾਈਟ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- `pg_lsn` ਨੂੰ `Uint8` ਵਿੱਚ ਡੀਕੋਡ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਅਤੇ `varbit` ਦੇ ਟੈਕਸਟ ਨੂੰ `Text` ਵਿੱਚ ਡੀਕੋਡ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਦੋਵੇਂ `Datum` ਵਿੱਚ ਆਪ-ਵੱਖਰੇ ਵੇਰੀਐਂਟ ਵਜੋਂ ਨਹੀਂ ਹਨ।
- `timestamp` ਦਾ `infinity` ਅਤੇ ਬਹੁ-ਅਯਾਮੀ ਐਰੇ `Datum` ਦੀ ਪ੍ਰਗਟਾਵਾ ਸੀਮਾ ਵਿੱਚ ਨਹੀਂ ਆਉਂਦੇ, ਇਸ ਲਈ `Unsupported` ਤਰੁੱਟੀ ਵਾਪਸ ਕੀਤੀ ਜਾਂਦੀ ਹੈ।
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`: ਇਕ-ਅਯਾਮੀ ਐਰੇ ਦੇ ਟੈਕਸਟ ਅਤੇ ਬਾਈਨਰੀ ਫਾਰਮੈਟ; ਹਰ ਤੱਤ ਨੂੰ ਉਸਦੀ ਘੋਸ਼ਿਤ ਕਿਸਮ ਅਨੁਸਾਰ ਕੋਡ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- `encode_record_binary`、`decode_record_binary`: ਅਣਵਿੰਦਾ ਕੰਪਾਊਂਡ `record` (OID 2249) ਦੀ ਬਾਈਨਰੀ ਫੀਲਡ ਲੜੀ; ਫੀਲਡ ਪੇਲੋਡ ਨੂੰ ਉਸਦੀ ਆਪਣੀ ਕਿਸਮ ਅਨੁਸਾਰ ਜਿਵੇਂ-ਦਾ-ਵਿਵੇਕ ਰੱਖਿਆ ਜਾਂਦਾ ਹੈ, ਅਤੇ `text[]` ਵਰਗੇ ਐਰੇ ਨੇਸਟ ਕੀਤੇ ਜਾ ਸਕਦੇ ਹਨ।
- `encode_record_array_binary`、`decode_record_array_binary`: `_record` ਐਰੇ (OID 2287) ਦੀ ਬਾਈਨਰੀ ਆਉਣ-ਜਾਣ ਪ੍ਰਕਿਰਿਆ; ਐਰੇ ਹੈੱਡਰ ਅਤੇ ਹਰ ਤੱਤ ਦੀ ਲੰਬਾਈ ਨੂੰ ਇਕਸਾਰ ਰੂਪ ਵਿੱਚ ਨਿਸ਼ਚਿਤ-ਲੰਬਾਈ ਵਾਲੀ ਸੰਰਚਨਾ ਰਾਹੀਂ ਵਿਸ਼ਲੇਸ਼ਣ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`: `zerocopy` ਨਿਸ਼ਚਿਤ-ਲੰਬਾਈ ਵਾਲੀਆਂ ਸੰਰਚਨਾਵਾਂ, ਜੋ ਬਿਗ-ਐਂਡੀਅਨ `I32`/`U32` ਦੀ ਵਰਤੋਂ ਕਰਦੀਆਂ ਹਨ; ਐਰੇ ਅਤੇ ਕੰਪਾਊਂਡ ਰਿਕਾਰਡ ਦੇ ਪ੍ਰੀਫਿਕਸ ਨੂੰ ਹੁਣ ਬਾਈਟ ਆਫਸੈੱਟ ਅਨੁਸਾਰ ਹੱਥੀਂ ਸਲਾਈਸ ਨਹੀਂ ਕੀਤਾ ਜਾਂਦਾ।
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`: `record`、`_record` ਅਤੇ `unknown` ਦੇ ਮਿਆਰੀ OID ਸਥਿਰਾਂਕ; `unknown` ਪੈਰਾਮੀਟਰ ਨੂੰ ਟੈਕਸਟ ਅਤੇ ਬਾਈਨਰੀ ਦੋਵਾਂ ਫਾਰਮੈਟਾਂ ਵਿੱਚ ਟੈਕਸਟ ਵਜੋਂ ਬੰਡਲ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।

### SCRAM ਅਤੇ MD5

- `ServerSecret`: `SCRAM-SHA-256$<ਮੁਕਾਵਲਾ ਸੰਖਿਆ>:<ਲਵਾਂਗ>$<StoredKey>:<ServerKey>` ਨੂੰ ਵਿਸ਼ਲੇਸ਼ਣ, ਬਣਾਉਣ ਅਤੇ ਆਉਟਪੁੱਟ ਕਰਦਾ ਹੈ।
- ਕਲਾਇੰਟ ਅਤੇ ਸਰਵਰ PBKDF2 ਤੋਂ ਪਹਿਲਾਂ ਪਾਸਵਰਡ ਉੱਤੇ SASLprep (RFC 4013) ਲਾਗੂ ਕਰਦੇ ਹਨ; ਜਦੋਂ ਨਾਰਮਲਾਈਜ਼ੇਸ਼ਨ ਸੰਭਵ ਨਾ ਹੋਵੇ, ਤਾਂ ਮੂਲ ਬਾਈਟਾਂ ਉੱਤੇ ਵਾਪਸ ਆਉਂਦੇ ਹਨ, PostgreSQL ਨਾਲ ਮੇਲ ਖਾਂਦਾ ਹੈ।
- `ServerExchange`: ਸਰਵਰ ਦਾ ਤਿੰਨ-ਪੜਾਵੀ ਹੈਂਡਸ਼ੇਕ; `client_first` `server-first-message` ਵਾਪਸ ਕਰਦਾ ਹੈ, ਅਤੇ `client_final` ਪ੍ਰਮਾਣ ਦੀ ਜਾਂਚ ਕਰਕੇ `server-final-message` ਵਾਪਸ ਕਰਦਾ ਹੈ।
- `ClientExchange`: ਕਲਾਇੰਟ ਦਾ ਹੈਂਡਸ਼ੇਕ; `first`、`final_message`、`verify_server_final`।
- `md5_password`: PostgreSQL ਦਾ ਪੁਰਾਣਾ `md5(md5(password || user) || salt)` ਰਿਸਪਾਂਸ ਬਣਾਉਂਦਾ ਹੈ।

### ਲੌਜਿਕਲ ਰਿਪਲੀਕੇਸ਼ਨ

- `ReplMsg`: `CopyBoth` ਸਟ੍ਰੀਮ ਉੱਤੇ `XLogData` (`'w'`)、`PrimaryKeepalive` (`'k'`)、`StandbyStatusUpdate` (`'r'`) ਅਤੇ `HotStandbyFeedback` (`'h'`); ਕੋਡਿੰਗ ਵੇਲੇ ਬਾਹਰੀ `CopyData` ਟੈਗ ਨਹੀਂ ਲਾਇਆ ਜਾਂਦਾ, ਅਤੇ `parse` ਵੀ ਇਸਦਾ ਪੇਲੋਡ ਸਿੱਧਾ ਲੈਂਦਾ ਹੈ।
- `PgOutputMsg`: `Begin`、`Commit`、`Origin`、`Message ('M')`、`Type`、`Relation`、`Insert`、`Update`、`Delete`、`Truncate`, ਨਾਲ ਹੀ v2 ਸਟ੍ਰੀਮਡ ਟ੍ਰਾਂਜੈਕਸ਼ਨ, v3 `BeginPrepare ('b')`/ਦੋ-ਪੜਾਵੀ ਟ੍ਰਾਂਜੈਕਸ਼ਨ ਅਤੇ v4 ਵਿਸਤਾਰ `StreamAbort`; `Prepare` ਅਤੇ `StreamPrepare` ਦਾ ਲੇਆਉਟ ਇਕਸਾਰ ਹੈ ਅਤੇ ਦੋਵੇਂ `flag` ਨਾਲ ਸ਼ੁਰੂ ਹੁੰਦੇ ਹਨ। v2 ਤੋਂ ਸਟ੍ਰੀਮਡ ਟ੍ਰਾਂਜੈਕਸ਼ਨ `Message`/`Type`/`Relation` ਟੈਗ ਬਾਈਟਾਂ ਦੇ ਤੁਰੰਤ ਬਾਅਦ `xid` ਰੱਖਦੇ ਹਨ ਅਤੇ `parse_in_stream` ਵੀ ਪ੍ਰਦਾਨ ਕਰਦੇ ਹਨ।
- `PgOutputVersion`: `V1` ਤੋਂ `V4` ਤੱਕ; v2/v3 ਵਿੱਚ `StreamAbort` ਵਿੱਚ ਕੇਵਲ `xid` ਅਤੇ `subxid` ਹੁੰਦੇ ਹਨ, ਜਦਕਿ v4 ਵਿੱਚ `abort_lsn` ਅਤੇ `abort_time` ਵੀ ਸ਼ਾਮਲ ਹੁੰਦੇ ਹਨ; ਕੋਡਿੰਗ ਅਤੇ ਡੀਕੋਡਿੰਗ ਲੇਆਉਟ ਨੂੰ ਸਖ਼ਤੀ ਨਾਲ ਵਰਜ਼ਨ ਅਨੁਸਾਰ ਚੁਣਦੇ ਹਨ।
- `TupleData`、`TupleValue`、`OldTuple`：`'n'`、`'u'`、`'t'`、`'b'` ਚਾਰ ਕਿਸਮ ਦੇ ਕਾਲਮ ਮੁੱਲ ਜ਼ੀਰੋ-ਕਾਪੀ ਉਭਾਰ ਨਾਲ ਫਰੇਮ ਬਾਈਟ ਲੈਂਦੇ ਹਨ।
- `PgLsn`：`X/YYYYYYYY` ਹੈਕਸਾਡੈਸਿਮਲ ਪ੍ਰਦਰਸ਼ਨ ਅਤੇ ਵਿਸ਼ਲੇਸ਼ਣ；`PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` 2000-01-01 ਯੁੱਗ-ਆਫ਼ਸੈੱਟ ਦਿੰਦੇ ਹਨ।

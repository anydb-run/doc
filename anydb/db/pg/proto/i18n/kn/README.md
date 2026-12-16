# anydb_pg_proto

PostgreSQL v3 wire protocol ಅಗೆ Pure Rust codec: front-end ಮತ್ತು back-end ಸಂದೇಶಗಳು, ದ್ವಿಮಾರ್ಗೀಯ SCRAM-SHA-256 ಹ್ಯಾಂಡ್‌ಶೇಕ್, `anydb_base::Datum` ಜೊತೆಗೆ ಸಂವಹನ ಮಾಡುವ ಪಠ್ಯ ಮತ್ತು ಬೈನರಿ ಫಾರ್ಮ್ಯಾಟ್‌ಗಳು, ಹಾಗೂ logical replication ಆಗಿ `CopyBoth` ಮತ್ತು `pgoutput` v1–v4 codecಗಳು.

async runtime ಅವಲಂಭನೆ ಇಲ್ಲ, socket ಮಾಲಿಕತ್ವ ಇಲ್ಲ. ಸಂದೇಶಗಳು ಪಡೆದ ಬೈಟ್‌ಗಳನ್ನು ನೇರವಾಗಿ borrow ಮಾಡುತ್ತವೆ; encoding ಕಾಲ್ ಮಾಡಿದವರು ಅನುಷ್ಠಾನಿಸಿದ `WireBuf` ಗೆ ಬರೆಯುತ್ತದೆ, ಇದನ್ನು network layer ಪೂಲ್ ಆದ send buffers ನಲ್ಲಿ ನೇರವಾಗಿ ಬರೆಯಬಲ್ಲದು ಮತ್ತು ನಾಲ್ಕು-ಬೈಟ್ length ಅನ್ನು ಸ್ಥಳದಲ್ಲಿ backfill ಮಾಡಬಲ್ಲದು. Framing ಮತ್ತು coalescing ಅನ್ನು network layer ನಿರ್ವಹಿಸುತ್ತದೆ; ಈ crate ಕೇವಲ per-frame ಬೈಟ್ ಎಣಿಕೆ ಮತ್ತು parameter ಎಣಿಕೆಗಳನ್ನು ಮಾನ್ಯಗೊಳಿಸುತ್ತದೆ.

Extended queries ಗಾಗಿ, `Parse` parameter OIDs, `Bind` parameter values, ಮತ್ತು format codes ಸಾಮಾನ್ಯ ಗಾತ್ರದವರೆಗೆ (8 parameters, 2 format codes) inline ಆಗಿ ಸಂಗ್ರಹಿಸಲ್ಪಡುತ್ತವೆ; ಈ ಪಟ್ಟಿಗಳಿಗೆ per-message heap allocation ಮಾಡಲಾಗುವುದಿಲ್ಲ. Inline capacity ಮೀರಿದಾಗ ಮಾತ್ರ heap allocation ಆರಂಭವಾಗುತ್ತದೆ.

Startup phase v3.0 ರಿಂದ v3.2 ವರೆಗೆ ಬೆಂಬಲಿಸುತ್ತದೆ: `CancelRequest` ಮತ್ತು `BackendKeyData` ಗೆ key length on-wire length ನಿಂದ parsed ಆಗುತ್ತದೆ, ಮತ್ತು v3.2 4 ರಿಂದ 256 ಬೈಟ್‌ಗಳ key ಗಳನ್ನು ಹೊತ್ತುಹೋಗಬಲ್ಲದು. `PG19_PARAMETER_STATUS` ಒಂದು standard parameters ಪಟ್ಟಿ ನೀಡುತ್ತದೆ, ಇವುಗಳನ್ನು server PG 19 startup ಪೂರ್ಣಗೊಳಿಸಿದ ನಂತರ report ಮಾಡಬೇಕು.

## ಬಳಕೆ

### ಸಂದೇಶಗಳು ಮತ್ತು Frames

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Startup params builder ಒಂದರಿಂದ borrow ಮಾಡುತ್ತವೆ; encoding ಪೂರ್ಣಗೊಳ್ಳುವವರೆಗೆ ಅವು ಜೀವಂತವಾಗಿರಬೇಕು
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ಮತ್ತು Sync ಎರಡು ಪಕ್ಕಾಸಂದೇಶಗಳು; parser ಅವುಗಳನ್ನು ಅದೇ byte slice ದಿಂದ ಸುರುಳಿಸುನಿರ್ಮಿತವಾಗಿ extract ಮಾಡುತ್ತದೆ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ಬಿಗುಳಿಸಿದ ಪೂರ್ಣಾಂಕಗಳು ಸ್ಥಿರ OID ಮತ್ತು ಬಿಗ್-ಎಂಡಿಯನ್ ಬೈನರಿ ಫಾರ್ಮೇಟ್ ಅನ್ನು ಬಳಸುತ್ತವೆ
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

ಪೂರ್ಣ ಉದಾಹರಣೆಗಾಗಿ `examples/wire_round_trip.rs` ನೋಡಿ.

ಬಿ-ಎನ್ಕೋಡ್ ಮಾಡಿದ ಫಲಿತಾಂಶಗಳು ಇನ್‌ಪುಟ್ ಬೈಟ್‌ಗಳಿಂದ ಆಧಾರಿತವಾಗಿರುತ್ತವೆ, ಆದ್ದರಿಂದ ಮುಂದಿನ ಪ್ಯಾರ್ಸ್ ಮಾಡುವಿಕೆಯ ಮೊದಲು ಮುಂಚಿನ ಸಂದೇಶವನ್ನು ತೊಯ್ದುಬಿಡಬೇಕು.

### ಅನ್ವೈತೀಕರಣ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ಪ್ರೊಡಕ್ಷನ್‌ನಲ್ಲಿ, ಪರಿಶೀಲಕ pg_authid ಇಂದ ಬರುತ್ತದೆ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ಒಂದು ಥೇರವಾದ ನಾನ್ಸ್‌ಸೆ ಇದನ್ನು ಪುನರೂತ್ಪಾದಿಸಲು ಸಹಾಯ ಮಾಡುತ್ತದೆ; ಸರ್ವರ್‌ಗಳು ServerExchange::random ಗೆ ಬದಲಾಯಿಸಬಹುದು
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

ಪೂರ್ಣ ಉದಾಹರಣೆಗಾಗಿ `examples/scram_handshake.rs` ನೋಡಿ.

## API

### ಪ್ರಾರಂಭ ಮತ್ತು ಮುಂಗಾಲ

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` ಒಳಗಿನ `secret` ಎಂಬುದು ಆಧಾರಿತ ಸ್ಲೈಸ್ ಆಗಿದ್ದು, ಅದರ ಉದ್ದದ ಮಿತಿ 4 ರಿಂದ 256 ಬೈಟ್‌ಗಳು. ಪ್ರಾರಂಭ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು `user`, `database`, `options`, ಮತ್ತು `application_name` ಗಳನ್ನು ಹೊರಹಾಕುತ್ತವೆ.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: ಪ್ರೋಟೋಕಾಲ್ ಆವೃತ್ತಿ ಸಂಖ್ಯೆಗಳು; `SslRequest { direct }` ಮೊದಲ ಬೈಟ್ TLS ClientHello ಆಗಿರುವ ನೇರ TLS ಸಂಪರ್ಕವನ್ನು ಸೂಚಿಸುತ್ತದೆ.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 ಪ್ರಾರಂಭ ಮುಖಾಂತ್ಯ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು.
- `StartupParamBuilder`: `name\0value` ಪ್ಯಾರಾಮೀಟರ್ ಜೋಡಿಗಳನ್ನು ಸಂಯೋಜಿಸುತ್ತದೆ; `StartupParam` ಅದರ ಬೈಟ್ ಇಟರೇಟರ್‌ನನ್ನು ಆಧರಿಸುತ್ತದೆ.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: ಅಂಷಿತ `p` ಛಾಯೆ ಅನ್ನು ಸರಳ/MD5 ಪಾಸ್‌ವರ್ಡ್ ಆಗಿಯೋ ಅಥವಾ SASL ಉತ್ತರವಾಗಿ ಪ್ಯಾರ್ಸ್ ಮಾಡಬೇಕೆಂದು ಆಯ್ಕೆ ಮಾಡುತ್ತದೆ.

### ಹಿಂದಿನ ಕೆಲಸ

- `BeMessage`: ಎಲ್ಲಾ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ಎಲ್ಲಾ ಕ್ಷೇತ್ರಗಳ ಪೂರ್ಣ ಬೆಂಬಲ.
- `SqlState`: ಐದು-ಬೈಟ್ SQLSTATE; ಸಾಮಾನ್ಯ ಸ್ಥಿತಿಗಳನ್ನು ಸಂಬಂಧಿತ ಸ್ಥಿರಾಂಕಗಳಾಗಿ ಲಭ್ಯ; ಟ್ರಾನ್ಸಾಕ್ಷನ್ ಸಮಯ ಮಿತಿ `25P04`, ಟ್ರಾನ್ಸಾಕ್ಷನ್‌ನಲ್ಲಿ ಬೀಗಿಡಿರುವ ಸಮಯ ಮಿತಿ `25P03`, ಲಾಕ್ ಲಭ್ಯವಿಲ್ಲ `55P03`, ಬೀಗಿಡಿರುವ ಸೆಷನ್ ಸಮಯ ಮಿತಿ `57P05`, ಫೇಲ್ ಆದ ಟ್ರಾನ್ಸಾಕ್ಷನ್ `25P02`, ಡೆಡ್‌ಲಾಕ್ `40P01`, ಮತ್ತು ಸಕ್ರಿಯ ಟ್ರಾನ್ಸಾಕ್ಷನ್‌ನಲ್ಲಿ ಅನುಮತಿಸದ ಕಾರ್ಯ `25001`.
- `FieldDescription`: ಕಾಲಂ ಹೆಸರು, ಟೇಬಲ್ OID, ಅಟ್ರಿಬ್ಯೂಟ್ ಸಂಖ್ಯೆ, ಟೈಪ್ OID, ದೇಟೆ, ಟೈಪ್ ಮೋಡಿಫಯರ್, ಮತ್ತು ಫಾರ್ಮಾಟ್; `new_array` ಒಂದು-ಪ್ರಮಾಣದ ಆ್ಯರೇ ಕಾಲಂ ತಯಾರಿಸುತ್ತದೆ, ಅಂಶ ಟೈಪ್‌ಗೆ ಆ್ಯರೇ OID ಇಲ್ಲದಿದ್ದಾಗ `None` ಹಿಂತಿರುಗಿಸುತ್ತದೆ.

### ಕೋಡಿಂಗ್ ಮತ್ತು ಮಿತಿಗಳು

- `WireBuf`: ಕೋಡಿಂಗ್ ಗುರಿ ಇಂಟರ್ಫೇಸ್; `Vec<u8>` ಅನ್ನು ಗುರುತರಿತ ಅಡ್ಗಡ್ಕೆಯಾಗಿಡಲಾಗಿದೆ; ನೆಟ್‌ವರ್ಕ್ ಪದ್ಧತಿಯು ಪೂಲ್ ಮಾಡಲಾದ ಸೆಂಡ್ ಬಫರ್‌ಗಳಿಗೆ ಇದನ್ನು ಅಡ್ಗಡ್ಕಿಸಬಹುದು, ಸಂದೇಶಗಳನ್ನು ನೇರವಾಗಿ ಬಫರ್‌ಗೆ ಬರೆಯಲು.
- `MAX_FRAME_LEN`: ಪ್ರತಿ-ಫ್ರೇಮ್ ಗುರುತರಿತ ಮಿತಿ 64 MiB; ಈ ಮಿತಿಯನ್ನು ಮೀರುವ ಸೂಚಿತ ಉದ್ದವನ್ನು ತಿರಸ್ಕರಿಸಲಾಗುತ್ತದೆ.
- `MAX_UNAUTH_FRAME_LEN`: ಅಧಿಕೃತೀಕರಣ ಪೂರ್ಣಗೊಳ್ಳುವವರೆಗೆ ಪ್ರತಿ-ಫ್ರೇಮ್ ಮಿತಿ 16 KiB; ಅಧಿಕೃತೀಕರಿಸಿಲ್ಲದ ಸಂಪರ್ಕಗಳು ಬಫರ್ ಬಳಕೆಯನ್ನು ಹೆಚ್ಚಿಸದಂತೆ ತಡೆಯುತ್ತದೆ.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ಪ್ಯಾರಾಮೀಟರ್ ಸಂಖ್ಯೆ, ಫಲಿತಾಂಶ ಸ್ತಂಭ ಸಂಖ್ಯೆ ಮತ್ತು ಅರೇ ಅಂಶಗಳ ಸಂಖ್ಯೆಯ ಮಿತಿಗಳು.
- `MAX_SASL_METHOD`: ಒಂದೇ ಅಧಿಕೃತೀಕರಣ ವಿನಂತಿಯಲ್ಲಿ ಘೋಷಿಸಲಾದ SASL ಯಂತ್ರಗಳ ಸಂಖ್ಯೆಯ ಮಿತಿ.
- `MAX_STARTUP_PACKET_LEN`: ಗರಿಷ್ಠ ಸ್ಟಾರ್ಟ್‌ಅಪ್ ಪ್ಯಾಕೆಟ್ ಗಾತ್ರ, PostgreSQL ನ 10000 ಬೈಟ್‌ಗಳಿಗೆ ಹೊಂದಿಕೊಳ್ಳುತ್ತದೆ.

### ಟೈಪ್ OIDs ಮತ್ತು Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ಸ್ಕ್ಯಾಲರ್ ಮತ್ತು ಅರೇ OIDs ನಡುವಿನ ಏಕೀಕೃತ ಮ್ಯಾಪಿಂಗ್; ಪ್ರತ್ಯೇಕ ಅರೇ OID ಪಟ್ಟಿ ಇಡದೆ `anydb_pg_err::OidMap` ಮತ್ತು `SqlType` ಅನ್ನು ನೇರವಾಗಿ ಮರುಬಳಕೆ ಮಾಡಿಕೊಳ್ಳಲಾಗಿದೆ; `typlen` ಸ್ಥಿರ-ಅಗಲದ ಟೈಪ್‌ಗಳನ್ನು ಒಳಗೊಂಡಿದೆ, `cstring` ಮೌಲ್ಯ `-2`, `vector` ಒಲವು-ದೈರ್ಘ್ಯ.
- `DynamicOidMap`: ರಿಪ್ಲಿಕೇಶನ್ ಪ್ರವಾಹದಲ್ಲಿರುವ `Type ('Y')` ಆಧಾರದ ಮೇಲೆ ಪ್ರಕಾಶಕನಿಂದ ಡೈನಾಮಿಕ್ OIDs ಗುರುತಿಸುತ್ತದೆ; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ಮತ್ತು `vector` ಗೆ OID ಅಥವಾ ಟೈಪ್ ಹೆಸರಿಂದ ದ್ವಿಮುಖ ಹುಡುಕಾಟವನ್ನು ಬೆಂಬಲಿಸುತ್ತದೆ.
- `encode_datum_text`, `encode_datum_binary`: ಪೂರ್ಣಸಂಖ್ಯೆಗಳನ್ನು `itoa` ಮೂಲಕ ಮತ್ತು ದಶಮಾಂಶ ಸಂಖ್ಯೆಗಳನ್ನು `zmij` ಮೂಲಕ ನೇರವಾಗಿ ಔಟ್‌ಪುಟ್ ಬಫರ್‌ಗೆ ಬರೆಯಲಾಗುತ್ತದೆ.
- `encode_datum_typed`: ಕಾಲಮ್ ಪ್ರಕಾರಕ್ಕೆ ಆಧಾರವಾಗಿ `inet` ಮತ್ತು `cidr` ನಡುವೆ ಟೆಕ್ಸ್ಟ್ ಪ್ರಿಫಿಕ್ಸ್ ಮತ್ತು ಬೈನರಿ `is_cidr` ಫ್ಲ್ಯಾಗ್ ಅನ್ನು ವ್ಯತ್ಯಾಸಪಡಿಸುತ್ತದೆ; `timestamptz` ಟೆಕ್ಸ್ಟ್‌ಗೆ `+00` ಆಫ್‌ಸೆಟ್ ಅನ್ನು ಸೇರಿಸುತ್ತದೆ.
- `DecodeBuf`: ಟೆಕ್ಸ್ಟ್ ಮತ್ತು ಬೈನರಿ ಡಿಕೋಡಿಂಗ್; ಟೆಕ್ಸ್ಟ್ ಮತ್ತು ಬೈಟ್ ಸ್ಟ್ರಿಂಗ್‌ಗಳು ಇನ್‌ಪುಟ್‌ನಿಂದ ಸಾಲಾಗಿ ತೆಗೆದುಕೊಳ್ಳುತ್ತವೆ, ಆದರೆ `numeric`, ಏಸ್‌ಕ್ಯಾಪ್ ಮಾಡಿದ `bytea`, `vector`, ಮತ್ತು ಬೈನರಿ `varbit` ಒಂದು ಒಳಗಿನ ಬಫರ್‌ನಿಂದ ಸಾಲಾಗಿ ತೆಗೆದುಕೊಳ್ಳುತ್ತವೆ.
- `bool`, ಎಲ್ಲಾ ಪೂರ್ಣಸಂಖ್ಯೆ ಅಗಲಗಳು, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, ಮತ್ತು `numeric` — ಇವೆಲ್ಲವನ್ನೂ ಆವರಿಸುತ್ತದೆ.
- `pg_lsn` ಡಿಕೋಡ್ ಆಗಿ `Uint8` ಆಗುತ್ತದೆ ಮತ್ತು `varbit` ಟೆಕ್ಸ್ಟ್ ಡಿಕೋಡ್ ಆಗಿ `Text` ಆಗುತ್ತದೆ; `Datum` ನಲ್ಲಿ ಇವುಗಳಿಗಾಗಿ ವಿಶಿಷ್ಟ ವೇರಿಯಂಟ್ ಇಲ್ಲ.
- `timestamp` ಗೆ `infinity` ಮತ್ತು ಬಹು-ಆಯಾಮದ ಅರೇಗಳು `Datum` ನ ವ್ಯಕ್ತಪಡಿಸಬಲ್ಲ ವ್ಯಾಪ್ತಿಯ ಮೀತು; `Unsupported` ದೋಷವನ್ನು ಪರಿಹರಿಸಲಾಗುತ್ತದೆ.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ಒಂದು-ಆಯಾಮದ ಅರೇಗಳಿಗೆ ಟೆಕ್ಸ್ಟ್ ಮತ್ತು ಬೈನರಿ ಸೂತ್ರಗಳು; ಪ್ರತಿಯೊಂದು ಅಂಶವನ್ನು ಅದರ ಘೋಷಿತ ಪ್ರಕಾರದ ಪ್ರಕಾರ ಎಂಕೋಡ್ ಮಾಡಲಾಗುತ್ತದೆ.
- `encode_record_binary`, `decode_record_binary`: ಹೆಸರಾಂತು ಇಲ್ಲದ ಸಂಯುಕ್ತ `record` (OID 2249) ಗೆ ಬೈನರಿ ಫೀಲ್ಡ್ ಕ್ರಮ; ಫೀಲ್ಡ್ ಪೇಲೋಡ್‌ಗಳನ್ನು ಅವುಗಳ ವಿವಿಧ ಪ್ರಕಾರಗಳ ಪ್ರಕಾರ ಮೂಲ ರೂಪದಲ್ಲಿಯೇ ಇರಿಸಲಾಗುತ್ತದೆ, ಮತ್ತು `text[]` ಸೇರಿದಂತೆ ಅರೇಗಳು ನೆಸ್ಟೆಡ್ ಆಗಿರಬಹುದು.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` ಅರೇಗಳಿಗೆ (OID 2287) ಬೈನರಿ ರೌಂಡ್-ಟ್ರಿಪ್; ಅರೇ ಹೆಡರ್ ಮತ್ತು ಪ್ರತಿ ಅಂಶದ ಉದ್ದವನ್ನು ಒಂದು ಖಚಿತ-ಅಳತೆಯ ಸ್ಟ್ರಕ್ಟ್ ಮೂಲಕ ಸಮಾನವಾಗಿ ಪಾರ್ಸ್ ಮಾಡಲಾಗುತ್ತದೆ.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: ಬಿಗ್-ಎಂಡಿಯನ್ `I32`/`U32` ಬಳಸುವ `zerocopy` ಖಚಿತ-ಅಳತೆಯ ಸ್ಟ್ರಕ್ಟ್‌ಗಳು; ಅರೇ ಮತ್ತು ಸಂಯುಕ್ತ-ರೆಕಾರ್ಡ್ ಪ್ರಿಫಿಕ್ಸ್‌ಗಳನ್ನು ಇನ್ನೂ ಕೈಯಿತ್ತು ಬೈಟ್ ಆಫ್‌ಸೆಟ್ ಮೂಲಕ ಸ್ಲೈಸ್ ಮಾಡಲಾಗುವುದಿಲ್ಲ.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record`, ಮತ್ತು `unknown` ಗೆ ಮಾನದಂಡ OID ಸ್ಥಿರಾಂಕಗಳು; `unknown` ಪಾರಾಮೀಟರ್‌ಗಳನ್ನು ಟೆಕ್ಸ್ಟ್ ಮತ್ತು ಬೈನರಿ ಸೂತ್ರಗಳೆರಡರಲ್ಲೂ ಟೆಕ್ಸ್ಟ್ ಆಗಿ ಬೈಂಡ್ ಮಾಡಲಾಗುತ್ತದೆ.

### SCRAM ಮತ್ತು MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` ಅನ್ನು ಪಾರ್ಸ್, ಜನರೇಟ್, ಮತ್ತು ಹೊರತೆಗೆಯಿರಿ.
- ಗ್ರಾಹಕ ಮತ್ತು ಸರ್ವರ್ ಎರಡೂ PBKDF2 ಗೆ ಮುನ್ನ ಪಾಸ್‌ವರ್ಡ್‌ಗೆ SASLprep (RFC 4013) ಅನ್ನು ಅನ್ವಯಿಸುತ್ತವೆ; ನಾರ್ಮಲೈಸೇಶನ್ ಸಾಧ್ಯವಿಲ್ಲದಿದ್ದರೆ ಕಚ್ಚಾ ಬೈಟ್‌ಗಳಿಗೆ ಮರಳಲಾಗುತ್ತದೆ, ಇದು PostgreSQL ಗೆ ಸಮವಾಗಿದೆ.
- `ServerExchange`: ಮೂರು ಹಂತದ ಸರ್ವರ್-ಪಾರ್ಶ್ ಹ್ಯಾಂಡ್‌ಶೇಕ್; `client_first` `server-first-message` ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ, `client_final` ಪುರಾವೆಯನ್ನು ಪರಿಶೀಲಿಸಿ `server-final-message` ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ.
- `ClientExchange`: ಗ್ರಾಹಕ-ಪಾರ್ಶ್ ಹ್ಯಾಂಡ್‌ಶೇಕ್; `first`, `final_message`, `verify_server_final`.
- `md5_password`: legacy PostgreSQL `md5(md5(password || user) || salt)` ಪ್ರತಿಕ್ರಿಯೆಯನ್ನು ಉತ್ಪಾದಿಸುತ್ತದೆ.

### ಲಾಜಿಕಲ್ ಪುನರ್ಮುದ್ರಣ

- `ReplMsg`: `CopyBoth` ಸ್ಟ್ರೀಮ್‌ನಲ್ಲಿ `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), ಮತ್ತು `HotStandbyFeedback` (`'h'`); encoding ಹೊರಗಿನ `CopyData` ಚಿಹ್ನೆಯನ್ನು ತೆಗೆದುಹಾಕುತ್ತದೆ, ಮತ್ತು `parse` ಹೀಗೇ ಪೇಲೋಡ್ ಅನ್ನು ಸ್ವೀಕರಿಸುತ್ತದೆ.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ಇವುಗಳೊಂದಿಗೆ v2 streaming transactions, v3 `BeginPrepare ('b')`/two-phase, ಮತ್ತು v4-extended `StreamAbort`; `Prepare` ಮತ್ತು `StreamPrepare` ಒಂದೇ layout ಹಂಚಿಕೊಳ್ಳುತ್ತವೆ, ಎರಡೂ `flag` ಜೊತೆಗೆ ಪ್ರಾರಂಭವಾಗುತ್ತವೆ. v2 ಇಂದ ಮುಂದೆ, streaming transactions `Message`/`Type`/`Relation` marker byte ನ ನಂತರ ಸ್ವಲ್ಪ ಸ್ಥಾನದಲ್ಲಿ `xid` ಅನ್ನುಿರಿಸುತ್ತವೆ, ಮತ್ತು `parse_in_stream` ಲಭ್ಯವಿದೆ.
- `PgOutputVersion`: `V1` ನಿಂದ `V4` ವರೆಗೆ; `StreamAbort` v2/v3 ನಲ್ಲಿ `xid` ಮತ್ತು `subxid` ಮಾತ್ರ ಒಯ್ಯುತ್ತದೆ, v4 `abort_lsn` ಮತ್ತು `abort_time` ಸೇರಿಸುತ್ತದೆ; encoding ಮತ್ತು decoding ಪ್ರತಿ version ಕ್ಕೆ layout ಅನ್ನು ನಿಖರವಾಗಿ ಆಯ್ಕೆಮಾಡುತ್ತದೆ.
- `TupleData`, `TupleValue`, `OldTuple`: ನಾಲ್ಕು column value types `'n'`, `'u'`, `'t'`, `'b'` ಗಾಗಿ frame bytes ನ zero-copy ಸಾಲ.
- `PgLsn`: `X/YYYYYYYY` ನ hexadecimal display ಮತ್ತು parsing; `PG_EPOCH_UNIX_MICRO` ಮತ್ತು `PG_EPOCH_UNIX_DAY` 2000-01-01 epoch ನಿಂದ offsets ನೀಡುತ್ತವೆ.

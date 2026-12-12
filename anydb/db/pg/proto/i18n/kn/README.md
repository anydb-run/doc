# anydb_pg_proto

PostgreSQL v3 ಸ್ಟಾರ್ ಪ್ರೋಟೋಕಾಲ್‌ಗಾಗಿ ಶುದ್ಧ Rust ಏಕೋಡಿರ್/ಡಿಕೋಡಿರ್: ಫ್ರಂಟ್‌ಎಂಡ್/ಬ್ಯಾಕ್‌ಎಂಡ್ ಸಂದೇಶಗಳು, SCRAM-SHA-256 ದ್ವಿಮುಖ ಹ್ಯಾಂಡ್‌ಶೇಕ್, `anydb_base::Datum` ಜೊತೆ ಸಂಪರ್ಕಿಸುವ ಪಠ್ಯ ಮತ್ತು ದ್ವಿಮಾನ ರೂಪಗಳು, ಹಾಗೂ ಲಾಜಿಕಲ್ ರೆಪ್ಲಿಕೇಶನ್‌ಗೆ ಅಗತ್ಯವಿರುವ `CopyBoth` ಮತ್ತು `pgoutput` v1–v4 ಏಕೋಡಿಂಗ್/ಡಿಕೋಡಿಂಗ್.

ಅಸಿಂಕ್ರನಸ್ ರನ್‌ಟೈಮ್‌ಗೆ ಅವಲಂಬನೆಯಿಲ್ಲ, ಸಾಕೆಟ್ ಅನ್ನು ಹಿಡಿದಿಡುವುದಿಲ್ಲ. ಸಂದೇಶಗಳು ಸ್ವೀಕರಿಸಿದ ಬೈಟ್‌ಗಳನ್ನು ನೇರವಾಗಿ ಬೋರ್‌ಗೆ ಬಳಸುತ್ತವೆ; ಏಕೋಡಿಂಗ್ ಕರೆಯುವವರ ಅನುಷ್ಠಾನಗೊಳಿಸಿದ `WireBuf` ಗೆ ಬರೆಯಲ್ಪಡುತ್ತದೆ, ನೆಟ್‌ವರ್ಕ್ ಪದ್ಧತಿ ಪೂಲ್‌ಮಾಡಿದ ಸಂದರ್ಶನಾ ಬ್ಲಾಕ್‌ಗಳಿಗೆ ನೇರವಾಗಿ ಬರೆದು ಅದೇ ಸ್ಥಳದಲ್ಲಿ ನಾಲ್ಕು-ಬೈಟ್ ಉದ್ದವನ್ನು ತುಂಬಬಹುದು. ವಿಭಜನೆ ಮತ್ತು ಪ್ಯಾಕೆಟ್ ಜೋಡಣೆಯನ್ನು ನೆಟ್‌ವರ್ಕ್ ಪದ್ಧತಿಯೇ ನಿಭಾಯಿಸುತ್ತದೆ; ಈ ಕ್ರೇಟ್ ಒಂದೇ ಫ್ರೇಮ್‌ನ ಬೈಟ್ ಸಂಖ್ಯೆ ಮತ್ತು ಪ್ಯಾರಾಮೀಟರ್ ಸಂಖ್ಯೆಯನ್ನು ಮಾತ್ರ ಪರಿಶೀಲಿಸುತ್ತದೆ.

ವಿಸ್ತರಣಾ ಪ್ರಶ್ನೆಗಳ `Parse` ಪ್ಯಾರಾಮೀಟರ್ OIDಗಳು, `Bind` ಪ್ಯಾರಾಮೀಟರ್ ಮೌಲ್ಯಗಳು ಮತ್ತು ಫಾರ್ಮಾಟ್ ಕೋಡ್‌ಗಳು ಸಾಮಾನ್ಯ ಪ್ರಮಾಣದಲ್ಲಿ ನೇರವಾಗಿ ಇನ್‌ಲೈನ್‌ನಲ್ಲಿ ಸಂಗ್ರಹಿಸಲ್ಪಡುತ್ತವೆ (8 ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು, 2 ಫಾರ್ಮಾಟ್ ಕೋಡ್‌ಗಳು); ಪ್ರತಿ ಸಂದೇಶವೂ ಈ ಪಟ್ಟಿಗಳಿಗಾಗಿ ಪ್ರತ್ಯೇಕವಾಗಿ ಹೀಪ್ ಮೆಮೊರಿಯನ್ನು ಮೀಸಲಿಡುವುದಿಲ್ಲ; ಇನ್‌ಲೈನ್ ಸಾಮರ್ಥ್ಯ ಮೀರಿದಾಗ ಮಾತ್ರ ಹೀಪ್‌ಗೆ ಹಿಂದಿರುಗುತ್ತದೆ.

ಆರಂಭಿಕ ಹಂತದಲ್ಲಿ v3.0ರಿಂದ v3.2ವರೆಗೆ ಬೆಂಬಲವಿದೆ: `CancelRequest` ಮತ್ತು `BackendKeyData`ಗಳ ಕೀ ಉದ್ದವನ್ನು ವೈರ್ ಉದ್ದದ ಪ್ರಕಾರ ವಿಶ್ಲೇಷಿಸಲಾಗುತ್ತದೆ, v3.2 4ರಿಂದ 256 ಬೈಟ್ ಕೀ ಅನ್ನು ಹೊತ್ತು ಹೋಗಬಹುದು. `PG19_PARAMETER_STATUS` PG 19 ಆರಂಭ ಪೂರ್ಣಗೊಂಡ ನಂತರ ಹಿಂದೆ ಕಳುಹಿಸಬೇಕಾದ ಪ್ರಮಾಣಿತ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳನ್ನು ನೀಡುತ್ತದೆ.

## ಬಳಕೆ

### ಸಂದೇಶಗಳು ಮತ್ತು ಫ್ರೇಮ್‌ಗಳು

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // ಆರಂಭಿಕ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು ಬುಯ್ಲಡರ್‌ನನ್ನು ಬೋರ್‌ಗೆ ಬಳಸುತ್ತವೆ; ಏಕೋಡಿಂಗ್ ಪೂರ್ಣಗೊಳ್ಳುವವರೆಗೆ ಅದು ಜೀವಂತವಾಗಿರಬೇಕು
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // ಪ್ರಶ್ನೆ ಮತ್ತು Sync ಪರಸ್ಪರ ಅನುಕ್ರಮದ ಎರಡು ಸಂದೇಶಗಳಾಗಿದ್ದು, ಪಾರ್ಸರ್ ಅವುಗಳನ್ನು ಒಂದೇ ಬೈಟ್ ವಿಭಾಗದಿಂದ ಕ್ರಮವಾಗಿ ಪಡೆಯುತ್ತದೆ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ವಿಸ್ತರಣಾ ಪೂರ್ಣಾಂಕಗಳು ಸ್ಥಿರ OID ಮತ್ತು ಬಿಗ್-ಎಂಡಿಯನ್ ದ್ವಿಮಾನ ರೂಪವನ್ನು ಬಳಸುತ್ತವೆ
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

ಡಿಕೋಡಿಂಗ್ ಫಲಿತಾಂಶವು ಇನ್‌ಪುಟ್ ಬೈಟ್‌ಗಳನ್ನು ಬೋರ್‌ಗೆ ಬಳಸುತ್ತದೆ; ಆದ್ದರಿಂದ ಮುಂದಿನ ವಿಶ್ಲೇಷಣೆಗೆ ಮುನ್ನ ಹಿಂದಿನ ಸಂದೇಶವನ್ನು ತ್ಯಜಿಸಬೇಕು.

### ಪ್ರಮಾಣೀಕರಣ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ವಾಸ್ತವ ಅಳವಡಿಕೆಯಲ್ಲಿ verifier pg_authidನಿಂದ ಪಡೆಯಲಾಗುತ್ತದೆ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ಮರುಉತ್ಪಾದನೆಗೆ ಅನುಕೂಲವಾಗುವಂತೆ ಸ್ಥಿರ nonce ಬಳಸಲಾಗಿದೆ; ಸರ್ವರ್ ServerExchange::random ಬಳಸಬಹುದು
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

## ಇಂಟರ್‌ಫೇಸ್‌ಗಳು

### ಆರಂಭ ಮತ್ತು ಫ್ರಂಟ್‌ಎಂಡ್

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`ನ `secret` ಬೋರ್‌ಗಾಗಿ ಪಡೆದ slice ಆಗಿದ್ದು, ಅದರ ಉದ್ದ 4ರಿಂದ 256 ಬೈಟ್‌ಗಳ ನಡುವೆ ಇರಬೇಕು. ಆರಂಭಿಕ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು `user`, `database`, `options`, `application_name` ಆಕ್ಸೆಸರ್‌ಗಳನ್ನು ಒದಗಿಸುತ್ತವೆ.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: ಪ್ರೋಟೋಕಾಲ್ ಆವೃತ್ತಿ ಸಂಖ್ಯೆಗಳು; `SslRequest { direct }` ಮೊದಲ ಬೈಟ್‌ನಲ್ಲೇ TLS ClientHello ಇರುವ ನೇರ TLS ಸಂಪರ್ಕವನ್ನು ಸೂಚಿಸುತ್ತದೆ.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 ಆರಂಭ ಸಮನ್ವಯದ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು.
- `StartupParamBuilder`: `name\0value` ಪ್ಯಾರಾಮೀಟರ್ ಜೋಡಿಗಳನ್ನು ಜೋಡಿಸುತ್ತದೆ; `StartupParam` ಅದರ ಬೈಟ್‌ಗಳನ್ನು ಬೋರ್‌ಗಾಗಿ ಇಟರೇಟ್ ಮಾಡುತ್ತದೆ.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: ಹಂಚಿಕೊಂಡ `p` ಟ್ಯಾಗ್ ಅನ್ನು ಪ್ಲೇನ್‌ಟೆಕ್ಸ್ಟ್/MD5 ಪಾಸ್‌ವರ್ಡ್ ಅಥವಾ SASL ಪ್ರತಿಕ್ರಿಯೆಯಾಗಿ ವಿಶ್ಲೇಷಿಸುವುದನ್ನು ಆಯ್ಕೆಮಾಡುತ್ತದೆ.

### ಬ್ಯಾಕ್‌ಎಂಡ್

- `BeMessage`: ಎಲ್ಲ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: ಪೂರ್ಣ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ಫೀಲ್ಡ್‌ಗಳು.
- `SqlState`: ಐದು-ಬೈಟ್ SQLSTATE; ಸಾಮಾನ್ಯವಾಗಿ ಬಳಸುವ ಪರಿಸ್ಥಿತಿಗಳನ್ನು ಸಂಬಂಧಿತ ಸ್ಥಿರಾಂಕಗಳ ಮೂಲಕ ಒದಗಿಸಲಾಗಿದೆ; ಇವುಗಳಲ್ಲಿ ಟ್ರಾನ್ಸಾಕ್ಷನ್ ಟೈಮ್‌ಔಟ್ `25P04`, ನಿಷ್ಕ್ರಿಯ ಟ್ರಾನ್ಸಾಕ್ಷನ್ ಟೈಮ್‌ಔಟ್ `25P03`, ಲಾಕ್ ಲಭ್ಯವಿಲ್ಲದ ಸ್ಥಿತಿ `55P03`, ನಿಷ್ಕ್ರಿಯ ಸೆಷನ್ ಟೈಮ್‌ಔಟ್ `57P05`, ವಿಫಲ ಟ್ರಾನ್ಸಾಕ್ಷನ್ `25P02`, ಡೆಡ್‌ಲಾಕ್ `40P01` ಮತ್ತು ಸಕ್ರಿಯ ಟ್ರಾನ್ಸಾಕ್ಷನ್‌ನೊಳಗೆ ನಿಷೇಧಿತ ಕಾರ್ಯಾಚರಣೆ `25001` ಸೇರಿವೆ.
- `FieldDescription`: ಕಾಲಮ್ ಹೆಸರು, ಟೇಬಲ್ OID, ಅಟ್ರಿಬ್ಯೂಟ್ ಸಂಖ್ಯೆ, ಟೈಪ್ OID, ಅಗಲ, ಟೈಪ್ ಮಾಡಿಫೈಯರ್ ಮತ್ತು ಫಾರ್ಮಾಟ್; `new_array` ಏಕ-ಆಯಾಮದ ಅರೇ ಕಾಲಮ್ ಅನ್ನು ರಚಿಸುತ್ತದೆ; ಅಂಶದ ಟೈಪ್‌ಗೆ ಅರೇ OID ಇಲ್ಲದಿದ್ದರೆ `None` ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ.

### ಏಕೋಡಿಂಗ್ ಮತ್ತು ಮಿತಿಗಳು

- `WireBuf`: ಏಕೋಡಿಂಗ್ ಗುರಿಯ ಇಂಟರ್‌ಫೇಸ್; `Vec<u8>` ಅದರ ಡೀಫಾಲ್ಟ್ ಅನುಷ್ಠಾನ. ನೆಟ್‌ವರ್ಕ್ ಪದ್ಧತಿಯು ಪೂಲ್‌ಮಾಡಿದ ಸಂದರ್ಶನಾ ಬ್ಲಾಕ್‌ಗಳಿಗಾಗಿ ಇದನ್ನು ಅನುಷ್ಠಾನಗೊಳಿಸಿ, ಸಂದೇಶಗಳನ್ನು ನೇರವಾಗಿ ಆ ಬ್ಲಾಕ್‌ಗಳಿಗೆ ಬರೆಯಬಹುದು.
- `MAX_FRAME_LEN`: ಡೀಫಾಲ್ಟ್‌ವಾಗಿ ಒಂದು ಫ್ರೇಮ್‌ನ ಗರಿಷ್ಠ ಗಾತ್ರ 64 MiB; ಘೋಷಿತ ಉದ್ದ ಈ ಮಿತಿ ಮೀರಿದರೆ ಅದನ್ನು ನಿರಾಕರಿಸಲಾಗುತ್ತದೆ.
- `MAX_UNAUTH_FRAME_LEN`: ಪ್ರಮಾಣೀಕರಣ ಪೂರ್ಣಗೊಳ್ಳುವ ಮೊದಲು ಒಂದು ಫ್ರೇಮ್‌ನ ಗರಿಷ್ಠ ಗಾತ್ರ 16 KiB; ಇದು ಅಪ್ರಮಾಣೀಕೃತ ಸಂಪರ್ಕಗಳು ಬಫರ್‌ಗಳನ್ನು ಅತಿಯಾಗಿ ವಿಸ್ತರಿಸುವುದನ್ನು ತಡೆಯುತ್ತದೆ.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು, ಫಲಿತಾಂಶ ಕಾಲಮ್‌ಗಳು ಮತ್ತು ಅರೇ ಅಂಶಗಳ ಗರಿಷ್ಠ ಸಂಖ್ಯೆಗಳ ಮಿತಿಗಳು.
- `MAX_SASL_METHOD`: ಒಂದು ಪ್ರಮಾಣೀಕರಣ ಅನುರೋಧದಲ್ಲಿ ಪ್ರಕಟಿಸಬಹುದಾದ SASL ಯಂತ್ರಾಂಗಗಳ ಗರಿಷ್ಠ ಸಂಖ್ಯೆ.
- `MAX_STARTUP_PACKET_LEN`: ಸ್ಟಾರ್ಟ್‌ಅಪ್ ಪ್ಯಾಕೆಟ್‌ನ ಗರಿಷ್ಠ ಅಳತೆ; PostgreSQL ನ 10000 ಬೈಟ್‌ಗಳಿಗೆ ಹೊಂದಿಕೆಯಾಗಿದೆ.

### ಪ್ರಕಾರ OID ಮತ್ತು Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ಸ್ಕೇಲರ್ OID ಮತ್ತು ಅರೇ OID ಗಳ ಏಕೀಕೃತ ಮ್ಯಾಪಿಂಗ್; `anydb_pg_err::OidMap` ಮತ್ತು `SqlType` ಅನ್ನು ನೇರವಾಗಿ ಮರುಬಳಕೆ ಮಾಡಿ, ಅರೇ OID ಪಟ್ಟಿಯ ಪುನರಾವರ್ತನೆಯನ್ನು ನಿರ್ವಹಿಸುವುದಿಲ್ಲ; `typlen` ಸ್ಥಿರ-ಅಗಲದ ಪ್ರಕಾರಗಳನ್ನು ಒಳಗೊಂಡಿರುತ್ತದೆ, `cstring` `-2` ಆಗಿದೆ, `vector` ಬದಲಿಸುವ ಅಳತೆಯಾಗಿದೆ.
- `DynamicOidMap`: ನಕಲು ಪ್ರವಾಹದಲ್ಲಿನ `Type ('Y')` ಅನ್ನು ಆಧರಿಸಿ ಪ್ರಕಾಶಕ-ಪಕ್ಷದ ಡೈನಾಮಿಕ್ OIDಗಳನ್ನು ಕಲಿಯುತ್ತದೆ; OID ಅಥವಾ ಪ್ರಕಾರದ ಹೆಸರಿನ ಆಧಾರದಲ್ಲಿ `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ಮತ್ತು `vector` ಗಳನ್ನು ದ್ವಿ-ದಿಕ್ಕಿನ ಹುಡುಕಾಟ ಮಾಡುತ್ತದೆ.
- `encode_datum_text`, `encode_datum_binary`: ಪೂರ್ಣಾಂಕಗಳಿಗೆ `itoa`, ದಶಮಾಂಶಗಳಿಗೆ `zmij` ಬಳಸಿ ನೇರವಾಗಿ ಔಟ್‌ಪುಟ್ ಬಫರ್‌ಗೆ ಬರೆಯುತ್ತದೆ.
- `encode_datum_typed`: ಕಾಲಮ್ ಪ್ರಕಾರದ ಆಧಾರದಲ್ಲಿ `inet` ಮತ್ತು `cidr` ಗಳ ಪಠ್ಯ ಪೂರ್ವಭಾಗ ಮತ್ತು ಬೈನರಿ `is_cidr` ಫ್ಲ್ಯಾಗ್‌ಗಳನ್ನು ವಿಭಾಗಿಸುತ್ತದೆ; `timestamptz` ಪಠ್ಯಕ್ಕೆ `+00` ಆಫ್‌ಸೆಟ್ ಸೇರಿಸುತ್ತದೆ.
- `DecodeBuf`: ಪಠ್ಯ ಮತ್ತು ಬೈನರಿ ಡಿಕೋಡಿಂಗ್; ಪಠ್ಯ ಮತ್ತು ಬೈಟ್ ಸ್ಟ್ರಿಂಗ್‌ಗಳು ಇನ್‌ಪುಟ್ ಅನ್ನು ಬೋರ್ ಮಾಡುತ್ತವೆ, `numeric`, ಎಸ್ಕೇಪ್ ಮಾಡಿದ `bytea`, `vector` ಮತ್ತು ಬೈನರಿ `varbit` ಆಂತರಿಕ ಬಫರ್ ಅನ್ನು ಬೋರ್ ಮಾಡುತ್ತವೆ.
- `bool`, ಎಲ್ಲಾ ಪೂರ್ಣಾಂಕ ಅಗಲಗಳು, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ಮತ್ತು `numeric` ಅನ್ನು ಒಳಗೊಂಡಿದೆ.
- `pg_lsn` ಅನ್ನು `Uint8` ಆಗಿ ಡಿಕೋಡ್ ಮಾಡಲಾಗುತ್ತದೆ, `varbit` ಪಠ್ಯವನ್ನು `Text` ಆಗಿ ಡಿಕೋಡ್ ಮಾಡಲಾಗುತ್ತದೆ; ಈ ಎರಡೂ `Datum` ನಲ್ಲಿ ಸ್ವತಂತ್ರ ವೇರಿಯಂಟ್‌ಗಳನ್ನು ಹೊಂದಿಲ್ಲ.
- `timestamp` ನ `infinity` ಮತ್ತು ಬಹು-ಆಯಾಮದ ಅರೇಗಳು `Datum` ಅಭಿವ್ಯಕ್ತಿಯ ವ್ಯಾಪ್ತಿಗೆ ಸೇರುವುದಿಲ್ಲ; `Unsupported` ದೋಷವನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ಏಕ-ಆಯಾಮದ ಅರೇಗಳ ಪಠ್ಯ ಮತ್ತು ಬೈನರಿ ಫಾರ್ಮೆಟ್; ಪ್ರತಿ ಅಂಶವನ್ನು ಘೋಷಿತ ಪ್ರಕಾರದ ಪ್ರಕಾರ ಎನ್‌ಕೋಡ್ ಮಾಡುತ್ತದೆ.
- `encode_record_binary`, `decode_record_binary`: ಹೆಸರರಹಿತ ಸಂಯುಕ್ತ `record` (OID 2249) ನ ಬೈನರಿ ಕ್ಷೇತ್ರ ಅನುಕ್ರಮ; ಕ್ಷೇತ್ರ ಲೋಡ್ ಅನ್ನು ಅದರ ಸ್ವಂತ ಪ್ರಕಾರದ ಪ್ರಕಾರ ಹಾಗೆಯೇ ಉಳಿಸಲಾಗುತ್ತದೆ, `text[]` ಮುಂತಾದ ಅರೇಗಳನ್ನು ನೆಸ್ಟ್ ಮಾಡಬಹುದು.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` ಅರೇ (OID 2287) ನ ಬೈನರಿ ರೌಂಡ್‌ಟ್ರಿಪ್; ಅರೇ ಶಿರೋಭಾಗ ಮತ್ತು ಪ್ರತಿ ಅಂಶದ ಅಳತೆಯನ್ನು ಏಕೀಕೃತವಾಗಿ ಸ್ಥಿರ-ಅಳತೆಯ ರಚನೆಯಿಂದ ವಿಶ್ಲೇಷಿಸಲಾಗುತ್ತದೆ.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` ಸ್ಥಿರ-ಅಳತೆಯ ರಚನೆಗಳು; ಬಿಗಿ-ಎಂಡ್ `I32`/`U32` ಬಳಸುತ್ತವೆ, ಅರೇ ಮತ್ತು ಸಂಯುಕ್ತ ರೆಕಾರ್ಡ್‌ಗಳ ಪೂರ್ವಭಾಗಗಳನ್ನು ಇನ್ನು ಕೈಯಾರೆ ಬೈಟ್ ಆಫ್‌ಸೆಟ್ ಪ್ರಕಾರ ಸ್ಲೈಸ್ ಮಾಡುವುದಿಲ್ಲ.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` ಮತ್ತು `unknown` ಗಳ ಪ್ರಮಾಣಿತ OID ಸ್ಥಿರಾಂಕಗಳು; `unknown` ಪ್ಯಾರಾಮೀಟರ್ ಪಠ್ಯ ಮತ್ತು ಬೈನರಿ ಫಾರ್ಮೆಟ್‌ಗಳೆರಡರಲ್ಲೂ ಪಠ್ಯವಾಗಿ ಬಾಂಡ್ ಆಗುತ್ತದೆ.

### SCRAM ಮತ್ತು MD5

- `ServerSecret`: `SCRAM-SHA-256$<ಪುನರಾವರ್ತನೆ_ಸಂಖ್ಯೆ>:<ಲವಣ>$<StoredKey>:<ServerKey>` ಅನ್ನು ವಿಶ್ಲೇಷಿಸಿ, ರಚಿಸಿ ಮತ್ತು ಔಟ್‌ಪುಟ್ ಮಾಡುತ್ತದೆ.
- ಕ್ಲೈಂಟ್ ಮತ್ತು ಸರ್ವರ್ PBKDF2 ಮುಂಚೆ ಪಾಸ್‌ವರ್ಡ್‌ಗೆ SASLprep (RFC 4013) ಅನ್ನು ಅನ್ವಯಿಸುತ್ತವೆ; ಸಾಮಾನ್ಯೀಕರಿಸಲು ಸಾಧ್ಯವಿಲ್ಲದಿದ್ದರೆ ಮೂಲ ಬೈಟ್‌ಗಳಿಗೆ ಹಿಂಜರುತ್ತವೆ, PostgreSQL ಗೆ ಹೊಂದಿಕೆಯಾಗಿ.
- `ServerExchange`: ಸರ್ವರ್‌ನ ಮೂರು-ಹಂತದ ಹ್ಯಾಂಡ್‌ಶೇಕ್; `client_first` `server-first-message` ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ, `client_final` ಪುರಾವೆಯನ್ನು ಪರಿಶೀಲಿಸಿ `server-final-message` ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ.
- `ClientExchange`: ಕ್ಲೈಂಟ್ ಹ್ಯಾಂಡ್‌ಶೇಕ್; `first`, `final_message`, `verify_server_final`.
- `md5_password`: PostgreSQL ನ ಹಳೆಯ ಸ್ಟೈಲ್ `md5(md5(password || user) || salt)` ಪ್ರತಿಕ್ರಿಯೆಯನ್ನು ರಚಿಸುತ್ತದೆ.

### ತಾರ್ಕಿಕ ಪ್ರತಿರೂಪ

- `ReplMsg`: `CopyBoth` ಪ್ರವಾಹದಲ್ಲಿನ `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ಮತ್ತು `HotStandbyFeedback` (`'h'`); ಎನ್‌ಕೋಡಿಂಗ್‌ನಲ್ಲಿ ಹೊರಗಿನ `CopyData` ಗುರುತನ್ನು ಬಳಸುವುದಿಲ್ಲ, `parse` ಕೂಡ ಅದರ ಪೇಲೋವನ್ನು ಸ್ವೀಕರಿಸುತ್ತದೆ.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ಜೊತೆಗೆ v2 ಸ್ಟ್ರೀಮಿಂಗ್ ಟ್ರಾನ್ಸಾಕ್ಷನ್, v3 `BeginPrepare ('b')`/ಎರಡು-ಹಂತ ಮತ್ತು v4 ವಿಸ್ತರಣೆ `StreamAbort`; `Prepare` ಮತ್ತು `StreamPrepare` ಲೇ-ಔಟ್ ಒಂದೇ, ಎರಡೂ `flag` ನಿಂದ ಪ್ರಾರಂಭವಾಗುತ್ತವೆ. v2 ಇಂದ ಸ್ಟ್ರೀಮಿಂಗ್ ಟ್ರಾನ್ಸಾಕ್ಷನ್‌ಗಳು `Message`/`Type`/`Relation` ಗುರುತಿನ ಬೈಟ್‌ಗಳ ನಂತರ ನೇರವಾಗಿ `xid` ಅನ್ನು ಹೊಂದಿರುತ್ತವೆ ಮತ್ತು `parse_in_stream` ಅನ್ನು ಒದಗಿಸುತ್ತವೆ.
- `PgOutputVersion`: `V1` ನಿಂದ `V4` ವರೆಗೆ; `StreamAbort` v2/v3 ನಲ್ಲಿ `xid` ಮತ್ತು `subxid` ಮಾತ್ರ ಹೊಂದಿದೆ, v4 ನಲ್ಲಿ `abort_lsn` ಮತ್ತು `abort_time` ಅನ್ನು ಸೇರಿಸಲಾಗಿದೆ; ಎನ್‌ಕೋಡಿಂಗ್ ಮತ್ತು ಡಿಕೋಡಿಂಗ್ ಆವೃತ್ತಿಯ ಆಧಾರದಲ್ಲಿ ಲೇ-ಔಟ್ ಅನ್ನು ಕಟ್ಟುನಿಟ್ಟಾಗಿ ಆಯ್ಕೆಮಾಡುತ್ತವೆ.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` ಎಂಬ ನಾಲ್ಕು ಸ್ತಂಭ ಮೌಲ್ಯಗಳು ಶೂನ್ಯ-ನಕಲಿನ ಮೂಲಕ ಫ್ರೇಮ್ ಬೈಟ್‌ಗಳನ್ನು ಉಡಾವರೆಯಾಗಿಸಿಕೊಳ್ಳುತ್ತವೆ.
- `PgLsn`: `X/YYYYYYYY` ಹೆಕ್ಸಡೆಸಿಮಲ್ ಪ್ರದರ್ಶನ ಮತ್ತು ವಿಶ್ಲೇಷಣೆ; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` 2000-01-01 ಯುಗ ವಿಚಲನವನ್ನು ನೀಡುತ್ತವೆ.

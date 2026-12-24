# anydb_pg_proto

ಶುದ್ಧ Rustನಲ್ಲಿ ಅನುಷ್ಠಾನಗೊಳಿಸಲಾದ PostgreSQL v3 ವೈರ್ ಪ್ರೋಟೋಕಾಲ್ ಎನ್‌ಕೋಡರ್-ಡಿಕೋಡರ್: ಫ್ರಂಟ್-ಎಂಡ್ ಮತ್ತು ಬ್ಯಾಕ್-ಎಂಡ್ ಸಂದೇಶಗಳ ಬೆಂಬಲ, ದ್ವಿಮುಖ SCRAM-SHA-256 ಹ್ಯಾಂಡ್‌ಶೇಕ್, `anydb_base::Datum` ಜೊತೆ ಪರಸ್ಪರ ಕ್ರಿಯೆಶೀಲವಾಗುವ ಪಠ್ಯ ಮತ್ತು ದ್ವಿಮಾನ ರೂಪಗಳು, ಹಾಗು ಲಾಜಿಕಲ್ ರೆಪ್ಲಿಕೇಶನ್‌ಗಾಗಿ `CopyBoth` ಮತ್ತು `pgoutput` v1–v4 ಎನ್‌ಕೋಡರ್‌ಗಳು.

ಅಸಿಂಕ್ರನಸ್ ರನ್‌ಟೈಮ್ ಅವಲಂಬನೆಗಳಿಲ್ಲ, socketನ ಒಡೆತನವನ್ನೂ ಹಿಡಿದಿಡುವುದಿಲ್ಲ. ಸಂದೇಶಗಳು ಸ್ವೀಕರಿಸಿದ ಬೈಟ್‌ಗಳನ್ನು ನೇರವಾಗಿ ಸಾಲವಾಗಿ ಬಳಸುತ್ತವೆ; ಎನ್‌ಕೋಡಿಂಗ್ ಕರೆಯುವವರ ಅನುಷ್ಠಾನಗೊಳಿಸಿದ `WireBuf`ಗೆ ಬರೆಯಲಾಗುತ್ತದೆ, ನೆಟ್‌ವರ್ಕ್ ಪದರವು ಅದನ್ನು ನೇರವಾಗಿ ಪೂಲ್‌ಮಾಡಿದ ಸೆಂಡ್ ಬಫರ್‌ಗೆ ಬರೆಯಬಹುದು ಮತ್ತು ಅದೇ ಸ್ಥಳದಲ್ಲಿ ನಾಲ್ಕು-ಬೈಟ್ ಉದ್ದದ ಕ್ಷೇತ್ರವನ್ನು ತುಂಬಬಹುದು. ಫ್ರೇಮಿಂಗ್ ಮತ್ತು ಸಂಯೋಜನೆಯನ್ನು ನೆಟ್‌ವರ್ಕ್ ಪದರವು ನಿರ್ವಹಿಸುತ್ತದೆ; ಈ crate ಪ್ರತಿ ಫ್ರೇಮ್‌ನ ಬೈಟ್ ಸಂಖ್ಯೆ ಮತ್ತು ಪ್ಯಾರಾಮೀಟರ್ ಸಂಖ್ಯೆಯ ಮಾತ್ರ ಪರಿಶೀಲಿಸುತ್ತದೆ.

ವಿಸ್ತೃತ ಕ್ವೆರಿಗಳಿಗೆ, `Parse`ನ ಪ್ಯಾರಾಮೀಟರ್ OIDಗಳು, `Bind`ನ ಪ್ಯಾರಾಮೀಟರ್ ಮೌಲ್ಯಗಳು ಮತ್ತು ಫಾರ್ಮಾಟ್ ಕೋಡ್‌ಗಳನ್ನು ಸಾಮಾನ್ಯ ಗಾತ್ರಗಳೊಳಗೆ ಇನ್‌ಲೈನ್‌ನಲ್ಲಿ ಸಂಗ್ರಹಿಸಲಾಗುತ್ತದೆ (8 ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು, 2 ಫಾರ್ಮಾಟ್ ಕೋಡ್‌ಗಳು); ಈ ಪಟ್ಟಿಗಳಿಗೆ ಪ್ರತಿ ಸಂದೇಶಕ್ಕೂ ಹೀಪ್ ಅಲೋಕೇಶನ್ ನಡೆಯುವುದಿಲ್ಲ. ಇನ್‌ಲೈನ್ ಸಾಮರ್ಥ್ಯ ಮೀರಿದಾಗ ಮಾತ್ರ ಹೀಪ್ ಅಲೋಕೇಶನ್ ಪ್ರಾರಂಭವಾಗುತ್ತದೆ.

ಆರಂಭಿಕ ಹಂತವು v3.0ರಿಂದ v3.2ವರೆಗೆ ಬೆಂಬಲಿಸುತ್ತದೆ: `CancelRequest` ಮತ್ತು `BackendKeyData`ಗಳ ಕೀ ಉದ್ದವನ್ನು ಒನ್‌ಲೈನ್ ಉದ್ದದಿಂದ ವಿಶ್ಲೇಷಿಸಲಾಗುತ್ತದೆ; v3.2ರಲ್ಲಿ 4ರಿಂದ 256 ಬೈಟ್‌ಗಳವರೆಗಿನ ಕೀಗಳನ್ನು ಹೊತ್ತೊಯ್ಯಬಹುದು. `PG19_PARAMETER_STATUS`ನಲ್ಲಿ PG 19 ಆರಂಭಿಕ ಹಂತ ಪೂರ್ಣಗೊಂಡ ನಂತರ ಸರ್ವರ್ ವರದಿ ಮಾಡಬೇಕಾದ ಪ್ರಮಾಣಿತ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳ ಪಟ್ಟಿ ಇದೆ.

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
  // ಆರಂಭಿಕ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳನ್ನು builderನಿಂದ ಸಾಲವಾಗಿ ಪಡೆಯಲಾಗಿದೆ; ಎನ್‌ಕೋಡಿಂಗ್ ಪೂರ್ಣಗೊಳ್ಳುವವರೆಗೆ ಅವು ಜೀವಂತವಾಗಿರಬೇಕು
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ಮತ್ತು Sync ಪರಸ್ಪರ ಅನುಕ್ರಮದ ಎರಡು ಸಂದೇಶಗಳು; ಪಾರ್ಸರ್ ಅದೇ ಬೈಟ್ ಸ್ಲೈಸ್‌ನಿಂದ ಅವುಗಳನ್ನು ಕ್ರಮವಾಗಿ ಹೊರತೆಗೆಯುತ್ತದೆ
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // ವಿಸ್ತೃತ ಪೂರ್ಣಾಂಕಗಳು ಸ್ಥಿರ OID ಮತ್ತು ಬಿಗ್-ಎಂಡಿಯನ್ ದ್ವಿಮಾನ ರೂಪವನ್ನು ಬಳಸುತ್ತವೆ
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

ಸಂಪೂರ್ಣ ಉದಾಹರಣೆಗಾಗಿ `examples/wire_round_trip.rs` ನೋಡಿ.

ಡಿಕೋಡಿಂಗ್ ಫಲಿತಾಂಶಗಳು ಇನ್‌ಪುಟ್ ಬೈಟ್‌ಗಳನ್ನು ಸಾಲವಾಗಿ ಬಳಸುತ್ತವೆ; ಆದ್ದರಿಂದ ಮುಂದಿನ ಪಾರ್ಸಿಂಗ್‌ಗೆ ಮುನ್ನ ಹಿಂದಿನ ಸಂದೇಶವನ್ನು ತ್ಯಜಿಸಬೇಕು.

### ಅನ್ವೈತೀಕರಣ

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // ಉತ್ಪಾದನಾ ಪರಿಸರದಲ್ಲಿ, ವೆರಿಫೈಯರ್ pg_authidನಿಂದ ಬರುತ್ತದೆ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ಸ್ಥಿರ nonce ಪುನರುತ್ಪಾದನೀಯತೆಯನ್ನು ಖಚಿತಪಡಿಸುತ್ತದೆ; ಸರ್ವರ್ ServerExchange::randomಗೆ ಬದಲಾಯಿಸಬಹುದು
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

ಸಂಪೂರ್ಣ ಉದಾಹರಣೆಗಾಗಿ `examples/scram_handshake.rs` ನೋಡಿ.

## API

### ಪ್ರಾರಂಭ ಮತ್ತು ಮುಂಗಾಲ

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`ನಲ್ಲಿರುವ `secret` ಸಾಲವಾಗಿ ಪಡೆದ ಸ್ಲೈಸ್ ಆಗಿದ್ದು, ಉದ್ದ 4ರಿಂದ 256 ಬೈಟ್‌ಗಳವರೆಗೆ ಮಿತಿಗೊಂಡಿದೆ. ಆರಂಭಿಕ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು `user`, `database`, `options` ಮತ್ತು `application_name` ಆಕ್ಸೆಸರ್‌ಗಳನ್ನು ಒದಗಿಸುತ್ತವೆ.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: ಪ್ರೋಟೋಕಾಲ್ ಆವೃತ್ತಿ ಸಂಖ್ಯೆಗಳು; `SslRequest { direct }` ನೇರ TLS ಸಂಪರ್ಕವನ್ನು ಗುರುತಿಸುತ್ತದೆ, ಅದರ ಮೊದಲ ಬೈಟ್ TLS ClientHello ಆಗಿರುತ್ತದೆ.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 ಪ್ರಾರಂಭ ಮುಖಾಂತ್ಯ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳು.
- `StartupParamBuilder`: `name\0value` ಪ್ಯಾರಾಮೀಟರ್ ಜೋಡಿಗಳನ್ನು ಜೋಡಿಸುತ್ತದೆ; `StartupParam` ಅದರ ಬೈಟ್ ಐಟರೇಟರ್‌ನನ್ನು ಸಾಲವಾಗಿ ಬಳಸುತ್ತದೆ.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: ಹಂಚಿಕೊಂಡ `p` ಟ್ಯಾಗ್ ಅನ್ನು ಪ್ಲೇನ್‌ಟೆಕ್ಸ್ಟ್/MD5 ಪಾಸ್‌ವರ್ಡ್ ಅಥವಾ SASL ಪ್ರತಿಕ್ರಿಯೆಯಾಗಿ ಪಾರ್ಸ್ ಮಾಡಬೇಕೇ ಎಂಬುದನ್ನು ನಿರ್ಧರಿಸುತ್ತದೆ.

### ಹಿಂದಿನ ಕೆಲಸ

- `BeMessage`: ಎಲ್ಲಾ `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` ಅನ್ನು ಒಳಗೊಂಡಿದೆ.
- `ErrorResponse`: ಸಂಪೂರ್ಣ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ಕ್ಷೇತ್ರಗಳು.
- `SqlState`: ಐದು-ಬೈಟ್ SQLSTATE; ಸಾಮಾನ್ಯ ಪರಿಸ್ಥಿತಿಗಳನ್ನು ಸಂಬಂಧಿತ ಸ್ಥಿರಾಂಕಗಳ ರೂಪದಲ್ಲಿ ಒದಗಿಸಲಾಗಿದೆ; ಇವುಗಳಲ್ಲಿ ಟ್ರಾನ್ಸಾಕ್ಷನ್ ಟೈಮ್‌ಔಟ್ `25P04`, ಇನ್‌ಆಕ್ಟಿವ್ ಟ್ರಾನ್ಸಾಕ್ಷನ್ ಟೈಮ್‌ಔಟ್ `25P03`, ಲಾಕ್ ಲಭ್ಯವಿಲ್ಲದಿರುವುದು `55P03`, ಇನ್‌ಆಕ್ಟಿವ್ ಸೆಷನ್ ಟೈಮ್‌ಔಟ್ `57P05`, ಟ್ರಾನ್ಸಾಕ್ಷನ್ ವೈಫಲ್ಯ `25P02`, ಡೆಡ್‌ಲಾಕ್ `40P01`, ಹಾಗು ಸಕ್ರಿಯ ಟ್ರಾನ್ಸಾಕ್ಷನ್‌ನಲ್ಲಿ ನಿಷೇಧಿತ ಕಾರ್ಯಾಚರಣೆ `25001` ಸೇರಿವೆ.
- `FieldDescription`: ಕಾಲಮ್ ಹೆಸರು, ಟೇಬಲ್ OID, ಅಟ್ರಿಬ್ಯೂಟ್ ಸಂಖ್ಯೆ, ಟೈಪ್ OID, ಅಗಲ, ಟೈಪ್ ಮಾಡಿಫೈಯರ್ ಮತ್ತು ಫಾರ್ಮಾಟ್; `new_array` ಏಕ-ಆಯಾಮದ ಅರೇ ಕಾಲಮ್ ಅನ್ನು ರಚಿಸುತ್ತದೆ; ಎಲಿಮೆಂಟ್ ಟೈಪ್‌ಗೆ ಅರೇ OID ಇಲ್ಲದಿದ್ದರೆ `None` ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ.

### ಕೋಡಿಂಗ್ ಮತ್ತು ಮಿತಿಗಳು

- `WireBuf`: ಎನ್‌ಕೋಡಿಂಗ್ ಗುರಿ ಇಂಟರ್‌ಫೇಸ್; `Vec<u8>` ಡೀಫಾಲ್ಟ್ ಅನುಷ್ಠಾನ; ನೆಟ್‌ವರ್ಕ್ ಪದರವು ಪೂಲ್‌ಮಾಡಿದ ಸೆಂಡ್ ಬಫರ್‌ಗಾಗಿ ಈ ಇಂಟರ್‌ಫೇಸ್ ಅನ್ನು ಅನುಷ್ಠಾನಗೊಳಿಸಿ, ಸಂದೇಶಗಳನ್ನು ನೇರವಾಗಿ ಬಫರ್‌ಗೆ ಬರೆಯಬಹುದು.
- `MAX_FRAME_LEN`: ಪ್ರತಿ ಫ್ರೇಮ್‌ಗೆ ಡೀಫಾಲ್ಟ್ ಮೇಲ್‌ಮಿತಿ 64 MiB; ಇದಕ್ಕಿಂತ ಹೆಚ್ಚಿನ ಘೋಷಿತ ಉದ್ದವನ್ನು ನಿರಾಕರಿಸಲಾಗುತ್ತದೆ.
- `MAX_UNAUTH_FRAME_LEN`: ಪ್ರಮಾಣೀಕರಣ ಪೂರ್ಣಗೊಳ್ಳುವ ಮೊದಲು ಪ್ರತಿ ಫ್ರೇಮ್‌ಗೆ ಮೇಲ್‌ಮಿತಿ 16 KiB, ಅಪ್ರಮಾಣೀಕೃತ ಸಂಪರ್ಕಗಳು ಬಫರ್ ಬಳಕೆಯನ್ನು ಅತಿಯಾಗಿ ಹೆಚ್ಚಿಸುವುದನ್ನು ತಡೆಯುತ್ತದೆ.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ಪ್ಯಾರಾಮೀಟರ್ ಸಂಖ್ಯೆ, ಫಲಿತಾಂಶ ಕಾಲಮ್ ಸಂಖ್ಯೆ ಮತ್ತು ಅರೇ ಎಲಿಮೆಂಟ್ ಸಂಖ್ಯೆಯ ಮೇಲ್‌ಮಿತಿಗಳು.
- `MAX_SASL_METHOD`: ಒಂದೇ ಪ್ರಮಾಣೀಕರಣ ಅನುರೋಧದಲ್ಲಿ ಪ್ರಕಟಿಸಬಹುದಾದ SASL ಮೆಕಾನಿಸಮ್‌ಗಳ ಗರಿಷ್ಠ ಸಂಖ್ಯೆ.
- `MAX_STARTUP_PACKET_LEN`: ಆರಂಭಿಕ ಪ್ಯಾಕೆಟ್‌ನ ಗರಿಷ್ಠ ಗಾತ್ರ; PostgreSQLನ 10000 ಬೈಟ್ ಮಿತಿಗೆ ಹೊಂದಿಕೆಯಾಗುತ್ತದೆ.

### ಟೈಪ್ OIDs ಮತ್ತು Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ಸ್ಕೇಲರ್ ಮತ್ತು ಅರೇ OIDಗಳ ನಡುವೆ ಏಕೀಕೃತ ಮ್ಯಾಪಿಂಗ್; `anydb_pg_err::OidMap` ಮತ್ತು `SqlType` ಅನ್ನು ನೇರವಾಗಿ ಮರುಬಳಕೆ ಮಾಡುವುದರಿಂದ ಅರೇ OIDಗಳ ಪುನರಾವರ್ತಿತ ಪಟ್ಟಿಗಳನ್ನು ನಿರ್ವಹಿಸುವ ಅಗತ್ಯವಿಲ್ಲ; `typlen` ಸ್ಥಿರ-ಉದ್ದದ ಟೈಪ್‌ಗಳನ್ನು ಒಳಗೊಂಡಿದೆ, `cstring`ಗೆ `-2`, `vector`ಗೆ ಬದಲಾಗುವ ಉದ್ದ.
- `DynamicOidMap`: ನಕಲು ಪ್ರವಾಹದಲ್ಲಿನ `Type ('Y')` ಅನ್ನು ಆಧರಿಸಿ ಪ್ರಕಾಶಕರಿಂದ ಡೈನಾಮಿಕ್ OIDಗಳನ್ನು ಕಲಿಯುತ್ತದೆ; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ಮತ್ತು `vector`ಗಳ OID ಅಥವಾ ಪ್ರಕಾರದ ಹೆಸರಿನ ಆಧಾರದ ಮೇಲೆ ದ್ವಿಮುಖ ಹುಡುಕಾಟಕ್ಕೆ ಬೆಂಬಲಿಸುತ್ತದೆ.
- `encode_datum_text`, `encode_datum_binary`: ಪೂರ್ಣಾಂಕಗಳನ್ನು `itoa` ಮೂಲಕವೂ, ದಶಮಲಾಂಕಗಳನ್ನು `zmij` ಮೂಲಕವೂ ನೇರವಾಗಿ ಔಟ್‌ಪುಟ್ ಬಫರ್‌ಗೆ ಬರೆಯುತ್ತದೆ.
- `encode_datum_typed`: ಕಾಲಮ್‌ನ ಪ್ರಕಾರವನ್ನು ಆಧರಿಸಿ `inet` ಮತ್ತು `cidr`ಗಳ ಪಠ್ಯ ಪ್ರಿಫಿಕ್ಸ್‌ಗಳನ್ನು ಹಾಗೂ ದ್ವಿಮಾನ `is_cidr` ಫ್ಲ್ಯಾಗ್‌ನ್ನು ವಿಭೇದಿಸುತ್ತದೆ; `timestamptz` ಪಠ್ಯಕ್ಕೆ `+00` ಆಫ್‌ಸೆಟ್ ಅನ್ನು ಸೇರಿಸುತ್ತದೆ.
- `DecodeBuf`: ಪಠ್ಯ ಮತ್ತು ದ್ವಿಮಾನ ಡಿಕೋಡಿಂಗ್; ಪಠ್ಯ ಮತ್ತು ಬೈಟ್‌ಸ್ಟ್ರಿಂಗ್‌ಗಳನ್ನು ಇನ್‌ಪುಟ್‌ನಿಂದ ಲೋನ್‌ಅಲ್ವಾಗಿದೆ, ಆದರೆ `numeric`, ಎಸ್ಕೇಪ್ ಮಾಡಿದ `bytea`, `vector` ಮತ್ತು ದ್ವಿಮಾನ `varbit`ಗಳನ್ನು ಆಂತರಿಕ ಬಫರ್‌ನಿಂದ ಲೋನ್‌ಅಲ್ವಾಗಿದೆ.
- `bool`, ಎಲ್ಲಾ ಪೂರ್ಣಾಂಕ ಅಗಲಗಳು, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ಮತ್ತು `numeric`ಗಳನ್ನು ಒಳಗೊಂಡಿದೆ.
- `pg_lsn` ಅನ್ನು `Uint8` ಆಗಿ ಡಿಕೋಡ್ ಮಾಡಲಾಗುತ್ತದೆ, `varbit` ಪಠ್ಯವನ್ನು `Text` ಆಗಿ ಡಿಕೋಡ್ ಮಾಡಲಾಗುತ್ತದೆ; ಇವೆರಡೂ `Datum`ನಲ್ಲಿ ಪ್ರತ್ಯೇಕ ವೇರಿಯಂಟ್ ಹೊಂದಿಲ್ಲ.
- `timestamp`ನ `infinity` ಮತ್ತು ಬಹು-ಆಯಾಮದ ಅರೆಗಳು `Datum`ನ ಅಭಿವ್ಯಕ್ತಿ ವ್ಯಾಪ್ತಿಗೆ ಹೊರತಾಗಿವೆ; `Unsupported` ದೋಷವನ್ನು ಹಿಂತಿರುಗಿಸಲಾಗುತ್ತದೆ.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: ಏಕ-ಆಯಾಮದ ಅರೆಯ ಪಠ್ಯ ಮತ್ತು ದ್ವಿಮಾನ ರೂಪಗಳು; ಪ್ರತಿಯೊಂದು ಅಂಶವನ್ನು ಅದರ ಘೋಷಿತ ಪ್ರಕಾರದ ಪ್ರಕಾರ ಒಂದೊಂದಾಗಿ ಎನ್‌ಕೋಡ್ ಮಾಡಲಾಗುತ್ತದೆ.
- `encode_record_binary`, `decode_record_binary`: ನಾಮರಹಿತ ಸಂಯುಕ್ತ ಪ್ರಕಾರ `record` (OID 2249)ನ ದ್ವಿಮಾನ ಕ್ಷೇತ್ರ ಅನುಕ್ರಮ; ಪ್ರತಿಯೊಂದು ಕ್ಷೇತ್ರದ ಪೇಲೋವನ್ನು ಅದರ ಪ್ರಕಾರದ ಪ್ರಕಾರ ಹಾಗೆಯೇ ಉಳಿಸಲಾಗುತ್ತದೆ, `text[]` ಮುಂತಾದ ಅರೆಗಳನ್ನು ಒಳಗೊಂಡಂತೆ ಲವ್ಲಿಂಗ್ ಮಾಡಬಹುದು.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` ಅರೆಯ (OID 2287) ದ್ವಿಮಾನ ಉಪಯೋಗ; ಅರೆಯ ಶಿರೋನಾಮಿ ಮತ್ತು ಪ್ರತಿಯೊಂದು ಅಂಶದ ಉದ್ದವನ್ನು ಸ್ಥಿರ-ಗಾತ್ರದ ಸ್ಟ್ರಕ್ಚರ್‌ಗಳ ಮೂಲಕ ಏಕರೂಪವಾಗಿ ವಿಶ್ಲೇಷಿಸಲಾಗುತ್ತದೆ.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: ಬಿಗ್-ಎಂಡ್ `I32`/`U32` ಬಳಸುವ `zerocopy` ಸ್ಥಿರ-ಗಾತ್ರದ ಸ್ಟ್ರಕ್ಚರ್‌ಗಳು; ಅರೆ ಮತ್ತು ಸಂಯುಕ್ತ ರೆಕಾರ್ಡ್‌ಗಳ ಪ್ರಿಫಿಕ್ಸ್‌ಗಳನ್ನು ಇನ್ನು ಬೈಟ್ ಆಫ್‌ಸೆಟ್‌ಗಳ ಮೂಲಕ ಕೈಯಿಂದ ಸ್ಲೈಸ್ ಮಾಡುವುದಿಲ್ಲ.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` ಮತ್ತು `unknown`ಗಳ ಪ್ರಮಾಣಿತ OID ಸ್ಥಿರಾಂಕಗಳು; `unknown` ಪ್ಯಾರಾಮೀಟರ್ ಅನ್ನು ಪಠ್ಯ ಮತ್ತು ದ್ವಿಮಾನ ರೂಪಗಳಲ್ಲಿ ಪಠ್ಯವಾಗಿ ಬಂಧಿಸಲಾಗುತ್ತದೆ.

### SCRAM ಮತ್ತು MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` ಅನ್ನು ವಿಶ್ಲೇಷಿಸುತ್ತದೆ, ರಚಿಸುತ್ತದೆ ಮತ್ತು ಔಟ್‌ಪುಟ್ ಮಾಡುತ್ತದೆ.
- ಕ್ಲೈಂಟ್ ಮತ್ತು ಸರ್ವರ್‌ಗಳು PBKDF2 ಅನ್ನು ಚಾಲನೆ ಮಾಡುವ ಮೊದಲು ಪಾಸ್‌ವರ್ಡ್‌ಗೆ SASLprep (RFC 4013) ನಾರ್ಮಲೈಸೇಶನ್ ಅನ್ನು ಅನ್ವಯಿಸುತ್ತವೆ; ನಾರ್ಮಲೈಸ್ ಮಾಡಲು ಸಾಧ್ಯವಾಗದಿದ್ದರೆ, PostgreSQL ನಡವಳಿಕೆಗೆ ಅನುಗುಣವಾಗಿ ಮೂಲ ಬೈಟ್‌ಗಳಿಗೆ ಹಿಂದಿರುಗುತ್ತವೆ.
- `ServerExchange`: ಮೂರು-ಹಂತದ ಸರ್ವರ್ ಹ್ಯಾಂಡ್‌ಶೇಕ್; `client_first` `server-first-message` ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ, `client_final` ಪ್ರಮಾಣಿತವನ್ನು ಪರಿಶೀಲಿಸಿ `server-final-message` ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ.
- `ClientExchange`: ಗ್ರಾಹಕ-ಪಾರ್ಶ್ ಹ್ಯಾಂಡ್‌ಶೇಕ್; `first`, `final_message`, `verify_server_final`.
- `md5_password`: ಹಳೆಯ PostgreSQLನ `md5(md5(password || user) || salt)` ಪ್ರತಿಕ್ರಿಯೆಯನ್ನು ರಚಿಸುತ್ತದೆ.

### ಲಾಜಿಕಲ್ ಪುನರ್ಮುದ್ರಣ

- `ReplMsg`: `CopyBoth` ಪ್ರವಾಹದಲ್ಲಿನ `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ಮತ್ತು `HotStandbyFeedback` (`'h'`); ಎನ್‌ಕೋಡಿಂಗ್‌ನಲ್ಲಿ ಹೊರಪದರದ `CopyData` ಟ್ಯಾಗ್ ಅನ್ನು ತಪ್ಪಿಸಲಾಗುತ್ತದೆ, `parse` ಕೂಡ ಈ ಪೇಲೋವನ್ನು ಸ್ವೀಕರಿಸುತ್ತದೆ.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ಹಾಗೂ v2 ಸ್ಟ್ರೀಮಿಂಗ್ ಟ್ರಾನ್ಸಾಕ್ಷನ್‌ಗಳು, v3 `BeginPrepare ('b')`/ಎರಡು-ಹಂತದ ಕಮಿಟ್ ಮತ್ತು v4 ವಿಸ್ತರಣೆಯ `StreamAbort`; `Prepare` ಮತ್ತು `StreamPrepare` ಒಂದೇ ಲೇಔಟ್ ಅನ್ನು ಹಂಚಿಕೊಳ್ಳುತ್ತವೆ ಮತ್ತು ಎರಡೂ `flag`ನಿಂದ ಆರಂಭವಾಗುತ್ತವೆ. v2ರಿಂದ, ಸ್ಟ್ರೀಮಿಂಗ್ ಟ್ರಾನ್ಸಾಕ್ಷನ್‌ಗಳು `xid` ಅನ್ನು `Message`/`Type`/`Relation` ಟ್ಯಾಗ್ ಬೈಟ್‌ಗಳ ನಂತರ ನೇರವಾಗಿ ಇಡುತ್ತವೆ ಮತ್ತು `parse_in_stream` ಅನ್ನು ಒದಗಿಸುತ್ತವೆ.
- `PgOutputVersion`: `V1`ರಿಂದ `V4`ವರೆಗೆ; `StreamAbort` v2/v3ನಲ್ಲಿ `xid` ಮತ್ತು `subxid` ಅನ್ನು ಮಾತ್ರ ಹೊಂದಿರುತ್ತದೆ, v4ನಲ್ಲಿ `abort_lsn` ಮತ್ತು `abort_time`ಗಳನ್ನು ಹೊಸದಾಗಿ ಸೇರಿಸಲಾಗಿದೆ; ಎನ್‌ಕೋಡಿಂಗ್ ಮತ್ತು ಡಿಕೋಡಿಂಗ್‌ಗಳು ಆವೃತ್ತಿಗೆ ಅನುಗುಣವಾಗಿ ಲೇಔಟ್ ಅನ್ನು ಕಟ್ಟುನಿಟ್ಟಾಗಿ ಆಯ್ಕೆಮಾಡುತ್ತವೆ.
- `TupleData`, `TupleValue`, `OldTuple`: ನಾಲ್ಕು ಕಾಲಮ್-ಮೌಲ್ಯ ಪ್ರಕಾರಗಳಾದ `'n'`, `'u'`, `'t'`, `'b'`ಗಳ ಫ್ರೇಮ್ ಬೈಟ್‌ಗಳನ್ನು ಝೀರೋ-ಕಾಪಿ ರೀತಿಯಲ್ಲಿ ಲೋನ್ ಮಾಡಲಾಗುತ್ತದೆ.
- `PgLsn`: `X/YYYYYYYY`ನ ಹೆಕ್ಸಾಡೆಸಿಮಲ್ ಪ್ರದರ್ಶನ ಮತ್ತು ವಿಶ್ಲೇಷಣೆ; `PG_EPOCH_UNIX_MICRO` ಮತ್ತು `PG_EPOCH_UNIX_DAY`ಗಳು 2000-01-01 ಯುಗಕ್ಕೆ ಸಂಬಂಧಿಸಿದ ಆಫ್‌ಸೆಟ್‌ಗಳನ್ನು ಒದಗಿಸುತ್ತವೆ.

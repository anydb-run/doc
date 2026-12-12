# anydb_pg_proto

Pure Rust codec for the PostgreSQL v3 wire protocol: front-end and back-end messages, bidirectional SCRAM-SHA-256 handshake, text and binary formats interoperating with `anydb_base::Datum`, and `CopyBoth` and `pgoutput` v1–v4 codecs for logical replication.

No async runtime dependency, no socket ownership. Messages borrow the received bytes directly; encoding writes to a caller-implemented `WireBuf`, which the network layer can write directly into pooled send buffers and backfill the four-byte length in place. Framing and coalescing are handled by the network layer; this crate only validates per-frame byte counts and parameter counts.

For extended queries, `Parse` parameter OIDs, `Bind` parameter values, and format codes are stored inline up to common sizes (8 parameters, 2 format codes); no per-message heap allocation is made for these lists. Heap allocation kicks in only when the inline capacity is exceeded.

The startup phase supports v3.0 through v3.2: the key length for `CancelRequest` and `BackendKeyData` is parsed from the on-wire length, and v3.2 can carry keys of 4 to 256 bytes. `PG19_PARAMETER_STATUS` lists the standard parameters a server should report after PG 19 startup completes.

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
  // Startup params borrow from the builder; they must stay alive until encoding completes
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query and Sync are two adjacent messages; the parser extracts them sequentially from the same byte slice
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Extended integers use a fixed OID and big-endian binary format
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

See `examples/wire_round_trip.rs` for a complete example.

Decoded results borrow from the input bytes, so the previous message must be dropped before the next parse.

### Authentication

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // In production, the verifier comes from pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // A fixed nonce keeps things reproducible; servers can switch to ServerExchange::random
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

See `examples/scram_handshake.rs` for a complete example.

## API

### Startup and Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; the `secret` in `CancelRequest` is a borrowed slice with a length limit of 4 to 256 bytes. Startup parameters expose `user`, `database`, `options`, and `application_name` accessors.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protocol version numbers; `SslRequest { direct }` flags a direct TLS connection where the first byte is the TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 startup negotiation parameters.
- `StartupParamBuilder`: concatenates `name\0value` parameter pairs; `StartupParam` borrows its byte iterator.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: selects whether the shared `p` marker is parsed as a plain/MD5 password or a SASL response.

### Back-End

- `BeMessage`: all `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: full `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` fields.
- `SqlState`: five-byte SQLSTATE; common conditions are available as associated constants; includes transaction timeout `25P04`, idle-in-transaction timeout `25P03`, lock not available `55P03`, idle session timeout `57P05`, failed transaction `25P02`, deadlock `40P01`, and operation disallowed in active transaction `25001`.
- `FieldDescription`: column name, table OID, attribute number, type OID, width, type modifier, and format; `new_array` produces a one-dimensional array column, returning `None` when the element type has no array OID.

### Encoding and Limits

- `WireBuf`: encoding target interface; `Vec<u8>` is the default implementation; the network layer can implement it for pooled send buffers to write messages directly into the buffer.
- `MAX_FRAME_LEN`: default per-frame limit of 64 MiB; a declared length exceeding this limit is rejected.
- `MAX_UNAUTH_FRAME_LEN`: per-frame limit of 16 KiB before authentication completes, preventing unauthenticated connections from amplifying buffer usage.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: upper limits on parameter count, result column count, and array element count.
- `MAX_SASL_METHOD`: upper limit on the number of SASL mechanisms advertised in a single authentication request.
- `MAX_STARTUP_PACKET_LEN`: Maximum startup packet size, matching PostgreSQL's 10000 bytes.

### Type OIDs and Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: unified mapping between scalar and array OIDs, directly reusing `anydb_pg_err::OidMap` and `SqlType` without maintaining a duplicate array OID table; `typlen` covers fixed-width types, `cstring` is `-2`, `vector` is variable-length.
- `DynamicOidMap`: learns dynamic OIDs from the publisher based on `Type ('Y')` in the replication stream; supports bidirectional lookup by OID or type name for `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, and `vector`.
- `encode_datum_text`, `encode_datum_binary`: integers are written via `itoa` and floats via `zmij` directly into the output buffer.
- `encode_datum_typed`: distinguishes the text prefix and binary `is_cidr` flag between `inet` and `cidr` based on the column type; appends a `+00` offset to `timestamptz` text.
- `DecodeBuf`: text and binary decoding; text and byte strings borrow from the input, while `numeric`, escaped `bytea`, `vector`, and binary `varbit` borrow from an internal buffer.
- Covers `bool`, all integer widths, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, and `numeric`.
- `pg_lsn` decodes to `Uint8` and `varbit` text decodes to `Text`; neither has a dedicated variant in `Datum`.
- `infinity` for `timestamp` and multidimensional arrays are beyond `Datum`'s expressible range; an `Unsupported` error is returned.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: text and binary formats for one-dimensional arrays, encoding each element per its declared type.
- `encode_record_binary`, `decode_record_binary`: binary field sequence for an anonymous composite `record` (OID 2249); field payloads are kept as-is per their respective types, and arrays such as `text[]` may be nested.
- `encode_record_array_binary`, `decode_record_array_binary`: binary round-trip for `_record` arrays (OID 2287); the array header and each element length are parsed uniformly via a fixed-size struct.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` fixed-size structs using big-endian `I32`/`U32`; array and composite-record prefixes are no longer sliced manually by byte offset.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standard OID constants for `record`, `_record`, and `unknown`; `unknown` parameters are bound as text in both text and binary formats.

### SCRAM and MD5

- `ServerSecret`: parse, generate, and emit `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Both client and server apply SASLprep (RFC 4013) to the password before PBKDF2; if normalization is not possible, fall back to the raw bytes, consistent with PostgreSQL.
- `ServerExchange`: three-step server-side handshake; `client_first` returns `server-first-message`, `client_final` verifies the proof and returns `server-final-message`.
- `ClientExchange`: client-side handshake; `first`, `final_message`, `verify_server_final`.
- `md5_password`: produces the legacy PostgreSQL `md5(md5(password || user) || salt)` response.

### Logical Replication

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), and `HotStandbyFeedback` (`'h'`) on a `CopyBoth` stream; encoding omits the outer `CopyData` marker, and `parse` likewise accepts the payload.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, plus v2 streaming transactions, v3 `BeginPrepare ('b')`/two-phase, and v4-extended `StreamAbort`; `Prepare` and `StreamPrepare` share the same layout, both starting with `flag`. From v2 onward, streaming transactions place `xid` immediately after the `Message`/`Type`/`Relation` marker byte, and `parse_in_stream` is provided.
- `PgOutputVersion`: `V1` through `V4`; `StreamAbort` carries only `xid` and `subxid` in v2/v3, v4 adds `abort_lsn` and `abort_time`; encoding and decoding strictly select the layout per version.
- `TupleData`, `TupleValue`, `OldTuple`: zero-copy borrowing of frame bytes for the four column value types `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: hexadecimal display and parsing of `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` and `PG_EPOCH_UNIX_DAY` provide offsets from the 2000-01-01 epoch.

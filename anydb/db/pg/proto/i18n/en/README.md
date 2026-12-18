# anydb_pg_proto

A pure Rust PostgreSQL v3 wire protocol codec: supports front-end and back-end messages, bidirectional SCRAM-SHA-256 handshaking, text and binary formats interoperable with `anydb_base::Datum`, and logical replication encoders/decoders for `CopyBoth` and `pgoutput` v1–v4.

No async runtime dependencies; does not take ownership of the socket. Messages borrow the received bytes directly; encoding writes into a `WireBuf` implemented by the caller, which the network layer can write straight into a pooled send buffer and back-fill the four-byte length field in place. Framing and coalescing are handled by the network layer; this crate only validates per-frame byte count and parameter count.

For extended queries, `Parse` parameter OIDs, `Bind` parameter values, and format codes are stored inline up to a common size (8 parameters, 2 format codes); these lists are not heap-allocated per message. Heap allocation is triggered only when the inline capacity is exceeded.

Startup phase supports v3.0 through v3.2: key lengths for `CancelRequest` and `BackendKeyData` are parsed from the on-the-wire length field; v3.2 can carry keys of 4 to 256 bytes. `PG19_PARAMETER_STATUS` lists the standard parameters the server should report after PG 19 startup completes.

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
  // Startup parameters are borrowed from the builder; they must remain alive until encoding completes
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

  // A fixed nonce ensures reproducibility; the server can switch to ServerExchange::random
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

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; the `secret` in `CancelRequest` is a borrowed slice, limited to 4–256 bytes. Startup parameters expose `user`, `database`, `options`, and `application_name` accessors.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protocol version numbers; `SslRequest { direct }` marks a direct TLS connection whose first byte is a TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 startup negotiation parameters.
- `StartupParamBuilder`: concatenates `name\0value` parameter pairs; `StartupParam` borrows an iterator over its bytes.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: determines whether the shared `p` token is parsed as a plaintext/MD5 password or a SASL response.

### Back-End

- `BeMessage`: encompasses all `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, and `CopyFail` messages.
- `ErrorResponse`: the full set of `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` fields.
- `SqlState`: a five-byte SQLSTATE; common conditions are provided as associated constants, including transaction timeout `25P04`, idle-in-transaction timeout `25P03`, lock unavailable `55P03`, idle session timeout `57P05`, transaction aborted `25P02`, deadlock `40P01`, and operations prohibited in an active transaction `25001`.
- `FieldDescription`: column name, table OID, attribute number, type OID, width, type modifier, and format; `new_array` constructs a one-dimensional array column and returns `None` when the element type has no array OID.

### Encoding and Limits

- `WireBuf`: the encoding target interface; `Vec<u8>` is the default implementation; the network layer can implement this trait for a pooled send buffer, writing messages directly into the buffer.
- `MAX_FRAME_LEN`: default per-frame limit of 64 MiB; declared lengths exceeding this limit are rejected.
- `MAX_UNAUTH_FRAME_LEN`: per-frame limit of 16 KiB before authentication completes, preventing unauthenticated connections from amplifying buffer usage.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: upper limits on the number of parameters, result columns, and array elements.
- `MAX_SASL_METHOD`: upper limit on the number of SASL mechanisms advertised in a single authentication request.
- `MAX_STARTUP_PACKET_LEN`: maximum startup packet size, consistent with PostgreSQL's 10,000-byte limit.

### Type OIDs and Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: a unified mapping between scalar and array OIDs, directly reusing `anydb_pg_err::OidMap` and `SqlType` without maintaining a duplicate array OID table; `typlen` covers fixed-size types, with `cstring` at `-2` and `vector` indicating variable length.
- `DynamicOidMap`: Learns dynamic OIDs from the publisher based on `Type ('Y')` in the replication stream; supports bidirectional lookup by OID or type name for `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, and `vector`.
- `encode_datum_text`, `encode_datum_binary`: Writes integers directly to the output buffer using `itoa` and floating-point numbers using `zmij`.
- `encode_datum_typed`: Distinguishes the text prefixes for `inet` and `cidr` and the binary `is_cidr` flag based on column type; appends the `+00` offset to `timestamptz` text.
- `DecodeBuf`: Decodes text and binary formats; borrows text and byte strings from the input, while `numeric`, escaped `bytea`, `vector`, and binary `varbit` borrow from an internal buffer.
- Covers `bool`, all integer widths, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, and `numeric`.
- Decodes `pg_lsn` as `Uint8` and `varbit` text as `Text`; neither has a dedicated variant in `Datum`.
- The `infinity` value of `timestamp` and multidimensional arrays exceed what `Datum` can represent; an `Unsupported` error is returned.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Text and binary formats for one-dimensional arrays, encoding each element according to its declared type.
- `encode_record_binary`, `decode_record_binary`: Binary field sequences for the anonymous composite type `record` (OID 2249); each field's payload is preserved as-is according to its type, and arrays such as `text[]` can be nested.
- `encode_record_array_binary`, `decode_record_array_binary`: Binary round-trip for the `_record` array (OID 2287); the array header and the length of each element are parsed uniformly using fixed-size structures.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` fixed-size structures using big-endian `I32`/`U32`; the prefixes for arrays and composite records are no longer manually sliced using byte offsets.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Standard OID constants for `record`, `_record`, and `unknown`; the `unknown` parameter is bound to text in both text and binary formats.

### SCRAM and MD5

- `ServerSecret`: Parses, generates, and outputs `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Both the client and server apply SASLprep (RFC 4013) normalization to the password before running PBKDF2; if normalization fails, they fall back to the raw bytes, consistent with PostgreSQL behavior.
- `ServerExchange`: A three-step server-side handshake; `client_first` returns `server-first-message`, and `client_final` verifies the proof and returns `server-final-message`.
- `ClientExchange`: client-side handshake; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Generates the older PostgreSQL response `md5(md5(password || user) || salt)`.

### Logical Replication

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), and `HotStandbyFeedback` (`'h'`) on a `CopyBoth` stream; the outer `CopyData` marker is omitted during encoding, and `parse` accepts this payload as well.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, as well as v2 streaming transactions, v3 `BeginPrepare ('b')`/two-phase commit, and v4-extended `StreamAbort`; `Prepare` and `StreamPrepare` share the same layout, both starting with a `flag`. Starting with v2, streaming transactions place `xid` immediately after the `Message`/`Type`/`Relation` marker bytes and provide `parse_in_stream`.
- `PgOutputVersion`: `V1` through `V4`; `StreamAbort` carries only `xid` and `subxid` in v2/v3, while v4 adds `abort_lsn` and `abort_time`; encoding and decoding strictly select the layout based on the version.
- `TupleData`, `TupleValue`, `OldTuple`: Zero-copy borrowing of frame bytes for the four column-value types `'n'`, `'u'`, `'t'`, and `'b'`.
- `PgLsn`: Hexadecimal display and parsing of `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` and `PG_EPOCH_UNIX_DAY` provide offsets relative to the 2000-01-01 epoch.

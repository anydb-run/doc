# anydb_pg_proto

Purong Rust codec para sa PostgreSQL v3 wire protocol: mga front-end at back-end na mensahe, bidirectional na SCRAM-SHA-256 handshake, text at binary na format na nagpapa-interoperate sa `anydb_base::Datum`, at `CopyBoth` at `pgoutput` v1–v4 codec para sa logical replication.

Walang async runtime dependency, walang socket ownership. Direktang ginagamit ng mga mensahe ang tinanggap na bytes; ang encoding ay isinusulat sa isang caller-implemented na `WireBuf`, na maaaring isulat nang direkta ng network layer sa pooled send buffers at iuwi ang apat-byte na length sa kanyang lugar. Ang framing at coalescing ay itinataguyod sa network layer; ang crate na ito ay sinasuri lamang ang per-frame byte counts at parameter counts.

Para sa mga extended query, ang `Parse` parameter OIDs, `Bind` parameter values, at format codes ay naiimbak nang inline hanggang sa karaniwang sukat (8 parameter, 2 format codes); walang per-message heap allocation na ginagawa para sa mga listang ito. Ang heap allocation ay pumapasok lamang kapag lumampas ang inline capacity.

Sinusuportahan ng startup phase ang v3.0 hanggang v3.2: ang key length para sa `CancelRequest` at `BackendKeyData` ay binibigyang-palagay mula sa on-wire length, at ang v3.2 ay maaaring magdala ng mga key na 4 hanggang 256 bytes. Ang `PG19_PARAMETER_STATUS` ay naglilista ng mga standard parameter na dapat ilapor ng server pagkatapos tapusin ang PG 19 startup.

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
  // Ang startup params ay pinipila sa builder; dapat manatiling buhay hanggang matapos ang encoding
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Ang Query at Sync ay dalawang magkatabing mensahe; binubura ng parser nang sunod-sunod mula sa parehong byte slice
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Ang extended integers ay gumagamit ng fixed OID at big-endian binary format
  let mut binary = Vec::new();
  encode_datum_binary(Datum::Int18(i128::MIN), &mut binary)?;
  let mut buf = DecodeBuf::new();
  assert_eq!(
    buf.decode_binary(SqlType::Int128, &binary)?,
    Datum::Int128(i128::MIN)
  );

  Ok(())
}
```

Tingnan ang `examples/wire_round_trip.rs` para sa isang kompletong halimbawa.

Ang mga resulta ng pag-decode ay naka-reference sa input na mga byte, kaya dapat na i-drop ang nakaraang mensahe bago ang susunod na parse.

### Pagpapatunay

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Sa production, ang verifier ay galing sa pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Ang fixed na nonce ay nagpapanatili ng reproducibility; maaaring magpalit ang mga server papuntang ServerExchange::random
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

Tingnan ang `examples/scram_handshake.rs` para sa isang kompletong halimbawa.

## API

### Startup at Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; ang `secret` sa `CancelRequest` ay isang naka-borrow na slice na may hangganan ng haba na 4 hanggang 256 bytes. Ang mga startup parameter ay nagpapakita ng `user`, `database`, `options`, at `application_name` accessors.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: mga numero ng version ng protocol; ang `SslRequest { direct }` ay nagmamarka ng direktang koneksyon sa TLS kung saan ang unang byte ay ang TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: mga startup negotiation parameter sa PG 19.
- `StartupParamBuilder`: nag-uugnay ng mga `name\0value` parameter pair; ang `StartupParam` ay naka-borrow ang kanyang byte iterator.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: pumipili kung ang shared na `p` marker ay ipapares bilang plain/MD5 password o isang SASL response.

### Back-End

- `BeMessage`: lahat ng `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: buong mga `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` na field.
- `SqlState`: lima-byte na SQLSTATE; maaaring gamitin ang mga karaniwang kondisyon bilang associated constants; kasama ang transaction timeout `25P04`, idle-in-transaction timeout `25P03`, lock not available `55P03`, idle session timeout `57P05`, failed transaction `25P02`, deadlock `40P01`, at operation na hindi pinapayagan sa active transaction `25001`.
- `FieldDescription`: pangalan ng column, table OID, attribute number, type OID, lapad, type modifier, at format; ang `new_array` ay gumagawa ng isang one-dimensional array column, nagbabalik ng `None` kapag walang array OID ang element type.

### Pag-encode at mga Limitasyon

- `WireBuf`: target interface para sa encoding; ang `Vec<u8>` ay ang default implementation; maaaring implementahan ng network layer para sa pooled send buffers upang isulat ang mga message direkta sa buffer.
- `MAX_FRAME_LEN`: default na limitasyon bawat frame na 64 MiB; ang declared length na lampas sa limitasyong ito ay tatanggihan.
- `MAX_UNAUTH_FRAME_LEN`: limitasyon bawat frame na 16 KiB bago matapos ang authentication, upang maiwasan ang mga unauthenticated connection na palakain ang gamit ng buffer.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: mga upper limit sa bilang ng parameter, bilang ng result column, at bilang ng array element.
- `MAX_SASL_METHOD`: upper limit sa bilang ng mga SASL mechanism na ipinahayag sa isang authentication request.
- `MAX_STARTUP_PACKET_LEN`: pinakamalaking laki ng startup packet, na katumbas ng 10000 bytes ng PostgreSQL.

### mga Type OID at Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: isang unified mapping sa pagitan ng scalar at array OID, direktang ginagamit ang `anydb_pg_err::OidMap` at `SqlType` nang walang pangungulatang duplicate array OID table; ang `typlen` ay saklaw ng mga fixed-width type, ang `cstring` ay `-2`, at ang `vector` ay variable-length.
- `DynamicOidMap`: nag-aaral ng mga dynamic OID mula sa publisher batay sa `Type ('Y')` sa replication stream; sumusuporta ng bidirectional lookup gamit ang OID o type name para sa `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, at `vector`.
- `encode_datum_text`, `encode_datum_binary`: Ang mga integer ay isinasulat gamit ang `itoa` at ang mga float gamit ang `zmij`, diretso sa output buffer.
- `encode_datum_typed`: Hihiwatagan ang text prefix at binary na `is_cidr` flag sa pagitan ng `inet` at `cidr` batay sa uri ng kolum; idadagdag ang `+00` offset sa `timestamptz` text.
- Pagde-decode ng text at binary; ang mga text at byte string ay kinukuha mula sa input, samantalang ang `numeric`, escaped na `bytea`, `vector`, at binary na `varbit` ay kinukuha mula sa isang internal buffer.
- Saklaw nito ang `bool`, lahat ng integer widths, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, at `numeric`.
- Ang `pg_lsn` ay inidecode pampat `Uint8` at ang `varbit` text naman ay pampat `Text`; walang nakatakdang variant sa `Datum` ang alinman sa kanila.
- Ang `infinity` para sa `timestamp` at ang mga multidimensional arrays ay nasa labas ng saklaw na maipahayag ng `Datum`; may `Unsupported` error na naaaring ibalik.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Mga text at binary format para sa mga one-dimensional array; bawat elemento ay inie-encode ayon sa kanyang deklaradong uri.
- `encode_record_binary`, `decode_record_binary`: Binary field sequence para sa anonymous composite `record` (OID 2249); ang mga field payload ay pinanatili nang walang pagbabago ayon sa kanilang mga uri, at ang mga array tulad ng `text[]` ay maaaring naka-nest.
- `encode_record_array_binary`, `decode_record_array_binary`: Binary round-trip para sa mga `_record` array (OID 2287); ang array header at ang haba ng bawat elemento ay inuniformalang in-parse gamit ang isang fixed-size struct.
- Mga `zerocopy` fixed-size struct na gumagamit ng big-endian `I32`/`U32`; ang mga prefix ng array at composite-record ay hindi na manwal na ini-slice gamit ang byte offset.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Mga standard OID constant para sa `record`, `_record`, at `unknown`; ang mga `unknown` parameter ay pinapa-bind bilang text sa parehong text at binary format.

### SCRAM at MD5

- `ServerSecret`: i-parse, i-generate, at i-emit ang `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Ang client at server ay i-apply ang SASLprep (RFC 4013) sa password bago ang PBKDF2; kung hindi mai-normalize, balikan sa raw bytes, na sumusunod kay PostgreSQL.
- `ServerExchange`: tatlong-hakbang na server-side handshake; ang `client_first` ay binabalik ang `server-first-message`, ang `client_final` naman ay pinapatunayan ang proof at binabalik ang `server-final-message`.
- `ClientExchange`: client-side handshake; `first`, `final_message`, `verify_server_final`.
- `md5_password`: nagbibigay ng legacy PostgreSQL `md5(md5(password || user) || salt)` tugon.

### Lohikal na Replikasyon

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), at `HotStandbyFeedback` (`'h'`) sa isang `CopyBoth` stream; ang encoding ay hindi kasama ang panlabas na `CopyData` marker, at katulad din, tinatanggap ng `parse` ang payload.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, kasama ang v2 streaming transactions, v3 `BeginPrepare ('b')`/two-phase, at v4-extended `StreamAbort`; `Prepare` at `StreamPrepare` ay may iisang layout, parehong nagsisimula sa `flag`. Simula sa v2, ang streaming transactions ay nagpapalagay ng `xid` agad pagkatapos ng `Message`/`Type`/`Relation` marker byte, at ibinigay ang `parse_in_stream`.
- `PgOutputVersion`: `V1` hanggang `V4`; ang `StreamAbort` ay nagdadala lamang ng `xid` at `subxid` sa v2/v3, ang v4 ay nagdadagdag ng `abort_lsn` at `abort_time`; ang encoding at decoding ay estrikto sa pagpili ng layout bawat version.
- `TupleData`, `TupleValue`, `OldTuple`: zero-copy pag-aman ng frame bytes para sa apat na uri ng column value na `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: hexadecimal na pagpapakita at pag-parse ng `X/YYYYYYYY`; ang `PG_EPOCH_UNIX_MICRO` at `PG_EPOCH_UNIX_DAY` ay nagbibigay ng mga offset mula sa 2000-01-01 epoch.

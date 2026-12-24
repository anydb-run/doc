# anydb_pg_proto

Isang purong Rust na PostgreSQL v3 wire protocol encoder/decoder: sumusuporta sa mga mensahe ng frontend at backend, two-way na SCRAM-SHA-256 handshake, text at binary format na nag-i-interoperate sa `anydb_base::Datum`, pati na rin ang mga `CopyBoth` at `pgoutput` v1–v4 encoder/decoder para sa logical replication.

Walang dependency sa asynchronous runtime at hindi nagmamay-ari ng socket. Direktang hinihiram ng mga mensahe ang natanggap na mga byte; ang pag-encode ay nagsusulat sa `WireBuf` na ipinatupad ng tumatawag, na maaaring direktang isulat ng network layer sa isang pooled send buffer at i-overwrite nang in-place ang four-byte length field. Ang framing at merging ay pinangangasiwaan ng network layer; tinitiyak lamang ng crate na ito ang bilang ng byte at parameter sa bawat frame.

Para sa mga extended query, ang mga OID ng parameter sa `Parse` at ang mga value at format code ng parameter sa `Bind` ay iniimbak nang inline kung nasa loob ng karaniwang sukat (8 parameter, 2 format code); hindi nag-a-allocate ng heap para sa mga listahang ito sa bawat mensahe. Magti-trigger lamang ng heap allocation kapag nalampasan ang inline capacity.

Sinusuportahan ang v3.0 hanggang v3.2 sa startup phase: ang haba ng key para sa `CancelRequest` at `BackendKeyData` ay kinukuha mula sa wire-length na in-parse; sa v3.2, maaaring maglalaman ang key ng 4 hanggang 256 na byte. Inililista ng `PG19_PARAMETER_STATUS` ang mga standard na parameter na dapat i-report ng server pagkatapos makumpleto ang PG 19 startup.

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
  // Ang mga startup parameter ay hiniram mula sa builder; dapat manatiling buhay bago matapos ang pag-encode
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Ang Query at Sync ay magkasunod na mensahe; sunud-sunod itong kinukuha ng parser mula sa iisang byte slice
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Ang mga extended integer ay gumagamit ng fixed OID at big-endian binary format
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

Tingnan ang `examples/wire_round_trip.rs` para sa kumpletong halimbawa.

Ang mga resulta ng pag-decode ay hiniram mula sa input na mga byte, kaya dapat itapon ang naunang mensahe bago ang susunod na parsing.

### Pagpapatunay

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Sa production environment, ang validator ay nagmumula sa pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Tinitiyak ng fixed nonce ang reproducibility; maaaring lumipat ang server sa ServerExchange::random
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

Tingnan ang `examples/scram_handshake.rs` para sa kumpletong halimbawa.

## API

### Startup at Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; ang `secret` sa `CancelRequest` ay isang borrowed slice na may limitasyong 4 hanggang 256 na byte. Inilalantad ng mga startup parameter ang mga accessor para sa `user`, `database`, `options`, at `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: mga bersyon ng protocol; minamarkahan ng `SslRequest { direct }` ang isang direktang TLS connection, kung saan ang unang byte nito ay TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: mga startup negotiation parameter sa PG 19.
- `StartupParamBuilder`: pinagsasama-sama ang mga pares ng parameter na `name\0value`; hinahiram ng `StartupParam` ang byte iterator nito.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: tumutukoy kung ang shared na `p` token ay i-parse bilang plaintext/MD5 password o bilang SASL response.

### Back-End

- `BeMessage`: naglalaman ng lahat ng `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: kumpletong mga field na `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: limang-byte na SQLSTATE; ang mga karaniwang kondisyon ay ibinibigay bilang mga kaugnay na constant; kasama ang transaction timeout `25P04`, idle transaction timeout `25P03`, lock unavailable `55P03`, idle session timeout `57P05`, transaction failure `25P02`, deadlock `40P01`, at operasyong ipinagbabawal sa isang aktibong transaction `25001`.
- `FieldDescription`: pangalan ng column, table OID, attribute number, type OID, width, type modifier, at format; ang `new_array` ay bumubuo ng isang one-dimensional array column at nagbabalik ng `None` kung walang array OID para sa element type.

### Pag-encode at mga Limitasyon

- `WireBuf`: interface para sa encoding target; `Vec<u8>` ang default na implementasyon; maaaring i-implement ng network layer ang interface na ito para sa isang pooled send buffer upang direktang isulat ang mga mensahe sa buffer.
- `MAX_FRAME_LEN`: default na limitasyon na 64 MiB bawat frame; tatanggihan ang anumang deklaradong haba na lumalampas dito.
- `MAX_UNAUTH_FRAME_LEN`: limitasyon na 16 KiB bawat frame bago makumpleto ang authentication, upang maiwasan ang pagpapalaki ng buffer usage ng mga hindi pa-authenticated na koneksyon.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: mga limitasyon sa bilang ng parameter, bilang ng result column, at bilang ng elemento ng array.
- `MAX_SASL_METHOD`: maximum na bilang ng SASL mechanism na maaaring i-announce sa isang authentication request.
- `MAX_STARTUP_PACKET_LEN`: maximum na sukat ng startup packet, na tumutugma sa 10000 byte ng PostgreSQL.

### mga Type OID at Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: isang unified mapping sa pagitan ng mga scalar at array OID, na direktang muling ginagamit ang `anydb_pg_err::OidMap` at `SqlType` nang hindi na kailangang magpanatili ng paulit-ulit na array OID table; sinasaklaw ng `typlen` ang mga fixed-size type, kung saan ang `cstring` ay `-2` at ang `vector` ay variable-length.
- `DynamicOidMap`: Natututuhan ang mga dinamikong OID mula sa publisher batay sa `Type ('Y')` sa replication stream; sumusuporta sa bidirectional na paghahanap ayon sa OID o type name para sa `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, at `vector`.
- `encode_datum_text`, `encode_datum_binary`: Diretsong isinusulat ang mga integer sa output buffer gamit ang `itoa`, at ang mga floating-point number gamit ang `zmij`.
- `encode_datum_typed`: Ayon sa column type, pinag-iiba ang text prefix para sa `inet` at `cidr` pati na rin ang binary `is_cidr` flag; nagdadagdag ng `+00` offset sa text ng `timestamptz`.
- `DecodeBuf`: Text at binary na pag-decode; hinihiram ang text at byte string mula sa input, habang ang `numeric`, escaped na `bytea`, `vector`, at binary `varbit` ay hinihiram mula sa internal buffer.
- Sumasaklaw ang `bool`, lahat ng integer width, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, at `numeric`.
- Ang `pg_lsn` ay dine-decode bilang `Uint8`, at ang `varbit` text ay dine-decode bilang `Text`; parehong walang exclusive variant sa `Datum`.
- Ang `infinity` ng `timestamp` at mga multidimensional na array ay lampas sa expressable range ng `Datum`; magbabalik ito ng `Unsupported` na error.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Text at binary format para sa one-dimensional na array, kung saan ang bawat elemento ay ini-encode batay sa nakadeklarang type nito.
- `encode_record_binary`, `decode_record_binary`: Binary field sequence para sa anonymous composite type na `record` (OID 2249); ang payload ng bawat field ay nananatiling as-is ayon sa type nito, at maaaring i-nest ang mga array tulad ng `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: Binary round-trip para sa `_record` array (OID 2287); ang array header at haba ng bawat elemento ay pagsasuriin gamit ang isang fixed-size na struct.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: Mga `zerocopy` fixed-size na struct na gumagamit ng big-endian `I32`/`U32`; hindi na manu-manong inhihiwa ang prefix ng array at composite record gamit ang byte offset.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Mga standard na OID constant para sa `record`, `_record`, at `unknown`; ang `unknown` na parameter ay naka-bind bilang text sa parehong text at binary format.

### SCRAM at MD5

- `ServerSecret`: Nagpa-parse, nagbuo, at naglalabas ng `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Parehong isinasailalim ng client at server ang password sa SASLprep (RFC 4013) normalization bago isagawa ang PBKDF2; kung hindi ito ma-normalize, babalik ito sa raw bytes, na naaayon sa pag-uugali ng PostgreSQL.
- `ServerExchange`: Tatlong-hakbang na server handshake; ibinabalik ng `client_first` ang `server-first-message`, at nabe-verify ng `client_final` ang proof bago ibalik ang `server-final-message`.
- `ClientExchange`: client-side handshake; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Bumubuo ng legacy PostgreSQL na tugon na `md5(md5(password || user) || salt)`.

### Lohikal na Replikasyon

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), at `HotStandbyFeedback` (`'h'`) sa `CopyBoth` stream; hindi isinasama sa encoding ang outer `CopyData` marker, at tinatanggap rin ng `parse` ang payload na iyon.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, pati na rin ang v2 streaming transaction, v3 `BeginPrepare ('b')`/two-phase commit, at v4-extended na `StreamAbort`; magkapareho ang layout ng `Prepare` at `StreamPrepare`, at parehong nagsisimula sa `flag`. Simula sa v2, inilalagay ng streaming transaction ang `xid` pagkatapos agad ng marker bytes ng `Message`/`Type`/`Relation`, at may `parse_in_stream`.
- `PgOutputVersion`: `V1` hanggang `V4`; sa v2/v3, ang `StreamAbort` ay naglalaman lamang ng `xid` at `subxid`, habang sa v4 ay idinagdag ang `abort_lsn` at `abort_time`; mahigpit na pinipili ang layout ayon sa bersyon sa encoding at decoding.
- `TupleData`, `TupleValue`, `OldTuple`: Zero-copy na paghiram sa mga frame byte para sa apat na uri ng column value na `'n'`, `'u'`, `'t'`, at `'b'`.
- `PgLsn`: Hexadecimal na display at parsing para sa `X/YYYYYYYY`; nagbibigay ang `PG_EPOCH_UNIX_MICRO` at `PG_EPOCH_UNIX_DAY` ng offset mula sa epoch na 2000-01-01.

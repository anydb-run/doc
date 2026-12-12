# anydb_pg_proto

Isang purong Rust na encoder at decoder para sa line protocol ng PostgreSQL v3: mga mensahe sa front-end at back-end, two-way handshake ng SCRAM-SHA-256, text at binary format na nakakabit sa `anydb_base::Datum`, pati na rin ang `CopyBoth` at `pgoutput` v1–v4 na encoding at decoding na kailangan para sa logical replication.

Hindi umaasa sa async runtime at hindi humahawak ng socket. Hinuhiram ng mga mensahe ang natanggap na mga byte; inuudlat ng encoding sa `WireBuf` na ipinapatupad ng tumatawag, kaya maaaring direktang isulat ng network layer sa mga pooled send block habang pinupunan sa lugar ang apat-byte na haba. Ang paghahati at pagdikit ng mga packet ay responsibilidad ng network layer; tinutukoy lang ng crate na ito ang bilang ng byte at parameter sa bawat frame.

Ang mga OID ng parameter ng `Parse`, mga value ng parameter ng `Bind`, at mga format code para sa extended query ay direktang ini-inline sa karaniwang saklaw (8 parameter, 2 format code); hindi inilalako ng bawat mensahe ang hiwalay na heap memory para sa mga listahang ito. Sa heap lamang nagbabalik kapag nalampasan na ang inline capacity.

Ang startup phase ay sumusuporta sa v3.0 hanggang v3.2: ang haba ng key ng `CancelRequest` at `BackendKeyData` ay sinusuri ayon sa aktwal na online length; ang v3.2 ay maaaring magdala ng key na 4 hanggang 256 byte. Ibinibigay ng `PG19_PARAMETER_STATUS` ang mga standard na parameter na dapat i-return pagkatapos makumpleto ang startup ng PG 19.

## Paggamit

### Mga Mensahe at Frame

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Hinuhiram ng mga startup parameter ang builder; kail
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Ang Query at Sync ay magkatabing dalawang mensahe; sunud-sunod itong kinukuha ng parser mula sa iisang bahagi ng mga byte
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Gumagamit ang mga pinalawak na integer ng nakapirming OID at big-endian na binary format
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

Tingnan ang `examples/wire_round_trip.rs` para sa kumpletong halimbawa.

Hinaharum ng resulta ng pag-decode ang mga input na byte, kaya dapat itapon ang nakaraang mensahe bago ang susunod na pag-parse.

### Pagpapatunay

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Sa aktwal na pag-deploy, ang verifier ay nagmumula sa pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Pinapadali ng nakapirming nonce ang pag-uulit; maaaring palitan ng server ang `ServerExchange::random`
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

## Interface

### Pagsisimula at frontend

- `FeStartupPacket`：mga `StartupMessage`、`SSLRequest`、`GSSENCRequest`、`CancelRequest`；ang `secret` ng `CancelRequest` ay isang borrowed slice, na may limitasyon sa haba na 4 hanggang 256 bytes. Nagbibigay ang mga startup parameter ng mga accessor para sa `user`、`database`、`options`、`application_name`.
- `PROTOCOL_VERSION_3`、`PROTOCOL_VERSION_3_2`：mga numero ng bersyon ng protocol；ang `SslRequest { direct }` ay nagpapakita ng direktang koneksyon sa TLS kung saan ang unang byte ay TLS ClientHello na.
- `PG19_PARAMETER_STATUS`、`SERVER_VERSION`、`SERVER_VERSION_NUM`、`CLIENT_ENCODING`、`DATE_STYLE`、`TIME_ZONE`：mga parameter sa startup negotiation ng PG 19.
- `StartupParamBuilder`：pinagsasama ang mga pares ng parameter na `name\0value`；hiniraman ng `StartupParam` ang byte iteration nito.
- `FeMessage`：`Query`、`Parse`、`Bind`、`Describe`、`Execute`、`Close`、`Sync`、`Flush`、`Terminate`、`CopyData`、`CopyDone`、`CopyFail`、`PasswordMessage`、`SaslInitialResponse`、`SaslResponse`.
- `AuthKind`：pumipili kung ang shared na `p` marker ay i-parse bilang plaintext/MD5 password o bilang SASL response.

### Backend

- `BeMessage`：lahat ng `Authentication*`、`ParameterStatus`、`BackendKeyData`、`ReadyForQuery`、`RowDescription`、`DataRow`、`CommandComplete`、`ParseComplete`、`BindComplete`、`CloseComplete`、`NoData`、`ParameterDescription`、`EmptyQueryResponse`、`NegotiateProtocolVersion`、`ErrorResponse`、`NoticeResponse`、`NotificationResponse`、`CopyInResponse`、`CopyOutResponse`、`CopyBothResponse`、`CopyData`、`CopyDone`、`CopyFail`.
- `ErrorResponse`：kumpletong mga field na `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`：limang-byte na SQLSTATE, ang mga karaniwang kondisyon ay ibinibigay bilang mga associated constant; kasama rito ang transaction timeout `25P04`、idle transaction timeout `25P03`、lock na hindi available `55P03`、idle session timeout `57P05`、failed transaction `25P02`、deadlock `40P01` at ang mga operasyon na hindi pinahihintulutan sa loob ng aktibong transaction `25001`.
- `FieldDescription`：pangalan ng column、table OID、attribute number、type OID、width、type modifier at format; ginagawa ng `new_array` ang isang one-dimensional array column, at kung walang array OID ang element type, nagbabalik ito ng `None`.

### Pag-encode at mga limitasyon

- `WireBuf`：interface para sa encoding target, kung saan `Vec<u8>` ang default na implementation; maaaring i-implement ito ng network layer para sa mga pooled send block, upang direktang isulat ang mga mensahe sa mga send block.
- `MAX_FRAME_LEN`：default na limitasyon ng isang frame ay 64 MiB; kung ang nakadeklaring haba ay lumampas sa limitasyon, ito ay tatanggihan.
- `MAX_UNAUTH_FRAME_LEN`：limitasyon ng isang frame bago makumpleto ang authentication ay 16 KiB, upang maiwasan ang pagpapalaki ng buffer sa mga hindi pa na-authenticate na koneksyon.
- `MAX_PARAM_COUNT`、`MAX_FIELD_COUNT`、`MAX_ARRAY_LEN`：mga limitasyon sa bilang ng mga parameter、result column at elemento ng array.
- `MAX_SASL_METHOD`：limitasyon sa bilang ng mga SASL mechanism na naanunsyo sa isang authentication request.
- `MAX_STARTUP_PACKET_LEN`: Pinakamataas na sukat ng startup packet, na tumutugma sa 10000 bytes ng PostgreSQL.

### Mga type, OID, at Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: Pinag-isang mapping para sa mga scalar at array OID, na direktang muling ginagamit ang `anydb_pg_err::OidMap` at `SqlType` nang hindi nagpapanatili ng paulit-ulit na talahanayan ng array OID; sinasaklaw ng `typlen` ang mga fixed-width type, `-2` para sa `cstring`, at variable-length para sa `vector`.
- `DynamicOidMap`: Natututuhan ang mga dynamic OID ng publisher batay sa `Type ('Y')` sa replication stream, at nagsasagawa ng two-way lookup batay sa OID o pangalan ng type para sa `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, at `vector`.
- `encode_datum_text`, `encode_datum_binary`: Direktang isinusulat ang mga integer gamit ang `itoa` at ang mga floating-point value gamit ang `zmij` sa output buffer.
- `encode_datum_typed`: Batay sa type ng column, pinag-iiba ang text prefix at `is_cidr` flag para sa `inet` at `cidr`; dinadagdagan ng `+00` offset ang text representation ng `timestamptz`.
- `DecodeBuf`: Pagganap ng text at binary decoding; hinuhiram ang input para sa text at byte string, at hinuhiram ang internal buffer para sa `numeric`, escaped na `bytea`, `vector`, at binary `varbit`.
- Sinusaklaw ang `bool`, lahat ng integer width, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, at `numeric`.
- Ang `pg_lsn` ay dina-decode bilang `Uint8`, at ang text na `varbit` ay dina-decode bilang `Text`; parehong walang hiwalay na variant sa `Datum`.
- Ang `infinity` ng `timestamp` at mga multidimensional array ay nasa labas ng saklaw ng representasyon ng `Datum`, kaya ibinabalik ang `Unsupported` na error.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Text at binary format para sa one-dimensional array, kung saan ang bawat elemento ay ini-encode ayon sa idineklarang type nito.
- `encode_record_binary`, `decode_record_binary`: Binary field sequence para sa anonymous composite `record` (OID 2249); ang payload ng bawat field ay nananatiling orihinal ayon sa type nito, at maaaring maglaman ng mga nested array tulad ng `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: Binary round-trip para sa `_record` array (OID 2287); ang array header at haba ng bawat elemento ay parehong sinusuri gamit ang isang fixed-size structure.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: Mga `zerocopy` fixed-size structure na gumagamit ng big-endian `I32`/`U32`; hindi na kailangang manu-manong i-slice ang prefix ng array at composite record gamit ang byte offset.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Mga standard na OID constant para sa `record`, `_record`, at `unknown`; ang `unknown` na parameter ay ini-bind bilang text sa parehong text at binary format.

### SCRAM at MD5

- `ServerSecret`: Nagpa-parse, gumagawa, at naglalabas ng `SCRAM-SHA-256$<iteration_count>:<salt>$<StoredKey>:<ServerKey>`.
- Ina-apply ng client at server ang SASLprep (RFC 4013) sa password bago ang PBKDF2; kapag hindi ito ma-normalize, bumabalik sa orihinal na bytes, na tumutugma sa PostgreSQL.
- `ServerExchange`: Tatlong hakbang na handshake ng server; ibinabalik ng `client_first` ang `server-first-message`, at nabe-verify ng `client_final` ang proof bago ibalik ang `server-final-message`.
- `ClientExchange`: Handshake ng client; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Bumubuo ng lumang tugon ng PostgreSQL na `md5(md5(password || user) || salt)`.

### Logical Replication

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), at `HotStandbyFeedback` (`'h'`) sa `CopyBoth` stream; hindi kasama ang panlabas na `CopyData` marker sa pag-encode, at tinatanggap din ng `parse` ang payload nito.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, pati na rin ang v2 streaming transactions, v3 `BeginPrepare ('b')`/two-phase, at v4 extension na `StreamAbort`; pareho ang layout ng `Prepare` at `StreamPrepare`, at parehong nagsisimula sa `flag`. Simula sa v2, kasunod agad ng mga marker na `Message`/`Type`/`Relation` ang `xid` sa streaming transactions, at may kasamang `parse_in_stream` rin.
- `PgOutputVersion`: `V1` hanggang `V4`; sa v2/v3, ang `StreamAbort` ay mayroon lamang `xid` at `subxid`, habang sa v4 ay dinadagdagan ng `abort_lsn` at `abort_time`; mahigpit na pinipili ang layout batay sa bersyon sa pag-encode at pag-decode.
- `TupleData`, `TupleValue`, `OldTuple`: ang apat na uri ng column value na `'n'`, `'u'`, `'t'`, `'b'` ay zero-copy na humihiram ng frame bytes.
- `PgLsn`: `X/YYYYYYYY` na hexadecimal display at parsing; ang `PG_EPOCH_UNIX_MICRO` at `PG_EPOCH_UNIX_DAY` ay nagbibigay ng epoch offset mula sa 2000-01-01.

# anydb_pg_proto

pure Rust වලින් සකස් කරන PostgreSQL v3 wire protocol codec එකක්: frontend සහ backend පණිවිඩ, ද්විපාර්ශ්වික SCRAM-SHA-256 handshake, `anydb_base::Datum` සමඟ අන්තර්ක්‍රියා කරන text සහ binary formats, සහ logical replication සඳහා `CopyBoth` සහ `pgoutput` v1–v4 codecs සහාය දක්වයි.

async runtime dependency නොමැත, socket ownership ද රඳවාගනී. පණිවිඩ සෘජුවම ලැබුණු bytes borrow කරයි; encoding caller implement කරන `WireBuf` වෙත ලියන අතර, network layer එක pooled send buffer වෙත සෘජුව ලියා four-byte length field එක in-place පුරවා ගත හැකිය. framing සහ concatenation network layer වලින් handle කරයි; මෙම crate frame එකක bytes ගණන සහ parameters ගණන පමණක් verify කරයි.

Extended queries සඳහා, `Parse` parameter OID, `Bind` parameter values සහ format codes සාමාන්‍ය sizes සඳහා inline ලෙස store කරයි (parameters 8, format codes 2); මෙම lists messages එකකට heap allocation නොකරයි. inline capacity ඉක්මවූ විට පමණක් heap allocation ආරම්භ වේ.

Startup phase v3.0 ඉන් v3.2 දක්වා support කරයි: `CancelRequest` සහ `BackendKeyData` key lengths wire වලින් parse කරන අතර, v3.2 වල bytes 4 සිට 256 දක්වා key support වේ. `PG19_PARAMETER_STATUS` PG 19 startup complete වීමෙන් පසුව server එක report කරන ට standard parameters ලැයිස්තුගත කරයි.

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
  // startup parameters builder වලින් borrow කරයි; encoding complete වන තාක් සජීවීව තබා ගත යුතුය
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query සහ Sync අසල්වැසි messages දෙකකි; parser එක එකම byte slice වලින් sequential ලෙස extract කරයි
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // extended integers fixed OID සහ big-endian binary format භාවිතා කරයි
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

මුළු example එක `examples/wire_round_trip.rs` වෙත බලන්න.

Decode results input bytes වලින් borrow කරන අතර, ඊළඟ parse කිරීමට පෙර කලින් message එක drop කළ යුතුය.

### සත්‍යාපනය

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // production environment වල, verifier pg_authid වලින් ලැබේ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // fixed nonce reproducibility guarantee කරයි; server එක ServerExchange::random වෙත switch කර හැක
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

මුළු example එක `examples/scram_handshake.rs` වෙත බලන්න.

## API

### ආරම්භක කිරීම සහ ඉදිරිපස

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` වල `secret` borrow slice එකක් වන අතර, length 4 සිට 256 bytes දක්වා limit වේ. startup parameters `user`, `database`, `options` සහ `application_name` accessors expose කරයි.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protocol version numbers; `SslRequest { direct }` direct TLS connections mark කරන අතර, ඊට පළමු byte එක TLS ClientHello වේ.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 ආරම්භක සාකච්ඡා පරාමිති.
- `StartupParamBuilder`: `name\0value` parameter pairs concatenate කරයි; `StartupParam` එහි byte iterator borrow කරයි.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: shared `p` marker plaintext/MD5 password ලෙසද SASL response ලෙසද parse කිරීම determine කරයි.

### පසුපස

- `BeMessage`: `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` ඇතුළත්.
- `ErrorResponse`: සම්පූර්ණ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` fields.
- `SqlState`: five-byte SQLSTATE; සාමාන්‍ය conditions associated constants ලෙස provide කරයි; transaction timeout `25P04`, idle transaction timeout `25P03`, lock unavailable `55P03`, idle session timeout `57P05`, transaction failure `25P02`, deadlock `40P01`, සහ active transaction වලදී prohibit කරන operations `25001` ඇතුළත්.
- `FieldDescription`: column name, table OID, attribute number, type OID, width, type modifier සහ format; `new_array` one-dimensional array column generate කරන අතර, element type එකට array OID නොමැති විට `None` return කරයි.

### අංකනය සහ සීමාවන්

- `WireBuf`: encoding target interface; `Vec<u8>` default implementation; network layer pooled send buffer සඳහා මෙම interface implement කර, messages buffer වෙත සෘජුව ලියා හැක.
- `MAX_FRAME_LEN`: frame එකකට default upper limit MiB 64; declared length මෙම limit ඉක්මවාහොත් reject වේ.
- `MAX_UNAUTH_FRAME_LEN`: authentication complete වීමට පෙර frame එකක upper limit KiB 16, unauthenticated connections වල buffer usage ඉතා වැඩි වීම වැළක්වීම සඳහා.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: parameter ගණන, result column ගණන සහ array element ගණන සඳහා upper limits.
- `MAX_SASL_METHOD`: authentication request එකක announce කරන SASL mechanisms ගණන upper limit.
- `MAX_STARTUP_PACKET_LEN`: startup packet max size, PostgreSQL වල bytes 10000 එකට සමාන.

### වර්ග OIDs සහ Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: scalar සහ array OID අතර unified mapping, `anydb_pg_err::OidMap` සහ `SqlType` සෘජුව reuse කරන අතර, duplicate array OID tables maintain කිරීම අවශ්‍ය නොවේ; `typlen` fixed-length types cover කරන අතර, `cstring` `-2` වන අතර, `vector` variable-length.
- `DynamicOidMap`： පුරුවාත්තනා ප්‍රවාහයේ `Type ('Y')` මත පදනම්ව ප්‍රකාශකයාගෙන් ගතික OID ඉගෙන ගනී; `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128` සහ `vector` සඳහා OID හෝ වර්ග නාමය අනුව ද්වි-දිශාත්මක සෙවුම සපයයි。
- `encode_datum_text`、`encode_datum_binary`： පූර්ණ සංඛ්‍යා `itoa` මඟින් ද, දශම සංඛ්‍යා `zmij` මඟින් ද කෙළින්ම ප්‍රතිදාන බෆරයට ලියයි。
- `encode_datum_typed`： ස්තම්භ වර්ගය අනුව `inet` සහ `cidr` වල පාඨ පෙරපද සහ ද්විමාන `is_cidr` සංඥාව වෙන්කර හඳුනා ගනී; `timestamptz` පාඨයට `+00` විස්ථාපනය එක් කරයි。
- `DecodeBuf`: පෙළ සහ ද්විමිති දේකෝඩිං; පෙළ සහ බයිට ශ්‍රිංග් ආදානයෙන් බොරෝ වන අතර, `numeric`, esc `bytea`, `vector` සහ ද්විමිති `varbit` අභ්‍යන්තර බෆරයෙන් බොරෝ වේ.
- ආවරණය: `bool`, සියලුම පූර්ණ සංඛ්‍යා පළල, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` සහ `numeric`.
- `pg_lsn` `Uint8` බවට දේකෝඩ් වේ, `varbit` පෙළ දේකෝඩ් `Text` බවට වේ; මේ දෙකටම `Datum` හි විශේෂිත වේරියන්ට් නොමැත.
- `timestamp` හි `infinity` සහ බහු-මාත්‍රා ප්‍රතිදාන `Datum` හි ප්‍රකාශ කළ හැකි පරාසය ඉක්මවා යයි; `Unsupported` ව්‍යාචනය ආපසු ලැබේ.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: එක-මාත්‍රා ප්‍රතිදානවල පෙළ සහ ද්විමිති ආකෘතීන්; එක් එක් ඉඩක දැක්වූ වර්ගය අනුව ප්‍රත්‍යේකයෙන් එන්කෝඩ්.
- `encode_record_binary`, `decode_record_binary`: නාම රහිත සංයුක්ත වර්ගය `record` (OID 2249) හි ද්විමිති ක්ෂේත්‍ර මාලාව; එක් එක් ක්ෂේත්‍ර භාර එහි වර්ගය අනුව මුල් ආකාරයෙන්ම පවත්වා ගැනේ, `text[]` වැනි ප්‍රතිදාන පිටිසි තබා ගත හැක.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` ප්‍රතිදානය (OID 2287) හි ද්විමිති යාත්‍රා-ප්‍රතිවාහ; ප්‍රතිදාන ශීර්ෂය සහ එක් එක් ඉඩක දිගය ස්ථිර ප්‍රමාණයේ ව්‍යුහය මගින් එකම ආකාරයෙන් විශ්ලේෂණය කෙරේ.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: big-endian `I32`/`U32` භාවිත කරන `zerocopy` ස්ථිර ප්‍රමාණයේ ව්‍යුහ; ප්‍රතිදාන සහ සංයුක්ත records හි මුල් කොටස බයිට offset හස්ත කැප්පීමෙන් තොරව සකසනු ලැබේ.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` සහ `unknown` සඳහා ප්‍රමිත OID නියත; `unknown` පරාමිතිය පෙළ සහ ද්විමිති ආකෘති දෙකේම text බවට බන්ධ කර ඇත.

### SCRAM සහ MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` විශ්ලේෂණය, නිර්මාණය සහ ප්‍රතිදානය.
- පාරිභෝගික සහ සේවාදායක දෙපැයම PBKDF2 ක්‍රියාත්මක කිරීමට පෙර මුරපොතට SASLprep (RFC 4013) සමානකරණය යෙදේ; සමානකරණය කළ නොහැකි විට මුල් බයිට වලට පසුබැස්සේ, PostgreSQL හැසිරීමට සමානව.
- `ServerExchange`: තුන්-පියවර සේවාදායක handshakes; `client_first` `server-first-message` ආපසු ලබා දේ, `client_final` පුරනය තහවුරු කර `server-final-message` ආපසු ලබා දේ.
- `ClientExchange`: පාරිභෝගික handshakes; `first`, `final_message`, `verify_server_final`.
- `md5_password`: පරාසයේ PostgreSQL `md5(md5(password || user) || salt)` ප්‍රතිචාරය නිර්මාණය කරයි.

### සංකේතීය පිටපත් කිරීම

- `ReplMsg`: `CopyBoth` ප්‍රවාහය මත `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) සහ `HotStandbyFeedback` (`'h'`); එන්කෝඩ් විට බාහිර `CopyData` සලකුණ ඉවත් කරයි, `parse` ද එම භාර පිළිගනී.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, සහ v2 streaming transactions, v3 `BeginPrepare ('b')`/two-phase commit සහ v4 extension හි `StreamAbort`; `Prepare` සහ `StreamPrepare` සමාන layout බෙදා ගනී, දෙකම `flag` න් ආරම්භ වේ. v2 සිට, streaming transactions `xid` `Message`/`Type`/`Relation` සලකුණ බයිටට ඉරටි පසුව තබා, `parse_in_stream` ලබා දේ.
- `PgOutputVersion`: `V1` සිට `V4` දක්වා; `StreamAbort` v2/v3 හි `xid` සහ `subxid` පමණක් carry කරයි, v4 හි `abort_lsn` සහ `abort_time` නව එකතු; එන්කෝඩ් සහ දේකෝඩ් සංස්කරණය අනුව layout තෝරා ගනී.
- `TupleData`, `TupleValue`, `OldTuple`: සතර column value වර්ග `'n'`, `'u'`, `'t'`, `'b'` හි frame bytes zero-copy borrow.
- `PgLsn`: `X/YYYYYYYY` හි hex display සහ parse; `PG_EPOCH_UNIX_MICRO` සහ `PG_EPOCH_UNIX_DAY` 2000-01-01 epoch ට සාපේක්ෂව offset සපයයි.

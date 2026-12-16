# anydb_pg_proto

PostgreSQL v3 වයර් ප්‍රොටෝකෝලය සඳහා පිරිසිදු Rust codec: ඉදිරි අග්‍ර සහ පසු අග්‍ර පණිවිඩ, ද්විදිශක්‍ති SCRAM-SHA-256 හැන්ඩ්ෂේක, `anydb_base::Datum` සමඟ අන්තර්ක්‍රියා කරන වේදිකා සහ ද්විමාත්‍රිකා සාකල්, සහ තාර්කික පිටපත් කිරීම සඳහා `CopyBoth` සහ `pgoutput` v1–v4 codec.

කර්තව්‍ය runtime ව්‍යුහයක් නොමැත, socket හිත්වර්තනයක් නොමැත. පණිවිඩ ලැබුණු ධාවනීය ඒකක කෙලින්ම borrow කරයි; encoding caller-implementation `WireBuf` වෙත ලියන අතර, එය network ධාවණය විසින් pooled send buffers වෙත කෙලින් ලිවිය හැකි අතර, හතර-බයිට දිග in-place backfill කරයි. Framing සහ coalescing network ධාවණය විසින් සිදු කෙරේ; මෙම crate per-frame byte counts සහ parameter counts වලංගු කිරීම පමණක් කරයි.

ව්‍යුහප්‍රමාණය queries සඳහා, `Parse` parameter OIDs, `Bind` parameter values, සහ format codes inline අතින් සුළු ආකාර (8 parameters, 2 format codes) දක්වා ගබඩා වේ; මෙම lists සඳහා per-message heap allocation නොවේ. Heap allocation inline capacity ඉක්මවා ගිය විට පමණක් ක්‍රියාත්මක වේ.

Startup phase v3.0 සිට v3.2 දක්වා ආධාරායිතයි: `CancelRequest` සහ `BackendKeyData` සඳහා key දිග on-wire length වෙතින් විවරණය කරන අතර, v3.2 යුක්ති 4 සිට 256 bytes දක්වා ගත හැක. `PG19_PARAMETER_STATUS` PG 19 startup අවසන් වූ පසු server එකක් දැක්විය යුතු සම්මත parameters ලැයිස්තුගත කරයි.

## පරිභාවිතය

### පණිවිඩ සහ Frames

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Startup params builder වෙතින් borrow කරයි; encoding අවසන් වන තුළ ඒවා ඉතිරිව තිබිය යුතුය
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query සහ Sync යනු අදාළ ද්විත්ව පණිවිඩ; parser ඒවා අන
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // විස්තීර්ණ පූර්ණ සංඛ්‍යා සඳහා ස්ථාවර OID සහ බිග්-එන්ඩියන් ද්විමය ආකෘතියක් භාවිත වේ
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

සම්පූර්ණ උදාහරණයක් සඳහා `examples/wire_round_trip.rs` බලන්න.

විසංකේතනය කළ ප්‍රතිඵල ආදාන බයිට්වලින් ණයට ගන්නා බැවින්, ඊළඟ විශ්ලේෂණයට පෙර පෙර පණිවිඩය අතහැර දැමිය යුතුය.

### සත්‍යාපනය

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // නිෂ්පාදන පරිසරයකදී, සත්‍යාපකය pg_authid වෙතින් ලැබේ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // ස්ථාවර nonce එකක් දේවල් ප්‍රතිනිෂ්පාදනීයව තබයි; සේවාදායකවලට ServerExchange::random වෙත මාරු විය හැක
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

සම්පූර්ණ උදාහරණයක් සඳහා `examples/scram_handshake.rs` බලන්න.

## API

### ආරම්භක කිරීම සහ ඉදිරිපස

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` හි `secret` යනු බයිට් 4 සිට 256 දක්වා දිග සීමාවක් සහිත ණයට ගත් කැබැල්ලකි. ආරම්භක පරාමිති `user`, `database`, `options`, සහ `application_name` ප්‍රවේශක පෙන්වා දෙයි.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: ප්‍රොටෝකෝල අනුවාද සංඛ්‍යා; `SslRequest { direct }` යනු පළමු බයිටය TLS ClientHello වන සෘජු TLS සම්බන්ධතාවයක් සංඥා කරයි.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 ආරම්භක සාකච්ඡා පරාමිති.
- `StartupParamBuilder`: `name\0value` පරාමිති යුගල එකලස් කරයි; `StartupParam` එහි බයිට් ඉටරේටරය ණයට ගනී.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: පොදු `p` සංඥාව සාමාන්‍ය/MD5 රහස්පදයක් ලෙසද, SASL ප්‍රතිචාරයක් ලෙසද විශ්ලේෂණය කළ යුතුද යන්න තෝරයි.

### පසුපස

- `BeMessage`: සියලුම `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: සම්පූර්ණ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` ක්ෂේත්‍ර.
- `SqlState`: පෙන්-බයිට SQLSTATE; පොදු කොන්දේසි පරිබ්‍රාමිත නියත වශයෙන් ලබා ගත හැක; transaction timeout `25P04`, idle-in-transaction timeout `25P03`, lock not available `55P03`, idle session timeout `57P05`, failed transaction `25P02`, deadlock `40P01`, සහ සක්‍රීය transaction එකක තහනම් ක්‍රියා `25001` ඇතුළත් වේ.
- `FieldDescription`: තීරුවේ නාමය, table OID, attribute අංකය, type OID, පළල, type modifier, සහ format; `new_array` එකමාන array තීරුවක් නිපදවයි, මූලික type එකකට array OID නොමැති විට `None` ප්‍රතිදානය කරයි.

### අංකනය සහ සීමාවන්

- `WireBuf`: අංකනය ඉලක්ක interface; `Vec<u8>` සහතික implementation එකයි; network layer එක pooled send buffers සඳහා implement කර පණිවිඩ සෘජුවම buffer එකට ලියන හැක.
- `MAX_FRAME_LEN`: ඒකක frame එකකට සහතික සීමාව 64 MiB; මෙම සීමාව ඉක්මවූ ප්‍රකාශිත දිගක් ප්‍රතික්ෂේප වේ.
- `MAX_UNAUTH_FRAME_LEN`: සත්‍යාපනය සම්පූර්ණ වීමට පෙර ඒකක frame එකකට 16 KiB සීමාව, සත්‍යාපනය නොවූ සම්බන්ධතා buffer භාවිතය වැඩි කිරීමෙන් වළකයි.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: පරාමිතී ගණන්, ප්‍රතිදාන තීරු ගණන්, සහ array මූලික ප්‍රමාණය සඳහා ඉහළ සීමාවන්.
- `MAX_SASL_METHOD`: ඒකක සත්‍යාපන ඉල්ලීමක දැනුම් දෙන SASL ක්‍රම ගණන සඳහා ඉහළ සීමාව.
- `MAX_STARTUP_PACKET_LEN`: ඉහළම startup packet ප්‍රමාණය, PostgreSQL හි 10000 බයිටට සමාන.

### වර්ග OIDs සහ Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: scalar සහ array OIDs අතර සුසංයුක්ත mapping, `anydb_pg_err::OidMap` සහ `SqlType` නැවත භාවිතා කර duplicate array OID පිටපත් තබා නොගෙන; `typlen` fixed-width type ආවරණය කරයි, `cstring` `-2` වේ, `vector` variable-length වේ.
- `DynamicOidMap`: replication stream එකේ ඇති `Type ('Y')` මත publisher කින් dynamic OIDs ඉගෙන ගනී; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, සහ `vector` සඳහා OID හෝ type නාමය මගින් ද්විපාර lookup පනිවුම.
- `encode_datum_text`, `encode_datum_binary`: පූර්ණාංක `itoa` මඟින් ද දශමාංක `zmij` මඟින් ද ප්‍රතිදාන බෆරයට කෙලින්ම ලියවෙයි.
- `encode_datum_typed`: කලම් වර්ගය අනුව `inet` සහ `cidr` අතර text prefix සහ binary `is_cidr` flag වෙන්කර හඳුනාගනී; `timestamptz` text එකට `+00` offset එකක් එකතු කරයි.
- `DecodeBuf`: text සහ binary decoding; text සහ byte strings input එකෙන් borrow කරන අතර, `numeric`, escaped `bytea`, `vector`, සහ binary `varbit` internal buffer එකෙන් borrow කරයි.
- `bool`, පූර්ණාංක සියලුම පළල, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr`, සහ `numeric` ආවරණය කරයි.
- `pg_lsn` `Uint8` ලෙසත් `varbit` text `Text` ලෙසත් decode වේ; `Datum` එකේ dedicated variant එකක් කිසි එකකටම නෑ.
- `timestamp` සඳහා `infinity` සහ multi-dimensional arrays `Datum` expressible range එකේ එපිට පවතිනවා; `Unsupported` error එකක් return වෙනවා.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: one-dimensional arrays සඳහා text සහ binary formats; එක් එක් element එක එහි declared type අනුව encode කරනවා.
- `encode_record_binary`, `decode_record_binary`: anonymous composite `record` (OID 2249) සඳහා binary field sequence; field payloads එක් එක් type අනුව as-is තබාගනී, `text[]` වැනි arrays nested විය හැක.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` arrays (OID 2287) සඳහා binary round-trip; array header සහ එක් එක් element length fixed-size struct එකක් හරහා එකට parse කරනවා.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: big-endian `I32`/`U32` භාවිතා කරන `zerocopy` fixed-size structs; array සහ composite-record prefixes දැන් byte offset අනුව manually slice කරන්නේ නෑ.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record`, සහ `unknown` සඳහා standard OID constants; `unknown` parameters text සහ binary formats දෙකේම text ලෙස bind කරනවා.

### SCRAM සහ MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` parse කරයි, generate කරයි, emit කරයි.
- client සහ server දෙකම PBKDF2 කට පෙර password එකට SASLprep (RFC 4013) apply කරයි; normalization කරන්න බැරි නම් raw bytes එකට fall back කරයි, PostgreSQL සමඟ consistent.
- `ServerExchange`: තුන්-පියවර server-side handshake; `client_first` `server-first-message` return කරයි, `client_final` proof එක verify කර `server-final-message` return කරයි.
- `ClientExchange`: client-side handshake; `first`, `final_message`, `verify_server_final`.
- `md5_password`: පැරණි PostgreSQL `md5(md5(password || user) || salt)` response එක නිපිදවයි.

### සංකේතීය පිටපත් කිරීම

- `ReplMsg`: `CopyBoth` stream එකක `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), සහ `HotStandbyFeedback` (`'h'`); encoding එකේදී පිටත `CopyData` marker එක ඉවත් වී සිටී, `parse` එකද payload එක පිළිගනී.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, එසේම v2 streaming transactions, v3 `BeginPrepare ('b')`/two-phase, සහ v4-extended `StreamAbort`; `Prepare` සහ `StreamPrepare` එකම layout එක බෙදා ගනිමින්, දෙකම `flag` සිට ආරම්භ වේ. v2 සිට, streaming transactions `Message`/`Type`/`Relation` marker byte පසුපස සෘජුවම `xid` තබයි, `parse_in_stream` ද සැලසුම් කර ඇත.
- `PgOutputVersion`: `V1` සිට `V4` දක්වා; `StreamAbort` v2/v3 හිදී `xid` සහ `subxid` පමණක් ගනී, v4 හි `abort_lsn` සහ `abort_time` එකතු වේ; encoding සහ decoding එක version අනුව layout එක නිශ්චිතව තෝරා ගනී.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` ස්තම්භ වාල්ය වර්ග හතර සඳහා frame bytes zero-copy ආකාරයෙන් භාවිතා කිරීම.
- `PgLsn`: `X/YYYYYYYY` hexadecimal display සහ parsing; `PG_EPOCH_UNIX_MICRO` සහ `PG_EPOCH_UNIX_DAY` මගින් 2000-01-01 epoch සිට offsets ලබා දේ.

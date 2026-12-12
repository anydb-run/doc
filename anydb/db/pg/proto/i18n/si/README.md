# anydb_pg_proto

PostgreSQL v3 වයර් ප්‍රොටෝකෝලය සඳහා පිරිසිදු Rust codec: ඉදිරි-පස සහ පසුපස පැකට්, SCRAM-SHA-256 ද්විමාර්ගික handshake, `anydb_base::Datum` සමඟ ගැළපෙන text සහ binary ආකෘති, එමෙන්ම logical replication උසාදාන සඳහා අවශ්‍ය `CopyBoth` සහ `pgoutput` v1–v4 codec.

අසමාන්තර runtime මත රඳා නොපවතින අතර socket එකක් දරා නොසිටී. පැකට් ලැබුණු බයිට්වලට කෙළින්ම borrow වේ; encode කළ දත්ත caller සපයන `WireBuf` වෙත ලියන අතර, network layer එකට pool කළ send block වලට කෙළින්ම ලියා in-place ලෙස බයිට් හතරක දිග ආපසු පුරවන්න පුළුවන්. Fragmentation සහ packet coalescing network layer විසින් කළමනාකරණය කරන අතර, මෙම crate එකෙන් එක frame එකක බයිට් සංඛ්‍යාව සහ parameter සංඛ්‍යාව පමණක් validate කරයි.

Extended query වල `Parse` parameter OID, `Bind` parameter අගයන් සහ format code සාමාන්‍ය scale තුළ කෙළින්ම inline ගබඩා වේ (parameter 8ක්, format code 2ක්); සෑම message එකක්ම මෙම list සඳහා වෙනම heap allocation කරන්නේ නැත; inline capacity ඉක්මවූ විට පමණක් heap වෙත fallback වේ.

Startup අදියරේදී v3.0 සිට v3.2 දක්වා සහාය දක්වයි: `CancelRequest` සහ `BackendKeyData` හි key දිග wire-length අනුව parse වේ; v3.2 හි බයිට් 4 සිට 256 දක්වා key රැගෙන යා හැක. `PG19_PARAMETER_STATUS` මඟින් PG 19 startup සම්පූර්ණ වූ පසු ආපසු යැවිය යුතු standard parameter ලබා දෙයි.

## භාවිතය

### පැකට් සහ frame

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Startup parameter builder එකෙන් borrow වන බැවින්, encoding සම්පූර්ණ වන තුරු ඒවා alive විය යුතුය
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query සහ Sync යනු adjacent පැකට් දෙකක් වන අතර, parser එක එකම byte sequence එකෙන් ඒවා sequentially ගනී
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Extended integer සඳහා fixed OID සහ big-endian binary format භාවිත වේ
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

සම්පූර්ණ උදාහරණය `examples/wire_round_trip.rs` හි ඇත.

Decode කළ ප්‍රතිඵල input බයිට්වලට borrow වන බැවින්, ඊළඟ parse ට පෙර පෙර message එක drop කළ යුතුය.

### සත්‍යාපනය

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // සැබෑ deployment එකකදී verifier pg_authid වෙතින් ලැබේ
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fixed nonce එකක් reproducibility පහසු කරයි; server වෙතට `ServerExchange::random` භාවිත කරන්න පුළුවන්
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

සම්පූර්ණ උදාහරණය `examples/scram_handshake.rs` හි ඇත.

## අතුරුමුහුණත්

### Startup සහ ඉදිරි-පස

- `FeStartupPacket`：`StartupMessage`、`SSLRequest`、`GSSENCRequest`、`CancelRequest`；`CancelRequest` හි `secret` borrowed slice එකක් වන අතර, දිග බයිට් 4 සිට 256 දක්වා සීමා වේ. Startup parameter සඳහා `user`、`database`、`options`、`application_name` accessor ලබා දේ.
- `PROTOCOL_VERSION_3`、`PROTOCOL_VERSION_3_2`：protocol version අංක; `SslRequest { direct }` මඟින් පළමු බයිට්ම TLS ClientHello වන direct TLS සම්බන්ධතාවක් සලකුණු කරයි.
- `PG19_PARAMETER_STATUS`、`SERVER_VERSION`、`SERVER_VERSION_NUM`、`CLIENT_ENCODING`、`DATE_STYLE`、`TIME_ZONE`：PG 19 startup negotiation පරාමිති.
- `StartupParamBuilder`：`name\0value` parameter pair ඒකාකාර ලෙස සම්පූර්ණ කරයි; `StartupParam` එක එහි බයිට් iterates කරගෙන borrow වේ.
- `FeMessage`：`Query`、`Parse`、`Bind`、`Describe`、`Execute`、`Close`、`Sync`、`Flush`、`Terminate`、`CopyData`、`CopyDone`、`CopyFail`、`PasswordMessage`、`SaslInitialResponse`、`SaslResponse`.
- `AuthKind`：shared `p` flag එක clear-text/MD5 password ලෙසද, SASL response ලෙසද parse කළ යුතුය යන්න තෝරයි.

### පසුපස

- `BeMessage`：සියලු `Authentication*`、`ParameterStatus`、`BackendKeyData`、`ReadyForQuery`、`RowDescription`、`DataRow`、`CommandComplete`、`ParseComplete`、`BindComplete`、`CloseComplete`、`NoData`、`ParameterDescription`、`EmptyQueryResponse`、`NegotiateProtocolVersion`、`ErrorResponse`、`NoticeResponse`、`NotificationResponse`、`CopyInResponse`、`CopyOutResponse`、`CopyBothResponse`、`CopyData`、`CopyDone`、`CopyFail`.
- `ErrorResponse`：සම්පූර්ණ `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` fields.
- `SqlState`：බයිට් පහක SQLSTATE; බහුලව භාවිත වන conditions associated constants ලෙස ලබා දේ; transaction timeout `25P04`、idle-in-transaction timeout `25P03`、lock not available `55P03`、idle session timeout `57P05`、aborted transaction `25P02`、deadlock `40P01` සහ active transaction තුළ අක්‍රිය කර ඇත `25001` ඇතුළත් වේ.
- `FieldDescription`：column නාමය、table OID、attribute අංකය、type OID、width、type modifier සහ format; `new_array` මඟින් 1D array column එකක් නිර්මාණය කරයි; element type එකට array OID එකක් නොමැති විට `None` ආපසු දෙයි.

### Encoding සහ limits

- `WireBuf`：encoding target අතුරුමුහුණත; `Vec<u8>` යනු default implementation; network layer එකට pool කළ send block සඳහා මෙය implement කළ හැකි අතර, එමඟින් පැකට් කෙළින්ම send block වලට ලියන්න පුළුවන්.
- `MAX_FRAME_LEN`：default single-frame limit 64 MiB; නිවේදිත දිග මෙම limit ඉක්මවුවහොත් reject වේ.
- `MAX_UNAUTH_FRAME_LEN`：authentication සම්පූර්ණ වීමට පෙර single-frame limit 16 KiB, unauthenticated connection වලින් buffer amplification වැළැක්වීමට.
- `MAX_PARAM_COUNT`、`MAX_FIELD_COUNT`、`MAX_ARRAY_LEN`：parameter、result column සහ array element count limits.
- `MAX_SASL_METHOD`：එක් authentication request එකකදී announce කළ හැකි SASL mechanism සංඛ්‍යාවේ limit.
- `MAX_STARTUP_PACKET_LEN`：ආරම්භක පැකට් සඳහා උපරිම දිග; PostgreSQL හි බයිට් 10000 ට අනුකූල වේ.

### වර්ග OID සහ Datum

- `array_oid`、`element_oid`、`is_array_oid`、`type_len`：ස්කේලර් OID සහ ඇරේ OID සඳහා ඒකාබද්ධ සිතියම්කරණයක් වන අතර, `anydb_pg_err::OidMap` සහ `SqlType` කෙළින්ම ප්‍රයෝජනයට ගනී; පුනරාවර්ති ඇරේ OID වගුවක් නඩත්තු නොකරයි; `typlen` ස්ථිර-දිග වර්ග ආවරණය කරයි, `cstring` සඳහා `-2` වන අතර `vector` වෙනස්-දිග වර්ගයකි.
- `DynamicOidMap`：පිටපත් ප්‍රවාහයේ `Type ('Y')` අනුව ප්‍රකාශන පැත්තේ ගතික OID ඉගෙන ගනී; OID හෝ වර්ග නම අනුව `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128` සහ `vector` සඳහා ද්විමාර්ගීය සෙවීම් සිදු කරයි.
- `encode_datum_text`、`encode_datum_binary`：පූර්ණ සංඛ්‍යා `itoa` භාවිතයෙන්ද, පාවෙන දශම `zmij` භාවිතයෙන්ද කෙළින්ම ප්‍රතිදාන බෆරයට ලියයි.
- `encode_datum_typed`：ස්තම්භ වර්ගය අනුව `inet` සහ `cidr` සඳහා පෙළ පෙරපද සහ ද්විමය `is_cidr` සංඥා වෙන් කරයි; `timestamptz` පෙළට `+00` ඔෆ්සෙට් එක් කරයි.
- `DecodeBuf`：පෙළ සහ ද්විමය විච්ඡේදනය; පෙළ සහ බයිට්-පෙළ ආදානයෙන් උපයෝගීතා ගනී, `numeric`、කේතනය කළ `bytea`、`vector` සහ ද්විමය `varbit` සඳහා අභ්‍යන්තර බෆරයෙන් උපයෝගීතා ගනී.
- `bool`、සියලු පූර්ණ සංඛ්‍යා දිග් ප්‍රමාණ、`float4`/`float8`、`text`、`bytea`、`uuid`、`timestamp`、`timestamptz`、`date`、`time`、`timetz`、`interval`、`vector`、`jsonb`、`pg_lsn`、`bit`/`varbit`、`inet`/`cidr` සහ `numeric` ආවරණය කරයි.
- `pg_lsn` `Uint8` ලෙස විච්ඡේදනය කරන අතර, `varbit` පෙළ `Text` ලෙස විච්ඡේදනය කරයි; මෙම දෙකටම `Datum` තුළ ස්වාධීන විචලිත නොමැත.
- `timestamp` හි `infinity` සහ බහු-මාන ඇරේ `Datum` ප්‍රකාශන පරාසයට අයත් නොවන බැවින් `Unsupported` දෝෂයක් ආපසු ලබා දේ.
- `encode_array_text`、`decode_array_text`、`encode_array_binary`、`decode_array_binary`：එක්-මාන ඇරේවල පෙළ සහ ද්විමය ආකෘති වන අතර, සෑම මූලද්‍රව්‍යයක්ම නිවේශිත වර්ගය අනුව කේතනය කරයි.
- `encode_record_binary`、`decode_record_binary`：OID 2249 වන නිර්නාමික සංයුක්ත `record` වර්ගයේ ද්විමය ක්ෂේත්‍ර අනුක්‍රමයක් වන අතර, ක්ෂේත්‍ර පැකේජ තම තමන්ගේ වර්ග අනුව කෙළින්ම සංරක්ෂණය කරයි; `text[]` වැනි ඇරේ ඇතුළත් කළ හැක.
- `encode_record_array_binary`、`decode_record_array_binary`：OID 2287 වන `_record` ඇරේවල ද්විමය ආපසු-ඉදිරි පරිවර්තනයක් වන අතර, ඇරේ හිස සහ සෑම මූලද්‍රව්‍යයක දිග ස්ථිර-දිග ව්‍යුහයක් මඟින් විච්ඡේදනය කරයි.
- `ArrayHead`、`ArrayDimHead`、`RecordHead`、`RecordFieldHead`：`zerocopy` ස්ථිර-දිග ව්‍යුහ වන අතර, ලොතර්-එන්ඩියන් `I32`/`U32` භාවිත කරයි; ඇරේ සහ සංයුක්ත වාර්තා සඳහා පෙරපද තවදුරටත් බයිට් ඔෆ්සෙට් අනුව අතින් කපා නොගනී.
- `RECORD_OID`、`RECORD_ARRAY_OID`、`UNKNOWN_OID`：`record`、`_record` සහ `unknown` සඳහා සම්මත OID නියති; `unknown` පරාමිතිය පෙළ සහ ද්විමය ආකෘති දෙකෙහිම පෙළ ලෙස බැඳේ.

### SCRAM සහ MD5

- `ServerSecret`：`SCRAM-SHA-256$<iteration_count>:<salt>$<StoredKey>:<ServerKey>` විච්ඡේදනය කරන්නා, නිර්මාණය කරන්නා සහ ප්‍රතිදානය කරන්නා.
- PBKDF2 ක්‍රියාවට නැංවීමට පෙර පාරිභෝගිකයා සහ සේවාදායකය ට මුරපදයට SASLprep (RFC 4013) යොදයි; සම්මතීකරණය කළ නොහැකි විට PostgreSQL හා අනුකූලව මුල් බයිට්වලට ආපසු හැරේ.
- `ServerExchange`：සේවාදායකයේ තුන්-පියවර අත්සල් කිරීමක්; `client_first` විසින් `server-first-message` ආපසු ලබා දෙන අතර, `client_final` විසින් සනාථය පරීක්ෂා කර `server-final-message` ආපසු ලබා දේ.
- `ClientExchange`：පාරිභෝගික අත්සල් කිරීම; `first`、`final_message`、`verify_server_final`.
- `md5_password`：PostgreSQL හි පැරණි `md5(md5(password || user) || salt)` ප්‍රතිචාරය නිර්මාණය කරයි.

### තාර්කික පිටපත්කරණය

- `ReplMsg`：`CopyBoth` ප්‍රවාහයේ `XLogData` (`'w'`)、`PrimaryKeepalive` (`'k'`)、`StandbyStatusUpdate` (`'r'`) සහ `HotStandbyFeedback` (`'h'`) වේ; කේතනය කිරීමේදී පිටත `CopyData` සලකුණ ඇතුළත් නොකරන අතර, `parse` ද එහි පැකේජය පමණක් පිළිගනී.
- `PgOutputMsg`：`Begin`、`Commit`、`Origin`、`Message ('M')`、`Type`、`Relation`、`Insert`、`Update`、`Delete`、`Truncate` සහ v2 ප්‍රවාහිත ගනුදෙනු, v3 `BeginPrepare ('b')`/දෙ-පියවර ක්‍රියාවලි සහ v4 විස්තාරිත `StreamAbort`; `Prepare` සහ `StreamPrepare` ව්‍යුහය එකම වන අතර, දෙකම `flag` මඟින් ආරම්භ වේ. v2 සිට ප්‍රවාහිත ගනුදෙනු `Message`/`Type`/`Relation` සලකුණු බයිට්වලට පසු කෙළින්ම `xid` සපයන අතර, `parse_in_stream` ද සපයයි.
- `PgOutputVersion`：`V1` සිට `V4` දක්වා; v2/v3 හි `StreamAbort` තුළ `xid` සහ `subxid` පමණක් ඇති අතර, v4 හි `abort_lsn` සහ `abort_time` ද එක් කරයි; කේතනය සහ විච්ඡේදනය සංස්කරණය අනුව ව්‍යුහය දැඩිව තෝරාගනී.
- `TupleData`、`TupleValue`、`OldTuple`: `'n'`、`'u'`、`'t'`、`'b'` යන තීරු අගයන් හතර ශූන්‍ය-පිටපත් ආකාරයෙන් ෆ්‍රේම් බයට් භාග කර ගනී.
- `PgLsn`: `X/YYYYYYYY` හෙක්සාඩෙසිමල් ප්‍රදර්ශනය සහ විශ්ලේෂණය; `PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` යනවා 2000-01-01 යුග ආරම්භයේ සිට විස්ථාපනය දක්වයි.

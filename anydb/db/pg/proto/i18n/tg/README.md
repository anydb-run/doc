# anydb_pg_proto

Кодек-декокеки протоколи сими PostgreSQL v3 дар Rustи пок: дастгирӣ аз паёмҳои ҷониби пешина ва ғафс, дастраси SCRAM-SHA-256 ду ҷониба, форматҳои матнӣ ва бинарӣ бо иштироки мутақобила бо `anydb_base::Datum`, инчунин кодек-декокекҳои `CopyBoth` ва `pgoutput` v1–v4 барои такрори мантиқӣ.

Вобастагӣ ба runtime-и ғайриҳамкор надорад, соҳибии socket-ро ба даст намегирад. Паёмҳо бевосита байтҳои қабулшударо иштинодӣ мегиранд; кодгузорӣ ба `WireBuf`-е, ки бокунанда иҷро мекунад, навишта мешавад; қабати шабака метавонад онро мустақиман ба буфери пулии фиристониш навишта, майдони дарозии чорбайтаеро ҷойгоҳӣ пур кунад. Фарматкунӣ ва пайвасткунӣ аз ҷониби қабати шабака иҷро мешавад; ин crate танҳо шумораи байтҳо ва шумораи параметрҳои ҳар рамзро санҷиш мекунад.

Барои пурсиши васеъшуда, OID-и параметрҳои `Parse`, қимматҳои параметрҳои `Bind` ва кодҳои формати онҳо бо усули дохилӣ ба андозаҳои маъмул нигоҳ дошта мешаванд (8 параметр, 2 коди формат); ин рӯйхатҳо барои ҳар паём ҷудокунии пиринги (heap) иҷро намекунанд. Танҳо вақте, ки аз қобилияти дохилӣ иборат бошад, ҷудокунии пиринг иҷро мешавад.

Марҳилаи оғоз аз v3.0 то v3.2-ро дастгирӣ мекунад: дарозии калиди `CancelRequest` ва `BackendKeyData` аз дарозии симӣ муайян мешавад; v3.2 метавонад калиди 4 то 256 байтаро иҷро кунад. `PG19_PARAMETER_STATUS` параметрҳои стандартии серверро, ки бояд пас аз оғози PostgreSQL 19 бахшида шавад, ба роҳ меорад.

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
  // Параметрҳои оғоз аз builder иштинодӣ мегиранд; то охиршавии кодгузорӣ бояд зинда бошанд
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ва Sync ду паёми ҳамсоя ҳастанд; таҳлилгар аз ҳамон қисми байтҳо бо тартиб мебарорад
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Ададҳои васеъшуда аз OID-и собит ва формати бинарии big-endian истифода мебаранд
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

Барои намунаи пурра ба `examples/wire_round_trip.rs` муроҷиат кунед.

Натиҷаи декодуш аз байтҳои воридот иштинодӣ мегирад, бинобарин пеш аз таҳлили оянда бояд паёми пешироҳро партофтан.

### Аутентификатсия

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Дар муҳити истеҳсолӣ, валидатор аз pg_authid омадааст
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Nonce-и собит такрорпадидашавииро таъмин мекунад; сервер метавонад ба ServerExchange::random гузарад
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

Барои намунаи пурра ба `examples/scram_handshake.rs` муроҷиат кунед.

## API

### Ибтидо ва Фронт-энд

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` дар `CancelRequest` қисми иштинодии байтҳо аст, дарозии маҳдудшуда 4 то 256 байт. Параметрҳои оғоз дастраскунакҳои `user`, `database`, `options` ва `application_name`-ро ошкор мекунанд.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: рақами версияи протокол; `SslRequest { direct }` пайванди TLS-и мустақимро нишон медиҳад, байти аввали он TLS ClientHello аст.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметрҳои музоири ибтидоии PG 19.
- `StartupParamBuilder`: ҷуфтҳои параметри `name\0value`-ро пайваст мекунад; `StartupParam` итератори байтҳоро иштинодӣ мегирад.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: муайян мекунад, ки нишонаи `p`-и уммивӣ чӣ тавр таҳлил мешавад: ҳамчун парол-и матни сода/MD5 ё ҷавоби SASL.

### Бек-энд

- `BeMessage`: ҳамаи `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`-ро дар бар мегирад.
- `ErrorResponse`: майдонҳои пурраи `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE-и панҷбайта; шароитҳои маъмул ҳамчун доимии алоқаманд пешниҳод мешаванд; аз ҷумла саривазкӯфии моил `25P04`, саривазкӯфии моили бекор `25P03`, қулф дастрас нест `55P03`, саривазкӯфии сеанси бекор `57P05`, носозии моил `25P02`, мавҷӯи дарагин `40P01` ва амали манъшуда дар моили фаъол `25001`.
- `FieldDescription`: номи сутун, OID-и ҷадвал, рақами хусусият, OID-и навъ, андоза, тағйирдиҳандаи навъ ва формат; `new_array` сутуни массиви якченакиро истеҳсол мекунад, вақте навъи элемент OID-и массив надорад `None` бармегардонад.

### Кодбандӣ ва Ҳадудҳо

- `WireBuf`: суроғаи рамзгузорӣ; `Vec<u8>` иҷрои пешфарз аст; қабати шабака метавонад барои буфери пулии фиристониш ин суроғаро иҷро кунад ва паёмҳоро бевосита ба буфер навишад.
- `MAX_FRAME_LEN`: ҳадди пешфарзи ҳар рамз 64 MiB; дарозияи эълоншуда, ки аз ин маҳдуд зиёд аст, рад карда мешавад.
- `MAX_UNAUTH_FRAME_LEN`: ҳадди ҳар рамз пеш аз охиршавии ҳастияшunosӣ 16 KiB, барои пешгирӣ аз бузургкунии истифодаи буфер аз пайвандҳои ноҳастияшunos.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ҳадҳои шумораи параметрҳо, шумораи сутунҳои натиҷа ва шумораи элементҳои массив.
- `MAX_SASL_METHOD`: ҳадди шумораи механизми SASL-и эълоншуда дар ягона даъвати ҳастияшunos.
- `MAX_STARTUP_PACKET_LEN`: андозаи максималии бастаи оғоз, бо 10000 байти PostgreSQL мувофиқат мекунад.

### OID-ҳои Намуд ва Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: рабт-ягонаи байни OID-и скалярӣ ва массивӣ, бевосита `anydb_pg_err::OidMap` ва `SqlType`-ро истифода мебарад, безари нигоҳ доштани ҷадвали такрории OID-и массив лозим нест; `typlen` навъҳои андозаи собитро пӯшиш мекунад, `cstring` ҳама `-2` аст, `vector` тағйёркунанда аст.
- `DynamicOidMap`: аз рӯйи `Type ('Y')` дар ҷараёни нусхабардорӣ аз нашркунанда OID-ҳои динамикӣ меомӯзад; барои `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ва `vector` ҷустуҷӯи дуҷониба аз рӯйи OID ё номи навъро дастгирӣ мекунад.
- `encode_datum_text`, `encode_datum_binary`: ададҳои бутун тавассути `itoa` ва ададҳои нуқтаи шиаста тавассути `zmij` мустақиман ба буфери баромад навишта мешаванд.
- `encode_datum_typed`: мувофиқи навъи сутун префикси матнии `inet` ва `cidr`-ро ҳамчунин аломати байнии `is_cidr`-ро фарқ мекунад; ба матни `timestamptz` офсати `+00`-ро илова мекунад.
- `DecodeBuf`: декодкунии матнӣ ва байнии; матн ва занҷираи байтӣ аз вуруд бор мегиранд, дар ҳоле ки `numeric`, `bytea`-и эскейпшуда, `vector` ва `varbit`-и байнӣ аз буфери дохилӣ бор мегиранд.
- `bool`, ҳамаи андозаҳои ададҳои бутун, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ва `numeric`-ро фаро мегирад.
- `pg_lsn` ба `Uint8` декод карда мешавад, матни `varbit` ба `Text` декод карда мешавад; ҳар ду дар `Datum` варианти махсус надоранд.
- `infinity`-и `timestamp` ва массивҳои чандченака аз доираи ифодапазирии `Datum` берун мераванд; хатои `Unsupported` бармегардад.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: шаклҳои матнӣ ва байнии массиви якченака, ки ҳар як унсури он мувофиқи навъи эълоншуда як ба як код карда мешавад.
- `encode_record_binary`, `decode_record_binary`: пайдарпаии майдонҳои байнии навъи мураккаби ношинос `record` (OID 2249); борҳои ҳар як майдон мувофиқи навъи худ бе тағйир нигоҳ дошта мешаванд, массивҳое чун `text[]` метавонанд дохилшуда бошанд.
- `encode_record_array_binary`, `decode_record_array_binary`: гардиши байнии массиви `_record` (OID 2287); сари массив ва дарозии ҳар як унсури он тавассути сохтори андозааш доимӣ яксон таҳлил мешаванд.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: сохторҳои андозааш доимии `zerocopy` бо `I32`/`U32`-и тартиби калон; префиксҳои массив ва сабтҳои мураккаб дигар бо офсати байтӣ дастӣ бурида намешаванд.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: константаҳои стандартии OID барои `record`, `_record` ва `unknown`; параметри `unknown` ҳам дар шакли матнӣ ва ҳам дар шакли байнӣ ба матн пайваст карда мешавад.

### SCRAM ва MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`-ро таҳлил, тавлид ва баромад мекунад.
- Муштарӣ ва сервер пеш аз иҷрои PBKDF2 рамзгузарро бо SASLprep (RFC 4013) нормалӣ мекунанд; агар нормалӣ кардан имконнопазир бошад, ба байтҳои аслӣ бармегарданд, ки бо рафтори PostgreSQL мувофиқ аст.
- `ServerExchange`: дастдӯзӣ сеқадамии серверӣ; `client_first` ба `server-first-message` ҷавоб медиҳад, `client_final` исботро санҷида, ба `server-final-message` ҷавоб медиҳад.
- `ClientExchange`: дастрафти тарафи мусоид; `first`, `final_message`, `verify_server_final`.
- `md5_password`: ҷавоби кӯҳнаи PostgreSQL-ро бо шакли `md5(md5(password || user) || salt)` тавлид мекунад.

### Ташаккали мантиқӣ

- `ReplMsg`: дар ҷараёни `CopyBoth` — `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ва `HotStandbyFeedback` (`'h'`); ҳангоми кодкунӣ нишони берунии `CopyData` сарфи назар карда мешавад ва `parse` низ ҳамин борро қабул мекунад.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, инчунин транзаксияҳои ҷараёнии v2, `BeginPrepare ('b')` ва супоридани дуқадамӣ дар v3 ва `StreamAbort`-и иловакардашуда дар v4; `Prepare` ва `StreamPrepare` як тарҳи якхела доранд ва ҳар ду бо `flag` оғоз мешаванд. Аз v2 ба ин тараф транзаксияҳои ҷараёнӣ `xid`-ро фавран пас аз байтҳои нишонаҳои `Message`/`Type`/`Relation` ҷой медиҳанд ва `parse_in_stream`-ро пешниҳод мекунанд.
- `PgOutputVersion`: аз `V1` то `V4`; `StreamAbort` дар v2/v3 танҳо `xid` ва `subxid`-ро мебардорад, дар v4 бошад `abort_lsn` ва `abort_time` илова мешаванд; кодкунӣ ва декодкунӣ тарҳро қатъиян мувофиқи версия интихоб мекунанд.
- `TupleData`, `TupleValue`, `OldTuple`: байтҳои чаҳор навъи қимати сутун — `'n'`, `'u'`, `'t'` ва `'b'`-ро ба таври zerocopy бор мегиранд.
- `PgLsn`: намоиш ва таҳлили шакли шашназарии `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` ва `PG_EPOCH_UNIX_DAY` офсатро нисбат ба асоси 2000-01-01 пешниҳод мекунанд.

# anydb_pg_proto

Кодеки пурраи Rust барои протоколи симони PostgreSQL v3: паёмҳои қабчаи пешӣ ва охирӣ, дастдоштани SCRAM-SHA-256 дусамта, форматҳои матнӣ ва бинарӣ, ки бо `anydb_base::Datum` мутобиқат мекунанд, ва кодекҳои `CopyBoth` ва `pgoutput` v1–v4 барои такрори мантиқӣ.

Вобастагӣ ба омадгоҳи асинхронӣ нест, бозёрии сокет вуҷуд надорад. Паёмҳо байтҳои гирифташударо мустақиман истифода мебаранд; кодировка ба `WireBuf`, ки аз ҷониби чагони иҷро шудааст, менависад, ки қабчаи шабакаӣ метавонад мустақиман ба буферҳои пули фиристодан нависад ва дар ҷои худ дарозии чорбайтаро пур кунад. Чарчӯбаварӣ ва ҷамъбастӣ аз ҷониби қабчаи шабакаӣ идора карда мешавад; ин кӯдак танҳо миқдори байтҳо ва параметрҳои ҳар чарчӯбаро санҷиш мекунад.

Барои пурсишҳои васеъшуда, OID-ҳои параметрҳои `Parse`, қиматҳои параметрҳои `Bind` ва кодҳои формат ба таври дохилӣ то андозаҳои муштақ (8 параметр, 2 коди формат) нигоҳ дошта мешаванд; барои ин рӯйхатҳо ҷойгиркунии пурраи ҳар як паём иҷро намешавад. Ҷойгиркунии пурра танҳо вақте иҷро мешавад, ки қобилияти дохилӣ аз ҳад гузарад.

Марҳилаи оғоз аз v3.0 то v3.2-ро дастгирӣ мекунад: дарозии калид барои `CancelRequest` ва `BackendKeyData` аз дарозии дар симон парс карда мешавад, ва v3.2 метавонад калидҳоро аз 4 то 256 байт интиқол диҳад. `PG19_PARAMETER_STATUS` рӯйхати параметрҳои стандартиро медорад, ки бояд сервер пас аз анҷоми оғози PG 19 тақдим кунад.

## Истифода

### Паёмҳо ва чарчӯбаҳо

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Параметрҳои оғоз аз сохмонанда истифода мешаванд; онҳо бояд то охиршавии кодировка зинда бошанд
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ва Sync ду паёми ҳамсоя мебошанд; парсер онҳоро пайдарпай аз ҳамон буриши байт мекушояд
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Рақамҳои васеъшуда аз OID-и собит ва формат бинарии big-endian истифода мекунанд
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

Барои намунаи пурра ба `examples/wire_round_trip.rs` нигاه кунед.

Натиҷаҳои декодшуда аз байтҳои воридотӣ қарз мегиранд, бинобар ин паёми пешина пеш аз таҳлили навбат ҳатмӣ нест карда мешавад.

### Аутентификатсия

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Дар истеҳсолот, муайянкунанда аз pg_authid меояд
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Адади доимӣ (nonce) равандро такроршаванда нигоҳ медорад; серверҳо метавонанд ба ServerExchange::random гузаранд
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

Барои намунаи пурра ба `examples/scram_handshake.rs` нигاه кунед.

## API

### Ибтидо ва Фронт-энд

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` дар `CancelRequest` қатъаи қарзгирифта бо маҳдудияти дарозии аз 4 то 256 байт аст. Параметрҳои ибтидоӣ дастрасии `user`, `database`, `options` ва `application_name`-ро нишон медиҳанд.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: рақамҳои версияи протокол; `SslRequest { direct }` пайвастагии мушаххаси TLS-ро нишон медиҳад, ки дар он байти аввал TLS ClientHello мебошад.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметрҳои музоири ибтидоии PG 19.
- `StartupParamBuilder`: ҷуфтҳои параметри `name\0value`-ро ҷойгир мекунад; `StartupParam` итератори байти худро қарз мегирад.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: муайян мекунад, ки оё нишондиҳандаи муштараки `p` ҳамчун паролҳои оддӣ/MD5 ё ҷавоби SASL таҳлил карда шавад.

### Бек-энд

- `BeMessage`: ҳамаи `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: тамоми майдонҳои `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE-и панҷ байта; ҳолатҳои маъмул ҳамчун доимии ассотсиатсияшуда дастрас ҳастанд; шомил аст тайм-аути транзаксия `25P04`, тайм-аути бекордӣ дар дохили транзаксия `25P03`, дастрас набудани қулф `55P03`, тайм-аути сессияи бекор `57P05`, нокомии транзаксия `25P02`, маҳкамшавӣ (deadlock) `40P01`, ва амалии манъшуда дар транзаксияи фаъол `25001`.
- `FieldDescription`: номи сутун, OID-и ҷадвал, рақами хусусият, OID-и намуд, барор, тағйирдиҳандаи намуд, ва шакл; `new_array` сутуни ҳосилаи якбӯҳраеро истеҳсол мекунад ва вақте намуди элемент OID-и ҳосила надошта бошад, `None`-ро бармегардонад.

### Кодбандӣ ва Ҳадудҳо

- `WireBuf`: рӯйпӯши ҳадафи кодбандӣ; `Vec<u8>` амалкунандаи пешфарз аст; қабати шабакаӣ метавонад онро барои буферҳои послони пулӣ ҷорӣ сояд, то паёмҳоро мустақиман ба буфер навозад.
- `MAX_FRAME_LEN`: ҳадуди пешфарзи ҳар рамкаи 64 MiB; дарозии эълоншуда, ки аз ин ҳад зиёд аст, рад карда мешавад.
- `MAX_UNAUTH_FRAME_LEN`: ҳадуди ҳар рамкаи 16 KiB пеш аз охиршавии аутентификатсия, ки аз пайвастҳои ноаутентификатсияшуда дар афзоиши истифодаи буфер пешгирӣ мекунад.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ҳадуди болотарини шумораи параметрҳо, шумораи сутунҳои натиҷа, ва шумораи элементҳои ҳосила.
- `MAX_SASL_METHOD`: ҳадуди болотарини шумораи механизмҳои SASL, ки дар як дархости аутентификатсия эълон шудаанд.
- `MAX_STARTUP_PACKET_LEN`: Калонтарин андозаи пакетаи оғоз, мувофиқи 10000 байти PostgreSQL.

### OID-ҳои Намуд ва Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: равшансозии ягонаи байни OID-ҳои скалярӣ ва ҳосила; бевосита аз `anydb_pg_err::OidMap` ва `SqlType` истифода мебаряд, бе нигоҳ доштани ҷадвали такроршудаи OID-ҳои ҳосила; `typlen` намудҳои андозаи собитаро фаро мегирад, `cstring` ба `-2` баробар аст, `vector` андозаи тағйирёбанда дорад.
- `DynamicOidMap`: OID-ҳои динамикиро аз нашрдиҳанда ба асоси `Type ('Y')` дар ҷараёни репликатсия меомӯзад; ҷустуҷӯи дуравона бо OID ё номи намудро барои `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, ва `vector` дастгирӣ мекунад.
- `encode_datum_text`, `encode_datum_binary`: ададҳои пурра тавассути `itoa` ва ададҳои кушода тавассути `zmij` мустақиман ба буфери барориш навишта мешаванд.
- `encode_datum_typed`: пешсафи матнӣ ва нишонаи байтории `is_cidr`-ро байни `inet` ва `cidr` бар асоси намуди сутун фарқ мекунад; ба матни `timestamptz` офсети `+00` илова мекунад.
- `DecodeBuf`: декоди матнӣ ва байнарӣ; рӯйхатҳои матнӣ ва байтӣ аз даромад иқтибос мекунанд, аммо `numeric`, `bytea`-и эскапшуда, `vector` ва `varbit`-и байнарӣ аз буфери дохилӣ иқтибос мекунанд.
- `bool`, ҳамаи паҳноҳои ададҳои пурра, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ва `numeric`-ро фаро мегирад.
- `pg_lsn` ба `Uint8` ва матни `varbit` ба `Text` декод мешавад; ҳеҷ кадомаш дар `Datum` варианти хос надорад.
- `infinity` барои `timestamp` ва массивҳои бисёрченака дар сарҳади ҳаҷми ифодашавии `Datum` мебошанд; хатои `Unsupported` бармегардад.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: форматҳои матнӣ ва байнарӣ барои массивҳои якченака, ҳар элемент мувофиқи намуди эълоншудаи он код мешавад.
- `encode_record_binary`, `decode_record_binary`: занҷири байтории майдонҳо барои `record`-и мураккаби номаълум (OID 2249); маводи майдонҳо мувофиқи намуди худ бидуни тағйирот нигоҳ дошта мешаванд ва массивҳо мисли `text[]` метавонанд таҳқибшуда бошанд.
- `encode_record_array_binary`, `decode_record_array_binary`: гашташавии байнарӣ барои массивҳои `_record` (OID 2287); сарлавҳаи массив ва дарозии ҳар элемент тавассути сохтори андозасабит таври якхела таҳлил мешавад.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: сохторҳои андозасабети `zerocopy` бо `I32`/`U32`-и big-endian; пешсафҳои массив ва `record`-и мураккаб дигар таври дастӣ бо офсети байт бурида намешаванд.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: доимии OID-и стандартӣ барои `record`, `_record` ва `unknown`; параметрҳои `unknown` дар ҳарду формат: матнӣ ва байнарӣ, ба матн гирда мегиранд.

### SCRAM ва MD5

- `ServerSecret`: таҳлил, эҷод ва баровардани `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Ҳам мусоид ва ҳам сервер пеш аз PBKDF2 ба рақами сир SASLprep (RFC 4013)-ро татбиқ мекунанд; агар нормакуни имконпазир набошад, ба байтҳои хом бармегардад, мувофиқ бо PostgreSQL.
- `ServerExchange`: дастрафти се-марҳилаи тарафи сервер; `client_first` `server-first-message`-ро бармегардонад, `client_final` исботро тасдиқ мекунад ва `server-final-message`-ро бармегардонад.
- `ClientExchange`: дастрафти тарафи мусоид; `first`, `final_message`, `verify_server_final`.
- `md5_password`: ҷавоби PostgreSQL-и кӯҳнаи `md5(md5(password || user) || salt)`-ро истеҳсол мекунад.

### Ташаккали мантиқӣ

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ва `HotStandbyFeedback` (`'h'`) дар оҳанги `CopyBoth`; рамзкунӣ аломати берунаи `CopyData`-ро ғайб мекунад ва `parse` низ маъюдатро қабул мекунад.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, инчунин муомилоти пайвастаи v2, `BeginPrepare ('b')`/ду марҳилаи v3 ва `StreamAbort`-и васеъшудаи v4; `Prepare` ва `StreamPrepare` якчояи умумиро доранд, ҳарду бо `flag` оғоз мекунанд. Аз v2 баъд, муомилоти пайваста `xid`-ро фавран паси байти аломати `Message`/`Type`/`Relation` ҷойгир мекунанд ва `parse_in_stream` пешбинӣ шудааст.
- `PgOutputVersion`: аз `V1` то `V4`; `StreamAbort` дар v2/v3 танҳо `xid` ва `subxid`-ро бармекашонад, v4 `abort_lsn` ва `abort_time`-ро илова мекунад; рамзкунӣ ва рамзкунӣ аз нав ягончояро мувофиқи нусха қатъӣ интихоб мекунанд.
- `TupleData`, `TupleValue`, `OldTuple`: кашидани байтҳои чорчӯба бе кӯчониш барои чор намуди арзиши сутунҳо `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: намоиш ва таҳлили шашдаҳумии `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` ва `PG_EPOCH_UNIX_DAY` муҳаррифро аз асоси 2000-01-01 пешниҳод мекунанд.

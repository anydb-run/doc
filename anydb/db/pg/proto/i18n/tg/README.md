# anydb_pg_proto

Деконструктору конструктори комилан Rust-ӣ барои протоколи хатии PostgreSQL v3: паёмҳои тарафи пеш ва ақиб, дастдодии дуҷонибаи SCRAM-SHA-256, шаклҳои матнӣ ва байнии мутобиқ бо `anydb_base::Datum`, инчунин деконструктору конструкторҳои `CopyBoth` ва `pgoutput` v1–v4 барои репликатсияи мантиқӣ.

Без вобастагӣ ба рунтайми асинхронӣ, бе нигоҳ доштани socket. Паёмҳо мустақиман байтҳои қабулшударо истифода мебаранд; рамзгузорӣ ба `WireBuf`-и татбиқшудаи тарафи даъноканда менависад, қабати шабакавӣ метавонад мустақиман ба блоки фиристодани пулшуда нависад ва дар ҷойи худ дарозии чорбайтаро пур кунад. Тақсим ба порчаҳо ва часпидани паёмҳо ба зиммаи қабати шабакавӣ аст; ин crate танҳо шумораи байтҳо ва параметрҳои як кадрро санҷида мекунад.

OID-ҳои параметрҳои `Parse` барои саволи васеъшуда, қиматҳо ва кодҳои шакли параметрҳои `Bind` дар ҳаҷми маъмулӣ мустақиман дар ҷойи худ ҷойгир мешаванд (8 параметр, 2 коди шакл); ҳар як паём

Дар марҳилаи оғоз версияҳои v3.0 то v3.2 дастгирӣ мешаванд: дарозии калидҳои `CancelRequest` ва `BackendKeyData` мувофиқи дарозии дар шакли онлайнӣ тафсир карда мешавад; v3.2 метавонад калид аз 4 то 256 байт бошад. `PG19_PARAMETER_STATUS` параметрҳои стандартиро нишон медиҳад, ки бояд пас аз омода шудани оғози PG 19 баргардонида шаванд.

## Истифода

### Паёмҳо ва кадрҳо

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Параметрҳои оғоз аз builder қарз доранд ва то иҷрои рамзгузорӣ бояд зинда нигоҳ дошта шаванд
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query ва Sync ду паёми ҳамсоя мебошанд, тафсиргар онҳоро пайдарпай аз ҳамон қитъаи байт мегирад
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Шумораҳои тавсеаёфта OID-и собит ва формати байтории big-endian-ро истифода мебаранд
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

Намунаи пурра дар `examples/wire_round_trip.rs` оварда шудааст.

Натиҷаи декодкунӣ ба байтҳои вурудӣ такя мекунад, бинобар ин пеш аз тафсири навбатӣ бояд паёми қаблӣ хориҷ карда шавад.

### Тасдиқи ҳувият

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Дар ҷойгиркунии воқеӣ verifier аз pg_authid гирифта мешавад
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // nonce-и собит такрорпазирро осон мекунад; сервер метавонад ба ServerExchange::random гузарад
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

Намунаи пурра дар `examples/scram_handshake.rs` оварда шудааст.

## Интерфейс

### Оғоз ва қисми пеш

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret`-и `CancelRequest` буриши қарздода буда, маҳдудияти дарозии он аз 4 то 256 байт аст. Параметрҳои оғоз аксессорҳои `user`, `database`, `options` ва `application_name`-ро пешниҳод мекунанд.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: рақамҳои версияи протокол; `SslRequest { direct }` пайвастшавии мустақими TLS-ро ишора мекунад, ки дар он байти аввал аллакай TLS ClientHello мебошад.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметрҳои музокироти оғози PG 19.
- `StartupParamBuilder`: ҷуфтҳои параметрии `name\0value`-ро мепайвандад; `StartupParam` ба итератсияи байтҳои он такя мекунад.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: муайян мекунад, ки тамғаи муштараки `p` мувофиқи рамзи матни содда/MD5 ё посухи SASL тафсир карда шавад.

### Қисми қафо

- `BeMessage`: ҳамаи `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: майдонҳои пурраи `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE-и панҷбайта; шароитҳои серистифода тавассути константаҳои алоқаманд пешниҳод мешаванд; аз ҷумла гузари муҳлати транзаксия `25P04`, гузари муҳлати транзаксияи бефаъолият `25P03`, дастраснабудани қулф `55P03`, гузари муҳлати нишасти бефаъолият `57P05`, транзаксияи ноком `25P02`, қулфшавии марговар `40P01` ва амалиёти мамнӯъ дар дохили транзаксияи фаъол `25001`.
- `FieldDescription`: номи сутун, OID-и ҷадвал, рақами хусусият, OID-и навъ, андоза, модификатори навъ ва формат; `new_array` сутуни массиви якченака месозад ва агар навъи унсур OID-и массив надорад, `None`-ро бармегардонад.

### Рамзгузорӣ ва маҳдудиятҳо

- `WireBuf`: интерфейси ҳадафи рамзгузорӣ, `Vec<u8>` иҷрои пешфарз аст; қабати шабака метавонад онро барои блоки фиристодани pool-шуда иҷро кунад, то паёмҳо мустақиман ба блоки фиристодан навишта шаванд.
- `MAX_FRAME_LEN`: ҳадди болоии пешфарзи як кадр 64 MiB аст; ҳар гуна дарозии эълоншуда, ки аз ин ҳад зиёд бошад, рад карда мешавад.
- `MAX_UNAUTH_FRAME_LEN`: ҳадди болоии як кадр пеш аз иҷрои тасдиқи ҳувият 16 KiB аст, то буфери пайвастшавии тасдиқнашуда аз ҳад зиёд нашавад.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ҳадди болоии шумораи параметрҳо, сутунҳои натиҷа ва унсурҳои массив.
- `MAX_SASL_METHOD`: ҳадди болоии шумораи механизмҳои SASL, ки дар як дархости тасдиқи ҳувият эълон мешаванд.
- `MAX_STARTUP_PACKET_LEN`: ҳадди болоии бастаи оғоз, ки ба 10000 байти PostgreSQL мувофиқ аст.

### OID-и навъ ва Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ҳамгироии ягонаи OID-ҳои скалярӣ ва массивӣ; `anydb_pg_err::OidMap` ва `SqlType` мустақиман истифода мешаванд ва ҷадвали такрории OID-ҳои массив нигоҳ дошта намешавад; `typlen` навъҳои дорои андозаи собитро фаро мегирад, `cstring` қимати `-2` дорад ва `vector` андозааш тағйирёбанда аст.
- `DynamicOidMap`: OID-ҳои динамии пахшкунанда тавассути `Type ('Y')` дар ҷараёни нусхабардорӣ омӯхта мешаванд; бо OID ё номи навъ ба таври дуҷониба `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` ва `vector`-ро меҷӯяд.
- `encode_datum_text`, `encode_datum_binary`: ададҳои бутун бо `itoa` ва ададҳои нуқтаи шиност бо `zmij` мустақиман ба буфери баромад навишта мешаванд.
- `encode_datum_typed`: мувофиқи навъи сутун префикси матнии `inet` ва `cidr` ҳамчунин аломати байнии `is_cidr`-ро фарқ мекунад; ба матни `timestamptz` офсати `+00` илова мешавад.
- `DecodeBuf`: декодкунии матнӣ ва байнӣ; матн ва занҷирҳои байтӣ аз вуруд қарз мегиранд, дар ҳоле ки `numeric`, `bytea`-и пас аз эскейп, `vector` ва `varbit`-и байнӣ аз буфери дохилӣ қарз мегиранд.
- `bool`, ҳамаи андозаҳои ададҳои бутун, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` ва `numeric` фаро гирифта мешаванд.
- `pg_lsn` ба `Uint8` декод карда мешавад ва матни `varbit` ба `Text` декод карда мешавад; ҳар ду дар `Datum` варианти мустақил надоранд.
- `infinity`-и `timestamp` ва массивҳои чандченака дар доираи ифодаи `Datum` ҷой надоранд ва хатои `Unsupported` бармегардонанд.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: шаклҳои матнӣ ва байнии массиви якченака, ки ҳар як унсурро мувофиқи навъи эълоншуда рамзгузорӣ мекунанд.
- `encode_record_binary`, `decode_record_binary`: пайдарпаии майдонҳои байнии `record`-и мураккаби ношинос (OID 2249); бори майдонҳо мувофиқи навъи худ бе тағйир нигоҳ дошта мешаванд ва массивҳое мисли `text[]`-ро метавон дарунашон ҷой дод.
- `encode_record_array_binary`, `decode_record_array_binary`: гардиши байнии массиви `_record` (OID 2287); сари массив ва дарозии ҳар як унсур бо сохтори андозааш собит таҳлил мешаванд.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: сохторҳои андозааш собити `zerocopy`, ки `I32`/`U32`-и big-endian-ро истифода мебаранд; префиксҳои массив ва сабтҳои мураккаб дигар бо офсати байтӣ дастӣ бурида намешаванд.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: константаҳои стандартии OID барои `record`, `_record` ва `unknown`; параметри `unknown` ҳам дар шакли матнӣ ва ҳам дар шакли байнӣ ҳамчун матн баста мешавад.

### SCRAM ва MD5

- `ServerSecret`: таҳлил, тавлид ва баромад кардани `SCRAM-SHA-256$<шумораи такрорҳо>:<намък>$<StoredKey>:<ServerKey>`.
- Муштарӣ ва сервер пеш аз PBKDF2 ба калимаи гузар SASLprep (RFC 4013)-ро татбиқ мекунанд; агар стандартизатсия имконнопазир бошад, ба байтҳои аслӣ бармегарданд, ки бо PostgreSQL мувофиқ аст.
- `ServerExchange`: мувофиқаи сеқадамии сервер; `client_first` ба `server-first-message` ҷавоб медиҳад ва `client_final` исботро санҷида, `server-final-message`-ро бармегардонад.
- `ClientExchange`: мувофиқаи муштарӣ; `first`, `final_message`, `verify_server_final`.
- `md5_password`: ҷавоби кӯҳнаи PostgreSQL-ро бо шакли `md5(md5(password || user) || salt)` тавлид мекунад.

### Нусхабардории мантиқӣ

- `ReplMsg`: дар ҷараёни `CopyBoth` — `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) ва `HotStandbyFeedback` (`'h'`); ҳангоми рамзгузорӣ нишони берунии `CopyData` илова намешавад ва `parse` низ маҳз борашро қабул мекунад.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, инчунин транзаксияҳои ҷараёнии v2, `BeginPrepare ('b')` ва транзаксияҳои дуқадамӣ дар v3 ва `StreamAbort`-и васеъшуда дар v4; тарҳи `Prepare` ва `StreamPrepare` якхела буда, ҳар ду бо `flag` оғоз мешаванд. Аз v2 баъд транзаксияҳои ҷараёнӣ пас аз байтҳои нишонавии `Message`/`Type`/`Relation` мустақиман `xid`-ро меоранд ва `parse_in_stream`-ро пешниҳод мекунанд.
- `PgOutputVersion`: аз `V1` то `V4`; дар v2/v3 `StreamAbort` танҳо `xid` ва `subxid` дорад, дар v4 бошад `abort_lsn` ва `abort_time` низ илова мешаванд; рамзгузорӣ ва декодкунӣ тарҳро қатъиян мувофиқи версия интихоб мекунанд.
- `TupleData`、`TupleValue`、`OldTuple`: чор навъи қимати сутунҳо (`'n'`, `'u'`, `'t'`, `'b'`) байтҳои чаҳорчӯбаро бо нулнусхабардорӣ истифода мебаранд.
- `PgLsn`: намоиш ва таҳлил бо системаи шашдаҳӣ дар шакли `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` ва `PG_EPOCH_UNIX_DAY` фарқи эпоха аз 2000-01-01-ро нишон медиҳанд.

# anydb_pg_proto

PostgreSQL v3 сызык протоколе өчен саф Rustта ясалган кодлау-кодтан чыгару модуле: алгы һәм арткы як хәбәрләре, SCRAM-SHA-256 ике яклы кул селтәшүе, `anydb_base::Datum` белән эшләүче текст һәм бинар форматлар, шулай ук логик күчерү өчен кирәкле `CopyBoth` һәм `pgoutput` v1–v4 кодлау-кодтан чыгару.

Асинхрон эшләү мохитенә бәйле түгел һәм socket тотып тормый. Хәбәрләр кабул ителгән байтлардан турыдан-туры алына; кодлау нәтиҗәсе чакыручы яктан тормышка ашырылган `WireBuf`ка языла, ә челтәр катламы аны пулдагы җибәрү блогына турыдан-туры язып, урынында дүрт байтлы озынлыкны кире тутыра ала. Бүленү һәм пакетлар ябышып калу белән челтәр катламы шөгыльләнә, ә бу crate бер кадрның байтлар санын һәм параметрлар санын гына тикшерә.

Киңәйтелгән соравларның `Parse` параметры OIDлары, `Bind` параметры кыйммәтләре һәм формат кодлары гадәти күләмдә турыдан-туры эчке массивта саклана (8 параметр, 2 формат коды); һәр хәбәр бу исемлекләр өчен аерым калдык хәтерен бүлми, эчке сыйдырышлыктан ашкан очракта гына калдыкка күчә.

Башлангыч этапта v3.0–v3.2 версияләре хуплана: `CancelRequest` һәм `BackendKeyData` ачкычларының озынлыгы чынлыктагы озынлык буенча аңлашыла; v3.2 версиясендә 4тән 256 байтка кадәр ачкыч булырга мөмкин. `PG19_PARAMETER_STATUS` PG 19 башлангыч эшләнешен тәмамлагач кайтарылырга тиешле стандарт параметрларны күрсәтә.

## Куллану

### Хәбәрләр һәм кадрлар

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Башлангыч параметрлар builderдан алына, шуңа кодлау тәмамланганчы алар сакланып калырга тиеш
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Сорау һәм Sync — янәшә урнашкан ике хәбәр; аңлаткыч аларны бер үк байт өлешеннән бер-бер артлы ала
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Киңәйтелгән бөтен саннар даими OID һәм зур-тәгәрмәчле бинар формат куллана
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

Тулы мисалны `examples/wire_round_trip.rs` файлында карагыз.

Кодтан чыгару нәтиҗәсе кереш байтларыннан алына, шуңа күрә киләсе аңлату алдыннан алдагы хәбәрне ташларга кирәк.

### Аутентификация

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Чын куллануда verifier `pg_authid`дан алына
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Даими nonce мисалны кабатлауны җиңеләйтә; сервер аны `ServerExchange::random` белән алыштыра ала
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

Тулы мисалны `examples/scram_handshake.rs` файлында карагыз.

## Интерфейслар

### Башлангыч эшләнеш һәм алгы як

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`ның `secret` кысымы алынган slice булып, аның озынлыгы 4тән 256 байтка кадәр чикләнә. Башлангыч параметрлар өчен `user`, `database`, `options`, `application_name` керүчеләре бирелә.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: протокол версиясе номерлары; `SslRequest { direct }` беренче байттан ук TLS ClientHello булган туры TLS тоташуын билгели.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 башлангыч килешү параметрлары.
- `StartupParamBuilder`: `name\0value` параметр парларын берләштерә; `StartupParam` аның байтлар итераторыннан алына.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: уртак `p` билгесенең яту язмасы/MD5 пароле яки SASL җавабы буенча аңлатылачак икәнен сайлый.

### Арткы як

- `BeMessage`: барлык `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: тулы `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` кырлары.
- `SqlState`: биш байтлы SQLSTATE; еш очрый торган шартлар тиешле константалар белән бирелә: транзакция вакыты чигенә җитү — `25P04`, буш транзакция вакыты чигенә җитү — `25P03`, бикләү мөмкин түгел — `55P03`, буш утыру вакыты чигенә җитү — `57P05`, уңышсыз транзакция — `25P02`, үтерешле бәйләнеш — `40P01`, ә актив транзакция эчендәге тыелган гамәл — `25001`.
- `FieldDescription`: багана исеме, таблица OIDы, атрибут номеры, тип OIDы, киңлек, тип модификаторы һәм формат; `new_array` бер үлчәмле массив баганасын булдыра, ә элемент типының массив OIDы булмаса, `None` кайтара.

### Кодлау һәм чикләүләр

- `WireBuf`: кодлау максаты интерфейсы; `Vec<u8>` — аның стандарт тормышка ашырылышы. Челтәр катламы аны пулдагы җибәрү блогы өчен тормышка ашырып, хәбәрләрне турыдан-туры шул блокка яза ала.
- `MAX_FRAME_LEN`: бер кадрның максималь күләме — 64 MiB; игълан ителгән озынлык бу чиктән артса, ул кире кагыла.
- `MAX_UNAUTH_FRAME_LEN`: аутентификация тәмамланганчы бер кадрның максималь күләме — 16 KiB; бу аутентификация үтмәгән тоташуларның буферларны арттыруына юл куймый.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: параметрлар, нәтиҗә баганалары һәм массив элементлары санының максималь чикләре.
- `MAX_SASL_METHOD`: бер аутентификация соравында игълан ителә торган SASL механизмнарының максималь саны.
- `MAX_STARTUP_PACKET_LEN`: старт пакетларының максималь озынлыгы, PostgreSQL-дагы 10000 байтка туры килә.

### Төрләрнең OID-лары һәм Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: скаляр һәм массив OID-ларын бердәм чагыштыру; `anydb_pg_err::OidMap` белән `SqlType` турыдан-туры кулланыла, кабатланган массив OID-лары таблицасы аерым алып барылмый; `typlen` даими киңлектәге төрләр өчен өстенлек итә, `cstring` өчен `-2`, `vector` өчен үзгәрүчән озынлык билгеләнә.
- `DynamicOidMap`: күчереп йөкләү агымындагы `Type ('Y')` буенча чыгару ягының динамик OID-ларын өйрәнә; OID яки төр исеменә карап `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` һәм `vector` төрләрен ике яклы эзләүне тәэмин итә.
- `encode_datum_text`, `encode_datum_binary`: бөтен саннарны `itoa`, флотир саннарны `zmij` ярдәмендә чыгу буферына турыдан-туры яза.
- `encode_datum_typed`: багана төренә карап `inet` белән `cidr` өчен текст префиксларын һәм бинар `is_cidr` билгесен аера; `timestamptz` текстына `+00` тайпылышын өсти.
- `DecodeBuf`: текстны һәм бинар мәгълүматны декодлый; текст белән байтлар эзлеклелеге кереш мәгълүматтан файдалана, ә `numeric`, кабат кодланган `bytea`, `vector` һәм бинар `varbit` эчке буфердан файдалана.
- `bool`, барлык бөтен сан киңлекләре, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` һәм `numeric` төрләрен каплап чыга.
- `pg_lsn` `Uint8` итеп декодлана, `varbit` тексты `Text` итеп декодлана; икесенең дә `Datum` эчендә аерым вариантлары юк.
- `timestamp`-ның `infinity` кыйммәте һәм күпүлчәмле массивлар `Datum` белән белдерү мөмкинлекләре даирәсенә керми, шуңа күрә `Unsupported` хатасы кайтарыла.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: берүлчәмле массивларның текст һәм бинар форматлары; элементлар белгеләнгән төр буенча аерым-аерым кодлана.
- `encode_record_binary`, `decode_record_binary`: аноним составлы `record` (OID 2249) өчен бинар кырлар эзлеклелеге; кырларның йөкләмәләре үз төрләре буенча үзгәрешсез саклана, эченә `text[]` кебек массивларны кертеп була.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` массивының (OID 2287) бинар керү-чыгу форматы; массив башы һәм һәр элементның озынлыгы бердәм даими киңлектәге структура ярдәмендә аңлашыла.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` өчен даими киңлектәге структуралар; зур төгәллекле `I32`/`U32` кулланыла, массивлар һәм составлы `record`-ларның префиксларын байт тайпылышлары буенча кулдан кисеп алу кирәкми.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` һәм `unknown` өчен стандарт OID константалары; `unknown` параметры текст һәм бинар форматларда да текст рәвешендә бәйләнә.

### SCRAM һәм MD5

- `ServerSecret`: `SCRAM-SHA-256$<итерацияләр саны>:<тоз>$<StoredKey>:<ServerKey>` форматын аңлау, булдыру һәм чыгару.
- клиент белән сервер PBKDF2 алдыннан парольга SASLprep (RFC 4013) куллана; нормальләштереп булмаса, PostgreSQL белән бердәй рәвештә башлангыч байтларга кайта.
- `ServerExchange`: серверның өч адымлы кул селтәшүе; `client_first` `server-first-message` кайтара, `client_final` расламаны тикшерә һәм `server-final-message` кайтара.
- `ClientExchange`: клиентның кул селтәшүе; `first`, `final_message`, `verify_server_final`.
- `md5_password`: PostgreSQL-ның иске `md5(md5(password || user) || salt)` җавабын булдыра.

### Логик күчереп йөкләү

- `ReplMsg`: `CopyBoth` агымындагы `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) һәм `HotStandbyFeedback` (`'h'`); кодлаганда тышкы `CopyData` билгесе кушылмый, `parse` та шулай ук аның йөкләмәсен кабул итә.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, шулай ук v2 агымлы транзакцияләре, v3 `BeginPrepare ('b')`/ике этаплы операцияләр һәм v4 киңәйтелгән `StreamAbort`; `Prepare` белән `StreamPrepare` структуралары бер үк, икесе дә `flag` белән башлана. v2дән башлап агымлы транзакцияләр `Message`/`Type`/`Relation` билгеләре байтларыннан соң турыдан-туры `xid` белән дәвам итә һәм `parse_in_stream` тәэмин ителә.
- `PgOutputVersion`: `V1`дән `V4`гә кадәр; `StreamAbort` v2/v3 версияләрендә `xid` белән `subxid` гына эченә ала, v4тә өстәмә рәвештә `abort_lsn` һәм `abort_time` кертелә; кодлау һәм декодлау структурасы версиягә катгый туры китерелә.
- `TupleData`、`TupleValue`、`OldTuple`：`'n'`、`'u'`、`'t'`、`'b'` — дүрт төрле багана кыйммәте нуль-күчерү белән кадр байтларын ала.
- `PgLsn`：`X/YYYYYYYY` — уналтылык форматта күрсәтү һәм таллау; `PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` — 2000-01-01 чорына карата тайм-офсетлар бирә.

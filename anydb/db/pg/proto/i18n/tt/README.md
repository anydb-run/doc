# anydb_pg_proto

Rust белән тулысынча төзелгән PostgreSQL v3 сызык протоколы кодер-декодеры: алгы һәм арткы өлеш хәбәрләрен, ике яклы SCRAM-SHA-256 кул тотышын, `anydb_base::Datum` белән үзара эшләүче текст һәм икеле форматларны, шулай ук логик копияләү өчен `CopyBoth` һәм `pgoutput` v1–v4 кодер-декодерларын хуплый.

Асинхронлы runtime-га бәйлелек юк, socket милкиятен тотомаый. Хәбәрләр кабул ителгән байтларны турыдан-туры алып кулла; кодлау чакыручы тәрәп тормышга ашырган `WireBuf`-ка яза, тарау катламы аны турыдан-туры пуллы җибәрү буферына яза ала һәм урында дүрт байтлы озынлык кыйммәтен тутыра. Фрәмнәрне төзү һәм берләштерү тарау катламы тарафыннан эшкәrtelä; бу crate һәр фрәмнең байт санын һәм параметр санын гына тикшерә.

Киңәйтелгән сорав өчен `Parse`-ның параметр OID-лары, `Bind`-ның параметр кыйммәтләре һәм формат кодлары гадәти зурлыкларда эчке рәвештә саклана (8 параметр, 2 формат коды); бу исемлекләр һәр хәбәр өчен урта хәтердә бүленмәй. Бары тик эчке сыйдырышлык чигеннән чыкканда гына урта хәтердә бүлү башлана.

Башлау этабы v3.0-тан v3.2-гә кадәр хуплана: `CancelRequest` һәм `BackendKeyData`-ның ачар озынлыгы сызыктагы озынлыктан ачыла, v3.2 4-тән 256 байтлы ачарларны күтәрә ала. `PG19_PARAMETER_STATUS` PG 19 башлаудан соң сервер хәбәр итәрлек стандарт параметрларны исемликли.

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
  // Башлау параметрлары builder-дан алып кулланыла; кодлау тәмамлангачка кадәр яшәве кирәк
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query һәм Sync - ике ян-як хәбәр; анализлаучы шул ук байт кисәгеннән үз-үзеннән алып чыга
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Киңәйтелгән бөтен саннар билгеләнгән OID һәм зур тәртипте икеле форматта кулланыла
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

Тулы мисалны `examples/wire_round_trip.rs` файлыннан карагыз.

Декодлау нәтиҗәсе кертем байтларыннан алып кулланыла, шуңа күрә яңа хәбәр анализланганчы әлдаүге хәбәрне ташларга кирәк.

### Аутентификация

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Үткәрелгән тирәлектә валидатор pg_authid-тан алына
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Билгеле nonce кабатланырлыклыкны тәэмин итә; сервер `ServerExchange::random`-га күчерергә мөмкин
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

Тулы мисалны `examples/scram_handshake.rs` файлыннан карагыз.

## API

### Башлау һәм Алгы өлеш

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-тагы `secret` - алып кулланылган кисәк, озынлыгы 4-тән 256 байтка чикләнгән. Башлау параметрлары `user`, `database`, `options` һәм `application_name` аксессорларны күрсәтә.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: протокол номер кыйммәтләре; `SslRequest { direct }` турыдан-туры TLS бәйләнешен билгели, аның беренче байты - TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 башлау килешү параметрлары.
- `StartupParamBuilder`: `name\0value` параметр парларын берләштерә; `StartupParam` аның байт итераторын алып кулла.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: уртак `p` билгесенең ачык/MD5 парол буларак яки SASL җавабы буларак ачылуга билгели.

### Ар өлеше

- `BeMessage`: барлык `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`-ләрне үз эченә ала.
- `ErrorResponse`: тулы `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` кыйммәтләре.
- `SqlState`: биш байтлы SQLSTATE; гадәти шартлар бәйле константалар рәвешендә бирелә; транзакция вакыты чиге `25P04`, буш транзакция вакыты чиге `25P03`, блокировка алу булмый `55P03`, буш сессия вакыты чиге `57P05`, транзакция уңышсыз `25P02`, үлемең туплану `40P01`, актив транзакциядә тыелган операцияләр `25001`.
- `FieldDescription`: баган исемен, таблица OID-ы, атрибут номерын, тип OID-ы, киңлек, тип модификаторы һәм формат; `new_array` бер үлчәмле массив багасын тудыра, элемент типның массив OID-ы булмаса `None` кайтарыла.

### Кодлау һәм чикләр

- `WireBuf`: кодлау максаты интерфейсе; `Vec<u8>` - башлангыч тормышга ашыру; тарау катламы пуллы җибәрү буферы өчен бу интерфейсны тормышга ашырып, хәбәрләрне турыдан-туры буферга язергә мөмкин.
- `MAX_FRAME_LEN`: фрәм буенча башлангыч чик 64 MiB; идекләнгән озынлык бу чиктән артык булса кире батыла.
- `MAX_UNAUTH_FRAME_LEN`: авторизация тәмамланганчы фрәм буенча чик 16 KiB, авторизацияләнмәгән бәйләнешләрнең буфер куллануын киңәйтүдән саклый.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: параметр саны, нәтиҗә баганалары саны һәм массив элементлары саны өчен чикләр.
- `MAX_SASL_METHOD`: бер авторизация соравында игълан ителгән SASL механизмнәр саны чиге.
- `MAX_STARTUP_PACKET_LEN`: башлау пакетының иң зур зурлыгы, PostgreSQL-ның 10000 байт белән туры килә.

### Тип OIDs һәм Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: скаляр һәм массив OID-лары арасында бертенке сикереш, `anydb_pg_err::OidMap` һәм `SqlType`-ны турыдан-туры куллана, кабат массив OID исемлеген тоту кирәк түгел; `typlen` билгеле озынлыклы типларны каплый, `cstring` - `-2`, `vector` - үзгәрмәүчән озынлыклы.
- `DynamicOidMap`: репликация агымындагы `Type ('Y')` тамгасы аша нәшер итүчедән динамик OIDларны өйрәнә; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` һәм `vector` өчен OID яки тип исеме буенча ике яклы эзләүне хуплый.
- `encode_datum_text`, `encode_datum_binary`: бөтен саннар `itoa` ярдәмендә, үзгәрүчән төрле саннар `zmij` ярдәмендә турыдан-туры чыгару буферына языла.
- `encode_datum_typed`: багана типына карап `inet` һәм `cidr` өчен текст префиксларын, шулай ук бинар `is_cidr` билгесен аера; `timestamptz` текстына `+00` тайпылышын өсти.
- `DecodeBuf`: текстны һәм бинар мәгълүматны декодлый; текст белән байтлар эзлеклелеге керештән алына, ә `numeric`, экранирланган `bytea`, `vector` һәм бинар `varbit` эчке буфердан алына.
- `bool`, бөтен сан киңлекләре, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` һәм `numeric`не колачлый.
- `pg_lsn` `Uint8` итеп декодлана, `varbit` тексты `Text` итеп декодлана; икесенең дә `Datum`да аерым вариантлары юк.
- `timestamp`ның `infinity` кыйммәте һәм күпүлчәмле массивлар `Datum`ның белдерү мөмкинлекләреннән чыга; бу очракта `Unsupported` хатасы кайтарыла.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: бер үлчәмле массивларның текст һәм бинар форматлары; һәр элемент үзенең белдерелгән типы буенча аерым-аерым кодлана.
- `encode_record_binary`, `decode_record_binary`: исемсез `record` составлы типының (OID 2249) бинар кырлар эзлеклелеге; һәр кырның йөкләмәсе үз типы буенча үзгәрешсез калдырыла, ә `text[]` кебек массивлар эч эчкә кертелә ала.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` массивының (OID 2287) бинар керү-чыгуы; массив башы һәм һәр элементның озынлыгы бер үк зурлыктагы структура ярдәмендә бердәй аңлаштырыла.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: зур-ахыргы тәртиптәге `I32`/`U32` кулланучы `zerocopy` бер үк зурлыктагы структуралар; массивлар һәм составлы `record`ларның префикслары хәзер байт тайпылышы буенча кулдан кисеп алынмый.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` һәм `unknown` өчен стандарт OID константалары; `unknown` параметры текст һәм бинар форматларда да текстка бәйләнә.

### SCRAM һәм MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` форматын аңлаштыра, генерацияли һәм чыгара.
- клиент та, сервер да PBKDF2не башкару алдыннан парольга SASLprep (RFC 4013) нормальләштерүен куллана; нормальләштереп булмаса, PostgreSQL эшчәнлегенә туры килгәнчә, башлангыч байтларга күчә.
- `ServerExchange`: өч адымлы сервер кул селтәве; `client_first` `server-first-message` кайтара, ә `client_final` расламаны тикшереп, `server-final-message` кайтара.
- `ClientExchange`: клиент ягындагы электрон рукушказ; `first`, `final_message`, `verify_server_final`.
- `md5_password`: PostgreSQLның иске версиясендәге `md5(md5(password || user) || salt)` җавабын генерацияли.

### Логик репликация

- `ReplMsg`: `CopyBoth` агымындагы `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) һәм `HotStandbyFeedback` (`'h'`); кодлаганда тышкы `CopyData` тамгасы төшереп калдырыла, ә `parse` дә шушы йөкләмәне кабул итә.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, шулай ук v2 агымлы транзакцияләре, v3 `BeginPrepare ('b')`/ике этаплы тапшыру һәм v4 өстәмәләре булган `StreamAbort`; `Prepare` белән `StreamPrepare` бер үк урнашуны уртак куллана һәм икесе дә `flag` белән башлана. v2дән башлап агымлы транзакцияләр `xid`не `Message`/`Type`/`Relation` тамга байтларыннан соң ук куйдыра һәм `parse_in_stream` мөмкинлеген тәкъдим итә.
- `PgOutputVersion`: `V1`дән `V4`гә кадәр; `StreamAbort` v2/v3тә бары тик `xid` һәм `subxid`не йөртә, ә v4тә `abort_lsn` һәм `abort_time` өстәлә; кодлау һәм декодлау урнашуны версиягә карап төгәл сайлый.
- `TupleData`, `TupleValue`, `OldTuple`: дүрт багана кыйммәте типы — `'n'`, `'u'`, `'t'`, `'b'` — өчен кадр байтларын нуль-күчермәле рәвештә ала.
- `PgLsn`: `X/YYYYYYYY` форматындагы уналтылык күрсәтелешне һәм аңлаштыруны башкара; `PG_EPOCH_UNIX_MICRO` һәм `PG_EPOCH_UNIX_DAY` 2000-01-01 эпохасына карата тайпылышларны бирә.

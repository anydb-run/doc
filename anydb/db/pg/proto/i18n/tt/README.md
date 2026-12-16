# anydb_pg_proto

ПостgreSQL v3 сызык протоколы өчен саф Rust кодек: алдынгы һәм арткы өлеш хәбәрләре, ике яклы SCRAM-SHA-256 тиргәшүе, `anydb_base::Datum` белән үзара бәйле текст һәм бинар формалар, шулай ук логик репликация өчен `CopyBoth` һәм `pgoutput` v1–v4 кодеклары.

Асинхрон рантаймга бәйлелек юк, сокет иялеге юк. Хәбәрләр кабул ителгән байтларны турыдан-туры кире ала; кодлау чакыручы тарафыннан гамәлгә алып килгән `WireBuf`ка яза, аны торак катламы пулланган җибәрү буферларына турыдан-туры яза ала һәм дүрт байтлы озынлыкны урынында тулыландыра. Кадрлау һәм берләштерү торак катламы тарафыннан эшкә алына; бу крант фәкать кадр артынча байт санын һәм параметрлар санын тикшерә.

Үзәкләнгән соравлар өчен `Parse` параметр OIDs, `Bind` параметр кыйммәтләре һәм формат кодлары дөньяк кырында (8 параметрга кадәр, 2 формат кодына кадәр) саклана; бу исемлекләр өчен хәбәр артынча ыдык җыю ясалмый. Ыдык җыю фәкать дөньяк сыйдырыш узылганда гына башлана.

Башлану фазасы v3.0 дан v3.2 гә кадәр куәтә: `CancelRequest` һәм `BackendKeyData` өчен ачкыч озынлыгы сызыктагы озынлыктан алына, һәм v3.2 4 дан 256 байтка кадәр ачкычлар кәлдерергә мөмкин. `PG19_PARAMETER_STATUS` сервер PG 19 башлануы тәмамлангач хәбәр итәргә тиешле стандарт параметрлар исемлеген бирә.

## Кулланылу

### Хәбәрләр һәм кадрлар

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Башлану параметрлары төзүчедән кире алына; алар кодлау тәмамланганчы яшәвен дәвам итергә тиеш
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query һәм Sync — ике ян-янда торган хәбәр; парсер аларны бер үк байт кисәгеннән тәртип белән аерып ала
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Үзәкләнгән бөтен саннар бекәйләнгән OID һәм зур-эндиян бинар формат куллана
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

Тулы өлге өчен `examples/wire_round_trip.rs` файлын карагыз.

Декодланган нәтиҗәләр кертелгән байтлардан уннан ала, шуңа күрә киләсе парсинг алдында алдагы хәбәрне бетерергә кирәк.

### Аутентификация

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Җитештерүдә тикшерүче pg_authid җәдвәленнән алына
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Бекәленмәгән nonce процессларны кабатланучы итә; серверлар ServerExchange::random-га күчә ала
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

Тулы өлге өчен `examples/scram_handshake.rs` файлын карагыз.

## API

### Башлау һәм Алгы өлеш

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` эчендәге `secret` — озынлыгы 4 тан 256 байтка чаклы булган уннан алынган кисем. Башлау параметры `user`, `database`, `options` һәм `application_name` доступчикларын күрсәтә.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: протокол версия номерлары; `SslRequest { direct }` беренче байты TLS ClientHello булган турыдан-туры TLS бәйләнешен билгели.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 башлау килешү параметрлары.
- `StartupParamBuilder`: `name\0value` параметр парларын тоташтыра; `StartupParam` үзенең байт итераторын уннан ала.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: уртак `p` билгесе гади/MD5 пароль итеп яки SASL җавабы итеп парсланабы икәнен сайлый.

### Ар өлеше

- `BeMessage`: барлык `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: тулы `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` кырлары.
- `SqlState`: биш символлы SQLSTATE; гадәти шартлар ассоциатив константа буларак алырга мөмкин; үзәрәк вакыты бетү `25P04`, үзәрәк эчендә бәйле тору вакыты бетү `25P03`, киләшә алынмый `55P03`, бәйле сессия вакыты бетү `57P05`, үтәлмәгән үзәрәк `25P02`, үле киләшә `40P01`, һәм актив үзәрәктә тыелган гамәл `25001`.
- `FieldDescription`: санак исеме, таблица OID, атрибут номеры, тип OID, киңлек, тип модификаторы һәм формат; `new_array` бер үлчәмле массив саны барлыкларга, элемент типының массив OID юк булганда `None` кайтарыла.

### Кодлау һәм чикләр

- `WireBuf`: кодлау максаты интерфейсы; `Vec<u8>` гадәти гамәл итү; сеть катламы юлымдагы җибәрү буферлары өчен аны гамәл итә ала, белгешләрне турыдан-туры буферга яздыру өчен.
- `MAX_FRAME_LEN`: фрейм сайын 64 МиБ гадәти чик; бу чиктән артык аңлатылган озынлык кире тапшырыла.
- `MAX_UNAUTH_FRAME_LEN`: аутентификация тулыгачта кадәр фрейм сайын 16 КиБ чик, аутентификацияләнгән булмаган тоташуларның буфер куллануын арттыруыннан саклый.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: параметр саны, нәтиҗә санаклары саны һәм массив элементлары саны өчен өске чикләр.
- `MAX_SASL_METHOD`: бер аутентификация соравында хәбәр ителүче SASL механизмнары саны өчен өске чик.
- `MAX_STARTUP_PACKET_LEN`: Башлау пакетының максималь зурлыгы, PostgreSQL-ның 10000 байты белән тигез.

### Тип OIDs һәм Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: скаляр һәм массив OIDs арасында бердәгәрлек тәңнәге, `anydb_pg_err::OidMap` һәм `SqlType` турыдан-тура кабат кулланыла, дубликат массив OID таблицасын тотмый; `typlen` тигез киңлекле типларны каплый, `cstring` `-2`, `vector` үзгәрүчән озынлыклы.
- `DynamicOidMap`: репликация агымындагы `Type ('Y')` нигезендә нәшерләүчедән динамик OIDs өйрәнә; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` һәм `vector` өчен OID яки тип исе буенча ике яклы эзләүне тотый.
- `encode_datum_text`, `encode_datum_binary`: бөтен саннар `itoa` аша, үзгәрүчән саннар `zmij` аша турыдан-тура чыгу буферына языла.
- `encode_datum_typed`: багана тибына карап, текст алдытамагы белән binary `is_cidr` тамгасы `inet` һәм `cidr` арасында аерыла; `timestamptz` текстка `+00` офсет өстәлә.
- `DecodeBuf`: текст һәм binary декодирование; текст һәм byte үзгәргәннәр кертүдән сылтаналар, ә `numeric`, чыгарылган `bytea`, `vector` һәм binary `varbit` эчке буфердан сылтаналар.
- `bool`, барлык бөтен сан киңлекләре, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` һәм `numeric` кертүләрне каплый.
- `pg_lsn` `Uint8` итеп декодлана, ә `varbit` текст `Text` итеп декодлана; икесе дә `Datum`да аерым вариантка ия түгел.
- `timestamp` өчен `infinity` һәм берничә үлчәмле массивлар `Datum`ның бирү мөмкинлек чигеннән тыш; `Unsupported` хата кайтарала.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: бер үлчәмле массивлар өчен текст һәм binary форматлар; һәр элемент аның игълан ителгән тибы буенча кодлана.
- `encode_record_binary`, `decode_record_binary`: исемсез составлы `record` (OID 2249) өчен binary кытлар тәртибе; кыт мәгълүматлары аларның тибына карап үзгәрмичә саклана, ә `text[]` кебек массивлар эчтәләнергә мөмкин.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` массивлары (OID 2287) өчен binary циклы; массив башы һәм һәр элемент озынлыгы билгеле өлчәмле структура аша тигез парсинглана.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: зур буйыннан `I32`/`U32` кулланучы `zerocopy` билгеле өлчәмле структуралар; массив һәм составлы-`record` алдытамаклары күбе белән байт офsetы буенча кул белән киселми.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` һәм `unknown` өчен стандарт OID константалары; `unknown` параметры икесе дә — текст һәм binary форматта — текст итеп бәйлиләнә.

### SCRAM һәм MD5

- `ServerSecret`: парсинг, генерация һәм `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` чыгару.
- И клиент һәм сервер PBKDF2 алдында парольгә SASLprep (RFC 4013) куллана; нормализация мөмкин булмаса, PostgreSQL белән бәйле рәвештә баштагы байтларга кире кайтыла.
- `ServerExchange`: өч адымлы сервер ягындагы электрон рукушказ; `client_first` `server-first-message` кайтара, `client_final` исбатны тикшерә һәм `server-final-message` кайтара.
- `ClientExchange`: клиент ягындагы электрон рукушказ; `first`, `final_message`, `verify_server_final`.
- `md5_password`: легаси PostgreSQL `md5(md5(password || user) || salt)` җавабын барлыкка китерә.

### Логик репликация

- `ReplMsg`: `CopyBoth` агымында `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) һәм `HotStandbyFeedback` (`'h'`); кодлау тышкы `CopyData` билгесен чыгара, ә `parse` дә мәгълүмат җәясен генә кабул итә.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, шулай ук v2 агымлы транзакцияләр, v3 `BeginPrepare ('b')`/ике фаза, һәм v4-киңәйләнгән `StreamAbort`; `Prepare` һәм `StreamPrepare` бер үк урнашманы уртаклаша, икесе дә `flag` белән башлана. v2-нән алып, агымлы транзакцияләр `xid`-ны `Message`/`Type`/`Relation` билге байты артына урнаштыра, һәм `parse_in_stream` тәкъдим ителә.
- `PgOutputVersion`: `V1` дән `V4` ка; v2/v3-тә `StreamAbort` бары тик `xid` һәм `subxid` эчә, v4 `abort_lsn` һәм `abort_time` өсти; кодлау һәм декодлау версиягә карап урнашманы катгыл сайлый.
- `TupleData`, `TupleValue`, `OldTuple`: дүрт баганә кыйммәт төре `'n'`, `'u'`, `'t'`, `'b'` өчен рамка байтларын копияләми алу.
- `PgLsn`: `X/YYYYYYYY` өчен һафли форматта күрсәтү һәм парсинг; `PG_EPOCH_UNIX_MICRO` һәм `PG_EPOCH_UNIX_DAY` 2000-01-01 эпохасыннан оффсетлар бирә.

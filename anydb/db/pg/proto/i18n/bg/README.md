# anydb_pg_proto

Чист Rust кодек за кабелния протокол на PostgreSQL v3: съобщения за клиентска и сървърна страна, двунасочен SCRAM-SHA-256 ръкостискане, текстови и бинарни формати, съвместими с `anydb_base::Datum`, и кодеци `CopyBoth` и `pgoutput` v1–v4 за логическа репликация.

Няма зависимост от асинхронен рантайм, няма притежание на сокет. Съобщенията заемат получените байтове директно; кодирането записва в `WireBuf`, реализиран от повикващата страна, в който мрежовият слой може директно да записва в пул от изходни буфери и да попълва четирибайтовата дължина на място. Фреймингът и сливането се обработват от мрежовия слой; този крейт валидира само броя байтове и броя параметри на фрейм.

За разширените заявки `Parse` OID-ове на параметри, `Bind` стойности на параметри и кодове на формат се съхраняват инлайн до общи размери (8 параметъра, 2 кода на формат); няма аллокация на купата на всяко съобщение за тези списъци. Аллокация на купата се задейства само при надвишаване на инлайн капацитета.

Фазата на стартиране поддържа от v3.0 до v3.2: дължината на ключа за `CancelRequest` и `BackendKeyData` се разчита от дължината по кабела, а v3.2 може да носи ключове от 4 до 256 байта. `PG19_PARAMETER_STATUS` изброява стандартните параметри, които сървърът трябва да докладва след завършване на стартирането на PG 19.

## Използване

### Съобщения и фрейми

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Стартовите параметри заемат данни от билдъра; те трябва да останат валидни до завършване на кодирането
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query и Sync са две съседни съобщения; парсърът ги извлича последователно от същия байтен срез
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Разширените цели числа използват фиксиран OID и бинарен формат с голяма крайност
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

Вижте `examples/wire_round_trip.rs` за пълен пример.

Резултатите от декодиране заемат от входните байтове, затова предишното съобщение трябва да бъде освободено преди следващото разчитане.

### Автентикация

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // В продуктивната среда валидаторът идва от pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Фиксиран nonce запазва репродуктивността; сървърите могат да преминат към ServerExchange::random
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

Вижте `examples/scram_handshake.rs` за пълен пример.

## API

### Стартиране и преден край

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` в `CancelRequest` е заимстван резен с лимит на дължина от 4 до 256 байта. Параметрите за стартиране излагат аксесори за `user`, `database`, `options` и `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: номера на версията на протокола; `SslRequest { direct }` отбелязва директна TLS връзка, при която първият байт е TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметри за преговор при стартиране в PG 19.
- `StartupParamBuilder`: конкатенира параметри двойки `name\0value`; `StartupParam` заема итератора си на байтовете.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: определя дали споделеният маркер `p` се разчита като прост/MD5 паролата или като SASL отговор.

### Заден край

- `BeMessage`: всички `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: пълни полета `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: петбайтово SQLSTATE; често срещаните състояния са налични като асоциирани константи; включва изчакване на транзакция `25P04`, изчакване при бездействие в транзакция `25P03`, недостъпна заключка `55P03`, изчакване на неактивна сесия `57P05`, неуспешна транзакция `25P02`, мъртва заключка `40P01` и забранена операция в активна транзакция `25001`.
- `FieldDescription`: име на колона, OID на таблица, номер на атрибут, OID на тип, ширина, модификатор на тип и формат; `new_array` създава едномерен масивен стълб и връща `None`, когато елементният тип няма масивен OID.

### Кодироване и ограничения

- `WireBuf`: интерфейс за целево кодиране; `Vec<u8>` е предоставената по подразбиране реализация; мрежовият слой може да го имплементира за пулирани изходящи буфери, за да записва съобщенията директно в буфера.
- `MAX_FRAME_LEN`: ограничение по рамка по подразбиране от 64 MiB; декларирана дължина, надвишаваща това ограничение, се отхвърля.
- `MAX_UNAUTH_FRAME_LEN`: ограничение по рамка от 16 KiB, преди автентификацията да бъде завършена, като по този начин се предотвратява неавтентифицираното свързване да разширява използването на буфер.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: горни ограничени за брой параметри, брой колони в резултата и брой елементи в масив.
- `MAX_SASL_METHOD`: горно ограничение за броя на SASL механизмите, обявени в единично автентификационно запитване.
- `MAX_STARTUP_PACKET_LEN`: Максимален размер на стартов пакет, съответстващ на 10000 байта на PostgreSQL.

### OID-ове на типове и Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: обединено представяне между скаларни и масивни OID-ове, директно възползвайки се от `anydb_pg_err::OidMap` и `SqlType` без поддържане на дублирана таблица с масивни OID-ове; `typlen` покрива типове с фиксирана ширина, `cstring` е `-2`, `vector` е с променлива дължина.
- `DynamicOidMap`: учи динамични OID-ове от публикуващия въз основа на `Type ('Y')` в репликационния поток; поддържа двупосочно търсене по OID или име на тип за `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` и `vector`.
- `encode_datum_text`, `encode_datum_binary`: целите числа се записват чрез `itoa`, а плаващите числа чрез `zmij` директно в изходния буфер.
- `encode_datum_typed`: разграничава текстовия префикс и бинарния флаг `is_cidr` между `inet` и `cidr` въз основа на типа на колона; добавя отместване `+00` към текста на `timestamptz`.
- `DecodeBuf`: текстово и бинарно декодиране; текстовите и байтовите низове заемат място от входа, докато `numeric`, екранираният `bytea`, `vector` и бинарният `varbit` заемат място от вътрешен буфер.
- Обхваща `bool`, всички ширини на цели числа, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` и `numeric`.
- `pg_lsn` се декодира като `Uint8`, а текстът на `varbit` се декодира като `Text`; нито един от тях няма посочен вариант в `Datum`.
- `infinity` за `timestamp` и мултидименсионалните масиви извън изразимия обхват на `Datum`; връща се грешка `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: текстови и бинарни формати за едномерни масиви, при които всеки елемент се кодирал според декларирания му тип.
- `encode_record_binary`, `decode_record_binary`: бинарна низ от полета за анонимен съставен `record` (OID 2249); данните на полетата се запазват като такива според съответните им типове, а масиви като `text[]` могат да са вложени.
- `encode_record_array_binary`, `decode_record_array_binary`: бинарно двупосочно кодиране за масиви от `_record` (OID 2287); заглавието на масива и дължината на всеки елемент се разчитат еднородно чрез структура с фиксиран размер.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` структури с фиксиран размер, използващи big-endian `I32`/`U32`; префиксите на масивите и съставните записи вече не се режат ръчно по байтово отместване.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: стандартни OID константи за `record`, `_record` и `unknown`; параметрите `unknown` се обвързват като текст както в текстовия, така и в бинарния формат.

### SCRAM и MD5

- `ServerSecret`: разчитане, генериране и изпращане на `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- И клиентът, и сървърът прилагат SASLprep (RFC 4013) върху паролата преди PBKDF2; ако нормализацията не е възможна, се прибягва до суровите байтове, съобразно PostgreSQL.
- `ServerExchange`: тристепенно сървърно ръкостискане; `client_first` връща `server-first-message`, `client_final` проверява доказателството и връща `server-final-message`.
- `ClientExchange`: ръкостискане от страна на клиента; `first`, `final_message`, `verify_server_final`.
- `md5_password`: генерира класическия отговор на PostgreSQL `md5(md5(password || user) || salt)`.

### Логическа репликация

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) и `HotStandbyFeedback` (`'h'`) върху поток `CopyBoth`; кодирането пропуска външния маркер `CopyData`, а `parse` също приема полезното натоварване.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, както и потокови транзакции v2, `BeginPrepare ('b')`/двуфазна v3 и разширения `StreamAbort` v4; `Prepare` и `StreamPrepare` споделят една и съща структура, и двата започват с `flag`. От v2 нататък потоковите транзакции поставят `xid` непосредствено след маркерния байт на `Message`/`Type`/`Relation` и `parse_in_stream` е предоставен.
- `PgOutputVersion`: от `V1` до `V4`; `StreamAbort` носи само `xid` и `subxid` в v2/v3, v4 добавя `abort_lsn` и `abort_time`; кодирането и декодирането стриктно избират структурата за всяка версия.
- `TupleData`, `TupleValue`, `OldTuple`: заемане на байтовете на рамката без копиране за четирите типа стойности на колоните `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: шестнадесетичен почит и анализ на `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` и `PG_EPOCH_UNIX_DAY` предоставят отмествания от епохата 2000-01-01.

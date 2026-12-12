# anydb_pg_proto

Чисто Rust кодиране и декодиране на протокола на мрежовия слой v3 на PostgreSQL: съобщения за преден и заден край, двупосочен ръкостиск SCRAM-SHA-256, текстов и двоичен формат в съответствие с `anydb_base::Datum`, както и кодиране и декодиране на `CopyBoth` и `pgoutput` v1–v4, необходими за логическото репликиране.

Не разчита на асинхронна среда за изпълнение и не държи сокет. Съобщенията директно заимстват получените байтове; при кодиране се записва в `WireBuf`, реализиран от повикващата страна, а мрежовият слой може директно да записва в пулирани блокове за изпращане и на място да попълва четирите байта за дължината. Фрагментирането и слепването на пакети е отговорност на мрежовия слой; този crate само валидира броя на байтовете в рамката и броя на параметрите.

OID-овете на параметрите в `Parse` при разширени заявки, стойностите на параметрите и кодовете на формата в `Bind` се съхраняват директно инлайново при обичайни размери (8 параметъра, 2 кода на формата); всяко съобщение не аллокира отделна купчинна памет за тези списъци; само при превишаване на инлайновия капацитет се преминава към купчината.

Фаза на инициализация поддържа v3.0 до v3.2: дължините на ключовете в `CancelRequest` и `BackendKeyData` се интерпретират според дължината в мрежата, v3.2 може да понася ключ от 4 до 256 байта. `PG19_PARAMETER_STATUS` задава стандартните параметри, които трябва да се върнат след завършване на инициализацията на PG 19.

## Използване

### Съобщения и кадри

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Параметрите за инициализация заемат builder и трябва да остават валидни до завършване на кодирането
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query и Sync са две съседни съобщения, парсерът ги извлича последователно от един и същ участък байти
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Разширените цели числа използват фиксиран OID и big-endian двоичен формат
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

Пълен пример вижте в `examples/wire_round_trip.rs`.

Резултатът от декодирането заема входните байтове, затова преди следващото разглеждане предишното съобщение трябва да се изхвърли.

### Аутентификация

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // При реално внедряване verifier идва от pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Фиксиран nonce улеснява възпроизвеждането; сървърът може да използва ServerExchange::random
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

Пълен пример вижте в `examples/scram_handshake.rs`.

## Интерфейс

### Инициализация и фронтенд

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` в `CancelRequest` е заеман слайс с ограничена дължина 4 до 256 байта. Параметрите за инициализация предоставят аксесори за `user`, `database`, `options`, `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: номера на версията на протокола; `SslRequest { direct }` маркира директна TLS връзка, при която първият байт е TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметри за споразумение при инициализацията на PG 19.
- `StartupParamBuilder`: конкатенира двойки параметри от вида `name\0value`; `StartupParam` заема итерацията им върху байтове.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: избира дали споделеният маркер `p` да се интерпретира като парола в открит текст/MD5 или като отговор на SASL.

### Бекенд

- `BeMessage`: всички `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: пълни полета `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: петбайтов SQLSTATE, често срещаните условия са налични като асоциирани константи; включва изтичане на времето за транзакция `25P04`, изтичане за бездействаща транзакция `25P03`, недостъпно заключване `55P03`, изтичане за бездействаща сесия `57P05`, неуспешна транзакция `25P02`, блокиране `40P01` и забранена операция в активна транзакция `25001`.
- `FieldDescription`: име на колона, OID на таблица, номер на атрибут, OID на тип, ширина, модификатор на тип и формат; `new_array` генерира колона с едномерен масив и връща `None`, когато типът на елементите няма OID на масив.

### Кодиране и ограничения

- `WireBuf`: интерфейс за целта на кодирането, `Vec<u8>` е стандартната реализация; мрежовият слой може да го реализира за пул от блокове за изпращане, за да записва съобщенията директно в блоковете за изпращане.
- `MAX_FRAME_LEN`: стандартният горен праг за един кадър е 64 MiB; декларирани дължини над прага се отхвърлят.
- `MAX_UNAUTH_FRAME_LEN`: горният праг за един кадър преди завършване на аутентификацията е 16 KiB, за да се предотврати раздуване на буфера при неаутентифицирана връзка.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: горни прагове за броя параметри, резултатни колони и елементи в масива.
- `MAX_SASL_METHOD`: горен праг за броя SASL механизми, обявени в едно искане за аутентификация.
- `MAX_STARTUP_PACKET_LEN`: Максимален размер на пакета за стартиране, съответстващ на 10000 байта в PostgreSQL.

### Типове OID и Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: Единно съответствие между скаларни OID и OID на масиви, като директно се препродават `anydb_pg_err::OidMap` и `SqlType`, без отделна таблица с OID за масиви; `typlen` покрива типове с фиксирана дължина, `cstring` е `-2`, а `vector` е с променлива дължина.
- `DynamicOidMap`: Научава динамичните OID на издателя въз основа на `Type ('Y')` в потока за копиране; двупосочно търсене на `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` и `vector` по OID или име на тип.
- `encode_datum_text`, `encode_datum_binary`: Целите числа се записват директно в изходния буфер чрез `itoa`, а числата с плаваща запетая — чрез `zmij`.
- `encode_datum_typed`: Според типа на колоната се разграничават текстовите префикси и двоичният флаг `is_cidr` за `inet` и `cidr`; към текста на `timestamptz` се добавя отместване `+00`.
- `DecodeBuf`: Декодиране на текст и двоични данни; текст и байтови низове се заемат от входа, а `numeric`, екранираният `bytea`, `vector` и двоичният `varbit` се заемат от вътрешния буфер.
- Покрива `bool`, всички ширини на целите числа, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` и `numeric`.
- `pg_lsn` се декодира като `Uint8`, а текстът на `varbit` — като `Text`; и двата нямат отделни варианти в `Datum`.
- `infinity` на `timestamp` и многомерните масиви не се покриват от представянето на `Datum` и връщат грешка `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Текстови и двоични формати за едномерни масиви; всеки елемент се кодира според декларирания тип.
- `encode_record_binary`, `decode_record_binary`: Последователност от полета в двоичния формат на анонимния сложен тип `record` (OID 2249); полезният товар на всяко поле се запазва непроменен според своя тип и може да съдържа вложени масиви като `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: Двупосочно двоично кодиране на масив от `_record` (OID 2287); заглавието на масива и дължината на всеки елемент се разглеждат чрез структура с фиксирана дължина.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: Структури с фиксирана дължина за `zerocopy`, използващи big-endian `I32`/`U32`; префиксите на масивите и сложените записи вече не се извличат ръчно чрез байтово отместване.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Стандартни константи за OID на `record`, `_record` и `unknown`; параметърът `unknown` се обвързва като текст както в текстовия, така и в двоичния формат.

### SCRAM и MD5

- `ServerSecret`: Разглежда, генерира и извежда `SCRAM-SHA-256$<брой_итерации>:<сол>$<StoredKey>:<ServerKey>`.
- Клиентът и сървърът прилагат SASLprep (RFC 4013) към паролата преди PBKDF2; при невъзможност за нормализиране се използват оригиналните байтове, както в PostgreSQL.
- `ServerExchange`: Тристепенно ръкуване от страна на сървъра; `client_first` връща `server-first-message`, а `client_final` проверява доказателството и връща `server-final-message`.
- `ClientExchange`: Ръкуване от страна на клиента; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Генерира отговора по стария формат на PostgreSQL: `md5(md5(password || user) || salt)`.

### Логическо копиране

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) и `HotStandbyFeedback` (`'h'`) в потока `CopyBoth`; при кодиране не се добавя външният маркер `CopyData`, а `parse` също приема само полезния товар.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, както и потокови транзакции от v2, `BeginPrepare ('b')`/двустепенно фиксиране от v3 и разширението `StreamAbort` от v4; `Prepare` и `StreamPrepare` имат еднаква структура и започват с `flag`. От v2 нататък потоковата транзакция следва непосредствено след байтовете на маркерите `Message`/`Type`/`Relation` и се предоставя `parse_in_stream`.
- `PgOutputVersion`: От `V1` до `V4`; при `StreamAbort` във v2/v3 присъстват само `xid` и `subxid`, а във v4 се добавят `abort_lsn` и `abort_time`; кодирането и декодирането строго следват структурата на съответната версия.
- `TupleData`, `TupleValue`, `OldTuple`: стойностите на колони `'n'`, `'u'`, `'t'`, `'b'` заемат байтовете на рамката чрез нулево копиране.
- `PgLsn`: шестнадесетично представяне и разчитане на `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` задават отместването спрямо епохата 2000-01-01.

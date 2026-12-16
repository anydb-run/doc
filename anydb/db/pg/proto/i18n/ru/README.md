# anydb_pg_proto

Чистый Rust-кодек для сетевого протокола PostgreSQL v3: сообщения фронтенда и бэкенда, двунаправленное рукопожатие SCRAM-SHA-256, текстовый и бинарный форматы, взаимодействующие с `anydb_base::Datum`, а также кодеки `CopyBoth` и `pgoutput` v1–v4 для логической репликации.

Нет зависимости от асинхронного рантайма, нет владения сокетами. Сообщения напрямую заимствуют принятые байты; кодирование записывается в реализованный вызывающей стороной `WireBuf`, который сетевой слой может записывать непосредственно в пулы отправочных буферов, заполняя четырёхбайтовую длину на месте. Разбиение на кадры и объединение данных обрабатываются сетевым слоем; этот крэйт лишь проверяет количество байтов и параметров в каждом кадре.

Для расширенных запросов OID параметров `Parse`, значения параметров `Bind` и коды форматов хранятся встроено до типичных размеров (8 параметров, 2 кода формата); для этих списков не производится выделение на куче для каждого сообщения. Выделение на куче начинается только при превышении встроенной ёмкости.

Фаза запуска поддерживает версии с v3.0 по v3.2: длина ключа для `CancelRequest` и `BackendKeyData` извлекается из передаваемой по сети длины, а v3.2 допускает ключи от 4 до 256 байт. `PG19_PARAMETER_STATUS` перечисляет стандартные параметры, которые сервер должен сообщить после завершения запуска PG 19.

## Использование

### Сообщения и кадры

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Параметры запуска заимствуются из конструктора; они должны оставаться валидными до завершения кодирования
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query и Sync — два соседних сообщения; парсер извлекает их последовательно из одного и того же среза байтов
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Расширенные целые числа используют фиксированный OID и бинарный формат с прямым порядком байтов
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

См. `examples/wire_round_trip.rs` для полного примера.

Расшифрованные результаты заимствуют из входных байтов, поэтому предыдущее сообщение должно быть удалено перед следующим разбором.

### Аутентификация

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // В продакшене верификатор берётся из pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Фиксированный nonce обеспечивает воспроизводимость; серверы могут переключиться на ServerExchange::random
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

См. `examples/scram_handshake.rs` для полного примера.

## API

### Запуск и клиентская часть

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; поле `secret` в `CancelRequest` — заимствованный срез с ограничением длины от 4 до 256 байт. Параметры запуска предоставляют геттеры `user`, `database`, `options` и `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: номера версий протокола; `SslRequest { direct }` обозначает прямое TLS-соединение, при котором первый байт является TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметры согласования запуска PG 19.
- `StartupParamBuilder`: конкатенирует пары параметров `name\0value`; `StartupParam` заимствует свой итератор байтов.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: определяет, как интерпретировать общий маркер `p` — как обычный/MD5-пароль или как SASL-ответ.

### Серверная часть

- `BeMessage`: все `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: полный набор полей `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: пятибайтный SQLSTATE; распространённые состояния доступны как связанные константы; включает тайм-аут транзакции `25P04`, тайм-аут неактивной транзакции `25P03`, недоступность блокировки `55P03`, тайм-аут неактивного сеанса `57P05`, несостоявшаяся транзакция `25P02`, цикл блокировок `40P01` и операция, запрещённая в активной транзакции `25001`.
- `FieldDescription`: имя столбца, OID таблицы, номер атрибута, OID типа, ширина, модификатор типа и формат; `new_array` создаёт одномерный столбец-массив, возвращая `None`, если у типа элемента нет OID массива.

### Кодирование и ограничения

- `WireBuf`: целевой интерфейс кодирования; `Vec<u8>` является реализацией по умолчанию; сетевой уровень может реализовать его для пулов буферов отправки, чтобы записывать сообщения непосредственно в буфер.
- `MAX_FRAME_LEN`: ограничение на размер кадра по умолчанию — 64 МиБ; заявленная длина, превышающая это ограничение, отклоняется.
- `MAX_UNAUTH_FRAME_LEN`: ограничение на размер кадра 16 КиБ до завершения аутентификации, предотвращающее усиление потребления буферов неаутентифицированными соединениями.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: верхние пределы для количества параметров, количества столбцов результата и количества элементов массива.
- `MAX_SASL_METHOD`: верхний предел для количества механизмов SASL, объявляемых в одном запросе аутентификации.
- `MAX_STARTUP_PACKET_LEN`: максимальный размер пакета запуска, соответствующий 10000 байт в PostgreSQL.

### OID типов и Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: единообразное отображение между OID скаляров и массивов с прямым использованием `anydb_pg_err::OidMap` и `SqlType` без поддержки дублирующей таблицы OID массивов; `typlen` охватывает типы фиксированной ширины, `cstring` — `-2`, `vector` — переменная длина.
- `DynamicOidMap`: узнаёт динамические OID от издателя на основе `Type ('Y')` в потоке репликации; поддерживает двусторонний поиск по OID или имени типа для `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` и `vector`.
- `encode_datum_text`, `encode_datum_binary`: целые числа записываются через `itoa`, а числа с плавающей запятой — через `zmij` непосредственно в выходной буфер.
- `encode_datum_typed`: различает текстовый префикс и двоичный флаг `is_cidr` для `inet` и `cidr` на основе типа столбца; добавляет смещение `+00` к текстовому представлению `timestamptz`.
- `DecodeBuf`: декодирование текстового и двоичного представлений; текстовые и байтовые строки заимствуются из входных данных, тогда как `numeric`, экранированные `bytea`, `vector` и двоичные `varbit` заимствуются из внутреннего буфера.
- Охватывает `bool`, все разрядности целых чисел, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` и `numeric`.
- `pg_lsn` декодируется в `Uint8`, а текст `varbit` — в `Text`; ни один из этих типов не имеет собственного варианта в `Datum`.
- `infinity` для `timestamp` и многомерные массивы выходят за пределы того, что может быть представлено в `Datum`; возвращается ошибка `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: текстовые и двоичные форматы одномерных массивов; каждый элемент кодируется согласно его объявленному типу.
- `encode_record_binary`, `decode_record_binary`: двоичная последовательность полей для анонимной составной записи `record` (OID 2249); данные полей сохраняются в исходном виде согласно их типам, а массивы, такие как `text[]`, допустимы во вложенном виде.
- `encode_record_array_binary`, `decode_record_array_binary`: двоичный цикл кодирования/декодирования для массивов `_record` (OID 2287); заголовок массива и длина каждого элемента разбираются единообразно через структуру фиксированного размера.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: структуры `zerocopy` фиксированного размера с использованием старшего порядка байтов (`I32`/`U32`); префиксы массивов и составных записей больше не извлекаются вручную по байтовому смещению.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: стандартные константы OID для `record`, `_record` и `unknown`; параметры типа `unknown` привязываются как текст в обоих форматах — текстовом и двоичном.

### SCRAM и MD5

- `ServerSecret`: разбор, генерация и вывод строки вида `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- И клиент, и сервер применяют SASLprep (RFC 4013) к паролю перед PBKDF2; если нормализация невозможна, используется исходное байтовое представление, что согласуется с поведением PostgreSQL.
- `ServerExchange`: трёхэтапное серверное рукопожатие; `client_first` возвращает `server-first-message`, `client_final` проверяет доказательство и возвращает `server-final-message`.
- `ClientExchange`: клиентское рукопожатие; `first`, `final_message`, `verify_server_final`.
- `md5_password`: генерирует устаревший ответ PostgreSQL в формате `md5(md5(password || user) || salt)`.

### Логическая репликация

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) и `HotStandbyFeedback` (`'h'`) в потоке `CopyBoth`; кодирование опускает внешний маркер `CopyData`, а `parse` аналогично принимает полезную нагрузку.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, а также стриминговые транзакции v2, двухфазный `BeginPrepare ('b')` v3 и расширенный в v4 `StreamAbort`; `Prepare` и `StreamPrepare` имеют одинаковую структуру, обе начинаются с `flag`. Начиная с v2, стриминговые транзакции размещают `xid` непосредственно после маркерного байта `Message`/`Type`/`Relation`, и для этого предусмотрен `parse_in_stream`.
- `PgOutputVersion`: от `V1` до `V4`; `StreamAbort` содержит только `xid` и `subxid` в v2/v3, в v4 добавляются `abort_lsn` и `abort_time`; кодирование и декодирование строго выбирают структуру в зависимости от версии.
- `TupleData`, `TupleValue`, `OldTuple`: заимствование байтов кадра без копирования для четырёх типов значений столбцов `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: шестнадцатеричное отображение и разбор `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` и `PG_EPOCH_UNIX_DAY` предоставляют смещения от эпохи 2000-01-01.

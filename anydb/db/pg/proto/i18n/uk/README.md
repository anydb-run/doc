# anydb_pg_proto

Реалізований суцільно на Rust кодер/декодер протоколу PostgreSQL v3: підтримує повідомлення клієнта й сервера, двостороннє узгодження SCRAM-SHA-256, текстовий і двійковий формати взаємодії з `anydb_base::Datum`, а також кодери/декодери `CopyBoth` і `pgoutput` v1–v4 для логічного копіювання.

Не має залежностей від асинхронного рантайму й не володіє сокетом. Повідомлення безпосередньо запозичують отримані байти; під час кодування дані записуються в реалізований викликачем `WireBuf`, який мережевий шар може безпосередньо записати в пулений буфер відправки та на місці заповнити чотирибайтове поле довжини. Фреймування та об'єднання виконує мережевий шар; цей crate лише перевіряє кількість байтів і параметрів у кожному фреймі.

Для розширених запитів OID параметрів у `Parse`, значення параметрів і коди форматів у `Bind` зберігаються інлайново в межах типових розмірів (8 параметрів і 2 коди форматів); для цих списків не виконується аллокація на купі для кожного повідомлення. Аллокація на купі відбувається лише за перевищення інлайнового обсягу.

На етапі ініціалізації підтримуються версії від v3.0 до v3.2: довжина ключа в `CancelRequest` і `BackendKeyData` визначається на основі отриманих із мережі даних; у v3.2 ключ може мати від 4 до 256 байтів. `PG19_PARAMETER_STATUS` перелічує стандартні параметри, які сервер має повідомити після завершення ініціалізації PG 19.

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
  // Параметри ініціалізації запозичуються у builder; вони мають залишатися чинними до завершення кодування
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query і Sync — два сусідні повідомлення; парсер послідовно витягує їх із того самого байтового зрізу
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, Auth
  assert_eq!(message, FeMessage::Sync);

  // Розширені цілі числа використовують фіксований OID і великобайтовий двійковий формат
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

Повний приклад див. у `examples/wire_round_trip.rs`.

Результати декодування запозичують дані з вхідних байтів, тому попереднє повідомлення необхідно скинути до наступного розбору.

### Аутентифікація

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // У виробничому середовищі валідатор походить із pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Фіксований nonce забезпечує відтворюваність; сервер можна перемкнути на ServerExchange::random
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

Повний приклад див. у `examples/scram_handshake.rs`.

## API

### Запуск та фронтенд

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` у `CancelRequest` є запозиченим зрізом із обмеженням довжини від 4 до 256 байтів. Параметри ініціалізації надають доступники `user`, `database`, `options` і `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: номери версій протоколу; `SslRequest { direct }` позначає пряме TLS-з'єднання, першим байтом якого є TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметри перемовин запуску PG 19.
- `StartupParamBuilder`: об'єднує пари параметрів `name\0value`; `StartupParam` запозичує їхній ітератор байтів.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: визначає, чи спільний маркер `p` розбиратиметься як пароль у відкритому вигляді/MD5, чи як відповідь SASL.

### Бекенд

- `BeMessage`: містить усі `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: повний набір полів `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: п'ятибайтовий SQLSTATE; поширені умови представлені у вигляді пов'язаних констант, зокрема тайм-аут транзакції `25P04`, тайм-аут бездіяльної транзакції `25P03`, недоступність блоку `55P03`, тайм-аут бездіяльної сесії `57P05`, невдача транзакції `25P02`, взаємне блокування `40P01`, а також операції, заборонені в активній транзакції `25001`.
- `FieldDescription`: ім'я стовпця, OID таблиці, номер атрибута, OID типу, ширина, модифікатор типу та формат; `new_array` створює стовпець із одновимірним масивом і повертає `None`, якщо для типу елементів немає OID масиву.

### Кодування та обмеження

- `WireBuf`: інтерфейс для кодування; за замовчуванням реалізується через `Vec<u8>`; мережевий шар може реалізувати цей інтерфейс для пуленого буфера відправки, записуючи повідомлення безпосередньо в буфер.
- `MAX_FRAME_LEN`: стандартна верхня межа для кожного фрейма — 64 MiB; повідомлення із заявленою довжиною понад цю межу відхиляються.
- `MAX_UNAUTH_FRAME_LEN`：межа на кадр до завершення аутентифікації — 16 КіБ, запобігає розширенню використання буфера неаутентифікованими з'єднаннями.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: межі кількості параметрів, кількості стовпців результату та кількості елементів масиву.
- `MAX_SASL_METHOD`: межа кількості механізмів SASL, оголошених в одному запиті на аутентифікацію.
- `MAX_STARTUP_PACKET_LEN`: максимальний розмір пакету запуску, відповідає 10 000 байтів у PostgreSQL.

### OID типів та Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: єдине відображення між OID скалярних і масивних типів, безпосереднє повторне використання `anydb_pg_err::OidMap` і `SqlType`, без потреби у підтримці дублювання таблиці OID масивів; `typlen` покріплює типи з фіксованою довжиною, `cstring` дорівнює `-2`, `vector` — змінна довжина.
- `DynamicOidMap`: вивчає динамічні OID у публікатора на основі `Type ('Y')` у потоці копіювання; підтримує двосторонній пошук за OID або назвою типу для `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` і `vector`.
- `encode_datum_text`, `encode_datum_binary`: цілі числа записуються безпосередньо у вихідний буфер за допомогою `itoa`, а з плаваючою комою — за допомогою `zmij`.
- `encode_datum_typed`: залежно від типу стовпця розрізняє текстові префікси для `inet` і `cidr`, а також бінарний прапорець `is_cidr`; до тексту `timestamptz` додає зміщення `+00`.
- `DecodeBuf`: декодування тексту та бінарних даних; текст і байтові рядки запозичуються з вхідних даних, тоді як `numeric`, екранований `bytea`, `vector` і бінарний `varbit` запозичуються з внутрішнього буфера.
- Покриває `bool`, усі ширини цілих чисел, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` і `numeric`.
- `pg_lsn` декодується як `Uint8`, а текст `varbit` — як `Text`; жоден із цих типів не має окремої варіації в `Datum`.
- `infinity` для `timestamp`, а також багатовимірні масиви виходять за межі того, що може бути виражено в `Datum`; повертається помилка `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: текстові й бінарні формати однорівневих масивів, у яких кожен елемент кодується відповідно до заявленого типу.
- `encode_record_binary`, `decode_record_binary`: послідовність бінарних полів анонімного складеного типу `record` (OID 2249); навантаження кожного поля залишається незмінним відповідно до його типу, а масиви, на кшталт `text[]`, можуть бути вкладеними.
- `encode_record_array_binary`, `decode_record_array_binary`: бінарне кодування й декодування масиву `_record` (OID 2287); заголовок масиву та довжина кожного елемента розбираються уніфіковано за допомогою структур фіксованого розміру.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: структури фіксованого розміру для `zerocopy` з великобайтовим `I32`/`U32`; префікси масивів і складених записів більше не вирізаються вручну за допомогою байтових зсувів.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: стандартні константи OID для `record`, `_record` і `unknown`; параметр `unknown` у текстовому й бінарному форматах прив'язується до тексту.

### SCRAM і MD5

- `ServerSecret`: розбирає, генерує й виводить `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- і клієнт, і сервер перед виконанням PBKDF2 застосовують до пароля нормалізацію SASLprep (RFC 4013); якщо нормалізація неможлива, використовуються вихідні байти, що узгоджується з поведінкою PostgreSQL.
- `ServerExchange`: триетапне рукостискання на стороні сервера; `client_first` повертає `server-first-message`, а `client_final` перевіряє підтвердження й повертає `server-final-message`.
- `ClientExchange`: handshake на боці клієнта; `first`, `final_message`, `verify_server_final`.
- `md5_password`: генерує відповідь для застарілих версій PostgreSQL за формою `md5(md5(password || user) || salt)`.

### Логічна реплікація

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) та `HotStandbyFeedback` (`'h'`) у потоці `CopyBoth`; під час кодування зовнішня позначка `CopyData` пропускається, а `parse` також приймає таке навантаження.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, а також потокові транзакції v2, `BeginPrepare ('b')`/двоетапне фіксування v3 і розширений у v4 `StreamAbort`; `Prepare` і `StreamPrepare` мають однаковий розклад і починаються з `flag`. Починаючи з v2, у потоковій транзакції `xid` розміщується одразу після байтів-міток `Message`/`Type`/`Relation`; також надається `parse_in_stream`.
- `PgOutputVersion`: від `V1` до `V4`; у v2/v3 `StreamAbort` містить лише `xid` і `subxid`, а у v4 додано `abort_lsn` і `abort_time`; кодування й декодування суворо вибирають розклад відповідно до версії.
- `TupleData`, `TupleValue`, `OldTuple`: запозичування без копіювання байтів кадрів для чотирьох типів значень стовпців — `'n'`, `'u'`, `'t'` та `'b'`.
- `PgLsn`: шістнадцяткове представлення й розбір формату `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` і `PG_EPOCH_UNIX_DAY` задають зсув відносно епохи 2000-01-01.

# anydb_pg_proto

Чистий Rust-кодек для протоколу дроту PostgreSQL v3: повідомлення фронтенду та бекенду, двостороннє рукопожаття SCRAM-SHA-256, текстовий та двійковий формати, що взаємодіють з `anydb_base::Datum`, а також кодеки `CopyBoth` і `pgoutput` v1–v4 для логічного реплікування.

Залежність від асинхронного рантайму відсутня, також немає власності над сокетоми. Повідомлення безпосередньо запозичують отримані байти; кодування записує до `WireBuf`, реалізованого викликуючим, і мережевий шар може записувати напряму в пулові відправні буфери та доповнювати чотирибайтову довжину на місці. Фреймування та коалесценцію обробляє мережевий шар; цей крист лише валідує кількість байтів на фрейм і кількість параметрів.

Для розширених запитів OID параметрів `Parse`, значення параметрів `Bind` та коди форматів зберігаються inline до типових розмірів (8 параметрів, 2 коди форматів); алікація в кучі на кожне повідомлення для цих списків не здійснюється. Алікація в кучі відбувається лише тоді, коли вбудований об'єм перевищено.

Фаза запуску підтримує v3.0–v3.2: довжина ключа для `CancelRequest` та `BackendKeyData` розшифровується з довжини на дроті, а v3.2 може нести ключі розміром від 4 до 256 байтів. `PG19_PARAMETER_STATUS` перелічує стандартні параметри, які сервер має звітувати після завершення запуску PG 19.

## Використання

### Повідомлення та фрейми

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Параметри запуску запозичуються з білдера; вони мають жити до завершення кодування
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query та Sync — це два сусідні повідомлення; парсер витягує їх послідовно з того самого відрізка байтів
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, Auth
  assert_eq!(message, FeMessage::Sync);

  // Розширені цілі числа використовують фіксований OID і бінарний формат big-endian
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

Дивіться `examples/wire_round_trip.rs` для повного прикладу.

Розкодовані результати запозичені від вхідних байтів, тому попереднє повідомлення має бути знищено перед наступним розбором.

### Аутентифікація

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // У продуктивному середовищі перевірка береться з pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Фіксований nonce зберігає відтворюваність; сервери можуть перейти на ServerExchange::random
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

Дивіться `examples/scram_handshake.rs` для повного прикладу.

## API

### Запуск та фронтенд

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` у `CancelRequest` — запозичений зріз із обмеженням довжини від 4 до 256 байтів. Параметри запуску надають доступори `user`, `database`, `options` та `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: номери версії протоколу; `SslRequest { direct }` позначає пряме TLS-з'єднання, де перший байт — TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметри перемовин запуску PG 19.
- `StartupParamBuilder`: конкатенує пари параметрів `name\0value`; `StartupParam` запозичує свій ітератор байтів.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: визначає, чи спільний маркер `p` розбирається як пароль plain/MD5, чи як відповідь SASL.

### Бекенд

- `BeMessage`: усі `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: повний набір полів `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: п'ятибайтовий SQLSTATE; типові стани доступні як асоційовані константи; містить тайм-аут транзакції `25P04`, тайм-аут бездіяльності в транзакції `25P03`, блокування недоступне `55P03`, тайм-аут бездіяльності сеансу `57P05`, невдала транзакція `25P02`, конфлікт блокувань `40P01`, а також заборона операції в активній транзакції `25001`.
- `FieldDescription`: назва стовпця, OID таблиці, номер атрибута, OID типу, ширина, модифікатор типу та формат; `new_array` створює одновимірний стовпець масиву, повертає `None`, якщо для типу елемента немає OID масиву.

### Кодування та обмеження

- `WireBuf`: інтерфейс мети кодування; `Vec<u8>` є реалізацією за замовчуванням; шар мережі може реалізувати його для пулових буферів відправлення, щоб записувати повідомлення безпосередньо в буфер.
- `MAX_FRAME_LEN`: обмеження за замовчуванням на 64 МіБ на фрейм; оголошена довжина, що перевищує це обмеження, відхиляється.
- `MAX_UNAUTH_FRAME_LEN`: обмеження на 16 КіБ на фрейм до завершення автентифікації, що унеможливлює розширення використання буфера незавтентифікованими з'єднаннями.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: верхні межі для кількості параметрів, кількості стовпців результату та кількості елементів масиву.
- `MAX_SASL_METHOD`: верхня межа кількості механізмів SASL, оголошених в одному запиті автентифікації.
- `MAX_STARTUP_PACKET_LEN`: максимальний розмір початкового пакета, що відповідає 10000 байтів у PostgreSQL.

### OID типів та Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: єдине представлення відповідності між скалярними OID та OID масивів, безпосереднє повторне використання `anydb_pg_err::OidMap` та `SqlType` без підтримки дубльованої таблиці OID масивів; `typlen` охоплює типи фіксованої ширини, `cstring` дорівнює `-2`, `vector` — змінної довжини.
- `DynamicOidMap`: запам'ятовує динамічні OID від публікатора на основі `Type ('Y')` у потоці реплікації; підтримує зворотний пошук за OID або назвою типу для `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` та `vector`.
- `encode_datum_text`, `encode_datum_binary`: цілі числа записуються через `itoa`, а числа з плаваючою комою — через `zmij` безпосередньо у буфер виведення.
- `encode_datum_typed`: розрізняє текстовий префікс та бінарний прапорець `is_cidr` для `inet` і `cidr` залежно від типу стовпця; додає зсув `+00` до тексту `timestamptz`.
- `DecodeBuf`: декодування тексту та бінарних даних; текстові та байтові рядки запозичуються від вхідних даних, тоді як `numeric`, екранований `bytea`, `vector` та бінарний `varbit` запозичуються з внутрішнього буфера.
- Покриває `bool`, усі ширини цілих, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` та `numeric`.
- `pg_lsn` декодується у `Uint8`, а текст `varbit` — у `Text`; жоден з них не має власного варіанту в `Datum`.
- `infinity` для `timestamp` та багатовимірні масиви виходять за межі виразного діапазону `Datum`; повертається помилка `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: текстові та бінарні формати для одномірних масивів, кожен елемент кодується відповідно до його оголошеного типу.
- `encode_record_binary`, `decode_record_binary`: бінарна послідовність полів для анонімного композитного `record` (OID 2249); дані полів зберігаються без змін відповідно до їхніх типів, а масиви, наприклад `text[]`, можуть вкладатися.
- `encode_record_array_binary`, `decode_record_array_binary`: бінарний round-trip для масивів `_record` (OID 2287); заголовок масиву та довжина кожного елемента розбираються однорідно через структуру фіксованого розміру.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: структури фіксованого розміру `zerocopy` з використанням big-endian `I32`/`U32`; префікси масивів та композитних записів більше не розрізаються вручну за байтовим зсувом.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: стандартні OID-константи для `record`, `_record` та `unknown`; параметри `unknown` прив'язуються як текст у текстовому та бінарному форматах.

### SCRAM і MD5

- `ServerSecret`: розбір, генерація та видача `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- І клієнт, і сервер застосовують SASLprep (RFC 4013) до пароля перед PBKDF2; якщо нормалізація неможлива, використовуються сирі байти, що узгоджується з PostgreSQL.
- `ServerExchange`: триетапний handshake на боці сервера; `client_first` повертає `server-first-message`, `client_final` перевіряє доведення та повертає `server-final-message`.
- `ClientExchange`: handshake на боці клієнта; `first`, `final_message`, `verify_server_final`.
- `md5_password`: генерує застарілу відповідь PostgreSQL `md5(md5(password || user) || salt)`.

### Логічна реплікація

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) і `HotStandbyFeedback` (`'h'`) у потоці `CopyBoth`; кодування опускає зовнішній маркер `CopyData`, а `parse` так само приймає корисне навантаження.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, а також потокові транзакції v2, `BeginPrepare ('b')`/двофазні в v3 та розширений `StreamAbort` у v4; `Prepare` і `StreamPrepare` мають однакову структуру, обидва починаються з `flag`. Починаючи з v2, потокові транзакції розміщують `xid` одразу після байта-маркера `Message`/`Type`/`Relation`, і надається `parse_in_stream`.
- `PgOutputVersion`: від `V1` до `V4`; `StreamAbort` містить лише `xid` і `subxid` у v2/v3, v4 додає `abort_lsn` і `abort_time`; кодування та декодування суворо вибирають структуру залежно від версії.
- `TupleData`, `TupleValue`, `OldTuple`: запозичення байтів кадру без копіювання для чотирьох типів значень стовпців `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: шістнадцяткове відображення та розбір `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` і `PG_EPOCH_UNIX_DAY` надають зміщення від епохи 2000-01-01.

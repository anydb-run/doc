# anydb_pg_proto

Чистий Rust-декодер/кодер для протоколу PostgreSQL v3: повідомлення переднього та заднього боків, двостороннє узгодження SCRAM-SHA-256, робота з текстовим і двійковим форматами `anydb_base::Datum`, а також декодування/кодування `CopyBoth` і `pgoutput` v1–v4, потрібні для логічного копіювання.

Не залежить від асинхронного рантайму й не утримує сокет. Повідомлення безпосередньо запозичують отримані байти; під час кодування дані записуються в реалізований викликачем `WireBuf`, а мережевий шар може безпосередньо записувати їх у пуловані блоки відправки й на місці заповнювати чотирибайтову довжину. Розбиття на фрагменти та об'єднання пакетів належить до обов'язків мережевого шару; цей crate лише перевіряє кількість байтів у кадрі та кількість параметрів.

OID параметрів `Parse` для розширених запитів, значення параметрів `Bind` і коди форматів за типових обсягів зберігаються безпосередньо в inline-буфері (8 параметрів і 2 коди форматів), тому для цих списків у кожному повідомленні окремо не виділяється пам'ять у кучі; до кучі вдаються лише тоді, коли inline-ємність вичерпано.

Під час ініціалізації підтримуються версії від v3.0 до v3.2: довжина ключів у `CancelRequest` і `BackendKeyData` розбирається відповідно до фактичної довжини в мережі; у v3.2 ключ може мати від 4 до 256 байтів. `PG19_PARAMETER_STATUS` надає стандартні параметри, які слід повернути після завершення ініціалізації PG 19.

## Використання

### Повідомлення та кадри

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Параметри ініціалізації запозичуються з builderа й мають залишатися чинними до завершення кодування
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Запит і Sync є сусідніми повідомленнями; парсер послідовно витягує їх із одного й того самого відрізка байтів
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Розширені цілі використовують фіксований OID і великобайтовий двійковий формат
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

Результат декодування запозичує вхідні байти, тому попереднє повідомлення потрібно викинути до наступного розбору.

### Аутентифікація

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // У реальному розгортанні verifier походить із pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Фіксований nonce спрощує відтворення; сервер може замість нього використовувати ServerExchange::random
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

## Інтерфейси

### Ініціалізація та передній бік

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` у `CancelRequest` є запозиченим зрізом із довжиною від 4 до 256 байтів. Параметри ініціалізації надають доступники `user`, `database`, `options` і `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: номери версій протоколу; `SslRequest { direct }` позначає пряме TLS-з'єднання, у якому перший байт одразу є TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметри узгодження під час ініціалізації PG 19.
- `StartupParamBuilder`: формує пари параметрів `name\0value`; `StartupParam` запозичує їхні байти й ітерується ними.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: визначає, як розбирати спільну позначку `p` — як відкритий текст/пароль MD5 або як відповідь SASL.

### Задній бік

- `BeMessage`: усі `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: повні поля `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: п'ятибайтовий SQLSTATE; поширені умови представлені пов'язаними константами. Серед них — таймаут транзакції `25P04`, таймаут бездіяльної транзакції `25P03`, недоступність блокування `55P03`, таймаут бездіяльної сесії `57P05`, невдала транзакція `25P02`, взаємне блокування `40P01` і заборонена операція в межах активної транзакції `25001`.
- `FieldDescription`: ім'я стовпця, OID таблиці, номер атрибута, OID типу, ширина, модифікатор типу та формат; `new_array` створює одновимірний стовпець масиву й повертає `None`, якщо для типу елементів немає OID масиву.

### Кодування та обмеження

- `WireBuf`: інтерфейс для кодування; `Vec<u8>` є реалізацією за замовчуванням. Мережевий шар може реалізувати його для пулованих блоків відправки, щоб безпосередньо записувати повідомлення у відправні блоки.
- `MAX_FRAME_LEN`: за замовчуванням максимальний розмір кадру становить 64 MiB; кадри із заявленою довжиною понад це обмеження відхиляються.
- `MAX_UNAUTH_FRAME_LEN`: максимальний розмір кадру до завершення аутентифікації становить 16 KiB, щоб запобігти збільшенню буфера в незавершеному з'єднанні.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: обмеження кількості параметрів, стовпців результату та елементів масиву.
- `MAX_SASL_METHOD`: максимальна кількість механізмів SASL, заявлених в одному запиті на аутентифікацію.
- `MAX_STARTUP_PACKET_LEN`: верхня межа пакету підключення, узгоднена зі значенням 10000 байт у PostgreSQL.

### Типи OID і Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: уніфіковане відображення скалярних і масивних OID, що безпосередньо повторно використовує `anydb_pg_err::OidMap` та `SqlType` без підтримання окремої таблиці масивних OID; `typlen` перекриває типи фіксованої довжини, `cstring` має значення `-2`, а `vector` — змінну довжину.
- `DynamicOidMap`: вивчає динамічні OID публікації за `Type ('Y')` у потоці копіювання та здійснює двосторонній пошук за OID або ім'ям типу для `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` і `vector`.
- `encode_datum_text`, `encode_datum_binary`: цілі числа записуються безпосередньо у вихідний буфер за допомогою `itoa`, а з плаваючою комою — за допомогою `zmij`.
- `encode_datum_typed`: залежно від типу стовпця розрізняє текстові префікси для `inet` і `cidr`, а також бінарний прапорець `is_cidr`; до тексту `timestamptz` додається зміщення `+00`.
- `DecodeBuf`: декодування тексту та бінарних даних; для тексту й байтових строків запозичує вхідні дані, а для `numeric`, екранованого `bytea`, `vector` і бінарного `varbit` — внутрішній буфер.
- Перекриває `bool`, усі ширини цілих чисел, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` і `numeric`.
- `pg_lsn` декодується як `Uint8`, а текстове представлення `varbit` — як `Text`; жоден із цих типів не має окремого варіанта в `Datum`.
- `infinity` для `timestamp` і багатовимірні масиви не охоплюються представленням `Datum`, тому повертається помилка `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: текстовий і бінарний формати однорівневих масивів, у яких кожен елемент кодується відповідно до його оголошеного типу.
- `encode_record_binary`, `decode_record_binary`: бінарна послідовність полів анонімного складеного типу `record` (OID 2249); навантаження полів зберігається в незмінному вигляді відповідно до їхніх типів, а всередині можуть вкладатися масиви, зокрема `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: бінарний цикл масиву `_record` (OID 2287); заголовок масиву та довжину кожного елемента розбирає єдина структура фіксованої довжини.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: структури фіксованої довжини для `zerocopy`, що використовують великобайтові `I32`/`U32`; префікси масивів і складених записів більше не розрізаються вручну за байтовими зміщеннями.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: стандартні константи OID для `record`, `_record` і `unknown`; параметр `unknown` прив'язується як текст як у текстовому, так і в бінарному форматах.

### SCRAM і MD5

- `ServerSecret`: розбір, формування та виведення значень `SCRAM-SHA-256$<кількість_ітерацій>:<сіль>$<StoredKey>:<ServerKey>`.
- Клієнт і сервер застосовують SASLprep (RFC 4013) до пароля перед PBKDF2; якщо нормалізація неможлива, повертаються вихідні байти — відповідно до PostgreSQL.
- `ServerExchange`: триетапне встановлення з'єднання на стороні сервера; `client_first` повертає `server-first-message`, а `client_final` перевіряє підтвердження й повертає `server-final-message`.
- `ClientExchange`: встановлення з'єднання на стороні клієнта; `first`, `final_message`, `verify_server_final`.
- `md5_password`: формування відповіді PostgreSQL застарілого типу `md5(md5(password || user) || salt)`.

### Логічне копіювання

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) і `HotStandbyFeedback` (`'h'`) у потоці `CopyBoth`; під час кодування позначка `CopyData` навколо них не додається, а `parse` також приймає лише їхнє навантаження.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, а також потокові транзакції версії v2, `BeginPrepare ('b')` із двоетапним підтвердженням у версії v3 і розширення `StreamAbort` у версії v4; `Prepare` і `StreamPrepare` мають однакову структуру й починаються з `flag`. Починаючи з v2, потокова транзакція після байтів позначок `Message`/`Type`/`Relation` одразу містить `xid`, а також надається `parse_in_stream`.
- `PgOutputVersion`: від `V1` до `V4`; у v2/v3 `StreamAbort` містить лише `xid` і `subxid`, а у v4 до них додаються `abort_lsn` і `abort_time`; кодування й декодування суворо вибирають структуру залежно від версії.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` — чотири типи значень стовпців, які запозичують байти кадрів без копіювання.
- `PgLsn`: шістнадцяткове відображення та розбір `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` задають зміщення від епохи 2000-01-01.

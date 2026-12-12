# anydb_pg_proto

PostgreSQL v3 желілік хаттамасын кодтау/декодтауға арналған таза Rust-кітапханасы: алдыңғы және артқы жақ хабарламалары, SCRAM-SHA-256 екі жақты қол алысуы, `anydb_base::Datum`-мен интеграцияланған мәтіндік және бинарлық форматтар, сондай-ақ логикалық репликация үшін қажетті `CopyBoth` және `pgoutput` v1–v4 кодтау/декодтау.

Асинхронды орындау ортасына тәуелді емес, сокетті ұстамайды. Хабарламалар қабылданған байттарды тікелей пайдаланады; кодтау нәтижесі шақырушы тарап жүзеге асырған `WireBuf`-ке жазылады, ал желілік қабат оны пулдан алынған жіберу блоктарына тікелей жазып, төрт байттық ұзындықты сол жерде толтыра алады. Бөлшектеу мен пакеттерді жабыстыруды желілік қабат атқарады, бұл crate тек бір кадрдағы байт саны мен параметрлер санын тексереді.

Кеңейтілген сұраулардағы `Parse` параметрлерінің OID-тері, `Bind` параметрлерінің мәндері мен формат кодтары әдеттегі көлемде (8 парамет

Іске қосу кезеңінде v3.0-ден v3.2-ге дейін қолдау көрсетіледі: `CancelRequest` пен `BackendKeyData` кілт ұзындығы желідегі ұзындық бойынша талданатын, v3.2 4-тен 256 байтқа дейінгі кілтті алып жүре алады. `PG19_PARAMETER_STATUS` PG 19 іске қосылған соң қайтару керек стандартты параметрлерді көрсетеді.

## Қолдану

### Хабарламалар мен кадрлар

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Іске қосу параметрлері builder-ден алынады, кодтау аяқталғанша оны сақтап қалу қажет
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Сұрау мен Sync — қатар орналасқан екі хабарлама, талдаушы оларды бірдей байттық сегменттен ретімен алады
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Кеңейтілген бүтін сандар тұрақты OID пен үлкен соққылы бинарлық форматты қолданады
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

Толық мысал `examples/wire_round_trip.rs` файлында берілген.

Декодтау нәтижесі кіріс байттарына сілтеме жасайды, сондықтан келесі талдауға дейін алдыңғы хабарламаны тастау керек.

### Аутентификация

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Нақты орналастыру кезінде verifier pg_authid келісімінен алынады
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Тұрақты nonce қайталауға мүмкіндік береді; сервер қажет болса ServerExchange::random нұсқасына ауыса алады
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

Толық мысал `examples/scram_handshake.rs` файлында берілген.

## Интерфейстер

### Іске қосу және фронтенд

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-тің `secret` өрісі қарызға алынған слайс болып табылады, ұзындығы 4-тен 256 байтқа дейін шектеледі. Іске қосу параметрлері `user`, `database`, `options`, `application_name` қолжеткізушілерін ұсынады.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: протокол нұсқасының нөмірі; `SslRequest { direct }` алғашқы байттан бастап TLS ClientHello жіберілетін тікелей TLS қосылымын білдіреді.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 іске қосу келіссөзі параметрлері.
- `StartupParamBuilder`: `name\0value` параметр жұптарын біріктіреді; `StartupParam` оның байттар итерациясына сілтеме жасайды.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: ортақ `p` белгісін ашық мәтін/MD5 құпиясөзі немесе SASL жауабы бойынша талдау тәсілін таңдайды.

### Бэкенд

- `BeMessage`: барлық `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: толық `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` өрістері.
- `SqlState`: бес байттық SQLSTATE; жиі қолданылатын жағдайларға сәйкес константалар ұсынылады; олар арасында транзакция уақытының аяқталуы `25P04`, бос транзакция уақытының аяқталуы `25P03`, құлыптың қолжетімсіздігі `55P03`, бос сессия уақытының аяқталуы `57P05`, сәтсіз транзакция `25P02`, өлім түйіні `40P01` және белсенді транзакция ішінде әрекеттерге тыйым салу `25001` жатады.
- `FieldDescription`: баған атауы, кесте OID, атрибут нөмірі, тип OID, ені, тип модификаторы және форматы; `new_array` бірөлшемді массив бағанын құрайды, элемент типінде массив OID болмаса `None` қайтарады.

### Кодтау және шектеулер

- `WireBuf`: кодтау мақсатындағы интерфейс, `Vec<u8>` — оның стандартты іске асырылуы; желілік қабат оны пакеттелген жіберу блоктары арқылы іске асырып, хабарламаларды тікелей жіберу блоктарына жазуға мүмкіндік береді.
- `MAX_FRAME_LEN`: кадрдың стандартты жоғарғы шегі — 64 MiB; белгіленген ұзындық бұл шектен асса, қабылданбайды.
- `MAX_UNAUTH_FRAME_LEN`: аутентификация аяқталғанға дейінгі кадрдың жоғарғы шегі — 16 KiB, аутентификацияланбаған қосылыстардың буферлерді шамадан тыс кеңейтуіне жол бермейді.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: параметрлер, нәтиже бағандары және массив элементтері санының жоғарғы шектері.
- `MAX_SASL_METHOD`: бір аутентификация сұрауында жарияланатын SASL механизмдерінің ең көп саны.
- `MAX_STARTUP_PACKET_LEN`: иске қосу пакетінің шекті ұзындығы, PostgreSQL-дегі 10000 байтқа сәйкес келеді.

### Түрлердің OID-і және Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: скалярлық OID пен массивтік OID-ді бірыңғай карталау; `anydb_pg_err::OidMap` пен `SqlType` тікелей қайта пайдаланылады, қайталанатын массивтік OID кестесі жүргізілмейді; `typlen` тұрақты өлшемді түрлерді қамтиды, `cstring` — `-2`, `vector` — өзгермелі өлшем.
- `DynamicOidMap`: көшіру ағынындағы `Type ('Y')` арқылы шығарушы жақтың динамикалық OID-терін анықтайды, OID немесе түр атауы бойынша `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` және `vector` түрлерін екі бағытта іздейді.
- `encode_datum_text`, `encode_datum_binary`: бүтін сандарды `itoa`, жүздік үндес сандарды `zmij` арқылы шығыс буферіне тікелей жазады.
- `encode_datum_typed`: бағана түріне қарай `inet` пен `cidr` мәтіндік префикстерін және бинарлық `is_cidr` белгісін ажыратады; `timestamptz` мәтініне `+00` ығысуды қосады.
- `DecodeBuf`: мәтіндік және бинарлық декодтау; мәтін мен байттар тізбегі кірістен пайдаланады, ал `numeric`, қашатын белгілері қойылған `bytea`, `vector` және бинарлық `varbit` ішкі буферден пайдаланады.
- `bool`, бүтін сандардың барлық өлшемдері, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` және `numeric` түрлерін қамтиды.
- `pg_lsn` `Uint8` ретінде декодталады, ал `varbit` мәтіні `Text` ретінде декодталады; бұл екеуінің `Datum` ішінде дербес нұсқалары жоқ.
- `timestamp`-тің `infinity` мәні мен көпөлшемді массивтері `Datum` өрнектеу аясына кірмейді, сондықтан `Unsupported` қатесі қайтарылады.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: бірөлшемді массивтердің мәтіндік және бинарлық форматтары; элементтер мәлімделген түрі бойынша жекелеп кодталады.
- `encode_record_binary`, `decode_record_binary`: анонимді құрама `record` (OID 2249) бинарлық өрістер тізбегі; өріс деректері өз түрлері бойынша түпнұсқа күйінде сақталады, `text[]` сияқты массивтерді ішке қабаттауға болады.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` массивінің (OID 2287) бинарлық екіжақты өткізуі; массив баслығы мен әр элементтің ұзындығы тұрақты өлшемді құрылым арқылы бірыңғай талданатын болады.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` тұрақты өлшемді құрылымдары; үлкен-басты `I32`/`U32` қолданылады, массивтер мен құрама жазбалардың префикстерін байттық ығысу бойынша қолмен бөлудің қажеті жоқ.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` және `unknown` үшін стандартты OID тұрақтылары; `unknown` параметрі мәтіндік және бинарлық форматтардың екеуінде де мәтін ретінде байланыстырылады.

### SCRAM және MD5

- `ServerSecret`: `SCRAM-SHA-256$<итерациялар саны>:<тұз>$<StoredKey>:<ServerKey>` нысанын талдау, құру және шығару.
- Клиент пен сервер PBKDF2 қолданар алдында құпиясөзге SASLprep (RFC 4013) қолданады; қалыпқа келтіру мүмкін болмаса, бастапқы байттарға қайтады, бұл PostgreSQL-пен сәйкес.
- `ServerExchange`: сервер жағының үш кезеңді қол алысуы; `client_first` — `server-first-message` қайтарады, `client_final` дәлелді тексеріп, `server-final-message` қайтарады.
- `ClientExchange`: клиент жағының қол алысуы; `first`, `final_message`, `verify_server_final`.
- `md5_password`: PostgreSQL-дің ескі `md5(md5(password || user) || salt)` жауабын құрады.

### Логикалық көшіру

- `ReplMsg`: `CopyBoth` ағынындағы `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) және `HotStandbyFeedback` (`'h'`); кодтау кезінде сыртқы `CopyData` белгісі қосылмайды, ал `parse` те оның жүгін қабылдайды.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, сондай-ақ v2 ағындық транзакциялары, v3 `BeginPrepare ('b')`/екі кезең және v4 кеңейтілген `StreamAbort`; `Prepare` пен `StreamPrepare` құрылымы бірдей және екеуі де `flag` арқылы басталады. v2-ден бастап ағындық транзакциялар `Message`/`Type`/`Relation` белгі байттарынан кейін бірден `xid` келеді және `parse_in_stream` ұсынылады.
- `PgOutputVersion`: `V1`-ден `V4`-ке дейін; `StreamAbort` v2/v3 нұсқаларында тек `xid` пен `subxid`-тен тұрады, ал v4-те `abort_lsn` және `abort_time` қосылады; кодтау мен декодтау нұсқаға қарай құрылымды қатаң таңдайды.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` төрт бағана мәні нөлдік көшіру арқылы фрейм байттарын алады.
- `PgLsn`: `X/YYYYYYYY` он алтылық көрсету мен талдау; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` — 2000-01-01 дәуір ығысуын береді.

# anydb_pg_proto

Rust тілінде толықтай жүзеге асырылған PostgreSQL v3 желілік хаттамасының кодтаушы-декодтаушысы: алдыңғы және артқы жақ хабарламаларын, екіжақты SCRAM-SHA-256 қол айқастыруын, `anydb_base::Datum` деректерімен өзара іс-қимылдайтын мәтіндік және бинарлық форматтарды, сондай-ақ логикалық репликацияға арналған `CopyBoth` және `pgoutput` v1–v4 кодтаушы-декодтаушыларын қолдайды.

Асинхронды жұмыс ортасына тәуелділігі жоқ, сокеттің иелігін ұстап тұрмайды. Хабарламалар қабылданған байттардан тікелей қарыз алады; кодтау кезінде деректер шақырушы тарап жүзеге асырған `WireBuf` объектісіне жазылады, желілік қабат оны пулданған жіберу буферіне тікелей жазып, төрт байттық ұзындық өрісін сол жерде толықтыра алады. Кадрлау мен біріктіруді желілік қабат басқарады; бұл crate тек әр кадрдың байт саны мен параметрлер санын тексереді.

Кеңейтілген сұраулар үшін `Parse` сұрауының параметр OID-лары, `Bind` сұрауының параметр мәндері және формат кодтары жиі кездесетін өлшемдер шегінде ішке енгізілген түрде сақталады (8 параметр, 2 формат коды); бұл тізімдер әр хабарлама үшін кучадан орын бөлінбейді. Кучадан орын бөліну тек ішке енгізілген сыйымдылықтан асқанда ғана орын алады.

Іске қосу кезеңінде v3.0–v3.2 нұсқалары қолдауланады: `CancelRequest` пен `BackendKeyData` хабарламаларындағы кілт ұзындығы желідегі ұзындық мәнінен анықталады; v3.2 нұсқасы 4–256 байт аралығындағы кілттерді тасымалдай алады. `PG19_PARAMETER_STATUS` тізімінде PG 19 іске қосылып болғаннан кейін сервер хабарлауы тиіс стандартты параметрлер көрсетілген.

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
  // Іске қосу параметрлері builder объектісінен қарыз алынады; кодтау аяқталғанша олар міндетті түрде жарамды болуы керек
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query және Sync — қатар орналасқан екі хабарлама; талдаушы оларды бір байт тізімшесінен кезекпен алады
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Кеңейтілген бүтін сандар тұрақты OID мен үлкен эндиянды бинарлық форматты қолданады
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

Толық мысалды `examples/wire_round_trip.rs` файлынан қараңыз.

Декодтау нәтижелері кіріс байттарынан қарыз алынады, сондықтан келесі талдау басталғанша алдыңғы хабарлама міндетті түрде тасталуы керек.

### Авторизация

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Өндірістік ортада тексергіштер pg_authid кестесінен алынады
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Тұрақты nonce қайталанатын нәтижені қамтамасыз етеді; сервер ServerExchange::random нұсқасына ауыса алады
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

Толық мысалды `examples/scram_handshake.rs` файлынан қараңыз.

## API

### Іске қосу және Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` құрамындағы `secret` — қарыз алынған тізімше, ұзындығы 4–256 байтпен шектеледі. Іске қосу параметрлері `user`, `database`, `options` және `application_name` қолжетімділік функцияларын ұсынады.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: хаттама нұсқасының нөмірлері; `SslRequest { direct }` белгісі тікелей TLS қосылымын білдіреді, оның алғашқы байты TLS ClientHello хабарламасы болып табылады.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 іске қосу келісімі параметрлері.
- `StartupParamBuilder`: `name\0value` параметр жұптарын біріктіреді; `StartupParam` оның байт итераторынан қарыз алады.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: ортақ `p` белгісі ашық мәтін/MD5 құпиясөзі ретінде ме, әлде SASL жауабы ретінде талданатынын анықтайды.

### Back-End

- `BeMessage`: барлық `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail` хабарламаларын қамтиды.
- `ErrorResponse`: `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` өрістерінің толық жиынтығы.
- `SqlState`: бес байтты SQLSTATE; жиі кездесетін жағдайлар тиісті тұрақтылар түрінде берілген: транзакция уақытының аяқталуы `25P04`, бос транзакция уақытының аяқталуы `25P03`, құлыптың қолжетімсіздігі `55P03`, бос сессия уақытының аяқталуы `57P05`, транзакция қатесі `25P02`, өлім түйіні `40P01`, сондай-ақ белсенді транзакция кезінде тыйым салынған әрекеттер `25001`.
- `FieldDescription`: баған атауы, кесте OID-ы, атрибут нөмірі, тип OID-ы, ені, тип модификаторы және формат; `new_array` бірөлшемді массив бағанасын құрады, ал элемент типінің массив OID-ы болмаған жағдайда `None` қайтарады.

### Кодтау және шектеулер

- `WireBuf`: кодтау мақсатына арналған интерфейс; `Vec<u8>` — оның стандартты жүзеге асырылуы; желілік қабат пулданған жіберу буфері үшін бұл интерфейсті жүзеге асырып, хабарламаларды буферге тікелей жазуы мүмкін.
- `MAX_FRAME_LEN`: әр кадрдың стандартты жоғарғы шегі — 64 MiB; бұл шектен асатын жарияланған ұзындықтар қабылданбайды.
- `MAX_UNAUTH_FRAME_LEN`: аутентификация аяқталғанға дейінгі әр кадрдың жоғарғы шегі — 16 KiB; бұл аутентификацияланбаған қосылымдардың буферді шамадан тыс кеңейтуіне жол бермейді.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: параметрлер санының, нәтиже бағандары санының және массив элементтері санының жоғарғы шектері.
- `MAX_SASL_METHOD`: бір аутентификация сұрауында жарияланатын SASL механизмдерінің ең көп саны.
- `MAX_STARTUP_PACKET_LEN`: іске қосу пакетінің ең үлкен өлшемі; PostgreSQL-дегі 10000 байт шегімен сәйкес келеді.

### Типтердің ОИД-тері және Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: скаляр және массив OID-лары арасындағы бірыңғай сәйкестендіру; `anydb_pg_err::OidMap` пен `SqlType` құралдары тікелей қайта пайдаланылады, сондықтан массив OID-ларының қайталанатын кестелерін жасаудың қажеті жоқ; `typlen` тұрақты ұзындықты типтерді қамтиды, `cstring` үшін мән — `-2`, ал `vector` үшін — өзгермелі ұзындық.
- `DynamicOidMap`: Репликация ағынындағы `Type ('Y')` негізінде жәшік берушіден динамикалық OID-дерді үйренеді; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` және `vector` типтерін OID немесе тип атауы арқылы екі жақты іздеуді қолдайды.
- `encode_datum_text`, `encode_datum_binary`: Бүтін сандар `itoa` арқылы, үтірлі сандар `zmij` арқылы шығыс буферіне тікелей жазылады.
- `encode_datum_typed`: Баған типіне қарай `inet` пен `cidr` мәтіндік алдынқойылуын және екіліктік `is_cidr` белгісін ажыратады; `timestamptz` мәтіндігіне `+00` ығыстыруды қосады.
- `DecodeBuf`: Мәтіндік және екіліктік декодтау; мәтін мен байт тізбектері кірістен алынады, ал `numeric`, эскапталған `bytea`, `vector` және екіліктік `varbit` ішкі буферден алынады.
- `bool`, барлық бүтін сандық кеңдіктер, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` және `numeric` қамтылады.
- `pg_lsn` `Uint8`-ге декодталынады, `varbit` мәтіндігі `Text`-ке декодталынады; екеуі де `Datum`-да арнайы нұсқасы жоқ.
- `timestamp`-тың `infinity` және көпөлшемді массивтер `Datum`-дың өрнектелетін аралығынан тыс; `Unsupported` қатесі қайтарылады.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Бірөлшемді массивтердің мәтіндік және екіліктік форматы, әр элемент жарияланған типіне сәйкес ретімен кодтау.
- `encode_record_binary`, `decode_record_binary`: Атаусыз құрамды тип `record` (OID 2249)-дың екіліктік өріс реті; өріс жүктемелері олардың типі бойынша өзгеріссіз сақталады, `text[]` сияқты массивтер ішке орналаса алады.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` массивінің (OID 2287) екіліктік келісі-кетуі; массив басы және әр элементтің ұзындығы бекітілген өлшемді құрылымдар арқылы біркелкі талданады.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: Үлкен басы `I32`/`U32` `zerocopy` бекітілген өлшемді құрылымдар; массив пен құрамды жазбаның алдындағы бөліктер қазір байт ығысуы арқылы қолмен кесілмейді.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` және `unknown` үшін стандартты OID тұрақтылары; `unknown` параметрі мәтіндік және екіліктік форматтарда мәтіндік типке байланады.

### SCRAM және MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`-ді талдау, генерациялау және шығару.
- Тіркелуші мен сервер PBKDF2 орындамас бұрын құпия сөзге SASLprep (RFC 4013) нормализациясын қолданады; нормализация мүмкін болмаса, бастапқы байттарға қайтады, бұл PostgreSQL мінез-құлқымен сәйкес.
- `ServerExchange`: Үш кезеңді сервер жағындағы қол алысу; `client_first` `server-first-message`-ді қайтарып, `client_final` дәлелді тексеріп `server-final-message`-ді қайтарады.
- `ClientExchange`: клиент жағындағы қол алысу; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Ескі PostgreSQL-дің `md5(md5(password || user) || salt)` жауабын түсіреді.

### Логикалық репликация

- `ReplMsg`: `CopyBoth` ағынындағы `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) және `HotStandbyFeedback` (`'h'`); кодтау сыртқы `CopyData` белгісін жазбайды, `parse` де осы жүктемені қабылдайды.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, сондай-ақ v2 ағындық транзакциялар, v3 `BeginPrepare ('b')`/екі кезеңді commit және v4 кеңейтілген `StreamAbort`; `Prepare` мен `StreamPrepare` бірдей жетектендіруді бөліседі, екеуі де `flag`-пен басталады. v2-ден бастап, ағындық транзакциялар `xid`-ті `Message`/`Type`/`Relation` белгі байтынан кейін тікелей орналастырады және `parse_in_stream` қолжетімді.
- `PgOutputVersion`: `V1`-ден `V4`-ке дейін; `StreamAbort` v2/v3-те тек `xid` пен `subxid` алып жүреді, v4-те `abort_lsn` және `abort_time` қосылды; кодтау және декодтау нұсқасы бойынша жетектендіруді қатаң таңдайды.
- `TupleData`, `TupleValue`, `OldTuple`: Төрт баған мәні түрлері `'n'`, `'u'`, `'t'`, `'b'`-нің кадр байттарын нөлдік көшіру арқылы алу.
- `PgLsn`: `X/YYYYYYYY` он алты жүйесіндегі көрсету мен талдау; `PG_EPOCH_UNIX_MICRO` және `PG_EPOCH_UNIX_DAY` 2000-01-01 дәуіріне қатысты ығыстыруды береді.

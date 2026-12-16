# anydb_pg_proto

PostgreSQL v3 wire протоколы үшін таза Rust кодтары: фронт-енд және бэк-енд хабарламалары, екіжақты SCRAM-SHA-256 қол алысуы, `anydb_base::Datum`-мен бірлесіп жұмыс істейтін мәтіндік және бинарлық формалар, сонымен қатар логикалық репликация үшін `CopyBoth` және `pgoutput` v1–v4 кодтары.

Асинхронды runtime-ге тәуелділік жоқ, сокет иеленуі жоқ. Хабарламалар қабылданған байттарды тікелей иемденеді; кодтау шақырушы арқылы іске асырылған `WireBuf`-қа жазылады, ол желі қабаты арқылы толықтырылған жіберу буферлеріне тікелей жазып, төрт байттық ұзандықты орынынан қайта толтыра алады. Фреймдеу және біріктіру желі қабаты арқылы қамтамасыз етіледі; бұл crate тек фрейм әрқайсысының байт санын және параметр санын тексереді.

Ұлғайтылған сұрастар үшін `Parse` параметр OIDs, `Bind` параметр мәндері және формат коды жиыны кәдімгі өлшемдерге дейін (8 параметр, 2 формат коды) ішкі түрде сақталады; осы тізімдер үшін хабарлама әрқайсысына heap бөлу жасалмайды. Heap бөлу тек ішкі қабілет шегі асып кеткенде ғана іске қосылады.

Бастапқы кезең v3.0-ден v3.2-ге дейін қолдау көрсетеді: `CancelRequest` және `BackendKeyData` үшін кілт ұзындығы желідегі ұзындықтан оқылады, ал v3.2 4-тен 256 байтқа дейінгі кілттерді тасымалдай алады. `PG19_PARAMETER_STATUS` сервердің PG 19 бастапқы жұмысы аяқталғаннан кейін хабарлауы тиіс стандартты параметрлерді көрсетеді.

## Пайдалану

### Хабарламалар мен фреймдер

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Бастапқы параметрлер builder-ден иемденеді; кодтау аяқталғанға дейін олар өмір сүруі тиіс
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query және Sync — екі көршілес хабарлама; талдаушы оларды сол байт тізбегінен рет-ретімен бөліп алады
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Ұлғайтылған бүтін сандар тұрақты OID және big-endian бинарлық формат қолданады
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

`examples/wire_round_trip.rs` файлында толық мысалды қараңыз.

Декөділдендірілген нәтижелер кіріс байттардан кірістіріледі, сондықтан келесі талдау алдында алдыңғы хабарламаны жабу қажет.

### Авторизация

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Өндірістік ортада тексеруші pg_authid кестесінен алынады
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Тұрақты nonce қайталанатындықты қамтамасыз етеді; серверлер ServerExchange::random-ға ауыса алады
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

`examples/scram_handshake.rs` файлында толық мысалды қараңыз.

## API

### Іске қосу және Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`-тағығы `secret` — 4-тен 256 байтқа дейінгі ұзындығы бар кірістірілген тізім. Іске қосу параметрлері `user`, `database`, `options` және `application_name` қолдаушыларын ашады.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: хабарлама протоколы нұсқалары; `SslRequest { direct }` бірінші байты TLS ClientHello болып табылатын тікелей TLS қосылыс белгісін қояды.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 іске қосу келісімі параметрлері.
- `StartupParamBuilder`: `name\0value` параметр жұптарын біріктіреді; `StartupParam` өз байт итераторын кірістіреді.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: ортақ `p` белгісі қарапайым/MD5 параоль ретінде немесе SASL жауабы ретінде талданады деп анықтайды.

### Back-End

- `BeMessage`: барлық `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: толық `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` өрістері.
- `SqlState`: бес байттық SQLSTATE; жиі кездесетін жағдайлар байланыстық тұрақтылар ретінде қолжетімді; транзакция мерзімінің аяқталуы `25P04`, транзакцияда бос тұру мерзімінің аяқталуы `25P03`, құлып қолжетімсіз `55P03`, бос сессия мерзімінің аяқталуы `57P05`, сәтсіз транзакция `25P02`, өлі қисық `40P01` және белсенді транзакцияда тыйым салынған амал `25001` қамтылады.
- `FieldDescription`: баған атауы, кесте OID, атрибут нөмірі, тип OID, ені, тип модификаторы және форматы; `new_array` бір өлшемді массив бағанын түзеді, элемент типінің массив OID-і болмаған жағдайда `None` қайтарады.

### Кодтау және шектеулер

- `WireBuf`: кодтау мақсатындағы интерфейс; `Vec<u8>` — негізгі орындалуы; желілік қабат оны пулданған жіберу буферлері үшін орындап, хабарламаларды тікелей буферге жаза алады.
- `MAX_FRAME_LEN`: кадрға арналған негізгі шек — 64 MiB; осы шектен асатын жарияланған ұзындық қабылданбайды.
- `MAX_UNAUTH_FRAME_LEN`: аутентификация толық аяқталғанға дейін кадрға арналған 16 KiB шекті, аутентификацияланбаған қосылыстардың буфер пайдаланылуын арттыруын болдырмайды.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: параметр саны, нәтиже баған саны және массив элементтері саны бойынша жоғарғы шектер.
- `MAX_SASL_METHOD`: бір аутентификация сұранысында жарияланатын SASL механизмдерінің саны бойынша жоғарғы шек.
- `MAX_STARTUP_PACKET_LEN`: Бастапқы пакеттің максималды өлшемі, PostgreSQL-дің 10000 байтына сәйкес келеді.

### Типтердің ОИД-тері және Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: скаляр және массив ОИД-тері арасындағы бірыңғай сәйкестік, қосымша массив ОИД кестесін ұстастанбай тізбемен `anydb_pg_err::OidMap` және `SqlType`-ті қайта пайдаланады; `typlen` тұрақты еніндегі типтерді қамтиды, `cstring` — `-2`, `vector` — айнымалы ұзындықтағы.
- `DynamicOidMap`: репликация ағынындағы `Type ('Y')` негізінде жариялаушыдан динамиктік ОИД-лерді үйренеді; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` және `vector` үшін ОИД немесе тип атауы бойынша екі бағытты іздеуді қолдайды.
- `encode_datum_text`, `encode_datum_binary`: бүтін сандар `itoa` арқылы, жүзекті нүктелі сандар `zmij` арқылы түзелей шығыс буферіне жазылады.
- `encode_datum_typed`: бағананың түріне қарай `inet` пен `cidr` арасында мәтін префиксін және екілік `is_cidr` белгісін айырады; `timestamptz` мәтініне `+00` осытпаны қосады.
- `DecodeBuf`: мәтін мен екілік декодтау; мәтін және байт тізбектері кіріс буферінен сатып алады, ал `numeric`, экраниранған `bytea`, `vector` және екілік `varbit` ішкі буферден сатып алады.
- Қамтиды: `bool`, барлық бүтін сан ені, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` және `numeric`.
- `pg_lsn` `Uint8` ретінде, ал `varbit` мәтіні `Text` ретінде декодталады; екеуінің де `Datum`-да арналық нұсқасы жоқ.
- `timestamp`-қа `infinity` және көп өлшемді массивтер `Datum` өрнектеу ауқымынан тыс; `Unsupported` қатесі қайтарылады.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: бір өлшемді массивтерге арналған мәтін және екілік формалар, әр элемент жарияланған түрі бойынша кодталады.
- `encode_record_binary`, `decode_record_binary`: атсыз құрылымды `record` (OID 2249) үшін екілік өріздер тізбегі; өріздердің мазмұны сәйкес түрлері бойынша қалпы қалдырылады, ал `text[]` сияқты массивтер жұмылуы мүмкін.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` массивтерінің (OID 2287) екілік жол-қайтарым; массив басы және әр элемент ұзындығы тұрақты өлшемді құрылым арқылы біркелкі талданады.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: үлкен байт тәртібіндегі `I32`/`U32` қолданылатын `zerocopy` тұрақты өлшемді құрылымдар; массив пен құрылымды жазба префикстері енді байт ығысуы бойынша қолмен кесілмейді.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` және `unknown` үшін стандартты OID тұрақтылары; `unknown` параметрлері мәтін де, екілік форматта да мәтін ретінде байланады.

### SCRAM және MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` талдау, генерлеу және шығару.
- Клиент пен сервер PBKDF2-ден бұрын парольге SASLprep (RFC 4013) қолданады; нормализация мүмкін болмаса, бастапқы байттарға қайтады, бұл PostgreSQL-мен сәйкес.
- `ServerExchange`: үш кезеңді сервер жағындағы қол алысу; `client_first` `server-first-message`-ті қайтарады, `client_final` дәлелді растайды және `server-final-message`-ті қайтарады.
- `ClientExchange`: клиент жағындағы қол алысу; `first`, `final_message`, `verify_server_final`.
- `md5_password`: дәстүрлі PostgreSQL `md5(md5(password || user) || salt)` жауабын қалыптастырады.

### Логикалық репликация

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), және `HotStandbyFeedback` (`'h'`) `CopyBoth` ағынында; кодтау сыртқы `CopyData` белгісін елемейді, ал `parse` да мазмұнды қабылдайды.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, сондай-ақ v2 ағындық транзакциялар, v3 `BeginPrepare ('b')`/екі кезеңді және v4 кеңейтілген `StreamAbort`; `Prepare` және `StreamPrepare` бірдей құрылымды бөліседі, екеуі де `flag`-тен басталады. V2-ден бастап, ағындық транзакциялар `xid`-ді `Message`/`Type`/`Relation` белгілеуші байтынан кейін тікелей орналастырады, және `parse_in_stream` қарастырылған.
- `PgOutputVersion`: `V1`-ден `V4`-ке дейін; `StreamAbort` v2/v3-те тек `xid` және `subxid` тасиды, v4 `abort_lsn` және `abort_time` қосады; кодтау және декодтау нұсқаға қарай құрылымды қатаң таңдайды.
- `TupleData`, `TupleValue`, `OldTuple`: төрт баған мазмұн типтері `'n'`, `'u'`, `'t'`, `'b'` үшін кадр байттарын нөл-копиялау арқылы алу.
- `PgLsn`: `X/YYYYYYYY` он алты жүйелік түрде көрсету және талдау; `PG_EPOCH_UNIX_MICRO` және `PG_EPOCH_UNIX_DAY` 2000-01-01 дәуірінен ауытқуларды ұсынады.

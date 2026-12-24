# anydb_pg_proto

PostgreSQL v3 желобо протоколу үчүн таза Rust кодек: фронт-енд жана арткы-енд билдирүүлери, эки багыттагы SCRAM-SHA-256 кол жаңырыгы, `anydb_base::Datum` менен аңыш болгон тексттик жана бинардый форматы, жана логикалык репликация үчүн `CopyBoth` жана `pgoutput` v1–v4 кодектери.

Асинхрондук runtime-ке таянуу жок, сокет ээлиги жок. Билдирүүлөр кабыл алынган байттарды түздөн-түз колдонушат; коддоо чакыруучу тараптан иштелип чыккан `WireBuf`га жазат, аны тармак катламы пулданууланган жөнөтүү буферлерине түздөн-түз жазып, төрт байттуу узундукту орунунда толтура алат. Кадрлоо жана бириктирүү тармак катламы тараптан башкарылат; бул crate кадр сайын байт санын жана параметр санын гана текшерет.

Кеңейтилген сураныштар үчүн `Parse` параметр OIDлери, `Bind` параметр маанилери жана формат коддору көп колдонулган өлчөмдөргө чейин инлайн сакталат (8 параметр, 2 формат коду); бул тизмелер үчүн билдирүү сайын heap бөлүштүрүү жасалбайт. Heap бөлүштүрүү инлайн жетиштүүлүк өткөндө гана ишке кирет.

Баштоо фазасы v3.0 дөн v3.2 ге чейин колдошот: `CancelRequest` жана `BackendKeyData` үчүн ачкычтин узундугу желобо узундугунан аныкталат, жана v3.2 4 түп 256 байт болгон ачкычтарды ташый алат. `PG19_PARAMETER_STATUS` PG 19 баштоо аяктагандан кийин сервер кабылдоо керек стандарттуу параметрлердин тизмесин берет.

## Колдонуу

### Билдирүүлөр жана кадрлар

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Баштоо параметрлери куруучудан эмгек алынат; алар коддоо аяктаганга чейин жашап калуусу керек
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query жана Sync эки кошу билдирүү; анализатор аларды ошол эле байт кесиндисинен артыздуу алат
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Кеңейтилген бүтүн сандар туруктуу OID жана big-endian бинардый форматын колдонушат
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

Толук мисалды `examples/wire_round_trip.rs` файлынан көрүңүз.

Декоддолгон жыйынтыктар киргизилген байттардан сылтамаланат, ошондуктан кийинки талдоодон мурун мурунку билдирүүнү боскоо зарыл.

### Аутентификация

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Өндүрүштө текшерүүчү pg_authid'ден алынат
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Тынч nonce процессти кайталагылыкка камсыз кылат; серверлер ServerExchange::random'ге өтүүсү мүмкүн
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

Толук мисалды `examples/scram_handshake.rs` файлынан көрүңүз.

## API

### Баштоо жана Алдыңкы бөлүк

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest`'теги `secret` узундугу 4төн 256 байтка чейин чектелген сылтамаланган кесек. Баштоо параметрлери `user`, `database`, `options` жана `application_name` доступчударын ачат.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: протокол версия номерлери; `SslRequest { direct }` биринчи байты TLS ClientHello болгон түз TLS байланышын белгилейт.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 баштоо сүйлөшүү параметрлери.
- `StartupParamBuilder`: `name\0value` параметр жуптарын кошуу; `StartupParam` анын байт итераторун сылтамаланат.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: бөлүштүрүлгөн `p` белгини жөнөкөй/MD5 пароль же SASL жообу катары чечмелешип талдоо башыны тандоо.

### Арткы бөлүк

- `BeMessage`: бардык `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: толук `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` талаалары.
- `SqlState`: беш байттуу SQLSTATE; кеңири таралган шарттар тиешелүү туруктуу маанилер түрүндө берилет; аларга транзакциянын убактысы өткөн `25P04`, транзакцияда бош турган убакыт өткөн `25P03`, кулпу жеткиликтүү эмес `55P03`, бош отурган сессиянын убактысы өткөн `57P05`, ишке ашпаган транзакция `25P02`, деадлок `40P01` жана активдүү транзакцияда операцияга уруксат жок `25001` кирет.
- `FieldDescription`: багандын аты, таблицанын OID'i, атрибуттун номери, типтин OID'i, туурасы, типтин модификатору жана форматы; `new_array` бир өлчөмдүү массив баганын түзөт, элементтин типинде массив OID'i болбосо, `None` кайтарат.

### Коддоо жана чектөөлөр

- `WireBuf`: коддоо максатындагы интерфейс; `Vec<u8>` — демейки ишке ашыруу; тармак катмары билдирүүлөрдү буферге түздөн-түз жазуу үчүн чогултулган жөнөтүү буферлери боюнча аны ишке ашыра алат.
- `MAX_FRAME_LEN`: ар бир кадр үчүн демейки чектөө — 64 МиБ; мындан ашкан жарыяланган узундук четке кагылат.
- `MAX_UNAUTH_FRAME_LEN`: аутентификация аяктаганга чейин ар бир кадр үчүн чектөө — 16 КиБ; аутентификацияланбаган туташуулардын буферди колдонууну күчөтүшүнө жол бербейт.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: параметрлердин санынын, натыйжа баганаларынын санынын жана массив элементтеринин санынын жогорку чектери.
- `MAX_SASL_METHOD`: бир аутентификация талабында жарыялануучу SASL механизмдеринин санынын жогорку чеги.
- `MAX_STARTUP_PACKET_LEN`: иштетүү пакетинин эң чоң өлчөмү, PostgreSQL'дин 10000 байтына дал келет.

### Типтердин OID'дери жана Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: скалярдык жана массив OID'дери ортосундагы бирдиктүү дал келтирүү; `anydb_pg_err::OidMap` жана `SqlType` түздөн-түз кайра колдонулат, массив OID'дери боюнча кошумча таблицаны кармоо талап кылынбайт; `typlen` туруктуу туурасындагы типтерди камтыйт, `cstring` — `-2`, `vector` — өзгөрмө узундуктагы тип.
- `DynamicOidMap`: репликация агымындагы `Type ('Y')` белгисинин негизинде жаратуучудан динамикалык OID'дерди үйрөнөт; `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` жана `vector` үчүн OID же типтин аты боюнча эки тараптуу издөөнү колдойт.
- `encode_datum_text`, `encode_datum_binary`: бүтүн сандар `itoa` аркылуу, жылжымалуу титерлүү сандар `zmij` аркылуу түз чыгуу буферине жазылат.
- `encode_datum_typed`: багана түрү боюнча `inet` менен `cidr` ортосунда текст префикси жана бинардук `is_cidr` белгисин ажыратат; `timestamptz` текстине `+00` жылыштырууну кошулат.
- `DecodeBuf`: текст жана бинардук декодирлөө; текст жана байт катарлары кирүү маалыматынан алынат, ал эми `numeric`, экранирленген `bytea`, `vector` жана бинардук `varbit` ички буферден алынат.
- `bool`, бардык бүтүн сан өлчөмдөрү, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` жана `numeric` кагылат.
- `pg_lsn` `Uint8` ге декодирленет, `varbit` текст `Text` ге декодирленет; экөө тең `Datum` ичинде арнакалык вариантка ээ эмес.
- `timestamp` үчүн `infinity` жана көп өлчөмдүү массивдер `Datum` ишенимдүү аралыгынан ашып кетет; `Unsupported` катасы кайтарылат.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: бир өлчөмдүү массивдер үчүн текст жана бинардук форматтар; ар бир элемент жарыяланган түрү боюнча коддолот.
- `encode_record_binary`, `decode_record_binary`: аты жок жыйынды `record` (OID 2249) үчүн бинардук талаа ырааттуулугу; талаа маалыматтары ар бир өзүнчө түрү боюнча оозунда калтырылат, `text[]` сыяктуу массивдер көмүрөлөтүүгө мүмкүн.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` массивдери (OID 2287) үчүн бинардук кайталоо; массив таштамасы жана ар бир элементтин узундугу туруктуу өлчөмдүү структура аркылуу бирдей түрдө талданат.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: big-endian `I32`/`U32` колдонгон `zerocopy` туруктуу өлчөмдүү структуралар; массив жана жыйынды-рекорд таштамалары эми байт офсети боюнча кол менен кесилбейт.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` жана `unknown` үчүн стандарттуу OID константалары; `unknown` параметрлери текст жана бинардук форматтарда текст катары байланат.

### SCRAM жана MD5

- `ServerSecret`: `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` талдоо, жармоо жана чыгаруу.
- Клиент жана сервер экөө тең PBKDF2ден мурун сүрөттөмөгө SASLprep (RFC 4013) колдонушат; нормалдаштыруу мүмкүн болбосо, жөн байттарга кайтышат, бул PostgreSQL менен ынга туура келет.
- `ServerExchange`: үч кадамдык сервердик кол алышуу; `client_first` `server-first-message` кайтарат, `client_final` далилди текшерип `server-final-message` кайтарат.
- `ClientExchange`: клиенттик кол алышуу; `first`, `final_message`, `verify_server_final`.
- `md5_password`: мурунку PostgreSQL `md5(md5(password || user) || salt)` жообун түзөт.

### Логикалык репликация

- `ReplMsg`: `CopyBoth` агымындагы `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) жана `HotStandbyFeedback` (`'h'`); коддоо сырткы `CopyData` белгисин жокко чыгарат, ал эми `parse` ошондой эле жүктөмдү кабыл алат.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ошондой эле v2 агымындагы транзакциялар, v3 `BeginPrepare ('b')`/эки фазалуу жана v4-кеңейтилген `StreamAbort`; `Prepare` жана `StreamPrepare` бирдей жайгашууду бөлүшөт, экөө тең `flag` менен башталат. v2ден баштап, агымындагы транзакциялар `xid`ди `Message`/`Type`/`Relation` белги байтынан кийинки жерге коет, жана `parse_in_stream` жеткирилет.
- `PgOutputVersion`: `V1`ден `V4`кө чейин; `StreamAbort` v2/v3тө `xid` жана `subxid` гана ташыйт, v4 `abort_lsn` жана `abort_time` кошуп берет; коддоо жана декоддоо версия боюнча жайгашууну так тандайт.
- `TupleData`, `TupleValue`, `OldTuple`: төрт багана мааниси түрлөрү `'n'`, `'u'`, `'t'`, `'b'` үчүн кадр байттарын нөлдүк көчүрүү менен алуу.
- `PgLsn`: `X/YYYYYYYY` он алтыдук көрсөтүү жана талдоо; `PG_EPOCH_UNIX_MICRO` жана `PG_EPOCH_UNIX_DAY` 2000-01-01 эпохасынан алыстыктарды берет.

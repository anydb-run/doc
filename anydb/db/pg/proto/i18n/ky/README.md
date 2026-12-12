# anydb_pg_proto

PostgreSQL v3 сызык протоколу үчүн таза Rust-та жазылган коддоо-чечүүчү: алдыңкы жана арткы тараптын билдирүүлөрү, SCRAM-SHA-256 эки тараптуу кол макулдашуусу, `anydb_base::Datum` менен иштешүүчү тексттик жана бинардык форматтар, ошондой эле логикалык репликация үчүн зарыл болгон `CopyBoth` жана `pgoutput` v1–v4 коддоо-чечүүчүлөрү.

Асинхрондуу иштетүүчүгө көз каранды эмес жана socketти кармабайт. Билдирүүлөр кабыл алынган байттарды түздөн-түз карызга алат; коддоо чакыруучу ишке ашырган `WireBuf`ка жазылат, ал эми тармак катмары аны түздөн-түз пулдаштырылган жөнөтүү блогуна жазып, ошол жеринде төрт байттык узундугун толтура алат. Бөлүштүрүү жана пакеттердин чабылышы тармак катмарынын жоопкерчилигинде, бул crate болсо бир гана кадрдын байт санын жана параметрлердин санын текшерет.

Кеңейтилген сурамдардын `Parse` параметрлеринин OIDдери, `Bind` параметрлеринин маанилери жана формат коддору кадимки көлөмдө түздөн-түз ичке жайгаштырылат (8 параметр, 2 формат коду); ар бир билдирүү бул тизмелер үчүн өзүнчө куйма эстелик бөлбөйт, ичке сыйымдуулуктан ашканда гана куймага өтөт.

Иштетип баштоо баскычында v3.0–v3.2 колдоого алынат: `CancelRequest` жана `BackendKeyData` билдирүүлөрүндөгү ачкычтын узундугу онлайн узундук боюнча чечилет; v3.2 4–256 байт ачкычты ташый алат. `PG19_PARAMETER_STATUS` PG 19 иштетилип бүткөндөн кийин кайтарылып берилиши керек болгон стандарттык параметрлерди көрсөтөт.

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
  // Иштетүү параметрлери builderди карызга алат, коддоо аяктаганга чейин ал сакталып турушу керек
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Сурам жана Sync — катар турган эки билдирүү; чечүүчү аларды бир эле байт сегментинен кезектеп алат
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Кеңейтилген бүтүн сандар туруктуу OID жана чоң-аяк бинардык форматты колдонот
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

Толук мисалды `examples/wire_round_trip.rs` файлынан караңыз.

Чечүү натыйжасы киргизилген байттарды карызга алгандыктан, кийинки чечүүгө чейин мурунку билдирүүнү таштап салуу керек.

### Ырастоо

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Чыныгы иштетүүдө verifier `pg_authid`ден алынат
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Туруктуу nonce кайталоону жеңилдетет; сервер ServerExchange::random колдонушу мүмкүн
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

Толук мисалды `examples/scram_handshake.rs` файлынан караңыз.

## Интерфейстер

### Иштетип баштоо жана алдыңкы тарап

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `CancelRequest` билдирүүсүндөгү `secret` карызга алынган slice болуп саналат жана анын узундугу 4–256 байт менен чектелет. Иштетүү параметрлери `user`, `database`, `options`, `application_name` жеткиргичтерин берет.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: протокол версиясынын номерлери; `SslRequest { direct }` биринчи байтынан тартып эле TLS ClientHello келген түз TLS туташуусун белгилейт.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 иштетип баштоо сүйлөшүүсүнүн параметрлери.
- `StartupParamBuilder`: `name\0value` параметр жуптарын бириктирет; `StartupParam` анын байттарынан итерация аркылуу карызга алат.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: жалпы колдонулган `p` белгисин ачык текст/MD5 паролу же SASL жообу катары чечүүнү тандайт.

### Арткы тарап

- `BeMessage`: бардык `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: толук `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` талаалары.
- `SqlState`: беш байттуу SQLSTATE; кеңири колдонулган шарттар тиешелүү туруктуу маанилер аркылуу берилет; аларга транзакциянын убактысынын өтүшү `25P04`, бош транзакциянын убактысынын өтүшү `25P03`, кулпу колдонууга болбой калганы `55P03`, бош сессиянын убактысынын өтүшү `57P05`, ийгиликсиз транзакция `25P02`, өлүк түйшүк `40P01` жана иштеп жаткан транзакциянын ичинде операцияларды колдонуу тыюу салынганы `25001` кирет.
- `FieldDescription`: багананын аты, таблица OID, атрибут номери, тип OID, туурасы, тип модификатору жана форматы; `new_array` бир өлчөмдүү массив баганасын түзөт, элементтеринин типинде массив OID болбосо `None` кайтарат.

### Коддоо жана чектөөлөр

- `WireBuf`: коддоо максатынын интерфейси; `Vec<u8>` — алдыңкы ишке ашыруу; тармак катмары аны пулдаштырылган жөнөтүү блогу үчүн ишке ашырып, билдирүүлөрдү түздөн-түз жөнөтүү блогуна жазышы мүмкүн.
- `MAX_FRAME_LEN`: кадимки бир кадрдын жогорку чеги — 64 MiB; жарыяланган узундук бул чектен ашса, кабыл алынбайт.
- `MAX_UNAUTH_FRAME_LEN`: ырастоо аяктаганга чейинки бир кадрдын жогорку чеги — 16 KiB; бул ырасталбаган туташуулардын буферлерин чоңойтуусуна жол бербейт.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: параметрлердин, натыйжа баганаларынын жана массив элементтеринин санынын жогорку чектери.
- `MAX_SASL_METHOD`: бир ырастоо талабында жарыяланган SASL механизмдеринин санынын жогорку чеги.
- `MAX_STARTUP_PACKET_LEN`: инициалдаштыруу пакетинин максималдуу узундугу, PostgreSQL'деги 10000 байтка дал келет.

### Түрлөрдүн OID'лөрү жана Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: скалярдык жана массивдик OID'лердин бирдиктүү маппинги; `anydb_pg_err::OidMap` жана `SqlType` түздөн-түз кайра колдонулат, кайталануучу массивдик OID таблицасы кармалбайт; `typlen` туруктуу өлчөмдүү түрлөрдү камтыйт, `cstring` үчүн `-2`, `vector` үчүн өзгөрмө узундук.
- `DynamicOidMap`: репликация агымындагы `Type ('Y')` аркылуу чыгаруучу тараптагы динамикалык OID'лерди аныктайт жана OID же түр аты боюнча `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` жана `vector` түрлөрүн эки тараптуу издейт.
- `encode_datum_text`, `encode_datum_binary`: бүтүн сандарды `itoa`, жөнөкөй үндүү сандарды `zmij` аркылуу чыгаруу буферине түздөн-түз жазат.
- `encode_datum_typed`: багандын түрүнө жараша `inet` менен `cidr` үчүн тексттик префикстерди жана `is_cidr` бинардык белгисин айырмалайт; `timestamptz` текстине `+00` ордун толтуруу кошулат.
- `DecodeBuf`: текст жана бинардык декоддоо; текст жана байт сабы кирүү маалыматын колдонот, `numeric`, экранилген `bytea`, `vector` жана бинардык `varbit` ички буферден пайдаланат.
- `bool`, бардык бүтүн сан өлчөмдөрү, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` жана `numeric` камтылат.
- `pg_lsn` `Uint8` катары декоддолот, `varbit` текст `Text` катары декоддолот; экөө тең `Datum` ичинде өзүнчө вариантка ээ эмес.
- `timestamp` түрүндөгү `infinity` жана көп өлчөмдүү массивдер `Datum` тарабынан иштелип чыгуу мүмкүн эмес, `Unsupported` катасы кайтарылат.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: бир өлчөмдүү массивдин текст жана бинардык форматы; ар бир элемент билдирүүдөгү түрү боюнча коддолот.
- `encode_record_binary`, `decode_record_binary`: атагусуз татаал `record` (OID 2249) бинардык талааларынын удаалаштыгы; талаалардын жүгү ар биринин түрү боюнча өзгөртүүсүз сакталат, `text[]` сыяктуу массивдерди ичинен камтый алат.
- `encode_record_array_binary`, `decode_record_array_binary`: `_record` массиви (OID 2287) бинардык киргизүү-чыгаруусу; массивтин башы жана ар бир элементтин узундугу бирдей туруктуу өлчөмдүү структура аркылуу талданат.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` туруктуу өлчөмдүү структуралар, чоң учтуу `I32`/`U32` колдонулат; массивтердин жана татаал жазуулардын префикстери эми байт жылышы боюнча кол менен кесилбейт.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: `record`, `_record` жана `unknown` үчүн стандарттуу OID туруктуу маанилери; `unknown` параметри текст жана бинардык форматтарда эки жерде тең текст катары байланыштырылат.

### SCRAM жана MD5

- `ServerSecret`: `SCRAM-SHA-256$<итерациялар_саны>:<туз>$<StoredKey>:<ServerKey>` форматын талдоо, түзүү жана чыгаруу.
- Кардар жана сервер PBKDF2ден мурун паролго SASLprep (RFC 4013) колдонушат; нормалдаштыруу мүмкүн болбосо баштапкы байттарга кайтышат, бул PostgreSQL менен дал келет.
- `ServerExchange`: сервер тараптын үч кадамдуу кол макулдашуусу; `client_first` `server-first-message` кайтарат, `client_final` далилди текшерип `server-final-message` кайтарат.
- `ClientExchange`: кардар тараптын кол макулдашуусу; `first`, `final_message`, `verify_server_final`.
- `md5_password`: PostgreSQLдин эски `md5(md5(password || user) || salt)` жообун түзөт.

### Логикалык репликация

- `ReplMsg`: `CopyBoth` агымындагы `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) жана `HotStandbyFeedback` (`'h'`); коддоодо сырткы `CopyData` белгиси кошулбайт, `parse` ошондой эле анын жүгүн кабыл алат.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, ошондой эле v2 агымдык транзакциялар, v3 `BeginPrepare ('b')`/эки баскычтуу жана v4 кеңейтилген `StreamAbort`; `Prepare` менен `StreamPrepare` бирдей жайгашууга ээ, экөө тең `flag` менен башталат. v2ден баштап агымдык транзакциялар `Message`/`Type`/`Relation` белги байттарынан кийин дароо `xid` менен берилет жана `parse_in_stream` камсыздалат.
- `PgOutputVersion`: `V1`ден `V4`кө чейин; `StreamAbort` v2/v3тө `xid` жана `subxid` гана бар, v4тө `abort_lsn` жана `abort_time` кошулат; коддоо жана декоддоо версияга ылайык жайгашууну так тандайт.
- `TupleData`、`TupleValue`、`OldTuple`：`'n'`、`'u'`、`'t'`、`'b'` — төрт баан мааниси нөлдүк көчүрүү аркылуу кадр байттарын колдонот.
- `PgLsn`：`X/YYYYYYYY` он алтылык түрдө көрсөтүү жана талдоо; `PG_EPOCH_UNIX_MICRO`、`PG_EPOCH_UNIX_DAY` 2000-01-01 доорунан жылышты берет.

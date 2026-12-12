# anydb_pg_proto

Чысты Rust-кадавальнік/дэкадэр пратаколу PostgreSQL v3: паведамленні перадняга і задняга бакоў, двухбаковая ўзаемная аўтэнтыфікацыя SCRAM-SHA-256, інтэграцыя з тэкставым і двайковым фарматамі `anydb_base::Datum`, а таксама дэкадаванне і кадаванне `CopyBoth` і `pgoutput` v1–v4, неабходныя для лагічнага капіравання.

Не залежыць ад асінхроннага рунтайма і не трымае сокет. Паведамленні непасрэдна запазычваюць атрыманыя байты; пры кадаванні запіс ідзе ў рэалізаваны выклікальнікам `WireBuf`, а сеткавы слой можа адразу запісваць у пульныя блокі адпраўкі і на месцы запаўняць чатырохбайтавую даўжыню. Падзел на фрагменты і зліццё паведамленняў выконвае сеткавы слой; гэты crate правярае толькі колькасць байтаў у адным кадры і колькасць параметраў.

У пашыраных запытах OID параметраў `Parse`, значэнні параметраў `Bind` і коды фармату пры звычайных аб’ёмах захоўваюцца ўбудаванымі непасрэдна (8 параметраў, 2 коды фармату); для кожнага паведамлення асобная дынамічная памяць пад гэтыя спісы не выдзяляецца; толькі пры перавышэнні ўбудаванай ёмістасці адбываецца пераход да дынамічнай памяці.

На этапе запуску падтрымліваюцца версіі ад v3.0 да v3.2: даўжыня ключоў у `CancelRequest` і `BackendKeyData` разбіраецца паводле даўжыні ў пратаколе; v3.2 можа перадаваць ключ даўжынёй ад 4 да 256 байтаў. `PG19_PARAMETER_STATUS` задае стандартныя параметры, якія павінны быць вернуты пасля завяршэння запуску PG 19.

## Выкарыстанне

### Паведамленні і кадры

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Параметры запуску запазычваюць builder і павінны заставацца жывымі да завяршэння кадавання
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Запыт і Sync — два суседнія паведамленні; разборшчык паслядоўна вымае іх з аднаго і таго ж участка байтаў
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Пашыраныя цэлыя лікі выкарыстоўваюць фіксаваны OID і вялікаканцовы двайковы фармат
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

Поўны прыклад гл. у `examples/wire_round_trip.rs`.

Вынік дэкадавання запазычае ўваходныя байты, таму папярэдняе паведамленне трэба адкінуць да наступнага разбору.

### Аўтэнтыфікацыя

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // У рэальным разгортванні verifier паступае з pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Фіксаваны nonce палягчае аднаўленне; сервер можа выкарыстоўваць ServerExchange::random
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

Поўны прыклад гл. у `examples/scram_handshake.rs`.

## Інтэрфейсы

### Запуск і перадні бок

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` у `CancelRequest` — запазычаны зрэз, даўжыня абмежаваная ад 4 да 256 байтаў. Параметры запуску прадастаўляюць метады доступу да `user`, `database`, `options`, `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: нумары версій пратаколу; `SslRequest { direct }` пазначае непасрэднае TLS-злучэнне, у якім першы байт — ужо TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметры ўзгаднення пры запуску PG 19.
- `StartupParamBuilder`: збірае пары параметраў `name\0value`; `StartupParam` ітэруе, запазычваючы яго байты.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: вызначае, ці разбіраць агульны маркер `p` як пароль у адкрытым выглядзе/MD5 або як адказ SASL.

### Задні бок

- `BeMessage`: усе `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: поўныя палі `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: пяцібайтавы SQLSTATE, частыя ўмовы прадстаўлены звязанымі канстантамі; уключае пераўзыходжанне часу чакання транзакцыі `25P04`, пераўзыходжанне часу бяздзейнасці транзакцыі `25P03`, недаступнасць блакіроўкі `55P03`, пераўзыходжанне часу бяздзейнасці сесіі `57P05`, няўдалую транзакцыю `25P02`, дэдлок `40P01` і забароненую аперацыю ў актыўнай транзакцыі `25001`.
- `FieldDescription`: імя слупка, OID табліцы, нумар атрыбуту, OID тыпу, шырыня, мадыфікатар тыпу і фармат; `new_array` стварае аднамерны слупок-масіў і вяртае `None`, калі тып элементаў не мае OID масіву.

### Кадаванне і абмежаванні

- `WireBuf`: інтэрфейс мэты кадавання; `Vec<u8>` — рэалізацыя па змаўчанні; сеткавы слой можа рэалізаваць яго для пульных блокаў адпраўкі, каб запісваць паведамленні непасрэдна ў блок адпраўкі.
- `MAX_FRAME_LEN`: максімальны памер аднаго кадра па змаўчанні — 64 MiB; калі заяўленая даўжыня перавышае гэты ліміт, яна адхіляецца.
- `MAX_UNAUTH_FRAME_LEN`: максімальны памер аднаго кадра да завяршэння аўтэнтыфікацыі — 16 KiB, каб неаўтэнтыфікаваныя злучэнні не раздувалі буфер.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: максімальная колькасць параметраў, слупкоў выніку і элементаў масіву.
- `MAX_SASL_METHOD`: максімальная колькасць механізмаў SASL, абвешчаных у адным запыце на аўтэнтыфікацыю.
- `MAX_STARTUP_PACKET_LEN`: максімальны памер пакета запуску, адпавядае 10000 байтам у PostgreSQL.

### Тыпы, OID і Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: адзінае адлюстраванне скалярных і масіўных OID, у якім непасрэдна выкарыстоўваюцца `anydb_pg_err::OidMap` і `SqlType`, без падтрымкі дублюючайся табліцы масіўных OID; `typlen` перакрывае тыпы з фіксаванай даўжынёй, `cstring` мае значэнне `-2`, а `vector` — зменную даўжыню.
- `DynamicOidMap`: вучыцца дынамічным OID публікатара на аснове `Type ('Y')` у струмені капіравання і выконвае двухбаковы пошук па OID або назве тыпу для `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` і `vector`.
- `encode_datum_text`, `encode_datum_binary`: цэлыя лікі запісваюцца ў выхадны буфер з дапамогай `itoa`, а звышдзельныя — з дапамогай `zmij`.
- `encode_datum_typed`: у залежнасці ад тыпу слупка адрознівае тэкставыя прыстаўкі для `inet` і `cidr`, а таксама бінарны флаг `is_cidr`; да тэксту `timestamptz` дадаецца зрух `+00`.
- `DecodeBuf`: тэкставае і бінарнае дэкадзіраванне; тэкст і байтавыя радкі запычальваюць уваходныя даныя, `numeric`, экранаваны `bytea`, `vector` і бінарны `varbit` запычальваюць унутраны буфер.
- Пакрывае `bool`, усе цэлічныя шырыні, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` і `numeric`.
- `pg_lsn` дэкадуецца ў `Uint8`, тэкставае дэкадзіраванне `varbit` дае `Text`; абодва не маюць асобнага варыянту ў `Datum`.
- `infinity` для `timestamp` і шматмерныя масівы выходзяць за межы прадстаўлення ў `Datum`, вяртаецца памылка `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: тэкставыя і бінарныя фарматы аднамерных масіваў, паэлементнае кадзіраванне па абвешчаным тыпе.
- `encode_record_binary`, `decode_record_binary`: бінарны паслядоўнасць палёў ананімнага кампазітнага `record` (OID 2249); дадзеныя палёў захоўваюцца без змен па іх уласным тыпе, дапушчальна ўкладанне масіваў `text[]` і інш.
- `encode_record_array_binary`, `decode_record_array_binary`: бінарны воблачэнне масіваў `_record` (OID 2287); загалоўак масіва і даўжыня кожнага элемента аднолькава парсуюцца структурамі фіксаванага памеру.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: структуры `zerocopy` фіксаванага памеру, выкарыстоўваюць старшынёвы `I32`/`U32`; прэфіксы масіваў і кампазітных запісаў больш не нарэзаюцца ўручную па байтавых зрухах.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: стандартныя пастаянныя OID для `record`, `_record` і `unknown`; параметр `unknown` у тэкставым і бінарным фарматах прывязваецца як тэкст.

### SCRAM і MD5

- `ServerSecret`: парсіроўка, генерацыя і вывад `SCRAM-SHA-256$<колькасць ітэрацый>:<соль>$<StoredKey>:<ServerKey>`.
- Кліент і сервер прымяняюць SASLprep (RFC 4013) да пароля перад PBKDF2; калі нармалізацыя немагчыма, выкарыстоўваюцца сырыя байты, што адпавядае PostgreSQL.
- `ServerExchange`: серверны трохкрокавы handshake; `client_first` вяртае `server-first-message`, `client_final` правервае доказы і вяртае `server-final-message`.
- `ClientExchange`: кліентскі handshake; `first`, `final_message`, `verify_server_final`.
- `md5_password`: генерацыя адказу ў старым фармаце PostgreSQL `md5(md5(password || user) || salt)`.

### Лагічнае капіраванне

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) і `HotStandbyFeedback` (`'h'`) у патоку `CopyBoth`; пры кадзіраванні без знешняй пазнакi `CopyData`, `parse` таксама прымае толькі пагрузку.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, а таксама стрымальныя транзакцыі v2, `BeginPrepare ('b')`/двухфазныя v3 і пашыраныя `StreamAbort` v4; `Prepare` і `StreamPrepare` маюць аднолькавую структуру, абодва пачынаюцца з `flag`. Пачынаючы з v2 стрымальныя транзакцыі размешчваюць `xid` неасрэдна за байтам пазнакi `Message`/`Type`/`Relation`, і прадастаўляецца `parse_in_stream`.
- `PgOutputVersion`: `V1` па `V4`; `StreamAbort` у v2/v3 змяшчае толькі `xid` і `subxid`, у v4 дадаюцца `abort_lsn` і `abort_time`; кадзіраванне і дэкадзіраванне строга выбіраюць структуру па версіі.
- `TupleData`、`TupleValue`、`OldTuple`: чатыры віды значэнняў калонак — `'n'`、`'u'`、`'t'`、`'b'` — запазычваюць байты кадраў без капіравання.
- `PgLsn`: шаснаццацарычнае адлюстраванне і разбор `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` і `PG_EPOCH_UNIX_DAY` задаюць зрух эпохі 2000-01-01.

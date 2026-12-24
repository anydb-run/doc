# anydb_pg_proto

Кадыравальнік/дэкадыравальнік пратаколу лініі PostgreSQL v3 на чыстым Rust: падтрымлівае паведамленні кліента і сервера, двухбаковыя пагадненні SCRAM-SHA-256, тэкставыя і бінарныя фарматы для ўзаемадзеяння з `anydb_base::Datum`, а таксама кадыравальнікі/дэкадыравальнікі `CopyBoth` і `pgoutput` v1–v4 для лагічнага капіравання.

Не мае залежнасцей ад асінхроннага часу выканання і не валодае сокетам. Паведамленні непасрэдна запазычаюць атрыманыя байты; пры кадыраванні вынік запісваецца ў `WireBuf`, рэалізаваны выклікальнікам, які сеткавы слой можа адразу запісаць у пульны буфер адпраўкі і на месцы запаўніць чатырохбайтавае поле даўжыні. Фреймаванне і аб'яднанне выконвае сеткавы слой; гэты crate толькі правярае колькасць байтаў і параметраў у кожным фрейме.

Для пашыраных запытаў OID параметраў у `Parse`, значэнні параметраў і коды фармату ў `Bind` захоўваюцца інлайн пры звычайных аб'ёмах (8 параметраў, 2 коды фармату); для гэтых спісаў не выконваецца размеркаванне на кучы пры кожным паведамленні. Размеркаванне на кучы адбываецца толькі пры перавышэнні ўбудаванай ёмістасці.

На этапе запуску падтрымліваюцца версіі з v3.0 па v3.2: даўжыня ключа ў `CancelRequest` і `BackendKeyData` вызначаецца з даўжыні, атрыманай з лініі; у v3.2 ключ можа мець ад 4 да 256 байтаў. `PG19_PARAMETER_STATUS` пералічвае стандартныя параметры, якія сервер павінен паведаміць пасля завяршэння запуску PG 19.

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
  // Параметры запуску запазычаюцца ў builder; яны павінны заставацца жывымі да завяршэння кадыравання
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query і Sync — два суседнія паведамленні; аналізатар паслядоўна вычэрпвае іх з аднаго і таго ж зрэзу байтаў
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Пашыраныя цэлыя лікі выкарыстоўваюць фіксаваны OID і бінарны фармат з вялікім байтам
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

Вынікі дэкадыравання запазычаюць уваходныя байты, таму папярэдняе паведамленне трэба выкінуць да наступнага аналізу.

### Аўтэнтыфікацыя

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // У вытворчым асяроддзі праверач бярэцца з pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Фіксаваны nonce забяспечвае ўзнаўляльнасць; сервер можа пераключыцца на ServerExchange::random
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

## API

### Запуск і кліентская частка

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` у `CancelRequest` з'яўляецца зрэзам, што запазычаецца, а яго даўжыня абмежавана ад 4 да 256 байтаў. Параметры запуску даюць доступ да `user`, `database`, `options` і `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: нумары версій пратаколу; `SslRequest { direct }` пазначае непасрэднае TLS-злучэнне, першым байтам якога з'яўляецца TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметры перамоўнага запуску PG 19.
- `StartupParamBuilder`: збірае пары параметраў `name\0value`; `StartupParam` запазычае іх ітэратар байтаў.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: вызначае, ці будзе агульны маркер `p` інтэрпрэтаваны як пароль у адкрытым выглядзе/MD5, ці як адказ SASL.

### Сэрверная частка

- `BeMessage`: уключае ўсе `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: поўныя палі `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: пяцібайтавы SQLSTATE; распаўсюджаныя ўмовы прадстаўлены ў выглядзе звязаных канстант, у тым ліку час чакання транзакцыі `25P04`, час чакання бяздзейнай транзакцыі `25P03`, недаступнасць блакіроўкі `55P03`, час чакання бяздзейнай сесіі `57P05`, збой транзакцыі `25P02`, дэдлок `40P01`, а таксама дзеянні, забароненыя ў актыўнай транзакцыі `25001`.
- `FieldDescription`: назва слупка, OID табліцы, нумар атрыбуту, OID тыпу, шырыня, мадыфікатар тыпу і фармат; `new_array` стварае аднамерны слупок масіву і вяртае `None`, калі для тыпу элементаў няма OID масіву.

### Кодзіраванне і абмежаванні

- `WireBuf`: інтэрфейс для кадыравання; `Vec<u8>` з'яўляецца рэалізацыяй па змаўчанні; сеткавы слой можа рэалізаваць гэты інтэрфейс для пульнага буфера адпраўкі, запісваючы паведамленні непасрэдна ў буфер.
- `MAX_FRAME_LEN`: стандартны верхні ліміт для кожнага фрейма — 64 MiB; паведамленні з даўжынёй, якая перавышае гэты ліміт, адхіляюцца.
- `MAX_UNAUTH_FRAME_LEN`: верхні ліміт для кожнага фрейма да завяршэння аўтэнтыфікацыі — 16 KiB; прадухіляе празмернае выкарыстанне пульных буфераў неаўтэнтыфікаванымі злучэннямі.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: верхнія ліміты колькасці параметраў, слупкоў выніку і элементаў масіву.
- `MAX_SASL_METHOD`: верхні ліміт колькасці механізмаў SASL, заяўленых у адным запыце аўтэнтыфікацыі.
- `MAX_STARTUP_PACKET_LEN`: максімальны памер пакета запуску, які адпавядае 10000 байтам у PostgreSQL.

### OID тыпаў і Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: адзінае адлюстраванне паміж OID скаляраў і масіваў, якое непасрэдна выкарыстоўвае `anydb_pg_err::OidMap` і `SqlType` без неабходнасці падтрымліваць дублюючыя табліцы OID масіваў; `typlen` пераадрасоўвае тыпы з фіксаванай даўжынёй, `cstring` мае значэнне `-2`, а `vector` — зменную даўжыню.
- `DynamicOidMap`: на аснове `Type ('Y')` у рэплікацыйным патоку вучыць дынамічныя OID ад публікатара; падтрымлівае `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` і `vector` для двухбаковага пошуку па OID або назве тыпу.
- `encode_datum_text`, `encode_datum_binary`: цэлыя лікі праз `itoa`, дакладныя лікі праз `zmij` запісваюцца непасрэдна ў буфер выхадных дадзеных.
- `encode_datum_typed`: на аснове тыпу слупка адрознівае тэкставыя прэфіксы `inet` і `cidr` а таксама бінарны флажок `is_cidr`; для тэксту `timestamptz` дадавае сыхіленне `+00`.
- `DecodeBuf`: тэкставое і бінарнае дэкадаванне; тэкст і баітавыя радкі запэджваюцца з уваходу, а `numeric`, экранираваны `bytea`, `vector` і бінарны `varbit` запэджваюцца з унутранага буфера.
- Пакрывае `bool`, усе шырыні цэлых лікаў, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` і `numeric`.
- `pg_lsn` дэкудуецца ў `Uint8`, тэкст `varbit` дэкудуецца ў `Text`; абодва не маюць уласных варыянтаў у `Datum`.
- `infinity` для `timestamp` і шматмерныя масівы перавышаюць дыяпазон прадстаўлення `Datum`; будзе вярнуцца памылка `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: тэкставыя і бінарныя фарматы аднамеснага масіва, кожны элемент кадзіруецца паводле яго абвясчанага тыпу.
- `encode_record_binary`, `decode_record_binary`: бінарная паслядоўнасць паляў для ананімнага кампазітнага тыпу `record` (OID 2249); нагрузка кожнага поля захаваецца ў сваім тыпе, масівы на ўзор `text[]` могуць быць укладзеныя.
- `encode_record_array_binary`, `decode_record_array_binary`: бінарныя туды-сюды для масіва `_record` (OID 2287); галоўка масіва і даўжыня кожнага элемента парсюцца праз аб'яднаныя фіксаванага памера структуры.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-структуры фіксаванага памера з большым канцавым парадкам `I32`/`U32`; прэфіксы масіваў і кампазітных рэкардаў больш не насякаюцца ручна праз баітавыя зрухі.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: стандартныя канстанты OID для `record`, `_record` і `unknown`; параметр `unknown` у тэкставым і бінарным фарматах прывязваецца да тэксту.

### SCRAM і MD5

- `ServerSecret`: разбір, генерацыя і выхад `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Кліент і сервер прымяняюць нармалізацыю SASLprep (RFC 4013) да пароля перад выкананнем PBKDF2; калі нармалізацыя немагчыма, ужываецца зварот да сырых баітаў, у адпаведнасці з паводзінамі PostgreSQL.
- `ServerExchange`: трохкрокавае рукацisanне сервера; `client_first` вяртае `server-first-message`, `client_final` правервае даказальнік і вяртае `server-final-message`.
- `ClientExchange`: ўвязка на бокзе кліента; `first`, `final_message`, `verify_server_final`.
- `md5_password`: генерацыя адказу ў старым фармаце PostgreSQL `md5(md5(password || user) || salt)`.

### Логічная рэплікацыя

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) і `HotStandbyFeedback` (`'h'`) на патоку `CopyBoth`; пры кадзіраванні знешняя пазнка `CopyData` апускаецца, `parse` таксама прымае гэтую нагрузку.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, а таксама патаковыя транзакцыі v2, двухфазавае пацвярджэнне v3 `BeginPrepare ('b')` і пашыраны v4 `StreamAbort`; `Prepare` і `StreamPrepare` дзяляюць аднолькавую ўкладку, абедзве пачынаюцца з `flag`. Пачынаючы з v2, патаковыя транзакцыі размяшчаюць `xid` непасрэдна пасля баітаў-пазнак `Message`/`Type`/`Relation`, і прадастаўляецца `parse_in_stream`.
- `PgOutputVersion`: ад `V1` да `V4`; `StreamAbort` у v2/v3 несie толькі `xid` і `subxid`, у v4 дададзены `abort_lsn` і `abort_time`; кадзіраванне і дэкадаванне строга выбіраюць ўкладку паводле версіі.
- `TupleData`, `TupleValue`, `OldTuple`: нуль-капіяванае запэджванне баітаў рамаў для чатырох тыпаў значэнняў слупкоў `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: шаснаццатковае прадстаўленне і разбір у фармаце `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` і `PG_EPOCH_UNIX_DAY` забяспечваюць сыхіленні адносна эпохі 2000-01-01.

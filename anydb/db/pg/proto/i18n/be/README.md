# anydb_pg_proto

Чысты Rust-кадак для сеткавага пратаколу PostgreSQL v3: паведамленні кліента і сервера, двухбаковы абмен SCRAM-SHA-256, тэкставыя і бінарныя фарматы, сумяшчальныя з `anydb_base::Datum`, а таксама кадакі `CopyBoth` і `pgoutput` v1–v4 для лагічнай рэплікацыі.

Без залежнасці ад асінхроннага рантайму і без уласнасці сокету. Паведамленні непасрэдна запазычваюць атрыманыя байты; кадзіраванне піша ў рэалізаваны выклікачом `WireBuf`, які сеткавы слой можа напісаць непасрэдна ў пулаваныя буферы адпраўкі і на месцы запаўніць чатырохбайтавую даўжыню. Рамкаванне і аб'яднанне абыходзяцца сеткавым слоём; гэтая crate толькі праверляе колькасць байтаў на раміцу і колькасць параметраў.

Для расшэрэных пытанняў OIDs параметраў `Parse`, значэнні параметраў `Bind` і коды фарматаў захоўваюцца інлайн да звычайных памераў (8 параметраў, 2 коды фарматаў); на кожнае паведамленне не адызначаецца дынамічная памяць для гэтых спісаў. Дынамічнае адызначэнне памяці ўключаецца толькі пры перавышэнні інлайн-емкасці.

Фаза запуску падтрымлівае v3.0 – v3.2: даўжыня ключа для `CancelRequest` і `BackendKeyData` разборваецца з даўжыні на лініі, і v3.2 можа пераносіць ключы даўжынёй ад 4 да 256 байтоў. `PG19_PARAMETER_STATUS` пералічвае стандартныя параметры, якія сервер павінен паведаміць пасля завяршэння запуску PG 19.

## Выкарыстанне

### Паведамленні і раміцы

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Параметры запуску запазычваюцца з буйлера; яны павінны заставацца жывымі да завяршэння кадзіравання
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query і Sync — два суседнія паведамленні; разборнік выдзяляе іх паслядоўна з таго ж байтавага зрэзку
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Расшэрэнныя цэлыя лікі выкарыстоўваюць фіксаваны OID і бінарны фармат big-endian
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

Глядзіце `examples/wire_round_trip.rs` для поўнага прыкладу.

Дэкадаваныя вынікі запазічаюць уваходныя байты, таму папярэдняе паведамленне трэба скінуць перад наступным разборам.

### Аўтэнтыфікацыя

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // У прадукцыйнай навадзіны правернік бярэцца з pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Фіксаваны nonce забяспечвае паўтараемасьць; сэрвэры могуць пераключыцца на ServerExchange::random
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

Глядзіце `examples/scram_handshake.rs` для поўнага прыкладу.

## API

### Запуск і кліентская частка

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; у `CancelRequest` поле `secret` — запазічаны сеч з абмежаваннем даўжыні ад 4 да 256 байтаў. Параметры запуску даюць доступавыя сродкі `user`, `database`, `options` і `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: нумары версій пратаколу; `SslRequest { direct }` пазначае прамое TLS-злучэнне, дзе першы байт — TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметры перамоўнага запуску PG 19.
- `StartupParamBuilder`: канкатэнуе пары параметраў `name\0value`; `StartupParam` запазічае свой ітэратар байтаў.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: вызначае, ці агульны маркер `p` разбіраецца як звычайнае/MD5-сякрэтнае слова, ці адказ SASL.

### Сэрверная частка

- `BeMessage`: усе `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: поўны набор палёў `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: пяцібайтовая SQLSTATE; звычайныя ўмовы даступныя як ассоцыяваныя канстанты; уключае часавое абмежаванне транзакцыі `25P04`, часавое абмежаванне ідэльнай транзакцыі `25P03`, недаступнасць блакіроўкі `55P03`, часавое абмежаванне ідэльнай сесіі `57P05`, неўдалая транзакцыя `25P02`, мертвавая петля `40P01`, і забарона аперацыі ў актыўнай транзакцыі `25001`.
- `FieldDescription`: назва слупка, OID табліцы, нумар атрыбута, OID тыпу, шырыня, мадыфікатар тыпу і фармат; `new_array` стварае слупок аднамернага масіва, вяртае `None`, калі для тыпу элемента няма OID масіва.

### Кодзіраванне і абмежаванні

- `WireBuf`: інтэрфейс мэты кодзіравання; `Vec<u8>` — маўліўчая рэалізацыя; сеткавы пласт можа рэалізаваць яго для пулавых буфераў адсылкі, каб запісваць паведамленні безпасрэднна ў буфер.
- `MAX_FRAME_LEN`: маўліўчае абмежаванне на кадр 64 Мібайт; аб'яўленая даўжыня, якая перавышае гэтае абмежаванне, адхіляецца.
- `MAX_UNAUTH_FRAME_LEN`: абмежаванне на кадр 16 Кбайт да завяршэння аўтэнтыфікацыі, якое перашкаджае няаўтэнтыфікаваным злучэнням павялічваць выкарыстанне буфера.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: верхнія абмежаванні на колькасць параметраў, колькасць слупкоў выніку і колькасць элементаў масіва.
- `MAX_SASL_METHOD`: верхняе абмежаванне на колькасць механізмаў SASL, якія абвяшчаюцца ў адным запыце на аўтэнтыфікацыю.
- `MAX_STARTUP_PACKET_LEN`: Максімальны памер пачатковага пакета, адпаведна 10000 байт у PostgreSQL.

### OID тыпаў і Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: адзінае мапаванне паміж скалярнымі і масіўнымі OID, безпосереднае пераўжыванне `anydb_pg_err::OidMap` і `SqlType` без падтрымання дубля масіўнай OID-табліцы; `typlen` пакрывае тыпы з фіксаванай даўжынёй, `cstring` — `-2`, `vector` — зменнай даўжыні.
- `DynamicOidMap`: вучыць дынамічныя OID ад публікатара на аснове `Type ('Y')` у патоку рэплікацыі; падтрымлівае двухбаковы пошук па OID або назве тыпу для `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` і `vector`.
- `encode_datum_text`, `encode_datum_binary`: цэлыя лікі запісваюцца праз `itoa`, а колькавостныя — праз `zmij` непасрэмна ў выхадны буфер.
- `encode_datum_typed`: адрознівае тэкставы прэфікс і двайковы сцяжок `is_cidr` паміж `inet` і `cidr` у залежнасці ад тыпу слупка; дадае зрух `+00` да тэксту `timestamptz`.
- `DecodeBuf`: дэкадзіраванне тэкставога і двайковага фарматаў; тэкставыя і байтавыя радкі запэўджваюцца з уводных даных, а `numeric`, экраваны `bytea`, `vector` і двайковы `varbit` запэўджваюцца з унутранага буфера.
- Ахоплівае `bool`, усе шырыні цэлых лікаў, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` і `numeric`.
- `pg_lsn` дэкадзіруецца ў `Uint8`, а тэкст `varbit` дэкадзіруецца ў `Text`; ні адзін з іх не мае ўласнай варыянты ў `Datum`.
- `infinity` для `timestamp` і шматмерныя масівы выходзяць за межы дыяпазону выразальнасці `Datum`; вяртаецца памылка `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: тэкставыя і двайковыя фарматы для аднамерных масіваў, кадзіраванне кожнага элемента згодна з яго абяўленым тыпам.
- `encode_record_binary`, `decode_record_binary`: двайковая паслядоўнасць паляў для анонімнага кампазітнага `record` (OID 2249); значэнні паляў захоўваюцца як ёсць згодна з іх адпаведнымі тыпамі, і масівы, напрыклад `text[]`, могуць быць усталеныя.
- `encode_record_array_binary`, `decode_record_array_binary`: двайковы поўны цыкл для масіваў `_record` (OID 2287); загалоўак масіва і даўжыня кожнага элемента разборваюцца аднародна праз структуру фіксаванага памеру.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: структуры `zerocopy` фіксаванага памеру з выкарыстаннем `I32`/`U32` у фармаце big-endian; прэфіксы масіваў і кампазітных рэкордаў больш не разразаюцца ўручную па байтавым зруху.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: стандартныя OID-канстанты для `record`, `_record` і `unknown`; параметры `unknown` прывязваюцца як тэкст у абодвух фарматах — тэкставым і двайковым.

### SCRAM і MD5

- `ServerSecret`: разбор, генерацыя і вывод `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- І кліент, і сервер даводзяць SASLprep (RFC 4013) да пароля перад PBKDF2; калі нармалізацыя немагчыма, выкарыстоўваюцца сырыя байты, што адпавядае паводзінам PostgreSQL.
- `ServerExchange`: трыступенчатая ўвязка на бокзе сервера; `client_first` вяртае `server-first-message`, `client_final` правервае доказы і вяртае `server-final-message`.
- `ClientExchange`: ўвязка на бокзе кліента; `first`, `final_message`, `verify_server_final`.
- `md5_password`: стварае застарэлы адказ PostgreSQL `md5(md5(password || user) || salt)`.

### Логічная рэплікацыя

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) і `HotStandbyFeedback` (`'h'`) на патоку `CopyBoth`; закадоўванне прапускае знешні маркер `CopyData`, і `parse` таксама прымае дадзеныя.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, а таксама стрымінгавыя транзакцыі v2, двухфазныя v3 `BeginPrepare ('b')` і пашыраны ў v4 `StreamAbort`; `Prepare` і `StreamPrepare` маюць аднолькавую структуру, абодва пачынаюцца з `flag`. Пачынаючы з v2, стрымінгавыя транзакцыі размяшчаюць `xid` непасрэдна пасля байта-маркера `Message`/`Type`/`Relation`, і прадастаўляецца `parse_in_stream`.
- `PgOutputVersion`: `V1` праз `V4`; `StreamAbort` несе толькі `xid` і `subxid` у v2/v3, у v4 дадаюцца `abort_lsn` і `abort_time`; закадоўванне і раскодаванне строга выбіраюць структуру паводле версіі.
- `TupleData`, `TupleValue`, `OldTuple`: выкарыстанне баётаў фрейма без кпіявання для чатырох тыпаў значэнняў слупкоў `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: шаццямірковае прадстаўленне і разбраўленне `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` і `PG_EPOCH_UNIX_DAY` задаюць зрушэнні ад эпохі 2000-01-01.

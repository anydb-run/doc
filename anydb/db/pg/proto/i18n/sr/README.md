# anydb_pg_proto

Чисто Rust-ска реализација кодека PostgreSQL v3 ужног протокола: подржава поруке клијента и сервера, двосмерно SCRAM-SHA-256 рукопоцевање, текстуалне и бинарне формате компатибилне са `anydb_base::Datum`, као и `CopyBoth` и `pgoutput` v1–v4 кодеке за логичку репликацију.

Не користи асинхрон извршилац; не држи власништво над сокетоm. Поруке директно позајмају примљене бајтове; кодирање се уписује у `WireBuf` кога реализује позивар, а мрежни слој може директно да упише у пулски буфер за слање и попуни четворобајтно поље дужине на лицу места. Фрамирање и спојавање обавља мрежни слој; овај crate проверава само број бајтова и број параметара по рамци.

За проширена питања, OID-и параметара у `Parse`, вредности параметара у `Bind` и кодови формата смештени су инлајн за уобичајене величине (8 параметара, 2 кода формата); ови спискови се не алокирају на хеапу по поруци. Хеп алокација се активира само када се претера инлајн капацитет.

Фаза покретања подржава од v3.0 до v3.2: дужине кључева у `CancelRequest` и `BackendKeyData` парсирају се из дужина у жици; v3.2 може да прими кључеве од 4 до 256 бајтова. `PG19_PARAMETER_STATUS` наводи стандардне параметре које сервер треба да пријави након завршетка покретања у PG 19.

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
  // Параметри покретања позајмљени су из builder-а; морају остати живи до завршетка кодирања
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query и Sync су две суседне поруке; декодер их секвенцијално издваја из истог сечања бајтова
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Проширени цео број користи фиксни OID и велики крај бинарног формата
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

Погледајте `examples/wire_round_trip.rs` за комплетан пример.

Резултати декодирања позајмљени су из улазних бајтова, па се претходна порука мора одбацити пре следећег декодирања.

### Аутентификација

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // У продукционом окружењу, верификатори потичу из pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Фиксни nonce обезбеђује репродуковалност; сервер може прећи на ServerExchange::random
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

Погледајте `examples/scram_handshake.rs` за комплетан пример.

## API

### Покрећење и предњи део

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; у `CancelRequest`, `secret` је позајмљено сечање, са ограничењем дужине од 4 до 256 бајтова. Параметри покретања излажу акцесоре за `user`, `database`, `options` и `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: бројеви верзије протокола; `SslRequest { direct }` означава директну TLS везу чији је први бајт TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметри прегорања покретања PG 19.
- `StartupParamBuilder`: спојава парове `name\0value`; `StartupParam` позајмљује свој бајтовит итератор.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: одређује да ли се заједничка ознака `p` парсира као отворена/MD5 лозинка или као SASL одговор.

### Задњи део

- `BeMessage`: садржи све `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: потпуна поља `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: петобајтни SQLSTATE; уобичајени услови су дати као асоцијане константе; укључује временско ограничење транзакције `25P04`, временско ограничење мирне транзакције `25P03`, недоступност закључавања `55P03`, временско ограничење мирне сесије `57P05`, прекид транзакције `25P02`, дедлок `40P01`, као и операцију забрањену у активној транзакцији `25001`.
- `FieldDescription`: назив колоне, OID табеле, број атрибута, OID типа, ширина, модификатор типа и формат; `new_array` ствара једнодимензионалну масивну колону и враћа `None` када елементни тип нема OID масива.

### Kodiranje i ograničenja

- `WireBuf`: интерфејс за циљ кодирања; `Vec<u8>` је подразумевана реализација; мрежни слој може реализовати овај интерфејс за пулски буфер за слање, уписујући поруке директно у буфер.
- `MAX_FRAME_LEN`: подразумевано горње ограничење по рамци 64 MiB; дужина која прелази ову границу биће одбијена.
- `MAX_UNAUTH_FRAME_LEN`: горње ограничење по рамци пре завршетка аутентификације 16 KiB, да спречи везе без аутентификације да увећају употребу буфера.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: горња ограничења за број параметара, број резултујућих колона и број елемената масива.
- `MAX_SASL_METHOD`: горње ограничење броја SASL механизама објављених у једном захтеву за аутентификацију.
- `MAX_STARTUP_PACKET_LEN`: максимална величина пакета покретања, усклађена са 10000 бајтова у PostgreSQL-у.

### OID-ovi tipova i Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: унифицирано мапирање између OID-ова скалара и масива, директно користи `anydb_pg_err::OidMap` и `SqlType`, без одржавања дуплиране табеле OID-ова масива; `typlen` покрива типове фиксне дужине, `cstring` је `-2`, `vector` је променљиве дужине.
- `DynamicOidMap`: учит динамичке OID-ове од објављивача на основу `Type ('Y')` у репликацијском току; подржава двосмерно претраживање по OID или називу типа за `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` и `vector`.
- `encode_datum_text`, `encode_datum_binary`: цели бројеви се директно уписују у излазни буфер преко `itoa`, децимални преко `zmij`.
- `encode_datum_typed`: разликује текстуални префикс и бинарну `is_cidr` заставицу за `inet` и `cidr` на основу типа колоне; додаје `+00` померај за `timestamptz` текст.
- `DecodeBuf`: текстуално и бинарно декодирање; текст и бајт низови се позајмују од улаза, док се `numeric`, ескапиран `bytea`, `vector` и бинарни `varbit` позајмују од унутрашњег буфера.
- Обухвата `bool`, све ширине целих бројева, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` и `numeric`.
- `pg_lsn` се декодује у `Uint8`, `varbit` текст се декодује у `Text`; оба немају сопствену варијанту у `Datum`.
- `infinity` за `timestamp` и мултидимензионални масиви су ван изразивог опсега `Datum`; вратиће се `Unsupported` грешка.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: текстуални и бинарни формат за једнодимензионалне масиве, кодирање сваког елемента према његовом декларисаном типу.
- `encode_record_binary`, `decode_record_binary`: бинарни низ поља за анонимни композитни тип `record` (OID 2249); оптерет сваког поља се чува у оригиналном изгледу према његовом типу, масиви као `text[]` могу бити угнежђени.
- `encode_record_array_binary`, `decode_record_array_binary`: бинарни повратни ток за `_record` масив (OID 2287); заглавље масива и дужина сваког елемента се анализирају уједначено кроз структуру фиксне величине.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: фиксне `zerocopy` структуре које користе велики крај `I32`/`U32`; префикси масива и композитних записа више се не секу ручно кроз бајтске помераје.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: стандардне OID константе за `record`, `_record` и `unknown`; параметри `unknown` се везују као текст у текстуалном и бинарном формату.

### SCRAM i MD5

- `ServerSecret`: анализира, генерише и исписује `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Клијент и сервер оба применују SASLprep (RFC 4013) нормализацију на лозинку пре извршења PBKDF2; ако нормализација није могућа, враћа се на сирове бајтове, у складу са понашањем PostgreSQL-а.
- `ServerExchange`: рукање од три корака на серверској страни; `client_first` враћа `server-first-message`, `client_final` потврђује доказ и враћа `server-final-message`.
- Rukoprez na klijentu; `first`, `final_message`, `verify_server_final`.
- `md5_password`: генерише одговор старе верзије PostgreSQL-а `md5(md5(password || user) || salt)`.

### Logička replikacija

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) и `HotStandbyFeedback` (`'h'`) на `CopyBoth` току; спољашњи `CopyData` маркер се изоставља при кодирању, `parse` такође прихвата тај оптерет.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, као и v2 стриминг трансакције, v3 `BeginPrepare ('b')`/двофазно завршавање и v4 проширено `StreamAbort`; `Prepare` и `StreamPrepare` деле исти распоред, оба почињу са `flag`. Од v2, стриминг трансакције постављају `xid` непосредно након `Message`/`Type`/`Relation` маркерских бајтова и пружају `parse_in_stream`.
- `PgOutputVersion`: `V1` до `V4`; `StreamAbort` у v2/v3 носи само `xid` и `subxid`, v4 додаје `abort_lsn` и `abort_time`; кодирање и декодирање строго бирају распоред према верзији.
- `TupleData`, `TupleValue`, `OldTuple`: позајмица без копирања бајтова оквира за четири типа вредности колоне `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: хексадецимални приказ и анализа `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` и `PG_EPOCH_UNIX_DAY` пружају помераје у односу на епоху 2000-01-01.

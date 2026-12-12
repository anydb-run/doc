# anydb_pg_proto

Чисти Rust енкодер/декодер за PostgreSQL v3 жични протокол: поруке предњег и задњег дела, двосмерни SCRAM-SHA-256 рукохват, текстуални и бинарни формати повезани са `anydb_base::Datum`, као и енкодер/декодер `CopyBoth` и `pgoutput` v1–v4 неопходни за логичку репликацију.

Не зависи од асинхроног рунтајма и не држи сокет. Поруке директно позајмљују примљене бајтове; кодирање се уписује у `WireBuf` који реализује позивалац, а мрежни слој може директно да пише у пул блокова за слање и на лицу места поново упише дужину од четири бајта. Фрагментацију и спајање пакета обрађује мрежни слој; овај crate само проверава број бајтова у једном оквиру и број параметара.

OID-ови параметара у `Parse` проширеног упита, вредности и кодови формата у `Bind` директно се чувају инлајн у уобичајеним размерама (8 параметара, 2 кода формата); за сваку поруку се не алокира засебна меморија на хипу за ове листе. Прелази се на хип само када се пређе капацитет инлајн области.

Фаза покретања подржава верзије од v3.0 до v3.2: дужина кључа у `CancelRequest` и `BackendKeyData` анализа се на основу дужине на вези; v3.2 може да садржи кључ од 4 до 256 бајтова. `PG19_PARAMETER_STATUS` наводи стандардне параметре који се враћају након завршетка покретања PG 19.

## Коришћење

### Поруке и оквири

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Параметри покретања позајмљују се од builder-а и морају остати живи док се кодирање не заврши
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Упит и Sync су две суседне поруке; анализатор их узастопно извлачи из истог дела бајтова
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Проширени цели бројеви користе фиксни OID и big-endian бинарни формат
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

Пун пример је у `examples/wire_round_trip.rs`.

Резултат декодирања позајмљује улазне бајтове, па претходну поруку треба одбацити пре следеће анализе.

### Аутентификација

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // У стварном окружењу verifier потиче из pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Фиксни nonce олакшава репродукованост; сервер може да користи ServerExchange::random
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

Пун пример је у `examples/scram_handshake.rs`.

## Интерфејси

### Покретање и предњи део

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` у `CancelRequest` је позајмљени срез, са дужином ограниченом на 4 до 256 бајтова. Параметри покретања пружају приступаче за `user`, `database`, `options` и `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: бројеви верзија протокола; `SslRequest { direct }` означава директну TLS везу чији је први бајт одмах TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: параметри за покретање и преговарање у PG 19.
- `StartupParamBuilder`: спаја парове параметара у облику `name\0value`; `StartupParam` позајмљује његове бајтове за итерацију.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: бира да ли се заједнички ознака `p` анализира као обична/MD5 лозинка или као SASL одговор.

### Задњи део

- `BeMessage`: сви `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: у потпуности поља `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: петобајтни SQLSTATE; уобичајени услови наведени су преко повезаних константи; укључују истек времена трансакције `25P04`, истек времена неактивне трансакције `25P03`, недоступност закључавања `55P03`, истек времена неактивне сесије `57P05`, неуспешну трансакцију `25P02`, мртву петљу `40P01` и забрану операције унутар активне трансакције `25001`.
- `FieldDescription`: име колоне, OID табеле, број атрибута, OID типа, ширина, модификатор типа и формат; `new_array` генерише колону са једнодимензионалним низом и враћа `None` када тип елемената нема OID низа.

### Кодирање и ограничења

- `WireBuf`: интерфејс за одредиште кодирања; `Vec<u8>` је подразумевана имплементација; мрежни слој
- `MAX_FRAME_LEN`：Подразумевани лимит за један оквир износи 64 MiB; декларисана дужина већа од лимита се одбија.
- `MAX_UNAUTH_FRAME_LEN`：Лимит за један оквир пре завршетка аутентификације износи 16 KiB, како би се спречиło увећање бафера код неаутентификованих веза.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: Лимити за број параметара, колона резултата и елемената низа.
- `MAX_SASL_METHOD`: Лимит за број SASL механизама који се пријављују у једном захтеву за аутентификацију.
- `MAX_STARTUP_PACKET_LEN`: максимална дужина пакета за покретање, у складу са 10000 бајтова PostgreSQL-а.

### OID-ови типова и Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: уједињено мапирање скаларних и низовских OID-ова; директно поново користи `anydb_pg_err::OidMap` и `SqlType`, без одржавања дуплиране табеле низовских OID-ова; `typlen` преписује типове фиксне дужине, `cstring` је `-2`, а `vector` је променљиве дужине.
- `DynamicOidMap`: на основу `Type ('Y')` у току репликације дознаје динамичке OID-ове издавача и омогућава двосмерно упитивање `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` и `vector` преко OID-а или имена типа.
- `encode_datum_text`, `encode_datum_binary`: цели бројеви се помоћу `itoa`, а бројеви са плавом кроз `zmij` директно уписују у излазни бафер.
- `encode_datum_typed`: на основу типа колоне разликује текстуалне префиксе за `inet` и `cidr` и бинарни заставични параметар `is_cidr`; текстуалном запису `timestamptz` додаје се помак `+00`.
- `DecodeBuf`: декодирање текста и бинарних података; текст и низови бајтова користе улаз, док `numeric`, екранирани `bytea`, `vector` и бинарни `varbit` користе унутрашњи бафер.
- Обухвата `bool`, све ширине целих бројева, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` и `numeric`.
- `pg_lsn` се декодира у `Uint8`, а текстуални `varbit` у `Text`; ниједан од њих нема засебну варијанту у `Datum`.
- `timestamp`-ov `infinity` i višedimenzionalni nizovi nisu u opsegu izraza `Datum`, vraća se greška `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: tekstualni i binarni formati jednodimenzionalnih nizova, element po element kodirano prema proglašenoj vrsti.
- `encode_record_binary`, `decode_record_binary`: binarni niz polja anonimnog složnog `record` (OID 2249), opterećenja polja ostaju nepromenjena po svojoj vrsti, moguće je ugrađivati nizove kao `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: binarni prolaz kroz niz `_record` (OID 2287), zaglavlje niza i dužina svakog elementa analiziraju se jedinstveno fiksne strukture.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` strukture fiksne dužine, koriste big-endian `I32`/`U32`; prefiksi nizova i složnih zapisa više se ne seku ručno po bajtovskim pomeraji.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standardne OID konstante za `record`, `_record` i `unknown`; parametar `unknown` se i u tekstualnom i u binarnom formatu vezuje kao tekst.

### SCRAM i MD5

- `ServerSecret`: analiza, generisanje i izlaz `SCRAM-SHA-256$<broj_iteracija>:<so>$<StoredKey>:<ServerKey>`.
- Klijent i server primenjuju SASLprep (RFC 4013) na lozinku pre PBKDF2-a; u slučaju da normalizacija nije moguća, vraćaju se izvirni bajtovi, u skladu sa PostgreSQL-om.
- `ServerExchange`: trokoraki handshake sa servera; `client_first` vraća `server-first-message`, `client_final` proverava dokaz i vraća `server-final-message`.
- `ClientExchange`: handshake sa klijenta; `first`, `final_message`, `verify_server_final`.
- `md5_password`: generiše stariji odgovor PostgreSQL-a `md5(md5(password || user) || salt)`.

### Logička replikacija

- `ReplMsg`: na toku `CopyBoth` obuhvata `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) i `HotStandbyFeedback` (`'h'`); pri kodiranju ne sadrži spoljnu oznaku `CopyData`, a `parse` takođe prima njegovo opterećenje.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, kao i v2 striming transakcije, v3 `BeginPrepare ('b')`/dvofazni i v4 prošireni `StreamAbort`; `Prepare` i `StreamPrepare` imaju isti raspored, oba počinju poljem `flag`. Od v2 striming transakcije odmah nakon bajtova oznaka `Message`/`Type`/`Relation` nose `xid`, a dostupan je i `parse_in_stream`.
- `PgOutputVersion`: od `V1` do `V4`; `StreamAbort` u v2/v3 sadrži samo `xid` i `subxid`, v4 dodaje `abort_lsn` i `abort_time`; kodiranje i dekodiranje strogo biraju raspored prema verziji.
- `TupleData`, `TupleValue`, `OldTuple`: `'n'`, `'u'`, `'t'`, `'b'` — четири типа вредности колона позајмљују бајтове оквира без копирања.
- `PgLsn`: хексадецимални приказ и парсирање `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` задају помак епохе 2000-01-01.

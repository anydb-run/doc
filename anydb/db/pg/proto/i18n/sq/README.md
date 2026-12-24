# anydb_pg_proto

Kodues-dekodues i protokollit të linjës PostgreSQL v3, i implementuar plotësisht në Rust: mbështet mesazhet e front-end dhe të back-end, dorëzimin e dyanshëm SCRAM-SHA-256, formatet tekstuale dhe binare që ndërveprojnë me `anydb_base::Datum`, si dhe kodues-dekoduesit `CopyBoth` dhe `pgoutput` v1–v4 për replikim logjik.

Pa varësi nga runtime asinkron dhe pa mbajtje të pronësisë së socket-it. Mesazhet i huazojnë drejtpërdrejt baitet e marra; gjatë kodimit, të dhënat shkruhen në `WireBuf`-in e implementuar nga thirrësi, i cili mund t'i shkruajë ato drejtpërdrejt në një tampon dërgimi të pool-uar dhe t'i plotësojë në vend fushën katërbajtëshe të gjatësisë. Kornizimi dhe bashkimi trajtohen nga shtresa e rrjetit; ky crate vetëm verifikon numrin e baitëve dhe të parametrave për çdo kornizë.

Për pyetjet e zgjeruara, OID-të e parametrave të `Parse`, vlerat e parametrave të `Bind` dhe kodet e formatit ruhen inline brenda madhësive të zakonshme (8 parametra, 2 kode formati); këto lista nuk alokohen në heap për çdo mesazh. Alokimi në heap aktivizohet vetëm kur tejkalohet kapaciteti inline.

Gjatë fazës së nisjes mbështeten v3.0 deri në v3.2: gjatësia e çelësit në `CancelRequest` dhe `BackendKeyData` përcaktohet nga gjatësia e transmetuar në linjë; v3.2 mund të mbajë çelësa nga 4 deri në 256 baitë. `PG19_PARAMETER_STATUS` rendit parametrat standardë që serveri duhet t'i raportojë pas përfundimit të nisjes së PG 19.

## Usage

### Messages and Frames

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parametrat e nisjes huazohen nga builder; duhet të mbeten të vlefshme derisa të përfundojë kodimi
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query dhe Sync janë dy mesazhe radhazi; parseri i nxjerr me radhë nga i njëjti segment baitësh
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Numrat e plotë të zgjeruar përdorin OID të fiksuar dhe format binar me renditje të madhe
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

Shihni `examples/wire_round_trip.rs` për një shembull të plotë.

Rezultatet e dekodimit huazojnë nga baitet e hyrjes, prandaj mesazhi i mëparshëm duhet të hidhet para dekodimit të radhës.

### Vërtetimi

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Në mjedisin prodhues, verifikuesi vjen nga pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Një nonce i fiksuar garanton riprodhueshmëri; serveri mund të kalojë te ServerExchange::random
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

Shihni `examples/scram_handshake.rs` për një shembull të plotë.

## API

### Nisja dhe Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` në `CancelRequest` është një segment i huazuar, me gjatësi nga 4 deri në 256 baitë. Parametrat e nisjes ofrojnë aksesuesit `user`, `database`, `options` dhe `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: numrat e versionit të protokollit; `SslRequest { direct }` shënon një lidhje të drejtpërdrejtë TLS, ku baiti i parë është TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametrat e negociimit të nisjes së PG 19.
- `StartupParamBuilder`: bashkon çiftet e parametrave `name\0value`; `StartupParam` huazon iteruesin e tyre të baitëve.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: përcakton nëse shenja e përbashkët `p` analizohet si fjalëkalim në tekst të thjeshtë/MD5 apo si përgjigje SASL.

### Back-End

- `BeMessage`: përfshin të gjitha `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: fushat e plota `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE me pesë baitë; kushtet e zakonshme ofrohen si konstante të lidhura; përfshijnë skadimin e transaksionit `25P04`, skadimin e transaksionit të papërdorur `25P03`, pamundësinë e përdorimit të kyçjes `55P03`, skadimin e seancës së papërdorur `57P05`, dështimin e transaksionit `25P02`, bllokimin e ndërsjellë `40P01` dhe veprimet e ndaluara gjatë një transaksioni aktiv `25001`.
- `FieldDescription`: emri i kolonës, OID-i i tabelës, numri i atributit, OID-i i tipit, gjatësia, modifikuesi i tipit dhe formati; `new_array` krijon një kolonë me vektor njëdimensional dhe kthen `None` kur tipi i elementit nuk ka OID për vektorin.

### Kodimi dhe Kufizimet

- `WireBuf`: ndërfaqja për destinacionin e kodimit; `Vec<u8>` është implementimi parazgjedhor; shtresa e rrjetit mund ta implementojë këtë ndërfaqe për një tampon dërgimi të pool-uar, duke shkruar mesazhet drejtpërdrejt në të.
- `MAX_FRAME_LEN`: kufiri parazgjedhor për çdo kornizë është 64 MiB; kornizat me gjatësi të deklaruar mbi këtë kufi refuzohen.
- `MAX_UNAUTH_FRAME_LEN`: kufiri për çdo kornizë përpara përfundimit të autentifikimit është 16 KiB, për të parandaluar zgjerimin e përdorimit të tamponit nga lidhjet e paautentikuara.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: kufijtë e sipërm për numrin e parametrave, numrin e kolonave të rezultateve dhe numrin e elementeve të vektorit.
- `MAX_SASL_METHOD`: kufiri i sipërm për numrin e mekanizmave SASL të deklaruar në një kërkesë të vetme autentifikimi.
- `MAX_STARTUP_PACKET_LEN`: madhësia maksimale e paketës së nisjes, në përputhje me 10000 baitët e PostgreSQL.

### OID-et e tipeve dhe Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: një hartim i unifikuar midis OID-ëve skalarë dhe atyre të vektorëve, duke ripërdorur drejtpërdrejt `anydb_pg_err::OidMap` dhe `SqlType` pa nevojë për të mirëmbajtur një tabelë të përsëritur të OID-ëve të vektorëve; `typlen` mbulon tipet me gjatësi të fiksuar, `cstring` është `-2`, ndërsa `vector` ka gjatësi të ndryshueshme.
- `DynamicOidMap`: Mëson OID-të dinamike nga botuesi duke u bazuar në `Type ('Y')` brenda rrjedhës së kopjimit; mbështet kërkimin dydrejtimësh sipas OID-it ose emrit të tipit për `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` dhe `vector`.
- `encode_datum_text`, `encode_datum_binary`: Numrat e plotë shkruhen drejtpërdrejt në tamponin e daljes me `itoa`, ndërsa numrat me presje lëvizëse me `zmij`.
- `encode_datum_typed`: Ndryshon sipas tipit të kolonës paraardhësen tekstuale të `inet` dhe `cidr`, si edhe shenjën binare `is_cidr`; i shton tekstit të `timestamptz` zhvendosjen `+00`.
- `DecodeBuf`: Dekodon tekst dhe binar; teksti dhe vargjet e byte-ve merren me huazim nga hyrja, ndërsa `numeric`, `bytea` e koduar, `vector` dhe `varbit` binare merren me huazim nga tamponi i brendshëm.
- Përmban `bool`, të gjitha gjerësitë e numrave të plotë, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` dhe `numeric`.
- `pg_lsn` dekodohet si `Uint8`, teksti i `varbit` dekodohet si `Text`; asnjëri nga të dyja nuk ka variant të posaçëm në `Datum`.
- Vlera `infinity` e `timestamp`, si dhe vargjet shumëdimensionale, i kalojnë kufijtë e shprehshmërisë së `Datum`-it; do të kthehet gabimi `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formatet tekstual dhe binar të vargeve njëdimensionale, të koduara një nga një sipas llojit të deklaruar të çdo elementi.
- `encode_record_binary`, `decode_record_binary`: sekuencën binare të fushave të tipit të përbërë anonim `record` (OID 2249); ngarkesa e çdo fushe ruhet e paprekur sipas llojit të saj, vargjet si `text[]` mund të jenë të vendosura brenda njëri-tjetrit.
- `encode_record_array_binary`, `decode_record_array_binary`: rrugëtimin binar të vargut `_record` (OID 2287); koka e vargut dhe gjatësia e çdo elementi analizohen të gjitha përmes strukturash me madhësi fikse në mënyrë të unifikuar.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: struktura me madhësi fikse `zerocopy` që përdorin `I32`/`U32` big-endian; parashkrimet e vargeve dhe regjistrave të përbërë nuk priten më manualisht me zhvendosje byte.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: konstantet standarde OID për `record`, `_record` dhe `unknown`; parametri `unknown` lidhet si tekst si në formatin tekstual, ashtu edhe në atë binar.

### SCRAM dhe MD5

- `ServerSecret`: analizohet, gjenerohet dhe del `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Si klienti, ashtu edhe serveri e aplikojnë normalizimin SASLprep (RFC 4013) te fjalëkalimi para ekzekutimit të PBKDF2; nëse normalizimi nuk është i mundur, përdoren byte-at origjinale, në përputhje me sjelljen e PostgreSQL.
- `ServerExchange`: dorëzimi tre-hapësh i serverit; `client_first` kthen `server-first-message`, `client_final` verifikon vërtetimin dhe kthen `server-final-message`.
- `ClientExchange`: dorëzimi në anën e klientit; `first`, `final_message`, `verify_server_final`.
- `md5_password`: gjeneron përgjigjen `md5(md5(password || user) || salt)` të PostgreSQL versioni i vjetër.

### Repikim Logjik

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) dhe `HotStandbyFeedback` (`'h'`) në rrjedhjen `CopyBoth`; gjatë kodimit shenja e jashtme `CopyData` anashkalohet, `parse` poashtu e pranon këtë ngarkesë.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, si dhe transaksionet e rrjedhura të v2, `BeginPrepare ('b')`/dorëzimi dyfazik të v3 dhe `StreamAbort` i zgjeruar në v4; `Prepare` dhe `StreamPrepare` ndajnë të njëjtin organizim dhe të dyja fillojnë me `flag`. Që nga v2, transaksionet e rrjedhura vendosin `xid` menjëherë pas byte-ve të shenjave `Message`/`Type`/`Relation` dhe ofrojnë `parse_in_stream`.
- `PgOutputVersion`: nga `V1` deri në `V4`; `StreamAbort` në v2/v3 mbart vetëm `xid` dhe `subxid`, v4 shton `abort_lsn` dhe `abort_time`; kodimi dhe dekodimi zgjedhin organizimin në përputhje të saktë me versionin.
- `TupleData`, `TupleValue`, `OldTuple`: huazojnë pa kopjim byte-at e kuadrove për katër llojet e vlerave të kolonave `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: shfaqja dhe analiza e formatit heksadecimal `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` dhe `PG_EPOCH_UNIX_DAY` ofrojnë zhvendosjet në raport me epokën 2000-01-01.

# anydb_pg_proto

Kodues-dekodues Rust i pastër për protokollin e vargut v3 të PostgreSQL-ut: mesazhe nga ana para- dhe prapavajtëse, dorëzim dypalësh SCRAM-SHA-256, formatet tekstuale dhe binare që lidhen me `anydb_base::Datum`, si dhe kodet `CopyBoth` dhe `pgoutput` v1–v4 të nevojshme për replikim logjik.

Nuk varet nga një runtime asinkron dhe nuk mban socket. Mesazhet i huazojnë drejtpërdrejt baitet e marra; kodimi shkruan te `WireBuf`-i i implementuar nga thirrësi, shtresa e rrjetit mund të shkruajë drejtpërdrejt në blloqet e dërgimit të pool-uara dhe të mbushë në vend gjatësinë katërbajtëshe. Fragmentimi dhe grumbullimi i paketave trajtohen nga shtresa e rrjetit; ky crate vetëm kontrollon numrin e baitëve të një kuadri dhe numrin e parametrave.

OID-et e parametrave të `Parse` për kërkesat e zgjeruara, vlerat e parametrave të `Bind` dhe kodet e formatit ruhen inline brenda shkallëve të zakonshme (8 parametra, 2 kode formati); asnjë mesazh nuk alokon veçmas memorie heap për këto lista; vetëm kur tejkalohet kapaciteti inline kalohet te heap-i.

Faza e nisjes mbështet nga v3.0 deri në v3.2: gjatësia e çelësave të `CancelRequest` dhe `BackendKeyData` analizohet sipas gjatësisë në varg; v3.2 mund të mbajë çelësa nga 4 deri në 256 baitë. `PG19_PARAMETER_STATUS` jep parametrat standard që duhet të kthehen pas përfundimit të nisjes së PG 19.

## Përdorimi

### Mesazhet dhe kuadrot

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parametrat e nisjes i huazojnë builder-in; duhet të mbeten në jetë derisa të përfundojë kodimi
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Kërkesa dhe Sync janë dy mesazhe fqinje; analizuesi i nxjerr njëri pas tjetrit nga i njëjti segment baitësh
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Numrat e plotë të zgjerimit përdorin OID të fiksuar dhe format binar me renditje të madhe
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

Për shembullin e plotë, shihni `examples/wire_round_trip.rs`.

Përfundimi i dekodimit i huazon baitet e hyrjes, prandaj mesazhi i mëparshëm duhet të hiqet para analizimit të radhës.

### Autentifikimi

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Në deploy-in real, verifier-i vjen nga pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Një nonce i fiksuar lehtëson riprodhimin; shërbyesi mund të përdorë ServerExchange::random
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

Për shembullin e plotë, shihni `examples/scram_handshake.rs`.

## Interfaçet

### Nisja dhe ana para-vajtëse

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` i `CancelRequest` është një slice i huazuar, me gjatësi të kufizuar nga 4 deri në 256 baitë. Parametrat e nisjes ofrojnë aksesuesit `user`, `database`, `options` dhe `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: numrat e versionit të protokollit; `SslRequest { direct }` shënon një lidhje TLS të drejtpërdrejtë, ku baiti i parë është TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametrat e negocimit të nisjes së PG 19.
- `StartupParamBuilder`: bashkon çiftet e parametrave `name\0value`; `StartupParam` i huazon iteruesit e bajteve.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: zgjedh nëse shenja e përbashkët `p` analizohet si fjalëkalim në tekst të thjeshtë/MD5 apo si përgjigje SASL.

### Ana prapavajtëse

- `BeMessage`: të gjitha `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: fushat e plota `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE me pesë baitë; kushtet e zakonshme ofrohen si konstante të asociohuara; përfshin skadimin e transaksionit `25P04`, skadimin e transaksionit të paktë `25P03`, pamundësinë e kyçjes `55P03`, skadimin e seancës së paktë `57P05`, transaksionin e dështuar `25P02`, bllokimin e vdekur `40P01` dhe veprimin e ndaluar brenda transaksionit aktiv `25001`.
- `FieldDescription`: emri i kolonës, OID-ja e tabelës, numri i atributit, OID-ja e tipit, gjerësia, modifikuesi i tipit dhe formati; `new_array` krijon një kolonë me vektor njëdimensional; kur tipi i elementit nuk ka OID vektori, kthen `None`.

### Kodimi dhe kufizimet

- `WireBuf`: ndërfaqja e synuar për kodimin; `Vec<u8>` është implementimi parazgjedhor; shtresa e rrjetit mund ta implementojë atë për blloqet e dërgimit të pool-uara, duke i shkruar kështu mesazhet drejtpërdrejt në blloqet e dërgimit.
- `MAX_FRAME_LEN`: kufiri parazgjedhor për një kuadër është 64 MiB; çdo gjatësi e deklaruar që e tejkalon kufirin refuzohet.
- `MAX_UNAUTH_FRAME_LEN`: kufiri për një kuadër para përfundimit të autentifikimit është 16 KiB, për të shmangur zgjerimin e buffer-it nga lidhjet e paautentikuara.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: kufijtë e numrit të parametrave, kolonave të rezultateve dhe elementeve të vektorit.
- `MAX_SASL_METHOD`: kufiri i numrit të mekanizmave SASL të deklaruar në një kërkesë autentifikimi.
- `MAX_STARTUP_PACKET_LEN`: kufiri maksimal i paketit të nisjes, i njëjtë me 10000 bajta të PostgreSQL.

### OID-të e llojeve dhe Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: hartimi i përbashkët i OID-ve skalarë dhe atyre të vektorëve, duke ripërdorur drejtpërdrejt `anydb_pg_err::OidMap` dhe `SqlType`, pa mbajtur një tabelë të përsëritur të OID-ve të vektorëve; `typlen` mbulon llojet me gjatësi fikse, `cstring` është `-2`, ndërsa `vector` ka gjatësi të ndryshueshme.
- `DynamicOidMap`: mëson OID-të dinamike të palës publikuese sipas `Type ('Y')` në rrjedhën e kopjes dhe kërkon në të dy drejtimet, sipas OID-it ose emrit të llojit, për `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` dhe `vector`.
- `encode_datum_text`, `encode_datum_binary`: numrat e plotë shkruhen drejtpërdrejt në tamponin e daljes me `itoa`, ndërsa numrat me presje lundruese me `zmij`.
- `encode_datum_typed`: sipas llojit të kolonës, dallon prefikset tekstuale të `inet` dhe `cidr`, si edhe shenjën `is_cidr` në formatin binar; tekstit të `timestamptz` i shtohet zhvendosja `+00`.
- `DecodeBuf`: dekodimi tekstual dhe binar; teksti dhe vargjet e bajteve i huazojnë të dhënat hyrëse, ndërsa `numeric`, `bytea`-ja e eskapuar, `vector` dhe `varbit`-i binar i huazojnë tamponin e brendshëm.
- Përfshin `bool`, të gjitha gjerësitë e numrave të plotë, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` dhe `numeric`.
- `pg_lsn` dekodohet si `Uint8`, ndërsa teksti i `varbit` dekodohet si `Text`; asnjëri nuk ka variant të veçantë në `Datum`.
- `infinity`-i i `timestamp` dhe vektorët me shumë dimensione nuk përfshihen në shprehjen e `Datum`; kthehet gabimi `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formatet tekstuale dhe binare të vektorëve njëdimensionalë, ku çdo element kodohet sipas llojit të deklaruar.
- `encode_record_binary`, `decode_record_binary`: sekuencën binare të fushave të `record`-it anonim të përbërë (OID 2249); ngarkesa e fushave ruhet e pandryshuar sipas llojit të tyre dhe mund të përmbajë vektorë si `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: procesi dydrejtimësh binar i vektorit `_record` (OID 2287); koka e vektorit dhe gjatësia e çdo elementi analizohen në mënyrë të përbashkët nga struktura me gjatësi fikse.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: struktura me gjatësi fikse `zerocopy` që përdorin `I32`/`U32` me renditje të madhe; prefikset e vektorëve dhe të regjistrave të përbërë nuk priten më me anë të zhvendosjeve manuale në bajte.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: konstantet standarde të OID-ve për `record`, `_record` dhe `unknown`; parametri `unknown` lidhet si tekst si në formatin tekstual, ashtu edhe në atë binar.

### SCRAM dhe MD5

- `ServerSecret`: analizon, gjeneron dhe nxjerr `SCRAM-SHA-256$<numri_i_iteracioneve>:<kripa>$<StoredKey>:<ServerKey>`.
- Përpara PBKDF2, klienti dhe serveri i aplikojnë fjalëkalimit SASLprep (RFC 4013); kur normalizimi nuk është i mundur, kthehen te bajtet origjinale, në përputhje me PostgreSQL.
- `ServerExchange`: përshëndetja tre-hapëshe e serverit; `client_first` kthen `server-first-message`, ndërsa `client_final` verifikon dëshminë dhe kthen `server-final-message`.
- `ClientExchange`: përshëndetja e klientit; `first`, `final_message`, `verify_server_final`.
- `md5_password`: gjeneron përgjigjen e vjetër të PostgreSQL `md5(md5(password || user) || salt)`.

### Kopjimi logjik

- `ReplMsg`: në rrjedhën `CopyBoth`, përmban `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) dhe `HotStandbyFeedback` (`'h'`); gjatë kodimit nuk përfshihet shenjja e jashtme `CopyData`, ndërsa `parse` pranon gjithashtu vetëm ngarkesën e saj.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, si edhe transaksionet rrjedhuese të v2, `BeginPrepare ('b')`/dy fazat e v3 dhe `StreamAbort`-i i zgjeruar i v4; `Prepare` dhe `StreamPrepare` kanë të njëjtën skemë, të dyja duke filluar me `flag`. Nga v2 e tutje, transaksionet rrjedhuese pasojnë menjëherë pas bajteve të shenjave `Message`/`Type`/`Relation` me `xid` dhe ofrojnë `parse_in_stream`.
- `PgOutputVersion`: nga `V1` deri në `V4`; në v2/v3, `StreamAbort` përmban vetëm `xid` dhe `subxid`, ndërsa v4 shton `abort_lsn` dhe `abort_time`; kodimi dhe dekodimi ndjekin me rigorozitet skemën e përzgjedhur sipas versionit.
- `TupleData`, `TupleValue`, `OldTuple`: katër llojet e vlerave të kolonave `'n'`, `'u'`, `'t'`, `'b'` i huazojnë bajtet e frameve pa kopjim.
- `PgLsn`: shfaqja dhe analizimi në format heksadecimor `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` dhe `PG_EPOCH_UNIX_DAY` japin zhvendosjen nga epoka 2000-01-01.

# anydb_pg_proto

Codec i Rust-it të pastër për protokolin e telit v3 të PostgreSQL-it: mesazhe front-end dhe back-end, dorëzim i dydrejtë SCRAM-SHA-256, format tekst dhe binar që bashkëveprojnë me `anydb_base::Datum`, si dhe kodecat `CopyBoth` dhe `pgoutput` v1–v4 për replikim logjik.

Pa varësi nga runtime asinkrone, pa posedim socket. Mesazhet i marrin direkt byte-et e pranuar; enkodimi shkruan në një `WireBuf` të implementuar nga thirrësi, te i cili shtresa e rrjetit mund të shkruajë direkt në bufferat e pishit të dërgimit dhe të mbushë gjatësinë katër-byte në vend. Kornizimi dhe bashkimi trajtohen nga shtresa e rrjetit; ky kret validon vetëm numrin e byte-ve për çdo frame dhe numrin e parametrave.

Për pyetjet e zgjeruara, OID-et e parametrave të `Parse`, vlerat e parametrave të `Bind` dhe kodet e formatit ruhen inline deri në madhësitë e zakonshme (8 parametra, 2 kode formati); nuk bëhet alokim në heap për çdo mesazh për këto lista. Alokimi në heap fillon vetëm kur tejkalojë kapaciteti inline.

Faza e nisjes mbështet nga v3.0 deri në v3.2: gjatësia e çelësit për `CancelRequest` dhe `BackendKeyData` përpunohet nga gjatësia në tel, dhe v3.2 mund të mbajë çelësë me 4 deri në 256 byte. `PG19_PARAMETER_STATUS` liston parametrat standardë që një server duhet të raportojë pas përfundimit të nisjes së PG 19.

## Përdorimi

### Mesazhet dhe Frame-t

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Parametrat e nisjes merren nga ndërtuesi; ata duhet të mbeten gjallë deri në përfundimin e kodimit
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query dhe Sync janë dy mesazhe fqinjë; analizuesi i ekstragon secilësisht nga e njëjta pjesë bajtesh
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Numrat e plotë të zgjeruar përdorin një OID të fiksuar dhe format binar me big-endian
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

Shiko `examples/wire_round_trip.rs` për një shembull të plotë.

Rezultatet e dekoduara huazohen nga të dhënat hyrëse, prandaj mesazhi i mëparshëm duhet të hiqet para analizës së ardhshme.

### Vërtetimi

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Në mjedisin e prodhimit, verifikuesi vjen nga pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Një nonce i fiksuar i mbështet gjërat të ripërsëritshme; serverët mund të kalojnë në ServerExchange::random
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

Shiko `examples/scram_handshake.rs` për një shembull të plotë.

## API

### Nisja dhe Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` në `CancelRequest` është një pjessë e huazuar me kufizim gjatëse nga 4 deri në 256 bajte. Parametrat e nisjes ofrojnë aksesorët `user`, `database`, `options`, dhe `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: numrat e versionit të protokollit; `SslRequest { direct }` shënon një lidhje të drejtpërdrejtë TLS ku bajti i parë është TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametrat e negociimit të nisjes së PG 19.
- `StartupParamBuilder`: bashkon çiftet e parametrave `name\0value`; `StartupParam` huazon itineruesin e saj të bajeve.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: përcakton nëse shenja e përbashkët `p` interpretohet si fjalëkalim i thjeshtë/MD5 ose si përgjigje SASL.

### Back-End

- `BeMessage`: të gjitha `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: të gjitha fushat `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE me pesë byte; kushtet e përgjithshme janë të disponueshme si konstanta të lidhura; përfshin skadimin e transaksionit `25P04`, skadimin e heshtjes brenda transaksionit `25P03`, mungesa bllokojese `55P03`, skadimin e sesionit në pritsje `57P05`, transaksion i dështuar `25P02`, dead-lock `40P01` dhe operacion i ndaluar në transaksion aktiv `25001`.
- `FieldDescription`: emri i kolonës, OID i tabelës, numri i atributit, OID i tipit, gjerësia, modifikatori i tipit dhe formati; `new_array` prodhon një kolonë array me një dimension, duke kthyer `None` kur tipi i elementit nuk ka array OID.

### Kodimi dhe Kufizimet

- `WireBuf`: interfa e synimit të kodimit; `Vec<u8>` është implementimi i parazgjedhjes; shtresa e rrjetit mund ta implementojë për buffer-et e grumbulluara dërgimi për të shkruar mesazhet direkt në buffer.
- `MAX_FRAME_LEN`: kufiri parazgjedhjes për kornizë prej 64 MiB; gjatësia e shpallur që e tepron këtë kufi rifuzohet.
- `MAX_UNAUTH_FRAME_LEN`: kufiri për kornizë prej 16 KiB para se verifikimi të përfundojë, duke parandaluar që lidhjet e paverifikuara të amplifikojnë përdorimin e buffer-it.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: kufijtë supremë për numrin e parametrave, numrin e kolonave të rezultuar dhe numrin e elementëve array.
- `MAX_SASL_METHOD`: kufiri suprem për numrin e mekanizmeve SASL të njoftuara në një kërkesë verifikimi të vetme.
- `MAX_STARTUP_PACKET_LEN`: Madhësia maksimale e paketës fillimore, e përputhur me 10000 byte-t e PostgreSQL.

### OID-et e tipeve dhe Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: hartë e unifikuar midis OIDs-ve skalarë dhe array, duke përdorur direkt `anydb_pg_err::OidMap` dhe `SqlType` pa ruajtur një tabelë të kopjuar OIDs array; `typlen` mbulon tipet me gjerësi të fiksuar, `cstring` është `-2`, `vector` është me gjatësi të ndryshueshme.
- `DynamicOidMap`: merr OID-e dinamike nga botuesi bazuar në `Type ('Y')` në rrudhën e riprodhimit; mbështet kërkim dydrejdhësh me OID ose emër tipi për `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` dhe `vector`.
- `encode_datum_text`, `encode_datum_binary`: numrat e plotë shkruhen përmes `itoa` dhe numrat me presje dhjetore përmes `zmij` drejt te bufri i daljes.
- `encode_datum_typed`: dallon parafiksin e tekstit dhe shenjin binar `is_cidr` midis `inet` dhe `cidr` bazuar në tipin e kolonës; shton zhvendosjen `+00` te teksti i `timestamptz`.
- `DecodeBuf`: dekodimi i tekstit dhe i formatit binar; vargjet e tekstit dhe të bajteve shfrytëzojnë hyrjen, ndërsa `numeric`, `bytea` me shkëputje, `vector` dhe `varbit` binare shfrytëzojnë një bufër të brendshëm.
- Përmban `bool`, të gjitha gjerësitë e numrave të plotë, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` dhe `numeric`.
- `pg_lsn` dekodohet te `Uint8` dhe teksti i `varbit` dekodohet te `Text`; asnjëri nuk ka një variant të dedikuar në `Datum`.
- `infinity` për `timestamp` dhe varet me shumë dimensione janë jashtë gamës së shprehshme të `Datum`; kthehet një gabim `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formata të tekstit dhe të binarëve për varet një-dimensionale, duke koduar secilin element sipas tipit të deklaruar.
- `encode_record_binary`, `decode_record_binary`: sekuenca binare fushash për një `record` të përbashkët pa emër (OID 2249); ngarkesat e fushave ruhen ashtu siç janë sipas tipeve përkatëse, dhe varet si `text[]` mund të jenë të vendosura brenda njëra-tjetrës.
- `encode_record_array_binary`, `decode_record_array_binary`: rrugëzim binar për varet `_record` (OID 2287); koka e varës dhe gjatësia e secilit element analizohen uniformisht përmes një struktura me madhësi të fiksuar.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: struktura `zerocopy` me madhësi të fiksuar që përdorin `I32`/`U32` big-endian; parafikset e varës dhe të `record` të përbashkët nuk priten më manualisht sipas zhvendosjes me bajte.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: konstanta standarde OID për `record`, `_record` dhe `unknown`; parametrat `unknown` lidhen si tekst në të dyja formatat, atë të tekstit dhe atë binar.

### SCRAM dhe MD5

- `ServerSecret`: analizon, gjeneron dhe emeton `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Si klienti ashtu edhe serveri aplikojnë SASLprep (RFC 4013) te fjalëkalimi para PBKDF2; nëse normalizimi nuk është i mundshëm, rikthehen te bajtet e papërpunuara, në përputhje me PostgreSQL.
- `ServerExchange`: dorëzimi tre-hapat në anën e serverit; `client_first` kthen `server-first-message`, `client_final` verifikon provën dhe kthen `server-final-message`.
- `ClientExchange`: dorëzimi në anën e klientit; `first`, `final_message`, `verify_server_final`.
- `md5_password`: prodhon përgjigjen e trashëguar të PostgreSQL `md5(md5(password || user) || salt)`.

### Repikim Logjik

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), dhe `HotStandbyFeedback` (`'h'`) në një rrudhë `CopyBoth`; kodimi e lë anash shenjuesin e jashtëm `CopyData`, dhe `parse` poashtu e pranon vetëm përmbajtjen.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, si dhe transaksionet rrudhëse v2, `BeginPrepare ('b')`/dy fazë v3, dhe `StreamAbort` e zgjeruar v4; `Prepare` dhe `StreamPrepare` ndajnë të njëjtën disponim, të dyja filluan me `flag`. Nga v2 në vazhdim, transaksionet rrudhëse vendosin `xid` menjëherë pas bajtit shenjues `Message`/`Type`/`Relation`, dhe ofrohet `parse_in_stream`.
- `PgOutputVersion`: nga `V1` deri në `V4`; `StreamAbort` mbart vetëm `xid` dhe `subxid` në v2/v3, v4 shton `abort_lsn` dhe `abort_time`; kodimi dhe dekodimi zgjedhin rreptësisht disponimin sipas versionit.
- `TupleData`, `TupleValue`, `OldTuple`: marrja pa kopjim e bajteve të kornizës për katër llojet e vlerave të kolonave `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: shfaqja dhe analiza në formë hexadecimale e `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` dhe `PG_EPOCH_UNIX_DAY` ofrojnë zhvendosje nga epoka 2000-01-01.

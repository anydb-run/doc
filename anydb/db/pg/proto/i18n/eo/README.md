# anydb_pg_proto

Kodigilo kaj malkodigilo de la linia protokolo de PostgreSQL v3, pure en Rust realigita: subtenas mesaĝojn de antaŭflanko kaj malantaŭflanko, duflankan SCRAM-SHA-256-manŝakadon, tekstajn kaj binarajn formatojn interageblajn kun `anydb_base::Datum`, kaj kodigilojn/malkodigilojn por logika kopiado, nome `CopyBoth` kaj `pgoutput` v1–v4.

Neniuj dependecoj de asinkrona rultempo; ne posedas la soketon. Mesaĝoj rekte pruntediras la ricevitajn baitojn; kodado skribas en `WireBuf` realigitan de la alvokanto, kiu la retan tavolon ebligas rekte skribi en kunligitan sendan buferon kaj surloke plenigi la kvarbaitan longokampon. Kadrigado kaj kunigo estas pritrataĵoj de la ret tavol; ĉi tiu crate nur kontrolas la nombrojn de baitoj kaj parametroj en ĉiu kadro.

Por vastigitaj demandoj, la parametroj OID de `Parse`, la valoroj kaj formatkodoj de `Bind` estas konservitaj enlinie laŭ kutime malgrandaj grandecoj (8 parametroj, 2 formatkodoj); tiuj listoj ne estas stak-asignataj por ĉiu mesaĝo. Staka asigno okazas nur kiam la enlinia kapacito estas superita.

La ekiga fazo subtenas v3.0 ĝis v3.2: la ŝlosillongoj en `CancelRequest` kaj `BackendKeyData` estas eltiritaj el la retaj longoj; v3.2 povas porti ŝlosilojn de 4 ĝis 256 baitoj. `PG19_PARAMETER_STATUS` listigas la normajn parametrojn, kiujn la servilo devas raporti post la ekigo de PG 19.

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
  // Ekigaj parametroj estas pruntitaj de la konstruilo; ili devas resti validaj ĝis la kodado finiĝos
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query kaj Sync estas du najbaraj mesaĝoj; la analizilo eltiras ilin sekvence el la sama baita tranĉaĵo
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Vastigitaj entjeroj uzas fiksajn OID-ojn kaj grand-endian binaran formaton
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

Rigardu `examples/wire_round_trip.rs` por kompleta ekzemplo.

La rezultoj de malkodado pruntediras la enirajn baitojn, do la antaŭa mesaĝo devas esti forĵetita antaŭ la sekva analizo.

### Aŭtentikigo

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // En produktada medio, la validigilo devenas de pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fiksa nonce certigas reprodukteblecon; la servilo povas ŝanĝi al ServerExchange::random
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

Rigardu `examples/scram_handshake.rs` por kompleta ekzemplo.

## API

### Ekstarto kaj Antaŭa Fako

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; la `secret` en `CancelRequest` estas pruntita tranĉaĵo, kies longo estas limigita de 4 ĝis 256 baitoj. La ekigaj parametroj disponigas alireblilojn por `user`, `database`, `options` kaj `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: versiaj numeroj de la protokolo; `SslRequest { direct }` markas rektan TLS-konekton, kies unua baito estas TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: ekstartaj negocaj parametroj de PG 19.
- `StartupParamBuilder`: kunigas parametrajn parojn de formo `name\0value`; `StartupParam` pruntas ilian baitan iterilon.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: determinas, ĉu la komuna markilo `p` estas analizata kiel klara-teksta/MD5-parolo aŭ kiel SASL-respondo.

### Malantaŭa Fako

- `BeMessage`: enhavas ĉiujn `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone` kaj `CopyFail`.
- `ErrorResponse`: enhavas ĉiujn kampojn `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: kvinbaita SQLSTATE; oftaj kondiĉoj estas disponigitaj kiel asociitaj konstantoj, inkluzive de transakcia tempolimo `25P04`, tempolimo por senaga transakcio `25P03`, ne disponebla bloko `55P03`, tempolimo por senaga sesio `57P05`, malsukceso de transakcio `25P02`, blokiĝo `40P01`, kaj operacio malpermesita dum aktiva transakcio `25001`.
- `FieldDescription`: kolumna nomo, tabela OID, atributa numero, tipo OID, larĝo, tipo-modifikilo kaj formato; `new_array` generas unudimensian vicokolumnon kaj returnas `None`, se la elementtipo ne havas vicoid-on.

### Kodado kaj Limoj

- `WireBuf`: interfaco por kodada celo; `Vec<u8>` estas la defaŭlta realigo; la ret tavolo povas realigi ĉi tiun interfacon por kunligita senda bufero kaj rekte skribi mesaĝojn en ĝin.
- `MAX_FRAME_LEN`: defaŭlta supro por ĉiu kadro estas 64 MiB; deklaroj de longo superanta ĉi tiun limon estos rifuzitaj.
- `MAX_UNAUTH_FRAME_LEN`: supro por ĉiu kadro antaŭ fino de aŭtentigo estas 16 KiB, por malhelpi neaŭtentigitajn konektojn troe pligrandigi la buferuzadon.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: la suproj por la nombro de parametroj, rezultaj kolumnoj kaj vicoelementoj.
- `MAX_SASL_METHOD`: la supro por la nombro de SASL-mekanismoj anoncitaj en unu aŭtentiga peto.
- `MAX_STARTUP_PACKET_LEN`: la maksimuma grandeco de ekiga paketo, kongrua kun la 10000 baitoj de PostgreSQL.

### Tipaj OID-oj kaj Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: unuigita mapado inter skalaraj kaj vicaj OID-oj, kiu rekte uzas `anydb_pg_err::OidMap` kaj `SqlType` sen bezono konservi duoblan tabelon de vicaj OID-oj; `typlen` superregas por fiksaj longoj, `cstring` havas valoron `-2`, kaj `vector` havas variablan longon.
- `DynamicOidMap`: Lernas dinamikajn OIDojn el la eldonanto per `Type ('Y')` en la kopirada fluo; ebligas duobildan serĉadon laŭ OID aŭ tiponomo por `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` kaj `vector`.
- `encode_datum_text`, `encode_datum_binary`: Entjeroj skribatas rekte en la elfinan buferon per `itoa`, glitkomaj nombroj per `zmij`.
- `encode_datum_typed`: Laŭ la kolumna tipo distingas la tekstajn antaŭpartojn de `inet` kaj `cidr` kaj la binaran `is_cidr` flagon; aldonas `+00` ofseton al la `timestamptz` teksto.
- `DecodeBuf`: Teksta kaj binara malkodado; teksto kaj bajaroj pruntedevigataj de la eniro, dum `numeric`, eskapita `bytea`, `vector` kaj binara `varbit` pruntedevigataj de la interna bufero.
- Kovras `bool`, ĉiujn entjerajn larĝojn, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` kaj `numeric`.
- `pg_lsn` malkodatas kiel `Uint8`, la `varbit` teksto malkodatas kiel `Text`; ambaŭ ne havas propran varianton en `Datum`.
- La `infinity` de `timestamp` kaj plurdimensiaj aroj estas ekster la ekspresebla gamo de `Datum`; oni retunos `Unsupported` eraron.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Unudimensiaj aroj en teksta kaj binara formato; ĉiu elemento kodatas laŭ sia deklara tipo.
- `encode_record_binary`, `decode_record_binary`: Binara kamposekvenco de la anonima kombinita tipo `record` (OID 2249); la ŝarĝo de ĉiu kampo restas senŝanĝe laŭ sia tipo, aroj kiel `text[]` povas enmetiĝi.
- `encode_record_array_binary`, `decode_record_array_binary`: Binara reiro por `_record` aroj (OID 2287); la arkapo kaj la longeco de ĉiu elemento estas unue analizataj per fiksgrandaj strukturoj.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: Fiksgrandaj `zerocopy` strukturoj per granda-orda `I32`/`U32`; la antaŭpartoj de aroj kaj kombinitaj registroj plu ne estas manuale eltranĉataj per bajaj ofsetoj.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Standardaj OID-konstantoj por `record`, `_record` kaj `unknown`; la `unknown` parametro ligas al teksto en ambaŭ teksta kaj binara formato.

### SCRAM kaj MD5

- `ServerSecret`: Analizu, generu kaj eldonu `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- La kliento kaj la servilo ambaŭ aplikas SASLprep (RFC 4013) normaligon al la pasordo antaŭ la PBKDF2-uzo; se la normaligo ne eblas, oni refalas al la krudaj bajaroj, konsone kun la konduto de PostgreSQL.
- `ServerExchange`: Treskapa servila manpremo; `client_first` revenigas `server-first-message`, `client_final` verŝatas la pruvon kaj revenigas `server-final-message`.
- `ClientExchange`: klienta sakopremo; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Generu la respondon `md5(md5(password || user) || salt)` por la malnova PostgreSQL.

### Logika Replikado

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) kaj `HotStandbyFeedback` (`'h'`) en la `CopyBoth` fluo; ĉe kodigo oni forlasas la eksteran `CopyData` etikedon, kaj `parse` ankaŭ akceptas tiujn ŝarĝojn.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, kaj v2 fluaj transakcioj, v3 `BeginPrepare ('b')`/duetapa komito kaj v4 plilarĝita `StreamAbort`; `Prepare` kaj `StreamPrepare` havas saman agordon, ambaŭ komenciĝas per `flag`. Ekde v2, fluaj transakcioj metas `xid` rekte post la `Message`/`Type`/`Relation` etikedaj bajaroj, kaj provizas `parse_in_stream`.
- `PgOutputVersion`: `V1` ĝis `V4`; `StreamAbort` en v2/v3 portas nur `xid` kaj `subxid`, v4 aldonas `abort_lsn` kaj `abort_time`; kodigo kaj malkodigo strikte elektas la agordon laŭ versio.
- `TupleData`, `TupleValue`, `OldTuple`: Zerkopia pruntedevigo de la kadraj bajaroj por la kvar kolumnaj valortipoj `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: Seksadeca montraĵo kaj analizo de `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` kaj `PG_EPOCH_UNIX_DAY` donas ofsetojn relative al la 2000-01-01 epoko.

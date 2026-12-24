# anydb_pg_proto

En PostgreSQL v3 wire-protokol-encoder/decoder udført i ren Rust: understøtter frontend- og backend-meddelelser, tovejs SCRAM-SHA-256-håndtryk, tekst- og binærformater, der kan interoperere med `anydb_base::Datum`, samt `CopyBoth`- og `pgoutput` v1–v4-encoders/decoders til logisk replikering.

Ingen asynkron runtime-afhængighed og intet ejerskab over sockets. Meddelelser låner direkte de modtagne bytes; kodning skriver til en `WireBuf` implementeret af kalderen, og netværkslaget kan skrive den direkte til en puljet sendebuffert og udfylde det firebyteslængdefelt in-place. Framing og sammenføjning håndteres af netværkslaget; dette crate validerer kun antallet af bytes og parametre i hver ramme.

For udvidede forespørgsler gemmes `Parse`-parametrene OID'er, `Bind`-parameterværdier og formatkoder inline for almindelige størrelser (8 parametre, 2 formatkoder); disse lister allokeres ikke på heapen for hver meddelelse. Heapallokering udløses kun, når inline-kapaciteten overskrides.

Startfasen understøtter v3.0 til v3.2: nøglelængden for `CancelRequest` og `BackendKeyData` udledes fra den online længde; v3.2 kan rumme nøgler på 4 til 256 bytes. `PG19_PARAMETER_STATUS` opregner de standardparametre, som serveren skal rapportere efter afslutningen af PG 19-starten.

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
  // Startparametrene lånes fra builder; de skal forblive gyldige, indtil kodningen er færdig
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query og Sync er to tilstødende meddelelser; parseren udtrækker dem sekventielt fra det samme byteslice
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Udvidede heltal bruger en fast OID og big-endian binærformat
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

Se `examples/wire_round_trip.rs` for et komplet eksempel.

Decodningsresultaterne låner fra inputbytesene, så den foregående meddelelse skal kasseres, før næste parsning kan finde sted.

### Godkendelse

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // I produktionsmiljøet kommer validereren fra pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // En fast nonce sikrer reproducerbarhed; serveren kan skifte til ServerExchange::random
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

Se `examples/scram_handshake.rs` for et komplet eksempel.

## API

### Opstart og frontend

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` i `CancelRequest` er et lånt slice med en længdebegrænsning på 4 til 256 bytes. Startparametrene udsætter accessorer for `user`, `database`, `options` og `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokollens versionsnumre; `SslRequest { direct }` markerer en direkte TLS-forbindelse, hvor den første byte er TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: opstartsparametre til PG 19-forhandling.
- `StartupParamBuilder`: sammensætter `name\0value`-parameterrækker; `StartupParam` låner dens byteiterator.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: afgør, om den delte `p`-markør skal fortolkes som et klartekst- eller MD5-adgangskodeord eller som et SASL-svar.

### Backend

- `BeMessage`: omfatter alle `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone` og `CopyFail`.
- `ErrorResponse`: de fuldstændige felter `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: en femtegnss SQLSTATE; almindelige betingelser angives som relaterede konstanter; herunder transaktionstidsafbrud `25P04`, tidsafbrud for inaktive transaktioner `25P03`, utilgængelig lås `55P03`, tidsafbrud for inaktive sessioner `57P05`, transaktionsfejl `25P02`, deadlock `40P01` samt operationer, der er forbudte i en aktiv transaktion `25001`.
- `FieldDescription`: kolonnenavn, tabel-OID, attributnummer, type-OID, bredde, typemodifikator og format; `new_array` genererer en endimensionel arraykolonne og returnerer `None`, når elementtypen ikke har en array-OID.

### Kodning og begrænsninger

- `WireBuf`: grænseflade til kodningsmålet; `Vec<u8>` er standardimplementeringen; netværkslaget kan implementere denne grænseflade for en puljet sendebuffert og skrive meddelelser direkte til bufferten.
- `MAX_FRAME_LEN`: standardgrænsen for hver ramme er 64 MiB; meddelelser med en deklareret længde, der overstiger denne grænse, afvises.
- `MAX_UNAUTH_FRAME_LEN`: grænsen for hver ramme før godkendelse er 16 KiB for at forhindre, at uautentificerede forbindelser forstørrer buffertbrugen.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: øvre grænser for antallet af parametre, resultatsøjler og arrayelementer.
- `MAX_SASL_METHOD`: øvre grænse for antallet af SASL-mekanismer, der kan annonceres i én enkelt godkendelsesforespørgsel.
- `MAX_STARTUP_PACKET_LEN`: maksimal størrelse for startpakken, som svarer til PostgreSQLs 10.000 bytes.

### Typer OID og Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: en ensartet mapping mellem skalar- og array-OID'er, som genbruger `anydb_pg_err::OidMap` og `SqlType` direkte uden at vedligeholde en duplikeret tabel over array-OID'er; `typlen` dækker faste typer, `cstring` er `-2`, og `vector` er variabel længde.
- `DynamicOidMap`: Lærer dynamiske OID'er fra udgiveren baseret på `Type ('Y')` i replikationsstrømmen; understøtter tovejssøgning af `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` og `vector` efter OID eller typenavn.
- `encode_datum_text`, `encode_datum_binary`: Heltal skrives direkte til output-bufferen via `itoa`, flydende tal via `zmij`.
- `encode_datum_typed`: Skelner mellem `inet` og `cidr`'s tekstpræfiks samt det binære `is_cidr`-flag baseret på kolonnens type; tilføjer `+00`-forskydning til `timestamptz`-tekst.
- `DecodeBuf`: Tekst- og binærdekodning; tekst og byte-rænger lånes fra input, mens `numeric`, undslåede `bytea`, `vector` og binær `varbit` lånes fra intern buffer.
- Omfatter `bool`, alle heltalsbredder, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` og `numeric`.
- `pg_lsn` dekodes til `Uint8`, `varbit`-tekst dekodes til `Text`; ingen af dem har en dedikeret variant i `Datum`.
- `infinity` for `timestamp` samt multidimensionerede arrays ligger uden for `Datum`'s udtrykbare omfang; en `Unsupported`-fejl returneres.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Tekst- og binærformat for unidimensionelle arrays, hvor hvert element kodes efter sin erklærede type.
- `encode_record_binary`, `decode_record_binary`: Binaer feltsekvens for den anonyme sammensatte type `record` (OID 2249); hver felts belastning bevares i henhold til dens type, og arrays som `text[]` kan være genindnestede.
- `encode_record_array_binary`, `decode_record_array_binary`: Binaer round-trip for `_record`-arrays (OID 2287); array-overskrift samt længden af hvert element parses enhedligt via faststørrelses strukturer.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-faststørrelses strukturer med stor-endian `I32`/`U32`; præfikser for arrays og sammensatte records udskæres ikke længere manuelt via byteforflytning.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Standard OID-konstanter for `record`, `_record` og `unknown`; `unknown`-parametre bindes til tekst i både tekst- og binærformat.

### SCRAM og MD5

- `ServerSecret`: Parser, genererer og udskriver `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Klient og server anvender SASLprep (RFC 4013)-normalisering af adgangskoden før PBKDF2; hvis normalisering ikke er mulig, falder man tilbage til de oprindelige bytes, i overensstemmelse med PostgreSQLs opførsel.
- `ServerExchange`: Tredelt serverhåndtryk; `client_first` returnerer `server-first-message`, `client_final` validerer beviset og returnerer `server-final-message`.
- `ClientExchange`: klientens håndtryk; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Genererer `md5(md5(password || user) || salt)`-respons til ældre PostgreSQL.

### Logisk replikering

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) og `HotStandbyFeedback` (`'h'`) på `CopyBoth`-strømmen; ved kodning udelades den ydre `CopyData`-markør, og `parse` accepterer ligeledes denne payload.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate` samt v2 strømningsmæssige transaktioner, v3 `BeginPrepare ('b')`/to-fase-kommit og v4-udvidede `StreamAbort`; `Prepare` og `StreamPrepare` deler samme layout, begge starter med `flag`. Fra v2 placeres `xid` direkte efter `Message`/`Type`/`Relation`-markørbytes for strømningsmæssige transaktioner, og `parse_in_stream` er tilgængelig.
- `PgOutputVersion`: `V1` til `V4`; `StreamAbort` bærer kun `xid` og `subxid` i v2/v3, mens v4 tilføjer `abort_lsn` og `abort_time`; kodning og dekoding vælger layout strengt baseret på version.
- `TupleData`, `TupleValue`, `OldTuple`: Zero-copy låne af frame-bytter for de fire kolonnetyper `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: Hexadecimal visning og parsing af `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` og `PG_EPOCH_UNIX_DAY` angiver forskydning i forhold til 2000-01-01-æraen.

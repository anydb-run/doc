# anydb_pg_proto

En ren Rust-encoder/decoder til PostgreSQL v3 wire-protokollen: front- og backendmeddelelser, tovejshåndtryk med SCRAM-SHA-256, tekst- og binærformater integreret med `anydb_base::Datum` samt `CopyBoth` og `pgoutput` v1–v4-kodning til logisk replikering.

Kræver ingen asynkron køretid og besidder ikke sockets. Meddelelser låner direkte de modtagne bytes; ved kodning skrives der til en `WireBuf`, som implementeres af kaldende kode, så netværkslaget kan skrive direkte til puljede sendeblokke og efterfølgende indsætte de fire bytes med længden på stedet. Fragmentering og sammenføjning af pakker håndteres af netværkslaget; dette crate validerer kun antallet af bytes og parametre i en enkelt ramme.

OID'erne for `Parse`-parametre i udvidede forespørgsler samt værdier og formatkoder for `Bind`-parametre gemmes direkte inline inden for typiske størrelser (8 parametre og 2 formatkoder). Hver meddelelse allokerer ikke separat hukommelse på heapen til disse lister; først når inline-kapaciteten overskrides, falder der tilbage på heapen.

Under opstart understøttes v3.0 til v3.2: nøglelængden i `CancelRequest` og `BackendKeyData` fortolkes ud fra den faktiske længde på tråden; v3.2 kan bære nøgler på 4 til 256 bytes. `PG19_PARAMETER_STATUS` angiver de standardparametre, der skal returneres efter afslutningen af PG 19-opstarten.

## Brug

### Meddelelser og rammer

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Opstartsparametre låner fra en builder og skal forblive gyldige, indtil kodningen er færdig
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Forespørgslen og Sync er to efterfølgende meddelelser, som parseren henter sekventielt fra det samme byteområde
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Udvidede heltal bruger en fast OID og big-endian-binærformat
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

Afkodningsresultatet låner fra inputbytesene, så den foregående meddelelse skal kasseres, før næste afkodning foretages.

### Godkendelse

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // I en faktisk implementering kommer verifieren fra pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // En fast nonce gør eksemplet reproducerbart; serveren kan i stedet bruge ServerExchange::random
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

## Grænseflader

### Opstart og frontend

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` i `CancelRequest` er et lånt slice med en længde på 4 til 256 bytes. Opstartsparametrene tilbyder accessorer til `user`, `database`, `options` og `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokolversionsnumre; `SslRequest { direct }` markerer en direkte TLS-forbindelse, hvor den første byte straks er en TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: opstartsparametre til PG 19-forhandling.
- `StartupParamBuilder`: sammensætter parameterrækker i formatet `name\0value`; `StartupParam` låner fra dens byteiterator.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: vælger, om den delte `p`-markør skal fortolkes som klartext/MD5-adgangskode eller som et SASL-svar.

### Backend

- `BeMessage`: alle `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: de fuldstændige felter `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: en femtegnss SQLSTATE; almindeligt forekommende betingelser angives via relaterede konstanter. Herunder tidsfrist for transaktioner `25P04`, tidsfrist for inaktive transaktioner `25P03`, utilgængelig lås `55P03`, tidsfrist for inaktive sessioner `57P05`, mislykket transaktion `25P02`, deadlock `40P01` samt forbudte operationer under en aktiv transaktion `25001`.
- `FieldDescription`: kolonnenavn, tabel-OID, attributnummer, type-OID, bredde, typemodifikator og format; `new_array` genererer en endimensionel arraykolonne og returnerer `None`, hvis elementtypen ikke har en array-OID.

### Kodning og begrænsninger

- `WireBuf`: grænseflade til kodning; `Vec<u8>` er standardimplementeringen. Netværkslaget kan implementere den for puljede sendeblokke, så meddelelser kan skrives direkte deri.
- `MAX_FRAME_LEN`: standardgrænsen for en enkelt ramme er 64 MiB; længder, der overstiger grænsen, afvises.
- `MAX_UNAUTH_FRAME_LEN`: grænsen for en enkelt ramme før godkendelse er 16 KiB, så ubekræftede forbindelser ikke kan blæse bufferten op.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: øvre grænser for antallet af parametre, resultatsøjler og arrayelementer.
- `MAX_SASL_METHOD`: øvre grænse for antallet af SASL-mekanismer, der kan annonceres i én godkendelsesforespørgsel.
- `MAX_STARTUP_PACKET_LEN`: maks. startpakkestørrelse, svarer til PostgresSQLs 10.000 byte.

### Typer OID og Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ensartet mapping mellem skalar-OID'er og array-OID'er, genbruger direkte `anydb_pg_err::OidMap` og `SqlType` uden at opretholde en redundant array-OID-tabel; `typlen` dækker fastbredde-typer, `cstring` er `-2`, og `vector` er variabelt lang.
- `DynamicOidMap`: lærer publikantens dynamiske OID'er fra `Type ('Y')` i replikationsstrømmen og understøtter tovejsopslag efter OID eller typenavn for `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` og `vector`.
- `encode_datum_text`, `encode_datum_binary`: heltal koderes med `itoa`, flydende tal med `zmij`, og begge skrives direkte til outputbufferten.
- `encode_datum_typed`: skelner efter kolonnetypen mellem tekstpræfikser for `inet` og `cidr` samt det binære `is_cidr`-flag; `timestamptz`-tekst får tilføjet `+00`-offset.
- `DecodeBuf`: tekst- og binærdekodning; tekst og bytestrenge låner input, mens `numeric`, escapet `bytea`, `vector` og binær `varbit` låner den interne buffer.
- Dækker `bool`, alle heltalsbredder, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` og `numeric`.
- `pg_lsn` dekodes som `Uint8`, og tekstbaseret `varbit` dekodes som `Text`; ingen af dem har en uafhængig variant i `Datum`.
- `timestamp`-værdien `infinity` og flerdimensionale arrayer ligger uden for `Datums` repræsentationsområde og returnerer `Unsupported`-fejl.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: tekst- og binærformater for endimensionale arrayer, hvor hvert element koderes efter sin deklarerede type.
- `encode_record_binary`, `decode_record_binary`: binær feltsekvens for anonyme sammensatte `record`-typer (OID 2249); feltindholdet bevares uændret efter den respektive type, og arrayer som `text[]` kan næstes.
- `encode_record_array_binary`, `decode_record_array_binary`: binær ind- og udlevering af `_record`-arrayer (OID 2287); arrayhovedet og hvert elements længde parsers ensartet via fastlængdestrukturer.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-strukturer med fast længde, der bruger big-endian `I32`/`U32`; præfikser for arrayer og sammensatte poster skal ikke længere skæres ud manuelt via byteoffsets.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standard OID-konstanter for `record`, `_record` og `unknown`; parametre af typen `unknown` bindes som tekst i både tekst- og binærformat.

### SCRAM og MD5

- `ServerSecret`: parser, genererer og udskriver `SCRAM-SHA-256$<iterationer>:<salt>$<StoredKey>:<ServerKey>`.
- Klienten og serveren anvender SASLprep (RFC 4013) på adgangskoden før PBKDF2; hvis normalisering ikke er mulig, tilbagefalder de til de oprindelige byte, som i PostgreSQL.
- `ServerExchange`: serverens tretrins håndtryk; `client_first` returnerer `server-first-message`, og `client_final` verificerer beviset og returnerer `server-final-message`.
- `ClientExchange`: klientens håndtryk; `first`, `final_message`, `verify_server_final`.
- `md5_password`: genererer PostgresSQLs ældre `md5(md5(password || user) || salt)`-respons.

### Logisk replikering

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) og `HotStandbyFeedback` (`'h'`) på `CopyBoth`-strømme; ved kodning medtages det ydre `CopyData`-mærke ikke, og `parse` modtager ligeledes kun nyttelasten.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate` samt strømbaserede transaktioner i v2, `BeginPrepare ('b')`/to-fase i v3 og `StreamAbort`-udvidelsen i v4; `Prepare` og `StreamPrepare` har identisk layout og begynder begge med `flag`. Fra v2 følger `xid` umiddelbart efter `Message`/`Type`/`Relation`-mærkebytesene i strømbaserede transaktioner, og `parse_in_stream` stilles til rådighed.
- `PgOutputVersion`: `V1` til `V4`; `StreamAbort` indeholder i v2/v3 kun `xid` og `subxid`, mens v4 tilføjer `abort_lsn` og `abort_time`. Kodning og dekoding vælger layoutet strengt efter version.
- `TupleData`, `TupleValue`, `OldTuple`: Fire kolonnetyper – `'n'`, `'u'`, `'t'` og `'b'` – låner ramme-bytes med nul-kopiering.
- `PgLsn`: Hexadecimale visning og fortolkning af `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` og `PG_EPOCH_UNIX_DAY` angiver epokeoffset for 2000-01-01.

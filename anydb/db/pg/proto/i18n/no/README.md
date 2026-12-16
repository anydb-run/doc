# anydb_pg_proto

Ren Rust-kodek for PostgreSQL v3-nettverksprotokollen: front- og back-end-meldinger, toveiskts SCRAM-SHA-256-håndtrykk, tekst- og binærformater som interopererer med `anydb_base::Datum`, samt `CopyBoth`- og `pgoutput` v1–v4-kodek for logisk replikasjon.

Ingen avhengighet av asynkront kjøringsmiljø, ingen eierskap over sokkelen. Meldingene låner de mottatte byteene direkte; koding skriver til en `WireBuf` implementert av kalleren, som nettverkslaget kan skrive direkte i puggede sendebufre og fylle lengden på fire byte på stedet. Rammesetting og samling håndteres av nettverkslaget; dette crate'en validerer kun byteantall og parameterantall per ramme.

For utvidede spørringer lagres `Parse`-parameter OID-er, `Bind`-parameterval og formatkoder innebygd opp til vanlige størrelser (8 parametere, 2 formatkoder); det lages ingen heap-allocering per melding for disse listene. Heap-allocering trer i kraft kun når den innebygde kapasiteten overskrides.

Oppstartfasen støtter fra v3.0 til v3.2: nøkkellengden for `CancelRequest` og `BackendKeyData` tolkes fra trådlengden, og v3.2 kan bære nøkler på fra 4 til 256 byte. `PG19_PARAMETER_STATUS` lister standardparameterne en server skal rapportere når oppstarten av PG 19 er fullført.

## Bruk

### Meldinger og rammer

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Oppstartsparametrene låner fra byggeren; de må være gyldige inntil kodingen er fullført
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query og Sync er to nabomeldinger; parseren trekker dem ut sekvensielt fra det samme bytesegmentet
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Utvidede heltall bruker en fast OID og binærformat i big-endian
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

Se `examples/wire_round_trip.rs` for et komplett eksempel.

Avkodede resultater låner fra inngangsbyteene, så den forrige meldingen må slippes før neste tolking.

### Autentisering

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // I produksjonen kommer valideren fra pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // En fast nonce holder ting reproduserbare; tjenere kan bytte til ServerExchange::random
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

Se `examples/scram_handshake.rs` for et komplett eksempel.

## API

### Oppstart og front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` i `CancelRequest` er en lånt delmengde med lengdegrense fra 4 til 256 byte. Oppstartsparametre eksponerer `user`, `database`, `options` og `application_name`-tilganger.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokollversjonsnumre; `SslRequest { direct }` markerer en direkte TLS-forbindelse der det første byteet er TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 oppstartsforhandlingsparametere.
- `StartupParamBuilder`: konkatenerer `name\0value`-parameterpar; `StartupParam` låner byte-iteratoren.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: velger om den felles `p`-markøren tolkes som et vanlig/MD5-passord eller et SASL-svar.

### Back-end

- `BeMessage`: alle `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: fullstendige felter `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: fembyte SQLSTATE; vanlige vilkår er tilgjengelige som assosierte konstanter; inkluderer transaksjonstidutløping `25P04`, tidutløping for inaktiv i transaksjon `25P03`, lås ikke tilgjengelig `55P03`, tidutløping for inaktiv sesjon `57P05`, mislykket transaksjon `25P02`, døslås `40P01` og operasjon ikke tillatt i aktiv transaksjon `25001`.
- `FieldDescription`: kolonnenavn, tabell-OID, attributtnummer, type-OID, bredde, type-modifikator og format; `new_array` produserer en én-dimensjonal array-kolonne og returnerer `None` når elementtypen ikke har en array-OID.

### Koding og begrensninger

- `WireBuf`: grensesnitt for kodeingsmål; `Vec<u8>` er standardimplementasjonen; nettverkslaget kan implementere det for pooled sendebuffers for å skrive meldinger direkte i bufferen.
- `MAX_FRAME_LEN`: standardgrense per ramme på 64 MiB; en erklært lengde som overskrider denne grensen forkastes.
- `MAX_UNAUTH_FRAME_LEN`: rammevis grense på 16 KiB før autentisering er fullført, for å hindre at uautentiserte tilkoblinger forsterker bufforbruket.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: øvre grenser for antall parametere, antall resultatkolonner og antall array-elementer.
- `MAX_SASL_METHOD`: øvre grense for antall SASL-mekanismer som annonseres i en enkelt autentiseringsforespørsel.
- `MAX_STARTUP_PACKET_LEN`: Maksimal startpakkestørrelse, samsvarer med PostgreSQLs 10 000 byte.

### Type-OID-er og Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: enhetlig avbildning mellom skalar- og array-OID-er, gjenbruker direkte `anydb_pg_err::OidMap` og `SqlType` uten å vedlikeholde en duplisert array-OID-tabell; `typlen` dekker typer med fast bredde, `cstring` er `-2`, `vector` har variabel lengde.
- `DynamicOidMap`: lærer dynamiske OID-er fra utgiveren basert på `Type ('Y')` i replikasjonstrømmen; støtter toveissøk etter OID eller typenavn for `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` og `vector`.
- `encode_datum_text`, `encode_datum_binary`: Heltall skrives via `itoa` og flyttall via `zmij` direkte inn i utdatapolstret.
- `encode_datum_typed`: Skiller mellom tekstprefiks og binært `is_cidr`-flagg for `inet` og `cidr` basert på kolonnetyppen; legger en `+00`-forskyvning til `timestamptz`-tekst.
- `DecodeBuf`: Dekoding av tekst og binærdata; tekst- og bytestrenger lånes fra inndataen, mens `numeric`, eskapert `bytea`, `vector` og binær `varbit` lånes fra en intern polstre.
- Dekker `bool`, alle heltallsbredder, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` og `numeric`.
- `pg_lsn` dekodes til `Uint8`, og `varbit`-tekst dekodes til `Text`; ingen av dem har en dedikert variant i `Datum`.
- `infinity` for `timestamp` og flerdimensjonale arrayer ligger utenfor det `Datum` kan uttrykke; en `Unsupported`-feil returneres.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Tekst- og binærformater for én-dimensjonale arrayer, der hvert element kodes i henhold til den erklærte typen.
- `encode_record_binary`, `decode_record_binary`: Binær feltsekvens for en anonym sammensatt `record` (OID 2249); feltinnhold beholdes som det er i henhold til henholdsvis type, og arrayer som `text[]` kan nestes.
- `encode_record_array_binary`, `decode_record_array_binary`: Binær fram-og-tilbake for `_record`-arrayer (OID 2287); arrayhoder og hver elementlengde tolkes enhetlig via en faststørrelsestruktur.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-faststørrelsestrukturer som bruker big-endian `I32`/`U32`; array- og sammensatt-record-prefiks kappes lenger ikke manuelt ved byteforskyvning.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Standard OID-konstanter for `record`, `_record` og `unknown`; `unknown`-parametere bindes som tekst i både tekst- og binærformat.

### SCRAM og MD5

- `ServerSecret`: Pars, generer og produser `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Både klient og tjener bruker SASLprep (RFC 4013) på passordet før PBKDF2; hvis normalisering ikke er mulig, faller man tilbake til råde byte, i tråd med PostgreSQL.
- `ServerExchange`: Tretrinnshåndtrykk på tjenersiden; `client_first` returnerer `server-first-message`, og `client_final` verifiserer beviset og returnerer `server-final-message`.
- `ClientExchange`: Håndtrykk på klienten; `first`, `final_message`, `verify_server_final`.
- `md5_password`: produserer den foreldete PostgreSQL `md5(md5(password || user) || salt)`-responsen.

### Logisk replikasjon

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) og `HotStandbyFeedback` (`'h'`) på en `CopyBoth`-strøm; koding utelater den ytre `CopyData`-markøren, og `parse` godtar på samme måte lasten.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, i tillegg v2-strømmede transaksjoner, v3 `BeginPrepare ('b')`/tofasert og v4-utvidet `StreamAbort`; `Prepare` og `StreamPrepare` deler samme oppsett, begge starter med `flag`. Fra v2 og utover plasserer strømmede transaksjoner `xid` umiddelbart etter `Message`/`Type`/`Relation`-markerbyte, og `parse_in_stream` er tilgjengelig.
- `PgOutputVersion`: `V1` til `V4`; `StreamAbort` inneholder kun `xid` og `subxid` i v2/v3, v4 legger til `abort_lsn` og `abort_time`; koding og avkoding velger strengt oppsettet per versjon.
- `TupleData`, `TupleValue`, `OldTuple`: lån uten kopi av rammebytter for de fire kolonneverdietypene `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: heksadesimal visning og parsning av `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` og `PG_EPOCH_UNIX_DAY` leverer forskyvninger fra epoken 2000-01-01.

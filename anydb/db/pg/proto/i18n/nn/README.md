# anydb_pg_proto

Ren Rust-kodek for PostgreSQL v3 wire-protokoll: klient- og tjenermeldingar, tovegs SCRAM-SHA-256-handslag, tekst- og binærformat som samhandlar med `anydb_base::Datum`, samt `CopyBoth`- og `pgoutput`-v1–v4-kodekar for logisk replikasjon.

Ingen avhengigheit av asynkront kjøringsmiljø, ingen sokkeigeskap. Meldingar lånar dei mottatte byttene direkte; koding skriv til ein av kallar implementert `WireBuf`, som nettverkslaget kan skrive direkte inn i samla sendebuffar og fylle inn den fire-byttes lengda på staden. Ramming og samlag handtakast av nettverkslaget; denne krate berre validerer byte-tal per ramme og parameter-tal.

For utvida spedingar, vert parameter-OID-ane frå `Parse`, parameter-verdiane frå `Bind` og formatkodane lagra innebygt opp til vanlege storleikar (8 parameter, 2 formatkodar); det finst ingen pr-melding-hop-tildelingar for desse lista. Hop-tildeling startar berre når den innebygde kapasiteten vert overskriden.

Oppstartsfasen støtter v3.0 til v3.2: nøkkellengda for `CancelRequest` og `BackendKeyData` vert tolkt frå lengdefeltet på tråda, og v3.2 kan bære nøklar på 4 til 256 bytes. `PG19_PARAMETER_STATUS` listar standardparametrane ein tjener bør rapportere etter at PG 19-oppstart er fullført.

## Bruk

### Meldingar og ramar

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Oppstartsparametrar lånar frå byggen; dei må vere gyldige til kodinga er fullført
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query og Sync er to nabomeldingar; tolken trekkjer dei ut sekvensielt frå same byttelag
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Utvida heiltal bruker ein fast OID og binærformat i store-endian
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

Sjå `examples/wire_round_trip.rs` for eit fullstendig døme.

Avkodde resultat lener på inndata-bytane, så den førre meldinga må kastas før neste analyse.

### Autentisering

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // I produksjon kjem verifisatoren frå pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Ein fast nonce gjer tinga reproduserbare; tenarar kan bytte til ServerExchange::random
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

Sjå `examples/scram_handshake.rs` for eit fullstendig døme.

## API

### Oppstart og framdel

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` i `CancelRequest` er ein lånt skive med lengdergrense frå 4 til 256 byte. Oppstartsparametrar gjev tilgang til `user`, `database`, `options` og `application_name`-tilgangspunkt.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokolerversjonsnummer; `SslRequest { direct }` merker ein direkte TLS-forbinding der den første byteen er TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 oppstartsnegoiseringsparametrar.
- `StartupParamBuilder`: set saman parametepar i forma `name\0value`; `StartupParam` lener på byte-iteratora si.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: vel om den delte `p`-markøren vert tolka som ein vanleg/MD5-passord eller eit SASL-svar.

### Bakdel

- `BeMessage`: alle `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: fullstendige `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`-felt.
- `SqlState`: fembytes SQLSTATE; vanlege tilstandar er tilgjengelege som assosierde konstantar; innehald transaksjonstidestopp `25P04`, inaktiv-i-transaksjon-tidestopp `25P03`, lås ikkje tilgjengeleg `55P03`, inaktiv sesjonstidestopp `57P05`, mislukka transaksjon `25P02`, deadlock `40P01`, og operasjon ikkje tillaten i aktiv transaksjon `25001`.
- `FieldDescription`: kolonnenamn, tabell-OID, attributtnummer, type-OID, breidd, typemodifikator og format; `new_array` produserer ei eindimensjonal arraysøyle, og returnerer `None` når elementtypen ikkje har noko array-OID.

### Koding og grenser

- `WireBuf`: grensesnitt for kodingsmål; `Vec<u8>` er standardimplementasjonen; nettverkslaget kan implementere det for poola sendebuffar for å skrive meldingar direkte i bufferen.
- `MAX_FRAME_LEN`: standard rammegrense på 64 MiB per ramma; erklært lengd som overstig denne grensen, blir avvist.
- `MAX_UNAUTH_FRAME_LEN`: rammegrense på 16 KiB før autentiseringa er fullført, for å hindre at tilkoplingar utan autentisering kan forsterke bufferbruk.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: øvre grenser for parametertal, tal på resultatsøyler og tal på arrayelement.
- `MAX_SASL_METHOD`: øvre grense for talet på SASL-mekanisme som annonserast i éin autentiseringsforespurnad.
- `MAX_STARTUP_PACKET_LEN`: Maksimal pakkestorleik ved oppstart, samsvarar med 10000 byte i PostgreSQL.

### Type-OID-er og Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: samla kartlegging mellom skalar- og array-OID-er, direkte gjenbruk av `anydb_pg_err::OidMap` og `SqlType` utan å halde ei duplikat array-OID-tabell; `typlen` dekkjer fastbreiddstypar, `cstring` er `-2`, `vector` er variabel lengd.
- `DynamicOidMap`: lærar dynamiske OID-er frå utgjevaren basert på `Type ('Y')` i replikasjonsstraumen; støttar søk i begge retningar etter OID eller typenamn for `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` og `vector`.
- `encode_datum_text`, `encode_datum_binary`: heiltal skrivast via `itoa` og flyttal via `zmij` direkte til utdata-bufferen.
- `encode_datum_typed`: skil tektprefikset og det binære `is_cidr`-flagget mellom `inet` og `cidr` basert på kolonnetypen; legg til ei `+00`-forskyving til `timestamptz`-tekst.
- `DecodeBuf`: tekst- og binærdekoding; tekst- og bytestrengar lånast frå inndataen, medan `numeric`, eskapert `bytea`, `vector` og binær `varbit` lånast frå ein intern gubbe.
- Dekkar `bool`, alle heiltalsbreiddar, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` og `numeric`.
- `pg_lsn` dekoderast til `Uint8` og `varbit`-tekst dekoderast til `Text`; ingen av dei har ei dedikert variant i `Datum`.
- `infinity` for `timestamp` og flerdimensjonale array er utanfor det `Datum` kan uttrykkje; ei `Unsupported`-feil blir returnert.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: tekst- og binærformat for eindimensjonale array, der kvart element koderast etter den erklærde typen.
- `encode_record_binary`, `decode_record_binary`: binær feltsekvens for ein anonym samansett `record` (OID 2249); feltpakkar blir bevarte som dei er etter den respektive typen, og arrayar som `text[]` kan vere nestet.
- `encode_record_array_binary`, `decode_record_array_binary`: binær tur-retur for `_record`-array (OID 2287); arrayhova og lengda på kvart element blir tolkja jevnt via ei faststorleiks-struct.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` faststorleiks-structs med big-endian `I32`/`U32`; prefixar for array og samansette record skjers ikkje lenger manuelt med byteavstand.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standard OID-konstantar for `record`, `_record` og `unknown`; `unknown`-parameterar blir bundne som tekst i både tekst- og binærformat.

### SCRAM og MD5

- `ServerSecret`: parsere, generere og sende ut `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Både klient og tenar bruker SASLprep (RFC 4013) på passordet før PBKDF2; dersom normalisering ikkje er mogleg, fell ein tilbake på rå bytear, i samsvar med PostgreSQL.
- `ServerExchange`: tretrigga tenarsidehåndskjeling; `client_first` returnerer `server-first-message`, `client_final` verifierer beviset og returnerer `server-final-message`.
- `ClientExchange`: klient-sida håndskjeling; `first`, `final_message`, `verify_server_final`.
- `md5_password`: produserer den utgåande PostgreSQL-responsa `md5(md5(password || user) || salt)`.

### Logisk replikasjon

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`), og `HotStandbyFeedback` (`'h'`) i ein `CopyBoth`-straum; koderinga utelèt den ytre `CopyData`-markøren, og `parse` tek òg imot lasta.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, i tillegg til v2-streamingtransaksjonar, v3 `BeginPrepare ('b')`/tofas, og v4-utvida `StreamAbort`; `Prepare` og `StreamPrepare` deler same oppbygging, begge byrjar med `flag`. Frå v2 og framover plasserer streamingtransaksjonar `xid` umiddelbart etter `Message`/`Type`/`Relation`-markørbyte, og `parse_in_stream` er tilgjengeleg.
- `PgOutputVersion`: `V1` til `V4`; `StreamAbort` bær berre `xid` og `subxid` i v2/v3, v4 legg til `abort_lsn` og `abort_time`; kodering og avkodering vel strengt oppbygginga per versjon.
- `TupleData`, `TupleValue`, `OldTuple`: lån utan kopiering av rammebyte for dei fire kolonneverditypane `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: vising og tolking av `X/YYYYYYYY` i heksadesimalt; `PG_EPOCH_UNIX_MICRO` og `PG_EPOCH_UNIX_DAY` gir avvik frå epoke 2000-01-01.

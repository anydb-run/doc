# anydb_pg_proto

En ren Rust-implementasjon av PostgreSQL v3-protokollens kodere og avkoder: meldinger for frontend og backend, toveis SCRAM-SHA-256-håndtrykk, tekst- og binærformater koblet til `anydb_base::Datum`, samt `CopyBoth` og `pgoutput` v1–v4 for logisk replikering.

Ingen avhengighet av en asynkron kjøretid, og ingen socket holdes. Meldinger låner direkte de mottatte byteene; ved kodning skrives det til en `WireBuf` som anropende kode implementerer. Nettverkslaget kan skrive direkte til bufrerte sendeblokker og fylle inn firebyteslengden på stedet. Fragmentering og sammenføyning av pakker håndteres av nettverkslaget; denne crate-en validerer bare antall byte per ramme og antall parametere.

OID-er for `Parse`-parametere i utvidede spørringer samt verdier og formatkoder for `Bind`-parametere lagres direkte inline når mengden er vanlig (8 parametere og 2 formatkoder). Ingen ekstra heap-minne allokeres for disse listene per melding; bare når inline-kapasiteten overskrides, går man over til heap.

Under oppstart støttes versjonene v3.0 til v3.2: nøkellengden i `CancelRequest` og `BackendKeyData` tolkes ut fra den faktiske lengden; v3.2 kan bære nøkler på 4 til 256 byte. `PG19_PARAMETER_STATUS` oppgir standardparametrene som skal sendes tilbake etter at PG 19-oppstarten er fullført.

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
  // Oppstartsparametere lånes fra en builder og må holdes gyldige til kodningen er ferdig
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Spørring og Sync er to sammenhengende meldinger; parseren henter dem sekvensielt fra samme byteområde
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Utvidede heltall bruker faste OID-er og big-endian-binærformat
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

Avkodingsresultatet låner inndataene, så den forrige meldingen må forkastes før neste parsing.

### Autentisering

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // I en faktisk driftssetting hentes verifieren fra pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // En fast nonce gjør det enklere å reprodusere; serveren kan i stedet bruke ServerExchange::random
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

## Grensesnitt

### Oppstart og frontend

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` i `CancelRequest` er et lånt slice med en lengdebegrensning på 4 til 256 byte. Oppstartsparametrene tilbyr tilgangere for `user`, `database`, `options` og `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokollversjonsnumre; `SslRequest { direct }` markerer en direkte TLS-tilkobling der første byte er TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: oppstartsparametere for PG 19.
- `StartupParamBuilder`: bygger sammen parameterpar på formen `name\0value`; `StartupParam` låner deres byteiterasjon.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: velger om den delte `p`-merkingen skal tolkes som klartekst-/MD5-passord eller som et SASL-svar.

### Backend

- `BeMessage`: alle `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: alle feltene `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE på fem byte; vanlige tilstander tilbys som assosierte konstanter. Blant dem er transaksjonstidout `25P04`, inaktiv transaksjonstidout `25P03`, utilgjengelig lås `55P03`, inaktiv øktstidout `57P05`, feilslått transaksjon `25P02`, dødelås `40P01` og operasjoner deaktivert i aktiv transaksjon `25001`.
- `FieldDescription`: kolonnenavn, tabell-OID, attributtnummer, type-OID, bredde, typemodifikator og format; `new_array` genererer en endimensjonal arraykolonne og returnerer `None` når elementtypen ikke har en array-OID.

### Kodning og begrensninger

- `WireBuf`: grensesnitt for kodningsmål; `Vec<u8>` er standardimplementasjonen. Nettverkslaget kan implementere det for bufrerte sendeblokker, slik at meldinger skrives direkte til dem.
- `MAX_FRAME_LEN`: standard øvre grense for en enkelt ramme er 64 MiB; lengder som overstiger denne grensen, avvises.
- `MAX_UNAUTH_FRAME_LEN`: øvre grense for en enkelt ramme før autentisering er fullført er 16 KiB, for å unngå at ubautentiserte forbindelser blåser opp bufreren.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: øvre grenser for antall parametere, resultatkolonner og arrayelementer.
- `MAX_SASL_METHOD`: øvre grense for antallet SASL-mekanismer som kan oppgis i én autentiseringsforespørsel.
- `MAX_STARTUP_PACKET_LEN`: øvre grense for oppstartspakker, i samsvar med PostgreSQLs 10000 byte.

### Type OID og Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: enhetlig kartlegging mellom skalar- og array-OIDer, som gjenbruker direkte `anydb_pg_err::OidMap` og `SqlType` uten å opprettholde en duplisert tabell over array-OIDer; `typlen` dekker faste lengdetyper, `cstring` er `-2`, og `vector` er variabel lengde.
- `DynamicOidMap`: lærer utgivelsessidens dynamiske OIDer fra `Type ('Y')` i kopieringsstrømmen, og utfører toveis oppslag etter OID eller typenavn for `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` og `vector`.
- `encode_datum_text`, `encode_datum_binary`: heltall skrives direkte til utdatabufferen med `itoa`, og flyttall med `zmij`.
- `encode_datum_typed`: skiller tekstprefikser og binære `is_cidr`-flagg for `inet` og `cidr` basert på kolonnetypen; for `timestamptz` legges offseten `+00` til teksten.
- `DecodeBuf`: tekst- og binærdekoding; tekst og bytestrenger låner fra inndata, mens `numeric`, escaped `bytea`, `vector` og binær `varbit` låner fra en intern buffer.
- Dekker `bool`, alle heltallsbredder, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` og `numeric`.
- `pg_lsn` dekodes til `Uint8`, og tekstdekoding av `varbit` gir `Text`; ingen av dem har egne varianter i `Datum`.
- `timestamp`-verdier som `infinity` og flerdimensjonale arrayer ligger utenfor hva `Datum` kan representere, og returnerer feilen `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: tekst- og binærformater for endimensjonale arrayer, der hvert element kodes i henhold til sin deklarerte type.
- `encode_record_binary`, `decode_record_binary`: binær sekvens av felt for anonyme sammensatte `record`-typer (OID 2249); feltlasten beholdes uendret i sin egen type, og arrayer som `text[]` kan nestes.
- `encode_record_array_binary`, `decode_record_array_binary`: binær overgang av `_record`-arrayer (OID 2287), der arrayhodet og lengden til hvert element analyseres enhetlig av en struktur med fast lengde.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-strukturer med fast lengde som bruker big-endian `I32`/`U32`; prefikser for arrayer og sammensatte poster skilles ikke lenger manuelt ved byteoffseter.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standard-OID-konstanter for `record`, `_record` og `unknown`; `unknown`-parametere bindes som tekst i både tekst- og binærformat.

### SCRAM og MD5

- `ServerSecret`: analyserer, genererer og skriver ut `SCRAM-SHA-256$<iterasjoner>:<salt>$<StoredKey>:<ServerKey>`.
- Klienten og serveren anvender SASLprep (RFC 4013) på passordet før PBKDF2; dersom normalisering ikke er mulig, faller tilbake til de opprinnelige byteene, i samsvar med PostgreSQL.
- `ServerExchange`: serverens tretrinnshåndtrykk; `client_first` returnerer `server-first-message`, og `client_final` validerer beviset og returnerer `server-final-message`.
- `ClientExchange`: klientens håndtrykk; `first`, `final_message`, `verify_server_final`.
- `md5_password`: genererer PostgreSQLs eldre `md5(md5(password || user) || salt)`-respons.

### Logisk replikering

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) og `HotStandbyFeedback` (`'h'`) i `CopyBoth`-strømmer; ved koding medfølger ikke det ytre `CopyData`-merket, og `parse` mottar tilsvarende nyttelast.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, samt strømmede transaksjoner i v2, `BeginPrepare ('b')`/to-fase-transaksjoner i v3 og `StreamAbort`-utvidelsen i v4; `Prepare` og `StreamPrepare` har identisk layout og begynner begge med `flag`. Fra v2 følger `xid` umiddelbart etter merkebyteene for strømmede transaksjoner i `Message`/`Type`/`Relation`, og `parse_in_stream` tilbys.
- `PgOutputVersion`: `V1` til `V4`; i v2/v3 inneholder `StreamAbort` bare `xid` og `subxid`, mens v4 legger til `abort_lsn` og `abort_time`. Koding og dekoding velger layouten strengt i henhold til versjonen.
- `TupleData`, `TupleValue`, `OldTuple`: de fire kolonneverdityperne `'n'`, `'u'`, `'t'`, `'b'` lånes nullkopierte fra rammens byte.
- `PgLsn`: sekstallvisning og -tolking av `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` og `PG_EPOCH_UNIX_DAY` angir epokeforskyvningen for 2000-01-01.

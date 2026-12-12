# anydb_pg_proto

Ein rein Rust-kodar/avkodar for PostgreSQL v3-protokollen: meldingar for frontend og backend, tovegs SCRAM-SHA-256-handhelsing, tekst- og binærformat kopla til `anydb_base::Datum`, samt koding/avkoding av `CopyBoth` og `pgoutput` v1–v4 som trengst for logisk replikering.

Krev ikkje noko asynkront køyremiljø og held ikkje på noka socket. Meldingane lånar bytea direkte frå det som er mottate; ved koding skriv ein til ein `WireBuf` som kallaren implementerer, og nettverkslaget kan skrive direkte til poola sendeblokker og fylle inn firebyte-lengda på staden. Fragmentering og samanføyde paketar handterast av nettverkslaget; denne crate-en sjekkar berre byteantalet per rammefelt og talet på parametrar.

OID-ar for parametrane i `Parse` i utvida spørringar, verdiar og formatkodar for `Bind`-parametrar blir, innanfor vanlege storleikar, lagde direkte inline (8 parametrar, 2 formatkodar); ingen melding allokerer haugminne separat for desse listene. Først når inline-kapasiteten blir overskriden, fell ein tilbake til haugen.

Oppstartsfasen støttar versjonane v3.0 til v3.2: nøkellengda i `CancelRequest` og `BackendKeyData` blir tolka ut frå lengda på tråden; v3.2 kan bere nøklar på 4 til 256 byte. `PG19_PARAMETER_STATUS` oppgjev standardparametrane som skal sendast tilbake etter at PG 19-starten er fullført.

## Bruk

### Meldingar og rammer

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Startparametrane lånar frå builderen og må halde seg gyldige fram til kodinga er ferdig
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Spørring og Sync er to samanhengande meldingar; parsaren hentar dei rekkjefølgje frå same byteblokk
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Utvida heiltal bruker fast OID og big-endian-binærformat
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

Avkodingsresultata lånar bytea frå inndataen, så den førre meldinga må kastast før neste parsingsrunde.

### Autentisering

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // I ein verkeleg driftsmiljø kjem verifieren frå pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Ein fast nonce gjer det lettare å reprodusere; tenaren kan i staden bruke ServerExchange::random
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

## Grensesnitt

### Oppstart og frontend

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` i `CancelRequest` er ein låna slice med lengdeavgrensing på 4 til 256 byte. Startparametrane tilbyr aksessarar for `user`, `database`, `options` og `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokollversjonsnummer; `SslRequest { direct }` markerer ei direkte TLS-tilkopling der den fyrste byteen straks er ein TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: oppstartsforhandlingsparametrar for PG 19.
- `StartupParamBuilder`: set saman parameterpar på forma `name\0value`; `StartupParam` lånar bytea frå denne og itererer over dei.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: vel om den delte `p`-merkinga skal tolkast som klartekst/MD5-passord eller som eit SASL-svar.

### Backend

- `BeMessage`: alle `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: fullstende felta `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: femteikns SQLSTATE; vanlege tilstandar blir oppførte som tilhøyrande konstantar. Dette omfattar transaksjonsavløp `25P04`, avløp for inaktive transaksjonar `25P03`, utilgjengeleg lås `55P03`, avløp for inaktive økter `57P05`, mislykka transaksjon `25P02`, dødslås `40P01` og operasjonar som er deaktiverte i ein aktiv transaksjon `25001`.
- `FieldDescription`: kolonnenamn, tabell-OID, attributtnummer, type-OID, breidd, typemodifikator og format; `new_array` lagar ei eindimensjonal arraykolonne og returnerer `None` når elementtypen ikkje har noka array-OID.

### Koding og avgrensingar

- `WireBuf`: grensesnittet for koding; `Vec<u8>` er standardimplementeringa. Nettverkslaget kan implementere det for poola sendeblokker og dermed skrive meldingane direkte inn i sendeblokkene.
- `MAX_FRAME_LEN`: standard øvre grense for eitt rammefelt er 64 MiB; ein deklarert lengde over grensa blir avvist.
- `MAX_UNAUTH_FRAME_LEN`: øvre grense for eitt rammefelt før autentiseringa er fullført er 16 KiB, for å hindre at uautentiserte tilkoplingar oppblæser bufreren.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: øvre grenser for talet på parametrar, resultatkolonnar og arrayelement.
- `MAX_SASL_METHOD`: øvre grense for talet på SASL-mekanismane som blir kunngjorde i éin autentiseringsforespurnad.
- `MAX_STARTUP_PACKET_LEN`: øvre grense for oppstartspakkar, samsvarar med dei 10000 bytea i PostgreSQL.

### Type-OID-ar og Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ei samla kartlegging mellom skalar-OID-ar og array-OID-ar som gjenbrukar `anydb_pg_err::OidMap` og `SqlType` direkte, utan å halde ved ei duplisert tabell over array-OID-ar; `typlen` overskriv typar med fast lengd, `cstring` har verdien `-2`, medan `vector` har variabel lengd.
- `DynamicOidMap`: lærer seg dynamiske OID-ar frå utgjevarsida ut frå `Type ('Y')` i kopistrøyma, og søkjer tovegs etter `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` og `vector` ved hjelp av anten OID eller typenamn.
- `encode_datum_text`, `encode_datum_binary`: heiltal skrivast direkte ut i utdatabufferten med `itoa`, medan flyttal skrivast ut med `zmij`.
- `encode_datum_typed`: skil mellom tekstprefiksen og den binære `is_cidr`-flaggen for `inet` og `cidr` ut frå kolonnetypen; for `timestamptz` legg teksten til offseten `+00`.
- `DecodeBuf`: dekoderer tekst og binært format; tekst og bytestrengar lånar frå inndata, medan `numeric`, escaped `bytea`, `vector` og binær `varbit` lånar frå ein intern buffer.
- Overskriv `bool`, alle heiltalsbreidder, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` og `numeric`.
- `pg_lsn` dekodast til `Uint8`, medan tekstdekodert `varbit` blir til `Text`; ingen av dei har ein eigen variant i `Datum`.
- `infinity` for `timestamp` og fleirdimensjonale arrayar fell utanfor representasjonsområdet til `Datum` og gir feilen `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: tekst- og binærformat for eindimensjonale arrayar, der kvart element kodast ut frå den deklarerte typen.
- `encode_record_binary`, `decode_record_binary`: binær rekkjefølgje av felt for anonyme samansette typar av typen `record` (OID 2249); feltlasten blir halden uendra i samsvar med sin eigen type, og arrayar som `text[]` kan nørast.
- `encode_record_array_binary`, `decode_record_array_binary`: binær overføring fram og tilbake for arrayar av typen `_record` (OID 2287); arrayhovudet og lengda til kvart element blir tolka uniformt av ein struktur med fast lengd.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-strukturar med fast lengd som nyttar big-endian `I32`/`U32`; prefiksen for arrayar og samansette typar blir ikkje lenger skore ut manuelt ved hjelp av byteoffsetar.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standard OID-konstantar for `record`, `_record` og `unknown`; parametrar av typen `unknown` blir bundne som tekst både i tekst- og binærformat.

### SCRAM og MD5

- `ServerSecret`: tolkar, genererer og skriv ut `SCRAM-SHA-256$<iterasjonstal>:<salt>$<StoredKey>:<ServerKey>`.
- Klienten og tenaren nyttar SASLprep (RFC 4013) på passordet før PBKDF2; dersom passordet ikkje kan normaliserast, går dei tilbake til dei opphavlege bytea, i samsvar med PostgreSQL.
- `ServerExchange`: tretrinnshandskakinga på tenarsida; `client_first` returnerer `server-first-message`, medan `client_final` verifiserer beviset og returnerer `server-final-message`.
- `ClientExchange`: handsakinga på klientsida; `first`, `final_message` og `verify_server_final`.
- `md5_password`: genererer det gamle PostgreSQL-svaret `md5(md5(password || user) || salt)`.

### Logisk replikering

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) og `HotStandbyFeedback` (`'h'`) i `CopyBoth`-strøymar; under koding blir ikkje det ytre `CopyData`-merket teke med, og `parse` tek òg imot berre nyttelasten.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, samt transaksjonar i strøymingsmodus for v2, `BeginPrepare ('b')`/tofasekommisjonering for v3 og `StreamAbort`-utvidinga for v4; `Prepare` og `StreamPrepare` har same oppbygging og byrjar begge med `flag`. Frå v2 og framover kjem `xid` rett etter merkebytea for `Message`/`Type`/`Relation` i transaksjonar i strøymingsmodus, og `parse_in_stream` blir òg tilgjengeleg.
- `PgOutputVersion`: `V1` til `V4`; i v2/v3 inneheld `StreamAbort` berre `xid` og `subxid`, medan v4 legg til `abort_lsn` og `abort_time`. Koding og dekoding følgjer layouten for den valde versjonen strengt.
- `TupleData`, `TupleValue`, `OldTuple`: Dei fire kolonneverditypane `'n'`, `'u'`, `'t'`, `'b'` låner byte frå ramma utan kopiering.
- `PgLsn`: vising og fortolking av `X/YYYYYYYY` i heksadesimalt; `PG_EPOCH_UNIX_MICRO` og `PG_EPOCH_UNIX_DAY` oppgjev forskyvinga frå epoken 2000-01-01.

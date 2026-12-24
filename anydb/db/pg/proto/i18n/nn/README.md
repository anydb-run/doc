# anydb_pg_proto

Rein Rust-implementasjon av PostgreSQL v3-wire-protokoll sin kodek: støttar meldingar frå framsida og bakenda, toveisk SCRAM-SHA-256-helsing, tekst- og binærformat som er interoperative med `anydb_base::Datum`, samt `CopyBoth` og `pgoutput` v1–v4-kodekar for logisk replisering.

Ingen avhengig av asynkront køyingsmiljø; eigar ikkje sokkelen. Meldingar lånar direkte mottatte byte; koding skriv til `WireBuf` som kalleren implementerar, og nettverkslaget kan skrive det direkte i poola sendebufar og fylla inn firebytes lengdefelt på staden. Rammering og samanslåing handterer nettverkslaget; denne crate-en skaljerer berre byteantalet og parametertalet for kvar ramme.

For utvida spørjingar er OID-ar for `Parse`-parametern, verdiar og formatkoder for `Bind`-parametern lagre inline for vanlege storleikar (8 parametrar, 2 formatkoder); desse listene gjer ikkje pilleallokering per melding. Pilleallokering skuldast berre når den inline kapasiteten er overskriden.

Oppstartsfase understøttar v3.0 til v3.2: nøkkellengd for `CancelRequest` og `BackendKeyData` er utleita frå wire-lengd, v3.2 kan bera nøklar frå 4 til 256 byte. `PG19_PARAMETER_STATUS` listar standardparametrar som serveren skal rapportere etter at PG 19-oppstart er fullført.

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
  // Oppstartsparametrar er lånte frå byggeren; må vere i live inntil kodinga er fullført
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query og Sync er to nabomeldingar; analysatoren trekkjer dei ut i rekkefølge frå same byte-slice
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Utvida heiltal bruker fast OID og stor-endian binærformat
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

Dekodede resultat er lånte frå inngangsbyte, derfor må førre melding kassast før neste parsing.

### Autentisering

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // I produksjon kjem validatoren frå pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Fast nonce sikrar reproduksjon; serveren kan skifte til ServerExchange::random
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

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` i `CancelRequest` er eit lånt snitt, lengd avgrensa til 4–256 byte. Oppstartsparametrar oppålar tilgangsmetodar for `user`, `database`, `options` og `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokollversjonsnummer; `SslRequest { direct }` markerar direkte TLS-tilkopling, fyrste byte er TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 oppstartsnegoiseringsparametrar.
- `StartupParamBuilder`: konkatnerer `name\0value`-parametarpar; `StartupParam` lånar byte-iterator frå det.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: bestemmer om den felles `p`-markeringa skal tolkast som klarskrift/MD5-løynord eller SASL-svar.

### Bakdel

- `BeMessage`: inneheld alle `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: fullstendige `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`-felt.
- `SqlState`: fembytes SQLSTATE; vanlege vilkår er tilgjengelege som tilknytte konstantar; inkludert transaksjonstidut `25P04`, inaktiv transaksjonstidut `25P03`, lås utilgjengeleg `55P03`, inaktiv sessjonstidut `57P05`, transaksjonssvik `25P02`, deadlock `40P01`, og operasjonar forbodne i aktiv transaksjon `25001`.
- `FieldDescription`: kolonnenamn, bord-OID, attributt-nr., type-OID, breidd, typemodifikator og format; `new_array` lagar ein eindimensjonal array-kolonne, og gjev `None` når elementtypen ikkje har ein array-OID.

### Koding og grenser

- `WireBuf`: koding-målflate; `Vec<u8>` er standardimplementasjon; nettverkslaget kan implementere dette grensesnittet for poola sendebufar, og skrive meldingar direkte i bufferen.
- `MAX_FRAME_LEN`: standardgrense per ramme 64 MiB; erklært lengd over denne grensa blir avvist.
- `MAX_UNAUTH_FRAME_LEN`: ramme-grense før autentisering er fullført, 16 KiB, hindrar tilkoplingar utan autentisering i å auke bufferbruk.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: grenser for parametartal, resultatkolonnatal og array-elementtal.
- `MAX_SASL_METHOD`: maksimalt tal SASL-mekanismar som blir annonserte ved éin autentiseringsforespurning.
- `MAX_STARTUP_PACKET_LEN`: maksimal oppstartspakke-storleik, i samsvar med PostgreSQL sine 10000 byte.

### Type-OID-er og Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: samla avbikring mellom skalar- og array-OID-ar, nyttar direkte `anydb_pg_err::OidMap` og `SqlType` utan å halda ei duplicert array-OID-tabel; `typlen` dekkjer fastlengde-typar, `cstring` er `-2`, `vector` er av variabel lengd.
- `DynamicOidMap`: Lær dynamiske OID-ar frå publiseraren basert på `Type ('Y')` i kopieringsstraumen; støttar tovegs oppslag etter OID eller typenamn for `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` og `vector`.
- `encode_datum_text`, `encode_datum_binary`: Heltal skrivast direkte ut i utdatabufferten med `itoa`, medan flyttal skrivast ut med `zmij`.
- `encode_datum_typed`: Skil mellom tekstprefiksen til `inet` og `cidr` og den binære `is_cidr`-flaggen ut frå kolonnetypen; legg til offseten `+00` til tekstrepresentasjonen av `timestamptz`.
- `DecodeBuf`: Dekodar tekst og binært data; tekst og bytestrengar lånast frå inndata, medan `numeric`, utskilta `bytea`, `vector` og binær `varbit` lånast frå ein intern buffer.
- Dekkjer `bool`, alle heiltalsbreiddene, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` og `numeric`.
- `pg_lsn` dekodast til `Uint8`, medan tekstrepresentasjonen av `varbit` dekodast til `Text`; ingen av dei har ein eigen variant i `Datum`.
- `infinity`-verdien for `timestamp` og fleirdimensjonale arrayar ligg utanfor det som kan uttrykkjast med `Datum`; det blir då returnert ein `Unsupported`-feil.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Tekst- og binærformat for eindimensjonale arrayar, der kvart element blir kodet etter den deklarerte typen.
- `encode_record_binary`, `decode_record_binary`: Binær rekkjefølgje av felt for den anonyme, samansette typen `record` (OID 2249); lasta til kvart felt blir halden uendra etter typen, og arrayar som `text[]` kan vere fletta inn.
- `encode_record_array_binary`, `decode_record_array_binary`: Binær omvandling for `_record`-arrayar (OID 2287); både arrayhovudet og lengda til kvart element blir tolka uniformt med strukturar av fast storleik.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-strukturar av fast storleik som nyttar stor-endian `I32`/`U32`; prefiksen for arrayar og samansette postar blir ikkje lenger skore ut manuelt med byteoffsetar.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Standard OID-konstantar for `record`, `_record` og `unknown`; parametaren `unknown` er bunden til tekst i både tekst- og binærformat.

### SCRAM og MD5

- `ServerSecret`: Tolkar, genererer og skriv ut `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Både klienten og tenaren normaliserer passordet med SASLprep (RFC 4013) før PBKDF2 blir køyrd; dersom normalisering ikkje lukkast, blir det opphavlege byteinnhaldet brukt, i samsvar med åtferda til PostgreSQL.
- `ServerExchange`: Trestegs handtering på tenarsida; `client_first` returnerer `server-first-message`, medan `client_final` verifiserer beviset og returnerer `server-final-message`.
- `ClientExchange`: klient-sida håndskjeling; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Genererer det gamle PostgreSQL-svaret `md5(md5(password || user) || salt)`.

### Logisk replikasjon

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) og `HotStandbyFeedback` (`'h'`) i `CopyBoth`-straumen; ved koding blir det ytre `CopyData`-merket laten att, og `parse` godtek òg denne nyttelasten.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, i tillegg til straumtransaksjonar i v2, `BeginPrepare ('b')`/tofaseinnlevering i v3 og `StreamAbort` som er utvida i v4; `Prepare` og `StreamPrepare` deler same oppbygging og byrjar begge med `flag`. Frå v2 og framover ligg `xid` rett etter merkebytea for `Message`/`Type`/`Relation` i straumtransaksjonar, og `parse_in_stream` blir tilgjengeleg.
- `PgOutputVersion`: `V1` til `V4`; `StreamAbort` ber berre `xid` og `subxid` i v2/v3, medan v4 legg til `abort_lsn` og `abort_time`; koding og dekoding vel oppbygginga strengt ut frå versjonen.
- `TupleData`, `TupleValue`, `OldTuple`: Lånar bytea i rammene for dei fire kolonneverdi-typane `'n'`, `'u'`, `'t'` og `'b'` ved zero-copy.
- `PgLsn`: Tek imot og tolkar heksadesimal vising på formatet `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` og `PG_EPOCH_UNIX_DAY` oppgjev offseten relativt til epoken 2000-01-01.

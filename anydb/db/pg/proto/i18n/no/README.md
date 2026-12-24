# anydb_pg_proto

En ren Rust-implementasjon av ein koder/avkoder for PostgreSQL v3-trådtypeprotokollen: støtter klient- og servermeldingar, toveis SCRAM-SHA-256-håndtrykk, tekst- og binærformater som samhandlar med `anydb_base::Datum`, samt `CopyBoth`- og `pgoutput` v1–v4-kodere/avkodere for logisk replikering.

Ingen avhengingar til asynkront køyremiljø, og overtek ikkje eierskapet over sokkelen. Meldingar lånar bytea direkte frå mottake data; ved koding skriv ein til en `WireBuf` som kallaren implementerer, slik at nettverkslaget kan skrive direkte til ein puljet sendebuffer og fylle inn det firebytes lange lengdefeltet på plass. Rammeverking og samanslåing handterast av nettverkslaget; denne crate-en validerer berre byteantalet og parameterantalet for kvar ramme.

For utvida spørjingar blir parameter-OID-ane i `Parse`, parameterverdiane og formatkodane i `Bind` lagre inline for vanlege storleikar (8 parametrar, 2 formatkodar); desse listene får ikkje heapallokering for kvar melding. Heapallokering blir berre utløyst når den inline-kapasiteten blir overskriden.

Oppstartsfasen støttar v3.0 til v3.2: nøkkellengda i `CancelRequest` og `BackendKeyData` blir utleid frå lengda på tråden, og v3.2 kan bære nøklar på 4 til 256 byte. `PG19_PARAMETER_STATUS` listar standardparametrane serveren skal rapportere etter at oppstart av PG 19 er fullført.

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
  // Oppstartsparametrane lånast frå builder-en; dei må halde seg i live inntil kodinga er fullført
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query og Sync er to nabomeldingar; parsaren uttrekk dei sekvensielt frå same byteslice
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Utvida heiltal bruker fast OID og big-endian binærformat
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

Avkodingsresultata lånar frå inndata-bytea, slik at den førre meldinga må kastast før neste paring.

### Autentisering

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // I produksjon kjem valideraren frå pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Ein fast nonce sikrar reproducerbarheit; serveren kan bytte til ServerExchange::random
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

### Oppstart og front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` i `CancelRequest` er ein lånt slice med lengdsgrens på 4 til 256 byte. Oppstartsparametrane oppklarar aksessarar for `user`, `database`, `options` og `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokollversjonsnummer; `SslRequest { direct }` markerer ein direkte TLS-tilkopling der den første byteen er TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 oppstartsforhandlingsparametere.
- `StartupParamBuilder`: set saman parameterpar på forma `name\0value`; `StartupParam` lånar byte-iterator-en frå denne.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: avgjer om den delte `p`-markøren skal tolkast som eit klartekst- eller MD5-passord, eller som eit SASL-svar.

### Back-end

- `BeMessage`: omfattar alle `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone` og `CopyFail`.
- `ErrorResponse`: fullstendig dekkjing av `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`-felta.
- `SqlState`: femteiknars SQLSTATE; vanlege tilstandar blir levert som tilknytte konstantar; omfattar transaksjonsavløp `25P04`, avløp for inaktive transaksjonar `25P03`, utilgjengeleg lås `55P03`, avløp for inaktive økter `57P05`, transaksjonsfeil `25P02`, dødslås `40P01` og operasjonar som er forbodne i ein aktiv transaksjon `25001`.
- `FieldDescription`: kolonnenamn, tabell-OID, attributtnummer, type-OID, breidde, typemodifikator og format; `new_array` genererer ein eindimensjonal arraykolonne og returnerer `None` dersom elementtypen ikkje har noka array-OID.

### Koding og begrensninger

- `WireBuf`: grensesnittet for kodingsmålet; `Vec<u8>` er standardimplementasjonen; nettverkslaget kan implementere grensesnittet for ein puljet sendebuffer, slik at meldingar skrivast direkte til bufferen.
- `MAX_FRAME_LEN`: standardøvre grense på 64 MiB per ramme; deklarte lengder som overskrider denne grensa blir avviste.
- `MAX_UNAUTH_FRAME_LEN`: øvre grense på 16 KiB per ramme før autentiseringa er fullført, for å hindre at uautentiserte tilkoplingar forstørrer bufferbruken.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: øvre grenser for høvesvis parameterantal, antal resultatkolonnar og antal arrayelement.
- `MAX_SASL_METHOD`: øvre grense for antal SASL-mekanismane som kunngjerast i éin autentiseringsforespurnad.
- `MAX_STARTUP_PACKET_LEN`: maksimal storleik på oppstartspakken, samsvarande med PostgreSQL-grensa på 10000 byte.

### Type-OID-er og Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ein uniform kartlegging mellom skalar- og array-OID-ar som gjenbrukar `anydb_pg_err::OidMap` og `SqlType` direkte, utan at ein treng å halde ved eiga array-OID-tabell; `typlen` dekkjer fastlengde-typar, `cstring` er `-2` og `vector` er variabel lengd.
- `DynamicOidMap`: Lærer dynamiske OID-er fra utgiveren basert på `Type ('Y')` i replikasjonsstrømmen; støtter toveis oppslag av `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` og `vector` etter OID eller typenavn.
- `encode_datum_text`, `encode_datum_binary`: Heltall skrives direkte til utdatasjippet via `itoa`, flyttall via `zmij`.
- `encode_datum_typed`: Skiller mellom tekstprefiks og binær `is_cidr`-flagg for `inet` og `cidr` basert på kolonnetype; legger til `+00`-forskyvning for `timestamptz`-tekst.
- `DecodeBuf`: Tekst- og binærdekoding; tekst og bytekjeder lånes fra inndata, mens `numeric`, eskapet `bytea`, `vector` og binær `varbit` lånes fra indre buffer.
- Omfatter `bool`, alle heltallsbredder, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` og `numeric`.
- `pg_lsn` dekodes til `Uint8`, `varbit`-tekst dekodes til `Text`; begge har ingen dedikert variasjon i `Datum`.
- `timestamp` sine `infinity` og multidimensjonale arrayer ligger utenfor `Datum`s representerbare rekkevidde; vil returnere `Unsupported`-feil.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Tekst- og binærformat for éndimensjonale arrayer, der hvert element kodes etter sin erklærte type.
- `encode_record_binary`, `decode_record_binary`: Binær felfølge for den anonyme sammensatte typen `record` (OID 2249); feltlast beholdes som den er etter type, og arrayer som `text[]` kan nestes.
- `encode_record_array_binary`, `decode_record_array_binary`: Binær rundtur for `_record`-array (OID 2287); arrayhode og lengde for hvert element analyseres enhetlig via faststørrelses strukturer.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: Faststørrelses `zerocopy`-strukturer som bruker store ende `I32`/`U32`; prefiks for arrayer og sammensatte recorder klippes ikke lenger manuelt via byteforskyvninger.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Standard OID-konstanter for `record`, `_record` og `unknown`; `unknown`-parametere bindes som tekst i både tekst- og binærformat.

### SCRAM og MD5

- `ServerSecret`: Parser, genererer og skriver ut `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Både klient og server normaliserer passordet med SASLprep (RFC 4013) før PBKDF2 kjører; hvis normalisering ikke lykkes, faller de tilbake til råe byte, i samsvar med PostgreSQLs atferd.
- `ServerExchange`: Trett-trinns serverhåndtrykk; `client_first` returnerer `server-first-message`, `client_final` verifiserer beviset og returnerer `server-final-message`.
- `ClientExchange`: Håndtrykk på klienten; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Genererer respons for eldre PostgreSQLs `md5(md5(password || user) || salt)`.

### Logisk replikasjon

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) og `HotStandbyFeedback` (`'h'`) på `CopyBoth`-strømmen; ved koding utelater den ytre `CopyData`-markør, og `parse` aksepterer også denne lasten.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, samt v2-streamende transaksjoner, v3 `BeginPrepare ('b')`/to-fasisk transaksjon og v4-utvidet `StreamAbort`; `Prepare` og `StreamPrepare` deler samme layout, begge starter med `flag`. Fra v2 plasseres `xid` umiddelbart etter `Message`/`Type`/`Relation`-markørbyte i streamende transaksjoner, og `parse_in_stream` er tilgjengelig.
- `PgOutputVersion`: Fra `V1` til `V4`; `StreamAbort` inneholder kun `xid` og `subxid` i v2/v3, v4 legger til `abort_lsn` og `abort_time`; koding og dekoding velger layout strengt etter versjon.
- `TupleData`, `TupleValue`, `OldTuple`: Null-kopiering-lån av rammebyte for de fire kolonnetytelsestypene `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: Heksadesimal visning og analyse av `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` og `PG_EPOCH_UNIX_DAY` gir forskyvninger i forhold til 2000-01-01-epoch.

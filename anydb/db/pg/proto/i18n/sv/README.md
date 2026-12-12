# anydb_pg_proto

En ren Rust-implementering av kodare och avkodare för PostgreSQL v3-trådnättsprotokollet: meddelanden för frontend och backend, dubbelriktad SCRAM-SHA-256-handskakning, text- och binärformat anslutna till `anydb_base::Datum`, samt kodning och avkodning av `CopyBoth` och `pgoutput` v1–v4 som krävs för logisk replikering.

Inga beroenden av asynkron körtidsmiljö, ingen socket hålls öppen. Meddelanden lånar direkt de mottagna byten; kodning skrivs till en `WireBuf` som anroparen implementerar, och nätverkslagret kan skriva direkt till poolade sändningsblock och fylla i fyra byte längd på plats. Fragmentering och ihopklistring hanteras av nätverkslagret; denna crate validerar endast byteantal per ram och antalet parametrar.

OID för `Parse`-parametrar i utökade frågor samt värden och formatkoder för `Bind`-parametrar lagras inline för vanliga storlekar (8 parametrar, 2 formatkoder); inget separat heap-minne allokeras per meddelande för dessa listor. Tillbakagång till heap sker endast när inline-kapaciteten överskrids.

Startfasen stöder v3.0 till v3.2: nyckellängden i `CancelRequest` och `BackendKeyData` tolkas utifrån trådnättslängden; v3.2 tillåter nycklar på 4 till 256 byte. `PG19_PARAMETER_STATUS` anger de standardparametrar som ska skickas tillbaka efter att PG 19-starten slutförts.

## Användning

### Meddelanden och ramar

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Startparametrar lånas från builder och måste förbli giltiga tills kodningen är klar
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query och Sync är två intilliggande meddelanden som parsern hämtar sekventiellt ur samma bytesträng
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Utökade heltal använder en fast OID och big-endian-binärt format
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

Se `examples/wire_round_trip.rs` för ett komplett exempel.

Avkodningsresultaten lånar från indata, så det föregående meddelandet måste släppas innan nästa parsning.

### Autentisering

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // I produktion hämtas verifieraren från pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // En fast nonce underlättar reproducerbarhet; servern kan istället använda ServerExchange::random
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

Se `examples/scram_handshake.rs` för ett komplett exempel.

## Gränssnitt

### Start och frontend

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` i `CancelRequest` är en lånad slice med längd mellan 4 och 256 byte. Startparametrarna tillhandahåller accessorer för `user`, `database`, `options` och `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokollversionsnummer; `SslRequest { direct }` markerar en direkt TLS-anslutning där den första byte är en TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: startförhandlingsparametrar för PG 19.
- `StartupParamBuilder`: hopförs parametpar i formatet `name\0value`; `StartupParam` lånar dess byteiteration.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: väljer om den delade `p`-markören ska tolkas som klartext-/MD5-lösenord eller som SASL-svar.

### Backend

- `BeMessage`: alla `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: kompletta fält `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: fem byte lång SQLSTATE; vanliga villkor tillhandahålls som relaterade konstanter, däribland transaktionstidsöverskridande `25P04`, tidsöverskridande för inaktiva transaktioner `25P03`, lås ej tillgängligt `55P03`, tidsöverskridande för inaktiva sessioner `57P05`, misslyckad transaktion `25P02`, dödslås `40P01` samt inaktiverad operation inom aktiv transaktion `25001`.
- `FieldDescription`: kolumnnamn, tabell-OID, attributnummer, typ-OID, bredd, typmodifierare och format; `new_array` skapar en endimensionell arraykolumn och returnerar `None` om elementtypen saknar array-OID.

### Kodning och begränsningar

- `WireBuf`: kodmålssnitt; `Vec<u8>` är standardimplementeringen. Nätverkslagret kan implementera det för poolade sändningsblock, vilket gör att meddelanden kan skrivas direkt till sändningsblocken.
- `MAX_FRAME_LEN`: standardmässig övre gräns för en enskild ram är 64 MiB; en deklarerad längd som överskrider gränsen avvisas.
- `MAX_UNAUTH_FRAME_LEN`: övre gräns för en ram före slutförd autentisering är 16 KiB, för att undvika att obekräftade anslutningar blåser upp buffertar.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: övre gränser för antal parametrar, resultatkolumner respektive arrayelement.
- `MAX_SASL_METHOD`: övre gräns för antalet SASL-mekanismer som kan meddelas i en enskild autentiseringsförfrågan.
- `MAX_STARTUP_PACKET_LEN`: Övre gräns för startpaket, överensstämmande med PostgreSQL:s 10 000 byte.

### Typ OID och Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: Enhetlig mappning för skalära och array OID:er, återanvänder direkt `anydb_pg_err::OidMap` och `SqlType` utan att underhålla en separata array OID-tabell; `typlen` täcker fastbreddstyper, `cstring` är `-2`, `vector` är variabel längd.
- `DynamicOidMap`: Använder `Type ('Y')`-meddelanden i replikationsströmmen för att lära sig utgivarans dynamiska OID:er; tvåvägsuppslagning efter OID eller typnamn för `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` och `vector`.
- `encode_datum_text`, `encode_datum_binary`: Heltal skrivs direkt till utdatabufferten med `itoa`, flyttal med `zmij`.
- `encode_datum_typed`: Skiljer på textprefix och binära `is_cidr`-flaggor för `inet` respektive `cidr` efter kolumnens typ; vid text för `timestamptz` läggs `+00`-offset till.
- `DecodeBuf`: Text- och binäravkodning; text och bytestringar lånar från indata, medan `numeric`, escapeade `bytea`, `vector` och binär `varbit` lånar från intern buffert.
- Täcker `bool`, alla heltalsbredder, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` och `numeric`.
- `pg_lsn` avkodas till `Uint8`, `varbit` text avkodas till `Text`; inget av dem har en oberoende variant i `Datum`.
- `infinity` för `timestamp` och multidimensionella arrayer kan inte uttryckas i `Datum` och ger ett `Unsupported`-fel.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Text- och binäformat för en-dimensionella arrayer, kodning per element enligt deklarerad typ.
- `encode_record_binary`, `decode_record_binary`: Binär fältsekvens för anonym komposit `record` (OID 2249); fältenas last bevaras oförändrade i respektive typ, med möjlighet att nästla arrayer som `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: Binär roundtrip för `_record`-arrayer (OID 2287); arrayens header och längd för varje element parsas enhetligt via fastlängdsstrukturer.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy` fastlängdsstrukturer med storändade `I32`/`U32`; arrayers och komposit records prefix skärs inte längre manuellt efter byteavstånd.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Standard OID-konstanter för `record`, `_record` och `unknown`; `unknown`-parametrar bindas som text i både text- och binärformat.

### SCRAM och MD5

- `ServerSecret`: Parsar, genererar och skriver ut `SCRAM-SHA-256$<antal iterationer>:<salt>$<StoredKey>:<ServerKey>`.
- Klienten och servern tillämpar SASLprep (RFC 4013) på lösenordet före PBKDF2; vid omöjlig normalisering återskjuter till rådata, i enlighet med PostgreSQL.
- `ServerExchange`: Serverns tretaktshandskakning; `client_first` returnerar `server-first-message`, `client_final` verifierar beviset och returnerar `server-final-message`.
- `ClientExchange`: Klientens handskakning; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Genererar PostgreSQL:s äldre `md5(md5(password || user) || salt)`-svar.

### Logisk replikation

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) och `HotStandbyFeedback` (`'h'`) på `CopyBoth`-strömmen; kodning inkluderar inte yttre `CopyData`-markör, `parse` tar emot dess last på samma sätt.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, samt v2 strömtransaktioner, v3 `BeginPrepare ('b')`/tvåfas och v4 utökad `StreamAbort`; `Prepare` och `StreamPrepare` har samma layout och börjar båda med `flag`. Från v2 placeras `xid` omedelbart efter `Message`/`Type`/`Relation`-markörbyte för strömtransaktioner, och `parse_in_stream` tillhandahålls.
- `PgOutputVersion`: `V1` till `V4`; `StreamAbort` har i v2/v3 endast `xid` och `subxid`, v4 lägger till `abort_lsn` och `abort_time`; kodning och avkodning väljer strikt layout efter version.
- `TupleData`, `TupleValue`, `OldTuple`: de fyra kolumnvärdesklasserna `'n'`, `'u'`, `'t'`, `'b'` lånar rambyten via nollkopia.
- `PgLsn`: hexadecimal visning och parsning av `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` och `PG_EPOCH_UNIX_DAY` anger epokförskjutningen (2000-01-01).

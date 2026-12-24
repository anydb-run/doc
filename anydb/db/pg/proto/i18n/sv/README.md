# anydb_pg_proto

En helt i Rust implementerad kodare och avkodare för PostgreSQL v3 trådprotokollet: stöder både klient- och servermeddelanden, dubbelriktad SCRAM-SHA-256-handskakning, text- och binärformat som interagerar med `anydb_base::Datum`, samt kodare och avkodare för logisk replikering med `CopyBoth` och `pgoutput` v1–v4.

Inga beroenden av asynkrona körtidsmiljöer, och socketens äganderätt innehas inte. Meddelanden lånar direkt de mottagna byten; vid kodning skrivs data till den av anroparen implementerade `WireBuf`, och nätverkslagret kan skriva den direkt till en poolad sändningsbuffert och fylla i fyrabyteslängdsfältet på plats. Ramning och sammanslagning hanteras av nätverkslagret; denna crate validerar endast antalet bytes och parametrar i varje ram.

För utökade frågor lagras parametrarnas OID i `Parse` samt värden och formatkoder i `Bind` internt inom en vanlig storlek (8 parametrar, 2 formatkoder); dessa listor allokeras inte på heapen för varje meddelande. Heapallokering sker endast när den interna kapaciteten överskrids.

Startfasen stödjer v3.0 till v3.2: nyckellängden för `CancelRequest` och `BackendKeyData` tolkas från den angivna längden, och v3.2 kan bära nycklar på 4 till 256 bytes. `PG19_PARAMETER_STATUS` listar de standardparametrar som servern ska rapportera efter att PG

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
  // Startparametrar lånas från buildern; de måste leva kvar tills kodningen är klar
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query och Sync är två intill varandra liggande meddelanden; analysatorn extraherar dem sekventiellt från samma byteskära
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Utökade heltal använder fast OID och big-endian-binärformat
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

Avkodningsresultatet lånas från indata-byte, därför måste föregående meddelande kasseras innan nästa analys.

### Autentisering

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // I produktionsmiljöer hämtas verifierarna från pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // En fast nonce garanterar reproducerbarhet; servern kan byta till ServerExchange::random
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

## API

### Start och Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` i `CancelRequest` är en lånad skära med längd begränsad till 4–256 byte. Startparametrar exponerar åtkomstare för `user`, `database`, `options` och `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokollversionsnummer; `SslRequest { direct }` markerar en direkt TLS-anslutning vars första byte är TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 startförhandlingsparametrar.
- `StartupParamBuilder`: konkatenerar `name\0value`-parametrar; `StartupParam` lånar dess byte-itererare.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: avgör om den delade `p`-flaggan ska tolkas som klartext/MD5-lösenord eller SASL-svar.

### Back-End

- `BeMessage`: innehåller alla `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: kompletta fälten `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: fem
- `FieldDescription`: kolumnnamn, tabell-OID, attributnummer, typ-OID, bredd, typmodifierare och format; `new_array` skapar en eindimensionell arraykolumn och returnerar `None` om elementtypen saknar array-OID.

### Kodning och gränsvärden

- `WireBuf`: målggränssnitt för kodning; `Vec<u8>` är standardimplementationen; nätverksskiktet kan implementera gränssnittet för en poolad sändbuffert och skriva meddelanden direkt till bufferten.
- `MAX_FRAME_LEN`: standardvärde för maximal ramstorlek är 64 MiB per ram; tillkännaget längd som överstiger denna gräns avvisas.
- `MAX_UNAUTH_FRAME_LEN`: maximal ramstorlek på 16 KiB innan inloggningen är slutförd, för att förhindra att oautentiserade anslutningar förstör buffertanvändningen.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: maxgränser för antal parametrar, antal resultatkolumner respektive antal arrayelement.
- `MAX_SASL_METHOD`: maximalt antal tillkännaget SASL-mekanismer i en enskild inloggningsbegäran.
- `MAX_STARTUP_PACKET_LEN`: maximal storlek för startpaket, överensstämmande med PostgreSQL:s 10 000 byte.

### Typ-OIDs och Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: enhetlig mappning mellan skalära och array-OID:er; `anydb_pg_err::OidMap` och `SqlType` återanvänds direkt utan upprätthållande av dubbla array-OID-tabeller; `typlen` täcker fastlängda typer, `cstring` har värdet `-2` och `vector` är variabellängd.
- `DynamicOidMap`: Lär sig dynamiska OID från publiceraren baserat på `Type ('Y')` i kopieringsflödet; stöder tvåvägsökning för `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` och `vector` antingen via OID eller typnamn.
- `encode_datum_text`, `encode_datum_binary`: Heltal skrivs direkt till utdatabufferten med `itoa`, och flyttal med `zmij`.
- `encode_datum_typed`: Skiljer åt textprefixet för `inet` respektive `cidr` samt den binära `is_cidr`-flaggan baserat på kolumnens typ; lägger till offseten `+00` till texten för `timestamptz`.
- `DecodeBuf`: Avkodar text och binärt format; text och bytesträngar lånas från indata, medan `numeric`, eskaperad `bytea`, `vector` och binär `varbit` lånas från en intern buffert.
- Omfattar `bool`, alla heltalsbredder, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` samt `numeric`.
- `pg_lsn` avkodar till `Uint8` och texten för `varbit` avkodar till `Text`; ingen av dem har en egen variant i `Datum`.
- `timestamp`-värdet `infinity` samt flerdimensionella arrayer ligger utanför vad `Datum` kan representera; ett `Unsupported`-fel returneras.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Text- och binära format för endimensionella arrayer, där varje element kodas separat enligt sin deklarerade typ.
- `encode_record_binary`, `decode_record_binary`: Binär sekvens av fält för den anonyma sammansatta typen `record` (OID 2249); varje fälts nyttolast bevaras oförändrad enligt sin typ, och arrayer som `text[]` kan nästlas.
- `encode_record_array_binary`, `decode_record_array_binary`: Binär in- och utkodning av `_record`-arrayer (OID 2287); både arrayhuvudet och längden för varje element tolkas enhetligt med hjälp av strukturer med fast storlek.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-strukturer med fast storlek som använder big-endian `I32`/`U32`; prefix för arrayer och sammansatta poster behöver inte längre delas manuellt med byteoffsetar.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Standardkonstanter för OID till `record`, `_record` och `unknown`; parametern `unknown` binds till text i både text- och binärt format.

### SCRAM och MD5

- `ServerSecret`: Parsar, genererar och skriver ut `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Både klienten och servern normaliserar lösenordet med SASLprep (RFC 4013) innan PBKDF2 anropas; om normalisering inte lyckas återgår de till de ursprungliga bytena, i enlighet med PostgreSQLs beteende.
- `ServerExchange`: Trestegs handskakning på serversidan; `client_first` returnerar `server-first-message`, och `client_final` verifierar beviset och returnerar `server-final-message`.
- `ClientExchange`: Klientbaserad inhandling; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Genererar det äldre PostgreSQL-svaret `md5(md5(password || user) || salt)`.

### Logisk replikering

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) och `HotStandbyFeedback` (`'h'`) i `CopyBoth`-flödet; vid kodning utelämnas den yttre `CopyData`-markören, och `parse` accepterar även denna nyttolast.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate` samt v2-flödestransaktioner, v3 `BeginPrepare ('b')`/tvåstegscommit och v4-utökningen `StreamAbort`; `Prepare` och `StreamPrepare` delar samma layout och inleds båda med `flag`. Från och med v2 placeras `xid` direkt efter markörbytena för `Message`/`Type`/`Relation` i flödestransaktioner, och `parse_in_stream` tillhandahålls.
- `PgOutputVersion`: `V1` till `V4`; `StreamAbort` innehåller i v2/v3 endast `xid` och `subxid`, medan v4 lägger till `abort_lsn` och `abort_time`; kodning och avkodning väljer layout strikt utifrån versionen.
- `TupleData`, `TupleValue`, `OldTuple`: Lånar rambyten för de fyra kolumnvärdestyperna `'n'`, `'u'`, `'t'` och `'b'` med nollkopiering.
- `PgLsn`: Hexadecimal visning och parsing av `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` och `PG_EPOCH_UNIX_DAY` tillhandahåller offsetar relativt eran 2000-01-01.

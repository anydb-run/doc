# anydb_pg_proto

Ren Rust-kodare för PostgreSQL v3-nätverksprotokollet: klient- och servermeddelanden, dubbelriktad SCRAM-SHA-256-handskakning, text- och binärformat som samverkar med `anydb_base::Datum`, samt `CopyBoth`- och `pgoutput`-kodare i v1–v4 för logisk replikering.

Inget beroende på asynkron körtid, ingen äganderätt över socketar. Meddelanden lånar de mottagna byten direkt; kodningen skriver till en av anroparen implementerad `WireBuf`, som nätverkslagret kan skriva direkt till poolade sändningsbuffertar och fylla i den fyra-bytes längden på plats. Ramning och sammanfogning hanteras av nätverkslagret; detta crate validerar endast byteantal per ram och parameterantal.

För utökade frågor lagras OIDs för `Parse`-parametrar, värden för `Bind`-parametrar och formatkoder inline upp till vanliga storlekar (8 parametrar, 2 formatkoder); ingen heapallokering per meddelande görs för dessa listor. Heapallokering sker först när den inline kapaciteten överskrids.

Startfasen stöder v3.0 till v3.2: nyckellängden för `CancelRequest` och `BackendKeyData` tolkas från längden på nätverket, och v3.2 kan bära nycklar på 4 till 256 byten. `PG19_PARAMETER_STATUS` listar de standardparametrar som en server bör rapportera efter att PG 19-starten är slutförd.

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
  // Startparametrarna lånar från byggaren; de måste hålla sig levande tills kodningen är slutförd
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query och Sync är två intilliggande meddelanden; parsaren extraherar dem sekventiellt ur samma byteskedja
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Utökade heltal använder en fixerad OID och ett stort-ändat binärt format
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

Avkodade resultat lånar från indatabytes, så det tidigare meddelandet måste släppas innan nästa parsning.

### Autentisering

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // I produktion kommer verifieraren från pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // En fast nonce gör saker reproducerbara; servrar kan byta till ServerExchange::random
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

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; `secret` i `CancelRequest` är en lånad skiva med en längdbegränsning på 4 till 256 byte. Startparametrar exponerar `user`, `database`, `options` och `application_name`-accessorer.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protokollversionsnummer; `SslRequest { direct }` flaggar en direkt TLS-anslutning där det första byte är TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19 startförhandlingsparametrar.
- `StartupParamBuilder`: sammansätter `name\0value`-parameterrpar; `StartupParam` lånar sin byte-iterator.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: väljer om den delade `p`-markören tolkas som ett klartext-/MD5-lösenord eller ett SASL-svar.

### Back-End

- `BeMessage`: alla `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: kompletta `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`-fält.
- `SqlState`: fem byte SQLSTATE; vanliga villkor är tillgängliga som associerade konstanter; innehåller transaktionsgräns `25P04`, inaktiv transaktionsgräns `25P03`, lås ej tillgängligt `55P03`, inaktiv sessionstidgräns `57P05`, misslyckad transaktion `25P02`, dead-lock `40P01`, och operation inte tillåten i aktiv transaktion `25001`.
- `FieldDescription`: kolumnnamn, tabell-OID, attributnummer, typ-OID, bredd, typmodifierare och format; `new_array` skapar en en-dimensionell arraykolumn och returnerar `None` när elementtypen saknar array-OID.

### Kodning och gränsvärden

- `WireBuf`: snitt för kodning; `Vec<u8>` är standardimplementeringen; nätverkslagret kan implementera snittet för poolade sändbuffrar så att meddelanden skrivs direkt i bufferten.
- `MAX_FRAME_LEN`: standardgräns per ram på 64 MiB; en deklarerad längd som överstiger denna gräns avvisas.
- `MAX_UNAUTH_FRAME_LEN`: ramgräns på 16 KiB innan autentiseringen slutförs, vilket förhindrar att oautentiserade anslutningar förstärker buffertanvändningen.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: övergränser för antal parametrar, antal resultatkolumner och antal arrayelement.
- `MAX_SASL_METHOD`: övergräns för antalet SASL-mekanismer som annonseras i en enskild autentiseringsförfrågan.
- `MAX_STARTUP_PACKET_LEN`: Maximal startpaketstorlek, motsvarande PostgreSQL:s 10 000 byte.

### Typ-OIDs och Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: samlad mappning mellan skalar- och array-OIDs, med direkt återanvändning av `anydb_pg_err::OidMap` och `SqlType` utan att underhålla en duplicerad array-OID-tabell; `typlen` omfattar fixbredds-typer, `cstring` är `-2`, `vector` är variabel längd.
- `DynamicOidMap`: lär sig dynamiska OIDs från publiceraren baserat på `Type ('Y')` i replikeringsströmmen; stödjer tvärsidig uppslagning via OID eller typnamn för `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` och `vector`.
- `encode_datum_text`, `encode_datum_binary`: Heltal skrivs via `itoa` och flyttal via `zmij` direkt till utmatningsbuffern.
- `encode_datum_typed`: Skiljer mellan textprefixet och binära `is_cidr`-flaggan för `inet` och `cidr` baserat på kolumnens typ; lägger till en `+00`-avvikelse i `timestamptz`-text.
- `DecodeBuf`: Text- och binärdekodning; text- och bytessträngar lånas in från inmatningen, medan `numeric`, escapade `bytea`, `vector` och binär `varbit` lånas in från en intern buffert.
- Omfattar `bool`, alla heltalsbredder, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` och `numeric`.
- `pg_lsn` dekodas till `Uint8` och `varbit`-text dekodas till `Text`; varken av dem har en dedikerad variant i `Datum`.
- `infinity` för `timestamp` och multidimensionella arrayer ligger utanför det omfång som `Datum` kan uttrycka; ett `Unsupported`-fel returneras.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Text- och binärformat för endimensionella arrayer, där varje element kodas enligt dess deklarerade typ.
- `encode_record_binary`, `decode_record_binary`: Binär fältsekvens för en anonym sammansatt `record` (OID 2249); fältens payload behålls oförändrad enligt respektive typ, och arrayer som `text[]` kan vara nästlade.
- `encode_record_array_binary`, `decode_record_array_binary`: Binär rundresa för `_record`-arrayer (OID 2287); arrayens huvud och varje elements längd tolkas enhetligt via en struktur med fixerad storlek.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-strukturer med fixerad storlek som använder stor-ändig `I32`/`U32`; prefix för arrayer och sammansatta `record` skärs inte längre ut manuellt via byteoffset.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Standard OID-konstanter för `record`, `_record` och `unknown`; `unknown`-parametrar bindas som text i både textformat och binärformat.

### SCRAM och MD5

- `ServerSecret`: Tolkar, genererar och emittrerar `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Både klient och server tillämpar SASLprep (RFC 4013) på lösenordet innan PBKDF2; om normalisering inte är möjligt faller man tillbaka på råbytes, i enlighet med PostgreSQL.
- `ServerExchange`: Trestegs serverbaserad inhandling; `client_first` returnerar `server-first-message`, `client_final` verifierar beviset och returnerar `server-final-message`.
- `ClientExchange`: Klientbaserad inhandling; `first`, `final_message`, `verify_server_final`.
- `md5_password`: genererar den äldre PostgreSQL-responsen `md5(md5(password || user) || salt)`.

### Logisk replikering

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) och `HotStandbyFeedback` (`'h'`) i en `CopyBoth`-ström; koderingen utelämnar den yttre `CopyData`-markören, och `parse` accepterar på liknande sätt datainnehållet.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, samt v2-strömmande transaktioner, v3 `BeginPrepare ('b')`/tvåfas och v4-utökad `StreamAbort`; `Prepare` och `StreamPrepare` delar samma layout, båda inledda med `flag`. Från v2 och framåt placerar strömmande transaktioner `xid` direkt efter `Message`/`Type`/`Relation`-markörbyte, och `parse_in_stream` tillhandahålls.
- `PgOutputVersion`: från `V1` till `V4`; `StreamAbort` bär endast `xid` och `subxid` i v2/v3, v4 lägger till `abort_lsn` och `abort_time`; kodering och avkodering väljer strikt layout per version.
- `TupleData`, `TupleValue`, `OldTuple`: lån av rambyten utan kopiering för de fyra kolumnvärdetyperna `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: hexadecimal visning och tolkning av `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` och `PG_EPOCH_UNIX_DAY` ger förskjutningar från epochen 2000-01-01.

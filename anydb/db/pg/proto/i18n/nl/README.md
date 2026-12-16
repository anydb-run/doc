# anydb_pg_proto

Puur Rust-codec voor het PostgreSQL v3 wire-protocol: front-end- en back-endberichten, bidirectionele SCRAM-SHA-256-handshake, tekst- en binaire formaten die interopereren met `anydb_base::Datum`, en `CopyBoth`- en `pgoutput` v1–v4-codecs voor logische replicatie.

Geen afhankelijkheid van een async runtime, geen socket-eigendom. Berichten lenen de ontvangen bytes rechtstreeks; codering schrijft naar een door de aanroeper geïmplementeerde `WireBuf`, die de netwerklaag rechtstreeks in gepoolde verzendbuffers kan schrijven en de vier-byte lengte ter plekke kan aanvullen. Framing en coalescing worden afgehandeld door de netwerklaag; deze crate valideert alleen het aantal bytes per frame en het aantal parameters.

Voor uitgebreide queries worden `Parse`-parameter-OID's, `Bind`-parametervallen en formacodes inline opgeslagen tot de gangbare maten (8 parameters, 2 formacodes); er vindt geen heap-toewijzing per bericht plaats voor deze lijsten. Heap-toewijzing vindt pas plaats wanneer de inline capaciteit wordt overschreden.

De startfase ondersteunt v3.0 tot v3.2: de sleutellengte voor `CancelRequest` en `BackendKeyData` wordt geparseerd uit de wire-lengte, en v3.2 kan sleutels van 4 tot 256 bytes dragen. `PG19_PARAMETER_STATUS` noemt de standaardparameters die een server moet melden nadat de PG 19-start is voltooid.

## Gebruik

### Berichten en frames

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Startparameters lenen van de builder; zij moeten blijven leven tot de codering is voltooid
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query en Sync zijn twee opeenvolgende berichten; de parser extrahert ze sequentieel uit dezelfde byteslice
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Uitgebreide gehele getallen gebruiken een vast OID en een big-endian binaire indeling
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

Zie `examples/wire_round_trip.rs` voor een volledig voorbeeld.

Gedecodeerde resultaten lenen van de invoerbeletteren, dus het vorige bericht moet worden vrijgegeven vóór de volgende parsing.

### Authenticatie

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // In productie komt de verifier van pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Een vaste nonce houdt de resultaten reproduceerbaar; servers kunnen overschakelen naar ServerExchange::random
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

Zie `examples/scram_handshake.rs` voor een volledig voorbeeld.

## API

### Startup en Front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; het `secret` in `CancelRequest` is een geleende slice met een lengtegrens van 4 tot 256 bytes. De startparameters stellen `user`, `database`, `options` en `application_name`-accessoires beschikbaar.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protocolversienummers; `SslRequest { direct }` markeert een directe TLS-verbinding waarbij de eerste byte de TLS ClientHello is.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19-startonderhandelingsparameters.
- `StartupParamBuilder`: verbindt `name\0value`-parameterparen; `StartupParam` leent van zijn byte-iterator.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: bepaalt of de gedeelde `p`-marker wordt geïnterpreteerd als een gewoon/MD5-wachtwoord of als een SASL-antwoord.

### Back-end

- `BeMessage`: alle `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: volledige `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`-velden.
- `SqlState`: vijfbetekens-SQLSTATE; algemene voorwaarden zijn beschikbaar als geassocieerde constanten; omvat transactietime-out `25P04`, idle-in-transactie-time-out `25P03`, vergrendeling niet beschikbaar `55P03`, inactieve-sessie-time-out `57P05`, mislukte transactie `25P02`, deadlock `40P01` en operatie niet toegestaan in actieve transactie `25001`.
- `FieldDescription`: kolomnaam, tabel-OID, attribuutnummer, type-OID, breedte, type-modificator en formaat; `new_array` produceert een éénimensionale array-kolom en geeft `None` terug wanneer het elementtype geen array-OID heeft.

### Codering en limieten

- `WireBuf`: interface voor het coderingsdoel; `Vec<u8>` is de standaardimplementatie; de netlaag kan deze implementeren voor gepoolde zendbuffers om berichten direct in de buffer te schrijven.
- `MAX_FRAME_LEN`: standaard limiet per frame van 64 MiB; een aangegeven lengte die deze limiet overschrijdt, wordt afgekeurd.
- `MAX_UNAUTH_FRAME_LEN`: limiet per frame van 16 KiB vóór voltooiing van de authenticatie, ter voorkoming van buffergebruik door geamplificeerd verkeer van ongeauthenticeerde verbindingen.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: bovengrenzen voor het aantal parameters, het aantal resultatekolommen en het aantal arrayelementen.
- `MAX_SASL_METHOD`: bovengrens voor het aantal SASL-mechanismen dat in een enkele authenticatieverzoek wordt aangekondigd.
- `MAX_STARTUP_PACKET_LEN`: maximale opstartpakketgrootte, overeenkomend met 10.000 bytes van PostgreSQL.

### Type-OIDs en Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: geïntegreerde toewijzing tussen scalair en array-OIDs, die `anydb_pg_err::OidMap` en `SqlType` rechtstreeks hergebruikt zonder een dubbele array-OID-tabel bij te houden; `typlen` dekt types met vaste breedte, `cstring` is `-2`, `vector` is variabel-lengte.
- `DynamicOidMap`: leert dynamische OIDs af van de publicator op basis van `Type ('Y')` in de replicatiestroom; ondersteunt bidirectionale opzoeking per OID of typename voor `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` en `vector`.
- `encode_datum_text`, `encode_datum_binary`: gehele getallen worden via `itoa` en floats via `zmij` direct in de outputbuffer geschreven.
- `encode_datum_typed`: onderscheidt de tekstprefix en de binaire `is_cidr`-vlag tussen `inet` en `cidr` op basis van het kolomtype; voegt een `+00`-offset toe aan `timestamptz`-tekst.
- `DecodeBuf`: tekst- en binair decoderen; tekst- en bytesjablonen lenen van de invoer, terwijl `numeric`, geëscapte `bytea`, `vector` en binaire `varbit` lenen van een interne buffer.
- Dekt `bool`, alle gehele getalbreedtes, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` en `numeric` af.
- `pg_lsn` wordt gedecodeerd naar `Uint8` en `varbit`-tekst naar `Text`; nog het minst heeft een van beide een dedicated variant in `Datum`.
- `infinity` voor `timestamp` en multidimensionale arrays vallen buiten het representeerbare bereik van `Datum`; er wordt een `Unsupported`-fout teruggegeven.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: tekst- en binaire formaten voor ééndimensionale arrays, waarbij elk element wordt geëncodeerd volgens het gedefinieerde type.
- `encode_record_binary`, `decode_record_binary`: binaire veldvolgorde voor een anonieme samenstelling `record` (OID 2249); veldinhouden worden ongewijzigd behouden per hun respectieve types, en arrays zoals `text[]` kunnen genest worden.
- `encode_record_array_binary`, `decode_record_array_binary`: binaire round-trip voor `_record`-arrays (OID 2287); de array-header en de lengte van elk element worden uniform geparst via een struct met vaste grootte.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-structs met vaste grootte die big-endian `I32`/`U32` gebruiken; prefixes van arrays en samengestelde records worden niet meer handmatig gesliceerd op byte-offset.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standaard OID-constanten voor `record`, `_record` en `unknown`; `unknown`-parameters worden zowel in tekst- als in binair formaat als tekst gebonden.

### SCRAM en MD5

- `ServerSecret`: parsen, genereren en uitsturen van `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Zowel client als server passen SASLprep (RFC 4013) toe op het wachtwoord vóór PBKDF2; als normalisatie niet mogelijk is, wordt teruggevallen op de ruwe bytes, conform PostgreSQL.
- `ServerExchange`: drie-staps server-side handshake; `client_first` geeft `server-first-message` terug, `client_final` verifieert het bewijs en geeft `server-final-message` terug.
- `ClientExchange`: client-side handshake; `first`, `final_message`, `verify_server_final`.
- `md5_password`: produceert de legacy PostgreSQL `md5(md5(password || user) || salt)`-respons.

### Logische replicatie

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) en `HotStandbyFeedback` (`'h'`) op een `CopyBoth`-stream; bij codering wordt de buitenste `CopyData`-markering weggelaten, en `parse` accepteert eveneens de payload.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, plus v2-streamingtransacties, v3 `BeginPrepare ('b')`/tweefase, en v4-uitgebreide `StreamAbort`; `Prepare` en `StreamPrepare` delen dezelfde lay-out, beide beginnend met `flag`. Vanaf v2 plaatsen streamingtransacties `xid` direct na de markeringsbyte van `Message`/`Type`/`Relation`, en `parse_in_stream` is beschikbaar.
- `PgOutputVersion`: `V1` tot en met `V4`; `StreamAbort` bevat alleen `xid` en `subxid` in v2/v3, v4 voegt `abort_lsn` en `abort_time` toe; codering en decodering kiezen strikt de lay-out per versie.
- `TupleData`, `TupleValue`, `OldTuple`: zero-copy-lenen van framebytes voor de vier kolomwaardetypen `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: hexadecimale weergave en parsing van `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` en `PG_EPOCH_UNIX_DAY` bieden offsets ten opzichte van het epoch 2000-01-01.

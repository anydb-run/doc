# anydb_pg_proto

Een pure Rust-encoder/decoder voor het PostgreSQL v3-wireprotocol: berichten van de client- en serverkant, tweerichting-SCRAM-SHA-256-handshakes, tekst- en binaire formaten gekoppeld aan `anydb_base::Datum`, en `CopyBoth`- en `pgoutput`-v1–v4-encoders/decoders die nodig zijn voor logische replicatie.

Geen afhankelijkheid van een asynchrone runtime en geen sockets in bezit. Berichten lenen de ontvangen bytes direct; bij het coderen wordt geschreven naar de door de aanroeper geïmplementeerde `WireBuf`, zodat de netwerklaag rechtstreeks naar gepoolde verzendblokken kan schrijven en ter plekke de vier-byte-lengte kan terugvullen. Fragmentatie en pakketverbinding worden door de netwerklaag afgehandeld; deze crate valideert alleen het aantal bytes per frame en het aantal parameters.

De OID's van de `Parse`-parameters en de waarden en formatcodes van `Bind` worden binnen gebruikelijke omvang direct inline opgeslagen (8 parameters, 2 formatcodes); voor elk bericht wordt geen aparte heap-toewijzing gedaan voor deze lijsten; pas wanneer de inline-capaciteit wordt overschreden, wordt teruggevallen op de heap.

Tijdens de startfase worden v3.0 tot en met v3.2 ondersteund: de sleutellengte van `CancelRequest` en `BackendKeyData` wordt op basis van de wire-lengte geïnterpreteerd; v3.2 kan sleutels van 4 tot 256 bytes bevatten. `PG19_PARAMETER_STATUS` geeft de standaardparameters die na voltooiing van de PG 19-startup moeten worden teruggestuurd.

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
  // Startparameters lenen de builder; ze moeten blijven bestaan totdat het coderen is voltooid
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query en Sync zijn twee opeenvolgende berichten; de parser haalt ze achtereenvolgens uit hetzelfde byteblok
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Uitgebreide gehele getallen gebruiken een vaste OID en een big-endian binair formaat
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

Het decoderingsresultaat leent de invoerbytes, dus het vorige bericht moet worden vrijgegeven voordat de volgende parse-operatie plaatsvindt.

### Authenticatie

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // In een productieomgeving komt de verifier uit pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Een vaste nonce voor reproduceerbaarheid; de server kan in plaats daarvan ServerExchange::random gebruiken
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

## Interfaces

### Startup en clientkant

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; de `secret` van `CancelRequest` is een geleende slice met een lengtebeperking van 4 tot 256 bytes. De startparameters bieden accessors voor `user`, `database`, `options` en `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protocolversienummers; `SslRequest { direct }` geeft aan dat het eerste byte al een TLS ClientHello is voor een directe TLS-verbinding.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: startup-onderhandelingsparameters voor PG 19.
- `StartupParamBuilder`: voegt `name\0value`-parameterparen samen; `StartupParam` leent de bytes ervan voor iteratie.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: bepaalt of de gedeelde `p`-marker wordt geparsed als een klartekst/MD5-wachtwoord of als een SASL-respons.

### Serverkant

- `BeMessage`: alle `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: de volledige `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`-velden.
- `SqlState`: een vijf-byte SQLSTATE; veelvoorkomende condities worden via bijbehorende constanten aangeboden, waaronder transactie-timeout `25P04`, timeout voor inactieve transacties `25P03`, vergrendeling niet beschikbaar `55P03`, timeout voor inactieve sessies `57P05`, mislukte transactie `25P02`, deadlock `40P01` en een operatie die binnen een actieve transactie is uitgeschakeld `25001`.
- `FieldDescription`: kolomnaam, tabel-OID, attribuutnummer, type-OID, breedte, typemodificator en formaat; `new_array` genereert een eendimensionale arraykolom en geeft `None` terug als het elementtype geen array-OID heeft.

### Codering en beperkingen

- `WireBuf`: interface voor coderingsdoeleinden; `Vec<u8>` is de standaardimplementatie. De netwerklaag kan deze implementeren voor gepoolde verzendblokken, zodat berichten rechtstreeks in de verzendblokken kunnen worden geschreven.
- `MAX_FRAME_LEN`: standaard maximale grootte per frame is 64 MiB; frames met een opgegeven lengte boven deze limiet worden geweigerd.
- `MAX_UNAUTH_FRAME_LEN`: maximale grootte per frame vóór voltooiing van de authenticatie is 16 KiB, om buffervergroting door niet-geauthenticeerde verbindingen te voorkomen.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: limieten voor het aantal parameters, resultaatkolommen en array-elementen.
- `MAX_SASL_METHOD`: maximaal aantal SASL-mechanismen dat in één authenticatieverzoek wordt aangekondigd.
- `MAX_STARTUP_PACKET_LEN`: maximale grootte van een startuppakket, gelijk aan de 10000 bytes van PostgreSQL.

### Typen, OID's en Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: uniforme mapping van scalaire en array-OID's, waarbij `anydb_pg_err::OidMap` en `SqlType` direct worden hergebruikt zonder een aparte, dubbele array-OID-tabel aan te houden; `typlen` dekt typen met vaste breedte, `cstring` is `-2` en `vector` is variabel van lengte.
- `DynamicOidMap`: leert dynamische OID's van de publicerende kant op basis van `Type ('Y')` in de replicatiestroom en zoekt bidirectioneel op OID of typenaam naar `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` en `vector`.
- `encode_datum_text`, `encode_datum_binary`: gehele getallen worden met `itoa` en drijvende-kommagetallen met `zmij` rechtstreeks in de uitvoerbuffer geschreven.
- `encode_datum_typed`: maakt op basis van het kolomtype onderscheid tussen de tekstvoorvoegsels en de binaire `is_cidr`-vlag voor `inet` en `cidr`; bij `timestamptz` wordt de offset `+00` aan de tekst toegevoegd.
- `DecodeBuf`: decodeert tekst en binaire gegevens; tekst en byte-strings lenen de invoer, terwijl `numeric`, geëscaleerde `bytea`, `vector` en binaire `varbit` een interne buffer lenen.
- Omnvat `bool`, alle gehele-getalbreedtes, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` en `numeric`.
- `pg_lsn` wordt gedecodeerd als `Uint8` en `varbit`-tekst als `Text`; beide hebben geen afzonderlijke variant in `Datum`.
- `infinity` van `timestamp` en meerdimensionale arrays vallen buiten het bereik van de `Datum`-representatie en leveren een `Unsupported`-fout op.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: tekst- en binaire formaten voor eendimensionale arrays, waarbij elk element wordt gecodeerd volgens zijn gedefinieerde type.
- `encode_record_binary`, `decode_record_binary`: binaire veldsequentie voor anonieme samengestelde `record`-typen (OID 2249), waarbij de payload van elk veld ongewijzigd blijft en arrays zoals `text[]` genest kunnen worden.
- `encode_record_array_binary`, `decode_record_array_binary`: binaire heen- en weergang van `_record`-arrays (OID 2287), waarbij de arraykop en de lengte van elk element uniform worden geanalyseerd door een structuur met vaste lengte.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-structuren met vaste lengte die big-endian `I32`/`U32` gebruiken; de voorvoegsels van arrays en samengestelde records worden niet langer handmatig via byte-offsets opgesplitst.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standaard OID-constanten voor `record`, `_record` en `unknown`; parameters van het type `unknown` worden zowel in tekst- als in binaire formaten als tekst gebonden.

### SCRAM en MD5

- `ServerSecret`: analyseert, genereert en geeft `SCRAM-SHA-256$<aantal_iteraties>:<zout>$<StoredKey>:<ServerKey>` weer.
- Zowel de client als de server past SASLprep (RFC 4013) op het wachtwoord toe vóór PBKDF2; als normalisatie niet mogelijk is, wordt teruggeschakeld naar de oorspronkelijke bytes, conform PostgreSQL.
- `ServerExchange`: de driestaps-handshake van de server; `client_first` geeft `server-first-message` terug en `client_final` verifieert het bewijs en geeft `server-final-message` terug.
- `ClientExchange`: de handshake van de client; `first`, `final_message`, `verify_server_final`.
- `md5_password`: genereert de oude PostgreSQL-respons `md5(md5(password || user) || salt)`.

### Logische replicatie

- `ReplMsg`: op een `CopyBoth`-stroom bevat dit `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) en `HotStandbyFeedback` (`'h'`); bij het coderen wordt het omhullende `CopyData`-label weggelaten en `parse` ontvangt eveneens alleen de payload.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, evenals gestreamde transacties in v2, `BeginPrepare ('b')`/tweefasige transacties in v3 en de uitgebreide `StreamAbort` in v4; `Prepare` en `StreamPrepare` hebben dezelfde indeling en beginnen beide met een `flag`. Vanaf v2 volgt de `xid` direct na de markeringbytes van `Message`/`Type`/`Relation` bij gestreamde transacties, en wordt `parse_in_stream` aangeboden.
- `PgOutputVersion`: `V1` tot en met `V4`; `StreamAbort` bevat in v2/v3 alleen `xid` en `subxid`, terwijl v4 `abort_lsn` en `abort_time` toevoegt. Codering en decodering volgen strikt de indeling van de betreffende versie.
- `TupleData`, `TupleValue`, `OldTuple`: vier kolomwaarden (`'n'`, `'u'`, `'t'`, `'b'`) die framebytes zonder kopie lenen.
- `PgLsn`: hexadecimale weergave en parsen van `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` en `PG_EPOCH_UNIX_DAY` geven de offset ten opzichte van het tijdperk 2000-01-01.

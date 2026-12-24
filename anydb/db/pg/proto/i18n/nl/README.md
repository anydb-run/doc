# anydb_pg_proto

Pure Rust-implementatie van een PostgreSQL v3 wire-protocol-codec: ondersteunt frontend- en backendberichten, bidirectionele SCRAM-SHA-256-handshake, tekst- en binaire formaten die interopereren met `anydb_base::Datum`, en `CopyBoth`- en `pgoutput` v1–v4-codecs voor logische replicatie.

Geen afhankelijkheid van een asynchrone runtime en geen socket-eigendom. Berichten lenen rechtstreeks de ontvangen bytes; codering schrijft naar de door de aanroeper geïmplementeerde `WireBuf`, die de netwerklaag rechtstreeks in een gepoolde verzendbuffer kan schrijven en het vierbyte-lengteveld ter plaatse kan invullen. Framing en samenvoeging worden door de netwerklaag afgehandeld; deze crate controleert alleen het aantal bytes per frame en het aantal parameters.

Voor uitgebreide query's worden de parameter-OID's van `Parse`, de parameterwaarden en formatcodes van `Bind` inline opgeslagen voor gangbare groottes (8 parameters, 2 formatcodes); deze lijsten leiden niet tot heapallocaties per bericht. Alleen wanneer de inline-capaciteit wordt overschreden, wordt een heapallocatie geactiveerd.

De startfase ondersteunt v3.0 tot en met v3.2: de sleutellengte van `CancelRequest` en `BackendKeyData` wordt afgeleid uit de wire-lengte; v3.2 kan sleutels van 4 tot 256 bytes bevatten. `PG19_PARAMETER_STATUS` somt de standaardparameters op die de server na voltooiing van de start van PG 19 zou moeten rapporteren.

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
  // Startparameters worden geleend van de builder; ze moeten in leven blijven tot de codering is voltooid
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query en Sync zijn twee opeenvolgende berichten; de parser extraheert ze opeenvolgend uit dezelfde byteslice
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Uitgebreide integers gebruiken een vaste OID en big-endian binair formaat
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

Het decoderesultaat leent van de invoerbytes, dus het vorige bericht moet worden weggegooid voordat de volgende parse plaatsvindt.

### Authenticatie

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // In productie komt de verificator uit pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Een vaste nonce garandeert reproduceerbaarheid; de server kan overschakelen naar ServerExchange::random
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

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; de `secret` in `CancelRequest` is een geleende slice, met een lengtebeperking van 4 tot 256 bytes. De opstartparameters bieden accessors voor `user`, `database`, `options` en `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: protocolversienummers; `SslRequest { direct }` markeert een directe TLS-verbinding, waarvan de eerste byte een TLS ClientHello is.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG 19-startonderhandelingsparameters.
- `StartupParamBuilder`: voegt `name\0value`-parameterparen samen; `StartupParam` leent de byte-iterator ervan.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: bepaalt of de gedeelde `p`-markering als een wachtwoord in platte tekst/MD5 of als een SASL-respons wordt geparseerd.

### Back-end

- `BeMessage`: bevat alle `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: de volledige velden `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: vijfbytes-SQLSTATE; veelvoorkomende condities worden als bijbehorende constanten geboden; omvat transactietime-out `25P04`, time-out van een inactieve transactie `25P03`, slot niet beschikbaar `55P03`, time-out van een inactieve sessie `57P05`, mislukte transactie `25P02`, deadlock `40P01`, en een bewerking die in een actieve transactie verboden is `25001`.
- `FieldDescription`: kolomnaam, tabel-OID, attribuutnummer, type-OID, breedte, type-modifier en -formaat; `new_array` genereert een eendimensionale arraykolom en retourneert `None` wanneer het elementtype geen array-OID heeft.

### Codering en limieten

- `WireBuf`: interface voor het codeerdoel; `Vec<u8>` is de standaardimplementatie; de netwerklaag kan deze interface implementeren voor een gepoolde verzendbuffer om berichten rechtstreeks in de buffer te schrijven.
- `MAX_FRAME_LEN`: standaardmaximum per frame van 64 MiB; een opgegeven lengte die deze limiet overschrijdt, wordt geweigerd.
- `MAX_UNAUTH_FRAME_LEN`: maximum per frame van 16 KiB vóór voltooiing van de authenticatie, om buffergebruik door niet-geauthenticeerde verbindingen te beperken.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: bovengrenzen voor het aantal parameters, resultaatkolommen en array-elementen.
- `MAX_SASL_METHOD`: bovengrens voor het aantal SASL-mechanismen dat in één authenticatieverzoek wordt aangekondigd.
- `MAX_STARTUP_PACKET_LEN`: maximale grootte van het opstartpakket, gelijk aan de 10000 bytes van PostgreSQL.

### Type-OIDs en Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: uniforme mapping tussen scalair- en array-OID's, waarbij `anydb_pg_err::OidMap` en `SqlType` rechtstreeks worden hergebruikt zonder een dubbele array-OID-tabel te onderhouden; `typlen` dekt vaste-lengtetypen, `cstring` is `-2` en `vector` is variabel van lengte.
- `DynamicOidMap`: leert dynamische OID's op van de publicator op basis van `Type ('Y')` in de replicatiestroom; ondersteunt tweerichtingszoekopdrachten voor `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` en `vector` op basis van OID of typenaam.
- `encode_datum_text`, `encode_datum_binary`: gehele getallen worden via `itoa` en drijvende-kommagetallen via `zmij` rechtstreeks in de uitvoerbuffer geschreven.
- `encode_datum_typed`: maakt op basis van het kolomtype onderscheid tussen de tekstvoorvoegsels van `inet` en `cidr` en de binaire `is_cidr`-vlag; voegt voor tekst van `timestamptz` de offset `+00` toe.
- `DecodeBuf`: tekst- en binaire decoding; tekst en byte-strings worden geleend van de invoer, terwijl `numeric`, geëscapte `bytea`, `vector` en binaire `varbit` worden geleend uit een interne buffer.
- omvat `bool`, alle gehele-getalbreedtes, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` en `numeric`.
- `pg_lsn` wordt gedecodeerd als `Uint8`, en de tekst van `varbit` als `Text`; beide hebben geen eigen variant in `Datum`.
- `infinity` voor `timestamp` en meerdimensionale arrays vallen buiten het uitdrukbare bereik van `Datum`; er wordt een `Unsupported`-fout geretourneerd.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: tekst- en binaire formaten voor eendimensionale arrays, waarbij elk element afzonderlijk wordt gecodeerd volgens zijn opgegeven type.
- `encode_record_binary`, `decode_record_binary`: binaire veldreeks voor het anonieme samengestelde type `record` (OID 2249); de payload van elk veld blijft ongewijzigd volgens zijn type, en arrays zoals `text[]` kunnen genest worden.
- `encode_record_array_binary`, `decode_record_array_binary`: binaire in- en uitvoerronde voor `_record`-arrays (OID 2287); zowel de arraykop als de lengte van elk element worden uniform geanalyseerd via structuren met een vaste grootte.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-structuren met vaste grootte die big-endian `I32`/`U32` gebruiken; de voorvoegsels van arrays en samengestelde records worden niet langer handmatig via byte-offsets afgesneden.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: standaard OID-constanten voor `record`, `_record` en `unknown`; de `unknown`-parameter wordt in zowel tekst- als binaire formaten aan tekst gebonden.

### SCRAM en MD5

- `ServerSecret`: ontleedt, genereert en geeft `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` uit.
- zowel de client als de server past SASLprep (RFC 4013) toe op het wachtwoord vóór de uitvoering van PBKDF2; als normalisatie niet mogelijk is, wordt terugg gevallen op de oorspronkelijke bytes, in overeenstemming met het gedrag van PostgreSQL.
- `ServerExchange`: drie-staps server-handshake; `client_first` retourneert `server-first-message`, en `client_final` verifieert het bewijs en retourneert `server-final-message`.
- `ClientExchange`: client-side handshake; `first`, `final_message`, `verify_server_final`.
- `md5_password`: genereert de response `md5(md5(password || user) || salt)` van de oudere versie van PostgreSQL.

### Logische replicatie

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) en `HotStandbyFeedback` (`'h'`) op een `CopyBoth`-stroom; bij codering wordt de buitenste `CopyData`-marker weggelaten, en `parse` accepteert deze payload eveneens.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, alsook gestreamde transacties voor v2, `BeginPrepare ('b')`/tweefasige commit voor v3 en de in v4 toegevoegde `StreamAbort`; `Prepare` en `StreamPrepare` delen dezelfde indeling en beginnen beide met een `flag`. Sinds v2 volgt de `xid` bij gestreamde transacties direct na de markerbytes van `Message`/`Type`/`Relation`, en wordt `parse_in_stream` aangeboden.
- `PgOutputVersion`: `V1` tot `V4`; `StreamAbort` bevat in v2/v3 alleen `xid` en `subxid`, terwijl v4 `abort_lsn` en `abort_time` toevoegt; codering en decodering selecteren de indeling strikt op basis van de versie.
- `TupleData`, `TupleValue`, `OldTuple`: lenen de framebytes van de vier kolomwaardetypen `'n'`, `'u'`, `'t'` en `'b'` via zero-copy.
- `PgLsn`: hexadecimale weergave en analyse van `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` en `PG_EPOCH_UNIX_DAY` bieden de offset ten opzichte van de 2000-01-01-epoche.

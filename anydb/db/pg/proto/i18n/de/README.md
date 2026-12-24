# anydb_pg_proto

Ein in reinem Rust implementierter Kodierer/Entkoder für das PostgreSQL-Wire-Protokoll v3: Unterstützung von Frontend- und Backend-Nachrichten, bidirektionaler SCRAM-SHA-256-Handshake, Text- und Binärformate für die Interoperabilität mit `anydb_base::Datum` sowie Kodierer/Entkoder für `CopyBoth` und `pgoutput` v1–v4 für die logische Replikation.

Keine Abhängigkeit von asynchronen Laufzeitumgebungen, keine Ownership über Sockets. Nachrichten leihen sich die empfangenen Bytes direkt; beim Kodieren wird in den vom Aufrufer implementierten `WireBuf` geschrieben, sodass die Netzwerkschicht ihn direkt in gepoolte Sende-Puffer schreiben und vor Ort das vier Byte lange Längenfeld zurückfüllen kann. Framing und Zusammenführung übernimmt die Netzwerkschicht; dieser Crate validiert lediglich die Byteanzahl und die Parameteranzahl pro Frame.

Bei erweiterten Abfragen werden die Parameter-OIDs von `Parse` sowie die Parameterwerte und Formatcodes von `Bind` bei üblichen Größen inline gespeichert (8 Parameter, 2 Formatcodes); für diese Listen erfolgt pro Nachricht keine Heap-Allokation. Eine Heap-Allokation wird erst ausgelöst, wenn die Inline-Kapazität überschritten wird.

Die Initialisierungsphase unterstützt v3.0 bis v3.2: Die Schlüssellänge von `CancelRequest` und `BackendKeyData` wird aus der drahtübermittelten Länge abgeleitet, v3.2 kann Schlüssel von 4 bis 256 Bytes tragen. `PG19_PARAMETER_STATUS` listet die Standardparameter auf, die der Server nach Abschluss der PG-19-Initialisierung melden soll.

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
  // Die Initialisierungsparameter werden vom Builder ausgeliehen; sie müssen bis zum Abschluss der Kodierung am Leben bleiben
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query und Sync sind zwei benachbarte Nachrichten; der Parser extrahiert sie nacheinander aus demselben Byte-Slice
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Erweiterte Ganzzahltypen verwenden eine feste OID und das Big-Endian-Binärformat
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

Siehe `examples/wire_round_trip.rs` für ein vollständiges Beispiel.

Dekodierungsergebnisse leihen sich die Eingabe-Bytes aus; daher muss die vorherige Nachricht vor dem nächsten Parsing verworfen werden.

### Authentifizierung

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // In einer Produktionsumgebung stammt der Validierer aus pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Ein fester Nonce gewährleistet Reproduzierbarkeit; der Server kann auf ServerExchange::random umstellen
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

Siehe `examples/scram_handshake.rs` für ein vollständiges Beispiel.

## API

### Startup und Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; das `secret` in `CancelRequest` ist ein ausgeliehener Slice mit einer Längengrenze von 4 bis 256 Bytes. Die Initialisierungsparameter stellen die Zugriffsmethoden `user`, `database`, `options` und `application_name` bereit.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: Protokollversionsnummern; `SslRequest { direct }` kennzeichnet eine direkte TLS-Verbindung, deren erstes Byte ein TLS ClientHello ist.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG-19-Startup-Verhandlungsparameter.
- `StartupParamBuilder`: Fügt `name\0value`-Parameterpaare zusammen; `StartupParam` leiht sich dessen Byte-Iterator.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: Bestimmt, ob der gemeinsame `p`-Kennzeichner als Klartext-/MD5-Passwort oder als SASL-Antwort geparst wird.

### Back-End

- `BeMessage`: Enthält sämtliche `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: Vollständige Felder `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: Fünf Byte SQLSTATE; häufige Bedingungen werden als zugehörige Konstanten bereitgestellt, darunter Transaktionszeitüberschreitung `25P04`, Zeitüberschreitung bei inaktiver Transaktion `25P03`, Sperre nicht verfügbar `55P03`, Zeitüberschreitung bei inaktiver Sitzung `57P05`, Transaktionsfehler `25P02`, Deadlock `40P01` sowie in einer aktiven Transaktion verbotene Operationen `25001`.
- `FieldDescription`: Spaltenname, Tabellen-OID, Attributnummer, Typ-OID, Breite, Typmodifikator und Format; `new_array` erzeugt eine eindimensionale Array-Spalte und gibt `None` zurück, wenn für den Elementtyp keine Array-OID existiert.

### Kodierung und Grenzen

- `WireBuf`: Schnittstelle für das Kodierungsziel; `Vec<u8>` ist die Standardimplementierung; die Netzwerkschicht kann diese Schnittstelle für gepoolte Sende-Puffer implementieren und Nachrichten direkt in den Puffer schreiben.
- `MAX_FRAME_LEN`: Standardmäßige Obergrenze pro Frame beträgt 64 MiB; eine deklarierte Länge, die diese Grenze überschreitet, wird abgelehnt.
- `MAX_UNAUTH_FRAME_LEN`: Obergrenze pro Frame vor Abschluss der Authentifizierung beträgt 16 KiB, um eine Pufferaufblähung bei nicht authentifizierten Verbindungen zu verhindern.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: Obergrenzen für Parameteranzahl, Anzahl der Ergebnisspalten und Anzahl der Array-Elemente.
- `MAX_SASL_METHOD`: Obergrenze für die Anzahl der in einer einzelnen Authentifizierungsanfrage angekündigten SASL-Mechanismen.
- `MAX_STARTUP_PACKET_LEN`: Maximale Größe eines Startup-Pakets, entsprechend den 10000 Bytes von PostgreSQL.

### Typ-OIDs und Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: Einheitliche Abbildung zwischen Skalaren- und Array-OIDs, die `anydb_pg_err::OidMap` und `SqlType` direkt wiederverwendet, sodass keine redundanten Array-OID-Tabellen gepflegt werden müssen; `typlen` deckt Typen fester Länge ab, `cstring` ist `-2`, `vector` ist variabel lang.
- `DynamicOidMap`: Lernt dynamische OIDs vom Publisher über `Type ('Y')` im Replikationsstrom; unterstützt bidirektionale Nachschlage über OID oder Typnamen für `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` und `vector`.
- `encode_datum_text`, `encode_datum_binary`: Ganze Zahlen werden über `itoa`, Fließkommazahlen über `zmij` direkt in den Ausgabe-Puffer geschrieben.
- `encode_datum_typed`: Unterscheidet je nach Spaltentyp den Text-Präfix sowie das binäre `is_cidr`-Flag für `inet` und `cidr`; hängt für `timestamptz`-Text den `+00`-Offset an.
- `DecodeBuf`: Text- und Binärdekodierung; Text und Byte-Strings werden aus der Eingabe gelent, während `numeric`, escaped `bytea`, `vector` und binäre `varbit` aus internen Puffern gelent werden.
- Erfasst `bool`, alle Ganzzahlbreiten, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` sowie `numeric`.
- `pg_lsn` wird zu `Uint8` dekodiert, `varbit`-Text zu `Text`; beide haben in `Datum` keine eigene Variante.
- `infinity` bei `timestamp` sowie mehrdimensionale Arrays liegen außerhalb des darstellbaren Bereichs von `Datum`; es wird ein `Unsupported`-Fehler zurückgegeben.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Text- und Binärformat für eindimensionale Arrays, Element für Element gemäß dem deklarierten Typ kodiert.
- `encode_record_binary`, `decode_record_binary`: Binäre Feldsequenz für den anonymen Komposittyp `record` (OID 2249); Feld-Lasten werden in ihrem Typ unverändert belassen, Arrays wie `text[]` können verschachtelt werden.
- `encode_record_array_binary`, `decode_record_array_binary`: Binärer Hin- und Rückweg für `_record`-Arrays (OID 2287); Arraykopf und Längen jedes Elements werden einheitlich über festgrößen Structs geparst.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-Fixed-Size-Structs mit Big-Endian-`I32`/`U32`; Präfixe von Arrays und Kompositaufzeichnungen werden nicht mehr manuell per Byte-Offset geschnitten.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Standard-OID-Konstanten für `record`, `_record` und `unknown`; der `unknown`-Parameter wird in Text- und Binärformat als Text gebunden.

### SCRAM und MD5

- `ServerSecret`: Parst, erzeugt und gibt `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` aus.
- Client und Server wenden vor der PBKDF2-Ausführung SASLprep (RFC 4013) Normalisierung des Passworts an; falls die Normalisierung nicht möglich ist, wird auf die Rohbytes zurückgegriffen, was dem PostgreSQL-Verhalten entspricht.
- `ServerExchange`: Dreistufiges Server-Handshake; `client_first` liefert die `server-first-message` zurück, `client_final` validiert den Beweis und liefert die `server-final-message`.
- `ClientExchange`: clientseitiges Handshake; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Erzeugt die `md5(md5(password || user) || salt)`-Antwort für ältere PostgreSQL-Versionen.

### Logische Replikation

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) und `HotStandbyFeedback` (`'h'`) auf `CopyBoth`-Streams; beim Kodieren wird das äußere `CopyData`-Marker weggelassen, `parse` akzeptiert die Nutzlast ebenfalls.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate` sowie v2-Stream-Transaktionen, v3 `BeginPrepare ('b')`/Zweiphasencommit und die v4-Erweiterung `StreamAbort`; `Prepare` und `StreamPrepare` teilen dasselbe Layout und beginnen beide mit `flag`. Ab v2 folgt bei Stream-Transaktionen die `xid` unmittelbar nach dem `Message`/`Type`/`Relation`-Markerbyte, und `parse_in_stream` steht zur Verfügung.
- `PgOutputVersion`: `V1` bis `V4`; `StreamAbort` enthält in v2/v3 nur `xid` und `subxid`, v4 fügt `abort_lsn` und `abort_time` hinzu; Kodierung und Dekodierung wählen das Layout strikt nach Version.
- `TupleData`, `TupleValue`, `OldTuple`: Zero-Copy-Borrow der Frame-Bytes für die vier Spaltenwerttypen `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: Hexadezimale Anzeige und Parse im Format `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` und `PG_EPOCH_UNIX_DAY` liefern die Offsets relativ zur 2000-01-01-Ära.

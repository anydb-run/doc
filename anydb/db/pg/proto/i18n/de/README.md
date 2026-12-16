# anydb_pg_proto

Reiner Rust-Codec für das PostgreSQL-v3-Drahtprotokoll: Front-End- und Back-End-Nachrichten, bidirektionales SCRAM-SHA-256-Handshake, Text- und Binärformate, die mit `anydb_base::Datum` zusammenwirken, sowie `CopyBoth`- und `pgoutput`-v1-bis-v4-Codecs für die logische Replikation.

Keine Abhängigkeit von einer asynchronen Laufzeitumgebung, keine Sockets-Eigentümerschaft. Nachrichten entlehnen die empfangenen Bytes direkt; die Kodierung schreibt in ein vom Aufrufer implementiertes `WireBuf`, in das die Netzwerkschicht direkt in gepoolte Sendebuffer schreiben und die vier Bytes lange Länge an Ort und Stelle nachtragen kann. Framing und Zusammenführung werden von der Netzwerkschicht übernommen; dieses Crate validiert lediglich die Byte-Anzahlen und Parameteranzahlen pro Frame.

Für erweiterte Abfragen werden `Parse`-Parameter-OIDs, `Bind`-Parametern und Formatcodes inline bis zu üblichen Größen (8 Parameter, 2 Formatcodes) gespeichert; für diese Listen erfolgt keine Heap-Allozierung pro Nachricht. Die Heap-Allozierung greift erst, wenn die Inline-Kapazität überschritten wird.

Die Startphase unterstützt v3.0 bis v3.2: Die Schlüssellänge für `CancelRequest` und `BackendKeyData` wird aus der Drahtlänge ermittelt, und v3.2 kann Schlüssel von 4 bis 256 Bytes übertragen. `PG19_PARAMETER_STATUS` listet die Standardparameter auf, die ein Server nach Abschluss des PG-19-Starts melden sollte.

## Verwendung

### Nachrichten und Frames

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Die Startparameter entlehnen die Daten vom Builder; sie müssen bis zum Abschluss der Kodierung am Leben bleiben
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query und Sync sind zwei benachbarte Nachrichten; der Parser extrahiert sie sequenziell aus demselben Byte-Array
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Erweiterte Integer verwenden eine feste OID und ein Big-Endian-Binärformat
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

Entpackte Ergebnisse werden von den Eingabeytelen referenziert, daher muss die vorherige Nachricht vor der nächsten Analyse verworfen werden.

### Authentifizierung

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // In der Produktion stammt der Verifizierer aus pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Ein fester Nonce stellt Reproduzierbarkeit sicher; Server können zu ServerExchange::random wechseln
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

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; das `secret` in `CancelRequest` ist ein referenzierter Slice mit einer Längengrenze von 4 bis 256 Bytes. Startparameter exponieren `user`, `database`, `options` und `application_name` als Zugriffsmethoden.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: Protokollversionsnummern; `SslRequest { direct }` kennzeichnet eine direkte TLS-Verbindung, bei der das erste Byte das TLS ClientHello ist.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: PG-19-Startup-Verhandlungsparameter.
- `StartupParamBuilder`: concateniert `name\0value`-Parameterpaare; `StartupParam` referenziert seinen Byte-Iterator.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: bestimmt, ob der geteilte `p`-Marker als klares/MD5-Passwort oder als SASL-Antwort geparst wird.

### Back-End

- `BeMessage`: alle `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: vollständige Felder `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: fünfstelliger SQLSTATE; gebräuchliche Bedingungen sind als assoziierte Konstanten verfügbar; umfasst Transaktions-Timeout `25P04`, Idle-in-Transaction-Timeout `25P03`, Sperre nicht verfügbar `55P03`, Idle-Session-Timeout `57P05`, fehlgeschlagene Transaktion `25P02`, Deadlock `40P01` und in aktiver Transaktion nicht zulässige Operation `25001`.
- `FieldDescription`: Spaltenname, Tabellen-OID, Attributnummer, Typ-OID, Breite, Typmodifikator und Format; `new_array` erzeugt eine eindimensionale Array-Spalte und gibt `None` zurück, wenn der Elementtyp keine Array-OID besitzt.

### Kodierung und Grenzen

- `WireBuf`: Ziel-Interface für die Kodierung; `Vec<u8>` ist die Standardimplementierung; die Netzwerkschicht kann es für gepoolte Sendepuffer implementieren, um Nachrichten direkt in den Puffer zu schreiben.
- `MAX_FRAME_LEN`: Standardbegrenzung von 64 MiB pro Frame; eine deklarierte Länge, die diese Grenze überschreitet, wird abgelehnt.
- `MAX_UNAUTH_FRAME_LEN`: Frame-Begrenzung von 16 KiB, bevor die Authentifizierung abgeschlossen ist, um zu verhindern, dass nicht authentifizierte Verbindungen den Pufferspeicher aufblähen.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: Obergrenzen für die Parameteranzahl, die Anzahl der Ergebnisspalten und die Array-Elementanzahl.
- `MAX_SASL_METHOD`: Obergrenze für die Anzahl der SASL-Methoden, die in einer einzelnen Authentifizierungsanmeldung beworben werden.
- `MAX_STARTUP_PACKET_LEN`: Maximale Größe des Startup-Pakets, entspricht den 10000 Byte von PostgreSQL.

### Typ-OIDs und Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: einheitliche Zuordnung zwischen Scalar- und Array-OIDs, die `anydb_pg_err::OidMap` und `SqlType` direkt wiederverwendet, ohne eine separate Array-OID-Tabelle zu pflegen; `typlen` deckt Fixbreiten-Typen ab, `cstring` ist `-2`, `vector` ist variabler Länge.
- `DynamicOidMap`: erfasst dynamische OIDs vom Publisher anhand von `Type ('Y')` im Replikationsstrom; unterstützt bidirektionales Nachschlagen nach OID oder Typnamen für `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` und `vector`.
- `encode_datum_text`, `encode_datum_binary`: Ganzzahlen werden über `itoa` und Gleitkommazahlen über `zmij` direkt in den Ausgabepuffer geschrieben.
- `encode_datum_typed`: unterscheidet das Text-Präfix und die Binär-`is_cidr`-Flagge zwischen `inet` und `cidr` anhand des Spaltentyps; hängt ein `+00`-Offset an den `timestamptz`-Text an.
- `DecodeBuf`: Text- und Binärdaten; Text- und Byte-Zeichenketten verweisen auf die Eingabe, während `numeric`, maskierte `bytea`, `vector` und binäre `varbit` auf einen internen Puffer verweisen.
- Umfassend für `bool`, alle Ganzzahl-Breiten, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` sowie `numeric`.
- `pg_lsn` wird zu `Uint8` decodiert und `varbit`-Text zu `Text`; keiner von beiden verfügt über eine eigene Variante in `Datum`.
- `infinity` für `timestamp` und mehrdimensionale Arrays liegen außerhalb des darstellbaren Bereichs von `Datum`; es wird ein `Unsupported`-Fehler zurückgegeben.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Text- und Binärformate für eindimensionale Arrays, wobei jedes Element gemäß seinem deklarierten Typ kodiert wird.
- `encode_record_binary`, `decode_record_binary`: Binärfeldsequenz für anonyme komposite `record`-Typen (OID 2249); Feldinhalte werden unverändert gemäß ihrem jeweiligen Typ beibehalten, und Arrays wie `text[]` können verschachtelt werden.
- `encode_record_array_binary`, `decode_record_array_binary`: Binär-Round-Trip für `_record`-Arrays (OID 2287); Array-Kopf und jede Elementlänge werden einheitlich über eine Struct mit fester Größe geparst.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-Structs mit fester Größe, die Big-Endian-`I32`/`U32` verwenden; Array- und Komposit-Record-Präfixe werden nicht mehr manuell per Byte-Offset geschnitten.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Standard-OID-Konstanten für `record`, `_record` und `unknown`; `unknown`-Parameter werden in beiden Formaten (Text und Binär) als Text gebunden.

### SCRAM und MD5

- `ServerSecret`: Einlesen, Generieren und Ausgabe von `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Sowohl Client als auch Server wenden SASLprep (RFC 4013) auf das Passwort vor PBKDF2 an; falls keine Normalisierung möglich ist, wird auf die rohen Bytes zurückgegriffen – konsistent mit PostgreSQL.
- `ServerExchange`: dreistufiges serverseitiges Handshake; `client_first` liefert die `server-first-message` zurück, `client_final` verifiziert den Nachweis und liefert die `server-final-message` zurück.
- `ClientExchange`: clientseitiges Handshake; `first`, `final_message`, `verify_server_final`.
- `md5_password`: erzeugt die veraltete PostgreSQL-`md5(md5(password || user) || salt)`-Antwort.

### Logische Replikation

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) und `HotStandbyFeedback` (`'h'`) in einem `CopyBoth`-Stream; die Kodierung lässt die äußere `CopyData`-Markierung weg, und `parse` akzeptiert entsprechend die Nutzlast.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate` sowie v2-Streaming-Transaktionen, v3-`BeginPrepare ('b')`/Zwei-Phasen und v4-erweitertes `StreamAbort`; `Prepare` und `StreamPrepare` teilen sich dasselbe Layout, beide beginnen mit `flag`. Ab v2 legen Streaming-Transaktionen `xid` unmittelbar nach dem `Message`/`Type`/`Relation`-Markierungsbyte ab, und `parse_in_stream` wird bereitgestellt.
- `PgOutputVersion`: `V1` bis `V4`; `StreamAbort` enthält in v2/v3 nur `xid` und `subxid`, v4 fügt `abort_lsn` und `abort_time` hinzu; Kodierung und Dekodierung wählen das Layout strikt nach Version aus.
- `TupleData`, `TupleValue`, `OldTuple`: kopieloses Leihen von Frame-Bytes für die vier Spaltenwerttypen `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: hexadezimale Anzeige und Auswertung von `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` und `PG_EPOCH_UNIX_DAY` liefern Offsets ab der Epoche 2000-01-01.

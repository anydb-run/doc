# anydb_pg_proto

Ein reiner Rust-Kodeierer/Entcodeierer für das PostgreSQL-v3-Linienprotokoll: Frontend- und Backend-Nachrichten, bidirektionaler SCRAM-SHA-256-Handshake, Anbindung an die Text- und Binärformate von `anydb_base::Datum` sowie die für die logische Replikation erforderliche Kodierung/Dekodierung von `CopyBoth` und `pgoutput` v1–v4.

Keine Abhängigkeit von einem asynchronen Laufzeitsystem, kein Halten eines Sockets. Nachrichten leihen sich die empfangenen Bytes direkt; bei der Kodierung wird in den vom Aufrufer implementierten `WireBuf` geschrieben, sodass die Netzwerkschicht direkt in gepoolte Sendeblöcke schreiben und die vier Byte lange Länge an Ort und Stelle nachtragen kann. Fragmentierung und Paketverklebung übernimmt die Netzwerkschicht; dieses Crate prüft lediglich die Byteanzahl pro Frame und die Anzahl der Parameter.

Die OID-Parameter von `Parse` für erweiterte Abfragen sowie die Parameterwerte und Formatcodes von `Bind` werden bei üblichen Größen direkt inline gespeichert (8 Parameter, 2 Formatcodes). Für diese Listen wird pro Nachricht kein separater Heap-Speicher zugewiesen; erst bei Überschreiten der Inline-Kapazität wird auf den Heap ausgewichen.

Die Initialisierungsphase unterstützt v3.0 bis v3.2: Die Schlüssellängen von `CancelRequest` und `BackendKeyData` werden entsprechend der übermittelten Länge geparst; v3.2 kann Schlüssel von 4 bis 256 Bytes enthalten. `PG19_PARAMETER_STATUS` liefert die Standardparameter, die nach Abschluss der PG-19-Initialisierung zurückgesendet werden sollen.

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
  // Initialisierungsparameter leihen sich den Builder; sie müssen bis zum Abschluss der Kodierung bestehen bleiben
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Abfrage und Sync sind zwei benachbarte Nachrichten, die vom Parser nacheinander aus demselben Bytebereich entnommen werden
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Erweiterte Ganzzahlentypen verwenden feste OIDs und das Big-Endian-Binarformat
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

Ein vollständiges Beispiel findet sich in `examples/wire_round_trip.rs`.

Die Dekodierungsergebnisse leihen sich die Eingabebytes; daher muss die vorherige Nachricht vor dem nächsten Parsen verworfen werden.

### Authentifizierung

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // In einer echten Bereitstellung stammt der Verifier aus pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Ein fester Nonce erleichtert die Reproduzierbarkeit; der Server kann stattdessen ServerExchange::random verwenden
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

Ein vollständiges Beispiel findet sich in `examples/scram_handshake.rs`.

## Schnittstellen

### Initialisierung und Frontend

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; das `secret` von `CancelRequest` ist ein Slice, der auf die Bytes verweist, mit einer Längenbeschränkung von 4 bis 256 Bytes. Für Initialisierungsparameter stehen Zugriffsmethoden für `user`, `database`, `options` und `application_name` bereit.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: Protokollversionsnummern; `SslRequest { direct }` kennzeichnet eine direkte TLS-Verbindung, bei der das erste Byte bereits ein TLS ClientHello ist.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: Initialisierungsparameter für die PG-19-Aushandlung.
- `StartupParamBuilder`: Fügt Parameterpaare im Format `name\0value` zusammen; `StartupParam` iteriert über die zugehörigen Bytes.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: Bestimmt, ob das gemeinsame `p`-Flag als Klartext-/MD5-Passwort oder als SASL-Antwort geparst wird.

### Backend

- `BeMessage`: Alle `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: Die vollständigen Felder `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: Fünf Byte SQLSTATE; häufig verwendete Bedingungen werden über zugehörige Konstanten bereitgestellt. Enthalten sind u. a. Transaktionszeitüberschreitung `25P04`, Zeitüberschreitung bei inaktiver Transaktion `25P03`, nicht verfügbare Sperre `55P03`, Zeitüberschreitung bei inaktiver Sitzung `57P05`, fehlgeschlagene Transaktion `25P02`, Deadlock `40P01` sowie in einer aktiven Transaktion nicht zulässige Operation `25001`.
- `FieldDescription`: Spaltenname, Tabellen-OID, Attributnummer, Typ-OID, Breite, Typmodifikator und Format; `new_array` erzeugt eine eindimensionale Array-Spalte. Wenn der Elementtyp keine Array-OID besitzt, wird `None` zurückgegeben.

### Kodierung und Beschränkungen

- `WireBuf`: Schnittstelle für das Kodierungsziel; `Vec<u8>` ist die Standardimplementierung. Die Netzwerkschicht kann sie für gepoolte Sendeblöcke implementieren, sodass Nachrichten direkt in diese Blöcke geschrieben werden können.
- `MAX_FRAME_LEN`: Standardmäßig ist die Obergrenze für einen einzelnen Frame 64 MiB; eine deklarierte Länge, die diese Obergrenze überschreitet, wird abgelehnt.
- `MAX_UNAUTH_FRAME_LEN`: Die Obergrenze für einen einzelnen Frame vor Abschluss der Authentifizierung beträgt 16 KiB, um eine Vergrößerung der Puffer bei nicht authentifizierten Verbindungen zu vermeiden.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: Obergrenzen für die Anzahl von Parametern, Ergebnisspalten bzw. Array-Elementen.
- `MAX_SASL_METHOD`: Obergrenze für die Anzahl der während einer Authentifizierungsanfrage angekündigten SASL-Mechanismen.
- `MAX_STARTUP_PACKET_LEN`: Maximale Größe für Startpakete, entspricht den 10000 Bytes von PostgreSQL.

### Typ-OIDs und Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: Einheitliche Zuordnung von skalaren und Array-OIDs; `anydb_pg_err::OidMap` und `SqlType` werden direkt wiederverwendet, sodass keine redundante Tabelle für Array-OIDs gepflegt wird; `typlen` gilt für Typen mit fester Breite, `cstring` ist `-2`, `vector` ist variabel.
- `DynamicOidMap`: Lernt dynamische OIDs des Publishers anhand von `Type ('Y')` im Replikationsstrom und ermöglicht die bidirektionale Abfrage von `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` und `vector` über OID oder Typnamen.
- `encode_datum_text`, `encode_datum_binary`: Ganzzahlen werden mit `itoa`, Gleitkommazahlen mit `zmij` direkt in den Ausgabepuffer geschrieben.
- `encode_datum_typed`: Unterscheidet je nach Spaltentyp die Textpräfixe von `inet` und `cidr` sowie das binäre `is_cidr`-Flag; bei `timestamptz` wird im Textformat der Offset `+00` angehängt.
- `DecodeBuf`: Dekodiert Text und Binärdaten; für Text und Byteketten werden Eingabedaten übernommen, während `numeric`, das maskierte `bytea`, `vector` und binäres `varbit` interne Puffer verwenden.
- Deckt `bool`, alle Ganzzahlbreiten, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` und `numeric` ab.
- `pg_lsn` wird als `Uint8` dekodiert, `varbit`-Text als `Text`; beide verfügen in `Datum` über keine eigenständige Variante.
- `infinity` bei `timestamp` sowie mehrdimensionale Arrays liegen außerhalb des darstellbaren Bereichs von `Datum` und führen zu einem `Unsupported`-Fehler.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Text- und Binärformate für eindimensionale Arrays; jedes Element wird entsprechend seinem deklarierten Typ kodiert.
- `encode_record_binary`, `decode_record_binary`: Binäre Feldsequenz für anonyme zusammengesetzte `record`-Typen (OID 2249); die Feldinhalte bleiben gemäß ihrem jeweiligen Typ unverändert erhalten, verschachtelte Arrays wie `text[]` sind möglich.
- `encode_record_array_binary`, `decode_record_array_binary`: Binäre Hin- und Rückübertragung von `_record`-Arrays (OID 2287); Arraykopf sowie die Länge jedes Elements werden einheitlich anhand einer Struktur mit fester Länge analysiert.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: `zerocopy`-Strukturen mit fester Länge, die Big-Endian-`I32`/`U32` verwenden; Präfixe von Arrays und zusammengesetzten Datensätzen werden nicht mehr manuell anhand von Byte-Offsets zerlegt.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Standard-OID-Konstanten für `record`, `_record` und `unknown`; Parameter vom Typ `unknown` werden sowohl im Text- als auch im Binärformat als Text gebunden.

### SCRAM und MD5

- `ServerSecret`: Analysiert, generiert und gibt `SCRAM-SHA-256$<Anzahl der Iterationen>:<Salt>$<StoredKey>:<ServerKey>` aus.
- Client und Server wenden vor PBKDF2 SASLprep (RFC 4013) auf das Passwort an; bei fehlender Normalisierung werden die ursprünglichen Bytes verwendet, analog zu PostgreSQL.
- `ServerExchange`: Dreistufiger Handshake des Servers; `client_first` liefert die `server-first-message`, `client_final` überprüft den Nachweis und liefert die `server-final-message`.
- `ClientExchange`: Handshake des Clients; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Erzeugt die veraltete PostgreSQL-Antwort `md5(md5(password || user) || salt)`.

### Logische Replikation

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) und `HotStandbyFeedback` (`'h'`) im `CopyBoth`-Strom; bei der Kodierung wird die äußere `CopyData`-Markierung weggelassen, `parse` erwartet ebenfalls nur den Nutzteil.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate` sowie transaktionale Ströme ab v2, `BeginPrepare ('b')`/zweistufige Transaktionen ab v3 und `StreamAbort` als Erweiterung ab v4; `Prepare` und `StreamPrepare` haben dieselbe Struktur und beginnen jeweils mit `flag`. Ab v2 folgt bei transaktionalen Strömen unmittelbar nach den Markierungsbytes von `Message`/`Type`/`Relation` die `xid`; zusätzlich wird `parse_in_stream` bereitgestellt.
- `PgOutputVersion`: `V1` bis `V4`; `StreamAbort` enthält in v2/v3 nur `xid` und `subxid`, in v4 werden zusätzlich `abort_lsn` und `abort_time` hinzugefügt. Bei Kodierung und Dekodierung wird die Struktur streng entsprechend der Version ausgewählt.
- `TupleData`, `TupleValue`, `OldTuple`: Die vier Spaltentypen `'n'`, `'u'`, `'t'`, `'b'` leihen Frame-Bytes per Zero-Copy aus.
- `PgLsn`: Hexadezimale Anzeige und Parsing im Format `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` und `PG_EPOCH_UNIX_DAY` liefern den Epoch-Offset für 2000-01-01.

# anydb_base

Die in allen Schichten von anydb gemeinsam benutzten Grundtypen: Organisations- und Objektidentifikatoren, Berechtigungsbits, Schlüsselbereiche, Versionszeitstempel, PostgreSQL-Zahltypen, Zero-Copy-`Datum`, Spalten-Mikrobatches sowie einheitliche Fehler.

Dieses Modul hängt ausschließlich von `anydb_int` ab und enthält keinerlei I/O-Operationen. Übergeordnete Module nutzen es zur Beschreibung von Organisationsisolation, Keyspace-Grenzen, Netzwerk-Übertragungstypen und Fehlersemantik.

`OwnedDatum`, `SqlDecimal` und Zeitstempeltypen werden konkurrenzfähig von der SQL-Engine, der Zeilenkodierung in `core/tuple` sowie dem Dekodierungspfad in `kv/tikv` verwendet. Daher bleiben hochpräzise Dezimal- und zeitbezogene Abhängigkeiten auf Crate-Ebene gemeinsam und werden nicht nach SQL-Dialekten in unterschiedliche Features aufgeteilt.

## CPU-Messung pro Anfrage

`cpu::CpuMeter` liest die Thread-CPU-Uhr beim Start und Ende asynchroner Aufgaben. Aufgeschobene Wartezeiten auf Netzwerk und Sperren werden nicht abgerechnet. Das Einzel-CPU-Limit der Standardgruppe verwalteter Dienste beträgt 1 Sekunde.

`UsageSlice` ist ein fester 128-Byte-Datensatz, den die Worker-Kerne an den Collector übergeben. `user_id` ist die stabile Datenbank-Benutzer-ID bei der Authentifizierung; null bedeutet nicht zugewiesen. `cpu_ns` speichert Thread-CPU-Nanosekunden und wird nach Benutzeraufsummierung umgerechnet. Anmelderollen und Diagnosen in Mikrosekunden nehmen nicht an der Abrechnung teil.

## Verwendungsbeispiel

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organisation 0 ist für Systemkataloge reserviert; Geschäftorganisationen müssen von Null verschieden sein.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Linksgeschlossenes, rechts offenes Intervall [prefix, strinc(prefix)); ein Präfix aus durchgehend 0xFF kann bis zum Ende des Keyspace erweitert werden.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-Zahltypen unterstützen NaN sowie positive und negative Unendlichkeit.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Spalten-Mikrobatches speichern Spalten fester Breite und verwenden ein separates Bitmap zur Erfassung von Nullwerten.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Schnittstelle

### Identität und Berechtigungen

- `OrgId`: Organisationsidentifikator vom Typ `u64`; `SYS` entspricht 0 und ist für Systemkataloge reserviert. `check_user` lehnt Systemorganisationen ab.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: Bezeichner für Objekte in vierstufigen Namensräumen und Verzeichnissen.
- `RoleScope`: Verwaltungsbereich einer Rolle — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Diese Definition ist im gesamten Codebase eindeutig; `to_u8` / `from_u8` werden für die Kodierung und Dekodierung von Metadaten bereitgestellt.
- `StorageEpoch`: Speicher-Ära. `advance` dient zur Implementierung einer O(1)-Ausschneidung und zur Isolation abgelaufener Aufgaben.
- `PrivFlag`: Berechtigungsbits für `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` und `MAINTAIN`; unterstützt bitweise Operationen sowie die `ALL`-Kombination.

### Speicherungsschichtung

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; der Hot-Pfad ist standardmäßig `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: Schichtungs- und Schreibstrategie für `Copy`; `HOT_ONLY` ist der Standardwert ohne Overhead; `is_hot_only` und `allows_write` sind `const fn`; `Cold` oder `ReadOnly` lehnen Schreibvorgänge jeweils ab.

### Schlüsselbereiche

- `KeyBound`: Drei Endpunkttypen — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: Halboffenes Intervall `[begin, end)`; bietet `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` und `fingerprint`.
- `strinc`: Direkte Nachfolge eines Präfixes; ein leeres Präfix oder ein Präfix aus durchgehend `0xFF` liefert `None`.

### Version und Keyspace

- `Tso`: Von TiKV PD zugewiesenes 64-Bit-monoton steigendes Zeitstempel-Orakel (46 Bit obere physikalische Millisekunden + 18 Bit unterer logischer Zähler); bietet `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: Validiert die 24-Bit-Cluster-Keyspace-ID von TiKV API v2 (Obergrenze `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` gibt 4 Bytes `[b'x', b2, b1, b0]` aus; `api_v2_upper_bound` liefert die exklusive Obergrenze, wobei der letzte Keyspace `[b'y']` zurückgibt, um der TiKV-Regel für nicht leeres `end_key` zu genügen.
- `KeyPrefix`: Stack-inlinierter physischer Schlüsselpräfix (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); bietet `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` und `range`.
- `RootScope`: Clusterweites Root-Isolationsscope von TiKV, umfasst `Default` (`"anydb"`), `Named` (über `named` konstruiert; validiert Nichtleerheit und Abwesenheit von `'/'`) sowie `Id(KeyspaceId)`.

### Zahlen und Typen

- `PgNumeric`: Endliche Dezimalzahlen sowie `NaN`, `Infinity`, `-Infinity`; Sortierung folgt PostgreSQL; unterstützt Parsing, Formatierung und Rundung halbe Werte weg von Null.
- `SqlType`: Inbuilt-Typen von PostgreSQL 19, vorzeichenlose und erweiterte Typen (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`) sowie `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` von MariaDB und Oracle; `oid` / `from_oid` für bidirektionale Umwandlung, erweiterte Typen tragen zusätzlich Forward-/Reverse-Array-OID-Mappings.
- `OidMap`: Native PostgreSQL-OIDs sowie der fixe Erweiterungs-Range `EXT_BASE`.

### Datenmodell

- `Datum<'a>`: Leihet Text, Byte-Strings und Zahlenwerte aus, um ein nullkopiefreies Decodieren zu ermöglichen; umfasst außerdem `Date` (Tage seit dem Unix-Epochenbeginn), `Time` / `TimeTz` (Mikrosekunden), `Interval`, `Vector`, `Oid` und `Jsonb`.
- `OwnedDatum`: Hält Text, Byte-Strings und Vektoren in Besitz und kann diese erneut als `Datum` leihen.
- Der PostgreSQL-`interval`-Typ, dargestellt durch die drei Komponenten Monat, Tag und Mikrosekunden; Monat und Tag sind kalenderbasierte Zeitgrößen, keine Werte mit fester Dauer.
- Eine Zeilenstruktur, die 16 Werte direkt inline in einem `SmallVec` speichert.
- Enthält Puffer für Spalten mit fester Breite, ein Nullwert-Bitmaskenfeld sowie `SelVec` zur Auswahl aktiver Zeilen; `SelVec` unterstützt die Auswahl aller Zeilen und Bitmasken.

### Timeout

- Fünf Timeout-Kategorien – Anweisung, Transaktion, Inaktivität innerhalb einer Transaktion, Warten auf Sperren und Sitzungsinaktivität. `sqlstate` und `message` entsprechen dem SQLSTATE bzw. dem ursprünglichen Nachrichtentext von PostgreSQL 19; `is_fatal` unterscheidet zwischen `ERROR` und `FATAL`.
- Ein striktes Obergrenzenlimit auf Organisations-, Datenbank- oder Rollenebene. `strict_multi_org` liefert den Standardwert für die Multi-Organisation-Isolierung; `0` bedeutet, dass auf dieser Ebene keine Begrenzung besteht. `validate_child` lehnt Kindereinstellungen ab, die lockerer sind als die der übergeordneten Ebene; `validate_explicit_set` lehnt Werte außerhalb des zulässigen Bereichs sowie ein explizit gesetztes `0` ab, wenn die übergeordnete Ebene einen Wert ungleich Null hat (zur Vererbung ist `RESET` erforderlich); `clamp_to` zieht bestehende Einstellungen zur Laufzeit auf die Obergrenze der übergeordneten Ebene herunter.
- Der von der Sitzung angeforderte Timeout-Wert; `0` bedeutet, dass kein Timeout angefordert wurde und keine nicht-nullige Obergrenze umgangen werden kann.
- `resolve` wählt den kleinsten von Null verschiedenen Wert aus den vier Ebenen Sitzungsanforderung, Organisation, Datenbank und Rolle; `lock_ttl_cap_ms` wird ausschließlich durch die letzten drei Ebenen bestimmt und es gilt keine prozessweite globale Obergrenze.
- `resolve_conn_limit`: Wählt die kleinste gültige Obergrenze für Verbindungen aus den Ebenen Organisation, Datenbank und Rolle; `0` oder ein negativer Wert bedeutet, dass auf dieser Ebene keine Begrenzung besteht oder die übergeordnete Ebene übernommen wird. Wenn keine der drei Ebenen eine Begrenzung festlegt, wird `0` zurückgegeben.
- Enthält drei Gruppen von `Instant`-Ablaufzeiten für Anweisungen, Transaktionen und Sperren sowie `effective_deadline`, `remaining_ms`, `remaining_dur` und `expired_kind`. Bei gleichzeitiger Fälligkeit hat das Sperren-Timeout Vorrang; das Transaktions-Timeout tritt zuerst ein, da seine Stufe `FATAL` ist.

### Fehler & Hilfsfunktionen

- Klassifizierte Fehler. `sqlstate` entspricht dem PostgreSQL-SQLSTATE, `is_retryable` kennzeichnet wiederholbare Konflikte und `to_pg_diag` wandelt ihn in Diagnoseinformationen für die Netzwerkübertragung um.
- Mappt die Felder `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` aus der PostgreSQL-v3-`ErrorResponse`; stellt `with_detail`, `with_hint`, `with_position`, `with_object` sowie Konstruktoren für gängige Fehlerszenarien bereit.
- `pg_err`: 269 SQLSTATE-Konstanten und 3.603 Fehlermeldungsvorlagen, die von `tool/pgErrSync.js` aus PostgreSQL 19 generiert wurden; `lookup_errmsg_sqlstate` gleicht wörtliche Textfragmente mit Meldungen ab und gibt den SQLSTATE zurück.
- `Result<T>`: Ein Result-Alias, der stets `Error` verwendet.
- `crc32`, `now_us`: Erfassen Prüfsummen sowie eine grobe Uhr mit Mikrosekundengenauigkeit.

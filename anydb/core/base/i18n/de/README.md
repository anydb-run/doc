# anydb_base

Grundlegende Typen, die über alle Schichten von anydb hinweg gemeinsam genutzt werden: Org- und Objekt-Identifikatoren, Privilegienbits, Schlüsselbereiche, Versionsstempel, PostgreSQL-Zahlen, Zero-Copy-`Datum`, spaltenbasierte Mikro-Batches sowie einheitliche Fehler.

Es hängt ausschließlich von `anydb_int` ab und führt keine I/O-Operationen durch. Übergeordnete Schichten nutzen es zur Beschreibung der Org-Isolation, der Grenzen des Schlüsselraums, der Drahttypen und der Fehlersemantik.

`OwnedDatum`, `SqlDecimal` und Zeitstempeltypen werden gleichzeitig von der SQL-Engine, der Zeilenkodierung von `core/tuple` und dem Dekodierungspfad von `kv/tikv` verwendet. Abhängigkeiten von hochpräzisen Dezimal- und Zeitwerten bleiben daher auf Crate-Ebene gemeinsam und werden nicht nach SQL-Dialekten in Features aufgeteilt.

## Verwendung

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0 ist für den Systemkatalog reserviert; geschäftliche Orgs müssen ungleich null sein.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Halboffenes Intervall [prefix, strinc(prefix)); ein Präfix aus lauter 0xFF erstreckt sich bis zum Ende des Schlüsselraums.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-Zahlen unterstützen NaN sowie positives und negatives Unendlich.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Spaltenbasierte Mikro-Batches speichern Spalten mit fester Breite und verwenden ein separates Bitmap, um Nullwerte zu erfassen.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Schnittstelle

### Identität und Privilegien

- `OrgId`: ein `u64`-Org-Identifikator; `SYS` ist 0 und für den Systemkatalog reserviert. `check_user` weist die System-Org zurück.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: vierstufige Namensraum- und Katalogobjekt-Identifikatoren (`ScopeId` stellt die führende Isolation für gemeinsam genutzte Vorlagen von Mode A bereit; `ColId` dient zudem als Fory-Tag-ID).
- `RoleScope`: die administrative Reichweite einer Rolle — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Sie wird im gesamten Repository einheitlich definiert; `to_u8` / `from_u8` stehen für die Kodierung und Dekodierung von Metadaten zur Verfügung.
- `StorageEpoch`: die Speicherungs-Generation. `advance` wird für eine O(1)-Trunkierung sowie zur Isolation veralteter Aufgaben verwendet.
- `PrivFlag`: Privilegienbits für `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` und `MAINTAIN`, mit Unterstützung für bitweise Operationen und die Kombination `ALL`.

### Speicherungsschichtung

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; der Hot-Pfad verwendet standardmäßig `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: Schichtung und Schreibrichtlinie für `Copy`; `HOT_ONLY` ist die standardmäßige Option ohne Overhead; `is_hot_only` und `allows_write` sind `const fn`; sowohl `Cold` als auch `ReadOnly` lehnen Schreibvorgänge ab.

### Schlüsselbereiche

- `KeyBound`: drei Endpunkttypen — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: halboffenes Intervall `[begin, end)`; stellt `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` und `fingerprint` bereit.
- `strinc`: unmittelbarer Nachfolger eines Präfixes; gibt `None` für ein leeres Präfix oder ein ausschließlich aus `0xFF` bestehendes Präfix zurück.

### Version und Keyspace

- `Tso`: ein 64-Bit-monotones Timestamp-Oracle, das von TiKV PD zugewiesen wird (46 hochwertige Bits für physische Millisekunden + 18 niederwertige Bits für den logischen Zähler); stellt `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` bereit.
- `KeyspaceId`: validiert die 24-Bit-Cluster-Keyspace-ID für TiKV API v2 (Obergrenze `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` gibt 4 Bytes `[b'x', b2, b1, b0]` aus; `api_v2_upper_bound` liefert die exklusive Obergrenze und gibt für den letzten Keyspace `[b'y']` zurück, um der TiKV-Regel für nicht leere `end_key` zu entsprechen.
- `KeyPrefix`: physischer Schlüsselpräfix in einem Inline-Stack (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); stellt `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` und `range` bereit.
- `RootScope`: Isolationsscope auf TiKV-Clusterebene, der `Default` (`"anydb"`), `Named` (erstellt über `named`; validiert auf Nicht-Leere und Freiheit von `'/'`) sowie `Id(KeyspaceId)` umfasst.

### Zahlen und Typen

- `PgNumeric`: endliche Dezimalzahlen sowie `NaN`, `Infinity`, `-Infinity`; die Sortierung entspricht PostgreSQL; unterstützt Parsing, Formatierung und Rundung nach dem Half-Away-From-Zero-Verfahren.
- `SqlType`: eingebaute Typen von PostgreSQL 19, vorzeichenlose und erweiterte Breitentypen (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`) sowie `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` aus MariaDB und Oracle; `oid` / `from_oid` sind bidirektional, und erweiterte Typen enthalten zudem Zuordnungen von Array-OIDs in Vorwärts- und Rückwärtsrichtung.
- `OidMap`: native PostgreSQL-OIDs und der feste Erweiterungsbereich `EXT_BASE`.

### Datenmodell

- `Datum<'a>`: übernimmt Text, Byte-Strings und numerische Werte für die Zero-Copy-Dekodierung; umfasst außerdem `Date` (Tage seit der Unix-Epoche), `Time` / `TimeTz` (Mikrosekunden), `Interval`, `Vector`, `Oid` und `Jsonb`.
- `OwnedDatum`: besitzt Text, Byte-Strings und Vektoren und kann als `Datum` erneut ausgeliehen werden.
- `PgInterval`: Dreiteilige Darstellung des PostgreSQL-`interval` in Monaten, Tagen und Mikrosekunden, wobei Monate und Tage kalenderbasierte Größen und keine festen Zeitspannen sind.
- `RowSlice<'a>`: Eine Zeile, die 16 Werte direkt in einer `SmallVec` speichert.
- `BatchChunk`: Ein Spaltenpuffer fester Breite, ein Null-Bitmap und ein `SelVec` zur Auswahl aktiver Zeilen; `SelVec` unterstützt die Auswahl aller Zeilen sowie Bitmap-Masken.

### Timeout

- `TimeoutKind`: Fünf Timeout-Kategorien – Anweisung, Transaktion, Inaktivität in einer Transaktion, Wartezeit auf eine Sperre und Sitzungsinaktivität. `sqlstate` und `message` entsprechen dem SQLSTATE und dem ursprünglichen Nachrichtentext von PostgreSQL 19; `is_fatal` unterscheidet zwischen `ERROR` und `FATAL`.
- `TimeoutCeiling`: Eine feste Obergrenze auf Org-, Datenbank- oder Rollenebene. `strict_multi_org` liefert den Standardwert für die Isolation mehrerer Organisationen; `0` bedeutet, dass auf dieser Ebene keine Begrenzung gilt. `validate_child` lehnt eine Einstellung auf untergeordneter Ebene ab, wenn sie lockerer ist als die des übergeordneten Elements; `validate_explicit_set` lehnt sowohl Werte außerhalb des zulässigen Bereichs als auch eine explizite `0` ab, wenn das übergeordnete Element einen Wert ungleich Null hat (verwenden Sie stattdessen `RESET`, um die Einstellung zu erben); `clamp_to` schränkt bestehende Einstellungen zur Laufzeit auf die Obergrenze des übergeordneten Elements ein.
- `TimeoutCfg`: Der von der Sitzung angeforderte Timeout-Wert; `0` bedeutet, dass kein Timeout angefordert wurde und keine Obergrenze ungleich Null umgangen werden kann.
- `EffectiveTimeout`: `resolve` wählt den kleinsten von Null verschiedenen Wert aus den vier Ebenen – Sitzungsanforderung, Organisation, Datenbank und Rolle; `lock_ttl_cap_ms` wird ausschließlich durch die letzten drei Ebenen bestimmt, ohne eine prozessweite globale Obergrenze.
- `resolve_conn_limit`: Wählt die kleinste effektive Obergrenze für Verbindungen aus den Ebenen Organisation, Datenbank und Rolle; `0` oder ein negativer Wert bedeutet auf dieser Ebene keine Begrenzung oder Vererbung. Wenn keine der drei Ebenen eine Begrenzung festlegt, wird `0` zurückgegeben.
- `TimeoutBudget`: Drei Sätze von `Instant`-Fristen für Anweisungen, Transaktionen und Sperren, die `effective_deadline`, `remaining_ms`, `remaining_dur` und `expired_kind` bereitstellen. Bei Gleichstand haben Sperr-Timeouts Vorrang; Transaktions-Timeouts werden zuerst gemeldet, da sie `FATAL` sind.

### Fehler & Hilfsfunktionen

- `Error`: Kategorisierte Fehler. `sqlstate` entspricht dem PostgreSQL-SQLSTATE, `is_retryable` kennzeichnet wiederholbare Konflikte, und `to_pg_diag` konvertiert den Fehler in ein über das Netzwerk übertragbares Diagnoseobjekt.
- `PgDiag`: Mapping der Felder `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` der PostgreSQL-v3-`ErrorResponse`; bietet `with_detail`, `with_hint`, `with_position`, `with_object` sowie Konstruktoren für häufige Fehlerfälle.
- `pg_err`: 269 SQLSTATE-Konstanten und 3.603 Fehlermeldungsvorlagen, generiert aus PostgreSQL 19 über `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` erfasst Meldungen anhand wörtlicher Fragmente und liefert den SQLSTATE zurück.
- `Result<T>`: Ein Ergebnis-Alias, der stets `Error` verwendet.
- `crc32`, `now_us`: Ermitteln Prüfsummen und stellen eine grob granulare Uhr mit Mikrosekundenauflösung bereit.

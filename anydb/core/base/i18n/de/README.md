# anydb_base

Grundtypen, die alle Schichten von anydb gemeinsam nutzen: Mandanten- und Objektidentifikatoren, Berechtigungsbits, Schlüsselbereiche, Versionsstempel, PostgreSQL-Zahlen, Zero-Copy-`Datum`, spaltenbasierte Mikro-Batches und einheitliche Fehlerbehandlung.

Es hängt nur von `anydb_int` ab und führt keine I/O durch. Die darüberliegenden Schichten nutzen es zur Beschreibung der Mandantenisolation, der Schlüsselraumschranken, der Laufzeittypen und der Fehlersemantik.

`OwnedDatum`, `SqlDecimal` und die Zeitstempeltypen werden gleichzeitig von der SQL-Engine, der Zeilenkodierung in `core/tuple` und dem Dekodierungspfad in `kv/tikv` verwendet. Daher bleiben hochpräzise Dezimalzahlen und Zeitabhängigkeiten auf Crate-Ebene gemeinsam genutzt und werden nicht nach SQL-Dialekten aufgeteilt.

## Verwendung

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Mandant 0 ist für das Systemverzeichnis reserviert; Geschäftsmandanten müssen eine von null verschiedene ID aufweisen.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Halboffenes Intervall [prefix, strinc(prefix)); ein vollständig aus 0xFF bestehendes Präfix erstreckt sich bis zum Ende des Schlüsselraums.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric unterstützt NaN sowie positives und negatives Unendlich.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Spaltenbasierte Mikro-Batches speichern Spalten fester Breite und verwenden ein separates Bitmap zur Erfassung von NULL-Werten.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Schnittstellen

### Identifikatoren und Berechtigungen

- `TenantId`: Mandanten-ID als `u64`; `SYS` entspricht 0 und ist für das Systemverzeichnis reserviert; `check_user` lehnt Systemmandanten ab.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: IDs für Objekte in vier Namensraumebenen und Verzeichnissen (`ScopeId` dient in Mode A der Isolation gemeinsamer Vorlagen; `ColId` wird gleichzeitig als Fory-Tag-ID verwendet).
- `RoleScope`: Administrativer Geltungsbereich einer Rolle: `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`. Die Definition ist im gesamten Repository eindeutig; `to_u8` / `from_u8` dienen der Kodierung und Dekodierung von Metadaten.
- `StorageEpoch`: Speicher-Generation; `advance` wird für O(1)-Trunkation und die Isolierung veralteter Aufgaben verwendet.
- `PrivFlag`: Berechtigungsbits für `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`; unterstützt Bitoperationen und die Kombination mit `ALL`.

### Speicherschichtung

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; der Hot-Pfad verwendet standardmäßig `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: Schichtung und Schreibrichtlinie für `Copy`; `HOT_ONLY` ist der Zero-Overhead-Standardwert, `is_hot_only` und `allows_write` sind `const fn`; sowohl `Cold` als auch `ReadOnly` lehnen Schreibvorgänge ab.

### Schlüsselintervalle

- `KeyBound`: Drei Endpunktarten: `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: Halboffenes Intervall `[begin, end)`; stellt `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` und `fingerprint` bereit.
- `strinc`: Der unmittelbar folgende Nachfolger eines Präfix; ein leeres Präfix oder ein Präfig aus durchgehend `0xFF` liefert `None` zurück.

### Versionen und Schlüsselräume

- `Tso`: Ein 64-Bit-monotones Timestamp Oracle, das von TiKV PD zugewiesen wird (oberste 46 Bits: physikalische Millisekunden + unterste 18 Bits: logischer Zähler); stellt `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` bereit.
- `KeyspaceId`: Validiert die 24-Bit-Cluster-Keyspace-ID für TiKV API v2 (Obergrenze `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` gibt 4 Bytes `[b'x', b2, b1, b0]` aus; `api_v2_upper_bound` liefert die exklusive Obergrenze, wobei der letzte Keyspace `[b'y']` zurückgibt, um der TiKV-Vorgabe für nicht leere `end_key`-Werte zu entsprechen.
- `KeyPrefix`: Physischer Schlüsselpräfix mit inline-Stackspeicherung (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); stellt `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` und `range` bereit.
- `RootScope`: Clusterbreiter Wurzelisolationsschwerpunkt für TiKV; umfasst `Default` (`"anydb"`), `Named` (mit `named` konstruiert, auf Nichtleerheit und Abwesenheit von `'/'` validiert) sowie `Id(KeyspaceId)`.

### Zahlenwerte und Typen

- `PgNumeric`: Endliche Dezimalzahlen plus `NaN`, `Infinity`, `-Infinity`; die Sortierung folgt PostgreSQL; unterstützt Parsing, Formatierung und Half-Away-from-Zero-Rundung.
- `SqlType`: Eingebaute Typen von PostgreSQL 19, vorzeichenlose und erweiterte Typen mit größerer Bitbreite (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`) sowie `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` aus MariaDB und Oracle; `oid` / `from_oid` bieten eine bidirektionale Zuordnung, erweiterte Typen stellen zusätzlich die Vorwärts- und Rückwärtszuordnung von Array-OIDs bereit.
- `OidMap`: Native PostgreSQL-OIDs und der feste Erweiterungsbereich `EXT_BASE`.

### Datenmodell

- `Datum<'a>`: Lehnt Text, Bytefolgen und Zahlen aus und ermöglicht eine nullkopierende Dekodierung; zusätzlich `Date` (Tage seit dem Unix-Epoch), `Time` / `TimeTz` (Mikrosekunden), `Interval`, `Vector`, `Oid` und `Jsonb`.
- `OwnedDatum`: Besitzt Text, Bytefolgen und Vektoren und kann diese als `Datum` erneut ausleihen.
- `PgInterval`: Dreiteilige Darstellung des PostgreSQL-`interval` mit Monaten, Tagen und Mikrosekunden; Monate und Tage sind
- `RowSlice<'a>`: Eine Zeile mit 16 inline in einem `SmallVec` gespeicherten Werten.
- `BatchChunk`: Puffer für Spalten fester Breite, Null-Bitmap und `SelVec`-Auswahl der aktiven Zeilen; `SelVec` unterstützt Vollauswahl und Bitmasken.

### Timeouts

- `TimeoutKind`: Fünf Timeout-Arten – Anweisung, Transaktion, Inaktivität in der Transaktion, Sperrwartezeit und Sitzungsinaktivität; `sqlstate` und `message` entsprechen SQLSTATE und Originaltext von PostgreSQL 19, `is_fatal` unterscheidet `ERROR` und `FATAL`.
- `TimeoutCeiling`: Eine harte Obergrenze, die auf Ebene des Mandanten, der Datenbank oder der Rolle gesetzt wird; `strict_multi_tenant` liefert den Standardwert für die Mehrclient-Trennung; `0` bedeutet, dass diese Ebene keine Grenze setzt. `validate_child` weist Konfigurationen von Unterebenen zurück, die weiter sind als die übergeordnete Ebene; `validate_explicit_set` weist bei nicht-Null übergeordneter Ebene sowohl Ausreißerwerte als auch explizite `0` zurück (stattdessen `RESET` zum Erben verwenden); `clamp_to` verschärft zur Laufzeit bestehende Konfigurationen gemäß der übergeordneten Ebene.
- `TimeoutCfg`: Die von der Sitzung angeforderten Timeout-Werte; `0` bedeutet keine Anforderung und kann keine von Null verschiedene Obergrenze umgehen.
- `EffectiveTimeout`: `resolve` nimmt den kleinsten von Null verschiedenen Wert aus der Sitzungsanforderung sowie den Ebenen Mandant, Datenbank und Rolle; `lock_ttl_cap_ms` wird nur von den letzten drei Ebenen bestimmt, eine prozessweite globale Obergrenze gibt es nicht.
- `resolve_conn_limit`: Nimmt die kleinste gültige Verbindungsobergrenze der drei Ebenen Mandant, Datenbank und Rolle; `0` und negative Werte bedeuten, dass diese Ebene nicht begrenzt oder erbt; setzt keine der drei Ebenen eine Grenze, wird `0` zurückgegeben.
- `TimeoutBudget`: Drei Gruppen von `Instant`-Fristen für Anweisung, Transaktion und Sperre; bietet `effective_deadline`, `remaining_ms`, `remaining_dur` und `expired_kind`; bei Gleichstand hat die Sperre Vorrang, Transaktions-Timeouts werden wegen `FATAL` vorrangig gemeldet.

### Fehler und Hilfsmittel

- `Error`: Kategorisierter Fehler; `sqlstate` bildet auf PostgreSQL-SQLSTATE ab, `is_retryable` markiert wiederholbare Konflikte, `to_pg_diag` wandelt in eine Online-Diagnose um.
- `PgDiag`: Bildet die Felder `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` der PostgreSQL-v3-`ErrorResponse` ab und bietet `with_detail`, `with_hint`, `with_position`, `with_object` sowie Konstruktoren für häufig auftretende Fehler.
- `pg_err`: 269 SQLSTATE-Konstanten und 3603 Fehlermeldungsvorlagen, von `tool/pgErrSync.js` aus PostgreSQL 19 generiert; `lookup_errmsg_sqlstate` gleicht Meldungen anhand von Literalfragmenten ab und gibt den SQLSTATE zurück.
- `Result<T>`: Ergebnis-Alias, der fest `Error` verwendet.
- `crc32`, `now_us`: Datensatzprüfung und eine grobe Uhr mit Mikrosekundenauflösung.

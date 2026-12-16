# anydb

`anydb` ist die eingebettete Engine-Crate für anydb: Sie stellt prozessintern „einen Infra/CDC/GC-Kern + N SQL-Worker-Kerne" zusammen, ruft den Katalog, den Executor und den TiKV-Client direkt auf und umgeht dabei die Kodierung/Dekodierung des PostgreSQL-Wire-Protokolls.

Sie löst zwei Problemkategorien:

- Anwendungen oder Tests müssen eine echte Multi-Org-SQL-Engine im selben Prozess ausführen, ohne Netzwerk- oder Protokoll-Overhead zu verursachen;
- Der `anydbd`-Daemon benötigt eine wiederverwendbare Laufzeitumgebung: Kernauswahl, Bindung, kernübergreifende Invalidierungsbroadcasts, Abrechnungszusammenfassung und sauberes Herunterfahren werden hier zentralisiert.

## Schnelleinstieg

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // fügt 1 Infra-Kern hinzu, insgesamt 3 Kerne
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` verfügt pro Thread über einen einzigen Instanz-Slot. Eine doppelte Erzeugung führt zu `Error::DuplicateInstance`; die Instanz kann nach dem Freigeben der ersten erneut erstellt werden.

## Kerntypen

- `AnyDbInstance`: Verwaltet den Infra-Kern und `worker_core_cnt` Worker-Kerne; verantwortlich für Kernauswahl, geordnete CDC-Invalidierungsbroadcasts, Abrechnung und Steuerwarteschlangen.
- `SessionHandle`: Ein `!Send`-eingebetteter SQL-Handle, an den aktuellen Reactor gebunden. Anweisungen werden über `anydb_parser -> anydb_plan -> anydb_exec` ausgeführt; virtuelle Tabellen werden von `anydb_sysview` generiert, und `EXPLAIN` wird von `anydb_gen` dargestellt. Unterstützt Multi-Table-JOINs, `WHERE`, Aggregationen, Fensterfunktionen, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explizite Transaktionen sowie erweiterte Protokollparameter.
- `PgOrgAuth`: Anmeldelösung und Verbindungszulassung basierend auf `OrgPlane`; Routing in der Reihenfolge TLS-SNI, `org`-Parameter, `user@org` und Standard-Org; erzwingt Verbindungslimits auf Org-/Datenbank-/Rolle-Ebene über `SYS_CONN_LEASE`.
- `EmbedSqlSession`: Implementiert `SqlSessionSpi` und ermöglicht es `pg/server`, sie direkt über PG-Wire-Verbindungen zu steuern.
- `EmbedReplBackend`: Implementiert `ReplBackend` aus `pg/repl`; Slots und Snapshot-Watermarks verwenden optimistische Percolator-Transaktionen für atomare Compare-and-Put-Operationen, wobei der Änderungsstrom aus der CDC desselben Keyspace stammt.
- `UsageFlushMsg`: Ein `Copy`-Abrechnungs-Slice, der über `hio::chan` von den Worker-Kernen an den Infra-Kern gesendet wird.

## Funktionsgates

Das Funktionsmerkmal `pg` aktiviert die vollständige SQL-Ausführungschain, Tier-2, Volltextsuche und Partitionierungsfunktionen und zieht dabei Abhängigkeiten wie `sql/*`, `anydb_fts` und `anydb_partition` nach; `mariadb`, `oracle` und `valkey` registrieren derzeit lediglich ihre jeweiligen `EngineModuleSpi`-Deskriptoren, ohne den SQL-Stack einzubeziehen.

Wenn nur eine Nicht-PostgreSQL-Engine benötigt wird, verwenden Sie `--no-default-features --features valkey` (oder `mariadb`, `oracle`): Die eingebettete Ebene stellt dann ausschließlich Konfiguration, Modul-Deskriptoren, Laufzeitmetriken und Abrechnungsausschnitte bereit, während SQL-Typen wie `AnyDbInstance` und `EmbedSqlSession` von der Kompilierung ausgeschlossen werden.

## Konfiguration

`AnyDbConfig` umfasst Keyspace, Kernauswahl, work_mem, TiKV-9-Abstimmung, gRPC-Komprimierung, AutoID-Cache, TLS, Abrechnungs-Flush und Platzhalter für die kalte Ebene. Wenn `pd_endpoint_li` leer ist, wird ein deterministisches Mock-Cluster innerhalb des Prozesses verwendet; wenn nicht leer, verbindet sich die Instanz mit PD, löst oder erstellt den Keyspace, erkennt Stores und stellt eine echte TiKV-Client-Verbindung her.

`tls_mode_explicit` dokumentiert, ob der Modus vom Operator explizit angegeben wurde: Nur ein abgeleitetes Modus wird auf `allow` hochgestuft, wenn Zertifikate verfügbar sind, während ein explizit gesetztes `disabled` unverändert bleibt. `auto_create_keyspace` steuert, ob der Keyspace erstellt wird, falls er fehlt.

Wesentliche Einschränkungen:

- `default_org_timeout` ist lediglich eine Vorlage für `CREATE ORG` zur Erstellungszeit; der Standardwert `0` bedeutet keine Beschränkung. Es gilt keine globale harte Obergrenze für Timeouts zur Laufzeit.
- Die Sitzungszeit wird durch das nicht nullige Minimum über die Ebenen Organisation, Datenbank, Rolle und Sitzung bestimmt; `SET ... = 0` oder ein überdimensionierter Wert kann eine nicht nullige Obergrenze der übergeordneten Ebene nicht außer Kraft setzen.
- `autoid`-Standardwerte: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` ist standardmäßig auf `None` gesetzt.

## Semantik der Anweisungsausführung

- Ein `SimpleQuery` kann mehrere Anweisungen enthalten: `execute_simple` führt sie nacheinander an den vom Parser bereitgestellten Grenzen aus, gibt die Ausgabe jeder Anweisung zurück und stoppt bei der ersten Fehlermeldung. Ein Fehler innerhalb einer expliziten Transaktion führt zur Rückgängigmachung der aktuellen Transaktion und versetzt den Zustand in den `Failed`-Status. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` erhalten die Savepoint-Tiefe innerhalb der aktuellen Transaktion; deren Verwendung außerhalb einer Transaktion liefert `25P01`. `BEGIN ISOLATION LEVEL ...` startet eine Transaktion auf der gewünschten Isolationsebene; Write-Skew in serialisierbaren Transaktionen wird beim Commit durch die Prädikatsvalidierung abgelehnt und liefert `40001`.
- Ein ausstehendes Portal materialisiert und zwischenspeichert bei der ersten `Execute`-Aufruf alle Zeilen; nachfolgende `Execute`-Aufrufe schneiden lediglich per Offset aus und wiederholen DML nicht erneut. Timeouts werden vor dem Binding geprüft.
- Datenändernde CTEs führen zunächst `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` aus, materialisieren die zurückgegebenen Zeilen in eine `VALUES`-Relation und führen anschließend die Hauptanweisung aus; ändernde CTEs ohne `RETURNING` werden nicht unterstützt. Unter impliziten Transaktionen wird die gesamte Anweisung innerhalb derselben Transaktion committet.
- SQL-Cursor werden innerhalb einer Transaktion über `DECLARE ... CURSOR FOR` materialisiert. `FETCH`/`MOVE` unterstützen `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` und `BACKWARD`. `CLOSE` schließt einen einzelnen Cursor oder alle Cursor. Nicht gehaltene Cursor werden beim Commit oder Rollback geschlossen. `WITH HOLD` liefert `0A000`.
- Anweisungs-Zeitstempel wie `now()` und `current_timestamp` bleiben über alle Zeilen und Ausdrücke innerhalb derselben Anweisung konsistent.
- DML ohne `RETURNING` erzeugt weiterhin `INSERT 0 N`, `UPDATE N` und `DELETE N` basierend auf der tatsächlichen Anzahl betroffener Zeilen.
- `ON CONFLICT DO UPDATE` überschreibt ausschließlich die `SET`-Spalten der kollidierenden Zeile. Sowohl `EXCLUDED`- als auch Zieltabellen-Spalten können in Ausdrücken verwendet werden. Wenn `anydb.on_conflict_defer_autoid` aktiviert ist, werden Primärschlüssel- und eindeutige-Index-Kollisionen vor der AutoID-Zuweisung detektiert. Ein Schreibfehler macht die letzte AutoID-Zuweisung rückgängig. Ein zweiter Treffer auf dasselbe Kollisionsziel innerhalb desselben Befehls liefert `21000`. `DO UPDATE`, `DO SELECT` und `MERGE` tragen jeweils ihre eigene PostgreSQL-native Fehlermeldung.

## Funktionen der Ebene 2

`SessionHandle` verarbeitet eine Reihe von Erweiterungsanweisungen vor dem Planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` sowie die parameterlose `SELECT func()` werden von `anydb_plpgsql` kompiliert und ausgeführt. Der aktuelle Host führt ausschließlich Steuerungsfluss, Zuweisungen, `RAISE` und Ausdrücke aus. In einem Funktionskörper eingebettetes SQL liefert `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registriert Deskriptoren für `anydb_trigger`. Vor und nach `INSERT`/`UPDATE`/`DELETE` werden statementbasierte `BEFORE`/`AFTER`-Triggers je Ereignis einmalig ausgelöst. Einfaches und erweitertes Abfrageprotokoll nutzen denselben Trigger-Pfad. Zeilengenaue und Transition-Table-Trigger erfordern weiterhin die Zeilenschleife des Executors.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` erstellt ein `anydb_partition`-Verzeichnis. `partition_for(table, key)` liefert die zugehörige physische Partition.
- `to_tsvector(...) @@ to_tsquery(...)` wird direkt von `anydb_fts` ausgewertet. Parameter werden an oberster Ebene durch Kommas getrennt. Kommas innerhalb von Zeichenketten werden nicht aufgeteilt. `LISTEN`/`UNLISTEN`/`NOTIFY` werden über die Sitzungs-Listening-Tabelle der Engine weitergeleitet. `take_notification_li()` ruft Benachrichtigungen ab und übergibt sie. `NOTIFY` wird erst beim Commit der Transaktion zugestellt. Ausstehende Elemente werden beim Rollback oder bei einem Abbruch des Statements verworfen. `rls_visible(table, cmd, ...)` bestimmt die Zeilensichtbarkeit anhand von `RlsPolicy`/`RlsPlan`.

## Topologie und Herunterfahren

`new()` wählt einen Kern über `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` aus. Ist `pin_cpu_li` nicht leer, wird `Placement::PinList` verwendet. Wird die CPU-Bindung in einem eingeschränkten Container abgelehnt, bleibt der ausgewählte Kern bestehen und es wird eine einzelne ausdrückliche Warnung protokolliert.

`run_topology()` verwendet `hio::run_each`, um die eigentlichen `N + 1` gebundenen Threads zu starten. Jeder Thread ruft intern `pin_verify` auf. Der Infra-Kern sammelt `CoreState` von allen Worker-Kernen, übergibt die aus `ChangeWatcher` aufgeteilten Receive-Endpunkte den zugehörigen Worker-Kernen, schließt die Abrechnungs-Slices ab und verschiebt die GC-Sicherheitspunkte im tatsächlichen Cluster. Jeder Worker-Kern baut seine eigene Engine und führt die vom Aufrufer bereitgestellte Arbeitsschleife aus.

Der Infra-Core ist ausschließlich zuständig für die geordnete Katalog-CDC-Pipeline, die GC-Koordination und den Rechnungsabschluss. Worker-Cores teilen sich keinen schreibbaren Geschäftsstatus. `CdcPipeline` bildet committe Änderungen in kompakte `InvalidationKey`-Einträge ab. `ChangeWatcher` liefert sie in Commit-Reihenfolge an die Invalidation-Handler für Katalog, Organisation, AutoID und Partition jedes Worker-Cores. Ist die Ringwarteschlange eines Worker-Cores voll, werden Aktualisierungen zu einer einzelnen vollständigen Invalidation zusammengefasst und nach Wiederherstellung zugestellt, ohne stille Datenverluste. Die eingebettete Single-Thread-Komponente und `run_topology` teilen sich dieselben `ChangeWatcher`-Endpunkte.

Der Singleton-Slot ist eine prozessimme atomare Flagge. Eine zweite Instanz innerhalb desselben Prozesses gibt `Error::DuplicateInstance` zurück. Die Flagge wird nach dem Ablegen der ersten Instanz freigegeben. `shutdown()` stellt die Annahme neuer Aufträge ein und gibt die Flagge frei. Es werden keine verbliebenen Handles erzeugt.

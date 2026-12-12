# anydb

`anydb` ist das eingebettete Engine-Crate von anydb: Es stellt prozessintern „einen Infra-/CDC-/GC-Kern + N SQL-Worker-Kerne" zusammen, ruft das Catalog-Modul, den Executor und den TiKV-Client direkt auf und überspringt die Kodierung/Dekodierung des PostgreSQL-Wire-Protokolls.

Es löst zwei Arten von Problemen:

- Anwendungen oder Tests müssen eine echte Multi-Tenant-SQL-Engine im selben Prozess ausführen, ohne Netzwerk- und Protokoll-Overhead zu verursachen;
- Der Hintergrundprozess `anydbd` benötigt eine wiederverwendbare Laufzeitbasis: Kernauswahl, Bindung, kernübergreifende Invalidierungsbroadcasts, zusammengefasste Abrechnung und saubere Beendigung sind hier zentralisiert.

## Schnelleinstieg

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Einen weiteren Infra-Kern hinzufügen, insgesamt 3 Kerne
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` hat im aktuellen Thread nur einen Instanz-Slot. Ein erneutes Erstellen führt zu `Error::DuplicateInstance`; nach der Destruktion der ersten Instanz kann eine neue erstellt werden.

## Kerntypen

- `AnyDbInstance`: Verfügt über einen Infra-Kern und `worker_core_cnt` Worker-Kerne; zuständig für Kernauswahl, geordnete CDC-Invalidierungsbroadcasts, Abrechnung und die Steuerwarteschlange.
- `SessionHandle`: Ein eingebetteter SQL-Handle mit `!Send`, der an den aktuellen Reactor gebunden ist. Anweisungen werden über `anydb_parser -> anydb_plan -> anydb_exec` ausgeführt, virtuelle Tabellen werden von `anydb_sysview` zusammengesetzt und `EXPLAIN` von `anydb_gen` gerendert; unterstützt Multi-Table-JOINs, `WHERE`, Aggregationen, Fensterfunktionen, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explizite Transaktionen sowie erweiterte Protokollparameter.
- `PgTenantAuth`: Anmeldungsanalyse und Verbindungszulassung basierend auf `TenantPlane`. Die Weiterleitung erfolgt in der Reihenfolge TLS-SNI, `tenant`-Parameter, `user@tenant` und Standard-Tenant; über `SYS_CONN_LEASE` wird die Obergrenze für Verbindungen auf den drei Ebenen Tenant/Datenbank/Rolle durchgesetzt.
- `EmbedSqlSession`: Implementiert `SqlSessionSpi` und wird von `pg/server` direkt über eine PG-Wire-Verbindung gesteuert.
- `EmbedReplBackend`: Implementiert `ReplBackend` aus `pg/repl`; Slots und Snapshot-Wasserstände werden mittels optimistischer Percolator-Transaktionen atomar per compare-and-put gesetzt, wobei der Änderungsstrom aus dem CDC desselben Keyspace stammt.
- `UsageFlushMsg`: Ein Abrechnungsslice für `Copy`, der über `hio::chan` von den Worker-Kernen an den Infra-Kern gesendet wird.

## Feature-Schalter

Das `pg`-Feature aktiviert die vollständige SQL-Ausführungskette, Tier-2, Volltextsuche und Partitionierung sowie die Abhängigkeiten `sql/*`, `anydb_fts` und `anydb_partition`; `mariadb`, `oracle` und `valkey` registrieren derzeit lediglich ihre jeweiligen `EngineModuleSpi`-Deskriptoren, ohne den SQL-Stack zu integrieren.

Werden ausschließlich Nicht-PostgreSQL-Engines benötigt, kann `--no-default-features --features valkey` (oder `mariadb` bzw. `oracle`) verwendet werden: Die Einbettungsschicht stellt dann nur Konfiguration, Moduldeskriptoren, Laufzeitmetriken und Abrechnungsslices bereit; SQL-Typen wie `AnyDbInstance` und `EmbedSqlSession` werden nicht kompiliert.

## Konfiguration

`AnyDbConfig` deckt Keyspace, Kernauswahl, work_mem, TiKV-9-Tuning, gRPC-Komprimierung, AutoID-Caching, TLS, Abrechnungs-Flushes sowie Platzhalter für die Cold-Layer ab. Ist `pd_endpoint_li` leer, wird ein deterministischer In-Prozess-Mock-Cluster verwendet; andernfalls wird eine Verbindung zu PD hergestellt, der Keyspace analysiert oder erstellt, die Stores entdeckt und ein echter TiKV-Client aufgebaut.

`tls_mode_explicit` dokumentiert, ob der Modus explizit vom Operator festgelegt wurde: Nur ein abgeleiteter Modus wird bei vollständigen Zertifikaten auf `allow` hochgestuft; ein explizit auf `disabled` gesetzter Modus bleibt unverändert. `auto_create_keyspace` steuert, ob ein fehlender Keyspace automatisch erstellt wird.

Wichtige Einschränkungen:

- `default_tenant_timeout` dient lediglich als Vorlage für die Erstellungsphase von `CREATE TENANT`; der Standardwert `0` bedeutet unbegrenzt. Zur Laufzeit gibt es keine globale harte Obergrenze für Timeouts.
- Bei Sitzungstimeouts wird der kleinste Nicht-Null-Wert aus den vier Ebenen Tenant, Datenbank, Rolle und Sitzung genommen. Weder `SET ... = 0` noch extrem hohe Werte können eine übergeordnete Nicht-Null-Obergrenze überschreiten.
- Standardwerte für `autoid` sind `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` ist standardmäßig `None`.

## Semantik der Anweisungsausführung

- Eine `SimpleQuery` kann mehrere Anweisungen enthalten: `execute_simple` führt sie einzeln anhand der vom Parser ermittelten Anweisungs-Grenzen aus, gibt für jede Anweisung die Ausgabe zurück und bricht bei dem ersten Fehler ab. Ein Fehler innerhalb einer expliziten Transaktion führt zu einem Rollback der laufenden Transaktion und zum Zustand `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` verwalten innerhalb der laufenden Transaktion die Tiefe der Savepoints; außerhalb einer Transaktion wird `25P01` zurückgegeben. `BEGIN ISOLATION LEVEL ...` startet eine Transaktion mit dem angeforderten Isolation Level; bei Write Skew in serialisierbaren Transaktionen wird der Commit durch Prädikatsprüfung abgelehnt und `40001` zurückgegeben.
- Ein ausstehendes Portal wird beim ersten `Execute` vollständig materialisiert und zwischengespeichert; nachfolgende `Execute`-Aufrufe greifen nur noch über Offsets zu und spielen DML nicht erneut ab. Timeouts werden vor der Bindung geprüft.
- CTEs mit Datenänderungen führen zunächst `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` aus und materialisieren die zurückgegebenen Zeilen als `VALUES`-Relation, bevor die Hauptanweisung ausgeführt wird; CTEs mit Änderungen ohne `RETURNING` werden nicht unterstützt. In einer impliziten Transaktion wird die gesamte Anweisung innerhalb derselben Transaktion committet.
- SQL-Cursor werden innerhalb einer Transaktion durch `DECLARE ... CURSOR FOR` materialisiert. `FETCH`/`MOVE` unterstützen `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` und `BACKWARD`; `CLOSE` schließt einzelne oder alle Cursor. Bei Commit oder Rollback werden nicht gehaltene Cursor geschlossen. `WITH HOLD` gibt `0A000` zurück.
- Die Zeit von `now()`, `current_timestamp` und ähnlichen Anweisungen bleibt innerhalb aller Zeilen und Ausdrücke derselben Anweisung konsistent.
- DML ohne `RETURNING` generiert weiterhin `INSERT 0 N`, `UPDATE N` und `DELETE N` entsprechend der tatsächlich betroffenen Zeilenanzahl.
- `ON CONFLICT DO UPDATE` überschreibt ausgehend von der kollidierenden Zeile nur die in `SET` angegebenen Spalten; `EXCLUDED` und Spalten der Ziel-Tabelle können gemeinsam in Ausdrücken verwendet werden. Wenn `anydb.on_conflict_defer_autoid` aktiviert ist, werden zunächst Konflikte mit Primär- und Eindeutigkeitsindizes geprüft, bevor AutoID zugewiesen wird. Bei einem Schreibfehler wird die zuletzt erfolgte Zuweisung zurückgerollt. Trifft derselbe Befehl ein zweites Mal dasselbe Konfliktelement, wird `21000` zurückgegeben. `DO UPDATE`, `DO SELECT` und `MERGE` enthalten jeweils die ursprünglichen PostgreSQL-Hinweise.

## Tier-2-Fähigkeiten

`SessionHandle` verarbeitet vor dem Planner eine Reihe von erweiterten Anweisungen:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` sowie `SELECT func()` ohne Parameter werden von `anydb_plpgsql` kompiliert und ausgeführt. Der aktuelle Host führt lediglich Kontrollfluss, Zuweisungen, `RAISE` und Ausdrücke aus; in Funktionskörpern eingebettetes SQL gibt `0A000` zurück.
- `CREATE TRIGGER` / `DROP TRIGGER` registriert Deskriptoren für `anydb_trigger`. Vor und nach `INSERT`/`UPDATE`/`DELETE` werden je Ereignis einmal Trigger auf Anweisungsebene vom Typ `BEFORE`/`AFTER` ausgelöst. Einfache und erweiterte Abfragen folgen demselben Triggerpfad; Trigger auf Zeilenebene und mit Transition Table erfordern weiterhin die Zeilen-Pipeline des Ausführers.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` erstellt ein Verzeichnis `anydb_partition`. `partition_for(table, key)` gibt die getroffene physische Partition zurück.
- `to_tsvector(...) @@ to_tsquery(...)` wird direkt von `anydb_fts` ausgewertet. Die Parameter werden anhand von Kommas auf der obersten Ebene getrennt; Kommas innerhalb von Zeichenketten werden nicht aufgeteilt. `LISTEN`/`UNLISTEN`/`NOTIFY` werden über die im Engine internen Sitzungslistentabelle verteilt; `take_notification_li()` holt sie ab und liefert sie aus. `NOTIFY` wird nur beim Commit einer Transaktion zugestellt; bei Rollback oder einem Fehler in der Anweisung werden zwischengespeicherte Einträge verworfen. `rls_visible(table, cmd, ...)` prüft mithilfe von `RlsPolicy`/`RlsPlan`, ob eine Zeile sichtbar ist.

## Topologie und Herunterfahren

`new()` wählt über `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` einen Kern aus; falls `pin_cpu_li` nicht leer ist, wird `Placement::PinList` verwendet. In eingeschränkten Containern, die die CPU-Bindung ablehnen, bleibt der ausgewählte Kern erhalten, und es wird eine eindeutige Warnung protokolliert.

`run_topology()` startet mit `hio::run_each` die tatsächlichen `N + 1` gebundenen Threads: Jeder Thread ruft intern `pin_verify` auf. Der Infra-Kern sammelt die `CoreState`-Werte aller Worker-Kerne, übergibt die von `ChangeWatcher` extrahierten Empfangsendpunkte an die entsprechenden Worker-Kerne, komprimiert die Abrechnungs-Slices und treibt die GC-Sicherheitspunkte im realen Cluster voran. Jeder Worker-Kern erstellt seine eigene Engine und führt den vom Aufrufer bereitgestellten Arbeitszyklus aus.

Der Infra-Kern übernimmt exklusiv die geordnete CDC-Pipeline für den Katalog, die GC-Koordination und die Komprimierung der Abrechnung; zwischen den Worker-Kernen wird kein beschreibbarer Geschäftsstatus geteilt. `CdcPipeline` projiziert bereits committete Änderungen in kompakte `InvalidationKey`-Objekte. `ChangeWatcher` stellt sie in Commit-Reihenfolge an die jeweiligen Invalidation-Handler für Katalog, Tenant, AutoID und Partition jedes Worker-Kerns zu. Wenn die Ringpuffer der Worker-Kerne voll sind, werden die Meldungen zu einer einzigen vollständigen Invalidation zusammengefasst und nach Wiederherstellung erneut zugestellt, ohne stillschweigend verworfen zu werden. Die eingebettete Einzelthread-Konfiguration und `run_topology` verwenden denselben Satz von `ChangeWatcher`-Endpunkten.

Der Singleton-Slot ist ein prozessweites atomares Markierungssignal: Eine zweite Instanz desselben Prozesses gibt `Error::DuplicateInstance` zurück; nach der Destruktion der ersten Instanz wird die Markierung freigegeben. `shutdown()` stoppt den Empfang von Arbeiten und gibt diese Markierung frei; es bleiben keine Handles zurück.

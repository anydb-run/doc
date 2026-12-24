# anydb

`anydb` ist das eingebettete Engine-Crate von anydb: Es baut in-Prozess „einen Infra-/CDC-/GC-Kern + N SQL-Worker-Kerne" auf, ruft Verzeichnis, Executor und TiKV-Client direkt auf und umgeht die Kodierung/Dekodierung der PostgreSQL Wire.

Sie löst zwei Problemkategorien:

- Anwendungen oder Tests benötigen eine echte Multi-Tenant-SQL-Engine im selben Prozess, ohne Netzwerk- oder Protokoll-Overhead in Kauf nehmen zu müssen;
- Der `anydbd`-Daemon benötigt eine wiederverwendbare Runtime-Basis: Kernelauswahl, Bindung, interkernel-Invalidations-Broadcast, Billing-Aggregation und Graceful Shutdown sind hier zentralisiert.

## Schnellstart

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Fügt 1 Infra-Kern hinzu, insgesamt 3 Kerne
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` bietet pro Thread nur einen Instanz-Slot. Doppelte Erzeugung liefert `Error::DuplicateInstance`; erst nach Freigabe der ersten Instanz kann eine neue erstellt werden.

## Kerntypen

- `AnyDbInstance`: besitzt den Infra-Kern und `worker_core_cnt` Worker-Kerne; verantwortlich für Kernelauswahl, geordnetes CDC-Invalidations-Broadcast, Billing und Kontroll-Queue.
- `SessionHandle`: an den aktuellen Reactor gebundener `!Send`-eingebetteter SQL-Handle. Sätze werden über `anydb_parser -> anydb_plan -> anydb_exec` ausgeführt; virtuelle Tabellen werden von `anydb_sysview` synthetisiert, `EXPLAIN` wird von `anydb_gen` gerendert. Unterstützt Multi-Table-JOIN, `WHERE`, Aggregationen, Fenstern, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, explizite Transaktionen und erweitere Protokollparameter.
- `PgOrgAuth`: Login-Auflösung und -zulassung auf Basis von `OrgPlane`; Routing in der Reihenfolge TLS-SNI, `org`-Parameter, `user@org`, Standard-Tenant; Durchsetzung von Verbindungsbeschränkungen auf Tenant-/Datenbank-/Rolle-Ebene über `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementiert `SqlSessionSpi`, sodass `pg/server` direkt über eine PG-Wire-Verbindung gesteuert werden kann.
- `EmbedReplBackend`: implementiert `ReplBackend` in `pg/repl`; Slots und Snapshot-Watermarks nutzen optimistische Percolator-Transaktionen für atomares Compare-and-Swap (CAS); der Änderungsstrom stammt aus dem CDC desselben Key-Space.
- `UsageFlushMsg`: `Copy`-Billing-Slices, die von Worker-Kernen über `hio::chan` an den Infra-Kern gesendet werden.

## Feature-Schalter

Das `pg`-Feature aktiviert die vollständige SQL-Ausführungskette, Tier-2, Volltextsuche und Partitionierungsfunktionen und führt Abhängigkeiten wie `sql/*`, `anydb_fts` und `anydb_partition` ein; `mariadb`, `oracle` und `valkey` registrieren derzeit lediglich ihre jeweiligen `EngineModuleSpi`-Deskriptoren, ohne den SQL-Stack einzuziehen.

Wenn nur nicht-PostgreSQL-Engines benötigt werden, verwenden Sie `--no-default-features --features valkey` (bzw. `mariadb`, `oracle`): Die eingebettete Ebene exponiert dann nur Konfiguration, Modul-Deskriptoren, Laufzeitmetriken und Billing-Slices, während SQL-Typen wie `AnyDbInstance` und `EmbedSqlSession` nicht kompiliert werden.

## Konfiguration

`AnyDbConfig` umfasst Key-Space, Kernelauswahl, Arbeitspeicher, TiKV-9-Feinabstimmung, gRPC-Komprimierung, AutoID-Cache, TLS, Billing-Flush und Cold-Storage-Platzhalter. Ist `pd_endpoint_li` leer, wird ein prozessinterner deterministischer Simulationscluster verwendet; ist er nicht leer, wird eine Verbindung zu PD hergestellt, der Key-Space aufgelöst bzw. erstellt, Speicher-Entitäten entdeckt und ein echter TiKV-Client aufgebaut.

`tls_mode_explicit` dokumentiert, ob dieser Modus vom Operator explizit angegeben wurde: Sind Zertifikate verfügbar, werden nur abgeleitete Modi zu `allow` hochgestuft, während explizit gesetztes `disabled` unverändert bleibt. `auto_create_keyspace` steuert, ob bei fehlendem Key-Space automatisch eine Erzeugung erfolgt.

Key-Beschränkungen:

- `default_org_timeout` dient ausschließlich als Vorlage für die `CREATE ORG`-Erstellung; der Standardwert `0` bedeutet unbegrenzt. Zur Laufzeit existiert keine globale Timeout-Obergrenze.
- Die Sitzungs-Timeout wird durch den kleinsten Nicht-Null-Wert über die Ebenen Organisation, Datenbank, Rolle und Sitzung bestimmt; `SET ... = 0` oder ein übermäßiger Wert kann die nicht-null Obergrenze einer übergeordneten Ebene nicht außer Kraft setzen.
- `autoid`-Standardwerte: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` hat den Standardwert `None`.

## Semantik der Anweisungsausführung

- `SimpleQuery` kann mehrere Sätze enthalten: `execute_simple` führt sie an den vom Parser bereitgestellten Grenzen nacheinander aus, liefert die Ausgabe jedes Satzes und stoppt beim ersten Fehlschlag. Ein Fehlschlag innerhalb einer expliziten Transaktion rollt die aktuelle Transaktion zurück und übergeht in den `Failed`-Zustand. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` pflegen die Savepoint-Tiefe innerhalb der aktuellen Transaktion; ihre Verwendung außerhalb einer Transaktion liefert `25P01`. `BEGIN ISOLATION LEVEL ...` startet eine Transaktion auf der angeforderten Isolationsebene; Write Skew in serialisierbaren Transaktionen wird beim Commit durch Prädikatprüfung abgewiesen und liefert `40001`.
- Der ausstehende Portal materialisiert und cached alle Zeilen bei der ersten `Execute`; nachfolgende `Execute`-Aufrufe schneiden die Ergebnisse nur per Offset, ohne DML erneut abzuspielen. Das Timeout wird vor dem Binden geprüft.
- Datenändernde CTEs führen zunächst `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` aus, materialisieren die zurückgegebenen Zeilen als `VALUES`-Relation und führen anschließend den Hauptsatz aus; ändernde CTEs ohne `RETURNING` werden nicht unterstützt. Unter impliziten Transaktionen wird der gesamte Satz in derselben Transaktion committet.
- SQL-Cursor werden innerhalb einer Transaktion über `DECLARE ... CURSOR FOR` materialisiert. `FETCH`/`MOVE` unterstützt `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` und `BACKWARD`. `CLOSE` schließt einen einzelnen Cursor oder alle Cursor. Nicht-haltende Cursor werden beim Commit oder Rollback geschlossen. `WITH HOLD` liefert `0A000` zurück.
- Stempelzeit-Ausdrücke (wie `now()` und `current_timestamp`) bleiben innerhalb eines einzelnen Statements für alle Zeilen und Ausdrücke konsistent.
- DML-Befehle ohne `RETURNING` erzeugen weiterhin `INSERT 0 N`, `UPDATE N` und `DELETE N` basierend auf der tatsächlich betroffenen Zeilenanzahl.
- `ON CONFLICT DO UPDATE` überschreibt ausschließlich die Spalten in der `SET`-Klausel mit den Werten des Konflikteintrags. Sowohl `EXCLUDED` als auch die Spalten der Zieltabelle können in Ausdrucksberechnungen verwendet werden. Wenn `anydb.on_conflict_defer_autoid` aktiviert ist, werden Primärschlüssel- und Unique-Index-Konflikte zuerst erkannt, bevor ein AutoID zugewiesen wird. Bei einem Schreibfehler wird die zuletzt zugewiesene AutoID zurückgerollt. Ein zweiter Treffer auf dasselbe Konflikteziel innerhalb desselben Befehls liefert `21000`. `DO UPDATE`, `DO SELECT` und `MERGE` verwenden jeweils die nativen PostgreSQL-Fehlermeldungen.

## Sekundärfunktionen

`SessionHandle` verarbeitet eine Reihe erweiterter Statements vor dem Planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` sowie `SELECT func()` ohne Argumente werden von `anydb_plpgsql` kompiliert und ausgeführt. Der aktuelle Host führt nur Kontrollfluss, Zuweisungen, `RAISE` und Ausdrücke aus. In Funktionsroutinen eingebettetes SQL liefert `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registriert Deskriptoren bei `anydb_trigger`. Vor und nach `INSERT`/`UPDATE`/`DELETE` wird ein statementbezogener `BEFORE`/`AFTER`-Trigger pro Ereignis genau einmal ausgelöst. Das Simple Query Protocol und das Extended Query Protocol teilen sich denselben Trigger-Pfad. Zeilenbezogene Trigger und Trigger mit Übergangstabellen erfordern weiterhin die Unterstützung der Zeilenpipeline im Executor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` erstellt ein `anydb_partition`-Verzeichnis. `partition_for(table, key)` liefert die passende physische Partition zurück.
- `to_tsvector(...) @@ to_tsquery(...)` wird direkt von `anydb_fts` ausgewertet. Parameter werden an oberstufigen Kommas aufgeteilt; Kommas innerhalb von Zeichenketten dienen nicht als Trenner. `LISTEN`/`UNLISTEN`/`NOTIFY` werden über die Session-Listener-Tabelle der Engine verteilt. `take_notification_li()` holt Benachrichtigungen ab und übergibt sie. `NOTIFY` wird ausschließlich beim Commit der Transaktion zugestellt. Beim Rollback oder Statement-Fehler werden ausstehende Einträge verworfen. `rls_visible(table, cmd, ...)` bestimmt die Zeilensichtbarkeit anhand von `RlsPolicy`/`RlsPlan`.

## Topologie und Herunterfahren

`new()` wählt die Kerne über `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` aus. Wenn `pin_cpu_li` nicht leer ist, wird `Placement::PinList` verwendet. Wird die CPU-Bindung in einem eingeschränkten Container abgelehnt, bleiben die gewählten Kerne erhalten, und ein eindeutiger Warnhinweis wird protokolliert.

`run_topology()` startet über `hio::run_each` die eigentlichen `N + 1` gebundenen Threads. Jeder Thread ruft intern `pin_verify` auf. Der Infra-Kern sammelt den `CoreState` aller Worker-Kerne, übergibt die von `ChangeWatcher` aufgeteilten Empfängerendpunkte an die jeweiligen Worker-Kerne, schließt die Abrechnungsschnitte ab und treibt den GC-Safe-Point auf dem echten Cluster voran. Jeder Worker-Kern baut seine eigene Engine und führt den vom Aufrufenden bereitgestellten Workloop aus.

Der Infra-Kern monopolisiert die geordnete Katalog-CDC-Pipeline, die GC-Koordination und die Abrechnungsabwicklung. Zwischen den Worker-Kernen wird kein beschreibbarer Geschäftszustand geteilt. `CdcPipeline` projiziert kommittierte Änderungen in kompakte `InvalidationKey`-Einträge. `ChangeWatcher` verteilt die Einträge in Commit-Reihenfolge an die Invalidation-Handler für Katalog, Organisation, AutoID und Partitionen der jeweiligen Worker-Kerne. Wenn die Ringwarteschlange eines Worker-Kerns voll ist, werden Aktualisierungen zu einer vollständigen Invalidation-Benachrichtigung zusammengefasst und nach Wiederherstellung zugestellt, sodass keine Stillstandsverluste auftreten. Der eingebettete Single-Thread-Modus und `run_topology` teilen sich dieselben `ChangeWatcher`-Endpunkte.

Der Singleton-Slot ist ein prozessweites atomares Flag. Wird in demselben Prozess eine zweite Instanz erstellt, wird `Error::DuplicateInstance` zurückgegeben. Nach der Freigabe der ersten Instanz wird das Flag entsprechend aufgehoben. `shutdown()` stoppt die Annahme neuer Aufgaben und gibt das Flag frei, ohne dass verbliebene Handles zurückbleiben.

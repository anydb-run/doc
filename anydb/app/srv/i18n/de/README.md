# anydbd

`anydbd` ist der Service-Daemon von anydb: Er bindet PostgreSQL-Listener an `N` Arbeitskernen, während ein separater Infra-Kern für Catalog-CDC, GC und Abrechnung zuständig ist. Gleichzeitig stellt er den Prometheus-Management-Endpunkt bereit.

Es richtet sich an Szenarien, in denen mehrere PostgreSQL-kompatible Dienste mit Multi-Organisation auf einem einzelnen Rechner oder in Containern ausgeführt werden müssen. Jeder Arbeitskern bindet seinen eigenen `SO_REUSEPORT`-Listener; es gibt keine zentrale Steuerung. Jede Sitzung gehört genau einem Kern.

Beim Start eines echten Clusters wird `server::run_topology` aufgerufen: `anydb::run_topology` erstellt eine `N + 1`-Bindungstopologie (Infra-Kern + Arbeitskerne), wobei jeder Arbeitskern seinen eigenen Listener bindet. Der erste Arbeitskern übernimmt gleichzeitig die Verwaltungs-Endpunkte.

Werden mehrere Engine-Funktionen gleichzeitig aktiviert, bindet derselbe Arbeitskern neben dem PostgreSQL-Listener für die übrigen Engines Standardports gemäß `EngineModuleSpi`-Deskriptor (MariaDB `3306`, Oracle `1521`, Valkey `6379`); alle Protokolle teilen sich denselben `hio`-Event-Loop. Die Protokollverarbeitung für Nicht-PostgreSQL-Engines wird nachträglich durch die jeweiligen Service-Crates angeschlossen; die aktuelle Konfiguration ist für das Lauschen, die Anzahl der Arbeitskerne und den sauberen Herunterfahren zuständig.

Die `pg`-Funktion aktiviert sowohl den Wire-Service als auch den Management-Endpunkt. Werden nur `mariadb`, `oracle` oder `valkey` aktiviert, bindet `serve` lediglich den Standardport der jeweiligen Engine, und der Management-Endpunkt ist nicht verfügbar. Jede einzelne Funktion lässt sich unabhängig kompilieren, ohne irrelevante Protokollstapel mitzuziehen.

## Organisationsverwaltung und Rechengruppen

Bei einer dedizierten Bereitstellung kann `ANYDB_VALKEY_PLANE=sys` gesetzt werden, um das Organisationsverzeichnis freizuschalten, oder `usage`, um Abfragen zum Verbrauch der eigenen Organisation zu ermöglichen. Beide werden separat bereitgestellt und verwenden unabhängige Schlüsselräume und Anmeldedaten. Beim Start muss `ANYDB_VALKEY_PASSWORD` angegeben werden. Ohne festgelegten Zweck bieten normale Listener diese Befehle nicht an. Mit `SELECT` kann der Zweck nicht gewechselt werden. Weitere Informationen finden Sie unter [Verwaltungsinterface](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

Der Deaktivierungsstatus von Organisationen wird im System-Schlüsselraum gespeichert. Wenn PostgreSQL-Verzeichnisse und Systemverzeichnisse getrennt sind, abonnieren die Arbeitsknoten zusätzlich Organisationsmetadaten und stellen die Abonnements entsprechend ihrem jeweiligen Fortschritt wieder her. Valkey nutzt den System-Änderungsstrom weiter. Nach Einreichung der Deaktivierung schließen die Knoten die alten Verbindungen erst, wenn sie eine Benachrichtigung erhalten. Für separat bereitgestellte Verwaltungs- und Verbrauchslesekonten müssen die Berechtigungen separat widerrufen werden.

Der Prototyp verwendet neue Formate für Organisations- und Datenbankdatensätze. Beim Versionswechsel wird ein leerer Schlüsselraum verwendet, um Rechengruppen und Kontoberechtigungen neu zu initialisieren. Der Dienst migriert alte Daten nicht automatisch.

Setzen Sie sowohl `ANYDB_POLICY_SOCKET` als auch `ANYDB_POLICY_PASSWORD`, damit PostgreSQL- und Valkey-Arbeitskerne die Verwaltungsbibliothek über lokale Sockets lesen können. Aktivieren Sie zunächst mit `anydb_admin::AdminExt::set_policy_password` das schreibgeschützte Dienstkonto. Fehlt eine der Variablen oder ist sie leer, tritt ein Fehler auf. Wenn beide nicht gesetzt sind, wird die lokale Standardgruppe verwendet; die CPU-Zeitgrenze für eine einzelne Anfrage beträgt 1 Sekunde.

Jeder Arbeitskern verwendet eine Caching-Dauer pro Organisation und gebundenem Benutzer. Nicht gebundene Benutzer gehören zur schreibgeschützten Gruppe 1. Die Plattform konfiguriert den `group`-Hash über numerische Gruppennummern; Organisationskonten sind schreibgeschützt. Beim ersten Lesezugriff werden gleichzeitige Anfragen zusammengefasst; bei einem Cache-Treffer ist kein Warten auf die Verwaltungsbibliothek erforderlich. Bei aktiven Benutzern wird nach 2,5 Sekunden Caching eine Hintergrundaktualisierung ausgelöst; nach 5 Sekunden müssen neue Werte eingeholt werden. Inaktive Benutzer lösen keine Abfragen aus.

Das Lesen von Gruppen beinhaltet eine Wartezeit von maximal 2 Sekunden, die nicht zur CPU-Zeit des Geschäftsbetriebs zählt. Ohne gültige Richtlinie wird die Ausführung verweigert; PostgreSQL rollt geöffnete Transaktionen zurück. Bereits gestartete Anfragen verwenden weiterhin das ursprüngliche Budget. Die Konfiguration von Gruppen ändert weder die Berechtigungen der Bibliothek noch den historischen Verbrauch.

## Benutzerdefinierte Plugins

`ServerApp` lädt standardmäßig alle für die aktivierten Funktionen vorgesehenen eingebauten Erweiterungen und kann darüber hinaus benutzerdefinierte Erweiterungen hinzufügen. Zustandslose Plugins werden bei der Startzeit automatisch durch `with_auto_plugin` installiert, während `with_plugin` lediglich die Erweiterung registriert und auf `CREATE EXTENSION` wartet:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Beispiel für benutzerdefinierte Erweiterung")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Plugins, die kerninternen Zustand wie `Rc`, `Cell` usw. halten, verwenden `with_plugin_factory` oder `with_auto_plugin_factory`; die Factory-Closure wird kernübergreifend weitergegeben, die Plugin-Instanzen selbst müssen nicht `Send` implementieren und werden von jedem Arbeitskern neu erstellt:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Ein vollständiges Beispiel finden Sie in `examples/custom_plugin.rs`.

Nicht benötigte eingebaute Erweiterungen können in `Cargo.toml` herausgeschnitten werden, während die erforderlichen Engine-Funktionen erhalten bleiben:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Von `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` und `hstore` werden nur die aktivierten in den Build aufgenommen; nicht aktivierte Erweiterungen und ihre Abhängigkeiten gelangen nicht in die Binärdatei.

## Build und Ausführung

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Starten Sie zunächst PD und TiKV. Geben Sie die PD-Adresse über `--pd-endpoint-li` oder die Konfigurationsdatei an. Der Dienst löst über PD den Schlüsselraum auf und verbindet sich mit TiKV. Beim ersten Erstellen eines Schlüsselraums muss `--auto-create-keyspace` aktiviert werden.

Zum Beenden des Prozesses werden `SIGTERM` oder `SIGINT` verwendet: Der Service nimmt keine neuen Verbindungen mehr an; inaktive Verbindungen werden nach einer `FATAL 57P01`-Meldung geschlossen. Noch aktive Sitzungen werden maximal `--shutdown-grace-ms` lang gewartet; nach Ablauf des Zeitlimits werden sie über ein Abbruch-Token zurückgerollt und freigegeben.

`anydb_conn{state="active"|"idle"}` unter `/metrics` wird aus den jeweiligen `ServerStat`-Objekten entnommen und spiegelt die aktuelle Anzahl aktiver und geparkter Verbindungen wider, nicht die Zahl ausgeführter Anweisungen.

### Debug-Builds

Innerhalb des Arbeitsbereichs aktivieren die Entwicklungs- und Test-Builds von `anydb_srv` Optimierungen der Stufe 1, wobei Debug-Assertions und Exception-Unwinding erhalten bleiben. Dadurch lässt sich die Stack-Unwinding-Tabelle für den vollständigen Protokoll-Build verkleinern, um zu vermeiden, dass der Offsetbereich des kompakten Unwinding-Formats von macOS überschritten wird.

Der Server kann mit `cargo build -p anydb_srv --all-features --bin anydbd` gebaut werden. Anschließend kann mit `size -m target/debug/anydbd` die Größe von `__eh_frame` überprüft werden.

## Kommandozeile

- `--config <PATH>`: Liest die `.nt`-Konfigurationsdatei.
- `--keyspace <NAME>`: Keyspace-Name für API v2, Standard: `anydb`.
- `--keyspace-id <24-BIT>`: Explizite Keyspace-Kennung.
- `--auto-create-keyspace <true|false>`: Erstellt den Keyspace bei Fehlen über PD API v2; standardmäßig aktiviert. Explizites `false` überschreibt den Standardwert.
- `--worker-core-cnt <N>`: Anzahl der SQL-Arbeitskerne; zusätzlich wird ein Infra-Kern verwendet.
- `--pin-cpu-li <0,2,4>`: Explizite CPU-Bindungsliste.
- `--default-org-timeout <MS>`: Vorlage für die Erstellungsphase bei `CREATE ORG`; standardmäßig `0` für unbegrenzt.
- `--tls-mode <disabled|allow|require>`: Transport-Sicherheitsmodus; explizites `disabled` wird nicht durch ein Zertifikatspaar in `allow` umgeschrieben.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Serverzertifikat und privater Schlüssel.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Lausaddressen für Klartext bzw. eigenständiges TLS; beide können gleichzeitig aktiv sein.
- `--admin-listen <ADDR>`: Management-Endpunkt-Adresse, Standard: `127.0.0.1:9187`.
- `--pg-port <PORT>`: Port im lokalen Socket-Dateinamen.
- `--uds-dir <DIR>`: Verzeichnis für lokale Sockets; bei Angabe wird zusätzlich unter `.s.PGSQL.<port>` gelauscht.
- `--shutdown-grace-ms <MS>`: Graceful-Shutdown-Zeitraum, Standard: `30000`.
- `--grpc-compression <none|gzip>` sowie `--grpc-gzip-level`, `--grpc-compress-min-byte` und `--grpc-max-decode-byte`: TiKV-gRPC-Kompression.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID-Cache.
- `--pd-endpoint-li <A,B>`: Kommagetrennte PD-Adressen.

Die Priorität ist festgelegt als: Befehlszeile > `.nt`-Datei > eingebaute Standardeinstellungen.

## Konfigurationsdatei

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

Sowohl `autoid.max_entries` als auch `autoid.max_entry` sind verfügbar; beide sind äquivalent.

`default_org_timeout` beeinflusst nur die Vorlage für die Erstellungsphase, wenn bei `CREATE ORG` keine explizite Begrenzung angegeben wird; es handelt sich nicht um eine harte Laufzeit-Obergrenze.

## Massenimport von Verbrauchsdaten

`usage.flush_interval_ms` steuert das Intervall, in dem im Hintergrund der Verbrauch an TiKV geschrieben wird; standardmäßig 60 Sekunden. Abfragen prüfen die CPU-Zeitgrenze pro Rechengruppe in Echtzeit. Beide Konfigurationen sind voneinander unabhängig.

Die Geschäftsbibliothek fasst die CPU-Nanosekunden der Threads nach stabilen Benutzerkennungen zusammen; nicht identifizierbare Benutzer werden in einer separaten Spalte erfasst. Die Speicherung wird anhand der lokalen Nettoänderung jedes Prozesses berechnet. Minütlich wird geprüft, ob die Zu- oder Abnahme 128 MB erreicht; der Rest wird zum nächsten UTC-Stundentick eingereicht. Das Organisationsverzeichnis und die Verbrauchsabfrage-Sonderdatenbank sind nicht an die Abrechnungswarteschlange angebunden. Die über das Verwaltungsinterface nach Rollen angezeigten Diagnosestatistiken werden nicht mehr in die Abrechnungsbibliothek geschrieben.

Derselbe Sammler fasst die Inkremente der verschiedenen Organisationen zusammen und beginnt mit der Zeitmessung nach Erhalt des ersten Eintrags. Fortlaufende Abfragen verschieben die Einreichung nicht. Im Leerlauf werden keine Verbrauchsdaten in die Datenbank geschrieben; jeder Knoten jeder Engine aktualisiert und reicht den Fortschritt nur zum vollen Stundentick ein. Erreicht die Anzahl der ausstehenden Einträge die Hälfte der Kapazität, wird eine vorzeitige Einreichung versucht – ebenso bei explizitem Refresh oder normalem Herunterfahren. Ein Refresh wird pro Ziel-Schlüsselraum in Blöcke aufgeteilt; bei Fehlern wird die Batch-Nummer wiederverwendet und der Vorgang wiederholt.

Ein PostgreSQL-Dienst mit einem einzelnen Event-Loop empfängt alle 10 Sekunden per Heartbeat Inkremente und prüft deren Fälligkeit. In der Standardkonfiguration kann ein Inkrement, das den Heartbeat knapp verpasst hat, bis zu etwa 70 Sekunden auf den Beginn der Schreibverarbeitung warten. Ein Multi-Core-Dienst weckt den Collector beim Eingang eines Inkrements.

Beim Herunterfahren eines Multi-Core-PostgreSQL-Dienstes wird gewartet, bis die Arbeitskerne abgeschlossen haben und die restlichen Inkremente empfangen werden. Valkey wartet vor dem Start der Anwendungsbereitschaft auf die Registrierung der Schreiber; bei normalem Herunterfahren wird maximal 1 Sekunde gewartet, um die Warteschlange zu leeren. Nach einem Timeout wird dennoch versucht, die bereits empfangenen Daten zu committen, wobei der Fehl-Meldezustand beibehalten wird. Ein unkontrollierter Prozessabbruch kann uncommitted Inkremente verlieren. Eine Kürzung des Intervalls verkleinert das Risikofenster im Normalbetrieb, erhöht aber die Schreibhäufigkeit.

## Veröffentlichung des Verbrauchs je Datenbank

Ein vertrauenswürdiger Hintergrundprozess ruft `server::ledger::publish_database` auf und übergibt den Verbrauchsspeicher des Anwendungsschlüsselraums, die Verbindung zur Abrechnungsdatenbank, die vom Verzeichnis validierte Datenbank-Öffnungsbestätigung sowie `end_hour`. Jede Datenbank wird von einer Veröffentlichungsaufgabe in zeitlicher Reihenfolge bearbeitet. Normale Abfragen verbinden nicht mit der Abrechnungsdatenbank.

- `end_hour` bezeichnet die in der Statistik nicht enthaltene Stundengrenze. Aufsummierung nach UTC-Kalendermonaten; am 1. des Folgemonats um 00:00 erfolgt die Rechnungsabgrenzung für den Vormonat.
- Der Knotenfortschritt wird automatisch aus dem TiKV-Snapshot der Anwendung gelesen. Registrierungs-, aktive und fehlend meldende Knoten nehmen am Abgleich teil. Überschreitet der Anfrageschlusszeitpunkt den Bestätigungszeitpunkt des langsamsten Knotens, wird die Veröffentlichung abgelehnt. Zur Fehlersuche `TiKvUsageStore::source_progress` heranziehen. Automatisches Hintergrund-Scheduling und die Behebung fehlender Meldungen sind noch nicht angebunden.
- Standard-Benutzer behalten auch bei Inaktivität einen Nullwert. Nicht zugeordneter Verbrauch wird gesondert als Benutzer 0 geführt. Summe und Details einer gesamten Datenbank stammen aus derselben Leseoperation und dürfen nicht doppelt verrechnet werden. Bei einem Fehlschlag der Veröffentlichung zunächst denselben Batch erneut versuchen.

Führen Sie im Stammverzeichnis des Repositories `./app/admin/test.sh --ledger` aus. Benötigt werden das Docker-Testimage sowie `valkey-server` und `valkey-cli`. Der Programm-Pfad kann über `VALKEY_SERVER` angegeben werden. Das Skript startet temporäre Instanzen von TiKV und Valkey und prüft die Wiedergabe bei zwei Knoten, die Kapazität über Monatsgrenzen hinweg, die Ablehnung fehlender Berichte sowie Leseabfragen; nach dem Beenden werden die Ressourcen bereinigt. Wird `ANYDB_TEST_PD` angegeben, wird ein externer Testcluster wiederverwendet, wobei die darin enthaltenen Testdaten erhalten bleiben.

## Überprüfung der Hintergrundbereinigung in Valkey

Führen Sie `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` aus. Prüfen Sie, ob nach einem Neustart aufgelaufene Aufgaben vollständig abgearbeitet werden, ob nach Erreichen des Limits pro Runde sofort weitergearbeitet wird und ob die Scan-Vorgänge bei Inaktivität gestoppt werden. Daten in kleinem Umfang werden schlüsselweise gelöscht, Daten in großem Umfang können zusammengefasst bereinigt werden. Der Test prüft die Warteschlange für anstehende Bereinigungen; die Anzahl bereits verarbeiteter Aufgaben oder der Speicherbedarf darf nicht aus der Anzahl ganzer Löschoperationen abgeleitet werden.

## Verwaltungsoberfläche

- `GET /healthz`: Bereitkeitsprüfung, gibt `ok` zurück.
- `GET /livez`: Lebensfähigkeitsprüfung, gibt `ok` zurück.
- `GET /metrics`: Prometheus-Textformat, enthält Verbindungsanzahl, TSO-Latenz, TiKV-`slow_score`, CDC-Latenz, Abrechnungs-Flushes, Paging-/Bucket-Rollbacks, Sperrauflösung, Region-Wiederholungsversuche und Replikationslatenz. Die Verbindungsanzahl und die Anfragenzahlen stammen aus Echtzeit-Zählern der Arbeitskerne und ändern sich unmittelbar nach der Abfrage.

Jede Verbindung zur Verwaltungsoberfläche wird in einer separaten Aufgabe verarbeitet. Für das Lesen von Anfrage-Headern gilt ein Timeout, die Anzahl gleichzeitiger Verbindungen ist begrenzt. Langsame Clients blockieren weder `/metrics` noch `/healthz` oder `/livez`.

## Netzwerk und Kernel

Der Listener aktiviert `SO_REUSEPORT` und `TCP_DEFER_ACCEPT` und konfiguriert für Verbindungen Keep-Alive sowie einen bestmöglichen `TCP_USER_TIMEOUT`. Es wird ausschließlich auf die automatische sysctl-Anpassung von `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` gesetzt, ohne `SO_RCVBUF` zu begrenzen, um die automatische Anpassung des Empfangsfensters nicht zu deaktivieren.

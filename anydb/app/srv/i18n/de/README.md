# anydbd

`anydbd` ist der Service-Daemon von anydb: Er bindet PostgreSQL-Listener an `N` Arbeitskernen, während ein separater Infra-Kern für Catalog-CDC, GC und Abrechnung zuständig ist. Gleichzeitig stellt er den Prometheus-Management-Endpunkt bereit.

Er richtet sich an Szenarien, in denen mehrmandantenfähige, PostgreSQL-kompatible Dienste auf einem einzelnen Rechner oder in Containern ausgeführt werden sollen. Jeder Arbeitskern bindet einen eigenen `SO_REUSEPORT`-Listener, es gibt keine zentrale Steuerung; jede Sitzung gehört genau einem Kern.

Der Start eines echten Clusters erfolgt über `server::run_topology`: `anydb::run_topology` erstellt eine `N + 1`-Bindungstopologie (Infra-Kern + Arbeitskerne), jeder Arbeitskern bindet seinen eigenen Listener, der erste Arbeitskern hostet zusätzlich den Management-Endpunkt. Die `--mock`-Konfiguration verwendet weiterhin den single-threaded-`serve`-Modus für die direkte Ansteuerung deterministischer Tests.

Werden mehrere Engine-Funktionen gleichzeitig aktiviert, bindet derselbe Arbeitskern neben dem PostgreSQL-Listener für die übrigen Engines Standardports gemäß `EngineModuleSpi`-Deskriptor (MariaDB `3306`, Oracle `1521`, Valkey `6379`); alle Protokolle teilen sich denselben `hio`-Event-Loop. Die Protokollverarbeitung für Nicht-PostgreSQL-Engines wird nachträglich durch die jeweiligen Service-Crates angeschlossen; die aktuelle Konfiguration ist für das Lauschen, die Anzahl der Arbeitskerne und den sauberen Herunterfahren zuständig.

Die `pg`-Funktion aktiviert sowohl den Wire-Service als auch den Management-Endpunkt. Werden nur `mariadb`, `oracle` oder `valkey` aktiviert, bindet `serve` lediglich den Standardport der jeweiligen Engine, und der Management-Endpunkt ist nicht verfügbar. Jede einzelne Funktion lässt sich unabhängig kompilieren, ohne irrelevante Protokollstapel mitzuziehen.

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
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` verwendet einen prozessinternen deterministischen Cluster und eignet sich für Entwicklungs- und Integrationstests. Ohne diesen Parameter wird `--pd-endpoint-li` gelesen, über PD der Keyspace aufgelöst, die Stores entdeckt und ein echter TiKV-Client aufgebaut.

Zum Beenden des Prozesses werden `SIGTERM` oder `SIGINT` verwendet: Der Service nimmt keine neuen Verbindungen mehr an; inaktive Verbindungen werden nach einer `FATAL 57P01`-Meldung geschlossen. Noch aktive Sitzungen werden maximal `--shutdown-grace-ms` lang gewartet; nach Ablauf des Zeitlimits werden sie über ein Abbruch-Token zurückgerollt und freigegeben.

`anydb_conn{state="active"|"idle"}` unter `/metrics` wird aus den jeweiligen `ServerStat`-Objekten entnommen und spiegelt die aktuelle Anzahl aktiver und geparkter Verbindungen wider, nicht die Zahl ausgeführter Anweisungen.

## Kommandozeile

- `--config <PATH>`: Liest die `.nt`-Konfigurationsdatei.
- `--keyspace <NAME>`: Keyspace-Name für API v2, Standard: `anydb`.
- `--keyspace-id <24-BIT>`: Explizite Keyspace-Kennung.
- `--auto-create-keyspace <true|false>`: Erstellt den Keyspace bei Fehlen über PD API v2; standardmäßig aktiviert. Explizites `false` überschreibt den Standardwert.
- `--worker-core-cnt <N>`: Anzahl der SQL-Arbeitskerne; zusätzlich wird ein Infra-Kern verwendet.
- `--pin-cpu-li <0,2,4>`: Explizite CPU-Bindungsliste.
- `--default-tenant-timeout <MS>`: Timeout-Vorlage für die Erstellungsphase von `CREATE TENANT`; Standard `0` bedeutet unbegrenzt.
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
- `--mock`: Verwendet einen prozessinternen deterministischen Cluster.

Die Priorität ist festgelegt als: Befehlszeile > `.nt`-Datei > eingebaute Standardeinstellungen.

## Konfigurationsdatei

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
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
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

Sowohl `autoid.max_entries` als auch `autoid.max_entry` sind verfügbar; beide sind äquivalent.

`default_tenant_timeout` betrifft nur die Vorlage für die Erstellungsphase, wenn bei `CREATE TENANT` kein explizites Limit angegeben wird; es handelt sich nicht um eine harte Obergrenze zur Laufzeit.

## Verwaltungsoberfläche

- `GET /healthz`: Bereitkeitsprüfung, gibt `ok` zurück.
- `GET /livez`: Lebensfähigkeitsprüfung, gibt `ok` zurück.
- `GET /metrics`: Prometheus-Textformat, enthält Verbindungsanzahl, TSO-Latenz, TiKV-`slow_score`, CDC-Latenz, Abrechnungs-Flushes, Paging-/Bucket-Rollbacks, Sperrauflösung, Region-Wiederholungsversuche und Replikationslatenz. Die Verbindungsanzahl und die Anfragenzahlen stammen aus Echtzeit-Zählern der Arbeitskerne und ändern sich unmittelbar nach der Abfrage.

Jede Verbindung zur Verwaltungsoberfläche wird in einer separaten Aufgabe verarbeitet. Für das Lesen von Anfrage-Headern gilt ein Timeout, die Anzahl gleichzeitiger Verbindungen ist begrenzt. Langsame Clients blockieren weder `/metrics` noch `/healthz` oder `/livez`.

## Netzwerk und Kernel

Der Listener aktiviert `SO_REUSEPORT` und `TCP_DEFER_ACCEPT` und konfiguriert für Verbindungen Keep-Alive sowie einen bestmöglichen `TCP_USER_TIMEOUT`. Es wird ausschließlich auf die automatische sysctl-Anpassung von `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` gesetzt, ohne `SO_RCVBUF` zu begrenzen, um die automatische Anpassung des Empfangsfensters nicht zu deaktivieren.

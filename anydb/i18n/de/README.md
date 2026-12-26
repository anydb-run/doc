<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/de/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/de/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/de/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/de/mobile.24.svg" width="100%" alt="Klicken Sie, um AnyDB Multi-Protokoll-Verteilte Datenbank auszuprobieren" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB ist eine vollständig in Rust geschriebene verteilte Multi-Protokoll-Datenbank. Sie basiert auf [TiKV](https://github.com/tikv/tikv)-Schlüssel

Sie integriert mehrere Protokolle auf einer einheitlichen Basis aus verteiltem Speicher, Mandantenfähigkeit und Nutzungsmessung, ohne für verschiedene Engines separate Cluster betreiben zu müssen. Sie unterstützt nahtlose horizontale Skalierung bis in den Bereich von mehreren zehn Millionen und kann Millionen inaktiver Verbindungen tragen.

Neben dem Betrieb als eigenständige Primärdatenbank kann AnyDB direkt als Replikat einer bestehenden PostgreSQL- (PG-) oder Valkey- (Redis-) Primärdatenbank eingebunden werden, für Offsite-Backups, Offloading schreibgeschützter Analysen und inkrementelle Migration. Entsprechende Fähigkeiten für MariaDB und Oracle befinden sich noch in der Roadmap.

## Protokollunterstützung

PostgreSQL und Valkey sind serverseitig standardmäßig aktiviert und können über Cargo-Feature-Flags bedarfsgerecht zugeschnitten werden. MariaDB und Oracle gehören nicht zum Standard-Feature-Set und müssen explizit aktiviert werden. Jedes Protokoll lauscht auf einem eigenen Port und isoliert seinen spezifischen Keyspace über einen konfigurierbaren Präfix, sodass ein einzelner TiKV-Cluster mehrere AnyDB-Instanzen ohne gegenseitige Beeinträchtigung hosten kann.

| Protokoll | Standardport | Feature-Flag | Standardstatus | Kompatibilität und Replikationsumfang |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | aktiviert | PostgreSQL-19-Protokoll und bidirektionale logische Replikation auf Basis von `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | aktiviert | Valkey-9.2-Protokoll (standardmäßig RESP2, Upgrade auf RESP3 über `HELLO 3`), Lua 5.1/Funktionen (standardmäßig RESP2, RESP3 über `setresp(3)` aktiviert) sowie `PSYNC2`/AOF-Replikation |
| MariaDB(MySQL) | `3306` | `mariadb` | deaktiviert, Roadmap | MariaDB-13.2-Protokoll und bidirektionale Binlog-Replikation |
| Oracle(IvorySQL) | `1521` | `oracle` | deaktiviert, Roadmap | Semantik von [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-Protokoll und logische Änderungsströme |

End-to-End-Regressionstests zur Abdeckung der Kompatibilität mit den Kern-Workflows von Open-Source-Anwendungen und Verwaltungstools finden sich unter [compat](https://atomgit.com/anydb/compat).

## Replikate und Offsite-Backups

Durch die Aufnahme der nativen Replikationsströme der jeweiligen Protokolle kann AnyDB Daten im Replikatmodus synchronisieren, ohne bestehende Primärdatenbanken oder Anwendungscode zu ändern:

- Offsite-Notfallwiederherstellungs-Backup: Änderungen der Upstream-Primärdatenbank über Rechenzentren hinweg abonnieren und zentral im selben TiKV-Cluster persistent speichern.
- Auslagerung von schreibgeschützten und Reporting-Workloads: Schreibgeschützte Geschäftsabfragen, Statistik-Exporte und Backup-Abbrüfe bearbeiten, um die Last der Quell-Primärdatenbank zu verringern.
- Bidirektionale Schleifenvermeidung und gestufte Cutover: Transaktionsherkunfts-IDs verhindern Replikationsschleifen und unterstützen Dual-Write-Abgleich sowie Cutover-Übungen während der Migration.

## Multi-Tenant und Verwaltung

- Organisations- und Datenbankisolierung: Unterstützt `u64`-Organisationskennungen und `u64`-Datenbankkennungen. Inaktive Organisationen verbrauchen nur etwa 1 KB Metadaten und weisen keine dedizierten Threads oder leeren Regions zu.
- Verbindungs-Scheduling und Zustandsdehydrierung: Mit [hio](https://crates.io/crates/hio) werden Per-Core-Bindung und eine lockfreie Netzwerk-Ereignisschleife realisiert. Zustände inaktiver Verbindungen können dehydriert und ausgesetzt werden, um die Speicherbasis in einem angemessenen Rahmen zu halten.
- Vierstufige Timeout-Steuerung: Der kleinste Nicht-Null-Wert auf Organisations-, Datenbank-, Benutzer- und Sitzungsebene dient als Timeout-Obergrenze und unterwirft langsame Abfragen und lang laufende Transaktionen einer einheitlichen Beschränkung.
- Nutzungsmessung und Kostenaufteilung: Lese-/Schreib-, Rechen- und Speichernutzung in Echtzeit nach Organisation, Datenbank und Benutzer erfassen, um Multi-Organisations-Abrechnungssysteme aufzubauen.

## Container in extremem Umfang und chinesische Wortsegmentierung

- Container-Speicher im Hunderte-Millionen-Bereich: Hash-, Set-, ZSet-, List-, Stream- und Bitmap-Container in Valkey (Redis) werden in versionierte Unterschlüssel aufgeteilt und in TiKV gespeichert. Große Container werden durch Versionswechsel in Kombination mit asynchroner Hintergrundbereinigung gelöscht, während das Aufwecken blockierter Warteschlangen durch Änderungsströme und Kern-zu-Kern-Benachrichtigungen angesteuert wird.
- Chinesische Wortsegmentierung und Volltextsuche: Sowohl die SQL-Volltextsuche als auch Valkey Search verwenden [mcut](https://crates.io/crates/mcut) für die chinesische Wortsegmentierung und [lexf](https://crates.io/crates/lexf) für die Wortformnormalisierung zum Aufbau invertierter Indizes.

## Roadmap: MariaDB und Oracle

Der benutzerorientierte Lieferumfang dieser Phase umfasst PostgreSQL, Valkey sowie gemeinsame Basiskomponenten. Die Protokolle, Dialekte, Systemansichten, Replikation und Kompatibilitätssuites von MariaDB und Oracle bleiben im Code-Repository und in den Regressionstest-Gates erhalten, sind jedoch nicht in der Standarddistribution enthalten:

- Die Standard-Cargo-Features von `app/srv` und `app/embed` umfassen nur `pg`, `valkey`, `builtin_all` und `pg_abi`; zum Bauen von MariaDB oder Oracle müssen die Features `mariadb` bzw. `oracle` explizit aktiviert werden.
- Container- und lokale Entwicklungskonfigurationen setzen `mariadb.enabled` und `oracle.enabled` standardmäßig auf `false`; spezielle Integrationskonfigurationen können sie wieder aktivieren.
- Die zugehörigen Aufgabenkarten befinden sich im Verzeichnis `issue/next/` und sind nach Kategorien wie Kompatibilitätssuites, Verwaltung, Replikation, Ökosystemanwendungen und Performance gruppiert. Der aktuelle Mainline hat ihnen noch keine parallelen Entwicklungsstränge zugewiesen.
- `./test.sh` und `./sh/clippy.sh` verwenden weiterhin `--all-features`; daher dienen die vorhandenen Tests für die beiden Engines weiterhin als Regressionstest-Gates und nicht als aktuelle Abnahmeziele.

Um sie wieder zu aktivieren, müssen zunächst die P0/P1-Backlog-Aufgaben für PostgreSQL, Valkey und die gemeinsamen Basiskomponenten abgeschlossen, mindestens ein reproduzierbarer Abnahmepfad für reale Anwendungen bereitgestellt und bestätigt werden, dass sie nicht erneut gemeinsame Executoren oder Protokollpfade belegen.

## Modulstruktur

| Verzeichnis | Aufgabe |
| --- | --- |
| `core/` | Protokollunabhängige Typen, Frame-Kodierung/-Dekodierung, arithmetische Kodierung, Tupelserialisierung, Volltext-Infrastruktur und vektorisierte Ausdrucksauswertung |
| `net/` | Protokollübergreifend gemeinsame Netzwerkprimitive und Listener-Assemblierung |
| `kv/` | TiKV-gRPC-Transportschicht, Coprocessoren, Flusskontrolle, Keyspace-Handles und Transaktionskoordination |
| `engine/` | Katalogmetadaten, AutoID, Indizes, Transaktionsspeicher, Online-DDL, Partitionierung, Volltextsuche, Organisationskatalog, Nutzungsmessung und Änderungserfassung |
| `sql/` | SQL-Dialekte, Zwischendarstellung, Planoptimierung, Executor, virtuelle Maschine und Trigger |
| `db/pg/` | PostgreSQL-Protokoll, Parsing, Bindung, Netzwerkzugriff, Engine, Systemansichten und logische Replikation |
| `db/valkey/` | Valkey-Protokoll, Speicherung, Server, Replikation, Warteschlangen, Lua, JSON und Suche |
| `db/mariadb/`、`db/oracle/` | MariaDB- und Oracle-Protokolle sowie deren Implementierungen in der Roadmap |
| `plugin/` | Eingebaute Erweiterungs-Plugins und PG-C-ABI-kompatible Adapter |
| `app/` | Eingebettete Laufzeitumgebung, Service-Daemons, Verwaltungsinterface und Kommandozeilen-Tools |
| `dev/` | Test-Stubs und Entwicklungs-Hilfslaufzeitumgebung |
| `tests/` | Testfälle für die zentrale Kompatibilitätsbewertung und End-to-End-Validierung |

## Schneller Einstieg mit Containern

Klonen Sie das eigenständige [AnyDB-Container-Deploy-Repository](https://github.com/anydb-run/docker), um mit einem Klick einen Demo-Cluster oder eine lokale Entwicklungsumgebung mit integrierter Konsole zu starten:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimaler Kerncluster (Daten werden in ./data/pd und ./data/tikv persistent gespeichert)
./up.js

# Alternativ kann mit einem Klick eine lokale Entwicklungsumgebung gestartet werden, die pgAdmin 4 und phpMyAdmin ohne Passwort enthält
./dev.js
```

Für Netzwerke in Festlandchina kann stattdessen die AtomGit-Adresse `https://atomgit.com/anydb/docker.git` verwendet werden. Weitere Informationen zu Konfigurationsoptionen und Parametern finden Sie unter [docker](https://atomgit.com/anydb/docker).

## Erstellen und Ausführen

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Tests ausführen

Führen Sie im Stammverzeichnis des Repositories `./test.sh` aus, um alle Funktionen zu aktivieren, Standardtests durchzuführen und fehlgeschlagene Tests zusammenzufassen. Nutzen Sie während der Entwicklung `-p` zur Auswahl von Paketen und `--test` zur Auswahl von Testgruppen, um das Kompilieren nicht relevanter Tests zu vermeiden. Am Ende können Testfall-Schnipsel hinzugefügt werden.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Die Testfälle für Berechtigungen, Befehle, Netzwerk, Pipelines und Speicherung von Valkey befinden sich jeweils unter `access`, `command`, `network`, `pipeline` und `storage`. Neue Testfälle werden in das entsprechende Verzeichnis eingefügt und in `main.rs` als Module registriert. Tests, die einen separaten globalen Allocator benötigen, werden einzeln kompiliert.

Das Verwaltungsinterface verfügt über einen eigenen Arbeitsbereich. Führen Sie `./app/admin/test.sh` aus, um lokale Berechtigungen sowie Lese- und Schreibvorgänge zur Nutzungskontrolle zu prüfen. Mit `--all` können zusätzlich die tatsächliche Datenbanköffnung, Rechengruppen und Abrechnungsprozesse verifiziert werden; hierfür muss zuvor `anydbd` erstellt werden.

### Konfiguration

Die Konfigurationsdateien verwenden das [NestedText](https://nestedtext.org/)-Format und werden von [serde_nt](https://crates.io/crates/serde_nt) geparst:

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: Der für alle Engines gemeinsame Präfix des API-v2-Keyspaces.
- `node_id`: Die global eindeutige Kennung des Rechenknotens.
- `auto_create_keyspace`: Gibt an, ob ein Keyspace bei Nichtvorhandensein automatisch durch PD erstellt werden soll.
- `worker_core_cnt`: Anzahl der Worker-Kerne. Das System weist automatisch einen zusätzlichen Infrastruktur-Kern für CDC und GC zu.
- `admin_listen`: Die Listener-Adresse für das Verwaltungsinterface und die Überwachungsmetriken.
- `default_org_timeout`: Die Standard-Timeout-Vorlage für neu erstellte Organisationen, angegeben in Millisekunden (`0` bedeutet unbegrenzt).
- `tls_mode`: Der Modus für die Transportsicherheit; unterstützt `disabled`, `allow` und `require`. Die beiden letzteren erfordern die gleichzeitige Konfiguration von `tls_cert` und `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Unabhängige Konfigurationsabschnitte für jede Engine. `enabled` steuert, ob der Listener aktiviert ist, während `plain_listen` die Klartext-Listener-Adresse konfiguriert.
- `valkey.inline_value_max_byte`: Die maximale Größe für inline gespeicherte Werte; Werte darüber werden in Blockpfade ausgelagert.
- `tikv.pd_endpoint_li`: Eine durch Kommata getrennte Liste der PD-Knotenadressen.

## Vorab-Kompilierung, Veröffentlichung und plattformübergreifende Erstellung

Bei jedem Push eines `pg-v*`-Tags erstellt der Workflow in Linux-Containern parallel die Veröffentlichungspakete (`anydb.pg-<os>-<arch>.tar.zst` und `SHA256SUMS.txt`) für die sechs Ziele Linux, macOS und Windows (MSVC) und veröffentlicht sie auf GitHub Releases.

Lokaler Testlauf für Erstellung, Überprüfung und Ein-Klick-Veröffentlichung:

```bash
# Lokale Cross-Kompilierung und Überprüfung aller Ziele mit Docker (standardmäßig wird die Image-Quelle aus ci/env/local.env verwendet)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Vorschau oder Ausführung der Ein-Klick-Veröffentlichung (VERSION aktualisieren, committen, taggen und per SSH nach GitHub pushen)
./dist.js --dry-run
./dist.js
```

Die gestaffelten Umgebungsvariablen (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), die zeitgesteuerte Image-Aktualisierung und die Workflow-Skripte sind beschrieben unter [Plattformübergreifende Veröffentlichung und kontinuierliche Integration](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Informationen zu Leistungsstress-Tests und Vergleichsergebnissen finden Sie unter [bench](https://atomgit.com/anydb/bench).

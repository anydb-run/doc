# AnyDB

AnyDB ist eine rein in Rust geschriebene, verteilte Multi-Protokoll-Datenbank, die auf dem Key-Value-Speicher [TiKV](https://github.com/tikv/tikv) und kernspezifischem, sperrenfreiem Scheduling basiert und nativ mit den vier Protokollen PostgreSQL (PG), MariaDB (MySQL), Oracle (IvorySQL) und Valkey (Redis) kompatibel ist.

Es führt mehrere Protokolle auf einer gemeinsamen verteilten Speicher-, Multi-Tenant- und Abrechnungsbasis zusammen und vermeidet so die separate Clusterwartung für verschiedene Engines. Gleichzeitig unterstützt es eine nahtlose horizontale Skalierung im Bereich unter zehn Millionen sowie die Verwaltung von Millionen inaktiver Verbindungen.

Neben dem Betrieb als eigenständige Primärdatenbank kann AnyDB auch direkt als Sekundärinstanz bestehender PostgreSQL (PG), MariaDB (MySQL), Oracle oder Valkey (Redis)-Primärdatenbanken angebunden werden, um geografisch verteilte Backups, die Entlastung durch Lesezugriffe für Analysen sowie schrittweise Migrationen zu ermöglichen.

## Protokollunterstützung

Auf der Serverseite sind standardmäßig alle Protokolle aktiviert und können über Cargo-Feature-Schalter nach Bedarf eingeschränkt werden. Jedes Protokoll hört auf einem eigenen Port und isoliert seinen Keyspace über ein konfigurierbares Präfix, sodass ein einziger TiKV-Cluster mehrere voneinander unabhängige AnyDB-Instanzen hosten kann.

| Protokoll | Standardport | Feature-Schalter | Kompatibilität und Replikationsumfang |
| --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | PostgreSQL-19-Protokoll und bidirektionale logische Replikation über `pgoutput` |
| MariaDB (MySQL) | `3306` | `mariadb` | MariaDB-11.8-Protokoll und bidirektionale Binlog-Replikation |
| Oracle (IvorySQL) | `1521` | `oracle` | Semantik gemäß [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-Protokoll und logischer Änderungsstrom |
| Valkey (Redis) | `6379` | `valkey` | Valkey-9.2-Protokoll (standardmäßig RESP2, Upgrade auf RESP3 über `HELLO 3`), Lua 5.1/Function (standardmäßig RESP2, Aktivierung von RESP3 über `setresp(3)`) sowie `PSYNC2`/AOF-Replikation |

End-to-End-Regressionstests zur Kompatibilität des Hauptflusses mit Open-Source-Anwendungen und Verwaltungstools befinden sich unter [compat](https://atomgit.com/anydb/compat).

## Sekundärinstanzen und geografisch verteilte Backups

Über die Anbindung an die nativen Replikationsströme der jeweiligen Protokolle kann AnyDB Daten als Sekundärinstanz synchronisieren, ohne die bestehende Primärdatenbank oder den Anwendungscode verändern zu müssen:

- Geografisch verteilte Disaster-Recovery-Backups: Änderungen der übergeordneten Primärdatenbank werden über Rechenzentrumsgrenzen hinweg abonniert und zentral in einem einzigen TiKV-Cluster persistiert.
- Entlastung durch Lesezugriffe und Berichte: Reine Leseabfragen, statistische Exporte und Backup-Downloads werden übernommen, wodurch die Belastung der Quell-Primärdatenbank reduziert wird.
- Bidirektionale Schleifenvermeidung und schrittweiser Wechsel: Replikationsschleifen werden durch Transaktionsquellenkennzeichnungen verhindert; während der Migration werden Parallelbeschreibungen mit Vergleich und Wechselübungen unterstützt.

## Multi-Tenant und Verwaltung

- Isolation von Mandanten und Datenbanken: Unterstützung von Mandanten- und Datenbank-Identifikatoren im `u64`-Bereich; inaktive Mandanten belegen lediglich etwa 1 KB Metadaten, ohne eigene Threads oder leere Regions zuzuweisen.
- Verbindungsplanung und Entfeuchtung: Auf Basis von [hio](https://crates.io/crates/hio) werden Kernbindung und sperrenfreie Netzwerk-Event-Loops implementiert. Inaktive Verbindungen können entfeuchtet und geparkt werden, um den Mindestspeicherbedarf zu begrenzen.
- Vierstufige Timeout-Verwaltung: Auf den vier Ebenen Mandant, Datenbank, Benutzer und Sitzung wird jeweils der kleinste von null verschiedene Wert als Timeout-Obergrenze herangezogen, um langsame Abfragen und lang laufende Transaktionen einheitlich zu begrenzen.
- Verbrauchsbuchung: Lese- und Schreibvorgänge, Rechen- und Speichernutzung werden in Echtzeit nach Mandant, Datenbank und Benutzer erfasst, um ein Abrechnungssystem für mehrere Mandanten aufzubauen.

## Massenhaftes Container-Storage und chinesische Wortsegmentierung

- Storage für hunderte Millionen von Containern: Hash, Set, ZSet, List, Stream und Bitmap unter Valkey (Redis) werden in TiKV anhand von versionsbasierten Subschlüsseln aufgeteilt. Das Löschen großer Container erfolgt durch einen Versionswechsel in Kombination mit einer asynchronen Hintergrundbereinigung. Blockierende Warteschlangen werden über Änderungsströme und kernübergreifende Benachrichtigungen aufgeweckt.
- Chinesische Wortsegmentierung und Volltextsuche: SQL-Volltextsuche und Valkey-Suche verwenden gemeinsam [mcut](https://crates.io/crates/mcut) für die chinesische Wortsegmentierung sowie [lexf](https://crates.io/crates/lexf) zur Wortformzusammenführung, um einen invertierten Index zu erstellen.

## Modulstruktur

| Verzeichnis | Aufgabe |
| --- | --- |
| `core/` | Protokollunabhängige Typen, arithmetische Kodierung, Tupelserialisierung und Auswertung vektorisierter Ausdrücke |
| `codec/` | Binärkodierung und Codegenerierungstools |
| `kv/` | TiKV-gRPC-Transportschicht, Flusssteuerung, Keyspace-Handles und Transaktionskoordination |
| `engine/` | Verzeichnis-Metadaten, AutoID, Indizes, Transaktionsspeicher, Online-DDL, Partitionierung und Volltextsuche |
| `pg/` | PostgreSQL-Drahtprotokoll, Netzwerkanbindung, SPI, logische Replikation und Serverseite |
| `sql/` | SQL-Parsing, Optimierer, Generierung von Ausführungsplänen, Systemansichten, Prozedursprachen und Trigger |
| `plugin/` | Eingebaute Erweiterungsplugins und Kompatibilitätsschicht für die PG-C-ABI |
| `app/` | Eingebettete Laufzeitumgebung, Service-Daemons und Kommandozeilen-Tools |
| `tests/` | Tests zur zentralen Kompatibilität und End-to-End-Validierung |

## Container-Schnellstart

Klonen Sie das eigenständige [AnyDB-Container-Deployment-Repository](https://github.com/anydb-run/docker), um mit einem Klick ein Demo-Cluster oder eine lokale Entwicklungsumgebung mit integrierter Konsole zu starten:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimales Demo-Cluster (persistente Datenvolumen unter ./data/pd und ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# oder eine lokale One-Click-Entwicklungsumgebung mit passwortfreier pgAdmin-Konsole starten
cd dev && ./up.js
```

Für Netzwerke in China kann stattdessen die AtomGit-Adresse `https://atomgit.com/anydb/docker.git` verwendet werden; weitere Konfigurations- und Parameterdetails finden Sie unter [docker](https://atomgit.com/anydb/docker).

## Erstellen und Ausführen

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfigurationsdateien verwenden das [NestedText](https://nestedtext.org/)-Format (geparst von [serde_nt](https://crates.io/crates/serde_nt)):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: Name des Keyspace gemäß API v2.
- `auto_create_keyspace`: Gibt an, ob ein fehlender Keyspace automatisch über PD erstellt wird.
- `worker_core_cnt`: Anzahl der Arbeitskerne; zusätzlich wird automatisch ein Infrastrukturkern für CDC und GC zugewiesen.
- `plain_listen`: Adresse für die unverschlüsselte Serververbindung.
- `admin_listen`: Adresse für die Verwaltungsoberfläche und Überwachungsmetriken.
- `default_tenant_timeout`: Standard-Timeout-Vorlage für neu erstellte Mandanten in Millisekunden (`0` bedeutet keine Begrenzung).
- `tls_mode`: Sicherheitsmodus für die Übertragung; unterstützt `disabled`, `allow` und `require`.
- `tikv.pd_endpoint_li`: Kommagetrennte Liste der PD-Knotenadressen.

Ergebnisse zu Leistungsstress- und Vergleichstests finden sich unter [bench](https://atomgit.com/anydb/bench).

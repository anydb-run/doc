# AnyDB

AnyDB ist eine verteilte, Multi-Protokoll-Datenbank, die vollständig in Rust geschrieben ist. Auf Basis des [TiKV](https://github.com/tikv/tikv)-Schlüssel-Wert-Speichers und der sperrenfreien, kernspezifischen Scheduling-Logik liefert sie derzeit PostgreSQL (PG) und Valkey (Redis) als Hauptlinien und stabilisiert kontinuierlich die gemeinsame Infrastruktur für Organisation, Katalog, Transaktionen, Indizes und Garbage Collection. MariaDB (MySQL) und Oracle (IvorySQL) behalten ihre Implementierungen und Tests bei, sind jedoch standardmäßig deaktiviert und in die Roadmap verschoben.

Sie vereint mehrere Protokolle auf einer einzigen verteilten Speicher-, Multi-Tenancy- und Abrechnungsinfrastruktur, wodurch die Wartung separater Cluster für unterschiedliche Engines überflüssig wird. Zudem unterstützt sie eine nahtlose horizontale Skalierung bis in den Bereich von zig Millionen Einträgen und kann Millionen von inaktiven Verbindungen hosten.

Neben dem Betrieb als eigenständige Primärdatenbank kann AnyDB direkt als Replik einer bestehenden PostgreSQL- (PG) oder Valkey- (Redis)-Primärdatenbank angehängt werden, um Offsite-Backups, das Auslagern von Lesezugriffen für Analysen sowie inkrementelle Migrationen zu ermöglichen. Die gleichen Funktionen für MariaDB und Oracle bleiben in der Roadmap enthalten.

## Protokollunterstützung

PostgreSQL und Valkey sind standardmäßig auf dem Server aktiviert und können selektiv über Cargo-Feature-Flags deaktiviert werden. MariaDB und Oracle gehören nicht zum Standard-Featureset und erfordern eine explizite Aktivierung. Jedes Protokoll lauscht auf einem separaten Port und isoliert seinen eigenen Keyspace mithilfe eines konfigurierbaren Präfixes, sodass ein einzelner TiKV-Cluster mehrere AnyDB-Instanzen ohne gegenseitige Beeinträchtigung hosten kann.

| Protokoll | Standardport | Feature-Flag | Standardzustand | Kompatibilität und Replikationsumfang |
| --- | --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | Aktiviert | PostgreSQL-19-Protokoll sowie bidirektionale logische Replikation über `pgoutput` |
| Valkey (Redis) | `6379` | `valkey` | Aktiviert | Valkey-9.2-Protokoll (standardmäßig RESP2, mit RESP3-Upgrade über `HELLO 3`), Lua 5.1/Function (standardmäßig RESP2, mit RESP3-Aktivierung über `setresp(3)`) sowie `PSYNC2`/AOF-Replikation |
| MariaDB (MySQL) | `3306` | `mariadb` | Deaktiviert, Roadmap | MariaDB-11.8-Protokoll sowie bidirektionale Binlog-Replikation |
| Oracle (IvorySQL) | `1521` | `oracle` | Deaktiviert, Roadmap | Semantik basierend auf [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS-Protokoll sowie logische Änderungsströme |

End-to-End-Regressionstests, die die Kompatibilität des Kern-Workflows mit Open-Source-Anwendungen und Verwaltungstools abdecken, sind in [compat](https://atomgit.com/anydb/compat) verfügbar.

## Repliken und Offsite-Backups

Indem AnyDB den nativen Replikationsstrom jedes Protokolls aufnimmt, können Daten als Replik synchronisiert werden, ohne bestehende Primärdatenbanken oder Anwendungscode zu modifizieren:

- Dezentrale Disaster-Recovery-Sicherung: Änderungen einer übergeordneten Primärdatenbank über Rechenzentren hinweg abonnieren und zentral in demselben TiKV-Cluster persistieren.
- Entlastung durch schreibgeschützte Abfragen und Berichterstellung: Schreibgeschützte Geschäftsabfragen, statistische Exporte und Sicherungsabrufe verarbeiten, um die Belastung der Quell-Primärdatenbank zu reduzieren.
- Verhinderung bidirektionaler Schleifen und phasenweiser Cutover: Transaktionsursprungs-Identifikatoren zur Vermeidung von Replikationsschleifen verwenden, mit Unterstützung für Dual-Write-Vergleiche und Cutover-Übungen während der Migration.

## Multi-Tenancy und Governance

- Isolierung von Organisation und Datenbank: Unterstützt `u64`-Organisations- und `u64`-Datenbank-Identifikatoren. Eine inaktive Organisation verbraucht nur etwa 1 KB Metadaten und erhält keine dedizierten Threads oder leeren Regionen zugewiesen.
- Verbindungsplanung und Dehydrierung: Implementiert Core-Pinning und sperrfreie Netzwerk-Event-Loops mit [hio](https://crates.io/crates/hio). Der Zustand inaktiver Verbindungen kann dehydriert und geparkt werden, um den Mindestspeicherbedarf unter Kontrolle zu halten.
- Vierstufige Timeout-Steuerung: Der kleinste von null verschiedene Wert über die Ebenen Organisation, Datenbank, Benutzer und Sitzung wird als Timeout-Limit verwendet und stellt einheitliche Beschränkungen für langsame Abfragen und lang laufende Transaktionen sicher.
- Nutzungsüberwachung und Kostenzuweisung: Bietet Echtzeit-Statistiken zu Lese- und Schreibvorgängen, Rechen- und Speichernutzung nach Organisation, Datenbank und Benutzer, wodurch die Erstellung eines Multi-Org-Abrechnungssystems erleichtert wird.

## Massivskalierbare Container und chinesische Wortsegmentierung

- Speicher für Hunderte Millionen von Containern: Hash-, Set-, ZSet-, List-, Stream- und Bitmap-Container in Valkey (Redis) werden in versionierte Teilschlüssel aufgeteilt und in TiKV gespeichert. Große Container werden durch Versionswechsel in Kombination mit asynchroner Hintergrundbereinigung gelöscht, während Weckvorgänge für blockierende Warteschlangen durch Änderungsströme und Kern-übergreifende Benachrichtigungen ausgelöst werden.
- Chinesische Wortsegmentierung und Volltextsuche: Sowohl die SQL-Volltextsuche als auch Valkey Search verwenden [mcut](https://crates.io/crates/mcut) für die chinesische Wortsegmentierung und [lexf](https://crates.io/crates/lexf) zur Normalisierung von Wortformen, um invertierte Indizes zu erstellen.

## Roadmap: MariaDB und Oracle

Der für Benutzer sichtbare Lieferumfang dieser Phase umfasst PostgreSQL, Valkey und die gemeinsame Basis. Die MariaDB- und Oracle-Protokoll-, Dialekt-, Systemansichts-, Replikations- und Kompatibilitätssuiten verbleiben im Repository und im Regressions-Gate, sind jedoch nicht Teil der Standardverteilung:

- Die Standard-Cargo-Features von `app/srv` und `app/embed` enthalten nur `pg`, `valkey`, `builtin_all` und `pg_abi`; zum Erstellen von MariaDB oder Oracle ist ein explizites `mariadb`- oder `oracle`-Feature erforderlich.
- Container- und lokale Entwicklungskonfigurationen setzen `mariadb.enabled` und `oracle.enabled` standardmäßig auf `false`; dedizierte Integrationskonfigurationen können sie wieder aktivieren.
- Ihre Aufgabenkarten befinden sich unter `issue/next/`, gruppiert nach Kompatibilitätssuite, Administration, Replikation, Ökosystemanwendungen und Leistung. Die aktuelle Hauptlinie weist dafür keine parallelen Bearbeitungsschienen zu.
- `./test.sh` und `./sh/clippy.sh` verwenden weiterhin `--all-features`, sodass bestehende Tests für beide Engines als Regressions-Gate und nicht als aktuelles Akzeptanzziel dienen.

Ihre erneute Aktivierung erfordert das Abarbeiten des P0/P1-Backlogs von PostgreSQL, Valkey und der gemeinsamen Basis, die Bereitstellung von mindestens einem reproduzierbaren Akzeptanzpfad für eine reale Anwendung sowie die Bestätigung, dass sie nicht erneut gemeinsame Executor- oder Protokollpfade übernehmen.

## Modulstruktur

| Verzeichnis | Zuständigkeiten |
| --- | --- |
| `core/` | Protokollunabhängige Typen, arithmetische Kodierung, Tupel-Serialisierung und vektorisierte Auswertung von Ausdrücken |
| `codec/` | Binäre Kodierung und Codegenerierungstools |
| `kv/` | TiKV-gRPC-Transportschicht, Flusssteuerung, Keyspace-Handles und Transaktionskoordination |
| `engine/` | Katalogmetadaten, AutoID, Indizes, transaktionaler Speicher, Online-DDL, Partitionierung und Volltextsuche |
| `pg/` | PostgreSQL-Wire-Protokoll, Netzwerkeingang, SPI, logische Replikation und Server |
| `sql/` | SQL-Parsing, Optimierer, Generierung von Ausführungsplänen, Systemansichten, prozedurale Sprachen und Trigger |
| `plugin/` | Integrierte Erweiterungsplugins und Kompatibilitätsadapter für die PG-C-ABI |
| `app/` | Eingebettete Laufzeitumgebung, Service-Daemon und Kommandozeilen-Tools |
| `tests/` | Kernkompatibilitätsevaluierungen und End-to-End-Validierungstestfälle |

## Schnelleinstieg mit Containern

Klonen Sie das eigenständige [AnyDB-Container-Bereitstellungs-Repository](https://github.com/anydb-run/docker), um mit einem Klick einen Demo-Cluster oder eine lokale Entwicklungsumgebung mit integrierter Konsole zu starten:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimaler Core-Cluster (Datenpersistenz gemappt auf ./data/pd und ./data/tikv)
./up.js

# Oder starten Sie die One-Click-Entwicklungsumgebung lokal mit passwortlosem pgAdmin 4 und phpMyAdmin-Konsole
./dev.js
```

Für Netzwerke auf dem chinesischen Festland können Sie stattdessen die AtomGit-URL `https://atomgit.com/anydb/docker.git` verwenden; siehe [docker](https://atomgit.com/anydb/docker) für weitere Informationen zu Konfigurationsoptionen und Parametern.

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

Konfigurationsdateien verwenden das [NestedText](https://nestedtext.org/)-Format und werden von [serde_nt](https://crates.io/crates/serde_nt) geparst:

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: Name des Keyspace für die API v2.
- `auto_create_keyspace`: Gibt an, ob der Keyspace bei Fehlen automatisch durch PD erstellt werden soll.
- `worker_core_cnt`: Anzahl der Worker-Kerne. Ein zusätzlicher Infrastruktur-Kern wird automatisch für CDC und GC zugewiesen.
- `plain_listen`: Höradresse für Klartext-Dienste.
- `admin_listen`: Höradresse für die Administrationsoberfläche und Überwachungsmetriken.
- `default_org_timeout`: Standard-Timeout-Vorlage für neu erstellte Organisationen in Millisekunden (`0` bedeutet keine Begrenzung).
- `tls_mode`: Modus für die Transportsicherheit; unterstützt `disabled`, `allow` und `require`.
- `tikv.pd_endpoint_li`: Komma-getrennte Liste der PD-Knotenadressen.

Siehe [bench](https://atomgit.com/anydb/bench) für Leistungsstresstests und Vergleichsergebnisse.

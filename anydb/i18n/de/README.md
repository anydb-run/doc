<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="AnyDB verteilte Datenbank jetzt ausprobieren" />
    </picture>
  </a>
</p>

# AnyDB

In der KI-Ära wechseln die Hauptnutzer von Datenbanken vom Menschen zum Agenten.

Ein Dialog, eine Aufgabe, eine App-Generierung – Datenbanken werden jederzeit erstellt und wachsen kontinuierlich.

Dieses neue Paradigma unendlicher Datenbanken durchbricht die traditionelle Datenbankarchitektur:

- Überforderung durch Massen an Mikrodatenbanken:

  Traditionelle Datenbanken vergeben pro Instanz Prozesse, Shared Memory und Verbindungspools – selbst im Leerlauf binden sie erheblichen Speicher.

  Angesichts einer unendlichen Zahl von Mikrodatenbanken, die jederzeit angelegt werden und über lange Zeiträume inaktiv bleiben, ist die Hardware überfordert und machtlos.

- Hohe Betriebskomplexität:

  Mit sinkenden Entwicklungskosten wird „eine Website mit einem Satz erstellen" zur Normalität.

  Umgebungen für Agenten einrichten und Schlüssel konfigurieren werden zur neuen Betriebskostenstelle.

  Datenbanken, Object Storage, Domains, Zertifikate, E-Mail und Cron-Jobs – und so weiter.

  Zahlreiche eigenständige Services, hohe Wartungskosten.

- Beginzte Skalierbarkeit:

  Lösungen wie [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) basieren auf SQLite und Object Storage: zwar leichtgewichtig im Start, doch die Kapazitätsgrenze pro Datenbank liegt bei nur 10 GB, und Schreibvorgänge sind auf eine serielle Single-Point-Verarbeitung beschränkt.

  Sobald die Traffic- und Datenaufkommen einer spontan erstellten App explodieren, stößt man schnell an die architektonischen Grenzen für Kapazität und Durchsatz.

Eine neue Ära braucht eine neue Architektur.

AnyDB wurde genau dafür entwickelt – von Grund auf in Rust geschrieben – und bildet das vollumfängliche Fundament für unbegrenzt viele Datenbanken in der Ära der Künstlichen Intelligenz.

AnyDB = Object Storage + Datenbank + Serverless-Funktions-Runzeit + Cron-Jobs + Mailserver + automatische Zertifikatsanforderung + Domain-Resolution + …

## Vorteile der Architektur

### Unterstützung unbegrenzter Datenbanken und Tabellen

Jede traditionelle Datenbank benötigt für jede neue Datenbank oder Tabelle neue Verzeichnisse und mehrere physische Dateien im Dateisystem, eine Kopie der Systemkataloge sowie mehrere MB an Festplattenspeicher, beträchtlichen Arbeitsspeicher und Dateideskriptoren – bei Zehntausenden von Einträgen wird der Knoten überlastet.

In AnyDB ist jede Organisation, Datenbank und Tabelle lediglich ein leichtgewichtiger nummerierter Präfix im einheitlichen Schlüsselraum – es werden keine physischen Dateien erstellt und keine separaten Prozesse oder festen Speicherpools zugewiesen.

Eine leere Organisation oder Datenbank fügt dem Datenträger nur etwa 1 KB Metadaten hinzu; eine leere Tabelle nur einige hundert Bytes.

Daten und Metadaten werden bedarfsgeladen und bei Inaktivität automatisch freigegeben: Selbst wenn Millionen von von Agenten erstellten, langzeit-inaktiven Datenbanken und Tabellen im Cluster vorliegen, ist der Speicheraufwand ohne Anfragen nahezu null – bei Anfragen erfolgt eine sofortige Antwort.

### Eine einzige Grundlage deckt den gesamten Stack ab und senkt den Betriebsaufwand

Ein einziges Image bündelt alle Funktionen eines kompletten Website-Backends und kann bedarfsgesteuert aktiviert werden:

- Verteilte relationale Datenbank (PostgreSQL-kompatibel, mit eingebauter Vektor- und Volltextsuche)
- S3-kompatibler Objektspeicher
- Serverless-Function-Runtime
- Verteilte geplante Aufgaben
- Mailserver
- Automatisches Zertifikatsmanagement
- Autoritative Domain-Namensauflösung

Schlüssel müssen nicht mehr zwischen mehr als einem Dutzend externer Cloud-Dienste hin- und herkonfiguriert werden. Für eine einzelne Organisation lassen sich Berechtigungen, Kontingente und die sofortige Rücknahme zentral verwalten.

Die Integration der Serverless-Function-Runtime, des Datenbank-Engines und des Objektspeichers in denselben Prozess eliminiert die Kommunikationslast zwischen Diensten direkt und bringt erhebliche Leistungsgewinne:

- Wegfall mehrstufiger Netz- und Gateway-Overheads:

  In klassischen Cloud-Architekturen muss eine Funktion zur Datenbankabfrage über das Netzwerk, einen TLS-Handshake und einen Connection-Pool-Proxy (innerhalb eines Rechenzentrums typischerweise 1–5 ms, über Zonen oder ein HTTP-Gateway oft 10–30 ms). Lese- und Schreibzugriffe auf den Cloud-Objektspeicher erfordern zusätzlich HTTPS, signierte Authentifizierung und Gateway-Weiterleitung (einzelne Operation 10–50 ms, Longtail häufig 50–150 ms).

  Ein einzelnes Geschäftsrequest, das nur ein paar Datenbankabfragen und ein- zwei Datei-Lese-/Schreibvorgänge enthält, verbraucht allein durch die Netzwerk-Hin- und Rückwege zwischen Diensten bereits Dutzende bis Hunderte von Millisekunden.

- Direkte In-Process-Verbindung, spürbare End-to-End-Beschleunigung:

  AnyDB integriert die eingebettete `workerd`-Function-Runtime, den Datenbank-Engine und den Objektspeicher in denselben Prozess und teilt denselben `hio`-Eventloop. Der Zugriff von Funktionen auf die lokale Datenbank, den Objektspeicher und Ereignis-Trigger erfolgt über In-Process-Kanäle – ohne HTTP, ohne zusätzliche Verschlüsselungs-Handshakes, ohne externes Gateway.

  Einzelne Datenbankabfragen und Objekt-Lese-/Schreibzugriffe innerhalb desselben Knotens sinken auf 0,1–0,5 ms (Knotenzugriffe über das interne Netzwerk per QUIC-Verbindung liegen ebenfalls nur bei 0,5–2 ms).

  Im Vergleich zu klassischen Multi-Service-Architekturen lässt sich die Latenz einzelner Speicher- und Datenbank-Operationen um das 10- bis 50-Fache senken. Für typische Schnittstellen und Agenten-Aufgaben mit aufeinanderfolgenden Datenbankabfragen, Datei-Lese-/Schreibzugriffen und Callbacks verbessert sich die End-to-End-Antwortzeit üblicherweise um den 5- bis 20-Fachen Faktor, und der Longtail bei hoher Konfuzenz wird deutlich eingegrenzt.

### Deutlich reduzierte Speicherkosten

- Objektspeicher: Erasure-Coding kombiniert mit schichtweiser transparenter Kompression

  Im Vergleich zu klassischen Dreifach-Replikaten (3× Festplattenspeicher) benötigt Erasure-Coding lediglich den 1,5-fachen Speicher (kleine Cluster: `2+1`, `4+2`) oder sogar nur den 1,25-fachen (große Cluster: `8+2`, `16+4`). Allein durch den Redundanzmechanismus lassen sich 50–58 % und mehr Speicherplatz einsparen.

  In Kombination mit der rein in Rust implementierten `mzstd`- und LZ4-schichtweisen transparenten Kompression sparen Log-, JSON- und Textobjekte typischerweise weitere 50–75 % (bereits komprimiertes Audio, Video und Bilder werden automatisch übersprungen, um Rechenleistung nicht zu verschwenden).

- Relationale Datenbank: Deutliche Kostensenkung gegenüber klassischen PostgreSQL-Dreifachreplikaten

  Klassische hochverfügbare PostgreSQL-Installationen setzen üblicherweise auf ein Active-Passive-Setup mit drei Replikaten (1 Primary, 2 Standbys) – Tabellendaten, Indizes und Logs werden jeweils dreifach gespeichert.

  Zugleich komprimiert PostgreSQL standardmäßig nur große Felder über 2 KB als Einzelwerte (TOAST, mit `pglz` oder `lz4`); die zahlreichen kleinen Zeilen, Kurztexte und Indexseiten in typischen Business-Tabellen bleiben weitgehend unkomprimiert.

  AnyDB komprimiert Tabellen und Indizes auf Block-Ebene schichtweise (Heißebene: LZ4, Warm-/Kaltebene: `mzstd` mit höherer Kompressionsrate und Shared-Dict-Support) und schreibt das Ergebnis per Erasure-Coding (1,5× oder 1,25×) auf den Datenträger – im Hintergrund ist nur eine einzige Merge-Operation nötig.

  Kombiniert aus Kompressionsrate und Erasure-Coding: Selbst bei überwiegend großen Textobjekten (wo PostgreSQL bereits TOAST-Kompression aktiviert) liegt der gesamte Festplattenspeicher typischerweise nur beim ein- bis Fünftel des klassischen Dreifachreplikats; bei typischen kleinen Zeilen mit zahlreichen Indizes kann er sogar auf ein- bis Zehntel sinken.

### Die Obergrenze einer einzelnen Datenbank überwinden und horizontal nahtlos skalieren

- Leichtgewichtiger Einstieg, keine Datenbankmigration bei stark wachsendem Datenvolumen:

  AnyDB basiert in seiner Unterarchitektur von Natur aus auf verteiltem Sharding-Speicher.

  Klein angelegte Mikrodatenbanken skalieren bei plötzlich stark ansteigendem Datenverkehr automatisch über Shards und Knoten hinweg – ohne Stillstand für Aufteilungen oder Migrationen zwischen Engines.

- Stateless-Schicht:

  Alle persistenten Daten ruhen in der Objektspeicher-Schicht; lokale Caches auf den Compute-Knoten sind stets verwerfbar.

  Compute-Knoten können bedarfsgesteuert skaliert werden; selbst bei einem unerwarteten Ausfall muss keine lokale Festplatte gerettet werden – nach Ablauf der Leasingzeit (Standard: 15 s, konfigurierbar) übernehmen andere Knoten automatisch, und committede Transaktionen bleiben garantiert erhalten.

- Hot-Scaling-Unterstützung:

  Storage-Knoten und Storage-Pools sind vollständig ohne Ausfallzeit erweiterbar – kein Stillstand für Datenmigration oder Neuaufbau benötigter Daten.

  Beispielsweise kann man initial drei Maschinen für einen `2+1`-Storage-Pool einsetzen; wenn das Datenvolumen wächst und neue Maschinen beschafft werden, lässt sich ein neuer Pool mit dem sparsameren `8+2`-Verhältnis direkt anhängen – durch Erhöhung des Gewichts des neuen Pools fließen neue Daten automatisch dorthin.

  Zum Herunterfahren alter Maschinen wird das Gewicht des alten Pools auf 0 gesetzt; im Hintergrund migriert das System die vorhandenen Daten mit Drosselung in den neuen Pool und gibt laufenden Lese-/Schreiboperationen Vorrang – nach der vollständigen Migration kann der alte Pool sicher stillgelegt werden.

- Entkopplung von Hintergrund-Merge-Vorgängen und Online-Abfragen:

  Festplattenintensive Merges und Garbage Collection können auf separate, kostengünstige Maschinen ausgelagert werden und asynchron laufen – so werden Rechenleistung und Festplattenbandbreite der Online-Abfragen nicht belastet, und die Latenz bleibt auch bei hoher Konfuzenz stabil.

### Eigenentwickelte Low-Level-Runtime und Verbindungspausen

- Eigenentwickelte asynchrone Runtime und Netzwerk-Bibliothek:

  Die Basis bildet das eigenentwickelte [hio](https://atomgit.com/anydb/hio), das asynchrone Scheduling, Datei-I/O sowie die Netzstrecken TCP, UDP, TLS, HTTP und QUIC vollständig abdeckt. Auf Linux wird standardmäßig `io_uring` aktiviert, mit automatischer `epoll`-Kompatibilität.

  Mit einer Single-Thread-per-Core-Architektur sind Worker-Threads eins-zu-eins an CPU-Kerne gebunden; jeder Kern verfügt über einen eigenen Eventloop und einen eigenen Speicherpuffer – so werden Lock-Kontentionen zwischen Kernen und Kontextwechseln auf dem Hot-Path eliminiert.

  In einem Vergleich von 103 Benchmark-Szenarien auf 11 echten Geräten verschiedener Plattformen war sie im Durchschnitt ×1,4 schneller als gängige asynchrone Rust-Laufzeitumgebungen.

- Zahlreiche inaktive Verbindungen beanspruchen nahezu keinen Speicher:

  In der Praxis auf Linux belegen 20.000 inaktive TCP-Verbindungen lediglich 311,2 KiB Heap-Speicher – das entspricht 15 Byte pro Verbindung.

  Sobald eine Verbindung inaktiv wird, gibt das System ihre Lese-/Schreibpuffer und den Ausführungskontext frei – es verbleitet lediglich eine minimale Markierung am Listener-Port, die keinen weiteren Speicher beansprucht.

  Bei länger inaktiven Verbindungen werden die Session-Zustände zusätzlich gebündelt und kompakt abgelegt; freiwerdender physischer Speicher wird regelmäßig defragmentiert und an das Betriebssystem zurückgegeben.

  Sobald der Client eine neue Anfrage sendet, wird die Verbindung sofort wiederhergestellt – für die Anwendung vollständig transparent.

## Schnellstart

Starten Sie per Docker-Befehl eine Einzelknoten-Instanz mit persistentem Volume (das Passwort durch Ihr eigenes ersetzen):

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Weitere Informationen zu lokaler Entwicklung, Health-Checks und Compose-Orchestrierung finden Sie unter [Entwicklungsumgebung](./deploy/dev.md); die Installation der Bare-Metal-Binaries und der Aufbau hochverfügbarer Cluster sind unter [Produktivcluster](./deploy/cluster.md) beschrieben.

`ANYDB_POSTGRESQL_PASSWORD` dient ausschließlich zum Setzen des Standard-PostgreSQL-Passworts; zum gleichzeitigen Initialisieren der S3-Objektstorage-Zugangsschlüssel siehe [Initialisierung und Verwaltung von Zugangsdaten](./deploy/init.md).

## Dokumentennavigation

- [Architekturübersicht](./arch/overview.md): Vollständige Schichtaufteilung, Multi-Tenant-Verwaltung und Mechanismen zur prozessinternen Integration der einzelnen Ebenen.
- [Objektstorage-Ebene](./arch/storage.md): S3-Protokoll-kompatibel, Erasure Coding, mehrstufige Komprimierung, dynamische Skalierung, Konsens-Routing und direktes Schreiben auf Rohlaufwerke.
- [Relationale Datenbank-Ebene](./arch/db.md): PostgreSQL-kompatibel, objektbezogene Key-Value-Engine, zweistufige Caches, zustandslose Berechnung und verteilte Transaktionen.
- [Funktions-Runtime und erweiterte Dienste](./arch/runtime.md): Eingebettete `workerd`-Funktions-Runtime, verteilte geplante Aufgaben, E-Mail, Zertifikate und Namensauflösung.
- [Entwicklungsumgebung](./deploy/dev.md): Docker-Einzelknoten-Schnellstart, Persistenzvalidierung, Multi-Organisation-Verwaltung und Compose-Orchestrierung.
- [Produktionscluster](./deploy/cluster.md): Linux-Binary-Paket mit systemd-Installation, dreiknotige Hochverfügbarkeit und Cluster mit getrennter Speicherung und Berechnung.
- [Initialisierung und Verwaltung von Zugangsdaten](./deploy/init.md): Standalone-Passwort, Initialisierung aller Engines (PostgreSQL und S3-Schlüssel) sowie Wiederherstellung des Root-Administrators.
- [Aufteilung der Steuerungsebene und Token](./deploy/control.md): Aufteilung von Datenbank- und HTTP-Schnittstellen sowie einheitliches Token-Modell.
- [PostgreSQL-Bereitstellung und Berechtigungen](./pg/provision.md): Verwaltung mehrerer Organisationen und Datenbanken, Rollenauftragung und integrierte Erweiterungen.
- [Objektstorage-Bereitstellung und -Inbetriebnahme](./storage/provision.md): Speicherpools, Zugangsschlüssel, Client-Anbindung und Online-Skalierung.
- [Funktions-Runtime-Bereitstellung und -Inbetriebnahme](./fn/provision.md): Funktionsveröffentlichung, Trigger-Aufrufe und In-Process-Bindung.
- [Konfigurationsdatei-Referenz](./deploy/config.md): Vollständige Dokumentation von `node.nt` sowie der optionalen Rollen-`.nt`-Dateien und Umgebungsvariablen.
- [Namensauflösung](./dns/provision.md): Authoritative Zonen und Einträge, dynamisch generierte E-Mail-Record-Einträge.
- [Zertifikats-Automatisierung](./cert/provision.md): Automatisches Ausstellen und Verlängern per ACME, Hot-Loading und Verteilung an mehrere Endpunkte.
- [E-Mail-Dienst](./mail/provision.md): Einrichten von E-Mail-Domains, DKIM, Weiterleitungsregeln und Absenderkonten.

## Build aus Quellcode

Um die Binärdateigröße nach Rolle zu reduzieren oder an der Kernelentwicklung mitzuwirken, können Sie das Open-Source-Repository `anydb` direkt klonen und bauen (Rust-Toolchain und [Bun](https://bun.sh) müssen vorab installiert sein):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Isoliertes workerd in der festgelegten Version abrufen (zur Auflösung der Workspace-Abhängigkeiten)
./sync.js

# Serverkomponente (anydbd) und Befehlszeilenwerkzeug (anydb) compilieren
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Die Standardcompilation enthält bereits PostgreSQL, S3, Objektspeicher, verteilten Key-Value, Konsens, geplante Aufgaben, Domänennamensauflösung und E-Mail – Bazel muss nicht installiert werden. Um die serverlose Funktions-Runtime (`workerd`) mit zu kompilieren, einfach Bazel installieren und das Feature `worker_workerd` aktivieren.

Beispiel für rollenspezifische separate Builds:

```sh
# Nur die Storage-Basis kompilieren (Objekte, Key-Value, Konsens und Compaction)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Nur PostgreSQL- und S3-Gateway kompilieren
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Zur Teilnahme an der Entwicklung und zum Ausführen der Testsuite: `./init.sh` ausführen, um die gemeinsamen Entwicklungsskripte zu installieren, danach `./test.sh` starten. Vor dem Build lässt sich `./sync.js --dry-run` zur Vorprüfung des Workspace-Verzeichnisses verwenden. Weitere Informationen zu Workspace-Validierung, modulbasierten Tests und Offline-Builds: [Monorepo-Build und Tests](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Verwandte Repositories und weiterführende Lektüre

- [Offizielles Docker-Hub-Image](https://hub.docker.com/r/anydb/anydb): Vorgebaute Images für die Linux-Architekturen AMD64 und ARM64.
- [Container-Orchestrierung und Ein-Klick-Entwicklungsumgebung](https://github.com/anydb-run/docker): Orchestrierung für Einzelrechner- und Zweirepository-Entwicklung, Vergleichsumgebung mit nativem PostgreSQL sowie Webkonsole.
- [Kompatibilitätstest-Suite](https://atomgit.com/anydb/compat): End-to-End-Kompatibilitätsprüfung für reale Treiber und Open-Source-Anwendungen.
- [Arbeitsbereich für Leistungstests](https://atomgit.com/anydb/bench): Benchmark-Tests mit YCSB, TPC-H und gemischten Workloads für Objektspeicher.

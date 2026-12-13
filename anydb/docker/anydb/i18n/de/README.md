# Containerisierte Bereitstellung und Image-Veröffentlichung von AnyDB

Stellt Multi-Arch-Container-Images für AnyDB, ein lokales Demo-Orchestrierungs-Cluster sowie ein öffentliches Release-Tool bereit.

Das Image basiert auf einer minimalen dynamischen Runtime-Umhüllung, die kompaktes Volumen mit externer Erweiterbarkeit verbindet – direkt nutzbar zur Anbindung an TiKV-Cluster für PostgreSQL-, MariaDB- und Valkey-Protokollservices.

## Verzeichnisbeschreibung

- `.dockerignore`: Whitelist für den Build-Context, durch die ausschließlich Kompilierungs-Artefakte und das Standard-Konfigurationsverzeichnis gelassen werden
- `.env`: Umgebungsvariablen für die Standard-Image-Tags und die auf den Host gemappten Ports der Demo-Orchestrierung
- `Dockerfile`: Leichtgewichts-Image-Definition für die Paketierung plattformübergreifender Artefakte
- `Dockerfile.source`: Unabhängige Multi-Stage-Quellcode-Build-Definition für Umgebungen ohne Cross-Compiler
- `dist.js`: Auf Bun basierendes Skript für plattformübergreifende Kompilierung und Push an öffentliche Repositories
- `docker-compose.yml`: Orchestrierungsdatei für ein Einzelknoten-Demo-Cluster mit expliziten Mounts persistenter Datenverzeichnisse
- `conf/anydb.nt`: Konfigurationsvorlage des Hauptdienstes im Container, standardmäßig an PD-Knoten im selben Netzwerk angeschlossen
- `conf/pd.toml`: PD-Dienstkonfiguration mit einzelner Replik
- `conf/tikv.toml`: TiKV-Speicherkonfiguration mit aktivierter zweiter Schnittstellengeneration und TTL

## Image-Auswahl und Build-Strategie

- Die Laufzeitbasis verwendet die Nicht-Privileg-Variante von [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), behält nur minimale dynamische Laufzeitbibliotheken und Zertifikate, entfernt Shell und Paketmanager und reduziert so das Volumen, während die Fähigkeit zum dynamischen Laden externer PostgreSQL-Erweiterungen erhalten bleibt
- Zur Kompilierzeit werden vollständige Link-Time-Optimierung, eine einzelne Compilation Unit, die Direct-Aborts-Exception-Strategie und Symbol-Trimming aktiviert; nach der Cross-Kompilierung des Dual-Arch-Executables auf dem Host wird es direkt in das Basis-Image eingebunden
- Die Prozessor-Instruction-Baseline erfordert auf Desktop- und Server-Plattformen die Unterstützung der AVX2- und AES-Befehlssätze; auf Embedded- und High-Density-Server-Plattformen die Unterstützung erweiterter Krypto- und Vektor-Befehlssätze

## Demo-Cluster starten

Die folgende Orchestrierung startet gleichzeitig den Metadaten-Scheduling-Knoten, den verteilten Key-Value-Speicher-Knoten und den Hauptdienst und bindet die persistenter Datenverzeichnisse direkt in das Host-Arbeitsverzeichnis ein, um Festplattenschreibvorgänge zu beobachten und den Zustand nach einem Container-Neuaufbau zu erhalten.

1. Host-Verzeichnisse für persistente Mounts erstellen und den Cluster im Hintergrund starten:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Die Mapping-Beziehung zwischen Host- und Container-Volumes ist wie folgt:

- `./data/pd` wird auf `/pd-data` am Scheduling-Knoten gemappt, zum dauerhaften Speichern der Cluster-Topologie und des Timestamp-Allokationszustands
- `./data/tikv` wird auf `/tikv-data` am Speicher-Knoten gemappt, zum dauerhaften Speichern der zugrunde liegenden Key-Value- und Logdaten

3. Cluster-Gesundheitsstatus und eingebettete Probes prüfen:

```bash
# Zustand der Container-Ausführung und Health-Checks anzeigen
docker compose ps

# Eingebautes Diagnose-Tool ausführen, um Konnektivität von Metadaten-Knoten, Storage-Engine und Protokoll-Listener zu verifizieren
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Admin-Health- und Liveness-Probes aufrufen
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Lesen und Schreiben über die Protokoll-Listener-Ports testen:

```bash
# PostgreSQL-Protokoll-Port verbinden
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# MariaDB-Protokoll-Port verbinden
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Valkey-Protokoll-Port verbinden
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Persistente Verzeichnisse anzeigen, Daten stoppen und zurücksetzen:

```bash
# Persistente Daten-Dateien im Host-Mount-Verzeichnis überprüfen
ls -lh data/tikv data/pd

# Nur Container stoppen und ausbinden, Host-Daten auf der Festplatte für die nächste Wiederherstellung erhalten
docker compose down

# Lokale Datenverzeichnisse aufräumen, wenn das Cluster vollständig neu initialisiert werden muss
rm -rf data/pd data/tikv
```

Falls der Host einen eigenbenannten Daemon-Context verwendet, den `--context`-Parameter hinzufügen oder die entsprechende Umgebungsvariable exportieren, bevor die Orchestrierungsbefehle ausgeführt werden.

## Kompilieren und öffentlich veröffentlichen

### Umgebungsanforderungen

- Das für das Release-Skript erforderliche Bun-Runtime
- Toolchain-Konfiguration mit dem Nightly-Rust-Compiler und der Standard-Library-Source-Componente in einer bestimmten Version
- Zig und der Wrapper-Builder für plattformübergreifende Cross-Kompilierung
- Eine Container-Engine-Umgebung, in der die Authentifizierung am öffentlichen Ziel-Image-Repository bereits abgeschlossen wurde

### One-Click-Release-Workflow

Im Container-Verzeichnis können nach Bedarf Preview, offizieller Public-Push oder lokale Single-Arch-Validierung ausgeführt werden:

```bash
cd anydb/docker/anydb

# Erkennenen Context, Repository-Namen, Versionsnummer und die auszuführende Befehlssequenz anzeigen
./dist.js --dry-run

# Dual-Arch-Artefakte per Cross-Kompilierung erstellen, Mixed-Manifest-Image erzeugen und an das öffentliche Repository pushen
./dist.js

# Nur das Image für die aktuelle Architektur lokal zur Validierung bauen, ohne Public-Push
./dist.js --no-push --platforms linux/arm64
```

Übliche Skript-Optionen:

- `--image`: Überschreibt den Namen des Ziel-Image-Repositories; wenn nicht angegeben, wird die Umgebungsvariable oder das Standard-Repository des angemeldeten Kontos gelesen
- `--tag`: Fügt einen Release-Image-Tag hinzu; standardmäßig werden Versions-Tag, Versions-Commit-Summary-Tag und das Default-Latest-Tag gleichzeitig veröffentlicht
- `--platforms`: Überschreibt die Liste der Ziel-Build-Plattformen; standardmäßig umfasst gängige Desktop- und Cloud-Server-Prozessorarchitekturen
- `--glibc`: Überschreibt den Suffix für die minimale kompatible glibc-Version
- `--context`: Gibt den Namen des Container-Engine-Contexts explizit an; wenn nicht angegeben, werden aktive Knoten automatisch nacheinander erkannt
- `--builder`: Überschreibt den Namen der Multi-Arch-Builder-Instanz
- `--skip-build`: Überspringt den Compiler-Build-Schritt und wickelt bereits vorhandene Release-Artefakte im lokalen Zielverzeichnis neu ein
- `--no-push`: Deaktiviert den Public-Push; bei Single-Platform-Builds wird direkt in die lokale Image-Bibliothek geladen
- `--dry-run`: Gibt nur die Parse-Ergebnisse und den Befehlsplan aus, ohne eine echte Kompilierung oder Image-Push auszulösen

### Unabhängiger Multi-Stage-Quellcode-Build

In CI-Umgebungen ohne vorinstallierten Cross-Compiler kann das Standard-Multi-Stage-Deskriptor im Root-Verzeichnis des Code-Arbeitsbereichs ausgeführt werden, um Packaging und Push abzuschließen:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```

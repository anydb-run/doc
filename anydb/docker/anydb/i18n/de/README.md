# Erstellung und öffentliche Veröffentlichung von AnyDB-Container-Images

Stellt architekturübergreifende Container-Image-Definitionen, Konfigurationen für Basisdienste sowie Automatisierungstools zur Kompilierung und Bereitstellung für AnyDB bereit.

Das Image basiert auf einem minimalen dynamischen Laufzeit-Grundgerüst, wodurch der Umfang reduziert wird, während die Fähigkeit zum dynamischen Laden externer Erweiterungsmodule erhalten bleibt. Es kann sofort an verteilte Schlüssel-Wert-Speichercluster angeschlossen werden und stellt kompatible Protokoll-Dienste bereit.

## Verzeichnisbeschreibung

- `.dockerignore`: Whitelist für den Build-Kontext; zugelassen werden ausschließlich die Cross-Compilation-Ergebnisse und das Standardkonfigurationsverzeichnis
- `Dockerfile`: Leichtgewichts-Image-Definition für die Paketierung plattformübergreifender Artefakte
- `Dockerfile.source`: Unabhängige Multi-Stage-Quellcode-Build-Definition für Umgebungen ohne Cross-Compiler
- `dist.js`: Skript auf Basis von Bun für architekturübergreifende Kompilierung, Bereitstellung im öffentlichen Repository und Synchronisierung der Übersichtsseite
- `conf/anydb.nt`: Standardvorlage für die Serverkonfiguration, die in das Image eingepackt wird

## Schneller Start eines Container-Clusters

Die Umgebungen für den täglichen Testbetrieb, die Demo-Orchestrierung sowie die lokale Ein-Klick-Entwicklungsumgebung mit Management-Konsole wurden in ein eigenständiges Sub-Repository ausgelagert. Klonen Sie dieses Bereitstellungs-Repository, um den Start durchzuführen:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Leichten Demo-Cluster starten (automatisches Einbinden von ./data/pd und ./data/tikv)
mkdir -p data/pd data/tikv
docker compose up -d

# Oder das vollständige lokale Umfeld mit integrierter Konsole über das Ein-Klick-Entwicklungs- und Debugging-Skript starten
cd dev && ./up.js
```

Falls auf GitHub nicht zugegriffen werden kann, kann stattdessen die AtomGit-Adresse zum Klonen verwendet werden: `https://atomgit.com/anydb/docker.git`. Weitere Erläuterungen zu Verzeichnissen und Optionen finden Sie im [Container-Bereitstellungs-Repository](https://github.com/anydb-run/docker).

## Image-Auswahl und Build-Strategie

- Als Laufzeit-Grundlage wird die nicht-privilegierte Variante von [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) verwendet. Darin sind lediglich die kleinstmöglichen dynamischen Laufzeitbibliotheken und Zertifikate enthalten; Befehlsinterpreter und Paketmanager wurden entfernt, während die Fähigkeit zum dynamischen Laden externer Erweiterungen beibehalten wird
- Zur Kompilierzeit werden vollständige Link-Time-Optimierung, eine einzelne Compilation Unit, die Direct-Aborts-Exception-Strategie und Symbol-Trimming aktiviert; nach der Cross-Kompilierung des Dual-Arch-Executables auf dem Host wird es direkt in das Basis-Image eingebunden
- Die Prozessor-Instruction-Baseline erfordert auf Desktop- und Server-Plattformen die Unterstützung der AVX2- und AES-Befehlssätze; auf Embedded- und High-Density-Server-Plattformen die Unterstützung erweiterter Krypto- und Vektor-Befehlssätze

## Kompilieren und öffentlich veröffentlichen

### Umgebungsanforderungen

- Das für das Release-Skript erforderliche Bun-Runtime
- Toolchain-Konfiguration mit dem Nightly-Rust-Compiler und der Standard-Library-Source-Componente in einer bestimmten Version
- Zig und der Wrapper-Builder für plattformübergreifende Cross-Kompilierung
- Eine Container-Engine-Umgebung, in der die Authentifizierung am öffentlichen Ziel-Image-Repository bereits abgeschlossen wurde

### One-Click-Release-Workflow

Nach dem Wechsel in das Verzeichnis des Image-Packagings können Sie je nach Bedarf eine Vorschau durchführen, die offizielle Bereitstellung im öffentlichen Netz ausführen, nur die Übersichtsseite aktualisieren oder eine lokale Ein-Architektur-Überprüfung vornehmen:

```bash
cd anydb/docker/anydb

# Erkennenen Context, Repository-Namen, Versionsnummer und die auszuführende Befehlssequenz anzeigen
./dist.js --dry-run

# Produkte für zwei Architekturen crosskompilieren, ein Image mit gemischter Manifestliste erstellen, in das öffentliche Repository bereitstellen und die englische Übersichtsseite synchronisieren
./dist.js

# Nur die englische Übersichtsseite des Repositories mit Docker Hub synchronisieren, ohne Image-Kompilierung und -Bereitstellung auszulösen
./dist.js --readme-only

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
- `--readme`: Gibt explizit den Dokumentationspfad für die Aktualisierung der Docker-Hub-Repository-Übersichtsseite an (standardmäßig wird zunächst die Dokumentation im Stammverzeichnis des Bereitstellungs-Repositorys verwendet; bei Überschreitung des Limits wird auf die eingebaute rein englische Quelldokumentation zurückgegriffen)
- `--readme-only`: Synchronisiert und aktualisiert nur die Docker-Hub-Repository-Übersichtsseite, während Kompilierung und Image-Bereitstellung übersprungen werden
- `--no-readme`: Überspringt nach der Image-Bereitstellung die Synchronisierung der Docker-Hub-Repository-Übersichtsseite
- `--dry-run`: Gibt nur die Parse-Ergebnisse und den Befehlsplan aus, ohne eine echte Kompilierung oder Image-Push auszulösen

### Unabhängiger Multi-Stage-Quellcode-Build

In einer CI-Umgebung ohne vorinstallierten Cross-Compiler kann im Stammverzeichnis des Hauptcode-Arbeitsbereichs eine standardmäßige mehrstufige Build-Beschreibung ausgeführt werden, um Packaging und Bereitstellung abzuschließen:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```

# AnyDB-Container-Orchestrierung und lokale Entwicklungsumgebung

Container-Orchestrierungskonfigurationen zum schnellen Starten eines AnyDB-Democlusters sowie eine integrierte lokale Entwicklungs- und Fehlersuchumgebung mit sofort einsatzbereiten persistenten Datenvolumen-Mounts und eingebautem Admin-Konsolenzugriff.

## Klonen des Deployment-Repositories

Klonen Sie das Deployment-Verzeichnis aus dem öffentlichen Code-Hosting-Repository, um sofort loszulegen – ein Herunterladen des vollständigen Quellcode-Repositories ist nicht erforderlich:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

In chinesischen Netzwerken können Sie alternativ aus der AtomGit-Quelle klonen:

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## Verzeichnisübersicht

- `.env.example`: Beispieldatei für Umgebungsvariablen des Democlusters, einschließlich Standard-Image-Tags, hostgebundenen Loopback-Ports und Beispielkredenzialen
- `docker-compose.yml`: Leichtgewichtiges Orchestrierungsfile für den Democluster, der den Metadaten-Scheduler, die Key-Value-Speicherknoten und den Hauptdienst sequenziell startet
- `conf/anydb.nt`: Konfigurationsvorlage für den Hauptdienst im Container; standardmäßig so konfiguriert, dass er sich mit dem Scheduler im selben Netzwerk verbindet und Kompatibilitätsprotokoll-Ports bereitstellt
- `conf/pd.toml`: Konfiguration für den Metadaten-Scheduler mit einzelner Replik
- `conf/tikv.toml`: Konfiguration für verteilte Speicherung mit Schnittstellen der zweiten Generation und aktivierter TTL-basierter Bereinigung
- `conf/pgadmin/servers.json`: Vorkonfigurierte Liste passwortloser Verbindungsparameter; die Anmeldepasswörter der Backends werden automatisch über Umgebungsvariablen injiziert
- `dev/docker-compose.yml`: Orchestrierungsdatei für die lokale Entwicklung und Fehlersuche, die auf dem Democluster einen Konsolendienst ohne Anmeldung ergänzt
- `dev/up.js`: One-Click-Skript zur Initialisierung von Schlüsseln und Systemsprache sowie zum Start aller Entwicklungsdienste
- `dev/down.js`: Skript zum Stoppen des Entwicklungsclusters; lokale persistente Datenverzeichnisse werden standardmäßig beibehalten

## One-Click-lokale Entwicklungsumgebung

Ideal für die tägliche lokale Entwicklung und Integrationstests; startet den Metadatenknoten, die Storage-Engine, den Hauptdienst und die eingebaute Admin-Konsole gleichzeitig:

```bash
cd dev
./up.js
```

Das Startskript führt automatisch die folgende Einrichtung durch:

- Beim ersten Start wird eine lokale Umgebungsconfig-Datei erzeugt, die nur für den aktuellen Benutzer lesbar ist; zufällig generierte Passwörter für die Backend-Datenbank- und Cache-Verbindungen werden darin gespeichert, um Anmeldedaten aus Befehlszeilenargumenten oder der Repository-Historie fernzuhalten
- Sie erkennt automatisch die UI-Sprache des Host-Betriebssystems und schreibt sie in die Konsoleinstellungen, sodass ein manuelles Umschalten der Sprache oder die Eingabe von Anmeldeinformationen für die Konsole nicht erforderlich ist.
- Ein Verbindungseintrag ist in der Konsole vorkonfiguriert, sodass Sie die Oberfläche für die Daten- und Tabellenverwaltung direkt öffnen können, ohne Host-Adressen oder Datenbankpasswörter manuell einzugeben.
- Sobald der Start abgeschlossen ist, wird in Desktop-Umgebungen automatisch ein Browser gestartet, um die Konsole zu öffnen, und alle Protokollverbindungsbefehle sowie das Cache-Zugriffspasswort werden ausgegeben.

Beschreibungen häufiger Parameter:

- `--pull`: Zieht das neueste Image aus dem öffentlichen Registry vor dem Start.
- `--no-open`: Überspringt das automatische Öffnen eines Browserfensters nach Abschluss des Starts und der Sprachkonfiguration.
- `--context`: Gibt den Kontextnamen der Container-Engine explizit an; wenn weggelassen, werden verfügbare Daemons automatisch erkannt.
- `--lang`: Überschreibt den UI-Sprachcode manuell; wenn weggelassen, wird er automatisch mit der Host-Systemsprache abgeglichen.

Den Entwicklungscluster stoppen:

```bash
# Nur Container stoppen und entfernen; persistente Daten und die lokale Passwortkonfiguration bleiben erhalten
./down.js

# Container stoppen und das persistente Datenverzeichnis ebenfalls löschen
./down.js --clean
```

## Starten des Demo-Clusters

Die folgende Orchestrierung eignet sich für eine minimale Verifikation oder Server-Testläufe, wobei persistente Verzeichnisse explizit an das Arbeitsverzeichnis des Hosts eingebunden werden:

1. Das persistente Einhängeverzeichnis erstellen und im Hintergrund starten:

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Die Datenvolumen-Zuordnungen vom Host in den Container sind wie folgt:

- `./data/pd` wird im Scheduler-Container-Verzeichnis `/pd-data` eingebunden und speichert die Clustertopologie und den Zeitstempelstatus persistent.
- `./data/tikv` wird im Speicher-Container-Verzeichnis `/tikv-data` eingebunden und speichert die zugrunde liegenden Schlüssel-Wert-Daten und Protokolle persistent.

Die Demo-Orchestrierung bindet standardmäßig nur an die Loopback-Adresse des Hosts und ermöglicht über Umgebungsvariablen einen lokalen Schnelltest ohne Passwort; um sie öffentlich zu exponieren oder produktiv einzusetzen, die Beispieldatei für Umgebungsvariablen zur unabhängigen Konfiguration der Zugangsdaten heranziehen und das Flag für den passwortfreien Zugriff entfernen.

3. Clusterstatus prüfen und Endpunkte testen:

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. Zu jedem Kompatibilitätsprotokoll-Port für einen Test verbinden:

```bash
# Mit dem PostgreSQL-Protokoll-Port verbinden
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# Verbindung zum MariaDB-Protokollport
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Verbindung zum Valkey-Protokollport
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Festplattenschreibvorgänge prüfen, stoppen oder Daten zurücksetzen:

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## Quellcode der Images und öffentliche Veröffentlichungen

Laufzeitimages für mehrere Architekturen mit minimalem Ressourcenbedarf werden auf Basis einer Debian-Minimal-Umgebung ohne privilegierten dynamischen Laufzeitbetrieb verpackt. Die entsprechenden Build-Skripte und Deskriptordateien werden im Unterverzeichnis für das Container-Packaging im Haupt-Quellcode-Repository gepflegt: [GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) und [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb).

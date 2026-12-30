# Architekturüberblick

AnyDB bündelt Protokollanbindung, Funktions-Runtime, relationale Datenbank und erasure-codierte Objektspeicherung in einer gemeinsamen Prozessbasis und lässt sich bei Bedarf in unabhängig skalierbare Rollennodes aufteilen.

```mermaid
flowchart TD
  subgraph app["Funktions-Runtime und Erweiterungsdienste"]
    direction LR
    WEB["DNS / Zertifikate / E-Mail<br>bedarfsabhängig aktivierbar"]
    WK["Funktions-Runtime<br>eingebettetes workerd"]
    CRON["Geplante Aufgaben<br>pg_cron / Trigger"]
  end

  subgraph db["Datenbank- und Schnittschicht"]
    direction LR
    PG["PostgreSQL-Protokoll<br>pgvector / Volltextsuche"]
    KV["Verteilte Key-Value-Speicher und Transaktionen<br>LSM / zweistufiger Hybrid-Cache"]
    S3["S3-Objektgateway<br>9000"]
  end

  subgraph obj["Objektspeicher-Schicht"]
    direction LR
    OBJ[("Erasure-codierte Objektspeicherung<br>gestufte Kompression / Online-Hot-Scaling")]
    CON["QuePaxa-Konsens<br>MementoHash-Routing"]
  end

  subgraph base["Grundlagen-Engine"]
    direction LR
    HIO["hio asynchrone Laufzeitumgebung<br>io_uring / CPU-Binding / Verbindungspausierung"]
    DISK["Speichermedien<br>lokale Verzeichnisse / Linux-Roh-NVMe"]
  end

  WEB --> WK
  CRON -. Wecken .-> WK
  WK ==>|SQL-Lese/Schreib| PG
  WK ==>|Objektlese/-schreib| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Topologiemitglied .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Dokumentennavigation nach Schichten

- [Objektspeicher-Schicht](./storage.md): Kompatibel mit dem S3-Protokoll, erasure-codierte Speicherung, gestufte Kompression, Hot-Scaling, Konsensrouting und Rohplatten-Direktzugriff.
- [Relationale-Datenbank-Schicht](./db.md): Kompatibel mit PostgreSQL, key-value-Engine für objektbasierte Speicherung, zweistufiger Cache, stateless Compute und verteilte Transaktionen.
- [Funktions-Runtime und Erweiterungsdienste](./runtime.md): Eingebettete `workerd`-Funktions-Runtime, verteilte geplante Aufgaben, E-Mail, Zertifikate und Domain-Name-Auflösung.

## Integration der einzelnen Schichten

Eine Schichtung bedeutet nicht, dass mehrere Microservices Daten hin und her leiten. AnyDB fasst alle Funktionen über zwei Mechanismen zu einem Ganzen zusammen.

- Direkte In-Prozess-Aufrufe und transparenter Wechsel zwischen Nodes:

  Bei einer Ein-Knoten-Installation rufen die Schichten einander innerhalb desselben Prozesses direkt auf – ohne Netzwerkserialisierung.

  Nach der Aufteilung auf mehrere Maschinen wechselt dieselbe Schnittstelle automatisch auf QUIC-Netzwerkaufrufe zwischen Nodes (im Intranet standardmäßig ohne Verschlüsselung + CRC32C-Prüfung zur Kostenreduzierung, im WAN bidirektionale TLS-Verschlüsselung und -Authentifizierung) – die Anwendungslogik bleibt unverändert.

- Bedarfsabhängiges Ausschneiden und verzeichnisbasierte Rollenzuweisung:

  Der Server unterstützt das kompilierzeitliche Ausschneiden von Modulen; zur Laufzeit genügt es, die entsprechende `.nt`-Datei in das Konfigurationsverzeichnis zu legen, um die Rolle des lokalen Nodes festzulegen.

  Das gleiche Image startet sowohl als All-in-One-Knoten als auch als reiner Speicher-, Konsenszeugen-, Background-Compaction- oder stateless-Protokollgateway-Node.

## Multi-Tenant-Governance

Ein einheitlicher Multi-Tenant-Mechanismus durchdringt alle Protokolle und ermöglicht einer großen Zahl von Organisationen, denselben Cluster sicher zu teilen.

- Leichte Isolation: Datenräume und Berechtigungen werden nach Organisation und Datenbank getrennt; inaktive Organisationen belegen nahezu keine permanenten Threads und keinen Speicher.
- Timeouts und Quoten: Es werden vier Ebenen von Zeitlimiten (Organisation, Datenbank, Rolle, Sitzung) unterstützt, die die Ressourcenquoten für PostgreSQL und S3 einheitlich regeln.
- Echtzeit-Messung: Berechnungs-, Lese/Schreib- und Speichernutzung werden fortlaufend pro Organisation erfasst und lassen sich direkt mit Abrechnung und Kostenverteilung verknüpfen.

## Als Nächstes

- [Objektspeicher-Schicht](./storage.md): Vertiefung des Designs der Persistenzbasis.
- [Relationale-Datenbank-Schicht](./db.md): Vertiefung verteilter Transaktionen und Cache-Mechanismen.
- [Funktions-Runtime und Erweiterungsdienste](./runtime.md): Vertiefung der Funktions-Runtime und geplanter Aufgaben.
- [Entwicklungsumgebung](../deploy/dev.md): Schnelle Inbetriebnahme einer Ein-Knoten-Instanz mit Docker lokal.

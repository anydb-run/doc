# Funktions-Runtime und Erweiterungsdienste

Auf der Grundlage von Objektspeicher und relationalem Datenbanksystem integriert AnyDB im selben Prozess eine serverlose Funktions-Runtime, verteilte geplante Aufgaben sowie die für Website-Backends übliche Kommunikations- und Domain-Infrastruktur.

## Ebenen der serverlosen Funktions-Runtime

Integration der Cloudflare Open-Source-Engine [workerd](https://github.com/cloudflare/workerd) als serverlose Funktions-Runtime, die das direkte Ausführen von JavaScript- und WebAssembly-Code unterstützt und damit Agenten sowie Entwickler in die Lage versetzt, ihre Geschäftslogik direkt neben den Daten zu deployen.

- Direkte In-Prozess-Verbindung zu Datenbank, Objektspeicher und E-Mail:

  Funktionen laufen innerhalb desselben Dienstesystems von AnyDB und können über integrierte Bindings direkt auf die Datenbank (nur Lese- oder Lese/Schreibzugriff), Objektspeicher-Buckets und E-Mail-Versandfähigkeit der jeweiligen Organisation zugreifen.

  Die Geschäftscode-Logik muss keine externen Verbindungsstrings und eine Reihe von Drittanbieter-API-Schlüsseln mehr zusammensetzen und spart zugleich die zusätzliche Latenz über externe Netz-Gateways.

  Zugleich bereitgestellt werden Kryptoschlüsselverwaltung, Standard-`fetch`-Anfragen und die Steuerung der ausgehenden Netzwerksstrategie.

- Atomares Veröffentlichen und transaktionale Ereignis-Auslösung:

  Code-Pakete werden über Versionsmanifeste atomar veröffentlicht und umgeschaltet; beim Deployment werden die zugehörigen geplaneten-Aufgaben-Konfigurationen automatisch synchronisiert.

  Integrierter ereignisgesteuerter Mechanismus auf Basis des Datenbanktransaktions-Outbox-Musters: Beim Schreiben in die Datenbank werden Auslöser-Ereignisse innerhalb desselben Transaktionszyklus registriert, sodass Datensatz-Commit und Funktionsauslösung strikt konsistent bleiben. Zustellungsfehler werden mit exponentiellem Backoff automatisch wiederholt.

- Multi-Tenant-Isolierung und Ressourcenschutz:

  Läuft in einer V8-Isolier-Sandbox, begrenzt die Anzahl gleichzeitiger Instanzen pro Kern sowie den Speicher pro Instanz (Standard 64 MB) und die Ausführungsdauer pro Aufruf (Standard 30 Sekunden), um zu verhindern, dass fehlerhafte Skripte den Knoten lahmlegen.

## Ebenen geplanter Aufgaben

Eine einheitliche Scheduling-Schicht auf Basis des verteilten Key-Value-Systems, bei der eine einzige Engine sowohl periodische Datenbankaufgaben als auch das periodische Wecken serverloser Funktionen abdeckt – ohne dass ein externes Scheduler-System separat deployed werden muss.

- Kompatibilität mit `pg_cron` und dienstübergreifendes Scheduling:

  Im Datenbanksystem nativ kompatibel mit `pg_cron` 1.6: Periodische und einmalige geplante Aufgaben lassen sich über Standard-SQL verwalten und die Ausführungshistorie abfragen.

  Dasselbe Scheduling-System kann zudem geplante serverlose Funktionen oder Ereignisströme direkt auslösen – ideal für regelmäßige Datenbereinigung, geplante Report-Zusammenfassungen und das periodische Wecken von Agenten.

- Verteilte Schutzfunktion vor doppeltem Start und automatische Fehlerwiederherstellung:

  Der Scheduling-Status wird in verteilten Key-Value-Shards persistiert; über Shard-Ära-Zäune und Aufgaben-Leasing (Standard 30 Sekunden) wird die Ausführung übernommen.

  Jede fällige Aufgabe wird zum selben Zeitstempel nur einmal vom legitimen Primärknoten übernommen. Stürzt ein Ausführungsknoten während der Laufzeit ab, übernimmt ein anderer Knoten nach Leasing-Ablauf automatisch – ohne Lücke und ohne doppelte Ausführung.

- Ereignisgesteuerter Weckvorgang und Concurrent-Ausführungskontrolle:

  Der Scheduling-Zyklus schläft bis zum nächstfrühesten Fälligkeitszeitpunkt, reagiert sofort auf neue Aufgaben-Schreibvorgänge oder Shard-Umschaltungen und vermeidet dadurch CPU-Verbrauch durch häufiges Leer-Polling; zugleich wird die maximale Anzahl gleichzeitiger Ausführungen pro Maschine begrenzt, um zu verhindern, dass konzentrierte Auslösungen den Downstream überfordern.

## E-Mail, Zertifikate und Domain-Namensauflösung

Für das Szenario „Website mit einem Satz komplett live": Die übliche Netzwerk- und Kommunikations-Infrastruktur eines Website-Backends kann bei Bedarf aktiviert werden und teilt dasselbe Speicher- und Multi-Tenant-Berechtigungs-System:

- E-Mail-Dienst: Ein- und ausgehende E-Mail-Fähigkeiten werden bei Bedarf aktiviert, inklusive der Verknüpfung mit serverlosen Funktionen zur E-Mail-Verarbeitung.
- Automatisierte Zertifikatserstellung: Zentrale Prüfung, Speicherung und Verteilung von TLS-Zertifikaten für Domains, was die HTTPS-Betriebsführung für mehrere Domains vereinfacht.
- Authoritative Domain-Namensauflösung: Integrierter UDP/TCP-authoritativer DNS-Dienst, der zusammen mit Datenbank und Objektspeicher die komplette Website-Betreibung an einem Ort abdeckt.

## Nächste Schritte

- [Architektur-Übersicht](./overview.md): Ebenenstruktur, Multi-Tenant-Verwaltung und die Integrationsmechanismen der einzelnen Schichten im Überblick.
- [Entwicklungsumgebung](../deploy/dev.md): Schneller Einzelknoten-Start mit Docker.
- [Konfigurationsdatei-Referenz](../deploy/config.md): Konfigurationsoptionen für `worker.nt`, `cron.nt`, `mail.nt` und `dns.nt` einsehen.
- [Funktions-Runtime Aktivierung und Deployment](../fn/provision.md): Funktionen veröffentlichen, Cron-Ausdrücke konfigurieren und Schlüssel verwalten.
- [Domain-Namensauflösung](../dns/provision.md): Authoritative Zonen, Records und dynamisch generierte Records.
- [Automatisierte Zertifikate](../cert/provision.md): Automatische Ausstellung, Verlängerung und Neustart-freie Hot-Reload.
- [E-Mail-Dienst](../mail/provision.md): E-Mail-Dienst aktivieren, Domain-Verifizierung und Routing-Account-Konfiguration.

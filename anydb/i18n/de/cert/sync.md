# Hot-Reload und Multi-Endpunkt-Push

Nachdem die Ausstellung oder Verlängerung eines Zertifikats abgeschlossen ist, verteilt AnyDB das Zertifikat automatisch an interne Dienste und externe Edge-Node und vermeidet manuelles Kopieren von privaten Schlüsseln oder Neustarts von Produktivprozessen.

## Nahtlose Kopplung mit dem E-Mail-Dienst ohne Neustart

Der AnyDB-E-Mail-Dienst (implizites TLS auf Port `465` und explizites STARTTLS auf Port `587`) liest die verschlüsselten Zertifikate und privaten Schlüssel direkt aus der Systemtabelle `anydb.tls_cert_store`:

- Nachdem der Zertifikats-Automatisierungsprozess die Ausstellung oder Verlängerung abgeschlossen hat, wird das aktuelle Zertifikat in `anydb.tls_cert_store` geschrieben.
- Erkennt der E-Mail-Dienst eine neue Zertifikatsversion, erfolgt ein automatischer Hot-Reload – bestehende Verbindungen werden nicht unterbrochen und ein Prozess-Neustart ist nicht erforderlich.
- Sollten Zertifikate manuell oder über eine externe Pipeline geschrieben werden, kann stattdessen das Admin-Port-Interface `POST /api/v1/tls-cert/upsert` aufgerufen werden (in späteren Versionen wird auch eine verschlüsselte SQL-Funktion bereitgestellt, siehe [Aufteilung der Control-Plane und Token](../deploy/control.md)).

## Cloud-CDN-Bindung und TCP-Push

- CDN-Bindung: Bei Neuanlage oder Aktualisierung eines Zertifikats erzeugt der Trigger neue Generationen von Aufgaben für alle aktivierten CDN-Bindungen. Unterstützt werden Alibaba Cloud CDN/ESA, Cloudflare SaaS und Tencent Cloud EdgeOne für die automatische Zertifikatsynchronisierung sowie die tägliche Bereinigung abgelaufener Cloud-Zertifikate.
- TCP-Push: Zertifikate können an konfigurierte externe Ziel-Endpunkte gepusht werden; bei Aktivierung eines Ziels oder einer Zertifikatsaktualisierung wird der Push-Workflow automatisch über den Trigger `anydb.invoke('/cert/push')` ausgelöst.

## Alarmierung und Fehlerdiagnose

- Nachdem die Retry-Limits für die Aufgaben zur Ausstellung, zum Push oder zur täglichen Bereinigung erschöpft sind, wird ein Eintrag in `ops.err_log` geschrieben und über den Trigger `anydb.invoke('/cert/alert')` die Alarmfunktion zur Benachrichtigung aufgerufen.
- Ist die Funktion vorübergehend nicht verfügbar, übernimmt der registrierte geplante Scanauftrag `cert-scan` nach Wiederherstellung automatisch die ausstehenden Aufgaben als Fallback.
- Fehler oder Abbruch-Sicherungen, die mit der Trigger-Weiterleitung selbst zusammenhängen, können gemäß [Trigger ruft Funktionen auf](../fn/trigger.md) in `anydb.trigger_error` abgefragt werden.

## Nächste Schritte

- [Inbetriebnahme und Deployment](./provision.md): Die Deployment-Schritte für Zertifikats-Status-Tabellen, Trigger und geplante Aufgaben wiederholen.
- [E-Mail-Inbetriebnahme und Domain-Verifikation](../mail/provision.md): Verschlüsselten E-Mail-Versand und -Empfang mit den automatisch bereitgestellten Domain-Zertifikaten aktivieren.

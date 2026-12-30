# Aktivierung und Bereitstellung

Das Zertifikatsautomatisierungsmodul von AnyDB stützt sich auf „Datenbank-Status-Tabellen + SQL-Trigger + periodische Scans + Funktions-Runtime" für den vollständig automatisierten Ablauf von Ausstellung und Erneuerung. Zertifikate werden in `anydb.tls_cert_store` geschrieben, damit der E-Mail-Dienst und die Datenbank sie ohne Neustart per Hot-Reload laden können.

Der Quellcode des Moduls befindet sich unter `proto/cert/`. Der gesamte Prozesszustand wird in Datenbanktabellen persistiert, ohne auf Speicherbelegung zur Aufbewahrung von Aufgabenstatus angewiesen zu sein – nach einem Neustart des Prozesses wird er automatisch wiederhergestellt.

## Komponenten und Abhängigkeiten

- `pg_cron`: Nach Aktivierung von `cron.nt` wird über einen Zeitplan die vollständige Scan-Routine regelmäßig aufgerufen (`worker:///cert/scan`).
- Funktions-Runtime: Aktivierung von `worker.nt`, Bereitstellung der Zertifikatsautomatisierungsfunktion und Bindung an die Datenbank.
- Domänen-DNS-Schnittstelle: Unterstützt das automatische Lesen, Schreiben und Bereinigen von ACME-`DNS-01`-Validierungs-`TXT`-Einträgen über die Cloud-DNS-APIs von Alibaba Cloud, Huawei Cloud und Tencent Cloud.

## Bereitstellungsschritte

1. Die Initialisierungsskripts unter `proto/cert/sql/` in die Zieldatenbank importieren (Tabellenanlegung, Statusfunktionen, Trigger und geplante Scan-Aufgaben).
   - Die Trigger rufen Funktionen über `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')` und `anydb.invoke('/cert/alert')` auf – siehe [Trigger rufen Funktionen auf](../fn/trigger.md).
   - Das geplante Skript `50_cron.sql` registriert eine Scan-Aufgabe pro Minute:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Die Zertifikatsautomatisierungsfunktion bereitstellen (`proto/cert/package/worker/`), sicherstellen, dass der Pfad von `anydb.invoke` auf denselben Funktionseinstiegspunkt verweist, und gemäß [Aktivierung und Bereitstellung](../fn/provision.md) die Funktions-Secrets konfigurieren (Cloud-DNS-Zugangsdaten und ACME-Kontoschlüssel werden per envelope encryption gespeichert und nicht im Code-Paket hinterlegt).
3. Domains und zugehörige DNS-Konten, deren Zertifikate automatisch verwaltet werden sollen, in den `cert.*`-Status-Tabellen eintragen.

`proto/cert/deploy.js` kapselt den obigen SQL-Import und die Funktionsbereitstellung und kann direkt als Einstiegspunkt für die automatisierte Bereitstellung verwendet werden.

## Ausstellungs- und Bereinigungs-Zustandsmaschine

- Zertifikatsausstellung: Schritt für Schritt – neue Order anlegen, auf Inkrafttreten der DNS-Challenge warten, ACME-Order abfragen, CSR einreichen und Zertifikat speichern; bei Fehlschlag wird ein exponentielles Backoff angewendet, nach Erschöpfung der Versuche wird in `ops.err_log` geschrieben und die Alarmfunktion ausgelöst.
- DNS-Challenge-Bereinigung: Ablaufende Validierungseinträge werden automatisch in die Bereinigungswarteschlange aufgenommen; vor jeder DNS-Änderung wird der zugehörige Eintrag auf seine Zugehörigkeit geprüft, um nicht von diesem System verwaltete `TXT`-Einträge nicht versehentlich zu löschen.

## Nächste Schritte

- [Hot-Reload und Multi-Endpunkt-Push](./sync.md): Informationen dazu, wie Zertifikate im E-Mail-Dienst per Hot-Reload geladen und an Cloud-CDN- oder TCP-Ziele geschickt werden.
- [E-Mail-Aktivierung und Domänenvalidierung](../mail/provision.md): Automatisch ausgestellte TLS-Zertifikate im E-Mail-Dienst wiederverwenden.

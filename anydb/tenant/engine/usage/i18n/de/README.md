# anydb_usage

Schreibt die CPU-Zeit- und Speicheränderungen verschiedener Organisationen stapelweise in TiKV. Foreground-Anfragen geben lediglich Delta-Werte an die lokale Warteschlange weiter. Die Dienste PostgreSQL und Valkey verwenden `UsageReceiver::into_metered` und schreiben ausschließlich Abrechnungsposten und Commit-Fortschritt. Diagnosekennzahlen wie Anmelde-Rollen, Netzwerkverkehr und Lese-/Schreibvorgänge verbleiben in der In-Memory-Ansicht auf der Verwaltungsseite.

## CPU nach Benutzer aggregieren

Akkumuliert die tatsächlichen Thread-CPU-Nanosekunden nach Organisation, Engine, Datenbankinstanz, UTC-Stunde und Datenbankbenutzerkennung. Werden dieselbe Benutzerkennung über mehrere Verbindungen, Rollen und Knoten hinweg verwendet, werden sie zusammengefasst. Unterschiedliche Organisationen, Engines oder Datenbankinstanzen mit derselben Kennung werden unabhängig voneinander erfasst. Anfragen ohne zugeordnete Benutzerkennung werden gesondert erfasst. Systemanfragen und die dedizierte Verwaltungsdatenbank werden nicht abgerechnet.

`TiKvUsageStore::cpu_usage` liest den vollständigen Stundenbereich einer Datenbank gemäß `UsagePeriod`, einschließlich Startpunkt, ohne Endpunkt. Ein paginierter Schlüsselbereichs-Lesevorgang erfasst die kumulierten Nanosekunden aller Benutzer in einem Durchlauf; `None` im Rückgabewert kennzeichnet nicht zugeordneten Verbrauch. Die Gesamtsumme der Datenbank ergibt sich aus der Addition aller Einzelposten; es wird kein separater Datenbankposten gespeichert oder in Rechnung gestellt. Die Umrechnung in Einheiten erfolgt erst bei der Ausgabe: Zwei Anweisungen à 500 Nanosekunden ergeben zusammen 1 Mikrosekunde.

`cpu_usage`, `storage_usage` und `database_usage` sind Reconciliation-Schnittstellen auf Unterstufenebene, die das vom Aufrufer übergebene Intervall verwenden. Die Veröffentlichung von Rechnungen nutzt `confirmed_usage` und verifiziert den persistierten Fortschritt.

## Datenbankweiter Abgleich

`TiKvUsageStore::database_usage` liest CPU und Kapazität aus demselben TiKV-Snapshot. Die CPU-Auswertung erfolgt nur für das angegebene Intervall. Die Kapazität liest den Änderungsverlauf der Datenbank seitenweise, aufgeteilt nach Halter und Stunde, und stellt den Saldo über die Nettoänderung vor Beginn des Zeitraums wieder her. Zwischen Seiten hinweg werden lediglich der Berechnungszustand des aktuellen Halters und die aggregierten Benutzerablesungen beibehalten.

Zum Beispiel: Im Vormonat wurden 24 Byte geschrieben; am ersten Tag des aktuellen Monats erfolgten keine Operationen, dennoch beträgt die Belegung den ganzen Tag 24 Byte·Tage. Beim Hintergrundlesen wird dieser Zeitraum nachträglich berechnet – es müssen keine stündlichen Datensätze für inaktive Datenbanken geschrieben werden. Der Änderungsverlauf dient auch der Wiederherstellung des Anfangssaldos und muss vollständig aufbewahrt bleiben, bis Übertragungsdatensätze eingeführt sind.

Der Rückgabewert unterscheidet `Share` nach Benutzerkennung. CPU wird dem Ausführenden zugerechnet, Kapazität dem Halter. Nicht zugeordnete Posten werden gesondert aufgeführt. Lese-Verbrauch wird nicht in TiKV geschrieben; je größer der Änderungsverlauf, desto mehr Lesevorgänge benötigt eine Neuberechnung.

## Flush

- `UsageCollector::flush_in` liefert die Zeit bis zum nächsten Commit zurück. Angemeldete Schreibendpunkte im Leerlauf warten lediglich auf die nächste UTC-Stundengrenze; es wird kein separater Timer pro Organisation gestartet. Alle Organisationen desselben Collectors teilen sich eine gemeinsame Fälligkeit.
- Die Einzelposten und der Schreibfortschritt von PostgreSQL liegen unter `<prefix>_pg`, die von Valkey unter `<prefix>_valkey`. Änderungen in jedem Ziel-Schlüsselraum werden nach Schlüssel sortiert und in Blöcken committet. Beim Retry werden bereits bestätigte Blöcke übersprungen. Das Wiederholungsintervall ist der kleinere Wert aus konfiguriertem Zeitraum und 5 Sekunden; es müssen keine neuen Anfragen vorliegen, um einen Retry auszulösen.
- In gemischten Bereitstellungen aggregieren PostgreSQL und Valkey jeweils die Nutzung über alle Arbeitskerne. Sie teilen sich die Verwaltungsansicht, erfassen den Commit-Fortschritt jedoch unabhängig voneinander. Die Verwaltungsansicht dient ausschließlich der Beobachtung und darf nicht erneut gebucht werden.

Ist die Warteschlange voll, wiederholt PostgreSQL den Versuch vor dem nächsten Messzyklus. Bleibt die Schlange beim Retry weiterhin voll, werden neue Anweisungen abgelehnt, um zu verhindern, dass ein eingebetteter Aufrufer innerhalb derselben Aufgabe auf die Freigabe seiner eigenen Warteschlange wartet. Valkey behält beim Wechsel der Identität oder Datenbank die bisherige Zuordnung bei und wartet, bis ein freier Platz in der Warteschlange verfügbar ist, bevor die Daten geliefert werden. Die Wartezeit wird nicht der CPU angerechnet. Scheitert die Persistenz und erreichen die ausstehenden CPU-Einzelposten den Schwellenwert, pausiert der Collector das Aufnehmen neuer Daten aus der Warteschlange und reicht den ursprünglichen Stapel erneut ein. Beim Herunterfahren von PostgreSQL räumt `finish_input` die restlichen Daten aus der Warteschlange ab, bevor der letzte Stapel committet wird. Stapel-Retries können nur noch wiederherstellbare Datensätze verarbeiten; im Arbeitsspeicher uncommittete Daten nach einem unnormalen Prozessabbruch sind nicht wiederherstellbar.

## Nur geänderte Speichernutzungen schreiben

Jeder Prozess akkumuliert die lokalen Kapazitätsänderungen eigenständig. CPU wird standardmäßig minütlich stapelweise committet. Erreicht die Netto-Änderung des Speichers 128 MB, erfolgt der Commit an der Minutenmarkierung. Übrige Änderungen warten auf die nächste UTC-Stunde. Datenbanken ohne Änderungen erzeugen keine Datensätze. Ein regelrechtes Herunterfahren, ein expliziter Flush oder Kapazitätsdruck können einen vorzeitigen Commit auslösen.

## Entduplikierung über mehrere Knoten

Die Entduplikierung gilt nur für Retries innerhalb desselben Stapels. Konsumieren zwei Knoten je 5 ms, werden die Werte auf 10 ms aufaddiert, selbst wenn sie identisch sind. Fügen zwei Knoten je 80 MB hinzu, bleiben die Änderungen jeweils lokal und warten auf die jeweilige Stundengrenze zum Commit; es wird keine querknotige Abfrage gestartet, um zu prüfen, ob der Schwellenwert von 128 MB überschritten ist.

Fügen zwei Knoten je 128 MB hinzu, beträgt der Gesamtzuwachs 256 MB. TiKV liest Commit-Fortschritt und Änderungszeilen in einer einzigen Transaktion, verknüpft sie und schreibt atomar. Ein Timeout-Retry wiederverwendet die ursprüngliche Stapelkennung. Bereits committete Blöcke werden übersprungen; kollidierende Blöcke werden erneut gelesen. Jeder Schreibendpunkt muss eine eindeutige Knotenkennung tragen; eine einzelne geschäftliche Änderung wird nur an einen Schreibendpunkt ausgeliefert.

- Die lokale Schätzung folgt der von der Sitzung gemeldeten Nettoänderung und wird der Stunde des Erfassungszeitpunkts zugewiesen. PostgreSQL bucht Zeilendaten vorläufig; bei Index-Löschungen fehlt die vollständige ursprüngliche Größe. Bei Valkey-String-Überschreibungen wird die Netto-Differenz aus der vom Schreibtransaction gelesenen alten Länge berechnet; Batch-Settings desselben Schlüssels zählen nur den letzten Wert. Kapazität mit unklarer Zuordnung wird gesondert aufgeführt. Vor der Sitzungsanzeige bereits ausgeglichene Änderungen lassen sich nicht rekonstruieren.
- Sind alle Änderungen verfügbar, werden Halter, Commit-Zeit und die Bytezahlen vor und nach der Änderung über `StorageBatch::record` übergeben. `advance` wird in der bestätigten Quellminute aufgerufen, anschließend der `flush` des Collectors. Für denselben Änderungssatz wird nur eine Quelle ausgewählt.
- `TiKvUsageStore::storage_usage` liefert anhand des Anfangssaldos und der bestätigten ganzen Stundenintervalle den Endsaldo sowie die kumulierten Byte-Millisekunden. Die Abfrage überspringt inaktive Zeiträume und rechnet direkt aus Saldo und Intervall. Ein Anstieg um 100 MB, gefolgt von einer vollständigen Löschung nach 30 Minuten, ergibt 50 MB·Stunden, sofern beide Änderungen gemeldet wurden.

## Vollständigkeitsprüfung

Jeder Knoten jeder Engine wiederverwendet eine Zeile für den Commit-Fortschritt. Beim Dienste-Start registriert `register_writer` den Zeitstempel des aktuellen Prozesses in TiKV. Arbeitskerne nehmen Geschäftsanfragen erst nach abgeschlossener Registrierung an. Stapelfolgeneummern inkrementieren pro Ziel-Schlüsselraum unabhängig voneinander; bei der Wiederabspielung wird keine Abhängigkeit von der Verarbeitungsreihenfolge anderer Engines vorausgesetzt. Während einer rollierenden Bereitstellung benötigt jeder parallel laufende Schreibendpunkt eine eindeutige Knotenkennung.

Zu jeder Stunde verarbeitet `flush_metered` zuerst die in der Warteschlange befindlichen Daten; die Fortschrittszeile wird erst aktualisiert, nachdem alle Blöcke committet wurden. Auch wenn der Knoten keinen Verbrauch aufweist, wird nur diese Zeile aktualisiert. Der Collector bestätigt anhand der gelieferten Delta-Werte. CPU, die nach dem Schließen eines Zeitraums geliefert wird, wird der nächsten nicht geschlossenen Stunde zugewiesen; Kapazitätsschätzungen werden zum Erfassungszeitpunkt gebucht. Änderungen, die noch nicht geliefert wurden oder bereits ausgeglichen sind, lassen sich nicht rekonstruieren.

`source_progress` liefert die Knotenkennung und den Status zurück. Der Stundenwert ist die obere Grenze, die im bestätigten Intervall nicht enthalten ist.

- `Starting` bedeutet, dass die Knotenkennung registriert ist und die Bestätigungszeiten aller Knoten dieser Engine geprüft werden. In diesem Zustand kann kein Verbrauch geschrieben werden. Ein Prüfungsvorgang, der fehlschlägt, kann mit derselben Knotenkennung wiederholt werden; es entsteht keine Lücke.
- `Active` bedeutet, dass das Schreiben gestattet ist. Nach einer Trennung des Knotens verbleibt der Fortschritt an der zuletzt bestätigten Position.
- `Closed` bedeutet, dass die Stilllegungsübermittlung abgeschlossen wurde. Solange noch schreibende Endpunkte vorhanden sind, müssen bereits geschlossene Knoten nicht abgewartet werden. Wenn alle Knoten geschlossen sind, wird höchstens der zuletzt bestätigte volle Zeitpunkt gelesen.
- `Gap` bedeutet, dass eine anormale Übernahme stattgefunden hat, die Stilllegung noch nicht vollständig geleert wurde oder Kapazitätsaufzeichnungen verloren gegangen sind. Die Erfassung kann fortgesetzt werden; ein Neustart beseitigt die Lücke nicht automatisch.
- `Unknown` bedeutet, dass nicht registrierte Schreibvorgänge vorliegen. Wenn keine Registrierungseinträge vorhanden sind oder unbekannte Quellen bestehen, wird die Bestätigung verweigert.

`confirmed_usage` liest innerhalb desselben TiKV-Snapshots die Nutzung aller Knoten dieser Engine sowie die Einzel-Datenbank-Nutzung. Als Bestätigungszeit wird der kleinste Wert aus der Aktivitätszeit und der Zeit nicht gemeldeter Knoten herangezogen. Knoten in der Registrierung können diese Zeit lediglich begrenzen, aber nicht eigenständig eine Nullnutzung belegen. Eine Lücke bei einem Knoten verhindert, dass alle Organisationen derselben Engine für nachfolgende Zeiträume veröffentlichen. Bei der Fehlersuche sind zunächst die Knotennummer, die Zeit und die ursprünglichen Einzelwerte zu prüfen; der Übermittlungsfortschritt ist zu erhalten und die Abrechnung für die betroffenen Zeiträume ist auszusetzen. Die Behebung von Lücken und die erneute Bestätigung sind noch nicht miteinander verbunden.

In dieser Änderung wurde das Binärformat des Übermittlungsfortschritts angepasst. Für die prototypische gemeinsame Entwicklung wird ein leerer Test-Keyspace verwendet. Das Lesen im alten Format führt zu Fehlern; es ist nicht möglich, die Fortschrittszeilen einfach zu löschen und die alten Chargen erneut abzuspielen.

Nicht übermittelter Speicherdaten, wiederholte Erfassung desselben Ereignisses durch mehrere Knoten sowie erneutes Abspielen nach einem Neustart mit geänderter Chargennummer erfordern jeweils eine Kalibrierung durch das vorgelagerte System. Geschätzte Daten werden nicht direkt abgerechnet.

## Lesebeispiel

`examples/read_cpu.rs` demonstriert, wie ein vertrauenswürdiger Hintergrunddienst einen bestätigten Zeitraum liest. Das Beispiel liest ausschließlich den vorhandenen Keyspace und erstellt keine Ressourcen. Nachgelagerte Benutzer sind über eine autorisierte schreibgeschützte Abrechnungsschnittstelle abzufragen; TiKV-Anmeldedaten sind nicht weiterzugeben.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Die Ausgabe listet zunächst den Fortschritt der mit `source` beginnenden Knoten auf; danach enthält jede Zeile nacheinander die Datenbank-Benutzer-ID und die CPU-Nanosekunden. Die Benutzer-ID null bedeutet keine Zuordnung. Die Stundennummerierung beginnt ab der Unix-Epoche; die im Beispiel angegebene Bestätigungszeit ist durch die tatsächliche, von der Quelle vollständig übermittelte Endzeit zu ersetzen.

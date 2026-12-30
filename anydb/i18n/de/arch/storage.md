# Objekt-Speicherschicht

Die Objekt-Speicherschicht ist das Persistierungsfundament des gesamten Systems, verwendet ein Peer-to-Peer-Design ohne Abhängigkeit von externen Diensten für die Konsensbildung, speichert Daten auf Basis von Erasure Coding und transparenter Stufen-Kompression und unterstützt Online-Hot-Scaling ohne Ausfallzeit.

## S3-Protokoll-Kompatibilität

- Standard-Schnittstellen sofort einsatzbereit:

  Nativ S3-protokollkonform, mit Unterstützung für signaturbasierte Authentifizierung, Multipart-Uploads, Versionsverwaltung, serverseitige Verschlüsselung, Zugriffsrichtlinien, CORS-Konfiguration und automatische Lifecycle-Abgabelöschung.

  Bestehende S3-Clients und -Tools in verschiedenen Programmiersprachen lassen sich ohne Anpassungen direkt anbinden.

- Gemeinsame Optimierung für große und kleine Objekte:

  Kleine Objekte werden vor dem Schreiben automatisch gebündelt und zusammengefasst, um den Index durch eine Fülle kleiner Dateien nicht zu überladen; große Objekte nutzen Streaming-Lese- und Schreibzugriffe, ohne die gesamte Datei im RAM zu puffern.

  Bucket- und Objektmetadaten werden über die verteilte Key-Value-Schicht wiederverwendet; die eigentlichen Datenblöcke landen direkt in der Objekt-Speicherschicht.

## Erasure-Coding-Speicherung

- Flexible Konfiguration je nach Clustergröße:

  Erasure Coding teilt eine Datenmenge in `K` Datenblöcke auf und berechnet daraus `M` Paritätsblöcke, insgesamt `K+M` Shards, die auf verschiedenen Nodes oder Festplatten verteilt gespeichert werden.

  Unabhängig davon, ob Daten- oder Paritätsblöcke beschädigt sind: Solange nicht mehr als `M` Blöcke gleichzeitig verloren gehen, lässt sich die Ursprungsdaten vollständig aus jeder beliebigen Kombination der verbleibenden `K` Shards rekonstruieren.

  Beispielsweise `2+1` (insgesamt 3 Shards): Ist 1 Shard beschädigt, reichen die übrigen 2 für die vollständige Wiederherstellung; bei `4+2` (insgesamt 6 Shards) kann auch der gleichzeitige Ausfall von 2 Shards vollständig kompensiert werden.

  Einzelnode-Standard ist Direktschreiben (`1+0`), ohne zusätzlichen Redundanz-Overhead.

  Je mehr Cluster-Node, desto stärker werden die Paritätsblöcke auf eine größere Anzahl an Datenblöcken verteilt – das senkt die Kosten pro Einheit Nutzkapazität.

  Kleine 3-Node-Cluster können mit `2+1` betrieben werden – nur 1,5× Speicherbedarf, 50 % weniger Festplatten als bei Dreifachreplikation; ab 6 Platten ist `4+2` möglich, der bei gleichem 1,5×-Faktor den gleichzeitigen Ausfall von zwei Platten toleriert; große Cluster mit über 10 Platten können `8+2` oder `16+4` einrichten, die nur 1,25× Speicherbedarf erzeugen und damit über 58 % Festplatteneinsparung gegenüber Dreifachreplikation bieten.

- Langsame Platten überspringen und paralleles Lesen:

  Das System verfolgt die Gesundheit jeder Festplatte in Echtzeit und überspringt langsame oder defekte Platten automatisch.

  Beim Lesen werden Daten parallel von mehreren Platten abgerufen – sobald `K` Shards zusammenkommen, wird die vollständige Datenmenge sofort rekonstruiert, ohne dass eine einzelne langsame Platte die Gesamtantwortzeit verzögert.

- Hintergrund-Selbstheilung und automatisches Zurücktreten:

  Im Hintergrund werden beschädigte oder fehlende Daten-Shards regelmäßig geprüft und repariert.

  Wird ein hoher Lese- und Schreibverkehr erkannt, drosselt der Selbstheilungs-Job automatisch seine Geschwindigkeit und nimmt dem Regelbetrieb keine Bandbreite weg.

## Transparente Stufen-Kompression

- Hot/Cold-Stufen-Kompression:

  Die Grundschicht integriert `mzstd` (Zstandard) und LZ4 – beide in reinem Rust implementiert.

  Heiße Daten werden mit Ultra-Quick-Compression verarbeitet, um niedrige Latenz zu gewährleisten; warme und kalte Daten nutzen `mzstd` mit hohem Kompressionsverhältnis und unterstützen gemeinsame Wörterbücher. Für typische Daten wie Datenbankzeilen, JSON, Logs und Text kann dadurch in der Regel zusätzlich 50 % bis 75 % Speicher eingespart werden.

- Automatisches Überspringen nicht komprimierbarer Daten:

  Bereits komprimierte Formate wie JPEG, PNG, WebP, MP4, GZIP sowie verschlüsselte Daten mit hoher Entropie werden automatisch erkannt. Wenn die Kompression keinen nennenswerten Effekt bringt, wird die Datei unverändert auf Disk geschrieben – ohne unnötige CPU-Last; auch bei minimalem Kompressionsgewinn wird automatisch der Klartext gespeichert.

- Kumulativer Kosteneffekt:

  Erasure Coding in Kombination mit transparenter Kompression senkt den Festplattenbedarf für gängige Text- und strukturierte Daten gegenüber dem herkömmlichen unkomprimierten Drei-Wege-Replikationsverfahren in der Regel auf ein Viertel bis ein Achstel.

## Online-Hot-Scaling und sanftes Offline-Bringen

- Online-Upgrade neuer Pools (z. B. von `2+1` auf `8+2`):

  Die `K+M`-Schreibkonfiguration bestehender Storage-Pools bleibt auf Disk fixiert – beim Scaling müssen keine alten Platten neu berechnet werden.

  Nachdem das Cluster von kleiner Konfiguration her aufgescaled wurde, werden die neuen Maschinen einfach als neuer Pool mit breiterem, sparsameren Verhältnis (z. B. `8+2`) angelegt. Das System führt eine Vorprüfung durch – alle neuen Nodes online, Plattenanzahl abgestimmt, Adresskonflikte ausgeschlossen – und bringt den Pool anschließend atomar online, ohne jegliche Downtime.

  Jeder Node lauscht im Hintergrund kontinuierlich auf Änderungen der Cluster-Topologie; bei Hinzufügen, Entfernen oder Adresswechsel eines Nodes werden die Verbindungen automatisch per Hot-Refresh aktualisiert – ohne Neustart des Dienstes.

- Gewichtsbasierte Datenlenkung für neue Schreibvorgänge:

  Jeder Pool kann unabhängig in seiner Schreibgewichtung eingestellt werden. Nach dem Online-Bringen eines neuen Pools wird dessen Gewicht erhöht – neue Daten fließen dann automatisch in den sparsameren neuen Pool, während alt Daten im Ursprungspool weiter lesbar bleiben.

- Drosselnde Leerung und sicheres Ausscheiden alter Pools:

  Zum Ausscheiden eines alten `2+1`-Pools oder zur Außerdienststellung alter Maschinen wird das Gewicht des alten Pools auf 0 gesetzt, wodurch der Drain-Modus aktiviert wird.

  Im Hintergrund werden alte Daten mit Drosselung in den neuen Pool migriert – mit Resume-Funktion und Inhaltsvalidierung. Nach dem Umstellen des Indexes werden die alten Daten gelöscht; bei gleichzeitigen Schreibvorgängen wird automatisch ausgewichen. Sobald die Migration abgeschlossen ist, kann der alte Pool sicher in Rente gehen oder die alten Maschinen zurückgewonnen werden.

## Konsensprotokoll und konsistentes Routing

- QuePaxa Witness-Konsens:

  Auf Basis des selbstentwickelten [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) werden Cluster-Mitgliedschaft, Shard-Zuordnung und Failover-Wechsel orchestriert – ohne ein separates Metadata-Cluster zu benötigen.

  Unter Normalbedingungen wird ein Commit in einem einzigen Netzwerk-RTT bestätigt; bei Netzwerkjitter oder Node-Ausfällen schaltet das Protokoll automatisch in einen konvergierenden Modus, um ein Split-Brain zu vermeiden.

- MementoHash Konsistent-Routing:

  Basierend auf [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) werden Shards gleichmäßig auf die Nodes verteilt – ohne die Verwaltung eines sperrigen virtuellen Node-Rings.

  Beim Hinzufügen oder Entfernen von Nodes wird nur der betroffene kleine Datenanteil migriert, was verhindert, dass ein Scaling einen clusterweiten Daten-Umzug auslöst.

## Lokale Verzeichnisse und Rohplatten-Direktschreiben auf Linux

Für Entwicklung und Lightweight-Deployments werden lokale Verzeichnisse direkt gelesen und geschrieben – sofort einsatzbereit.

Linux-Produktionscluster können Rohfestplatten direkt anbinden und das Dateisystem umgehen, um zusätzlichen Overhead zu eliminieren.

## Nächste Schritte

- [Relationale Datenschicht](./db.md): Ein Überblick über die verteilte Key-Value-Engine, die auf der Objektspeicherung aufbaut, die zweite Eben-Cache-Architektur und die PostgreSQL-kompatible Implementierung.
- [Objektspeicher einrichten und deployen](../storage/provision.md): Storage-Pools und Access-Keys konfigurieren.
- [Lese-/Schreibzugriff und Client-Integration](../storage/usage.md): Objekte mit AWS CLI und SDK lesen und schreiben.
- [Online-Scaling und Betrieb](../storage/ops.md): Vorprüfung, neue Pools anbinden, gewichtsbasierte Datenlenkung und alte Pools leeren.
- [Konfigurationsdatei-Referenz](../deploy/config.md): Vollständige Dokumentation der Konfigurationsoptionen für `obj.nt` und `s3.nt`.

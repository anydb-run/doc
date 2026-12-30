# Relationale Datenbankschicht

Auf der Objektspeicherschicht aufbauend: eine verteilte relationale Datenbank mit nativer PostgreSQL-Kompatibilität, die sowohl ein schlankes Single-Node-Setup als auch horizontale Skalierung ermöglicht.

## PostgreSQL-Kompatibilität

- Native Protokoll- und Ökosystemkompatibilität:

  Direkt kompatibel mit dem PostgreSQL-Drahtprotokoll – nahtlose Verbindungen über `psql` und bestehende Treiber aller gängigen Sprachen, ohne dass Geschäftskode umgeschrieben werden muss.

  Vollständige Transaktionen, Query-Optimierung, Online-Tabellenänderungen und logische Replikation; neben dem Betrieb als eigenständige Primärinstanz kann ein bestehender PostgreSQL-Logischer-Replikations-Stream abonniert werden – etwa für Backups, Read-Only-Entlastung oder sanfte Migration.

- Sofort einsetzbare integrierte Erweiterungen:

  Wir haben die folgenden gängigen PostgreSQL-Erweiterungen in Rust neu implementiert und direkt in die Engine integriert – keine externe dynamische Bibliothek nötig, Aktivierung per `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): Vektorspeicherung und Ähnlichkeitssuche für Agent-Memory und semantische Suche.
  - [pg_cron](https://github.com/citusdata/pg_cron): Eingebaute geplante Tasks in der Datenbank, SQL-Ausführung per Standard-Cron-Syntax.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Text-Fuzzy-Matching und Ähnlichkeitssuche auf Trigramm-Basis.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Gängige Funktionen für Hashing, Verschlüsselung und Passworthash.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Erzeugung von UUIDs in gängigen Standardformaten.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Groß- und Kleinschreibung-unabhängiger String-Typ, häufig für E-Mail-Adressen und Benutzernamen.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Entfernung von diakritischen Zeichen in mehrsprachigen Texten für einheitliche Suche.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Berechnung des Editierabstands und der phonetischen Ähnlichkeit von Zeichenketten.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Speicherung leichter Schlüssel-Wert-Paare in einer einzelnen Spalte.

  Zudem unterstützt die Engine nativ Volltextsuche für Chinesisch und weitere Sprachen sowie eine native C-Extension-Kompatibilitysschicht, über die externe PostgreSQL-Erweiterungen nach Bedarf geladen werden können.

## Key-Value-Engine auf Objektspeicherbasis

- Verteilte Engine für Objekt-Speicher (Referenz: [SlateDB](https://github.com/slatedb/slatedb)):

  Klassische Datenbanken schreiben Tabellen und Indizes direkt als Stapel lokaler Dateien – begrenzt durch lokale Kapazität und Anzahl an Dateihandles.

  AnyDB übernimmt den Ansatz von [SlateDB](https://github.com/slatedb/slatedb): Eine verteilte LSM-Engine wird direkt auf der Objektspeicherschicht aufgebaut – Schreibvorgänge landen zunächst im Write-Ahead-Log, danach werden unveränderliche geordnete Daten-Dateien und Versionslisten erstellt, die vollständig in den Objektspeicher abgelegt werden.

  Im Vergleich zu klassischen Drei-Replikat-Verteildatenbanken (drei Replikate, jedes mit redundanter Merge-Operation) erbt die direkte Ablage auf dem Objektspeicher natürliche Fehlerkorrigiercodes und transparente Komprimierung – der Festplattenspeicherbedarf sinkt um über 50 %, und die zusätzlichen Schreib- und Compute-Aufwände durch redundante Merges entfallen.

  Hintergrund-Merge und Garbage Collection der Daten-Dateien müssen nur einmal ausgeführt werden und können an einen separaten Prozess `anydb-compactd` auf kostengünstigen Maschinen ausgelagert werden, der asynchron arbeitet und CPU- und Disk-Bandbreite der Online-Abfragen nicht beansprucht.

- Objektspeicher und Datenbankengine in einem – ohne Remote-Aufruf-Overhead:

  Übliche „Datenbank plus Cloud-Objektspeicher"-Architekturen müssen bei jedem Log-Flush oder Cold-Data-Abfrage über HTTPS auf einen externen S3-Dienst zugreifen – via DNS-Auflösung, TLS-Handshake, Signatur-Authentifizierung und Gateway-Forwarding. Eine einzelne Anfrage dauert typischerweise 10 bis 50 ms, der Long-Tail oft 50 bis über 150 ms, und hochfrequente Schreiblast erzeugt spürbare API-Aufruf-Kosten.

  AnyDB integriert Objektspeicher und Datenbankengine in einem System und umgeht die externe S3-Gateway-Chain komplett:

  Auf Single-Node- oder Compute-Storage-Ko-Location-Nodes ruft die Datenbankengine die Objektspeicherschicht im selben Prozess direkt auf – null Netzwerk-Serialisierungs-Overhead, direkter lokaler NVMe-Zugriff, Roundtrip-Latenz im Bereich von 0,1 bis 0,5 ms.

  In Multi-Node-Clustern kommunizieren Knoten – auch bei Cross-Node-Read/Write – über eine leichte QUIC-Binär-Langverbindung (im Intranet standardmäßig unverschlüsselte Direktübertragung mit CRC32C-Prüfsumme, im WAN optional mit bidirektionaler TLS-Verschlüsselung und Authentifizierung); im LAN liegt die Roundtrip-Zeit typischerweise bei 0,5 bis 2 ms.

  Insgesamt senkt AnyDB gegenüber Architekturen mit externem Cloud-Objektspeicher die Latenz auf den beiden Kernpfaden – synchroner Transaktionslog-Flush und Cold-Query-Abfrage – üblicherweise um das 10- bis 50-Fache (von Dutzenden Millisekunden auf Sub-Milli- oder 1–2 ms) und eliminiert vollständig die pro-Aufruf-Kosten eines externen Objektspeichers.

  Im 8-Core-YCSB-Benchtest: mediane End-to-End-SQL-Punkt-Query-Latenz ca. 0,13 ms, mediane Latenz unter Mixed-Read-Write-Last ca. 0,86 ms – insgesamt auf einem Niveau lokaler Datenbanken.

## Zwei-Stufen-Hybrid-Cache und On-Demand-Cold-Read

- Zwei-Stufen-Hybrid-Cache aus RAM und lokalem Disk (Referenz: [foyer](https://github.com/foyer-rs/foyer)):

  Um die niedrigen Kosten und die unendliche Kapazität des Objektspeichers mit der niedrigen Latenz einer lokalen Datenbank zu verbinden, implementiert die Engine einen per-Core-lock-freien Zwei-Stufen-Hybrid-Cache, angelehnt an [foyer](https://github.com/foyer-rs/foyer).

  Die erste Stufe nutzt einen in-Memory-`S3-FIFO`-Cache, die zweite einen lokalen NVMe-Zonen-Disk-Cache; ein Frequenzfilter stellt sicher, dass nur wiederholt zugriffene Hot-Datenblöcke auf den Disk gemigrated werden, damit gelegentliche große Tabellenscans den Hot-Cache nicht leeren.

  Konkurrente Cache-Miss-Anfragen für denselben Datenblock werden automatisch gemerged und dedupliziert, um Cache-Sturm bei Hot-Item-Invalidierung zu verhindern.

- Feingranulares On-Demand-Cold-Read:

  Bei einem Cache-Miss in einer Cold-Query muss nicht die gesamte Daten-Datei heruntergeladen werden.

  Punkt-Queries ziehen per Standard 16-kB-Datenblöcke (konfigurierbar 4–64 kB) als exakten Bereich; beim ersten Lesen des Cold-File-Rands werden Index und Filter in einem 64-kB-Block zusammengezogen nachgeladen.

  Rangescans fassen benachbarte Blöcke automatisch zu einem maximalen 1-MB-Kontinuierlichen-Lese zusammen, was Cold-Start-Latenz und sequenziellen Throughput ausbalanciert.

## Stateless-Compute und Persistenzgarantie

- Die Rechenebene ist zustandslos – jederzeit skalierbar, Ausfälle ohne Belastung:

  Das SQL-Gateway, das für Verbindungen und Abfrageausführung zuständig ist, ist vollständig zustandslos. Es speichert keine persistenten Daten lokal und kann je nach Verkehrsaufkommen jederzeit Knoten hinzufügen oder entfernen.

  Auch die Key-Value-Rechenknoten, die Lese- und Schreibvorgänge auf Shards abwickeln, hängen nicht von lokalen Festplatten für die Speicherung autoritativer Daten ab: Der Schreibpuffer im Arbeitsspeicher und der zweistufige Cache sind lediglich beschleunigende Ebenen, die jederzeit verworfen werden können. Die Knoten bedienen Shards ausschließlich über exklusive Rechte mit Leasing-Laufzeit.

  Wenn ein Rechenknoten unerwartet den Strom verliert, gestoppt oder direkt offline genommen wird, sind weder manuelle Rettungsmaßnahmen noch das Kopieren lokaler Festplatten erforderlich.

  Nach Ablauf des Leases des alten Knotens (Standard: 15 Sekunden, nach Bedarf konfigurierbar) oder nach einer geplanten Herunterfahrungsübergabe übernehmen andere Knoten im Cluster automatisch die Shards: Zuerst wird auf der Objektspeicherebene atomar eine Epoch-Zahl erhöht, um eine Fence-Barriere aufzurichten und verzögerte Schreibvorgänge des alten Knotens direkt abzulehnen, um einen Split-Brain zu verhindern. Anschließend wird die neueste Manifestliste aus dem Objektspeicher geladen und das noch nicht geflushte Log replayt, sodass der Dienst schnell wiederhergestellt ist.

- Persistenzgarantie (null Datenverlust bei bestätigten Transaktionen):

  Alle Transaktionsbestätigungen in der relationalen Datenbank – ob Einzel-Shard oder Cross-Shard – müssen zwingend den synchronen Group-Commit-Pfad durchlaufen: Die Write-Ahead-Logs (WAL) mehrerer paralleler Transaktionen werden gebündelt; erst nach der persistenten Speicherung in der Objektspeicherebene und dem Erhalt der Bestätigung wird dem Client der erfolgreiche Commit zurückgegeben.

  In einem Multi-Node-Cluster werden die Logs redundant auf mehreren Maschinen persistiert. Sobald der Client `COMMIT` erfolgreich erhalten hat, gehen bereits bestätigte Daten selbst dann nicht verloren, wenn der Rechenknoten im nächsten Millisekunde den Strom verliert (null Datenverlust). Nicht bestätigte Transaktionen werden nach der Fehlerbehebung automatisch zurückgerollt.

  Die zugrunde liegende Key-Value-Engine bietet zudem einen optionalen asynchronen Batch-Write-Modus für Caching-Szenarien, die ein sehr kurzes Datenverlustfenster tolerieren und maximale Durchsatzpriorität setzen. Standard-SQL-Transaktionen garantieren hingegen strikt eine synchrone Festplattenschreibung.

## Implementierung verteilter Transaktionen

- Zentralelose Zeitstempelung und Multi-Version-Snapshots:

  AnyDB ist nicht von einem zentralen Zeitstempelserver abhängig, wodurch zentrale Engpässe und zusätzliche Hin- und Rückwege zur Zeitstempelbeschaffung zwischen Knoten vermieden werden.

  Jeder Knoten verwendet eine hybride logische Uhr (HLC), um global monoton steigende Versionszeitstempel zu erzeugen. Alle Daten werden als Multi-Version nach Key und Zeitstempel gespeichert. Lesezugriffe lesen direkt die entsprechende Snapshot-Version, sodass Lese- und Schreibvorgänge einander nicht blockieren.

- Lokaler Schreibpuffer und leichte Savepoints:

  Änderungen während der Transaktionsausführung werden zunächst in einem lokalen Overlay zwischengespeichert und verfälschen vor dem Commit den zugrunde liegenden Speicher nicht.

  Verschachtelte `SAVEPOINT`-Anweisungen und lokale Rollbacks heben nur die Änderungen des jeweiligen Untertransaktionsbereichs auf. Der Aufwand steht im direkten Verhältnis zur Änderungsmenge der Untertransaktion, was sich für komplexe Geschäftslogik und Fehlerbehandlung eignet.

- Koordinationsfreier Expresspfad für Einzel-Shards:

  Die überwiegende Mehrheit der Einzel-Datenbank- oder Einzel-Shard-Transaktionen benötigt keinen komplexen Two-Phase-Commit.

  Fallen beim Commit alle Änderungen in denselben Shard, prüft die Engine innerhalb des Shards nacheinander Schreibkonflikte und Vorbedingungen. Ein einziger synchroner Group-Commit schreibt die Änderungen in das Log, wodurch sie atomar wirksam werden – ohne zusätzliche Transaktionszustandsdatensätze und ohne Koordinationsaufwand über Knotengrenzen hinweg.

- Two-Phase-Commit für Cross-Shard nach Bedarf:

  Wenn eine Transaktion mehrere Shards gleichzeitig ändert, wird automatisch auf einen Two-Phase-Commit mit dem Primärschlüssel als einzigem atomarem Commit-Punkt umgestellt:

  Phase 1 (Prepare): Parallel werden auf allen beteiligten Shards persistente Intent-Locks (mit Primärschlüssel-Position und Ablaufzeit) sowie ausstehende Datensätze geschrieben und synchron auf die Festplatte persistiert. Stellt ein Shard einen Konflikt fest, wird der Vorgang sofort abgebrochen und die Intent-Locks bereinigt.

  Phase 2 (Atomarer Commit über den Primärschlüssel): Im Shard des Primärschlüssels werden der bestätigte Zustand und der Commit-Zeitstempel geschrieben und synchron auf die Festplatte persistiert. Gelingt dieser Schritt, gilt die gesamte verteilte Transaktion als atomar wirksam. Selbst wenn der Koordinierungsknoten in diesem Moment abstürzt, werden nachfolgende Anfragen, die verbleibende Intent-Locks erkennen, automatisch den Primärschlüsselstatus abfragen und den Commit fortsetzen oder abgelaufene Locks bereinigen.

  Phase 3 (Aktivierung auf den Sekundär-Shards): Parallel werden die Intent-Locks auf den übrigen beteiligten Shards in offizielle Datenversionen umgewandelt und die Lock-Einträge bereinigt.

- Vollständige Isolationsebenen und pessimistische Zeilenlocks:

  Nativ unterstützt werden die PostgreSQL-Standardisierungen `READ COMMITTED` (Standard; jede Anweisung liest den neuesten bestätigten Snapshot), `REPEATABLE READ` (Transaktions-spezifische Snapshot-Isolation) sowie die verteilte `SERIALIZABLE`-Isolation (beim Commit werden die gelesene Menge und die Prädikat-Epoche geprüft, um Write Skew zu verhindern).

  Gleichzeitig werden pessimistische Zeilenlocks mit `SELECT ... FOR UPDATE` und `FOR SHARE` unterstützt. Bei stark umkämpften Hotspot-Zeilen werden Aktualisierungen direkt in eine Warteschlange für das Sperren gestellt, was leere Optimistic-Retry-Zyklen vermeidet.

## Unbegrenzte Datenbanken und Tabellen

Beim nativen PostgreSQL müssen für jede neue Datenbank oder Tabelle im Dateisystem ein neues Verzeichnis, mehrere physische Dateien und eine Kopie der Systemkataloge angelegt werden. Dies belegt mehrere MB Festplattenspeicher sowie erheblichen Resident-Arbeitsspeicher und Dateideskriptoren. Bei Zehntausenden von Objekten wird ein Knoten überlastet.

In AnyDB sind Organisation, Datenbank und Tabelle lediglich leichte, nummerierte Präfixe innerhalb eines einheitlichen, geordneten Schlüsselraums. Alle Zeilendaten, Indizes und Systemkataloge werden in einer einheitlichen Key-Value-Kodierung gespeichert.

Beim Erstellen von Datenbanken und Tabellen werden keine physischen Dateien angelegt und keine eigenen Prozesse oder festen Speicherbereiche zugewiesen: Eine neue leere Organisation oder Datenbank fügt auf der Festplatte lediglich ca. 1 KB Metadaten hinzu; eine neue leere Tabelle fügt nur einige hundert Bytes an Schema-Metadaten hinzu.

Laufzeit-Metadaten und Datenblöcke werden bei Bedarf geladen und bei Inaktivität automatisch aus dem Speicher entfernt. Selbst wenn Millionen von Agenten im Cluster Datenbanken und Tabellen erstellt haben, die über lange Zeit inaktiv bleiben, ist der Speicherbedarf bei fehlenden Anfragen nahezu null. Bei eingehenden Anfragen wird sofort reagiert, und bei stark steigender Auslastung skaliert derselbe zugrunde liegende Sharding-Mechanismus automatisch horizontal.

## Langfristige Roadmap

Zukünftig werden auf derselben Basis auch die Protokolle von Valkey, MariaDB und Oracle unterstützt.

Es geht nicht darum, einfach mehrere Datenbanken in denselben Prozess zu packen, sondern um eine Entkopplungsarchitektur im Kern:

- Entkopplung von Protokoll und Speicher-/Ausführungsschicht:

  Objektspeicher, verteilte Transaktions-Key-Value-Engine, Indizes, Volltextsuche sowie der generische SQL-Query-Planner und -Executor sind vollständig von den konkreten Datenbank-Drahtprotokollen entkoppelt.

  Zur Anbindung eines neuen Datenbankprotokolls genügt die Implementierung des jeweiligen Netzprotokolls und der Syntax-Dialekt-Anpassung; der bewährte Speicher- und Ausführungskern wird direkt wiederverwendet.

- Einheitliche Multi-Tenant- und Schlüsselraum-Isolation:

  Netzwerk-Listening, Organisationsisolierung, Berechtigungsprüfung und Echtzeit-Verbrauchs messung wurden von Beginn an nach Engine-Typ abstrahiert. Verschiedene Protokolle speichern ihre Daten unter unabhängigen Schlüsselraum-Präfixen, ohne sich gegenseitig zu beeinflussen.

  Auch bei der Aktivierung mehrerer Datenbankprotokolle muss lediglich ein gemeinsamer Speichercluster und ein einheitliches Betriebssystem gepflegt werden – keine separate Bereitstellung und Sicherung pro Datenbank erforderlich.

## Nächsteschritte

- [Function Runtime und Extension Services](./runtime.md): Serverlose Funktionen im selben Prozess, geplante Tasks und Web-Backend-Infrastruktur im Überblick.
- [PostgreSQL Provisionierung und Berechtigungen](../pg/provision.md): Organisation, Datenbanken und Rollen erstellen sowie Built-in-Extensions aktivieren.
- [Verbindung und tägliche Nutzung](../pg/usage.md): `psql`, Language-Drivers, Vector Search, geplante Tasks und Rechnungsabfrage nutzen.
- [Produktions-Cluster](../deploy/cluster.md): Drei-Knoten-High-Availability- oder Storage-Compute-Separation-Cluster bereitstellen.

<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="AnyDB verteilte Datenbank jetzt ausprobieren" />
    </picture>
  </a>
</p>

# AnyDB

In der KI-Ära wechseln die Hauptnutzer von Datenbanken vom Menschen zum Agenten.

Ein Dialog, eine Aufgabe, eine App-Generierung – Datenbanken werden jederzeit erstellt und wachsen kontinuierlich.

Dieses neue Paradigma unendlicher Datenbanken durchbricht die traditionelle Datenbankarchitektur:

- Überforderung durch Massen an Mikrodatenbanken:

  Traditionelle Datenbanken vergeben pro Instanz Prozesse, Shared Memory und Verbindungspools – selbst im Leerlauf binden sie erheblichen Speicher.

  Angesichts endloser Mikrodatabanken, die jederzeit angelegt und lange inaktiv bleiben, rechnet sich weder Hardware noch Abrechnung.

- Hohe Betriebskomplexität:

  Mit sinkenden Entwicklungskosten wird „eine Website mit einem Satz erstellen" zur Normalität.

  Umgebungen für Agenten einrichten und Schlüssel konfigurieren werden zur neuen Betriebskostenstelle.

  Datenbanken, Object Storage, Domains, Zertifikate, E-Mail und Cron-Jobs – und so weiter.

  Zahlreiche eigenständige Services, hohe Wartungskosten.

- Beginzte Skalierbarkeit:

  Lösungen wie [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) basieren auf SQLite und Object Storage: zwar leichtgewichtig im Start, doch die Kapazitätsgrenze pro Datenbank liegt bei nur 10 GB, und Schreibvorgänge sind auf eine serielle Single-Point-Verarbeitung beschränkt.

  Sobald die Traffic- und Datenaufkommen einer spontan erstellten App explodieren, stößt man schnell an die architektonischen Grenzen für Kapazität und Durchsatz.

Eine neue Ära braucht eine neue Architektur.

AnyDB wurde genau dafür geschaffen – von Grund auf in Rust entwickelt.

## Technische Architektur

AnyDB = Object Storage + Datenbank + Serverless-Funktions-Runzeit + Cron-Jobs + Mailserver + automatische Zertifikatsanforderung + Domain-Resolution + …

### Object-Storage-Schicht

Die Object-Storage-Schicht ist das persistente Fundament des gesamten Systems. Sie nutzt ein Peer-to-Peer-Design und erreicht Konsens ohne externe Dienste. Daten werden per Erasure Coding und schichtbasierter transparenter Kompression gespeichert; Online-Hot-Scaling ohne Downtime wird unterstützt.

#### S3-Protokollkompatibilität

- Standard-Schnittstellen out of the box:

  Nach außen nativ S3-kompatibel: signierte Authentifizierung, Multipart-Upload, Versionierung, serverseitige Verschlüsselung, Access-Policies, CORS-Konfiguration und automatisches Lifecycle-Expiring.

  Bestehende S3-Client-Bibliotheken und Tools in jeder Sprache können ohne Anpassungen direkt angeschlossen werden.

- Integrierte Optimierung für große und kleine Objekte:

  Kleine Objekte werden vor dem Schreiben automatisch gebündelt, um eine Index-Explosion durch Millionen von Mini-Dateien zu vermeiden; große Objekte werden streamend gelesen und geschrieben, ohne die gesamte Datei im RAM zu cachen.

  Metadaten von Buckets und Objekten werden über die verteilte Key-Value-Schicht abgelegt; die eigentlichen Datenblöcke landen direkt in der Object-Storage-Schicht.

#### Erasure-Coding-Speicher

- Flexible Konfiguration je nach Cluster-Größe:

  Erasure Coding teilt eine Dateneinheit in `K` Datenblöcke auf und berechnet daraus `M` Paritätsblöcke – insgesamt `K+M` Shards, die auf verschiedenen Knoten oder Festplatten verteilt werden.

  Ob Daten- oder Paritätsblöcke beschädigt sind – solange höchstens `M` Blöcke gleichzeitig ausfallen, lässt sich die ursprüngliche Datenmenge aus je K beliebigen verbleibenden Shards vollständig rekonstruieren.

  Beispiel: `2+1` ergibt 3 Shards – fällt einer aus, reichen die übrigen 2 zur vollständigen Wiederherstellung. `4+2` ergibt 6 Shards – selbst bei 2 gleichzeitigen Ausfällen bleibt eine lückenlose Rekonstruktion möglich.

  Einzelknoten-Standard: Direktschreibung (`1+0`), keine zusätzliche Redundanz.

  Je mehr Knoten im Cluster, desto effizienter wird die Paritätsverteilung auf Datenblöcke – die Kosten pro effizient nutzbarem Speicher sinken.

  Ein 3-Knoten-Mikrocluster kann `2+1` verwenden – nur 1,5× Speicherbedarf, 50 % weniger Festplatten als bei Tripelredundanz. Ab 6 Datenträgern passt `4+2`: bei gleichem 1,5×-Faktor toleriert es 2 gleichzeitige Plattenausfälle. Ab 10 Datenträgern erlaubt der Groß-Cluster `8+2` oder `16+4` – nur 1,25× Speicher, über 58 % Festplatteneinsparung gegenüber Tripelredundanz.

- Slow-Disk-Skip und paralleles Lesen:

  Das System überwacht in Echtzeit den Zustand jeder Festplatte und umgeht automatisch langsame oder defekte Medien.

  Beim Lesen werden mehrere Platten parallel abgefragt; sobald `K` Shards gesammelt sind, wird die Datenmenge sofort reassembliert – eine einzelne langsame Platte bremst die Gesamtantwort nicht aus.

- Hintergrund-Selbstheilung und automatisches Ausweichen:

  Im Hintergrund werden beschädigte oder fehlende Daten-Shards regelmäßig geprüft und repariert.

  Wird ein intensiver Online-Lese-/Schreibbetrieb erkannt, drosselt der Heilungs-Job automatisch seine Geschwindigkeit, um die Produktionsbandbreite nicht zu blockieren.

#### Schichtbasierte transparente Kompression

- Kompression nach Daten-Temperatur:

  In der Basisschicht sind `mzstd` (Zstandard) und LZ4 integriert – beide in reinem Rust implementiert.

  Heiße Daten werden mit extrem schneller Kompression behandelt, um Latenz niedrig zu halten; laue und kalte Daten gehen über `mzstd` mit hohem Kompressionsverhältnis und Shared-Dictionary-Unterstützung. Bei typischen Daten wie Datenbankrecords, JSON, Logs und Text lässt sich üblicherweise zusätzlich 50–75 % Speicher einsparen.

- Inkompressibles Datenmaterial wird automatisch übersprungen:

  Bereits komprimierte Formate wie JPEG, PNG, WebP, MP4, GZIP sowie verschlüsselte hochentropige Daten werden automatisch erkannt und unverändert gespeichert – ohne unnötige CPU-Last. Auch bei minimalem Kompressionsgewinn wird automatisch das Original abgelegt.

- Kombinierte Kostensenkung:

  Erasure Coding kombiniert mit transparenter Kompression reduziert den Festplattenbedarf für üblichen Text und strukturierte Daten gegenüber dem unkomprimierten Tripelredundanz-Standard auf ein Viertel bis ein Achtel.

#### Online-Hot-Scaling und Graceful Decommissioning

- Online-Upgrade neuer Pools (z. B. von `2+1` auf `8+2`):

  Die `K+M`-Konfiguration bestehender Pools ist auf Platte fixiert – beim Skalieren muss kein alter Datenträger aufgerissen und neu berechnet werden.

  Nach der Erweiterung des Clusters werden neue Maschinen mit einem platzsparenden Verhältnis (z. B. `8+2`) als neuer Pool registriert. Nach einer Pre-Check-Phase (alle Knoten online, Datenträgeranzahl korrekt, keine Adresskonflikte) erfolgt der atomare Go-Live – ganz ohne Downtime.

  Jeder Knoten beobachtet im Hintergrund kontinuierlich Topologieänderungen; bei Hinzufügen, Entfernen oder Adresswechsel eines Knotens werden Verbindungen automatisch hot-reloaded – kein Neustart der Dienste nötig.

- Gewichtsbasierte Neudaten-Steuerung:

  Jeder Pool verfügt über ein unabhängig einstellbares Schreibgewicht. Nach dem Onboarding eines neuen Pools wird dessen Gewicht erhöht, sodass Neudaten automatisch in den sparsameren Pool fließen; Altdaten verbleiben im bisherigen Pool und werden wie gewohnt gelesen.

- Limitiertes Drainage und sicheres Decommissioning alter Pools:

  Zum Zurückziehen eines alten `2+1`-Pools oder Alt-Hardware das Gewicht auf 0 setzen – der Pool wechselt in den Drainage-Modus.

  Im Hintergrund wird Altdaten limitiert in den neuen Pool migriert – mit Resume-fähigkeit und Content-Verifikation. Erst nach dem Index-Switch werden die alten Daten entfernt; bei gleichzeitigem Schreibbetrieb wird automatisch pausiert. Nach vollständiger Migration kann der alte Pool sicher decommissioned oder die Hardware zurückgeführt werden.

#### Konsensprotokoll und konsistente Routierung

- QuePaxa Witness-Konsens:

  Auf Basis des selbstentwickelten [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) werden Clustermitgliedschaft, Shard-Zuordnung und Primary-/Replica-Übergänge verwaltet – ohne einen separaten Metadaten-Cluster.

  Im Normalfall bestätigt eine einzige Round-Trip-Zeit die COMMIT; bei Netzstößen oder Knotenausfällen konvergiert das System automatisch, um Split-Brain zu vermeiden.

- MementoHash-konsistente Routierung:

  Über [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) werden Shards gleichmäßig auf die Knoten gemappt – ohne ein sperriges Virtual-Node-Ring-Verwaltungssystem.

  Beim Hinzufügen oder Entfernen eines Knotens wird nur der betroffene kleine Datensegment migriert – keine flächendeckende Neuverteilung beim Skalieren.

#### Lokales Verzeichnis und Linux-Roh-LUN-Direktschreibung

Für Entwicklung und Lightweight-Deployments: direkter Lese-/Schreibzugriff auf ein lokales Verzeichnis, sofort einsatzbereit.

Linux-Produktionscluster können rohe Festplatten direkt anbinden und das Dateisystem umgehen, um zusätzlichen Overhead zu vermeiden.

### Schicht der relationalen Datenbank

Aufbauend auf der Objektspeicherschicht wird eine verteilte relationale Datenbank mit nativer PostgreSQL-Kompatibilität realisiert, die sowohl die Leichtgewichtigkeit auf Einzelknoten als auch horizontale Skalierung berücksichtigt.

#### PostgreSQL-kompatibel

- Natives Protokoll und Ökosystem-Kompatibilität:

  Direkte Kompatibilität mit dem PostgreSQL-Wire-Protokoll: Bestehende Treiber in `psql` und allen Programmiersprachen verbinden sich nahtlos – ohne dass Anwendungscode umgeschrieben werden muss.

  Vollständige Transaktionsverarbeitung, Query-Optimierung, Online-Schemaänderungen und logische Replikation werden unterstützt. Neben dem Betrieb als eigenständige Primary-Instanz kann ein bestehender PostgreSQL-Logischer-Replikations-Stream abonniert werden – für Backups, Read-only-Offloading oder nahtlose Migrationen.

- Out-of-the-box integrierte Erweiterungen:

  Die folgenden gängigen PostgreSQL-Erweiterungen wurden in Rust neu implementiert und sind direkt in der Engine eingebettet – keine externe dynamische Bibliothek nötig. Aktivierung erfolgt per `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): Vektorspeicherung und Similaritätsrecherche für Agenten-Memory und semantische Suche.
  - [pg_cron](https://github.com/citusdata/pg_cron): In die Datenbank integrierte geplante Tasks – SQL per Standard-Cron-Syntax regelmäßig ausführen.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Trigrammbasiertes Fuzzy-Matching und Similaritätsrecherche für Text.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Gebräuchliche Hash-, Verschlüsselungs- und Kryptografie-Digest-Funktionen.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Erzeugt global eindeutige UUIDs in mehreren Standardformaten.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Groß- und Kleinschreibung ignorierender Zeichentyp – häufig für E-Mail-Adressen und Benutzerkonten.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Entfernt diakritische Zeichen in mehreren Sprachen für eine einheitliche Suche.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Berechnet Editierdistanz und phonetische Ähnlichkeit von Zeichenketten.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Speichert leichte Schlüssel-Wert-Mengen innerhalb einer einzelnen Spalte.

  Darüber hinaus unterstützt die Engine nativ die Volltextsuche für Chinesisch und weitere Sprachen. Eine native C-Extension-Kompatibilitätsschicht ermöglicht das Laden externer PostgreSQL-Erweiterungen nach Bedarf.

#### Key-Value-Engine auf Objektspeicherbasis

- Verteilte Engine für Objektspeicher (siehe [SlateDB](https://github.com/slatedb/slatedb)):

  Konventionelle Datenbanken schreiben Tabellen und Indizes direkt als lokale Dateien – begrenzt durch die Kapazität eines Einzelknotens und die Anzahl verfügbarer Datei-Handles.

  AnyDB folgt dem Ansatz von [SlateDB](https://github.com/slatedb/slatedb) und realisiert eine verteilte LSM-Engine direkt auf der Objektspeicherschicht: Schreibvorgänge werden zunächst in einem Pre-Write-Log protokolliert; nach dem Flush entstehen unveränderliche, sortierte Daten- und Versionsdateien, die vollständig in den Objektspeicher persistiert werden.

  Im Vergleich zu klassischen verteilten Datenbanken mit Dreifachreplikation (drei Replikate, jeweils mit eigenem Merge-Vorgang) profitieren Schreibvorgänge direkt auf dem Objektspeicher nativ von Erasure-Coding und transparenter Kompression – der Festplattenbedarf sinkt um mehr als die Hälfte, und die durch Mehrfach-Kompaktierung entstehenden zusätzlichen Schreibvorgänge sowie Rechenaufwand entfallen.

  Hintergrund-Kompaktion und Garbage-Collection der Daten-Dateien werden nur einmalig ausgeführt und können asynchron in einen separaten Prozess `anydb-compactd` ausgelagert werden, der auf kostengünstigen Maschinen läuft – ohne die CPU- oder Festplatten-Bandbreite der Online-Abfragen zu beeinträchtigen.

- Fusion von Objektspeicher und Datenbank-Engine – Wegfall von Remote-Call-Overhead:

  Bei gängigen „Datenbank plus Cloud-Objektspeicher"-Architekturen muss jeder Log-Write oder jede Kalt-Anfrage einen HTTPS-Aufruf an einen externen S3-Dienst ausführen – inklusive DNS-Auflösung, TLS-Handshake, Signatur-Authentifizierung und Gateway-Forwarding. Eine einzelne Anfrage benötigt typischerweise 10 bis 50 ms, der Long-Tail reicht oft über 50 bis 150 ms hinaus, und hohe Schreibfrequenzen erzeugen erhebliche API-Abrechnungsvolumina.

  AnyDB integriert Objektspeicher und Datenbank-Engine in ein einheitliches System und eliminiert die externe S3-Gateway-Kette vollständig:

  Auf Einzelknoten oder co-lokaliserten Storage-Compute-Nodes ruft die Datenbank-Engine innerhalb desselben Prozesses direkt die Objektspeicherschicht auf – null Netzwerk-Serialisierungs-Overhead, direkter lokaler NVMe-Zugriff, Round-Trip im Bereich von 0,1 bis 0,5 ms.

  In Multi-Knoten-Clustern kommunizieren Knoten auch bei Cross-Node-Reads und Writes über lightweight QUIC-basierte Binär-Long-Live-Verbindungen (im Intranet standardmäßig unverschlüsselte Direct-Transfer mit CRC32C-Prüfsumme, im öffentlichen Netz optional bidirektionale TLS-Authentifizierung); die Round-Trip-Zeit im LAN liegt typischerweise bei 0,5 bis 2 ms.

  Insgesamt kann AnyDB gegenüber einer Architektur mit externem Cloud-Objektspeicher die Latenz auf den beiden Kernpfaden – synchrone WAL-Persistierung und Kalt-Anfrage-Backfill – typischerweise um das 10- bis 50-Fache reduzieren (von einigen Dutzend ms auf sub-Millisecond bzw. 1 bis 2 ms) und die pro-Request-Gebühren für den externen Objektspeicher vollständig eliminieren.

  In der 8-Kern-YCSB-Benchmark-Messung beträgt die End-to-End-SQL-Point-Query-Median-Latenz ca. 0,13 ms; die gemischte Read-Write-Last liegt bei ca. 0,86 ms Median – die Gesamtantwort reagiert damit nahezu auf dem Niveau einer lokalen Datenbank.

#### Zweistufige Hybrid-Cache mit On-Demand-Kalt-Lesung

- Zweistufige Hybrid-Cache aus RAM und lokalem NVMe (siehe [foyer](https://github.com/foyer-rs/foyer)):

  Um sowohl die niedrigen Kosten und die unbeschränkte Kapazität des Objektspeichers als auch die geringe Latenz einer lokalen Datenbank zu vereinen, implementiert die Engine auf Basis von [foyer](https://github.com/foyer-rs/foyer) einen lockfreien, zweistufigen Hybrid-Cache pro Kern.

  Die erste Stufe nutzt einen in-RAM-`S3-FIFO`-Cache, die zweite Stufe einen lokalen NVMe-Partition-Cache. Ein Frequenzfilter lässt nur wiederholt aufgerufene Hot-Data-Blöcke auf die Platte schreiben, sodass gelegentliche Große-Tabellen-Scans den Hot-Cache nicht aushöhlen.

  Gleichzeitige Backfill-Anfragen für denselben Datenblock werden automatisch zusammengeführt und dedupliziert, um Cache-Through-Spitzen bei Hot-Key-Invalidierung zu verhindern.

- Feingranulare On-Demand-Kalt-Lesung:

  Bei einem Cache-Miss einer Kalt-Anfrage muss die gesamte Daten-Datei nicht heruntergeladen werden.

  Point-Queries laden exakte Bereiche in der Standard-Blockgröße von 16 KB (einstellbar zwischen 4 und 64 KB); beim ersten Zugriff auf den Tail einer Kalt-Datei werden Index und Filter in einer einzigen 64-KB-Übertragung nachgeladen.

  Beim Bereichslesen werden benachbarte Blöcke automatisch zu zusammenhängenden Lesevorgängen von bis zu 1 MB zusammengefasst, um sowohl die Kaltstartlatenz als auch den sequenziellen Durchsatz zu berücksichtigen.

#### Zustandslose Berechnung und Persistenzgarantie

- Die Berechnungsschicht ist zustandslos und kann jederzeit skaliert werden – auch bei Ausfällen ohne Belastung:

  Das SQL-Gateway, das für Verbindungen und Abfrageausführung zuständig ist, ist vollständig zustandslos, speichert lokal keinerlei persistente Daten und kann je nach Verkehrsaufkommen jederzeit Knoten hinzufügen oder entfernen.

  Auch die Key-Value-Berechnungsknoten, die Lese- und Schreibvorgänge auf Shards übernehmen, sind nicht auf lokale Festplatten angewiesen, um autoritative Daten zu speichern: Der Speicher-Schreibpuffer und der zweistufige Cache sind lediglich als jederzeit verwerfbare Beschleunigungsschichten konzipiert. Die Knoten verwalten Shards ausschließlich über exklusive Rechte mit Lease-Zeit.

  Falls ein Berechnungsknoten unerwartet den Strom verliert, beendet oder direkt offline genommen wird, sind weder manuelle Rettungsmaßnahmen noch das Kopieren lokaler Festplatten erforderlich.

  Nach Ablauf des Leases des alten Knotens (standardmäßig 15 Sekunden, nach Bedarf konfigurierbar) oder nach dessen freiwilliger Übergabe übernimmt automatisch ein anderer Knoten im Cluster den Shard: Zuerst wird auf der Objektspeicherebene die Epoch-Zahl atomar inkrementiert, um eine Barriere zu errichten und mögliche verzögerte Schreibvorgänge des alten Knotens direkt abzulehnen, um einen Split-Brain zu verhindern; anschließend wird die aktuellste Liste aus dem Objektspeicher gelesen und die noch nicht auf die Festplatte geschriebene Protokolldatei erneut abgespielt, sodass der Dienst schnell wiederhergestellt wird.

- Persistenzgarantie (null Datenverlust bei bestätigten Transaktionen):

  Alle Transaktionsbestätigungen in der relationalen Datenbank – unabhängig davon, ob sie sich auf einen einzelnen Shard oder mehrere Shards erstrecken – müssen zwingend den synchronen Group-Commit-Pfad durchlaufen: Die Pre-Write-Logs mehrerer gleichzeitiger Transaktionen werden zu Batches gebündelt. Erst nachdem sie dauerhaft in der Objektspeicherebene geschrieben und die Bestätigung erhalten wurde, wird dem Client die erfolgreiche Bestätigung zurückgegeben.

  In einem Multi-Knoten-Cluster werden die Logs auf mehreren Maschinen redundant gespeichert. Sobald der Client die erfolgreiche Bestätigung für `COMMIT` erhalten hat, gehen die bereits bestätigten Daten selbst dann nicht verloren, wenn der Berechnungsknoten im nächsten Millisekunden den Strom verliert (null Datenverlust). Nicht bestätigte Transaktionen werden nach der Fehlerbehebung automatisch zurückgerollt.

  Die zugrunde liegende Key-Value-Engine bietet zudem optional einen asynchronen Batch-Write-Modus, der für Caching-Szenarien mit extrem kurzem Datenverlustfenster und maximalem Durchsatz nach Bedarf genutzt werden kann. Standardmäßig garantieren SQL-Transaktionen jedoch strikt den synchronen Schreibvorgang auf die Festplatte.

#### Implementierung verteilter Transaktionen

- Zentrallose Zeitgebung und Mehrversionssnapshots:

  AnyDB ist nicht auf einen zentralen Zeitgebungsserver angewiesen, wodurch zentrale Single-Point-of-Failure-Engpässe und zusätzliche Hin- und Rückwege für die Zeitstempelabrufung zwischen Knoten vermieden werden.

  Jeder Knoten verwendet eine hybride logische Uhr (HLC), um global monotone Versionszeitstempel zu erzeugen. Alle Daten werden mit Key und Zeitstempel in mehreren Versionen gespeichert. Lesezugriffe lesen direkt die entsprechende Snapshot-Version, sodass Lese- und Schreibvorgänge sich nicht gegenseitig blockieren.

- Lokaler Schreibpuffer und leichte Savepoints:

  Änderungen während der Transaktionsausführung werden zunächst in einer lokalen Overlay-Schicht gepuffert und verfälschen vor der Bestätigung nicht den zugrunde liegenden Speicher.

  Verschachtelte `SAVEPOINT`-Anweisungen und lokale Rollbacks heben nur die Änderungen des jeweiligen Teiltransaktionsbereichs auf. Der Aufwand ist proportional zum Umfang der Änderungen der Teiltransaktion, was sich für komplexe Geschäftslogik und Fehlerbehandlung eignet.

- Schneller Pfad ohne Koordination bei einzelnen Shards:

  Die überwiegende Mehrheit der Transaktionen auf einer einzelnen Datenbank oder einem einzelnen Shard benötigt keinen komplexen Two-Phase-Commit.

  Wenn bei der Bestätigung alle Änderungen auf denselben Shard entfallen, prüft die Engine innerhalb des Shards nacheinander Schreibkonflikte und Vorbedingungen. Durch einen einzigen synchronen Group-Commit wird die Änderung atomar wirksam – ohne zusätzliche Transaktionszustandsaufzeichnungen und ohne Koordinationsaufwand zwischen Knoten.

- Two-Phase-Commit bei mehreren Shards nach Bedarf:

  Wenn eine Transaktion mehrere Shards gleichzeitig ändert, wird automatisch ein Two-Phase-Commit verwendet, bei dem der Primärschlüssel als einziger atomarer Commit-Punkt dient:

  Erste Phase (Vorbereitung): Es werden gleichzeitig auf allen beteiligten Shards persistente Intent-Locks (mit Position des Primärschlüssels und Ablaufzeit) sowie ausstehende Datensätze geschrieben und synchron auf die Festplatte gespeichert. Falls ein Shard einen Konflikt feststellt, wird der Vorgang sofort abgebrochen und die Intent-Locks bereinigt.

  Zweite Phase (atomarer Commit über den Primärschlüssel): Auf dem Shard, dem der Primärschlüssel gehört, werden der bestätigte Zustand und der Bestätigungszeitstempel geschrieben und synchron auf die Festplatte gespeichert. Sobald dieser Schritt erfolgreich ist, gilt die gesamte verteilte Transaktion als atomar wirksam. Selbst wenn der Koordinationsknoten zu diesem Zeitpunkt abstürzt, werden nachfolgende Anfragen, die verbleibende Intent-Locks finden, automatisch den Primärschlüsselstatus abfragen und den Commit fortsetzen oder abgelaufene Locks bereinigen.

  Dritte Phase (Wirksamwerden auf den übrigen Shards): Gleichzeitig werden die Intent-Locks auf den anderen beteiligten Shards in offizielle Datenversionen umgewandelt und die Lock-Aufzeichnungen bereinigt.

- Vollständige Isolationsebenen und pessimistische Zeilensperren:

  Nativ unterstützt werden die PostgreSQL-Standards `READ COMMITTED` (Standard, jede Anweisung liest den neuesten bestätigten Snapshot), `REPEATABLE READ` (Transaktions-Snapshot-Isolation) sowie das verteilte `SERIALIZABLE` (prüft bei der Bestätigung das Lese-Set und die Prädikat-Epochen, um Write-Skew zu verhindern).

  Gleichzeitig werden pessimistische Zeilensperren mit `SELECT ... FOR UPDATE` und `FOR SHARE` unterstützt. Bei stark umkämpften Hotspot-Zeilen werden Aktualisierungen direkt in eine Warteschlange zur Sperrung gestellt, um leere Wiederholungsversuche bei optimistischer Sperre zu vermeiden.

#### Unbegrenzte Datenbanken und Tabellen

Bei nativem PostgreSQL müssen beim Erstellen einer neuen Datenbank oder Tabelle neue Verzeichnisse und mehrere physische Dateien im Dateisystem angelegt und Systemkataloge kopiert werden. Dies belegt mehrere MB Festplattenspeicher sowie erheblichen permanenten Arbeitsspeicher und Dateideskriptoren – bei Zehntausenden von Objekten kann dies einen Knoten überfordern.

In AnyDB sind jede Organisation, jede Datenbank und jede Tabelle lediglich leichte, nummerierte Präfixe innerhalb eines einheitlichen, geordneten Schlüsselraums. Alle Zeilendaten, Indizes und Systemkataloge werden in einer einheitlichen Key-Value-Kodierung gespeichert.

Beim Erstellen von Datenbanken und Tabellen werden keine physischen Dateien angelegt und keine eigenen Prozesse oder festen Speicherpools zugewiesen: Eine neue leere Organisation oder Datenbank fügt auf der Festplatte nur etwa 1 KB Metadaten hinzu; eine neue leere Tabelle fügt lediglich einige hundert Bytes an Schema-Metadaten hinzu.

Laufzeit-Metadaten und Datenblöcke werden bei Bedarf geladen und bei Leerlauf automatisch aus dem Speicher entfernt. Selbst wenn im Cluster Millionen von Agenten Datenbanken und Tabellen erstellt haben, die lange Zeit inaktiv bleiben, beträgt der Speicherbedarf bei fehlenden Anfragen nahezu null. Bei Anfragen erfolgt die Reaktion sofort, und bei plötzlich stark steigender Last skaliert derselbe zugrunde liegende Sharding-Mechanismus automatisch horizontal.

#### Langfristige Planung

Zukünftig sollen auf derselben Basis auch die Protokolle von Valkey, MariaDB und Oracle unterstützt werden.

Dabei handelt es sich nicht einfach darum, mehrere Datenbanken in einen einzigen Prozess zu packen, sondern vielmehr um eine auf Entkopplung basierende Architektur:

- Entkopplung von Protokoll und Speicher-Execution:

  Objektspeicher, verteilte Transaktions-Key-Value-Engine, Indizes, Volltextsuche sowie der allgemeine SQL-Abfrageplaner und -Executor sind vollständig von den spezifischen Datenbankprotokollen entkoppelt.

  Für die Anbindung eines neuen Datenbankprotokolls muss lediglich die entsprechende Netzwerkprotokoll- und Syntaxdialekt-Anpassung implementiert werden; der bewährte Speicher- und Execution-Kern kann direkt wiederverwendet werden.

- Einheitliche Multi-Tenant- und Schlüsselraum-Isolation:

  Netzwerk-Listener, Organisationsisolation, Berechtigungsprüfung und Echtzeit-Messung der Ressourcennutzung wurden von Anfang an nach Engine-Typ abstrahiert. Verschiedene Protokolle speichern ihre Daten unter unabhängigen Präfixen im Schlüsselraum, ohne sich gegenseitig zu beeinflussen.

  Wenn künftig mehrere Datenbankprotokolle aktiviert werden, muss weiterhin nur ein einziges Speichercluster und ein einheitliches Betriebs- und Wartungssystem gewartet werden – ohne separate Bereitstellung und Sicherung für jede Datenbank.

### Serverlose Funktionslaufzeitumgebung

Die Open-Source-Engine [workerd](https://github.com/cloudflare/workerd) von Cloudflare wird als serverlose Funktionslaufzeitumgebung integriert und ermöglicht die direkte Ausführung von JavaScript- und WebAssembly-Code, sodass Agenten und Entwickler ihre Geschäftslogik direkt neben den Daten bereitstellen können.

- Direkter Zugriff auf Datenbank, Objektspeicher und E-Mail im selben Prozess:

  Funktionen laufen innerhalb desselben AnyDB-Ökosystems und können über eingebaute Bindings direkt auf die Datenbank (schreibgeschützt oder les-schreib), den Objektspeicher-Bucket und die E-Mail-Versandfunktion der eigenen Organisation zugreifen.

  Der Anwendungscode muss keine externen Verbindungsstrings und zahlreiche API-Schlüssel von Drittanbietern mehr zusammensetzen, wodurch auch die zusätzliche Latenz durch externe Gateways entfällt.

  Gleichzeitig werden Verschlüsselungsschlüsselverwaltung, standardmäßige `fetch`-Anfragen sowie Richtlinien für ausgehende Netzwerkverbindungen bereitgestellt.

- Atomare Veröffentlichung und transaktionsbasierte Ereignisauslösung:

  Codepakete werden atomar über eine Versionsliste veröffentlicht und gewechselt. Dabei werden zugehörige Konfigurationen für zeitgesteuerte Aufgaben automatisch synchronisiert.

  Ein eingebautes Ereignis-Triggering-Mechanismus basiert auf der Transaktions-Outbox der Datenbank: Geschäftsdaten werden gleichzeitig mit der Registrierung des auslösenden Ereignisses innerhalb derselben Transaktion geschrieben. Dadurch wird sichergestellt, dass die Datenbestätigung und die Funktionsauslösung strikt konsistent sind. Bei Zustellfehlern erfolgen automatische Wiederholungsversuche mit exponentiellem Backoff.

- Multi-Tenant-Isolation und Ressourcen-Schutz:

  Läuft in einer V8-isolierten Sandbox, steuert die Anzahl paralleler Instanzen pro Kern und begrenzt den Speicher pro Instanz (standardmäßig 64 MB) sowie die Ausführungszeit pro Aufruf (standardmäßig 30 Sekunden), um zu verhindern, dass fehlerhafte Skripte den Knoten lahmlegen.

### Schicht für zeitgesteuerte Aufgaben

Eine einheitliche Orchestrierungsschicht auf Basis einer verteilten Schlüssel-Wert-Grundlage. Eine einzige Engine übernimmt sowohl periodische Datenbankaufgaben als auch das zeitgesteuerte Aktivieren serverloser Funktionen, sodass kein externes Orchestrierungssystem mehr separat bereitgestellt werden muss.

- Kompatibel mit `pg_cron` und dienstübergreifender Orchestrierung:

  Die Datenbank bietet native Kompatibilität mit `pg_cron` 1.6. Mit Standard-SQL lassen sich periodische und einmalige zeitgesteuerte Aufgaben verwalten und die Ausführungshistorie abfragen.

  Dieselbe Orchestrierungs-Engine kann zudem serverlose Funktionen oder Ereignisströme planmäßig auslösen – ideal für die regelmäßige Datenbereinigung, die zeitgesteuerte Erstellung von Zusammenfassungsberichten und das periodische Aktivieren von Agenten.

- Verteilte Vermeidung von Doppelausführungen und selbstheilende Fehlerbehandlung:

  Der Orchestrierungsstatus wird in verteilten Schlüssel-Wert-Shards persistent gespeichert. Zusammen mit Shard-Epochen-Sperren und Aufgaben-Leases (standardmäßig 30 Sekunden) wird die Ausführung durch einen Knoten beansprucht.

  Jede fällige Aufgabe wird zum selben Zeitpunkt nur einmal von einem berechtigten Master-Knoten übernommen. Fällt der ausführende Knoten während der Ausführung aus, übernimmt nach Ablauf des Leases automatisch ein anderer Knoten – so werden weder Aufgaben ausgelassen noch doppelt ausgeführt.

- Ereignisgesteuertes Aktivieren und Steuerung der Parallelität:

  Der Orchestrierungszyklus schläft präzise bis zur nächsten Fälligkeit und wird bei neuen Aufgaben oder Shard-Wechseln sofort aktiviert, sodass CPU-Verbrauch durch häufige Polling-Schleifen vermieden wird. Gleichzeitig wird die maximale Parallelität pro Knoten begrenzt, um ein Überlasten nachgelagerter Dienste bei massenhaften Auslösern zu verhindern.

### E-Mail, Zertifikate und Domänenauflösung

Für das Szenario „eine komplette Website mit nur einem Befehl bereitstellen" können diese Funktionen bei Bedarf aktiviert werden, um die gängige Netzwerk- und Kommunikationsinfrastruktur für Website-Backends zu ergänzen – wobei Speicher und Berechtigungssystem für mehrere Mandanten gemeinsam genutzt werden:

- E-Mail-Dienst: Bei Bedarf können eingehende und ausgehende E-Mails aktiviert werden. Zudem lassen sich E-Mails mit serverlosen Funktionen verknüpfen.
- Automatisierte Zertifikatsanfrage: TLS-Zertifikate für Domänen werden zentral überprüft, gespeichert und bereitgestellt, wodurch der HTTPS-Betrieb für mehrere Domänen vereinfacht wird.
- Autoritative Domänenauflösung: Integrierter autoritativer DNS-Dienst für UDP/TCP, der in Kombination mit Datenbank und Objektspeicher eine umfassende Website-Hosting-Lösung bereitstellt.

### Schicht für das Multi-Tenant-Management

Ein einheitlicher Multi-Tenant-Mechanismus durchzieht alle Protokolle und ermöglicht es zahlreichen Organisationen, denselben Cluster sicher zu teilen.

- Leichtgewichtige Isolation:

  Datenräume und Berechtigungen werden nach Organisation und Datenbank isoliert. Inaktive Organisationen beanspruchen nahezu keine dauerhaft laufenden Threads oder Speicher.

- Timeouts und Kontingente:

  Timeouts lassen sich auf vier Ebenen festlegen – Organisation, Datenbank, Rolle und Sitzung. Ressourcenkontingente für PostgreSQL und S3 werden einheitlich begrenzt.

- Echtzeit-Messung:

  Der Verbrauch an Rechenleistung, Lese- und Schreibvorgängen sowie Speicher wird kontinuierlich nach Organisation erfasst, sodass sich Abrechnung und Kostenumlegung direkt darauf abstützen lassen.

### Integration der einzelnen Schichten

Schichtung bedeutet nicht, dass mehrere Mikrodienste Daten hin- und herschieben. AnyDB integriert sämtliche Funktionen mithilfe zweier Mechanismen zu einer Einheit.

- Direkte Aufrufe innerhalb desselben Prozesses und transparente Wechsel zwischen Knoten:

  Bei einer Bereitstellung auf einem einzelnen Rechner rufen die Schichten innerhalb desselben Prozesses direkt aufeinander zu, sodass keine Kosten für Netzwerkserialisierung entstehen.

  Wird die Anwendung auf mehrere Rechner verteilt, wechseln dieselben Schnittstellen automatisch zu QUIC-basierten Netzwerkaufrufen zwischen den Knoten: Im internen Netzwerk erfolgt dies standardmäßig ohne Verschlüsselung und mit CRC32C-Prüfung zur Reduzierung des Overheads; über das öffentliche Internet werden gegenseitige TLS-Verschlüsselung und -Authentifizierung eingesetzt, während die übergeordnete Logik unverändert bleibt.

- Bedarfsweises Beschneiden und rollenbasierte Orchestrierung über ein Verzeichnis:

  Der Server unterstützt das kompilierzeitliche Beschneiden von Modulen nach Bedarf. Zur Laufzeit genügt es, die entsprechende `.nt`-Datei in das Konfigurationsverzeichnis zu legen, um die Rolle des lokalen Knotens festzulegen.

  Mit derselben Image lassen sich sowohl ein voll funktionsfähiger Einzelknoten als auch reine Speicherknoten, Konsens-Beobachterknoten, Hintergrund-Merge-Knoten oder zustandslose Protokoll-Gateways starten.

## Vorteile der Architektur

### Hochdichte Mikrodatenbanken und extrem geringer Leerlauf-Overhead

- Extrem niedrige Grundlast pro Kern:

  Die untere Schicht basiert auf der hauseigenen Single-Thread-Laufzeitumgebung pro Kern [hio](https://atomgit.com/anydb/hio). Der dauerhaft belegte Speicher pro Kern liegt unter 64 KB, und die Scheduling-Logik innerhalb des Kerns ist sperrfrei.

  In einem Vergleich von 103 Benchmark-Szenarien auf 11 echten Geräten verschiedener Plattformen war sie im Durchschnitt ×1,4 schneller als gängige asynchrone Rust-Laufzeitumgebungen.

- Zahlreiche inaktive Verbindungen beanspruchen nahezu keinen Speicher:

  Auf Linux belegten 20.000 inaktive TCP-Verbindungen in Tests lediglich 311,2 KiB Heap-Speicher – das entspricht 15 Bytes pro Verbindung (siehe [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Langfristig inaktive Sitzungen werden automatisch entwässert und in den Ruhezustand versetzt; der dadurch frei werdende physische Speicher wird an das Betriebssystem zurückgegeben.

- Inaktive Mikrodatenbanken benötigen keine dauerhaft laufenden Prozesse:

  Organisationen und Datenbanken werden innerhalb desselben Schlüsselraums leichtgewichtig isoliert. Für inaktive Datenbanken werden weder eigene Prozesse noch feste Speicherpools zugewiesen, sodass ein einzelner Knoten zahlreiche ruhende Datenbanken aufnehmen kann.

### Deutlich reduzierte Speicherkosten

- Erasure Coding kombiniert mit transparenter Kompression:

  Erasure Coding spart gegenüber dem herkömmlichen Drei-Kopien-Verfahren bereits 50 % bis über 58 % Festplattenspeicher. In Kombination mit der mehrstufigen transparenten Kompression durch `mzstd` und LZ4 lässt sich der tatsächliche Festplattenbedarf für strukturierte und textbasierte Daten auf ein Viertel bis ein Achtel des herkömmlichen, unkomprimierten Drei-Kopien-Verfahrens senken.

- Keine Rechnungen für externen Objektspeicher:

  Die Daten werden direkt auf den eigenen Festplatten gespeichert, wodurch Gebühren für Anfragen und ausgehenden Datenverkehr bei externem Cloud-Objektspeicher entfallen.

### Die Obergrenze einer einzelnen Datenbank überwinden und horizontal nahtlos skalieren

- Leichtgewichtiger Einstieg, keine Datenbankmigration bei stark wachsendem Datenvolumen:

  Anders als Lösungen, bei denen eine einzelne Datenbank auf 10 GB begrenzt ist und Engpässe bei Schreibvorgängen auftreten, basiert AnyDB von Grund auf auf verteilter Shard-Speicherung.

  Klein angelegte Mikrodatenbanken skalieren bei plötzlich stark ansteigendem Datenverkehr automatisch über Shards und Knoten hinweg – ohne Stillstand für Aufteilungen oder Migrationen zwischen Engines.

- Entkopplung von Hintergrund-Merge-Vorgängen und Online-Abfragen:

  Speicherintensive Merge- und Bereinigungsvorgänge können auf separate, kostengünstige Rechner ausgelagert werden, sodass die Abfragelatenz auch bei hoher Parallelität stabil bleibt.

### Eine einzige Grundlage deckt den gesamten Stack ab und senkt den Betriebsaufwand

- Schluss mit dem Zusammenfügen mehrerer externer Dienste:

  Eine einzige Image vereint eine Datenbank (einschließlich Vektor- und Volltextsuche), S3-Objektspeicher sowie bei Bedarf aktivierbare Domänenauflösung, automatisierte Zertifikatsanfrage, E-Mail, zeitgesteuerte Aufgaben und eine Laufzeitumgebung für serverlose Funktionen.

  Schlüssel müssen nicht mehr zwischen mehr als einem Dutzend externer Cloud-Dienste hin- und herkonfiguriert werden. Für eine einzelne Organisation lassen sich Berechtigungen, Kontingente und die sofortige Rücknahme zentral verwalten.

- Nativer Schutz und verbrauchsabhängige Messung:

  Timeouts auf vier Ebenen, Ressourcenkontingente und Echtzeit-Messungen decken alle Protokolle ab. Dadurch lassen sich unkontrollierte Aufgaben unterbinden und die Abrechnung direkt am tatsächlichen Verbrauch ausrichten.

## Anleitung zur Entwicklung auf einem einzelnen Rechner

Die offizielle Image ist auf [Docker Hub](https://hub.docker.com/r/anydb/anydb) verfügbar (`anydb/anydb`). Sie wird für die Architekturen Linux AMD64 und ARM64 bereitgestellt und basiert auf dem nicht-privilegierten `distroless`-Image.

Die Image enthält den Server `anydbd`, den Client `anydb` und eine Standardkonfiguration für einen Einzelknoten. Nach dem Start sind Objektspeicher, PostgreSQL, ein S3-Gateway sowie Schnittstellen für Verwaltung und Überwachung aktiviert.

### Mit einem einzigen Befehl starten

Image ziehen und eine Single-Node-Instanz mit persistentem Volume starten; das Passwort durch Ihr eigenes ersetzen:

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Die standardmäßig freigegebenen lokalen Ports sind wie folgt:

- `127.0.0.1:5432`: PostgreSQL-Protokolleingang; Standard-Benutzername und Datenbankname sind jeweils `anydb`.
- `127.0.0.1:9000`: S3-Objektspeicher-Eingang; SigV4-Signaturprüfung ist standardmäßig aktiviert.
- `127.0.0.1:9187`: Endpunkt für Betrieb und Verwaltung; stellt `/livez` (Liveness-Probe), `/healthz` (Readiness-Probe) und `/metrics` (Monitoring-Metriken) bereit.

Falls die Daten direkt an ein Verzeichnis der Hostmaschine angebunden werden sollen, wird empfohlen, denselben `--user`-Wert wie der aktuelle Benutzer zu übergeben, um Schreibberechtigungsengpässe bei nicht privilegierten Containern (Standard-UID `65532`) zu vermeiden:

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Knotengesundheitsstatus prüfen

Node-Bereitschaft bestätigen und Metriken-Output prüfen:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Alternativ kann die im Image integrierte Diagnosefunktion direkt ausgeführt werden, um den PostgreSQL-Protokollstack zu überprüfen:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Datenbankverbindung herstellen und Persistenz überprüfen

Das Image enthält den eingebauten Client `anydb`, sodass Tabellen erstellt und Abfragen ausgeführt werden können, selbst wenn `psql` auf der Hostmaschine nicht installiert ist:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Wenn auf dem lokalen System `psql` oder ein PostgreSQL-Treiber in beliebiger Sprache installiert ist, kann die Verbindung auf standardmäßige Weise aufgebaut werden:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Container neu starten und bestätigen, dass die Daten in der untergeordneten Objektsegment-Speicherung persistiert wurden:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Multi-Organisation-Verwaltung und S3-Gateway ausprobieren

Organisation mit dem eingebauten Client erstellen und die Organisationsliste anzeigen:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

S3-Gateway-Port auf demselben Knoten überprüfen. Anonymer Zugriff auf den Wurzelpfad liefert gemäß S3-Spezifikation `403 AccessDenied` zurück, was bestätigt, dass die Authentifizierungsstrecke aktiv ist:

```sh
curl -i http://127.0.0.1:9000/
```

Nachdem für die Organisation ein Access-Key ausgestellt wurde, kann das Endpunkt-Attribut eines beliebigen S3-kompatiblen SDKs oder CLI-Tools auf `http://127.0.0.1:9000` gerichtet werden, um Objekte innerhalb derselben Instanz zu lesen und zu schreiben.

### Compose für die lokale Entwicklungsumgebung verwenden

Für die langfristige lokale Entwicklung wird empfohlen, `compose.yaml` zum Verwalten von Passwörtern, Datenvolumes und Health Checks zu verwenden:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Starten und auf das Bestehen der Health Checks warten:

```sh
docker compose up -d --wait
docker compose ps
```

Wer eine One-Click-Orchestrierung mit webbasierter Konsole ohne Passwort (pgAdmin 4, DbGate usw.) oder einer nativen PostgreSQL-Vergleichsumgebung benötigt, kann das separate [Container-Deployment-Repository](https://github.com/anydb-run/docker) (Inlands-Spiegel: [AtomGit](https://atomgit.com/anydb/docker)) direkt verwenden:

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Cluster-Deployment-Anleitung

Vom Single-Node-Betrieb zum Cluster – ohne Image-Wechsel oder externe Koordinierungskomponenten.

Es genügt, für jede Hostmaschine ein [NestedText](https://nestedtext.org/)-Konfigurationsverzeichnis vorzubereiten und es unter `/etc/anydb` zu mounten, um ein dreiknotiges Hochverfügbarkeits-Cluster zu starten oder eine Storage-Compute-getrennte Architektur aufzubauen.

### Port- und Netzwerkplanung

Abgesehen von den externen Ports (`5432`, `9000`, `9187`) belegt die QUIC-Kommunikation zwischen den Knoten drei aufeinanderfolgende UDP-Ports ab `peer_listen` (standardmäßig `9200` bis `9202`).

Bitte diese UDP-Ports im Intranet-Firewall des Clusters vor dem Deployment freigeben.

### Szenario 1: Dreiknotiges symmetrisches Hochverfügbarkeits-Cluster

Angenommen, drei Intranet-Hostmaschinen mit `10.0.0.1` (Knoten 1), `10.0.0.2` (Knoten 2) und `10.0.0.3` (Knoten 3) bilden gemeinsam einen dreifachen Witness-Konsens mit `2+1`-Fehlerkorrigiercode-Objektpool, der den Ausfall eines einzelnen Knotens ohne Datenverlust oder Dienstunterbrechung toleriert.

Knoten 1: Konfigurationsverzeichnis `./conf` erstellen und folgende vier Dateien eintragen:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Knoten 2 und 3: Gleiches Verzeichnis verwenden, lediglich `node_id` und `peer_listen` in `node.nt` auf `2` / `10.0.0.2:9200` bzw. `3` / `10.0.0.3:9200` ändern.

Jede der drei Hostmaschinen mountet ihr lokales Konfigurations- und Datenverzeichnis und startet den Container im Host-Netzmodus:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Nachdem alle drei Knoten gestartet sind, Node-Bereitschaft und Witness-Konsens-Mitglieder überprüfen:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Daten, die an Port `5432` oder `9000` eines beliebigen Knotens geschrieben werden, werden über Sharding-Routing und die Objektschicht automatisch knotenübergreifend persistiert; auf der Anwendungsebene genügt die Anbindung eines konventionellen Layer-4-Load-Balancers am Frontend als einheitlicher externer Einstiegspunkt.

### Szenario 2: Rollenbasierte Aufteilung in ein Storage-Compute-getrenntes Cluster

Wenn der Geschäfts-Throughput weiter wächst, können stateful Storage und stateless Compute-Einstiegspunkte getrennt deployed werden, wobei jede Schicht unabhängig skaliert.

- Unabhängiges stateless Protokoll-Gateway (z. B. Knoten 4 `10.0.0.4`):

  In `node.nt` lokale Speicherung und Konsens deaktivieren, lediglich die Routing-Liste zum Backend-Cluster beibehalten und im Konfigurationsverzeichnis nur `pg.nt` oder `s3.nt` ablegen.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Unabhängiger asynchroner Compaction-Knoten:

  Auf einer kostengünstigen Maschine `compact.nt` konfigurieren und `anydbd --roles compact` bzw. den separaten Daemon `anydb-compactd` ausführen.

  LSM-Merges und Garbage Collection aus den Online-Abfrageknoten herauslagern.

- Bidirektionale TLS-Härtung über Rechenzentren hinweg:

  Bei Knotenkommunikation über das öffentliche Internet müssen im `tls`-Abschnitt von `node.nt` die Felder `peer_ca_cert`, `peer_cert` und `peer_key` vollständig konfiguriert werden, um bidirektionale QUIC-Authentifizierung und -Verschlüsselung zwischen den Knoten zu aktivieren.

- Direktes Schreiben auf rohe NVMe unter Linux:

  Produktions-Speicherknoten können im Feld `nvme_li` von `obj.nt` Pfade roher Blockgeräte deklarieren.

  Bei der Ersteinitialisierung einer leeren Rohplatte muss die Geräteidentität über `--roles obj --init-raw-cluster <32-stelliger hexadezimaler Cluster-Identifikator> --init-raw-device <Hauptgerät:Zweitgerät:Byteanzahl>` ausdrücklich bestätigt werden, um versehentliches Schreiben auf die Systemplatte zu vermeiden.

### Konfigurationsoptionen – Schnellreferenz

Beschreibung häufiger Felder in `node.nt`:

- `node_id`: Eindeutige Knotennummer innerhalb des Clusters.
- `worker_core_cnt`: Anzahl der Worker-Kerne. Das System bindet für jeden Worker-Kern eine eigene Event-Loop und hält zusätzlich Infrastruktur-Kerne für Hintergrund-Reclamation und Change-Streams bereit.
- `pin_cpu_li`: Optionale CPU-Kern-Bindungsliste (z. B. `1,2,3,4`) zur Kern-Isolation in der Produktion.
- `keyspace_prefix`: Logisches Key-Präfix, das von allen Engines gemeinsam verwendet wird.
- `data_dir`: Pfad für das Persistieren lokaler Objektsegmente und Directory-Metadaten auf Disk.
- `admin_listen`: Adress für das Lauschen von Health Checks, Monitoring-Metriken und Verwaltungs-Interfaces.
- `peer_listen`: Adress für den internen QUIC-Kanal zwischen den Knoten.
- `consensus`: Cluster-ID `cluster_id`, Konsens-Mitglieder `consensus_peer_li`, Seed-Adressen `seed_li`, Witness-Liste `witness_li` und anfängliche Shard-Anzahl `shard_count`.
- `tls`: Transport-Sicherheitseinstellungen zwischen Client und Knoten, einschließlich `mode` (`disabled`, `allow`, `require`), `cert`, `key` sowie `peer_ca_cert`, `peer_cert`, `peer_key` für die bidirektionale Authentifizierung zwischen den Knoten.
- Optionale Rollen-Dateien: Im selben Verzeichnis können nach Bedarf `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` und `mail.nt` hinzugefügt oder entfernt werden.

## Build aus Quellcode

Um die Binärdateigröße nach Rollen zu minimieren oder an der Kernel-Entwicklung mitzuwirken, im Wurzelverzeichnis des Hauptrepositories initialisieren und kompilieren:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Beispiel für rollenspezifische separate Builds:

```sh
# Nur die Storage-Basis kompilieren (Objekte, Key-Value, Konsens und Compaction)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Nur PostgreSQL- und S3-Gateway kompilieren
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Hinweise zur Validierung des Single-Repository-Arbeitsbereichs, zur Testausführung pro Modul und zum Offline-Build: siehe [Single-Repository-Build und -Test](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Verwandte Repositories und weiterführende Lektüre

- [Offizielles Docker-Hub-Image](https://hub.docker.com/r/anydb/anydb): Vorgebaute Images für die Linux-Architekturen AMD64 und ARM64.
- [Container-Orchestrierung und Ein-Klick-Entwicklungsumgebung](https://github.com/anydb-run/docker): Orchestrierung für Einzelrechner- und Zweirepository-Entwicklung, Vergleichsumgebung mit nativem PostgreSQL sowie Webkonsole.
- [Kompatibilitätstest-Suite](https://atomgit.com/anydb/compat): End-to-End-Kompatibilitätsprüfung für reale Treiber und Open-Source-Anwendungen.
- [Arbeitsbereich für Leistungstests](https://atomgit.com/anydb/bench): Benchmark-Tests mit YCSB, TPC-H und gemischten Workloads für Objektspeicher.

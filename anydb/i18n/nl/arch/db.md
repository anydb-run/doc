# Laag van relationele databases

Boven de objectopslaglaag is een gedistribueerde relationele database gebouwd die native compatibel is met PostgreSQL, met zowel een lichtgewicht single-node-implementatie als horizontale schaalbaarheid.

## Compatibiliteit met PostgreSQL

- Compatibiliteit met native protocollen en het ecosysteem:

  Direct compatibel met het PostgreSQL-lijnprotocol, waardoor `psql` en bestaande drivers voor verschillende talen naadloos kunnen worden gebruikt zonder de bedrijfscode aan te passen.

  Ondersteunt volledige transacties, queryoptimalisatie, online wijzigingen van tabellen en logische replicatie; naast het draaien als onafhankelijke hoofddatabase kan deze ook abonneren op bestaande logische replicatiestromen van PostgreSQL voor back-ups, read-only offloading of een soepele migratie.

- Ingebouwde plug-ins die direct klaar zijn voor gebruik:

  We hebben de volgende veelgebruikte PostgreSQL-plug-ins opnieuw geschreven in Rust en direct in de engine ingebouwd, zonder dat externe dynamische bibliotheken geïnstalleerd hoeven te worden. Gebruik `CREATE EXTENSION` om ze in te schakelen:

  - [pgvector](https://github.com/pgvector/pgvector): Vectoropslag en similariteitszoekopdrachten, gebruikt voor het geheugen van agenten en semantische zoekopdrachten.
  - [pg_cron](https://github.com/citusdata/pg_cron): Compatibiliteit met ingebouwde geplande taken in de database via `cron`, waarbij SQL periodiek wordt uitgevoerd volgens de standaard Cron-syntaxis.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Vage tekstmatching en similariteitszoekopdrachten op basis van trigrammen.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Veelgebruikte encryptie- en decryptiefuncties, zoals hashing, versleuteling en wachtwoordhashing.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Genereert universeel unieke UUID's in meerdere standaardformaten.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Een stringtype dat hoofdlettergevoeligheid negeert, vaak gebruikt voor e-mailadressen en gebruikersnamen.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Verwijdert accenttekens uit tekens in meerdere talen, waardoor uniforme zoekopdrachten eenvoudiger worden.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Berekent de editieafstand en de fonetische gelijken
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): slaat een lichte verzameling sleutel-waardeparen op in een enkele kolom.

  Daarnaast ondersteunt de engine native full-text search voor het Chinees en meerdere talen, en biedt een native C-extensiecompatibiliteitslaag waarmee externe PostgreSQL-plug-ins naar behoefte kunnen worden geladen.

## Een sleutel-waarde-engine gebouwd op objectopslag

- Een gedistribueerde engine gericht op objectopslag (zie [SlateDB](https://github.com/slatedb/slatedb)):

  Traditionele databases schrijven tabellen en indexen rechtstreeks als een reeks lokale bestanden, waarbij ze beperkt worden door de capaciteit van een enkele machine en het aantal beschikbare bestandshandles.

  AnyDB volgt de aanpak van [SlateDB](https://github.com/slatedb/slatedb) en bouwt een gedistribueerde LSM-engine rechtstreeks bovenop de objectopslaglaag: schrijfacties worden eerst vastgelegd in een write-ahead log, en na het flushen naar schijf ontstaan onveranderlijke, gesorteerde databestanden en een versieoverzicht die volledig in de objectopslaglaag worden opgeslagen.

  In tegenstelling tot traditionele gedistribueerde databases met drie replicaties (waarbij de data in drie kopieën wordt opgeslagen en elke kopie afzonderlijk wordt samengevoegd), profiteert directe plaatsing op de objectopslaglaag van nature van de voordelen van erasure coding en transparante compressie. Daardoor wordt meer dan de helft van de schijfruimte bespaard en wordt de extra schrijf- en rekenlast door herhaalde samenvoeging van meerdere replicaties geëlimineerd.

  Achtergrondsamenvoeging en garbage collection van databestanden hoeven slechts eenmaal te worden uitgevoerd. Deze taken kunnen bovendien worden uitbesteed aan een afzonderlijk proces `anydb-compactd` dat op goedkope machines wordt gedeployd en de operaties asynchroon uitvoert, zonder de CPU en schijfbandbreedte van online queries in beslag te nemen.

- De integratie van objectopslag en de database-engine elimineert de overhead van externe aanroepen:

  De gangbare "database + cloud-objectopslag"-oplossingen vereisen voor elke log-schijfschrijving of het ophalen van koude data een HTTPS-aanroep naar een externe S3-service. Via DNS-opzoeking, encryptie-handshake, handtekeningsauthenticatie en gateway-doorsturing duurt een enkele aanvraag doorgaans 10 tot 50 milliseconden, met een lange staart die vaak 50 tot meer dan 150 milliseconden bereikt. Frequent schrijven leidt bovendien tot aanzienlijke API-afrekeningen.

  AnyDB integreert objectopslag en de database-engine in één enkel systeem en omzeilt de externe S3-gatewayketen volledig:

  Op een standalone node of een node met gemengde opslag- en berekeningstakelen roept de database-engine de objectopslaglaag rechtstreeks aan binnen hetzelfde proces, zonder netwerkserialisatie-overhead, met directe lees- en schrijfoperaties via lokale NVMe en een enkele round-trip in de orde van 0,1 tot 0,5 milliseconden.

  In een multi-node cluster worden, zelfs bij lees- en schrijfoperaties over verschillende machines, nodes rechtstreeks via lichtgewicht persistente binaire QUIC-verbindingen verbonden (op het interne netwerk geldt standaard onversleutelde directe overdracht met CRC32C-controle; over het openbare internet wordt bij behoeve tweetogig TLS-versleuteling en -authenticatie ingeschakeld). Round-trips binnen een LAN bedragen doorgaans 0,5 tot 2 milliseconden.

  Volgens een algehele schatting kan AnyDB, vergeleken met een architectuur met externe cloud-objectopslag, de latensie op de twee kernpaden — synchrone transactielog-persistentie en back-to-source ophalen bij koude queries — doorgaans met een factor 10 tot 50 verminderen (van tientallen milliseconden naar submilliseconden of 1 tot 2 milliseconden), terwijl de kosten per aanvraag voor externe objectopslag volledig worden weggelaten.

  In een praktijktest van de 8-core YCSB-benchmark bedraagt de end-to-end mediaanlatensie voor SQL-pointqueries ongeveer 0,13 ms en voor een gemengde lees-schrijfbelasting ongeveer 0,86 ms, met een algemene reactietijd die die van een lokale database benadert.

## Tweelagen-hybride cache en on-demand koude lezing

- Tweelagen-hybride cache met geheugen en lokale schijf (zie [foyer](https://github.com/foyer-rs/foyer)):

  Om zowel de lage kosten en onbeperkte capaciteit van objectopslag als de lage latensie van een lokale database te combineren, heeft de engine, aangesloten bij [foyer](https://github.com/foyer-rs/foyer), een per-core lock-free tweelagen-hybride cache geïmplementeerd.

  De eerste laag gebruikt een in-geheugen `S3-FIFO`-cache, de tweede laag een lokale NVMe-gezoneerde schijfcache. Een frequentiefilter zorgt dat alleen herhaaldelijk aangesproken hot-data-blocks naar schijf worden geschreven, zodat incidentele grote tabelscans de hot-cache niet leegspoelen.

  Gelijktijdige back-to-source-aanvragen voor hetzelfde datablok worden bovendien automatisch samengevoegd en gededupliceerd, zodat een hot-key-uitval geen cache-stampede veroorzaakt.

- Gedetailleerde on-demand koude lezing:

  Bij een koude query die niet in de cache treft, hoeft niet het gehele databestand te worden gedownload.

  Pointqueries halen exacte bereiken op met de standaard 16 KB datablockgrootte (instelbaar van 4 KB tot 64 KB). Bij de eerste lezing van de staart van een koud bestand worden index en filter in één 64 KB-leesbewerking tegelijk opgehaald.

  Rangescans voegen aangrenzende blocks automatisch samen tot aaneengesloten leesoperaties van maximaal 1 MB, waarmee koude-startlatensie en sequentiële doorvoer in evenwicht worden gehouden.

## Stateless computing en persistentiteitsgaranties

- De berekeningslaag is stateless en kan op elk moment op- of afgevest worden; storingen gaan zonder last door:

  De SQL-gateway die verbindingen en query-uitvoering verzorgt, is volledig stateless, bewaart lokaal geen persistente data en kan op basis van verkeer op elk moment nodes toevoegen of verwijderen.

  De key-value-berekeningsnodes die voor het lezen en schrijven van shards zorgen, zijn evenzeer onafhankelijk van lokale schijf voor autoritatieve data: geheugenschrijfbuffers en twee niveaus aan cache zijn slechts versnaggingslagen die op elk moment kunnen worden opgeborgen; nodes bedienen shards uitsluitend via exclusieve rechten met een lease.

  Of een berekeningsnode nu onverwacht van stroom wordt afgesneden, gedood of rechtstreeks offline gehaald — er is geen handmatige redding of kopieën van lokale schijf nodig.

  Nadat de lease van de oude node is verlopen (standaard 15 seconden, in te stellen naar behoefte) of deze proactief is gestopt voor overdracht, nemen andere nodes in de cluster automatisch de shards over: eerst wordt het epochnummer op het objectopslaglevel atomaal verhoogd om een fence op te zetten, waardoor eventuele achtergebleven vertraagde schrijfgewerks van de oude node rechtstreeks worden gewezen om split-brain te voorkomen; vervolgens wordt de nieuwste manifest uit objectopslag gelezen en niet-gesync'te logs herafgespeeld, zodat de dienst snel wordt hersteld.

- Persistentiteitsgarantie (geen verlies van geërfde transacties):

  Alle transactiecommits in de relationele database — of het nu een enkele shard of meerdere shards betreft — verplichten de synchrone groepscommit-route: de write-ahead-logs van meerdere concurrente transacties worden gebundeld in batches en de bevestiging wordt pas aan de client teruggegeven nadat de persistente schrijf op het objectopslaglevel is bevestigd.

  In een cluster met meerdere nodes gaan de logs door onderliggende multi-node-redundante schrijvers naar schijf; zolang de client een succesvol `COMMIT` ontvangt, gaat geërfde data zelfs als de berekeningsnode in de daaropvolgende milliseconde van stroom wordt afgesneden, nooit verloren (nul dataverlies); ongecommitte transacties worden na herstel van de storing automatisch teruggerold.

  De onderliggende key-value-engine behoudt tevens een optionele asynchrone batch-opslagmodus, ter beschikking voor cache-achtige scenarios die een zeer kort venster van dataverlies tolereren en maximale doorvoer nastreven, terwijl standaard SQL-transacties strikt gesynchroniseerde schrijf naar schijf garanderen.

## Implementatie van gedistribueerde transacties

- Zonder centrale tijdsynchronisatie en met multi-versie snapshots:

  AnyDB is niet afhankelijk van een onafhankelijke centrale tijdsynchronisatieserver, wat een centrale single-point-of-failure bottleneck en extra roundtrips voor tijdstempels tussen nodes voorkomt.

  Elke node genereert met behulp van een hybrid logical clock (HLC) globaal monotoon stijgende versietijdstempels; alle data wordt in multi-versie opgeslagen op basis van sleutel plus tijdstempel, leesverzoeken lezen direct de bijbehorende snapshotversie, zodat lezen en schrijven elkaar niet blokkeren.

- Lokale schrijfbuffers en lichte savepoints:

  Wijzigingen tijdens de transactie-uitvoering worden eerst gecachte in een lokale overlay-laag, waardoor de onderliggende opslag vóór commit niet wordt besmet.

  Geneste `SAVEPOINT`'s en lokale rollbacks wijzen alleen de sleutels terug die door dat sub-transactie zelf zijn gewijzigd; de overhead is evenredig met het aantal wijzigingen in de sub-transactie, ideaal voor complexe businesslogic en exception handling.

- Snelle route met nul coördinatie voor een enkele shard:

  Het overgrote deel van transacties in een enkele database of shard vereist geen complexe two-phase commit.

  Tijdens de commit controleert de engine binnen de shard seriëel schrijfkollicities en preconditions; één synchrone groepscommit schrijft de log en wordt atomaal van kracht, zonder extra transactiestatusrecord of inter-node coördinatie-overhead.

- Two-phase commit voor meerdere shards naar behoefte:

  Als een transactie gelijktijdig meerdere shards wijzigt, wordt dit automatisch opgewaardeerd naar een two-phase commit met de primaire sleutel als enig atomaal commitpunt:

  Fase 1 (prepare): persistente intent-slots (met positie van de primaire sleutel en vervaltijd) en pending records worden gelijktijdig naar alle betrokken shards geschreven en synchroon naar schijf; zodra een shard een conflict detecteert, wordt onmiddellijk gestaakt en de intent-slots opgeruimd.

  Fase 2 (atoom commit van de primaire sleutel): de commit-status en commit-tijdstempel worden naar de shard met de primaire sleutel geschreven en synchroon naar schijf. Zodra deze stap is geslaagd, is de volledige gedistribueerde transactie atoom van kracht; zelfs als de coördinator op dat moment crasht, zal een later verzoek dat een resterende intent-slot leest, automatisch de primaire sleutelstatus opvragen en de commit doorvoeren of de verlopen slot opruimen.

  Fase 3 (activeren op follower-shards): de intent-slots op de overige betrokken shards worden concurrent omgezet naar formele dataversies en de slotrecords worden opgeruimd.

- Volledige isolatieniveaus en pessimistische rijlocks:

  Native ondersteuning van de PostgreSQL-standaard: `READ COMMITTED` (standaard, elke statement leest de nieuwste geërfde snapshot), `REPEATABLE READ` (transactie-gebaseerde snapshot-isolatie) en gedistribueerd `SERIALIZABLE` (bij commit wordt de leesverzameling en predicaat-epoch gecontroleerd om write skew te voorkomen).

  Tevens worden `SELECT ... FOR UPDATE` en `FOR SHARE` pessimistische rijlocks ondersteund; bij sterk omstreden hot-row updates worden rijen rechtstreeks in een wachtrij voor locking geplaatst, waardoor onproductieve optimistische retries worden vermeden.

## Oneindige databases en oneindige tabellen

Bij native PostgreSQL vereist het aanmaken van een database of tabel nieuwe mappen, meerdere fysieke bestanden en gekopieerde system catalogi in het bestandssysteem, met een verbruik van een aantal MB aan schijfruimte en aanzienlijk residentieel geheugen en file handles; bij tienduizenden wordt de node overbelast.

In AnyDB is elke organisatie, database en tabel slechts een lichtweg genummerd prefix in een uniforme geordende sleutelspatie; alle rijdata, indexen en system catalogi worden opgeslagen in een uniforme key-value codering.

Het aanmaken van databases en tabellen creëert geen fysieke bestanden en alloceert geen aparte processen of vaste geheugenschaals: een lege organisatie of lege database voegt slechts circa 1 KB aan metadata toe op schijf; een lege tabel voegt slechts enkele honderden bytes aan tabelstructuur-metadata toe.

Runtime-metadata en datablokken worden lazy geladen en automatisch geëvictieerd bij inactiviteit. Zelfs als er in de cluster miljoenen databases en tabellen liggen die door agents zijn aangemaakt en langdurig slapen, is het geheugenspendering bij afwezigheid van verzoeken vrijwel nul; bij verzoeken wordt direct geresponded en schaleert dezelfde onderliggende sharding-mechanisme automatisch horizontaal bij piekverkeer.

## Hoe PostgreSQL en Valkey onderliggende functies delen

PostgreSQL en Valkey gebruiken verschillende clientprotocollen, maar delen tenant-catalogi, transactie-opslag en gebruiksaggregatiemechanismen. De data van beide is geïsoleerd via key-prefixen; applicaties hoeven geen aparte Valkey-instanties per tenant te deployen.

Administratoren roepen in PostgreSQL `anydb.valkey_enable()` aan om resources te activeren en queryen rechten en replicatie-configuratie via read-only system catalogi. Applicaties lezen en schrijven key-value's via de Valkey-port; commando's in scripts hergebruiken dezelfde transactie.

MariaDB- en Oracle-protocollen zijn nog in planning.

## Volgende stappen

- [Functie-runtime en extensiediensten](./runtime.md): leer meer over in-process serverless functies, scheduled jobs en website-backend-infrastructuur.
- [PostgreSQL provisioning en rechten](../pg/provision.md): organisaties, databases en rollen aanmaken en ingebouwde extensies activeren.
- [Verbindingen en dagelijks gebruik](../pg/usage.md): gebruik van `psql`, taaldrijvers, vectorzoekopdrachten, scheduled jobs en facturage-queries.
- [Valkey provisioning en autorisatie](../valkey/provision.md)
- [Productie-cluster](../deploy/cluster.md): implementatie van een drie-nodes high-availability cluster of een cluster met gescheiden opslag en compute.

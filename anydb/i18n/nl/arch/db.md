# Relationele databaselayer

Boven de objectopslaglaag wordt een gedistribueerde relationele database gebouwd die native compatibel is met PostgreSQL, waarbij lichte standalone-operatie en horizontale schaalbaarheid samenkomen.

## Compatibel met PostgreSQL

- Native protocol- en ecosysteemcompatibiliteit:

  Direct compatibel met het PostgreSQL wire-protocol; connecteer naadloos via `psql` en bestaande drivers in alle talen zonder je bedrijfscode te hoeven herschrijven.

  Ondersteunt complete transacties, query-optimalisatie, online schema-wijzigingen en logische replicatie; naast gebruik als standalone-primaire database kan er ook een bestaande PostgreSQL logische replicatiestroom worden geabonneerd voor back-ups, read-only offloading of een soepele migratie.

- Out-of-the-box ingebouwde plug-ins:

  We hebben de volgende gangbare PostgreSQL-plug-ins in Rust herschreven en direct in de engine ingebouwd; externe dynamische bibliotheken zijn niet nodig, activeer ze simpelweg met `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): vectoropslag en similariteitszoekopdrachten, gebruikt voor agentenherinnering en semantische zoekopdrachten.
  - [pg_cron](https://github.com/citusdata/pg_cron): ingebouwde geplande taken in de database, waarbij SQL periodiek wordt uitgevoerd via standaard Cron-syntax.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): fuzzy matching en similariteitszoekopdrachten op basis van trigrams.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): gangware coderings- en decoderingsfuncties zoals hashes, encryptie en wachwoordabstracties.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): genereert UUID's (globaal unieke identificatoren) in diverse standaformaten.
  - [citext](https://www.postgresql.org/docs/current/citext.html): stringtype die hoofd- en kleine letters negeert, veel gebruikt voor e-mailadressen en gebruikersnamen.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): verwijdert accenttekens in meerdere talen voor gestandaardiseerde zoekopdrachten.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): berekent de bewerkingseter van strings en fonetische nabijheid.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): slaat lichte sets van sleutel-waarpairs op in één kolom.

  Daarnaast ondersteunt de engine native voltekstzoekopdrachten voor het Chinees en meerdere talen, en biedt een native C-extensie-compatibiliteitslaag waarmee externe PostgreSQL-plug-ins bij voorkeur kunnen worden geladen.

## Key-value-engine op objectopslag

- Gedistribueerde engine gericht op objectopslag (gebaseerd op [SlateDB](https://github.com/slatedb/slatedb)):

  Traditionele databases schrijven tabellen en indices direct als lokale bestanden, beperkt door standalone-capaciteit en het aantal bestandsdescriptors.

  AnyDB volgt de aanpak van [SlateDB](https://github.com/slatedb/slatedb) en bouwt een gedistribueerde LSM-engine direct boven de objectopslaglaag: schrijfgewerk wordt eerst naar een pre-written log gestuurd; na flushen worden onwijzigbare geordende databestanden en versielijsten gevormd, die allemaal in de objectopslaglaag belanden.

  In tegenstelling tot traditionele gedistribueerde databases met drie replicas (data wordt drie keer gekopieerd en elk replica voert aparte merges uit), profiteert directe opslag in de objectopslaglaag van nature van erasure coding en transparante compressie: de schijfruimtehalve wordt ruim gehalveerd en de extra schrijf- en rekenbelasting door herhalende merges van meerdere replicas is volledig opgeheven.

  Achtergrondmerge en garbage collection van databestanden hoeven slechts één keer uitgevoerd te worden en kunnen worden uitbesteed aan een onafhankelijk proces `anydb-compactd` dat op goedkope machines asynchroon draait, zonder de CPU- en schijfbandbreedte van online queries te stelen.

- Fusie van objectopslag en database-engine, zonder de overhead van remote calls:

  Bij veel gangbare 'database plus cloud objectopslag'-oplossingen moet elke log-flush of cold-data heropvraging via HTTPS naar een externe S3-service, door domeinresolutie, encryptie-handshake, signature authorisatie en gateway-forwarding: één request kost meestal 10 tot 50 milliseconden, de staartlatency bereikt vaak 50 tot 150 milliseconden of meer, en hoogfrequent schrijven leidt tot aanzienlijke API-call facturen.

  AnyDB integreert objectopslag en database-engine in één systeem en omzeilt de externe S3-gatewayketen volledig:

  Op standalone- of storage-compute hybrid nodes roept de database-engine de objectopslaglaag binnen hetzelfde proces aan, zonder netwerkserialisatie-overhead, rechtstreeks via lokale NVMe I/O; een enkele roundtrip ligt op het niveau van 0,1 tot 0,5 milliseconden.

  In multi-node clusters gebruiken nodes, zelfs bij cross-machine I/O, lichte QUIC binaire persistente verbindingen voor directe communicatie (binnen LAN standaard onversleuteld direct transmit met CRC32C-verificatie, over publieke netwerken optioneel bidirectioneel TLS-encryptie en -authenticatie); LAN roundtrips liggen doorgaans rond 0,5 tot 2 milliseconden.

  Gereëgd geschat levert AnyDB, in vergelijking met een architectuur met externe cloud objectopslag, op de twee kernpaden (sync log-flush en cold-query heropvraging) doorgaans 10 tot 50 keer lagere latency (van tientallen milliseconden naar submilliseconden of 1 tot 2 milliseconden), terwijl de per-request kosten van externe objectopslag volledig vervallen.

  In een 8-core YCSB benchmark meten we een end-to-end SQL point-query mediane latency van circa 0,13 milliseconden en een mixed read-write mediane latency van circa 0,86 milliseconden; de totale respons benadert het niveau van een lokale database.

## Twee-niveaus hybrid cache en on-demand cold reads

- Twee-niveaus hybrid cache met geheugen plus lokale schijf (gebaseerd op [foyer](https://github.com/foyer-rs/foyer)):

  Om zowel de lage kosten en onbeperkte capaciteit van objectopslag als de lage latency van een lokale database te combineren, implementeert de engine, geïspireerd door [foyer](https://github.com/foyer-rs/foyer), een lock-free twee-niveaus hybrid cache per core.

  Het eerste niveau gebruikt een in-geheugen `S3-FIFO`-cache, het tweede niveau een lokale NVMe Zoned-block-cache, waarbij een frequentiefilter alleen herhaaldelijk gedane hot datablokken naar schijf laat gaan, zodat toevallige full-table scans de hot cache niet leegspoelen.

  Concurrente miss-requests voor hetzelfde datablok worden automatisch geconsolideerd en gededupliceerd om cache-piercing door hot-spot invalidaties te voorkomen.

- Fijnkorrelige on-demand cold reads:

  Bij een cold-query cache miss is er geen download van het volledige databestand nodig.

  Point queries halen exacte ranges op in standaard 16 KB datablokken (instelbaar van 4 KB tot 64 KB); bij de eerste lezing van de staart van een cold bestand worden index en filter in één 64 KB-batch tegelijk ophalen.

  Range scans consolideren aaneengesloten blokken automatisch tot een continue lezing van maximaal 1 MB, wat zowel cold-start latency als sequentiële doorvoer in de hand werkt.

## Stateless compute en persistentiegaranties

- De compute-laag is stateless: op elk moment schaalbaar, crash-toleraant zonder hersteloverhead:

  Het SQL-gateway dat verbindingen en query-uitvoering verzorgd, is volledig stateless, slaat lokaal geen persistente data op en kan op basis van verkeer op elk moment knooppunten toevoegen of verwijderen.

  De key-value-computeknooppunten die shardlees- en schrijfoperaties verwerken, zijn evenmin afhankelijk van lokale schijven voor autoritatieve data: de schrijfbuffer in het geheugen en de tweestaps-caches zijn puur versnellingslagen die op elk moment kunnen worden verworpen; knooppunten bedienen shards uitsluitend via lease-gebaseerde exclusieve rechten.

  Bij een onvoorziene stroomuitval van een computeknooppunt, het beëindigen van een proces of een directe offline-zetting is er geen handmatige reddingsoperatie of schijfkopie nodig.

  Nadat de lease van een oud knooppunt is verlopen (standaard 15 seconden, instelbaar) of het knooppunt proactief is gestopt voor overdracht, nemen andere knooppunten in de cluster automatisch de shards over: eerst wordt op de objectopslaglaag het epoch atomaal verhoogd om een barrière op te zetten, waarmede eventuele vertraagde schrijfs van het oude knooppunt onmiddellijk worden geweigerd om split-brain te voorkomen; daarna wordt de recentste manifest uit de objectopslag gelezen en de niet-ge-flushte log afgespeeld, waarmede de service snel wordt hersteld.

- Persistantiegewaarantie (geen verlies van ge-committe transacties):

  Elke commit van transacties in de relationele database – of deze nu binnen één shard of cross-shard is – wordt verplicht via het synchrone group-commit-pad gestuurd: de pre-write-logs van meerdere concurrente transacties worden gebundeld, en de client ontvangt de commit-bekrachtiging pas nadat de persistente schrijf op de objectopslaglaag is bevestigd.

  In een multi-knoopcluster worden logs via de onderliggende multi-node-redundantie naar schijf geschreven; zolang de client een `COMMIT`-succes ontvangt, gaan ge-committe data nooit verloren (nul dataverlies), zelfs als een computeknooppunt een milliseconde later het stroomverlies ervaart; niet-ge-committe transacties worden bij herstel automatisch teruggedraaid.

  De onderliggende key-value-engine biedt tevens een optionele asynchrone batch-schrijfmodus voor cache-scenario's die een zeer kort verliesvenster accepteren en maximale throughput nastreven, terwijl standaard SQL-transacties per definitie synchrone schrijf garanderen.

## Implementatie van gedistribueerde transacties

- Geen centrale tijdsynchronisatie en multi-version-snapshots:

  AnyDB is niet afhankelijk van een aparte centrale tijdsynchronisatieserver, wat de centrale single-point-of-failure-bottleneck en de extra ronde-trip voor tijdstempels tussen knooppunten elimineert.

  Elk knooppunt genereert met een hybrid logical clock (HLC) globaal monotoon toenemende versietijdstempels; alle data wordt per key-plus-tijdstempel in multi-version opgeslagen; leesverzoeken lezen direct de bijbehorende snapshotversie, waarbij lezen en schrijven elkaar niet blokkeren.

- Lokale schrijfbuffer en lichtgewicht savepoints:

  Wijzigingen tijdens transactie-uitvoering worden eerst gecached in een lokale overlay-laag, zonder de onderliggende opslag te besmuilen vóór de commit.

  Genestelde `SAVEPOINT`-en en lokale rollbacks trekken alleen de door de betreffende subtransactie aangebrachte wijzigingen terug; de overhead is evenredig met het aantal aangebrachte wijzigingen, geschikt voor complexe businesslogica en exceptionhandling.

- Snelpad met nul coördinatie binnen één shard:

  De overgrote meerderheid van single-database- of single-shard transacties vereist geen complexe two-phase-commit.

  Bij de commit, indien alle wijzigingen binnen dezelfde shard vallen, valideert de engine sequentieel schrijfconflicten en precondities binnen de shard; de log wordt atomaal geactiveerd via één synchrone group-commit, zonder extra transactiestatusregistratie en zonder cross-knoop coördinatiekosten.

- Two-phase-commit op cross-shard-basis:

  Wanneer een transactie gelijktijdig meerdere shards wijzigt, wordt deze automatisch opgewaardeerd naar een two-phase-commit waarbij de primaire sleutel fungeert als het enige atomaire commit-punt:

  Fase 1 (prepare): schrijft gelijktijdig naar alle deelnemende shards persistente intent locks (met registratie van de primaire-sleutelpositie en vervaldatum) en pending records en synchroniseert de schrijf; als een shard een conflict detecteert, wordt de transactie onmiddellijk gestaakt en de intent locks opgeschoond.

  Fase 2 (atomaire commit op de primaire sleutel): schrijft naar de shard van de primaire sleutel de ge-committe status en het commit-tijdstempel en synchroniseert de schrijf. Zodra deze stap is geslaagd, is de volledige gedistribueerde transactie atomaal geactiveerd; zelfs als de coördinerende knoop op dat moment crasht, zullen latere verzoeken die resterende intent locks tegenkomen automatisch de primaire-sleutelstatus raadplegen, de commit doorvoeren of verlopen locks opschonen.

  Fase 3 (activering van de bijshards): zet gelijktijdig de intent locks in de overige deelnemende shards om in formele dataversies en ruimt de lockrecords op.

- Volledige isolatieniveaus en pessimistische rijlocks:

  Ondersteunt native de PostgreSQL-standaard `READ COMMITTED` (standaard, per statement de recentste ge-committe snapshot lezen), `REPEATABLE READ` (transactieniveau snapshotisolatie) en gedistribueerde `SERIALIZABLE` (bij de commit de lees-set en predicate epoch valideren om write-skew te voorkomen).

  Ondersteunt tevens `SELECT ... FOR UPDATE` en `FOR SHARE` pessimistische rijlocks; bij hoge concurrentie op hot-spotrijen worden rijupdates direct op een lockwachtrij geplaatst om optimistische retry-loops te voorkomen.

## Oneindige databases en oneindige tabellen

In native PostgreSQL vereist elke database- of tabelcreatie op het bestandssysteem een nieuw mapje, meerdere fysieke bestanden en een kopie van de system catalogi; dit belegt enkele MB schijfruimte en aanzienlijk resident geheugen en filehandles, en tienduizenden databases of tabellen zouden een knooppunt overweldigen.

In AnyDB is elke organisatie, database en tabel slechts een lichtgewicht numeriek voorvoegsel in de geünificeerde geordende keyspace; alle rijdata, indexen en system catalogi worden opgeslagen in een geünificeerde key-value-codering.

Database- en tabelcreatie creëert geen fysieke bestanden en allocateert geen aparte processen of vaste geheugenpools: een nieuwe lege organisatie of lege database voegt slechts circa 1 KB metadata toe op de schijf; een nieuwe lege tabel voegt slechts enkele honderden bytes tabelstructuurmetadata toe.

Runtime-metadata en datablokken worden geladen op aanvraag en automatisch geëvict bij inactiviteit. Zelfs als er miljoenen door agents aangemaakte, langdurig inactieve databases en tabellen in de cluster liggen, is het geheugengebruik bij afwezigheid van verzoeken vrijwel nul; bij een verzoek volgt onmiddellijk een respons, en bij piekverkeer schaat de onderliggende shard-mechanica automatisch horizontaal uit.

## Langetermijnplanning

Op termijn wordt op dezelfde basis ondersteuning voor de Valkey-, MariaDB- en Oracle-protocolle uitgebreid.

Dit is geen simpel samenvoegen van meerdere databases in één proces, maar vloeit voort uit de onderliggende architectuur met loskoppeling:

- Protocol en opslag-uitvoering losgekoppeld:

  Objectopslag, gedistribueerde transacties key-value, indexen, full-text search en de generieke SQL-queryplanner en -executor zijn allemaal losgekoppeld van specifieke databaseprotocolle.

  Het aansluiten van een nieuw databaseprotocol vereist alleen de implementatie van het bijbehorende netwerkprotocol en syntaxisdialect-adaptatie, met direct hergebruik van de gevalideerde opslag- en executiekernel.

- Geünificeerde multi-tenant- en keyspace-isolatie:

  Netwerkluisteren, organisatie-isolatie, permissievalidatie en real-time meting van verbruik zijn vanaf het ontwerp af geabstraheerd per enginetype; verschillende protocolle slaan data op met onafhankelijke keyspace-voorvoegsel en beïnvloeden elkaar niet.

  Wanneer in de toekomst meerdere databaseprotocolle worden ingeschakeld, is er nog steeds slechts één opslagcluster en operationeel systeem te onderhouden, zonder dat er per database type afzonderlijke deployment en backup nodig is.

## Volgende stappen

- [Functietheruntime en extensiediensten](./runtime.md): ontdek in-process serverless functies, geplande taken en websitebackend-infrastructuur.
- [PostgreSQL inrichten en rechten](../pg/provision.md): organisaties, databases en rollen aanmaken en ingebouwde extensies activeren.
- [Verbinding en dagelijks gebruik](../pg/usage.md): gebruik van `psql`, taaldrijvers, vectorzoeken, geplande taken en facturage-inzage.
- [Productiecluster](../deploy/cluster.md): implementatie van een drie-knoop high-availability- of gescheiden opslag-/computecluster.

<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Klik om AnyDB gedistribueerde database te proberen" />
    </picture>
  </a>
</p>

# AnyDB

In het tijdperk van kunstmatige intelligentie verschuift de hoofdgebruiker van databases van mens naar agent.

Eén conversatie, één taak, één app-generatie: databases worden overal en altijd aangemaakt en blijven groeien.

Dit nieuwe model van oneindige databases doorbreekt rechtstreeks de traditionele database-architectuur:

- Werkbelasting die de enorme massa micro-databases niet aankunnen:

  Traditionele databases alloceren per instantie processen, gedeeld geheugen en verbindingspools; zelfs ongebruikt bezetten ze veel geheugen.

  Bij oneindige micro-databases die op elk moment worden aangemaakt en lange tijd in slaapstand staan, kloppen zowel de hardware als de rekening er niet.

- Hoge operationele complexiteit:

  Naarmate de ontwikkelkosten dalen, wordt 'met één zin een website bouwen' de norm.

  Omgevingen opzetten en sleutels configureren voor agents wordt een nieuwe operationele kostenpost.

  Databases, objectopslag, domeinnamen, certificaten, e-mail en geplande taken, en ga zo maar door.

  Meerdere services werken elk op hun eigen hand, wat de onderhoudskosten opdrijft.

- Beperkte schaalbaarheid:

  Oplossingen zoals [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) zijn gebouwd op SQLite en objectopslag. Hoewel ze licht van start gaan, is de capaciteit per database beperkt tot 10 GB en zijn schrijfhandelingen gebonden aan seriële single-point-verwerking.

  Zodra een ter hand aangemaakte applicatie een verkeerspiek of data-uitbraak doormaakt, stuit je al snel tegen de architecturale plafondgrenzen van capaciteit en doorvoer.

Een nieuw tijdperk vereist een nieuwe architectuur.

AnyDB is hiervoor geboren, van nul af opgebouwd op basis van Rust.

## Technische architectuur

AnyDB = objectopslag + database + serverless-functieleruntijd + geplande taken + e-mailserver + geautomatiseerd certificaatanvraag + domeinname-resolutie + …

### Objectopslaglaag

De objectopslaglaag is de persistente basis van het volledige systeem. Het is een peer-to-peer-knooppuntontwerp dat consensus bereikt zonder externe services, bewaart data op basis van erasure coding en gelaagde transparante compressie, en ondersteunt online hot-scaling zonder downtime.

#### S3-protocolcompatibiliteit

- Standaardinterface, kant-en-klaar:

  Extern native S3-protocolcompatibiliteit, met ondersteuning voor signature-based authenticatie, multipart-upload, versiebeheer, server-side encryptie, toegangsbeleid, cross-origin-configuratie en automatische levenscyclus-uitdatering en opruiming.

  Bestaande S3-clients en tools in alle talen kunnen zonder aanpassing direct verbinden.

- Gevorderde optimalisatie voor zowel kleine als grote objecten:

  Kleine objecten worden automatisch gebundeld en samengevoegd vóór schrijven, om een indexexplosie door een massa kleine bestanden te voorkomen; grote objecten gebruiken streamende I/O en laden het volledige bestand niet in het geheugen.

  Buckets en objectmetadata hergebruiken de gedistribueerde sleutel-waarde-laag; de daadwerkelijke datablokken worden rechtstreeks op de objectopslaglaag neergezet.

#### Erasure-coded opslag

- Flexibel instelbaar per clusteromvang:

  Erasure coding verdeelt een bestand in `K` datablokken en berekent `M` pariteitsblokken, voor een totaal van `K+M` fragmenten die verspreid worden opgeslagen op verschillende knooppunten of schijven.

  Of het beschadigde blok een datablok of een pariteitsblok is, zolang er niet meer dan `M` blokken tegelijk beschadigd zijn, kan de oorspronkelijke data volledig worden herbouwd uit willekeurige `K` resterende fragmenten.

  Bijvoorbeeld `2+1` (totaal 3): valt willekeurig 1 fragment uit, dan is herstel mogelijk uit de resterende 2. `4+2` (totaal 6): vallen willekeurig 2 fragmenten tegelijk uit, dan is volledig herstel nog steeds mogelijk.

  Standaardsingle-node gebruikt direct schrijven (`1+0`) zonder extra redundantie.

  Hoe meer knooppunten in het cluster, hoe meer pariteitsblokken zich over meer datablokken spreiden en hoe lager de opslagkosten per effectieve eenheid.

  Een klein cluster van 3 knooppunten kan `2+1` gebruiken, wat slechts 1,5x de ruimte vereist en 50% schijfruimte bespaart ten opzichte van drie-kopieën. Bij 6 of meer schijven kan `4+2` worden ingezet: met dezelfde 1,5x ruimte wordt het tegelijk falen van twee schijven getolereerd. Grote clusters van 10 of meer schijven kunnen `8+2` of `16+4` gebruiken, die slechts 1,25x ruimte nodig en meer dan 58% schijfruimte besparen ten opzichte van drie-kopieën.

- Omschakelen bij trage schijven en gelijktijdige lees:

  Het systeem volgt de gezondheid van elke schijf in real time en slaat trage of gebrekkige schijven automatisch over.

  Bij het lezen worden gelijktijdig uit meerdere schijven gegevens gehaald; zodra `K` fragmenten zijn bijeengezocht, wordt de volledige data onmiddellijk herbouwd, zonder dat één trage schijf de algehele respons vertraagt.

- Achtergrondherstel en automatisch doorgeven:

  Achtergrondtaken doen periodiek controle-rondes en repareren beschadigde of ontbrekende datafragmenten.

  Wanneer druk op online reads/writes wordt gedetecteerd, vertraagt het herstelproces zich automatisch en cedeert het de bandbreedte aan de werkbelasting.

#### Gelaagde transparante compressie

- Compressie per warmte-koud-niveau:

  De onderliggende laag integreert `mzstd` (Zstandard, puur Rust) en LZ4.

  Warme data gebruikt ultrahoge compressie om latensie laag te houden; warme-koude data gebruikt `mzstd` met hoge verhouding en ondersteunt gedeelde dictionaries. Voor veelvoorkomende data zoals databaseregisters, JSON, logs en tekst kan doorgaans nog eens 50% tot 75% ruimte worden bespaard.

- Oncomprimeerbare data automatisch overslaan:

  Comprimeerbare formaten zoals JPEG, PNG, WebP, MP4, GZIP en versleutelde high-entropy data worden automatisch herkend: als compressie geen winst oplevert, wordt de data zo opgeslagen zonder onnodige CPU-uren. Bij minimale compressiewinst wordt de oorspronkelijke data automatisch bewaard.

- Combinatie voor lagere kosten:

  Erasure coding gecombineerd met transparante compressie reduceert de schijfruimte voor veelvoorkomende tekst- en gestructureerde data doorgaans naar een kwart tot een achtste ten opzichte van een traditionele oncomprimeerde drie-kopieënoplossing.

#### Online hot-scaling en elegante uitfasering

- Nieuwe pool online upgraden (bijv. `2+1` naar `8+2`):

  De `K+M` van bestaande opslagpools blijft vast op schijf; schalen vereist geen heropbouw van oude schijven of herberekening van data.

  Na uitbreiding van het cluster voeg je nieuwe machines toe met een ruimere, ruimtebesparende verhouding (bijv. `8+2`) als nieuwe pool. Het systeem voert een pre-check: alle nieuwe knooppunten moeten online zijn, het aantal schijven moet kloppen en adressen mogen geen conflicten hebben. Daarna kan de pool atomaal live worden gezet, volledig zonder downtime.

  Elk knooppunt monitort continu in de achtergrond topologieveranderingen in het cluster. Bij toevoegen, verwijderen of adreswissel van knooppunten worden verbindingen automatisch en zonder herstart vernieuwd.

- Gewichtsgebonden aansturing voor nieuwe data:

  Elke pool kan een onafhankelijke schrijfweging krijgen. Na het live zetten van een nieuwe pool wordt de weging verhoogd zodat nieuwe data automatisch naar de ruimtebesparendere pool stroomt; bestaande data blijft in de oude pool en blijft leesbaar.

- Gespeedlimiteerde ontlading en veilige uitfasering van oude pools:

  Als een oude `2+1`-pool of een verouderde machine moet worden uitgefaseerd, zet je de poolweging op 0 en activeer je de ontlading.

  De achtergrond migratie van oude data naar de nieuwe pool verloopt met snelheidsbeperking, met ondersteuning voor hervatting na onderbreking en inhoudsverificatie. De index wordt geschakeld en daarna wordt de oude data verwijderd. Concurrente schrijvers worden automatisch vermeden; zodra alles is overgebracht, kan de oude pool veilig worden uitgefaseerd of de oude machine worden hergebruikt.

#### Consensusprotocol en consistente routing

- QuePaxa getuigen-consensus:

  Op basis van de eigen [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) wordt het clusterlidmaatschap, shard-toewijzing en primaire/standby-overgang beheerd, zonder een apart metadata-cluster.

  In normale omstandigheden is één netwerkreis genoeg om een commit te bevestigen; bij netwerkinstabiliteit of knooppuntuitval wordt automatisch geconvergeerd om split-brain te voorkomen.

- MementoHash consistente routing:

  Op basis van [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) worden shards gelijkmatig over knooppunten verdeeld, zonder een zware virtuele knooppuntring.

  Bij het toevoegen of uitschakelen van knooppunten wordt alleen de beïnvloede kleine datasubset gemigreerd, waardoor een schaaloperatie geen netwerkbreed data-verplaatsing veroorzaakt.

#### Lokale map en Linux bare-disk direct schrijven

Voor ontwikkeling en lichte deployments kunnen lokale mappen direct gelezen en geschreven worden, kant-en-klaar.

Een Linux-productiecluster kan direct blote schijven overnemen en de bestandssysteemlaag omzeilen, waarmee extra overhead wordt verminderd.

### Relationele database-laag

Bovenop de objectopslaglaag wordt een gedistribueerde relationele database gebouwd die inheems met PostgreSQL werkt, en die zowel lichtgewicht gebruik op één node als horizontale schaalbaarheid combineert.

#### PostgreSQL-compatibiliteit

- Inheemse protocol- en ecosysteemcompatibiliteit:

  Direct compatibel met het PostgreSQL-draadprotocol; `psql` en bestaande drivers in alle talen kunnen naadloos verbinden zonder dat businesscode herschreven hoeft te worden.

  Ondersteunt volledige transacties, query-optimalisatie, online tabelwijzigingen en logische replicatie; naast gebruik als standalone primaire database kan ook worden geabonneerd op bestaande PostgreSQL logische-replicatiestromen voor back-ups, read-only offloading of een soepele migratie.

- Ingebouwde extensies die direct bruikbaar zijn:

  We hebben de volgende veelgebruikte PostgreSQL-extensies in Rust herschreven en rechtstreeks in de engine ingebouwd, zonder externe dynamische bibliotheken te hoeven installeren; activering gebeurt via `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): vectoropslag en similariteitszoeken, geschikt voor agentengeheugen en semantische zoekopdrachten.
  - [pg_cron](https://github.com/citusdata/pg_cron): ingebouwde geplande taken in de database, met standaard Cron-syntaxis voor het periodiek uitvoeren van SQL.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): fuzzy tekstmatching en similariteitszoek op basis van trigrammen.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): veelgebruikte encryptie- en decryptiefuncties, waaronder hashes, encryptie en digestfuncties.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): genereert universeel unieke identificatoren (UUID's) in diverse standaardformaten.
  - [citext](https://www.postgresql.org/docs/current/citext.html): een stringtype dat hoofd- en kleine letters negeert, veel gebruikt voor e-mailadressen en gebruikersnamen.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): verwijdert accentmarkeringen in meertalige teksten om uniforme zoekresultaten te faciliteren.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): berekent de bewerkingsetaalfactor (edit distance) en klankverwantschap tussen strings.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): slaat lichte key-valueverzamelingen op in een enkele kolom.

  Daarnaast ondersteunt de engine inheems Chinese en meertalige full-text search en biedt een inheemse C-extensie-compatibiliteitslaag om externe PostgreSQL-extensies op verzoek te laden.

#### Key-value-engine op objectopslag

- Gedistribueerde engine gericht op objectopslag (zie [SlateDB](https://github.com/slatedb/slatedb)):

  Traditionele databases schrijven tabellen en indexen rechtstreeks als een verzameling lokale bestanden, wat beperkt wordt door de capaciteit van één node en het aantal beschikbare bestandshandels.

  AnyDB volgt de aanpak van [SlateDB](https://github.com/slatedb/slatedb) en bouwt een gedistribueerde LSM-engine direct bovenop de objectopslaglaag: schrijfoperaties worden eerst naar de write-ahead log (WAL) geschreven; nadat gegevens naar schijf zijn gesynchroniseerd, vormen zij onverzettelijke geordende databestanden en versielijsten, die allemaal in de objectopslaglaag worden neergelegd.

  In vergelijking met traditionele gedistribueerde databases met drie replicaties (waarbij gegevens in drie kopieën worden opgeslagen en elke kopie apart wordt samengevoegd), erven gegevens die direct op de objectopslaglaag worden geschreven van nature de voordelen van erasure coding en transparante compressie: meer dan de helft van de schijfruimte wordt bespaard en wordt de extra schrijf- en compute-overhead door samenvoeging van multiple replicaties geëlimineerd.

  Achtergrond-samenvoeging van databestanden en garbage collection hoeven slechts één keer uitgevoerd te worden; ze kunnen tevens worden afgedeeld aan een apart proces `anydb-compactd` dat op goedkope hardware asynchroon draait, zonder de CPU- en schijfbandbreedte van online queries te claimen.

- Objectopslag en database-engine geïntegreerd: de overhead van remote calls wordt geëlimineerd:

  De gangbare "database + cloud-objectopslag"-oplossingen vereisen bij elke WAL-flush of cold-data-fetch een HTTPS-aanvraag naar een externe S3-dienst, met domeinopzoeking, encrypti-handshake, handtekening-authentificatie en gateway-forwarding; een enkele request duurt doorgaans 10 tot 50 milliseconden, met een lange staart van vaak 50 tot 150 milliseconden of meer. Hoge schrijffrequenties genereren daardoor opmerkelijke API-aanspreekkosten.

  AnyDB integreert objectopslag en database-engine in één systeem en omzeilt de externe S3-gateway-keten volledig:

  Op een single-node of een hybride opslag-computenode roept de database-engine de objectopslaglaag rechtstreeks binnen hetzelfde proces aan, met nul netwerkserialisatie-overhead en directe lokale NVMe-lees- en schrijfoperaties; een enkele roundtrip ligt in de orde van 0,1 tot 0,5 milliseconden.

  In een multi-node-cluster, zelfs bij lees- en schrijfoperaties over meerdere machines, communiceren nodes onderling via lichte QUIC-binaire persistent connections (op het interne netwerk is de standaard directe overdracht zonder encryptie met CRC32C-verificatie; voor open-netwerkverkeer wordt mTLS op verzoek ingeschakeld). De roundtrip binnen een LAN bedraagt doorgaans 0,5 tot 2 milliseconden.

  Globaal geschat, in vergelijking met een architectuur met externe cloud-objectopslag, verlaagt AnyDB de latencie op de twee kernpaden — synchronisatie van de transactie-log naar schijf en cold-query fetch — doorgaans met een factor 10 tot 50 (van tientallen milliseconden naar sub-milliseconden of 1 tot 2 milliseconden), en worden de per-request kosten van externe objectopslag volledig geëlimineerd.

  In YCSB-benchmarktests op 8 cores bedraagt de mediaan-eind-naar-eind SQL-puntzoeklatencie ongeveer 0,13 ms en de mediaan voor gemengde lees/schrijfbelasting ongeveer 0,86 ms; het totale responsniveau benadert dat van een lokale database.

#### Twee-niveaus hybride cache met on-demand cold reads

- Twee-niveaus hybride cache (geheugen + lokale schijf) (zie [foyer](https://github.com/foyer-rs/foyer)):

  Om zowel de lage kosten en onbeperkte capaciteit van objectopslag te combineren met de lage latencie van een lokale database, heeft de engine, geïnspireerd door [foyer](https://github.com/foyer-rs/foyer), een per-core lock-free twee-niveaus hybride cache geïmplementeerd.

  Het eerste niveau gebruikt een inheemse `S3-FIFO`-cache in het geheugen; het tweede niveau gebruikt een lokale NVMe-zone-cache. Een frequentiefilter zorgt er alleen voor dat herhaaldelijk gearcade hotspot-data-blokken naar schijf worden geschreven, zodat incidentele grote tabelscans de hot-cache niet uitspoelen.

  Concurrente fetch-verzoeken voor hetzelfde datablok worden automatisch samengevoegd en gededupliceerd om cache stampedes bij hotspot-evicties te voorkomen.

- Fijnkorrelige on-demand cold reads:

  Bij een cache-miss op een cold query hoeft niet het volledige databestand te worden gedownload.

  Puntzoekoperaties worden uitgevoerd door exacte berekeningen in standaard data-blokken van 16 KB (instelbaar van 4 KB tot 64 KB) op te halen. Bij de eerste lees van de staart van een cold bestand worden de index en filters in één 64 KB-batch tegelijk opgehaald.

  Bij een range scan worden aangrenzende blokken automatisch samengevoegd tot een doorlopende leesbewerking van maximaal 1 MB, zodat zowel de koude-startlatentie als de sequentiële doorvoer gediend worden.

#### Stateless berekening en persistente garanties

- De rekenlaag is stateless: op elk moment op- en afschaalbaar, zonder last van uitval:

  De SQL-gateway voor verbindingen en query-uitvoering is volledig stateless; er wordt lokaal geen persistente data opgeslagen, en het aantal knooppunten kan naar verkeer worden aangepast.

  De key-value-rekenknooppunten voor shard-lees- en schrijfoperaties zijn evenmin afhankelijk van lokale schijven voor het opslaan van autoritatieve data: de schrijfbuffer in het geheugen en de tweestaps-cache zijn slechts versnellingslagen die op elk moment kunnen worden weggegooid. Knooppunten bedienen shards uitsluitend via een huur met exclusieve rechten.

  Als een rekenknooppunt onverwacht van stroom wordt voorzien, wordt gestopt of direct offline wordt gehaald, zijn handmatige herstelacties of het kopiëren van de lokale schijf niet nodig.

  Nadat de huurperiode van een oud knooppunt is verstreken (standaard 15 seconden, naar wens configureerbaar) of het knooppunt vrijwillig is gestopt en de overdracht is voltooid, nemen andere knooppunten in het cluster automatisch de shard over: eerst wordt op het objectopslagniveau het epoch-nummer atomaar verhoogd als barrière, waardoor eventuele vertraagde schrijfoperaties van het oude knooppunt direct worden afgewezen om split-brain te voorkomen; vervolgens wordt de meest recente manifestlijst uit de objectopslag opgehaald en de niet-flushte log opnieuw afgespeeld, waardoor de dienst snel is hersteld.

- Persistente garanties (nul gegevensverlies voor gecommitte transacties):

  Alle transactie-commits van de relationele database — of ze nu binnen een enkele shard of over meerdere shards plaatsvinden — worden verplicht via de synchrone groepscommit-route verwerkt: de pre-write logs van meerdere gelijktijdige transacties worden gebundeld en mogen pas na bevestiging van de persistente schrijf naar het objectopslagniveau een geslaagde commit aan de client retourneren.

  In een cluster met meerdere knooppunten worden logs redundant over meerdere machines op het onderliggende niveau opgeslagen. Zolang de client een geslaagde `COMMIT`-bevestiging ontvangt, gaan gecommitte data absoluut niet verloren, zelfs als het rekenknooppunt de volgende milliseconde van stroom wordt voorzien (nul gegevensverlies); niet gecommitte transacties worden na herstel automatisch teruggedraaid.

  De onderliggende key-value-engine biedt tevens een optionele asynchrone batcheschrijfmodus, die naar wens kan worden ingeschakeld voor cache-achtige scenario's die een zeer kort venster van gegevensverlies kunnen tolereren en maximale doorvoer nastreven. Standaard SQL-transacties garanderen daarentegen strikt synchrone schrijf naar de schijf.

#### Implementatie van gedistribueerde transacties

- Geen centrale tijdsynchronisatie en multiversion snapshots:

  AnyDB is niet afhankelijk van een aparte centrale tijdsynchronisatieserver, waardoor een centrale single point of failure en extra roundtrips voor het ophalen van tijdstempels tussen knooppunten worden vermeden.

  Elk knooppunt gebruikt een hybride logische klok (HLC) om wereldwijd monotoon stijgende versietijdstempels te genereren. Alle data wordt per key plus tijdstempel in meerdere versies bewaard; leesverzoeken lezen rechtstreeks de betreffende snapshotversie, zodat lezen en schrijven elkaar niet blokkeren.

- Lokale schrijfbuffer en lichtgewicht savepoints:

  Wijzigingen tijdens de transactie-uitvoering worden eerst gebufferd in een lokale overlaylaag en vervuilen de onderliggende opslag niet vóór de commit.

  Geneste `SAVEPOINT`-instructies en gedeeltelijke rollbacks keren alleen de door de betreffende subtransactie aangebrachte wijzigingen terug; de overhead is evenredig met de omvang van de wijzigingen in de subtransactie, wat geschikt is voor complexe bedrijfslogica en foutafhandeling.

- Snel pad zonder coördinatie voor een enkele shard:

  De overgrote meerderheid van transacties binnen een enkele database of shard vereist geen ingewikkelde two-phase commit.

  Als bij de commit alle wijzigingen tot dezelfde shard behoren, verifieert de engine binnen die shard sequentieel schrijfconflicten en voorafgaande voorwaarden. Een enkele synchrone groepscommit schrijft de log en de wijziging wordt atomaal van kracht — zonder extra transactiestatusrecords of coördinatiekosten tussen knooppunten.

- Two-phase commit naar wens voor meerdere shards:

  Als een transactie tegelijkertijd meerdere shards wijzigt, wordt automatisch overgeschakeld op een two-phase commit met de primaire sleutel als enig atomair commitpunt:

  Fase 1 (voorbereiden): er wordt gelijktijdig naar alle betrokken shards een persistente intentielock (met de positie van de primaire sleutel en een vervaltijd) en een voorlopig record geschreven en synchroon naar de schijf geflush. Als een shard een conflict signaleert, wordt onmiddellijk afgebroken en worden de intentielocks opgeruimd.

  Fase 2 (atomaire commit via de primaire sleutel): naar de shard met de primaire sleutel worden de gecommitte status en het commit-tijdstempel geschreven en synchroon naar de schijf geflush. Zodra deze stap is geslaagd, geldt de volledige gedistribueerde transactie als atomaal van kracht. Zelfs als het coördinerende knooppunt dan crasht, vragen latere verzoeken die resterende intentielocks tegenkomen automatisch de status van de primaire sleutel op en zetten de commit door of ruimen verlopen locks op.

  Fase 3 (activeren in de overige shards): de intentielocks in de overige betrokken shards worden gelijktijdig omgezet in officiële dataversies en de lock-records worden opgeruimd.

- Volledige isolatieniveaus en pessimistische rijlocks:

  Native ondersteuning voor de PostgreSQL-standaard `READ COMMITTED` (standaard; elke instructie leest de nieuwste gecommitte snapshot), `REPEATABLE READ` (transactieniveau snapshotisolatie) en de gedistribueerde `SERIALIZABLE` (verifieert bij de commit de leesverzameling en de predicat-epoch om write skew te voorkomen).

  Tevens worden pessimistische rijlocks met `SELECT ... FOR UPDATE` en `FOR SHARE` ondersteund; updates aan hotspots met hoge concurrentie worden direct in een wachtrij voor locking geplaatst, zodat nutteloze optimistische retries worden vermeden.

#### Oneindige databases en oneindige tabellen

In natieve PostgreSQL moet voor elke nieuwe database of tabel een nieuwe map, meerdere fysieke bestanden en een kopie van de systeemcatalogus in het bestandssysteem worden aangemaakt, wat enkele MB schijfruimte en aanzienlijk resident geheugen en bestandshandles in beslag neemt. Bij tienduizenden objecten worden knooppunten overbelast.

In AnyDB zijn elke organisatie, database en tabel slechts een lichtgewicht genummerd prefix binnen een uniforme, geordende keyspace. Alle rijdata, indexen en systeemcatalogi worden opgeslagen met een uniforme key-value-codering.

Het aanmaken van een database of tabel genereert geen fysieke bestanden en reserveert geen aparte processen of vaste geheugenpools: een nieuwe lege organisatie of lege database voegt slechts ca. 1 KB metadata toe op de schijf; een nieuwe lege tabel slechts enkele honderden bytes metadata over de tabelstructuur.

Metadata en datablokken worden op het moment van gebruik geladen en bij inactiviteit automatisch uit het geheugen verwijderd. Zelfs wanneer miljoenen door agents aangemaakte databases en tabellen lange tijd inactief blijven, is de geheugenvoetafdruk bij afwezigheid van verzoeken vrijwel nul. Bij binnenkomst van een verzoek wordt direct gereageerd, en bij piekbelasting schalt het onderliggende shard-mechanisme automatisch horizontaal op.

#### Toekomstige plannen

Op dezelfde infrastructuur wordt in een later stadium ondersteuning voor de Valkey-, MariaDB- en Oracle-protocollen toegevoegd.

Dit houdt niet in dat meerdere databases simpelweg in één proces worden gestouwd, maar is een gevolg van de decoupled architectuur op het onderliggende niveau:

- Decoupling van protocol en storage-uitvoering:

  Objectopslag, gedistribueerde transactie key-value, indexen, full-text search en de algemene SQL-queryplanner en -executor zijn allemaal ontkoppeld van het concrete database-protocol.

  Voor de integratie van een nieuw databaseprotocol is alleen de bijbehorende netwerkprotocol- en syntaxisdialectaadapter nodig; de bewezen storage- en execution-kernel wordt direct hergebruikt.

- Uniforme multi-tenancy en keyspace-isolatie:

  Netwerkluisteren, organisatie-isolatie, machtigingscontrole en real-time verbruiksmeting zijn vanaf het begin geabstraheerd per engine-type. Verschillende protocollen slaan data op met een eigen keyspace-prefix, zonder elkaar te beïnvloeden.

  Wanneer in de toekomst meerdere databaseprotocollen worden ingeschakeld, hoeft slechts één storagecluster en één operationeel systeem te worden onderhouden; er is geen aparte implementatie of back-up per database nodig.

### Serverless-function-runtimelaag

De open-source engine [workerd](https://github.com/cloudflare/workerd) van Cloudflare is geïntegreerd als serverless-function-runtime, waardoor agents en ontwikkelaars bedrijfslogica direct naast de data kunnen implementeren.

- Rechtstreekse verbinding in hetzelfde proces met database, objectopslag en e-mail:

  De functie wordt uitgevoerd binnen hetzelfde servicesysteem van AnyDB en kan via ingebouwde bindingen direct toegang krijgen tot de database (alleen-lezen of lezen/schrijven), objectopslag-buckets en e-mailvermogendheid van de eigen organisatie.

  De bedrijfscode hoeft geen externe verbindingsstrings en een reeks API-sleutels van derden meer samen te stellen, en bespaart de extra latentie van gateways over externe netwerken.

  Daarnaast worden encryptiesleutelbeheer, standaard `fetch`-verzoeken en controle van uitgaande netwerkregeleisen aangeboden.

- Atomaire publicatie en transactie-gebaseerde event-triggering:

  Codepakketten worden atomair gepubliceerd en gewisseld via een versielijst; bij implementatie worden de bijbehorende geplande taken automatisch gesynchroniseerd.

  Er is een ingebouwd event-triggeringmechanisme op basis van een transactie-uitgaande wachtrij in de database: wanneer bedrijfslogica naar de database schrijft, wordt in dezelfde transactie een trigger-event geregistreerd, zodat datacommit en functie-triggering strikt consistent blijven. Bij mislukte aflevering worden pogingen automatisch met exponentiële back-off herhaald.

- Multi-tenancy-isolatie en resource-governance:

  Wordt uitgevoerd in een V8-geïsoleerde sandbox, met per core een limiet op het aantal gelijktijdige instanties. Het geheugen per instantie (standaard 64 MB) en de maximale uitvoeringstijd per aanroep (standaard 30 seconden) worden begrensd, zodat een abnormaal script het knooppunt niet kan overbelasten.

### Laag voor geplande taken

Een uniforme planningslaag bovenop een gedistribueerde sleutel-waardebasis; één engine dekt zowel periodieke database-taken als geplande activering van serverloze functies, zonder dat een apart extern planningsysteem nodig is.

- Compatibel met `pg_cron` en serviceoverschrijdende planning:

  Native compatibiliteit met `pg_cron` 1.6 in de database; met standaard SQL kunnen periodieke en eenmalige geplande taken worden beheerd en kan de uitvoeringsgeschiedenis worden opgevraagd.

  Dezelfde planningsengine kan ook op schema basis serverloze functies of eventstromen rechtstreeks activeren, geschikt voor periodieke gegevensopruiming, geplande rapportaggregatie en het op vaste tijden activeren van agents.

- Gedistribueerde bescherming tegen dubbele uitvoering en zelfherstel bij storingen:

  De planningsstatus wordt persistent opgeslagen in gedistribueerde sleutel-waardeshards, met shard-epoch-barrières en taakleases (standaard 30 seconden) voor het claimen van uitvoering.

  Elke verlopen taak wordt op hetzelfde tijdstip slechts één keer door een legitiem hoofd-knooppunt geclaimd; als het uitvoerende knooppunt onderweg uitvalt, neemt een ander knooppunt na het verstrijken van de lease automatisch over, zonder dat taken worden overgeslagen of dubbel uitgevoerd.

- Eventgestuurde activering en beheer van gelijktijdigheid:

  De planningslus slaapt en wordt precies gewekt op het vroegst vervallende tijdstip; nieuwe taakinschrijvingen of shardwisselingen worden onmiddellijk verwerkt, waardoor de CPU-belasting door frequent pollen zonder activiteit wordt vermeden. Tegelijkertijd wordt het maximale aantal gelijktijdige taken per machine beperkt om te voorkomen dat een geconcentreerde triggergolf de downstreamdiensten overbelast.

### E-mail, certificaten en domeinnaamresolutie

Voor het scenario "met één opdracht een volledige website live zetten": schakel de componenten naar behoefte in en vul zo de gangbare netwerk- en communicatie-infrastructuur voor de websitebackend aan, met dezelfde opslag en hetzelfde multi-tenant-beveiligingssysteem:

- E-maildienst: schakel naar behoefte inkomende en uitgaande e-mail in; ondersteunt koppeling met serverloze functies voor e-mailverwerking.
- Geautomatiseerde certificaataanvraag: TLS-certificaten voor domeinen worden centraal geverifieerd, opgeslagen en uitgereikt, waarmee het HTTPS-beheer voor meerdere domeinen wordt vereenvoudigd.
- Autoritatieve domeinnaamresolutie: een ingebouwde UDP/TCP-authoritatieve DNS-dienst maakt samen met de database en objectopslag een complete websitehostingoplossing mogelijk.

### Multi-tenant-beheerlaag

Een uniform multi-tenant-mechanisme doorloopt alle protocollen en stelt een groot aantal organisaties in staat om veilig hetzelfde cluster te delen.

- Lichtgewicht isolatie:

  Gegevensruimtes en rechten worden per organisatie en database geïsoleerd; inactieve organisaties nemen vrijwel geen permanente threads of geheugen in beslag.

- Timeouts en quota's:

  Timeouts kunnen op vier niveaus worden ingesteld (organisatie, database, rol en sessie), met een uniforme beperking van de resourcequota's voor PostgreSQL en S3.

- Realtime meting:

  Het verbruik van rekenkracht, lees- en schrijfactiviteit en opslag wordt continu per organisatie geregistreerd, zodat het eenvoudig kan worden gekoppeld aan facturering en kostenverdeling.

### Hoe de lagen worden geïntegreerd

De indeling in lagen betekent niet dat meerdere microservices heen en weer moeten communiceren. AnyDB integreert alle functionaliteiten tot één geheel via twee mechanismen.

- Directe aanroep binnen hetzelfde proces en transparante overschakeling tussen knooppunten:

  Bij een single-machine-installatie worden de lagen binnen hetzelfde proces rechtstreeks aangeroepen, zonder overhead door netwerkserialisatie.

  Na uitbreiding over meerdere machines schakelt dezelfde interface automatisch over op QUIC-netwerkaanroepen tussen knooppunten (in het lokale netwerk standaard zonder encryptie + CRC32C-verificatie om de overhead te verlagen; over het openbare internet wordt tweerichtings-TLS-encryptie en -authenticatie ingeschakeld), waarbij de logica in de bovenliggende layers ongewijzigd blijft.

- Naar behoefte uitsnijden en rollen via een mappenstructuur:

  De server ondersteunt het tijdens het compileren naar behoefte uitsnijden van modules; op runtime bepaalt alleen het plaatsen van het bijbehorende `.nt`-bestand in de configuratiemap de rol van de lokale machine.

  Met dezelfde image kan zowel een alles-in-één enkel knooppunt worden gestart als een opdeling in puur opslagknooppunten, consensus-witnessknooppunten, achtergrondsamenvoegingsknooppunten of stateless protocolgateways.

## Architectuurvoordelen

### Microdatabases met hoge dichtheid en extreem laag inactief verbruik

- Extreem lage basislading per core:

  De basis is gebouwd op de zelfontwikkelde single-threaded runtime per core [hio](https://atomgit.com/anydb/hio); het permanente geheugengebruik per core is minder dan 64 KB en de planning binnen een core is lock-free.

  In een vergelijking over 11 echte machines op verschillende platforms en 103 benchmarkscenaria is de prestatie gemiddeld ×1,4 keer zo hoog als die van gangbare Rust-asynchrone runtimes.

- Een groot aantal inactieve verbindingen neemt vrijwel geen geheugen in beslag:

  Op Linux beslaan 20.000 inactieve TCP-verbindingen in de praktijk slechts 311,2 KiB heapgeheugen, wat neerkomt op 15 bytes per verbinding (zie [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Sessies die lange tijd inactief blijven, worden automatisch gedehydrateerd en in slaapstand gebracht, waarna het vrijgekomen fysieke geheugen wordt teruggegeven aan het besturingssysteem.

- Inactieve microdatabases vereisen geen permanente processen:

  Organisaties en databases worden lichtgewicht geïsoleerd binnen één uniforme sleutelruimte; voor inactieve databases worden geen afzonderlijke processen of vaste geheugenpools toegewezen, waardoor één machine een groot aantal slapende databases kan huisvesten.

### Sterk verlaagde opslagkosten

- Erasure coding gecombineerd met transparante compressie:

  Erasure coding bespaart al 50% tot meer dan 58% schijfruimte ten opzichte van de traditionele drievoudige replicatie; daarbovenop gelaagde transparante compressie met `mzstd` en LZ4 reduceert de werkelijke schijfbelasting voor gestructureerde gegevens en tekst tot een kwart of zelfs een achtste van de traditionele, niet-gecomprimeerde drievoudige replicatie.

- Geen facturen meer voor externe objectopslag:

  Gegevens worden rechtstreeks op de eigen schijven opgeslagen, waardoor de verzoekskosten en uitgaande-traffickosten van externe cloudobjectopslag vervallen.

### De limiet van een enkele database doorbreken en soepel horizontaal schalen

- Een zeer lichte start, geen databasemigratie bij piekverkeer:

  In tegenstelling tot oplossingen waarbij een enkele database beperkt is tot 10 GB met een enkel schrijfpunt, is de basis van AnyDB van nature gebouwd op gedistribueerde shardopslag.

  Microdatabases die ter plekke worden aangemaakt, schalen bij een plotse verkeerspiek automatisch over meerdere shards en knooppunten heen, zonder downtime voor opsplitsing of migratie tussen engines.

- Ontkoppeling van achtergrondsamenvoeging en online queries:

  De schijv-intensieve samenvoeging en recycling van gegevens kunnen worden verplaatst naar aparte, goedkope machines, waardoor de querylatentie bij hoge gelijktijdigheid stabiel blijft.

### Eén basis voor de volledige stack, met lagere operationele kosten

- Geen noodzaak meer om meerdere externe diensten bij elkaar te voegen:

  Eén image omvat op uniforme wijze een database (inclusief vector- en fulltextzoekfuncties), S3-objectopslag en naar behoefte in te schakelen domeinnaamresolutie, geautomatiseerde certificaataanvraag, e-mail, geplande taken en een runtime voor serverloze functies.

  Er hoeven geen sleutels meer herhaaldelijk te worden geconfigureerd voor een tiental externe clouddiensten; voor elke organisatie kunnen autorisaties, limieten en intrekking centraal en met één klik worden beheerd.

- Native bescherming en meting op basis van verbruik:

  Timeouts op vier niveaus, resourcequota's en realtime verbruiksmetingen dekken alle protocollen; ongecontroleerde taken worden tegengehouden en facturering op basis van het werkelijke verbruik wordt mogelijk gemaakt.

## Handleiding voor ontwikkeling op één machine

De officiële image is gepubliceerd op [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`) en is beschikbaar voor zowel Linux AMD64 als ARM64; de image is gebouwd op basis van de niet-privilege `distroless`.

De image bevat de server `anydbd`, de client `anydb` en een standaardconfiguratie voor één knooppunt; bij het opstarten worden objectopslag, PostgreSQL, de S3-gateway en de beheer- en monitoringinterfaces ingeschakeld.

### Opstarten met één enkele opdracht

Haal de image op en start een enkel-knooppuntinstantie met een persistent volume; vervang het wachtwoord door uw eigen wachtwoord:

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

De standaard blootgestelde lokale poorten zijn:

- `127.0.0.1:5432`: invoerpunt voor het PostgreSQL-protocol; de standaardgebruiker en -databasenaam zijn beide `anydb`.
- `127.0.0.1:9000`: invoerpunt voor S3-objectopslag; SigV4-signatuurverificatie is standaard ingeschakeld.
- `127.0.0.1:9187`: beheerinterface voor operationele taken, met `/livez` voor liveness-detectie, `/healthz` voor readiness-detectie en `/metrics` voor monitoringmetrieken.

Als u de gegevens rechtstreeks aan een map op de hostmachine wilt koppelen, wordt aanbevolen om dezelfde `--user` op te geven als de huidige gebruiker, zodat een container zonder privileges (standaard UID `65532`) niet aan de schrijfrechten tekortkomt:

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

### De gezondheid van het knooppunt controleren

Bevestig de gereedheid van de knooppunten en bekijk de metriekenoutput:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

U kunt ook het ingebouwde diagnostische commando van de image direct uitvoeren om de PostgreSQL-protocolstack te controleren:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Verbind met de database en verifieer de persistentie

De image bevat de client `anydb`. Zelfs als `psql` niet op de hostmachine is geïnstalleerd, kunt u direct tabellen aanmaken en queries uitvoeren:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Als op uw machine `psql` of een PostgreSQL-driver voor een willekeurige taal aanwezig is, verbindt u op de standaardwijze:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Start de container opnieuw en bevestig dat de gegevens zijn gepersisteerd in de onderliggende objectsegmentopslag:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Ervaar multi-organisatiebeheer en de S3-gateway

Maak met de ingebouwde client een organisatie aan en bekijk de organisatielijst:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Controleer de poort van de S3-gateway op hetzelfde knooppunt. Anonieme toegang tot het rootpad levert volgens de S3-spec `403 AccessDenied` op, wat aangeeft dat de authenticatieketen actief is:

```sh
curl -i http://127.0.0.1:9000/
```

Nadat er toegangssleutels voor de organisatie zijn uitgegeven, richt u de endpoint van elke S3-compatibele SDK of commandline-tool op `http://127.0.0.1:9000` om binnen dezelfde instantie objecten te lezen en te schrijven.

### Gebruik Compose om een lokale ontwikkelomgeving te orkestreren

Voor langdurige lokale ontwikkeling wordt aanbevolen `compose.yaml` te gebruiken voor het beheren van wachtwoorden, datavolumes en healthchecks:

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

Start de omgeving en wacht tot de healthcheck is geslaagd:

```sh
docker compose up -d --wait
docker compose ps
```

Als u een een-klikorkestratie wilt met een wachtwoordvrije webconsole (zoals pgAdmin 4, DbGate, etc.) of een native PostgreSQL-contrastomgeving, gebruikt u direct het aparte [containerdeployrepository](https://github.com/anydb-run/docker) (China-mirror: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Handleiding voor clusterimplementatie

De overstap van een enkel knooppunt naar een cluster vereist geen vervanging van de image of de introductie van externe coördinatiecomponenten.

U hoeft voor elke host slechts een [NestedText](https://nestedtext.org/)-configuratiemap voor te bereiden en te mounten op `/etc/anydb` om een HA-cluster met drie knooppunten op te starten, of dit verder te splitsen in een opslag/reken-architectuur.

### Planning van poorten en netwerk

Naast de externe poorten (`5432`, `9000`, `9187`) gebruiken de QUIC-communicatie tussen knooppunten drie opeenvolgende UDP-poorten vanaf `peer_listen` (standaard `9200` tot `9202`).

Zorg vóór de implementatie dat deze UDP-poortgroep wordt toegelaten in de interne firewall van het cluster.

### Scenario 1: Symmetrisch HA-cluster met drie knooppunten

Stel dat de drie interne hosts `10.0.0.1` (knooppunt 1), `10.0.0.2` (knooppunt 2) en `10.0.0.3` (knooppunt 3) zijn. Samen vormen ze een quorumconsensus met drie kopieën en een `2+1`-erasure-code-objectpool, waardoor een uitval van één knooppunt geen gegevensverlies of serviceonderbreking oplevert.

Maak op knooppunt 1 de configuratiemap `./conf` aan en schrijf de volgende vier bestanden:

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

Gebruik op knooppunten 2 en 3 dezelfde map, maar wijzig in `node.nt` de `node_id` en `peer_listen` respectievelijk naar `2` / `10.0.0.2:9200` en `3` / `10.0.0.3:9200`.

Mount op de drie hosts respectievelijk de lokale configuratie- en datamappen en start de containers in hostnetwerkmodus:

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

Nadat alle drie de knooppunten zijn gestart, verifieert u de gereedheidsstatus en de leden van de quorumconsensus:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Schrijft u op dit punt gegevens naar poort `5432` of `9000` van een willekeurig knooppunt, dan worden ze automatisch via shard-routing en de objectlaag over knooppunten gepersisteerd. De applicatietijde koppelt een gewone Layer-4-loadbalancer vóór het front om een uniform extern toegangspunt te bieden.

### Scenario 2: Opsplitsing per rol in een opslag/rekencluster

Wanneer de datadoorvoer verder toeneemt, kunnen de stateful opslag en de stateless rekenonderdelen afzonderlijk worden geïmplementeerd, zodat elke laag onafhankelijk op- en afschaalbaar is.

- Onafhankelijke stateless protocolgateway (bijv. knooppunt 4 `10.0.0.4`):

  Schakel in `node.nt` de lokale opslag en consensus uit, behoud alleen de routeringslijst naar het backendcluster en plaats in de configuratiemap uitsluitend `pg.nt` of `s3.nt`.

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

- Onafhankelijk asynchroon compactatieknooppunt:

  Configureer `compact.nt` op een low-cost machine en voer `anydbd --roles compact` of de afzonderlijke daemon `anydb-compactd` uit.

  Verplaats LSM-merging en garbage collection van de online query-knooppunten.

- Tweerichtings-TLS-versterking tussen datacenters:

  Bij communicatie tussen knooppunten over het publieke internet moet u in het `tls`-blok van `node.nt` een volledige `peer_ca_cert`, `peer_cert` en `peer_key` configureren om tweerichtingsauthenticatie en encryptie van de QUIC-verbindingen tussen knooppunten in te schakelen.

- Direct schrijven naar bare NVMe op Linux:

  Productie-opslagknooppunten kunnen in `obj.nt` onder `nvme_li` het pad van een bare blockdevice specificeren.

  Bij de eerste initialisatie van een lege bare schijf moet de apparaatidentiteit expliciet worden bevestigd via `--roles obj --init-raw-cluster <32-hexadecimale cluster-ID> --init-raw-device <hoofdapparaatnummer:subapparaatnummer:aantal bytes>` om onbedoeld schrijven naar de systeemschijf te voorkomen.

### Snelle referentie van configuratie-opties

Uitleg van veelgebruikte velden in `node.nt`:

- `node_id`: Uniek knooppunt-ID binnen het cluster.
- `worker_core_cnt`: Aantal werkcores. Het systeem bindt aan elke werkcore een onafhankelijke event loop en reserveert extra infrastructurele cores voor achtergrondrecycling en wijzigingsstromen.
- `pin_cpu_li`: Optionele lijst voor CPU-corebinding (bijv. `1,2,3,4`), gebruikt voor core-isolatie in productieomgevingen.
- `keyspace_prefix`: Logische prefix die door alle engines wordt gedeeld voor de keyspace.
- `data_dir`: Pad voor het opslaan van lokale objectsegmenten en directorymetagegevens.
- `admin_listen`: Luisteradres voor healthchecks, monitoringmetrieken en beheerinterfaces.
- `peer_listen`: Luisteradres voor het interne QUIC-kanaal tussen knooppunten.
- `consensus`: Cluster-ID `cluster_id`, consensusleden `consensus_peer_li`, seed-adressen `seed_li`, getuigenlijst `witness_li` en het initiële aantal shards `shard_count`.
- `tls`: Beveiligingsconfiguratie voor transport tussen client en knooppunt, inclusief `mode` (`disabled`, `allow`, `require`), `cert`, `key` en voor tweerichtingsauthenticatie tussen knooppunten `peer_ca_cert`, `peer_cert`, `peer_key`.
- Optionele rolbestanden: In dezelfde map kunnen naar behoefte `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` en `mail.nt` worden toegevoegd of verwijderd.

## Bouwen vanuit broncode

Als u de binarygrootte per rol wilt afstemmen of wilt bijdragen aan de kernelontwikkeling, initialiseert u in de rootmap van het hoofdrepository en compileert u:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Voorbeelden van onafhankelijke builds per rolcombinatie:

```sh
# Bouw alleen de opslagbasis (objecten, key-value, consensus en compactatie)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Bouw alleen de PostgreSQL- en S3-gateways
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Instructies voor de verificatie van de single-repo-werkruimte, het per module uitvoeren van tests en offline builds, zie [Single-repo build en test](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Gerelateerde repositories en verdere lectuur

- [Officiële Docker Hub-images](https://hub.docker.com/r/anydb/anydb): vooraf gebouwde images voor Linux AMD64 en ARM64.
- [Containerorchestratie en ontwikkelomgeving met één klik](https://github.com/anydb-run/docker): ontwikkel-orchestratie voor single-node en twee-database-configuraties, een native PostgreSQL-vergelijkingsomgeving en een webconsole.
- [Compatibiliteitstestpakket](https://atomgit.com/anydb/compat): end-to-end compatibiliteitsverificatie voor echte drivers en open-source-applicaties.
- [Prestatie-evaluatieworkspace](https://atomgit.com/anydb/bench): benchmarktests met YCSB, TPC-H en gemengde objectopslagworkloads.

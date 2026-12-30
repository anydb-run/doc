<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/nl/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/nl/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/nl/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/nl/mobile.24.svg" width="100%" alt="Klik om de AnyDB gedistribueerde database uit te proberen" />
    </picture>
  </a>
</p>

# AnyDB

In het tijdperk van kunstmatige intelligentie verschuift de hoofdgebruiker van databases van mens naar agent.

Eén conversatie, één taak, één app-generatie: databases worden overal en altijd aangemaakt en blijven groeien.

Dit nieuwe model van oneindige databases doorbreekt rechtstreeks de traditionele database-architectuur:

- Werkbelasting die de enorme massa micro-databases niet aankunnen:

  Traditionele databases alloceren per instantie processen, gedeeld geheugen en verbindingspools; zelfs ongebruikt bezetten ze veel geheugen.

  Gesteld voor een onbeperkt aantal microdatabases die willekeurig worden aangemaakt en langdurig in sluimerstand verkeren, schiet de hardware tekort en kan men slechts onmachtig toekijken.

- Hoge operationele complexiteit:

  Naarmate de ontwikkelkosten dalen, wordt 'met één zin een website bouwen' de norm.

  Omgevingen opzetten en sleutels configureren voor agents wordt een nieuwe operationele kostenpost.

  Databases, objectopslag, domeinnamen, certificaten, e-mail en geplande taken, en ga zo maar door.

  Meerdere services werken elk op hun eigen hand, wat de onderhoudskosten opdrijft.

- Beperkte schaalbaarheid:

  Oplossingen zoals [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) zijn gebouwd op SQLite en objectopslag. Hoewel ze licht van start gaan, is de capaciteit per database beperkt tot 10 GB en zijn schrijfhandelingen gebonden aan seriële single-point-verwerking.

  Zodra een ter hand aangemaakte applicatie een verkeerspiek of data-uitbraak doormaakt, stuit je al snel tegen de architecturale plafondgrenzen van capaciteit en doorvoer.

Een nieuw tijdperk vereist een nieuwe architectuur.

AnyDB is hier specifiek voor ontworpen, opgebouwd in Rust vanaf nul, en ontwikkeld als een full-stack-platform voor het tijdperk van kunstmatige intelligentie met ondersteuning voor onbeperkte databases.

AnyDB = objectopslag + database + serverless-functieleruntijd + geplande taken + e-mailserver + geautomatiseerd certificaatanvraag + domeinname-resolutie + …

## Architectuurvoordelen

### Onbeperkte databases en onbeperkte tabellen

Bij traditionele databases moet voor elke nieuwe database of tabel een nieuwe map en meerdere fysieke bestanden in het bestandsysteem worden aangemaakt, evenals een kopie van de systeemcatalogus. Dit kost enkele MB schijfruimte en een aanzienlijke hoeveelheid geheugen en bestandsdescriptors. Bij duizenden databases en tabellen wordt de knooppunt zodanig belast dat deze faalt.

In AnyDB is elke organisatie, database en tabel slechts een licht genummerde voorvoegsel in een geïntegreerde sleutelruimte, zonder fysieke bestanden te creëren en zonder toewijzing van aparte processen of vaste geheugenpools.

Een nieuwe lege organisatie of lege database voegt slechts circa 1 KB metadata toe op de schijf; een nieuwe lege tabel voegt slechts enkele honderden bytes metadata toe.

Gegevens en metadata worden op verzoek geladen en bij inactiviteit automatisch vergeten: zelfs als er miljoenen door agents aangemaakte, langdurig inactieve databases en tabellen in de cluster rusten, is het geheugengebruik zonder aanvragen vrijwel nul en wordt bij aanvragen direct gereageerd.

### Eén basis voor de volledige stack, met lagere operationele kosten

Eén image bevat een volledige website-backendstack, inschakelbaar op aanvraag:

- Gedistribueerde relationele database (PostgreSQL-compatibel, met ingebouwde vector- en full-text-zoekfunctionaliteit)
- Valkey key-value-lezen/schrijven, Lua-scripting en read-only replica's
- S3-compatibele objectopslag
- Serverless-functierunttijd
- Gedistribueerde geplande taken
- E-mailservice
- Automatische certificaataanvraag
- Autoritatieve domeinopzoeking

Centrale beheersing van rechten, quotum en intrekking voor alle diensten binnen één organisatie.

Door de serverless-functierunttijd, de database-engine en de objectopslag in hetzelfde proces te integreren, vallen cross-service-communicatiekosten direct weg, wat een aanzienlijke prestatieverhoging oplevert:

- Eliminatie van meervoudige netwerksprongen en gateway-overhead:

  In traditionele cloud-architecturen moet een functie die de database queryt via het netwerk, TLS-handshakes en een connection pool proxy (binnen hetzelfde datacenter meestal 1 tot 5 milliseconden, cross-regionaal of via een HTTP-gateway vaak 10 tot 30 milliseconden); lees- en schrijfoperaties op cloud-objectopslag door functies of de database gaan via HTTPS, signatuur-authenticatie en gateway-forwarding (per enkele operatie 10 tot 50 milliseconden, in de staartdistributie vaak 50 tot 150 milliseconden).

  Een zakelijke aanvraag met slechts een paar databasequeries en één of twee bestandslees/schrijfoperaties kost alleen al door de cross-service-netwerkreislaten tientallen tot honderden milliseconden.

- In-proces directe verbinding, met aanzienlijk lagere latentie:

  AnyDB integreert de ingebouwde `workerd`-funktierunttijd, de database-engine en de objectopslag in hetzelfde proces en deelt één enkele `hio`-eventloop. Functies die de database, objectopslag en eventtriggers van het lokale knooppunt aanspreken, gebruiken directe in-proceskanalen: geen HTTP, geen extra encryptie-handshakes, geen externe gateway-forwarding.

  Binnen een knooppunt daalt een enkele databasequery of objectlees/schrijfoperatie naar het niveau van 0,1 tot 0,5 milliseconden (in een cluster via interne QUIC-verbindingen tussen knooppunten slechts 0,5 tot 2 milliseconden).

  Tegenover een traditionele multi-service-architectuur kan de latentie per opslag- en databasecommunicatiestuk met een factor 10 tot 50 worden verlaagd; voor typische API's en agent-taken die binnen één verzoek opeenvolgend de database raadplegen, bestanden lezen/schrijven en callbacks activeren, kan de totale responstijd doorgaans met een factor 5 tot 20 worden verbeterd, en de staartlatentie bij hoge concurrentie wordt aanzienlijk ingeperkt.

### Sterk verlaagde opslagkosten

- Objectopslag: erasure coding met gelaagde transparante compressie

  In vergelijking met traditionele drievoudige replicatie die 3 keer de schijfruimte in beslag neemt, vereist erasure coding slechts 1,5 keer (kleine clusters `2+1`, `4+2`) of zelfs 1,25 keer (grote clusters `8+2`, `16+4`), wat alleen op het redundante opslagpatroon al 50% tot 58% of meer ruimte bespaart.

  In combinatie met de in pure Rust geïmplementeerde `mzstd`- en LZ4-gelaagde transparante compressie besparen log-, JSON- en tekstobjecten doorgaans nog eens 50% tot 75% (reeds gecomprimeerde audio, video en afbeeldingen worden automatisch overgeslagen, zonder verspil van rekenkracht).

- Relationele database: aanzienlijke kostenreductie ten opzichte van traditionele PostgreSQL-drievoudige replicatie

  Traditionele high-availability PostgreSQL gebruikt doorgaans een 'één primaire, twee slaven' drievoudige replicatie-opzet, waarbij tabeldata, indexen en logbestanden allemaal in drie exemplaren worden opgeslagen.

  Daarnaast activeert PostgreSQL standaard alleen per-waarde compressie (TOAST, met `pglz` of `lz4`) voor velden groter dan 2 KB; in gewone bedrijfstabellen worden de meeste kleine rijen, korte teksten en indexpagina's grotendeels niet gecomprimeerd.

  AnyDB comprimeert tabellen en indexen per datablok als geheel, met gelaagde compressie (LZ4 voor de hot layer, `mzstd` met een hogere compressieverhouding voor de warm/koud layer, met ondersteuning voor gedeelde dictio's), schrijft daarna via erasure coding (1,5x of 1,25x) naar schijf en vereist achteraf slechts één consolidatie.

  Reken je de compressieverhouding en de erasure-coding-voordelen samen: zelfs als de workload grotendeels uit grote tekstblokken bestaat (waardoor PostgreSQL al TOAST-compressie heeft geactiveerd), bedraagt het totale schijfgebruik doorgaans slechts een derde tot een vijfde van traditionele drievoudige replicatie; bij een workload die voornamelijk kleine rijen en vele indexen bevat, kan het schijfgebruik zelfs tot een vijfde tot een tiende dalen.

### De limiet van een enkele database doorbreken en soepel horizontaal schalen

- Een zeer lichte start, geen databasemigratie bij piekverkeer:

  AnyDB is van nature gebouwd op gedistribueerde shard-basis opslag.

  Micro-databases die op het vlekje worden aangemaakt, schalen automatisch uit over shards en nodes bij verkeerstoeslagen, volledig online, zonder downtime.

- Staatloze berekeningslaag:

  Alle persistente gegevens worden vastgelegd in de objectopslaglaag; op de berekennodes zelf blijft alleen een versnelde cache die op elk moment kan worden weggegooid.

  Compute-nodes kunnen op elk moment schalen omhoog of omlaag op basis van verkeer. Nadat een node is uitgevallen, nemen andere nodes automatisch over zodra de lease verlopen is (standaard 15 seconden, configureerbaar), met nuls verlies van gecommitte transacties.

- Warm schalen ondersteund:

  Storage-nodes en storage-pool ondersteunen online uitbreiding; lees- en schrijftoegang verloopt tijdens de uitbreiding gewoon, en oude data blijft op z'n plek bewaard.

  Bijvoorbeeld: in de startfase een `2+1`-opslagpool op drie machines opgebouwd; naarmate de data groeit en nieuwe machines worden toegevoegd, kan rechtstreeks een `8+2`-pool met hogere ruimte-efficiëntie worden gemonteerd, en door het gewicht van de nieuwe pool te verhogen, stroomt nieuwe data automatisch naar de nieuwe pool.

  Om een oude pool uit te faseren, verlaag je het gewicht van die pool naar 0 zodat hij de `Draining`-status ingaat en geen nieuwe schrijvers meer accepteert; bestaande data blijft leesbaar zolang er minstens `K` shard-replica's levend zijn. Automatische cross-pool data-migratie is nog niet geïntegreerd in de server.

- Ontkoppeling van achtergrondsamenvoeging en online queries:

  Schijfintensive dataconsolidatie en garbage collection kunnen worden overgeplaatst naar aparte, goedkope machines om asynchroon te draaien, zonder de rekenkracht en schijfbandbreedte van online queries te stelen, en zo de latentsstabiliteit bij hoge concurrentie te waarborgen.

### In-house basisruntijd en verbindingssluimerstand

- In-house asynchrone runtijd en netwerkbibliotheek:

  De basislaag is gebouwd op de in-house ontwikkelde [hio](https://atomgit.com/anydb/hio), die volledig asynchrone scheduling, bestands-I/O en de TCP-, UDP-, TLS-, HTTP- en QUIC-netwerkstak dekt. Op Linux is `io_uring` standaard ingeschakeld, met automatische `epoll`-compatibiliteit.

  Een per-kern-en-thread architectuur waarbij werknemers threads een-op-een met CPU-kernen zijn gekoppeld, elk met een eigen eventloop en geheugenpool, waardoor cross-core lock-contentie en context schakelingen op hotspot-paden worden geëlimineerd.

  In een vergelijking over 11 echte machines op verschillende platforms en 103 benchmarkscenaria is de prestatie gemiddeld ×1,4 keer zo hoog als die van gangbare Rust-asynchrone runtimes.

- Een groot aantal inactieve verbindingen neemt vrijwel geen geheugen in beslag:

  Op Linux is gemeten dat 20.000 inactieve TCP-verbindingen slechts 311,2 KiB heap-geheugen in beslag nemen, wat neerkomt op 15 bytes per verbinding.

  Wanneer een verbinding inactief is, lost het systeem lees-/schrijfcaches en de uitvoeringscontext vrij en houdt alleen een minimale marker aan om te blijven luisteren op de poort.

  Voor langdurig inactieve verbindingen wordt de sessiestatus verder geconsolideerd en gebundeld; het vrijgekomen fysieke geheugen wordt periodiek geherorganiseerd en aan het besturingssysteem teruggestuurd.

  Zodra de client een nieuwe aanvraag stuurt, wordt het systeem onmiddellijk gewekt en de context hersteld, volledig onopvallend voor de business.

## Snel ervaren

Met één Docker-opdracht een single-node-instantie met een persistente volume opstarten (vervang de wachtwoordtekst door je eigen wachtwoord):

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:6379:6379 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

De gemapte lokale poorten dienen als volgt:

- `127.0.0.1:5432`: PostgreSQL-protocol ingress, compatibel met `psql` en standaard drivers; de standaardgebruiker en -database zijn beide `anydb`.
- `127.0.0.1:6379`: Valkey-protocolingang (compatibel met Redis-clients), met authenticatie op basis van tenantresource-ID en token.
- `127.0.0.1:9000`: HTTP-gateway voor objectopslag die compatibel is met S3, met standaard ingeschakelde SigV4-signatuurverificatie.
- `127.0.0.1:9187`: Ingang voor beheer en monitoring, met `/livez`- en `/healthz`-probes, `/metrics`-metrieken en beheerinterfaces.

Meer over lokale ontwikkeling, health checks en Compose-orchestratie zie [Ontwikkelomgeving](./deploy/dev.md); voor productie-bare-metal-binary installatie en high-availability cluster zie [Productiecluster](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` wordt uitsluitend gebruikt om het standaardwachtwoord voor PostgreSQL in te stellen; S3-toegangssleutels moeten worden verkregen via [Initialisatie en beheer van inloggegevens](./deploy/init.md), en Valkey-resources en -tokens moeten volgens [Valkey-activering en -autorisatie](./valkey/provision.md) in PostgreSQL worden geactiveerd.

## Documentatienavigatie

- [Overzicht van de architectuur](./arch/overview.md): positionering van de full-stack in lagen, multi-tenant-governance en het mechanisme voor integratie van alle lagen binnen hetzelfde proces.
- [Laag voor objectopslag](./arch/storage.md): compatibiliteit met het S3-protocol, erasure coding, gelaagde compressie, dynamische uitbreiding, consensusrouting en directe schrijfacties naar raw-schijven.
- [Laag voor relationele databases](./arch/db.md): compatibiliteit met PostgreSQL, een key-value-engine voor objectgeoriënteerde opslag, tweeledige caching, stateless computing en gedistribueerde transacties.
- [Functieruntime en extensiediensten](./arch/runtime.md): ingebouwde `workerd`-functieruntime, gedistribueerde geplande taken, e-mail, certificaten en domeinnaamresolutie.
- [Ontwikkelomgeving](./deploy/dev.md): snelle start van een Docker-singlenode, verificatie van persistentie, beheer van meerdere organisaties en Compose-orchestratie.
- [Productiecluster](./deploy/cluster.md): Linux-binair installatiepakket en systemd-implémentatie, high availability met drie nodes en een cluster met gescheiden compute- en opslagcapaciteit.
- [Initialisatie en beheer van inloggegevens](./deploy/init.md): wachtwoord voor een enkele node, initialisatie van alle engines (PostgreSQL en S3-sleutels) en herstel van de rootbeheerder.
- [Takenverdeling en tokens in het besturingsvlak](./deploy/control.md): takenverdeling tussen database en HTTP-interface, native rolautorisatie en uniform tokenmodel.
- [Provisioning en rechten voor PostgreSQL](./pg/provision.md): beheer van meerdere organisaties en databases, rolgebaseerde autorisatie en ingebouwde extensies.
- [Valkey inschakelen en autoriseren](./valkey/provision.md), inclusief [verbinding en lezen/schrijven](./valkey/usage.md), [Lua-scripts uitvoeren](./valkey/lua.md), [read-only replica's](./valkey/replica.md) en [gebruik opvragen](./valkey/metering.md).
- [Activering en implementatie van objectopslag](./storage/provision.md): opslagpools, toegangssleutels, clienttoegang, online uitbreiding en [herstel bij storingen](./storage/recovery.md).
- [Provisioning en implementatie van de functieruntime](./fn/provision.md): publiceren van functies, aanroepen via triggers en binding binnen hetzelfde proces.
- [Referentie voor configuratiebestanden](./deploy/config.md): volledige beschrijving van `node.nt` en de `.nt`-bestanden voor elke optionele rol, plus omgevingsvariabelen.
- [Domeinnaamresolutie](./dns/provision.md): autoritatieve zones en records, dynamische generatie van e-mailrecords.
- [Automatisering van certificaten](./cert/provision.md): automatische uitgifte en verlenging via ACME, hot-loading en push naar meerdere endpoints.
- [E-maildienst](./mail/provision.md): activeren van een e-maildomein, DKIM, routing en doorsturing, en e-mailaccounts voor het verzenden.

## Bouwen vanuit broncode

Als u het binair bestand op basis van rollen wilt verkleinen of wilt deelnemen aan de ontwikkeling van de kernel, kunt u de open-source-repository `anydb` rechtstreeks klonen en bouwen (installeer van tevoren de Rust-toolchain en [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Haal een vastgelockte versie van de standalone workerd op (vereist voor het oplossen van afhankelijkheden van de applicatiewerkruimte)
./sync.js

# Bouw de server (anydbd) en het opdrachtregelprogramma (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

De standaardbuild bevat PostgreSQL, Valkey, S3, objectopslag, een gedistribueerde key-value-opslag, consensus, geplande taken, domeinnaamresolutie en e-mailfunctionaliteit, en is uitsluitend afhankelijk van de Rust-toolchain. Als u de serverloze functietijd (`workerd`) ook wilt opnemen, installeert u Bazel en schakelt u de `worker_workerd`-functie in.

Voorbeelden van onafhankelijke builds per rolcombinatie:

```sh
# Bouw alleen de opslagbasis (objecten, key-value, consensus en compactatie)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Bouw alleen de PostgreSQL- en S3-gateways
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Als u wilt deelnemen aan de ontwikkeling en de testsuite wilt uitvoeren, voer dan `./init.sh` uit om de gedeelde ontwikkelingsscripts te installeren en daarna `./test.sh`; voorafgaand aan het bouwen kunt u ook `./sync.js --dry-run` gebruiken om de werkruimtedirectory vooraf te controleren. Voor meer informatie over validatie van de werkruimte, testen per module en offline builds, zie [Bouwen en testen in één repository](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Gerelateerde repositories en verdere lectuur

- [Officiële Docker Hub-images](https://hub.docker.com/r/anydb/anydb): vooraf gebouwde images voor Linux AMD64 en ARM64.
- [Containerorchestratie en ontwikkelomgeving met één klik](https://github.com/anydb-run/docker): ontwikkel-orchestratie voor single-node en twee-database-configuraties, een native PostgreSQL-vergelijkingsomgeving en een webconsole.
- [Compatibiliteitstestsuite](https://atomgit.com/anydb/compat): compatibiliteitsverificatie gericht op echte drivers en open-sourceapplicaties.
- [Prestatie-evaluatieworkspace](https://atomgit.com/anydb/bench): benchmarktests met YCSB, TPC-H en gemengde objectopslagworkloads.

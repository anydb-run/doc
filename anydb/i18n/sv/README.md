<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Klicka för att prova AnyDB, en distribuerad databas" />
    </picture>
  </a>
</p>

# AnyDB

I AI-eran håller databasernas huvudanvändare på att övergå från människor till agenter.

En konversation, en uppgift, en applikationsgenerering – databaser skapas när som helst, var som helst, och växer ständigt.

Detta nya mönster med oändliga databaser bryter direkt igenom traditionella databasarkitekturer:

- En enorm mängd mikrodatabaser som ingen klarar av:

  Traditionella databaser allokerar processer, delat minne och anslutningspooler per instans – även tomma instanser upptar mycket minne.

  Framför en oändlig flod av mikrodatabaser som kan skapas när som helst och ligga sömna under lång tid dras hårdvaran till bristningsgränsen – man kan bara sucka.

- Höga underhållskostnader:

  Med fallande utvecklingskostnader har det blivit vanligt att "skapa en webbplats med en mening".

  Att sätta upp miljöer och konfigurera nycklar för agenter blir en ny underhållskostnad.

  Databaser, objektlagring, domännamn, certifikat, e-post, schemalagda uppgifter – listan går att fortsätta.

  Flera tjänster agerar var för sig, vilket medför höga underhållskostnader.

- Begränsad skalbarhet:

  Lösningar som [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) bygger på SQLite och objektlagring. Lätt att komma igång, men en databas har en övre gräns på 10 GB och skrivning begränsas av seriekoppling på en enda punkt.

  Så fort trafiken och datan för en slumpmässigt skapad app exploderar stöter man snabbt på arkitekturens tak för kapacitet och genomströmning.

En ny era kräver en ny arkitektur.

AnyDB skapades för just detta – bygd från grunden på Rust, en fullstackplattform utformad för AI-eran som stödjer obegränsade databaser.

AnyDB = objektlagring + databas + serverfri funktionsruntime + schemalagda uppgifter + e-postserver + automatiserad certifikatansökan + DNS + …

## Arkitekturens fördelar

### Stöd för obegränsade databaser och tabeller

I traditionella databaser krävs nya kataloger och flera fysiska filer i filsystemet varje gång en databas eller tabell skapas, liksom kopiering av systemkataloger. Det tar flera MB diskutrymme samt avsevärt med minne och filhandtag – vid tiotusentals objekt kollapsar noden.

I AnyDB är varje organisation, databas och tabell ett lättviktsnumrerat prefix i ett enhetligt nyckelutrymme – inga fysiska filer skapas och inga separata processer eller fasta minnespoolar allokeras.

Att skapa en tom organisation eller databas lägger till cirka 1 KB metadata på disken; en ny tom tabell lägger till bara några hundra byte metadata.

Data och metadata laddas efter behov och elimineras automatiskt vid inaktivitet: även om miljontals av agenter skapade databaser och tabeller ligger i viloläge i klustret är minnesuttaget nästan noll utan förfrågningar – och förfrågningar besvaras direkt.

### En enhetlig plattform täcker hela stacken och sänker driftkostnaden

En enda image bär alla funktioner en komplett webbplatss bakände behöver – aktiveras efter behov:

- Distribuerad relationsdatabas (PostgreSQL-kompatibel, med inbyggd vektor- och heltexträtsning)
- S3-kompatibelt objektarkiv
- Serverless funktionsruntime
- Distribuerade schemalagda jobb
- E-postserver
- Automatiserade certifikatsansökningar
- Authoritativ DNS-upplösning

Ingen längre upprepad konfiguration av nycklar i ett dussintal externa molntjänster – en enda organisation räcker för enhetlig auktorisering, kvotering och one-click-återhämtning.

Att integrera serverless-funktionsruntimen, databasmotorn och objektarkivet i samma process eliminerar direkt kostnaden för kommunikation mellan tjänster och ger avsevärda prestandaförbättringar:

- Undvikande av flervägsnätverks- och gatewaykostnader:

  I traditionella molnarkitekturer kräver en funktion som frågar databasen nätverk, TLS-handskakning och anslutningspool-proxy (i samma datacenter vanligtvis 1–5 ms, mellan zoner eller via HTTP-gateway ofta 10–30 ms); läsning och skrivning av molnobjektarkiv från funktion eller databas kräver dessutom HTTPS, signering och gatewayforwardning (10–50 ms per operation, långsvans ofta 50–150 ms).

  Endast några databasfrågor och ett par filoperationer i en enda affärsförfrågan kan kosta tiotals till hundra millisekunder i ren nätverksvänttid mellan tjänster.

- Direkt processinre anslutning – avsevärd end-to-end-hastighet:

  AnyDB integrerar den inbyggda `workerd`-funktionsruntimen, databasmotorn och objektarkivet i samma process med en gemensam `hio`-händelselöop, så att funktioner som åtkommer lokal databas, objektarkiv och händelstriggers går direkt via processinre kanaler – noll HTTP, noll ytterligare kryptohandskakning, noll extern gatewayforwardning.

  Inom lokal nod sänks enstaka databasfråga och objekt-läs/skriv till 0,1–0,5 ms (mellan noder i klustret via internat QUIC bara 0,5–2 ms).

  Jämfört med traditionell multi-tjänst-arkitektur kan enstaka lagrings- och databasfråge-latens minskas med 10–50 gånger; för typiska API:er och agenteruppgifter som involverar konsekutiva databasfrågor, fil-läs/skriv och källsällskap inom en enda förfrågan ökar end-to-end-svarstid vanligtvis med 5–20 gånger, och långsvanslatensen under hög belastning krymper avsevärt.

### Markant lägre lagringskostnad

- Objektarkiv: Erasure coding med transparent hierarkisk komprimering

  Jämfört med traditionell triple-replikering som kräver 3× diskutrymme kräver erasure coding bara 1,5× (små kluster `2+1`, `4+2`) eller ens 1,25× (stora kluster `8+2`, `16+4`) – enbart genom redundansmetoden sparas 50–58 % eller mer av diskutrymmet.

  Med ytterligare transparent hierarkisk komprimering via ren Rust-implementerad `mzstd` och LZ4 sparas ytterligare 50–75 % för loggar, JSON och textobjekt (redan komprimerad ljud/video och bilder skipas automatiskt – ingen onödig beräkningskraft).

- Relationsdatabas: Stor kostnadsreduktion jämfört med traditionell PostgreSQL-tre-replikering

  Traditionell högtilgänglig PostgreSQL depleseras vanligtvis som en master + två repliker, där tabelldata, index och loggar alla lagras i tre exemplar.

  Dessutom triggerar PostgreSQL som standard bara enkelvärdeskompimtering (TOAST, med `pglz` eller `lz4`) för fält över 2 KB – de flesta smårader, kort text och indexsidor i vanliga affärstabeller komprimeras i princip inte.

  AnyDB komprimerar tabeller och index som hela datablocker i hierarkiska lager (LZ4 för hetlager, högre komprimeringsgrad med `mzstd` för varma/kalla lager med stöd för delade ordböcker), skriver sedan till disk med erasure coding (1,5× eller 1,25×) – och backenden behöver bara en enda sammanföring.

  Med kombinationen av komprimeringsgrad och erasure coding: även vid affärer som i huvudsak består av stor text (där PostgreSQL redan triggar TOAST-komprimering) är den totala diskutrymmesförbrukningen vanligtvis bara en tredjedel till en femtedel av traditionell tre-replikering; vid vanlig smårad- och många-index-arbetsbelastning kan diskutrymmet sänkas till en femtedel eller ens en tiondedel.

### Överskrida enstaka databasens gränser med problemfri horisontell skalning

- Lätt start, ingen databasmigration vid explosiv tillväxt:

  AnyDB är i grunden baserad på distribuerat shadad lagring.

  Mikrodatabaser som skapas i fläng sträcks automatiskt över shards och noder vid trafikexplosion, utan att kräva stillestånd, databassplit eller migration mellan motorer.

- Stateless beräkningslager:

  All persistent data lagras i objektarkivlagret – beräkningsnoder har enbart tillfälliga accelerationscaches som kan slängas när som helst.

  Beräkningsnoder kan skalias upp eller ner efter trafik när som helst; vid oavsiktlig krasch behövs ingen datautvinnning från lokal disk – när arrendeperioden löper ut (standard 15 sekunder, konfigurerbart) tar andra noder över automatiskt, och redan återskrivna transaktioner tappas aldrig.

- Stöd för het skalning:

  Lagringsnoder och lagringspooler stödjer onlin skalning utan avbrott – ingen nedstängning, ingen databasrekonstruktion eller omladdning av befintlig data.

  Till exempel: vid start byggdes en `2+1`-lagringspool med 3 maskiner. När datan växte och nya maskiner tillskaffades kan en ny pool anslutas direkt med mer utrymmeseffektiv `8+2`-konfiguration – genom att höja vikten för den nya poolen ruter ny data automatiskt dit.

  Vid nedtagning av äldre maskiner sätts den gamla poolens vikt till 0; backenden flyttar då gammal data till den nya poolen med automatisk hastighetsbegränsning och ger prioritet till live-läs/skriv. När allt har flyttats kan den gamla poolen säkert dras ur tjänst.

- Bakgrundssammanfogning och onlinefrågor är åtskilda:

  Diskintensiv sammanföring och soptorkan avkopplas till dedikerade lågkostnadsmaskiner som körs asynkront – de stjäl inte beräkningskraft eller diskbandbredd från onlinfrågor, vilket säkerställer stabil latens vid hög parallellitet.

### Egenskapt grundläggande runtime och anslutningssömn

- Egenschaft asynkron runtime och nätverksbibliotek:

  Grundlagd på egenskapt [hio](https://atomgit.com/anydb/hio) – täcker fullt ut asynkron schemaläggning, fil-I/O samt TCP, UDP, TLS, HTTP och QUIC nätverksstackar. På Linux är `io_uring` aktiverad som standard med automatisk `epoll`-kompatibilitet.

  Arkitekturen är en tråd per kärna: arbetstrådar är kopplade direkt till CPU-kärnor, och varje kärna har sin egen händelselöop och minnespool. Detta eliminerar låskonkurrens och kontextväxlingar i kritiska sökvägar.

  I jämförelse med 11 plattformsspridna riktiga maskiner och 103 benchmarkscenat, relativt mainstream Rust asynkrona runtime, medelacceleration ×1,4.

- En massiv mängd inaktiva anslutningar belaster i princip inget minne:

  I praktiska mätningar på Linux kräver 20 000 inaktiva TCP-anslutningar bara 311,2 KiB heap-minne – alltså 15 byte per anslutning.

  När en anslutning blir inaktiv frigör systemet dess läs/skriv-cachés och köringskontext – det som är kvar är bara en minimal markering för lyssnande port, vilket slutar slösa minne.

  Vid längre inaktivitet paketeras sessionstillståndet ytterligare koncentrat; frigjord fysiskt minne städas upp regelbundet och återvinner till operativsystemet.

  När klienten skickar en ny förfrågan vaknar systemet omedelbart och återställer tillståndet – affären märker ingenting.

## Snabb utvärdering

Starta en enskild nod med persistent volym i en Docker-kommando (ersätt lösenordet med ditt eget):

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

Mer om lokal utveckling, health checks och Compose-orchestrering finns i [Utvecklingsmiljö](./deploy/dev.md); produktioninstallation på rå maskin och HA-cluster beskrivs i [Produktionskluster](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` används enbart för att sätta standardlösenordet för PostgreSQL; för att samtidigt initialisera S3-objectlagringsåtkomstnycklar, se [Initialisering och hantering av autentisering](./deploy/init.md).

## Dokumentnavigering

- [Arkitekturöversikt](./arch/overview.md): Fullstack-lagerstruktur, multi-tenant-styrning och integrationsmekanism inom samma process för respektive lager.
- [Objectlagringslager](./arch/storage.md): S3-protokollkompatibilitet, erasure coding, hierarkisk kompression, dynamisk utökning, konsensusbaserad routing och direkt skrivning till råa volymer.
- [Relationsdatabaslager](./arch/db.md): PostgreSQL-kompatibilitet, objektinriktad lagring med key-value-motor, tvånivåscache, stateless beräkning och distribuerade transaktioner.
- [Funktionssruntime och extensionstjänster](./arch/runtime.md): Inbäddad `workerd`-funktionssruntime, distribuerade schematuppgifter, e-post, certifikat och domännamnsuppslagning.
- [Utvecklingsmiljö](./deploy/dev.md): Snabbstart med Docker på en nod, verifiering av persistens, multi-organisationshantering och Compose-orchestrering.
- [Produktionskluster](./deploy/cluster.md): Linux-binärinstallationspaket med systemd-deployment, tre-noders hög tillgänglighet samt kluster med separation mellan lagring och beräkning.
- [Initialisering och hantering av autentisering](./deploy/init.md): Enstakeord för enkl nod, initialisering av alla motorer (PostgreSQL och S3-nycklar) samt återställning av rotadministrator.
- [Kontrollplansdivision och token](./deploy/control.md): Ansvarsfördelning mellan databas och HTTP-gränssnitt samt enhetligt tokenmodell.
- [PostgreSQL-provisionering och behörigheter](./pg/provision.md): Multi-organisations- och multidb-hantering, rollbaserad auktorisering och inbyggda extensioner.
- [Objectlagringsprovisionering och deployment](./storage/provision.md): Lagringpooler, åtkomstnycklar, klientanslutning och onlineutökning.
- [Funktionssruntimesprovisionering och deployment](./fn/provision.md): Publikering av funktioner, triggeranrop och in-process-bindning.
- [Konfigurationsfilreferens](./deploy/config.md): Fullständiga beskrivningar av `node.nt` samt valfria rollspecifika `.nt`-filer och miljövariabler.
- [Domänupplösning](./dns/provision.md): Autoritativa zoner och poster, dynamiskt genererade e-postposter.
- [Certifikatautomatisering](./cert/provision.md): Automatisk ACME-utfärdning och förnyelse, laddning under körning och utskick till flera ändpunkter.
- [E-posttjänst](./mail/provision.md): Aktivering av e-postdomän, DKIM, ruttning och vidarebeförall samt sändarkonton.

## Bygg från källkod

Om du vill minimera binärstorleken per roll eller delta i kärnutvecklingen kan du klona den öppna källkodsrepositories `anydb` och bygga (installera Rust-verktygskedjan och [Bun](https://bun.sh) i förväg):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Hämta låst version av fristående workerd (krävs för att lösa arbetsområdets beroenden)
./sync.js

# Bygga servern (anydbd) och kommandoradsverktyget (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Standardbuilden innehåller stöd för PostgreSQL, S3, objektlagring, distribuerad nyckel-värde-lagring, konsensus, schemalagda uppgifter, domänupplösning och e-post, utan att Bazel behöver installeras. Om du vill inkludera den serverlösa funktionsruntiden (`workerd`) i bygget, installera Bazel och aktivera funktionen `worker_workerd`.

Exempel på oberoende byggning med olika rollkombinationer:

```sh
# Bygg endast lagringsbasen (objekt, nyckel-värde, konsensus och kompaktering)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Bygg endast PostgreSQL- och S3-gateway
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Om du vill delta i utvecklingen och köra testsviten, kör `./init.sh` för att installera gemensamma utvecklingsskript, kör sedan `./test.sh`. Innan bygget kan du även använda `./sync.js --dry-run` för att förhandskontrollera arbetsområdets kataloger. Se [Enkelt repositorium: bygga och testa](https://atomgit.com/anydb/anydb/blob/main/BUILD.md) för mer information om verifiering av arbetsområde, modulbaserade tester och offline-bygg.

## Relaterade arkiv och vidare läsning

- [Officiella Docker Hub-avbilder](https://hub.docker.com/r/anydb/anydb): Förutbyggda avbilder för både Linux AMD64 och ARM64.
- [Kontainerorchestrering och utvecklingsmiljö med ett klick](https://github.com/anydb-run/docker): Orchestring för utveckling med en maskin eller två databaser, jämförelsemiljö med ren PostgreSQL samt webbaserad konsol.
- [Kompatibilitetstestsvit](https://atomgit.com/anydb/compat): Ände-till-ände-kompatibilitetsvalidering med verkliga drivrutiner och open source-applikationer.
- [Arbetsyta för prestandautvärdering](https://atomgit.com/anydb/bench): Benchmarktester med YCSB, TPC-H samt blandade belastningar för objektlagring.

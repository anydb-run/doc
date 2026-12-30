<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Klikk for å prøve AnyDB-distribuert database" />
    </picture>
  </a>
</p>

# AnyDB

I kunstig intelligens-æra er de viktigste brukerne av databaser i ferd med å skifte fra mennesker til intelligente agenter.

Én samtale, én oppgave, én generert app – databaser opprettes når som helst og hvor som helst, og vokser kontinuerlig.

Denne nye modellen med ubegrenset database bryter direkte gjennom den tradisjonelle databasearkitekturen:

- Enormt antall mikrobaser som ikke kan håndteres:

  Tradisjonelle databaser tildeler prosesser, delt minne og forbindelsespudder per instans; selv i inaktiv tilstand opptas store mengder minne.

  Overfor et ubegrenset antall mikrodatabaser som kan opprettes når som helst og ligge inaktivt i lang tid, strekker maskinvaren ikke til – man kan bare se på i frustrasjon.

- Høy kompleksitet i drift og vedlikehold:

  I takt med at utviklingskostnadene stadig synker, blir det vanlig å «lage et nettsted med én setning».

  Å sette opp miljøer og konfigurere nøkler for intelligente agenter er i ferd med å bli en ny driftskostnad.

  Database, objektlagring, domener, sertifikater, e-post og planlagte oppgaver, og så videre.

  Fleantjenester som opererer hver for seg, med høye vedlikeholdskostnader.

- Begrenset skalerbarhet:

  Løsninger i stil med [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) er bygget på SQLite og objektlagring; selv om de er lette å starte med, er kapasitetsgrensen for en enkelt database bare 10 GB, og skriving er dessuten begrenset til enkeltpunktsseriell prosessering.

  Så snart en app som ble opprettet i farten opplever kraftig trafikkøkning og dataeksplodisering, treffer den raskt taket for kapasitet og gjennomstrømning i arkitekturen.

En ny æra krever en ny arkitektur.

AnyDB er skapt nettopp for dette. Det er bygget fra grunnen av i Rust og utformet som en fullstack-basis for ubegrensede databaser i kunstig intelligens-æraen.

AnyDB = objektlagring + database + serverløs funksjonskjøretid + planlagte oppgaver + e-postserver + automatisk sertifikatinnhenting + domenenavnoppløsning + …

## Arkitekturfordeler

### Støtte for ubegrensede databaser og ubegrensede tabeller

I tradisjonelle databaser må hver ny database eller tabell opprette en ny katalog og flere fysiske filer i filsystemet samt kopiere systemkataloger. Dette bruker flere MB med diskplass, betydelig minne og mange filhåndtak. Når man oppretter titalls tusen slike, kan noden bli overbelastet.

I AnyDB er hver organisasjon, database og tabell bare et lettvektsnummerert prefiks i en enhetlig nøkkelrom. Ingen fysiske filer opprettes, og ingen separate prosesser eller faste minnebuffer tildeles.

Når man oppretter en tom organisasjon eller database, øker diskbruken bare med omtrent 1 KB metadata; en tom tabell legger bare til noen hundre byte metadata.

Data og metadata lastes ved behov og fjernes automatisk når de ikke brukes: Selv om millioner av databaser og tabeller opprettet av intelligente agenter ligger inaktive i klyngen, er minnebruken nesten null når det ikke er forespørsler, og responsen er øyeblikkelig når det kommer en.

### Én basis dekker hele stabelen og reduserer driftskostnadene

Én enkelt avbildning rommer samlet alt backenden til et komplett nettsted trenger, og alt kan aktiveres ved behov:

- Distribuert relasjonsdatabase (kompatibel med PostgreSQL, med innebygd vektor- og fulltekstsøk)
- Valkey – lesing og skriving av nøkkel-verdipar, Lua-skript og bare-les-replikaer (aktiveres ved behov)
- S3-kompatibel objektlagring
- Serverløs funksjonskjøremiljø
- Distribuerte tidsstyrte oppgaver
- E-postserver
- Automatisert sertifikatbestilling
- Autoritativ domenenavnoppløsning

Man slipper å konfigurere nøkler gjentatte ganger mellom et titalls eksterne skytjenester. For hver organisasjon kan man sentralt administrere tillatelser, kvoter og gjeninnhenting med ett klikk.

Ved å integrere det serverløse funksjonskjøremiljøet, databasemotoren og objektlagringen i én og samme prosess kan man dessuten fjerne kostnadene ved kommunikasjon mellom tjenester og oppnå en betydelig ytelsesøkning:

- Fjern kostnadene ved flere nettverkssteg og gatewayer:

  I tradisjonell skyarkitektur må en funksjon som spør en database passere nettverket, gjennomføre en TLS-håndhilsning og bruke en tilkoblingsbufferproxy (vanligvis 1–5 millisekunder innen samme datasenter, men ofte 10–30 millisekunder mellom regioner eller via en HTTP-gateway). Når en funksjon eller database leser fra eller skriver til objektlagring i skyen, må det dessuten gå gjennom HTTPS, signaturbasert autentisering og gatewayviderekobling (10–50 millisekunder per operasjon, med lange haleverdier på 50–150 millisekunder).

  Hvis én forretningsforespørsel bare inneholder noen få databasespørringer og én eller to filoperasjoner, kan nettverksturen mellom tjenestene alene ta flere titalls til over hundre millisekunder.

- Direkte tilkobling innenfor prosessen gir en markant hurtigere ende-til-ende-ytelse:

  AnyDB integrerer det innebygde `workerd`-funksjonskjøremiljøet, databasemotoren og objektlagringen i én prosess, og de deler den samme `hio`-hendelsessløyfen. Når en funksjon får tilgang til databasen, objektlagringen eller hendelsesutløseren på samme node, går kommunikasjonen direkte gjennom prosessinterne kanaler – uten HTTP, uten ekstra krypteringshåndhilsninger og uten viderekobling via en ekstern gateway.

  En enkelt databasespørring eller filoperasjon på samme node reduseres til 0,1–0,5 millisekunder; selv når klyngen kommuniserer mellom noder over det interne nettverket med direkte QUIC-tilkobling, tar det bare 0,5–2 millisekunder.

  Sammenlignet med tradisjonelle arkitekturer som setter sammen flere tjenester, kan forsinkelsen per lagrings- og databasekommunikasjon reduseres 10–50 ganger. For typiske grensesnitt og oppgaver for intelligente agenter som kontinuerlig spør databasen, leser og skriver filer og utløser tilbakekall i én forespørsel, kan ende-til-ende-responstiden vanligvis forbedres 5–20 ganger, samtidig som haleforsinkelsene ved høy samtidighet reduseres betydelig.

### Kraftig reduserte lagringskostnader

- Objektlagring: erasure coding kombinert med gjennomsiktig komprimering i flere lag

  Sammenlignet med tradisjonelle tre replikaer, som bruker tre ganger så mye diskplass, krever erasure coding bare 1,5 ganger så mye (i små klynger med `2+1` eller `4+2`) eller til og med 1,25 ganger (i store klynger med `8+2` eller `16+4`). Bare redundansen alene sparer dermed over 50–58 % plass.

  Når dette kombineres med den ren Rust-implementerte `mzstd`- og LZ4-komprimeringen i flere lag, kan man vanligvis spare ytterligere 50–75 % på logger, JSON- og tekstbaserte objekter (komprimert lyd, video og bilder hoppes automatisk over, slik at beregningskapasitet ikke sløses bort).

- Relasjonsdatabase: betydelig lavere kostnader sammenlignet med tradisjonell PostgreSQL med tre replikaer

  En tradisjonell høytilgjengelig PostgreSQL-oppsett bruker vanligvis én primær node, to sekundære noder og tre replikaer. Både tabelldata, indekser og logger lagres i tre eksemplarer.

  Samtidig aktiverer PostgreSQL som standard bare komprimering av enkeltverdier (TOAST, med `pglz` eller `lz4`) for store felt på over 2 KB. I vanlige forretningstabeller med mange små poster, kort tekst og indeksider komprimeres det meste derfor ikke.

  AnyDB komprimerer tabeller og indekser som hele datablokker i flere lag (varmlaget bruker LZ4, mens mellom- og kaldlagene bruker den mer komprimerende `mzstd` og støtter delte ordbøker). Deretter lagres dataene med erasure coding (1,5 eller 1,25 ganger originalstørrelse), og bakgrunnsprosessen trenger bare å utføre én samling.

  Med den kombinerte fordelen av komprimering og erasure coding utgjør den totale diskbruken vanligvis bare en tredel til en femtedel av tradisjonelle tre replikaer, selv når virksomheten hovedsakelig består av stor tekst som allerede er komprimert med PostgreSQLs TOAST. Hvis virksomheten hovedsakelig består av vanlige små poster og mange indekser, kan diskbruken til og med reduseres til en femtedel eller en tidel.

### Bryter grensene for én database og muliggjør jevn horisontal skalering

- Enkel start uten databasemigrering ved kraftig vekst:

  AnyDB er i utgangspunktet bygget på distribuert sharded lagring.

  Mikrobiblioteker som opprettes i flyten, skalerer automatisk på tvers av partisjoner og noder når trafikken øker kraftig, uten nedetid, oppdeling eller migrering mellom motorer.

- Tilstandsfritt beregningslag:

  All vedvarende data er konsentrert i objektlagringslaget, mens beregningsnodene lokalt bare beholder hurtigbuffer som kan forkastes når som helst.

  Beregningsnodene kan utvides eller reduseres når trafikken krever det. Selv om en node plutselig går ned, trenger man ikke å redde den lokale disken. Når leieperioden løper ut (standard 15 sekunder, men kan konfigureres etter behov), tar andre noder automatisk over, og ingen innsendte transaksjoner går tapt.

- Støtte for online utvidelse:

  Lagringsnoder og lagringspuljer kan utvides online hele veien uten nedetid. Det er verken nødvendig å stanse systemet for å flytte databaser eller gjenopprette gamle data.

  I oppstartsfasen kan man for eksempel opprette en `2+1`-lagringspulje på tre maskiner. Etter hvert som dataene vokser, kan man legge til nye maskiner og montere en ny pulje med den mer plassbesparende `8+2`-konfigurasjonen. Ved å øke vekten til den nye puljen flyttes ny data automatisk dit.

  Når en gammel maskin skal tas ut av drift, reduserer man bare vekten til den gamle puljen til 0. Bakgrunnsprosessen begrenser da automatisk farten og flytter gamle data over til den nye puljen, slik at den kan frigis til online lesing og skriving. Når all data er overført, kan den gamle puljen tas ut av drift på trygg måte.

- Uavhengig bakgrunnsfusjon og online-forespørsler:

  Disktung dataforening og søppelsanking kan flyttes til separate, billige maskiner og kjøres asynkront. Dermed beslaglegges ikke beregningskapasiteten eller diskbåndbredden til online spørringer, og forsinkelsene forblir stabile selv ved høy samtidighet.

### Eget utviklet kjøringsmiljø i bunnsjiktet og inaktivitetssøvn for tilkoblinger

- Eget utviklet asynkront kjøringsmiljø og nettverksbibliotek:

  Bunnsjiktet bygger på det egenutviklede [hio](https://atomgit.com/anydb/hio) og omfatter fullt ut asynkron planlegging, fil-I/O samt nettverksstabler for TCP, UDP, TLS, HTTP og QUIC. På Linux aktiveres `io_uring` som standard, med automatisk kompatibilitet med `epoll`.

  Arkitekturen bruker én tråd per kjerne, der arbeidstråder er knyttet én-til-én til CPU-kerne. Hver kjerne har sin egen hendelsessløyfe og minnebuffer, noe som eliminerer konkurranse om lås mellom kjerner og unødvendige kontekstbytter på kritiske veier.

  I en sammenligning over 103 benchmark-scenarier på 11 fysiske maskiner med ulike plattformer, var den i gjennomsnitt 1,4 ganger raskere enn ledende Rust-runtime for asynkron kjøring.

- Et stort antall inaktive tilkoblinger bruker nesten ingen minne:

  På Linux bruker 20 000 inaktive TCP-tilkoblinger i praksis bare 311,2 KiB heap-minne, tilsvarende 15 byte per tilkobling.

  Så snart en tilkobling blir inaktiv, frigjør systemet lese- og skrivebufferen samt kjøresituasjonen. Bare en svært liten markør som lytter på porten beholdes, slik at minnet ikke lenger brukes unødvendig.

  Hvis en tilkobling ikke har vært aktiv på lenge, pakkes øktstatusen videre sentralt. Det frigjorte fysiske minnet ryddes regelmessig og returneres til operativsystemet.

  Så snart klienten sender en ny forespørsel, vekkes tilkoblingen øyeblikkelig og gjenoppretter situasjonen, uten at virksomheten merker noe.

## Raskt i gang

Bruk én Docker-kommando til å starte en enkelt node-instans med vedvarende volum (erstatt passordet med ditt eget):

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

Se [utviklingsmiljøet](./deploy/dev.md) for mer om lokal utvikling, helsetjekker og Compose-orkstrering. Se [produksjonsklyngen](./deploy/cluster.md) for installasjon av binærfiler på fysiske maskiner og høytilgjengelige klynger.

`ANYDB_POSTGRESQL_PASSWORD` brukes kun til å angi standardpassord for PostgreSQL; for å initialisere tilgangsnøkler for S3-objektlagring samtidig, se [Initialisering og håndtering av legitimasjon](./deploy/init.md).

## Dokumentasjonsnavigasjon

- [Arkitekturoversikt](./arch/overview.md): Posisjonering av fullstakelag, styring av flere leietakere og mekanismen for integrasjon av lagene i samme prosess.
- [Objektlagringslaget](./arch/storage.md): Kompatibilitet med S3-protokollen, eraserkoding, hierarkisk komprimering, dynamisk utvidelse, konsensusruting og direkte skriving til rådisker.
- [Relasjonsdatabaselaget](./arch/db.md): Kompatibilitet med PostgreSQL, en nøkkel–verdi-motor for objektorientert lagring, to nivåer med hurtigbuffer, tilstandsfri beregning og distribuerte transaksjoner.
- [Funksjonskjøretid og utvidelsestjenester](./arch/runtime.md): Innebygd `workerd`-funksjonskjøretid, distribuerte tidsstyrte oppgaver, e-post, sertifikater og domenenavnoppslag.
- [Utviklingsmiljø](./deploy/dev.md): Rask oppstart med én Docker-node, verifisering av persistens, styring av flere organisasjoner og Compose-orkestrering.
- [Produksjonskluster](./deploy/cluster.md): Linux-binære installasjonspakker og systemd-utplassering, høy tilgjengelighet med tre noder og kluster med atskilt lagring og beregning.
- [Initialisering og håndtering av legitimasjon](./deploy/init.md): Passord for enkeltmaskin, initialisering av alle motorer (PostgreSQL og S3-nøkler) og gjenoppretting av rotadministrator.
- [Ansvarsfordeling og tokener i kontrollflaten](./deploy/control.md): Ansvarsfordeling mellom database og HTTP-grensesnitt, innebygd rolleautorisering og en enhetlig tokenmodell.
- [Aktivering og rettigheter for PostgreSQL](./pg/provision.md): Styring av flere organisasjoner og databaser, rolleautorisering og innebygde utvidelser.
- [Aktivering og autorisering av Valkey](./valkey/provision.md), inkludert [tilkobling og lesing/skriving](./valkey/usage.md), [kjøring av Lua-skript](./valkey/lua.md), [bare-les-replikaer](./valkey/replica.md) og [forespørsler om forbruk](./valkey/metering.md).
- [Aktivering og utplassering av objektlagring](./storage/provision.md): Lagringsbassenger, tilgangsnøkler, klienttilkobling og utvidelse under drift.
- [Aktivering og utplassering av funksjonskjøretid](./fn/provision.md): Publisering av funksjoner, anrop av triggere og binding inne i prosessen.
- [Referanse for konfigurasjonsfiler](./deploy/config.md): Fullstendig beskrivelse av `node.nt` og de valgfrie `.nt`-filene for hver rolle samt miljøvariabler.
- [Domenenavnoppslag](./dns/provision.md): Autoritative soner og poster, dynamisk genererte e-postposter.
- [Automatisering av sertifikater](./cert/provision.md): Automatisk utstedelse og fornyelse via ACME, hot loading og distribusjon til flere endepunkter.
- [E-posttjeneste](./mail/provision.md): Aktivering av e-postdomene, DKIM, ruting og videresending samt e-postkontoer for utsendelse.

## Bygg fra kildekoden

Hvis du ønsker å redusere binærfilens størrelse etter rolle eller bidra til kjerneutviklingen, kan du klonet open source-arkivet `anydb` og bygge det direkte (installer Rust-verktøykjeden og [Bun](https://bun.sh) på forhånd):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Hent en låst versjon av en selvstendig workerd (nødvendig for å analysere avhengighetene i applikasjonsarbeidsområdet)
./sync.js

# Bygg serverdelen (anydbd) og kommandolinjeverktøyet (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Standardbygget inkluderer PostgreSQL, S3, objektlagring, distribuert nøkkel–verdi-lagring, konsensus, tidsstyrte oppgaver, domenenavnoppslag og e-postfunksjonalitet, og det er ikke nødvendig å installere Bazel. Hvis du også vil bygge inn den serverløse funksjonskjøretiden (`workerd`), installerer du Bazel og aktiverer deretter funksjonen `worker_workerd`.

Eksempel på uavhengig bygging kombinert etter rolle:

```sh
# Bygg bare lagringsgrunnlaget (objekter, nøkkel-verdi, konsensus og kompaktisering)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Bygg bare PostgreSQL og S3-gatewayen
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Hvis du vil bidra til utviklingen og kjøre testsuiten, kjører du `./init.sh` for å installere de delte utviklingsskriptene, og deretter `./test.sh`. Før byggingen kan du også bruke `./sync.js --dry-run` til å forhåndsinspisere arbeidsområdemappene. For mer informasjon om validering av arbeidsområdet, testing per modul og offlinebygging, se [Bygging og testing i ett arkiv](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Relaterte depoter og videre lesing

- [Offisielle Docker Hub-images](https://hub.docker.com/r/anydb/anydb): Forhåndsbygde images for både Linux AMD64 og ARM64.
- [Kontainerorkestrering og utviklingsmiljø med ett klikk](https://github.com/anydb-run/docker): Orkestrering for utvikling på én maskin og med to depoter, sammenligningsmiljø med opprinnelig PostgreSQL samt nettbasert kontrollpanel.
- [Kompatibilitetstestsett](https://atomgit.com/anydb/compat): Ende-til-ende-kompatibilitetsvalidering for virkelige drivere og applikasjoner med åpen kildekode.
- [Arbeidsområde for ytelsesvurdering](https://atomgit.com/anydb/bench): Benchmarktesting med YCSB, TPC-H og blandede belastninger for objektlagring.

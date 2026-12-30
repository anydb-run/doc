<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Klikk for å prøve AnyDB, ein distribuert database" />
    </picture>
  </a>
</p>

# AnyDB

I den kunstigintelligente tidsalderen er dei viktigaste brukarane av databasar i ferd med å gå frå menneske til intelligente agentar.

Éin samtale, éin oppgåve, éin generert applikasjon – databasar blir oppretta når som helst og kvar som helst, og held fram med å vekse.

Denne nye modellen med uendelege databasar bryt direkte gjennom den tradisjonelle databasearkitekturen:

- Uhaldbare mengder av mikrobasar:

  Tradisjonelle databasar tildeler prosessar, delt minne og tilkoplingsbasseng per instans, og brukar mykje minne sjølv når dei står tomme.

  Overfor dei uendelege mikrobiblioteka som kan opprettast når som helst og ligg i dvale i lang tid, strekkjer maskinvarea til det ytterste og ein står makteslaus.

- Høg kompleksitet i drift og vedlikehald:

  Etter kvart som utviklingskostnadene blir lågare, har «lag ein heil nettside med éi setning» blitt vanleg.

  Å setje opp miljø og konfigurere nøklar for intelligente agentar er i ferd med å bli ein ny driftskostnad.

  Databasar, objektlagring, domenenamn, sertifikat, e-post, tidsstyrte oppgåver og så bortetter.

  Fleire tenester opererer kvar for seg, og vedlikehaldskostnadene blir høge.

- Begrensa skalerbarheit:

  Løysingar som [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) er bygd på SQLite og objektlagring. Sjølv om dei er lette å starte, har éin database ein øvre lagringsgrense på berre 10 GB, og skrivinga er òg avgrensa av ei enkelt seriekobla prosess.

  Så snart trafikken og datamengda til ein tilfeldig oppretta applikasjon eksploderer, møter han raskt arkitekturens tak for kapasitet og gjennomstrøyming.

Den nye tidsalderen krev ein ny arkitektur.

AnyDB er skapt nettopp for dette. Det er bygd frå grunnen av i Rust og utforma som ein fullstack-grunnmur for uendelege databasar i kunstig intelligens-tidsalderen.

AnyDB = objektlagring + database + serverlaus funksjonskøyrer + tidsstyrte oppgåver + e-posttenar + automatisk sertifikatinnhenting + domenenamsgjennomføring + …

## Arkitekturfordelar

### Støttar uendelege databasar og uendelege tabellar

I tradisjonelle databasar må ein opprette ei ny katalog og fleire fysiske filer i filsystemet for kvar ny database eller tabell, i tillegg til å kopiere systemkatalogar. Dette tek fleire MB med diskplass og bruker merkeminn og filhandtak. Når ein opprettar titusenvis av slike, kan noden bli overbelast.

I AnyDB er kvar organisasjon, database og tabell berre eit lettvektsnummerert prefiks i ein samla nøkkelrom. Ingen fysiske filer blir oppretta, og ingen separate prosessar eller faste minnepoolar blir tildelte.

Når ein opprettar ein tom organisasjon eller database, aukar diskbruken med berre om lag 1 KB metadata; ein tom tabell aukar han med berre nokre hundre byte metadata.

Data og metadata blir lasta inn ved behov og automatisk fjerna når dei ikkje er i bruk: Sjølv om millionar av databasar og tabellar oppretta av intelligente agentar ligg i langvarig dvale i klyngja, er minnebruken nesten null når ingen førespurnader kjem, og responsen kjem straks det kjem ein.

### Eitt underlag dekkjer heile stakkelen, lågare driftskostnad

Eitt enkelt spegelbilete omfattar all kapasiteten ein heil nettstad-backend treng, og funksjonane kan aktiverast etter behov:

- Distribuert relasjonsdatabase (kompatibel med PostgreSQL, med innebygd vektor- og fulltekstsøking)
- Valkey nøkkel-verdi lesing og skriving, Lua-skript og berre-lesereplikaer (aktivert etter behov)
- S3-kompatibel objektlagring
- Serverlaus funksjonskjøretid
- Distribuerte tidsstyrte oppgåver
- E-posttenar
- Automatisk søking om sertifikat
- Autoritativ domenenamnopplossing

Ein treng ikkje lenger gjentatt konfigurasjon av nøklar i ei rekke eksterne skytenestear; rundt éin organisasjon kan løyningar, kvoter og tilbakekalling handterast sentralt i éin operasjon.

Når serverlaus funksjonskjøretid, database-motoren og objektlagringa blir samla i éin prosess, kan ein òg fjerne heile kommunikasjonskostnaden mellom tenester og oppnå ei merkbar ytingforbetring:

- Fjernar fleire nettverkssteg og gatewaykostnader:

  I tradisjonell skyarkitektur må ein funksjon som slår opp i ein database, passere nettverk, TLS-handhelsing og ein tilkoblingspool-proxy (vanlegvis 1–5 millisekund innan same datasenter, men ofte 10–30 millisekund på tvers av regionar eller gjennom ein HTTP-gateway); når ein funksjon eller database les eller skriv til objektlagring i skya, må det òg gå gjennom HTTPS, signaturbasert autentisering og vidareføring via ein gateway (10–50 millisekund per operasjon, med langhaleverkar på 50–150 millisekund).

  Dersom éi forretningsførespurnad berre omfattar nokre få databasesøkingar og éin eller to fillesingingar eller -skrivingar, kan nettverksturen mellom tenestene alene ta fleire titals til over hundre millisekund.

- Direkte tilkopling innanfor prosessen gjer heile kjeda mykje raskare:

  AnyDB integrerer den innebygde `workerd`-funksjonskjøretida, database-motoren og objektlagringa i same prosess, og dei deler same `hio`-hendingsløype. Når ein funksjon får tilgang til databasen, objektlagringa og hendingutløysarane på same node, går kommunikasjonen direkte gjennom prosessinterne kanalar, utan HTTP, utan ekstra krypteringshandhelsingar og utan vidareføring gjennom ein ekstern gateway.

  Ein databasesøking eller ein lesing/skriving av objekt på same node blir redusert til 0,1–0,5 millisekund; sjølv QUIC-direktekoplingar mellom nodar i klyngja tek berre 0,5–2 millisekund.

  Samanlikna med tradisjonelle arkitekturar som set saman fleire tenester, kan forsinkinga per lagrings- og databasetilkalling reduserast 10–50 gonger. For typiske grensesnitt og oppgåver til intelligente agentar som rekkjefølgjevis søkjer i databasen, les og skriv filer og utløyser tilbakekall, kan den ende-til-ende-responstida vanlegvis bli 5–20 gonger raskare, medan langhaleforsinkinga ved høg samtid òg blir kraftig redusert.

### Markant lågare lagringskostnader

- Objektlagring: erasure coding kombinert med transparent komprimering i fleire nivå

  Samanlikna med tradisjonelle tre replikar, som tek 3 gonger så mykje diskplass, treng erasure coding berre 1,5 gonger (for små klynger: `2+1`, `4+2`) eller til og med 1,25 gonger (for store klynger: `8+2`, `16+4`). Berre redundansen sparar dermed 50 %–58 % eller meir plass.

  Når ein i tillegg legg til den rein Rust-implementerte `mzstd`- og LZ4-komprimeringa i fleire nivå, kan ein vanlegvis spare ytterlegare 50 %–75 % på loggar, JSON-objekt og tekstbaserte objekt (allereie komprimert lyd og video samt bilete blir automatisk skipa over, slik at datamaskinkraft ikkje blir bortkasta).

- Relasjonsdatabase: kraftig lågare kostnad samanlikna med tradisjonell PostgreSQL med tre replikar

  Tradisjonell PostgreSQL med høg tilgjengelegheit blir vanlegvis distribuert med éin hovudnode og to underordna nodar, altså tre replikar. Både tabelldata, indeksar og loggar blir lagrade i tre eksemplar.

  PostgreSQL komprimerer dessutan standard berre store felt på over 2 KB (TOAST, med `pglz` eller `lz4`). I vanlege forretnings-tabellar blir dei mange små radene, korte tekstane og indeks sidene stort sett ikkje komprimerte.

  AnyDB komprimerer tabellar og indeksar som heile datablokker i fleire nivå (varm-lagret bruker LZ4, medan varmt og kaldt-lagret bruker den meir komprimerande `mzstd` og støttar delte ordbøker). Deretter blir dataa lagra med erasure coding (1,5 eller 1,25 gonger storleiken), og bakgrunnsprosessen treng berre å utføre éin samanslåing.

  Med den samla komprimeringa og fordelane med erasure coding blir den totale diskbruken vanlegvis berre ein tredel til ein femtedel av tradisjonell tre-replika-lagring, sjølv når forretningsdataa hovudsakleg består av lang tekst (der PostgreSQL allereie har utløyst TOAST-komprimering). Dersom dataa hovudsakleg består av vanlege små rader og mange indeksar, kan diskbruken til og med fellast til ein femtedel–ein tidel.

### Overskriding av enkeltdatabase-tak, jamn horisontal skalering

- Svært lett start, ingen databasemigrering ved volumutbrott:

  AnyDB er i botnen naturleg basert på distribuert shard-lagring.

  Mikrodatabasar oppretta ad hoc utvidast automatisk over splitter og noder ved trafikkøkking, utan nedstøyng, deling eller migrering mellom motorar.

- Tilstandslaus berekningslag:

  Alt varig data blir lagra i objektlagringa, medan berekningsnodane lokalt berre held på akselererande hurtigbufferar som kan kastast når som helst.

  Berekningsnodar kan leggast til eller takast bort når trafikkbehovet krev det. Sjølv om ein node krasjar, treng ein ikkje redde den lokale disken. Når leigeavtalen går ut (standard 15 sekund, men kan konfigurerast etter behov), tek andre nodar automatisk over, og ingen innleverte transaksjonar går tapt.

- Støttar varmkapasitetsutviding:

  Lagringsnodar og lagringspoolar kan utvidast online utan tenestestans, utan behov for å stanse systemet, flytte databasar eller gjenoppbygge gamle data.

  Til dømes kan ein i startfasen opprette ein `2+1`-lagringspool med 3 maskiner. Når dataa veks og ein kjøper nye maskiner, kan ein montere ein ny pool med den meir plassbesparande `8+2`-konfigurasjonen og auke vektinga til den nye poolen, slik at nye data automatisk blir retta dit.

  Når ein treng å ta gamle maskiner ut av drift, reduserer ein vektinga til den gamle poolen til 0. Bakgrunnsprosessen reduserer automatisk farten og flyttar gamle data over til den nye poolen medan drifta held fram. Når dataa er ferdig flytta, kan den gamle poolen takkast trygt ut av drift.

- Bakgrunnsmerging avkopla frå online-spørringar:

  Samanslåing og søppelsanking for data som tek mykje diskplass, kan flyttast til separate, lågkostnadsmaskiner og køyre asynkront. Slik tek dei ikkje datamaskinkraft eller diskbandbreidd frå pågåande nettverkspørsmål, og forsinkinga held seg stabil ved høg samtid.

### Eige utvikla grunnleggjande kjøretid og inaktiv tilkopling

- Eige utvikla asynkront kjøretid og nettverksbibliotek:

  Grunnlaget er det eige utvikla [hio](https://atomgit.com/anydb/hio), som omfattar asynkron planlegging, fil-I/O og nettverksstakkane TCP, UDP, TLS, HTTP og QUIC. På Linux blir `io_uring` aktivert som standard, og `epoll` blir støtta automatisk.

  Vi brukar ein arkitektur med eitt tråd per kjerne, der arbeidstrådar er bundne éin-til-éin til CPU-kjernene. Kvar kjerne har sin eigen hendingssløyfe og minnepool, noko som eliminerer låsekonkurranse mellom kjerner og kontekstbytte på kritiske vegar.

  I samanlikning på 11 virkelege maskinar over plattformer og 103 benchmarkscenarion, snittalast Æ 1,4 gongar raskare enn vanlege Rust-async-runtime.

- Store mengder inaktive tilkoplar brukar nesten ingen minne:

  På Linux viser praktiske målingar at 20 000 inaktive TCP-tilkoplingar berre brukar 311,2 KiB haugsminne, noko som samsvarar med 15 byte per tilkopling.

  Når ein tilkopling blir inaktiv, frigjer systemet lese- og skrivebuffertene og køyremiljøet, og held berre eit svært lite merke som overvakar porten, slik at minne ikkje blir brukt sprett.

  For tilkoplingar som har vore inaktive lenge, blir øktstatusen samla og pakka ytterlegare; det ledige fysiske minnet blir regelmessig rydda og levert tilbake til operativsystemet.

  Så snart klienten sender ein ny førespurnad, vekker systemet økta og gjenopprettar situasjonen umiddelbart, utan at tenesta merkar noko.

## Rask prøving

Bruk éi Docker-kommando for å starte ein enkelt nod med varig volum (byt ut passordet med ditt eige passord):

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

Meir om lokal utvikling, helsekontrollar og Compose-koordinering finn du i [Utviklingsmiljø](./deploy/dev.md); for produksjonsinstallasjon av binære filar på nakne maskinar og høgt tilgjengelege klynger, sjå [Produksjonsklynger](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` blir berre brukt til å stille inn standard PostgreSQL-løyningsord; dersom du òg skal initialisere tilgangsnøkler for S3-objektlagring, sjå [Initialisering og hantering av legitimasjon](./deploy/init.md).

## Dokumentasjonsnavigasjon

- [Arkitekturoversikt](./arch/overview.md): Lagdelt plassering over heile stakken, styring av fleirbrukarar og mekanismar for integrering av alle laga i same prosess.
- [Objektlagringslaget](./arch/storage.md): S3-kompatibel protokoll, erasukoding, hierarkisk komprimering, varm kapasitetsutviding, konsensusruting og direkte skriving til rådiskar.
- [Relasjonsdatabaselaget](./arch/db.md): PostgreSQL-kompatibel, nøkkel-verdi-motor for objektorientert lagring, tolags hurtigbuffer, tilstandslaus databehandling og distribuerte transaksjonar.
- [Kjøretid for funksjonar og utvidingstenester](./arch/runtime.md): Innebygd `workerd`-kjøretid for funksjonar, distribuerte tidsstyrte oppgåver, e-post, sertifikat og domenenamneløysing.
- [Utviklingsmiljø](./deploy/dev.md): Rask oppstart med Docker på éin node, verifisering av permanent lagring, styring av fleire organisasjonar og Compose-orkestrering.
- [Produksjonskluster](./deploy/cluster.md): Linux-binære installasjonspakkar og systemd-drift, tre-nodes kluster med høgt tilgjengelegheit og skilda lagring og databehandling.
- [Initialisering og hantering av legitimasjon](./deploy/init.md): Løyningsord for éin maskin, initialisering av alle motorar (PostgreSQL og S3-nøkler) og gjenoppretting av rotadministrator.
- [Oppgåvefordeling og token i kontrollflata](./deploy/control.md): oppgåvefordeling mellom databasen og HTTP-grensesnittet, opphavleg rolleautorisering og ein einsarta tokenmodell.
- [Aktivering og tilgangsstyring for PostgreSQL](./pg/provision.md): Styring av fleire organisasjonar og databasar, rolleautorisering og innebygde utvidingar.
- [Aktivering og autorisering av Valkey](./valkey/provision.md), med [tilkopling og lese- og skriving](./valkey/usage.md), [utføring av Lua-skript](./valkey/lua.md), [berre-lesereplikaer](./valkey/replica.md) og [forespurnad om forbruk](./valkey/metering.md).
- [Aktivering og drift av objektlagring](./storage/provision.md): Lagringsbasseng, tilgangsnøkler, klienttilkopling og utviding medan systemet køyrer.
- [Aktivering og drift av kjøretid for funksjonar](./fn/provision.md): Publisering av funksjonar, utløysarkall og binding innanfor prosessen.
- [Referanse for konfigurasjonsfiler](./deploy/config.md): Fullstendig forklaring av `node.nt`, dei valfrie rollefilene med endinga `.nt` og miljøvariablar.
- [Domenenamneløysing](./dns/provision.md): Autoritative soner og postar, dynamisk genererte e-postpostar.
- [Automatisering av sertifikat](./cert/provision.md): Automatisk utferding og fornying via ACME, varm innlasting og distribusjon til fleire endepunkt.
- [E-postteneste](./mail/provision.md): Aktivering av e-postdomene, DKIM, ruting og videresending samt avsenderkontoar.

## Bygg frå kjeldekode

Viss du vil kutte binarestørleiken etter rolle eller delta i kjerneutviklinga, kan du klone open kjelde-lagret `anydb` og byggje (installer Rust-verktøykjeda og [Bun](https://bun.sh) i forkveld):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Hent den låste versjonen av den sjølvstende workerd (trengst for å løyse opp avhengskap i app-arbeidsområdet)
./sync.js

# Bygg tjenarsida (anydbd) og kommandolinjeverktøyet (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Standardbygget inneheld PostgreSQL, S3, objektlagring, distribuert nøkkel–verdi, konsensus, tidsstyrte oppgåver, domenenamnauprising og e-postfunksjonalitet, så det trengst ikkje å installere Bazel. Viss du vil byggje inn køyretida for serverlause funksjonar (`workerd`), installerer du Bazel og slår på `worker_workerd`-funksjonen.

Døme på uavhengig bygg basert på rollekombinasjonar:

```sh
# Bygg berre lagringsgrunnlaget (objekt, nøkkel-verdi, konsensus og kompaktering)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Bygg berre PostgreSQL og S3-gatewayen
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Viss du vil delta i utviklinga og køyre testsamlinga, køyr `./init.sh` for å installere felles utviklingsskript, og køyr deretter `./test.sh`; før bygginga kan du òg køyre `./sync.js --dry-run` for å førehandskontrollere arbeidsområdemappa. Meir om arbeidsområdevalidering, modulbasert testing og offlinebygging finst i [Bygging og testing i eitt repo](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Relaterte arkiv og vidare lesing

- [Offisielle Docker Hub-image](https://hub.docker.com/r/anydb/anydb): førehandbygde image for både Linux AMD64 og ARM64.
- [Kontainerorkjestrering og utviklingsmiljø med eitt klikk](https://github.com/anydb-run/docker): orkjestrering for utvikling på éin maskin og med to databasear, samanlikningsmiljø med opphavleg PostgreSQL og nettbasert konsoll.
- [Kompatibilitetstestsett](https://atomgit.com/anydb/compat): ende-til-ende-kompatibilitetsvalidering for verkelege drivarar og open kjelde-applikasjonar.
- [Arbeidsområde for ytelsesmåling](https://atomgit.com/anydb/bench): benchmarktestar med blanda last for YCSB, TPC-H og objektlagring.

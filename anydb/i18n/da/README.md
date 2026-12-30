<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Klik for at prøve AnyDB-distribuerede databaser" />
    </picture>
  </a>
</p>

# AnyDB

I den kunstige intelligens' tidsalder er databasernes primære brugere ved at skifte fra mennesker til intelligente agenter.

Én samtale, én opgave, én applikation genereres – databaser oprettes når som helst og hvor som helst og vokser konstant.

Denne nye model med uendelige databaser rammer direkte igennem traditionelle databasearkitekturer:

- Uholdbare mængder af mikrobaser:

  Traditionelle databaser tildeler processer, delt hukommelse og forbindelsespuljer pr. instans, og selv tomme kørsler optager betydelig hukommelse.

  Over for uendelige mikro-databaser, der kan oprettes når som helst og derefter ligge inaktive i lang tid, er hardwaren stram, og man kan kun betragte situationen med respekt.

- Høj kompleksitet i drift og vedligeholdelse:

  I takt med at udviklingsomkostningerne fortsat falder, er det blevet almindeligt at »lave et websted med én sætning«.

  At opsætte miljøer og konfigurere nøgler til intelligente agenter er ved at blive en ny driftsomkostning.

  Databaser, objektlagring, domænenavne, certifikater, e-mail, tidsplanlagte opgaver og så videre.

  Mange tjenester fungerer hver for sig, hvilket medfører høje vedligeholdelsesomkostninger.

- Begrænset skalerbarhed:

  Løsninger som [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) er bygget på SQLite og objektlagring. Selvom de er lette at komme i gang med, har en enkelt database kun en kapacitetsgrænse på 10 GB, og skrivning begrænses desuden af en enkelt serialiseret punkt.

  Så snart trafikken og datamængden i en tilfældigt oprettet applikation eksploderer, rammer den hurtigt arkitekturens loft for kapacitet og gennemstrømning.

En ny tidsalder kræver en ny arkitektur.

AnyDB er skabt til netop dette formål. Det er bygget fra bunden i Rust og udgør en fuldt integreret platform, der understøtter uendelige databaser og er udviklet specielt til kunstig intelligens' tidsalder.

AnyDB = objektlagring + database + serverfri funktionskørsel + tidsplanlagte opgaver + e-mailserver + automatisk certifikatansøgning + domæneløsning + …

## Arkitekturfordele

### Understøtter uendelige databaser og uendelige tabeller

I traditionelle databaser kræver oprettelsen af hver database eller tabel en ny katalogstruktur og flere fysiske filer i filsystemet samt kopiering af systemkataloger. Det optager flere MB diskplads samt en betydelig mængde hukommelse og filhåndtag. Når der oprettes titusindvis af dem, kan det overbelaste noden.

I AnyDB er hver organisation, database og tabel blot et letvægtsnummerpræfiks i et fælles nøgleområde. Der oprettes ingen fysiske filer, og der allokeres hverken separate processer eller faste hukommelsespuljer.

Oprettelse af en tom organisation eller en tom database tilføjer kun omkring 1 KB metadata på disken; en tom tabel tilføjer blot nogle få hundrede bytes metadata.

Data og metadata indlæses efter behov og fjernes automatisk, når de ikke længere bruges: selv hvis millioner af databaser og tabeller, oprettet af intelligente agenter, ligger inaktive i klusteret i lang tid, er hukommelsesforbruget næsten nul, når der ikke er forespørgsler, og de besvares øjeblikkeligt, når der kommer en.

### Én basis dækker hele stakken og reducerer driftsomkostningerne

Én enkelt image rummer samlet alle de funktioner, der kræves til en komplet webstedsbackend, og de kan aktiveres efter behov:

- Distribueret relationsdatabase (kompatibel med PostgreSQL med indbygget vektor- og fuldtekstsøgning)
- Valkey nøgle-værdi læs/skriv, Lua-scripts og read-only-replikaer (aktiveres efter behov)
- S3-kompatibel objektlagring
- Serverløs funktionskørselsmiljø
- Distribuerede tidsplanlagte opgaver
- E-mailserver
- Automatisk ansøgning om certifikater
- Autoritativ domænenavneopløsning

Der er ikke længere behov for gentagne konfigurationer af nøgler mellem et dusin eksterne cloudtjenester. For hver organisation kan rettigheder, kvoter og ressourcefritagelse håndteres centralt med ét klik.

Når serverløse funktionskørselsmiljøer, databaseengine og objektlagring integreres i samme proces, kan omkostningerne ved kommunikation mellem tjenester elimineres direkte, hvilket giver en betydelig ydeevneforbedring:

- Fjernelse af omkostninger ved flere netværksspring og gateways:

  I traditionelle cloudarkitekturer skal en funktion, der tilgår en database, igennem netværket, TLS-håndtryk og en forbindelsespool-proxy (typisk 1 til 5 millisekunder på samme datacenter, men ofte 10 til 30 millisekunder på tværs af regioner eller via en HTTP-gateway). Læsning og skrivning til cloud-objektlagring fra en funktion eller database kræver desuden HTTPS, signaturbaseret godkendelse og gatewayvideresendelse (10 til 50 millisekunder pr. operation, med lange haletider på op til 50 til 150 millisekunder).

  Hvis en enkelt forretningsforespørgsel blot indeholder et par databaseforespørgsler og en eller to fillæsninger eller -skrivninger, kan selve netværkskommunikationen mellem tjenester alene forbruge flere dusin til over hundrede millisekunder.

- Direkte forbindelse inden for samme proces giver en markant hurtigere ende-til-ende-ydeevne:

  AnyDB integrerer den indbyggede `workerd`-funktionskørselsmiljø, databaseengine og objektlagring i samme proces, hvor de deler den samme `hio`-eventloop. Når funktioner tilgår databasen, objektlagringen og eventtriggerne på samme node, foregår det direkte via interne proceskanaler – uden HTTP, uden ekstra krypteringshåndtryk og uden videresendelse gennem en ekstern gateway.

  En enkelt databaseforespørgsel eller læse-/skriveoperation til objektlagring på samme node reduceres til 0,1 til 0,5 millisekunder (selv direkte QUIC-forbindelser på tværs af noder i klusteret tager kun 0,5 til 2 millisekunder).

  Sammenlignet med traditionelle arkitekturer, der sammensætter flere tjenester, kan forsinkelsen ved hver enkelt lagrings- og databasekommunikation reduceres 10 til 50 gange. For typiske grænseflader og agentopgaver, der i én forespørgsel udfører flere databaseforespørgsler, fillæsninger og -skrivninger samt udløser callbacks, kan den samlede responstid typisk forbedres 5 til 20 gange, mens haleforsinkelserne ved høj belastning også reduceres markant.

### Markant lavere lageromkostninger

- Objektlagring: erasure coding kombineret med gennemsigtig komprimering i flere lag

  Sammenlignet med traditionelle tre-replikker, der kræver 3 gange så meget diskplads, kræver erasure coding kun 1,5 gange så meget (i små klustere `2+1` og `4+2`) eller endda 1,25 gange så meget (i store klustere `8+2` og `16+4`). Alene redundansen sparer dermed over 50 % til 58 % plads.

  Med den yderligere gennemsigtige komprimering i flere lag fra `mzstd` og LZ4, som begge er implementeret rent i Rust, kan der typisk spares yderligere 50 % til 75 % på logfiler, JSON- og tekstbaserede objekter (komprimeret lyd og video samt billeder springes automatisk over, så der ikke spildes regnekraft).

- Relationsdatabase: markant lavere omkostninger end traditionel PostgreSQL med tre replikker

  En traditionel højtilgængelig PostgreSQL-implementering anvender typisk én primær og to sekundære noder med tre replikker, så tabeller, indekser og logfiler alle gemmes i tre fulde kopier.

  Samtidig aktiverer PostgreSQL som standard kun komprimering af enkelte værdier (TOAST, med `pglz` eller `lz4`) for store felter på over 2 KB. I almindelige forretningstabeller med mange små rækker, kort tekst og indeksider komprimeres stort set intet.

  AnyDB komprimerer tabeller og indekser som helheder i flere lag (varmlaget bruger LZ4, mens det varme og kolde lag bruger den mere komprimerende `mzstd` med understøttelse af delte ordbøger) og lagrer dem derefter med erasure coding (1,5 eller 1,25 gange originalstørrelsen). I baggrunden kræves der kun én sammentrækningsoperation.

  Med den samlede komprimering og fordelene ved erasure coding udgør den samlede diskplads typisk kun en tredjedel til en femtedel af det traditionelle tre-replikaforbrug, selv når forretningen primært består af lang tekst, hvor PostgreSQL allerede har aktiveret TOAST-komprimering. Hvis der primært arbejdes med almindelige små rækker og mange indekser, kan diskforbruget endda reduceres til en femtedel til en tiendedel.

### Gennembryder grænsen for én database og muliggør jævn horisontal skalering

- Meget let at starte og ingen databaseflytning ved kraftig vækst:

  AnyDB er i bund og grund baseret på distribueret sharded lagring.

  Mikrobaser, der oprettes hurtigt, udvides automatisk på tværs af partitioner og noder, når trafikken eksploderer, uden behov for nedetid, opdeling eller migration mellem forskellige motorer.

- Tilstandsfrilagt beregningslag:

  Alle permanente data lagres i objektlagringslaget, mens beregningsnoden lokalt kun gemmer en hurtig cache, der når som helst kan kasseres.

  Beregningsnoder kan tilføjes eller fjernes efter behov alt efter trafikken. Selv ved uventet nedbrud er der ingen lokal disk, der skal reddes. Når lejeperioden udløber (standard 15 sekunder, men kan konfigureres efter behov), overtager andre noder automatisk, og allerede committede transaktioner går ikke tabt.

- Understøtter udvidelse under drift:

  Lagernoder og lagringspuljen understøtter onlineudvidelse uden nedetid, uden behov for at standse systemet, migrere databaser eller genopbygge eksisterende data.

  Hvis man eksempelvis i begyndelsen opretter en `2+1`-lagringspulje på 3 maskiner, kan man efterhånden som dataene vokser tilføje nye maskiner og direkte montere en ny pulje med den mere pladsbesparende `8+2`-konfiguration. Ved blot at øge vægten på den nye pulje flyttes nye data automatisk dertil.

  Når en gammel maskine skal tages ud af drift, sænkes vægten på den gamle pulje til 0. Baggrunden begrænser derefter automatisk hastigheden og flytter de gamle data til den nye pulje, så der frigives plads til online-læsning og -skrivning. Når puljen er tom, kan den gamle pulje sikkert afvikles.

- Afkobling mellem baggrundssammenføjning og onlineforespørgsler:

  Diskintensive operationer som datafletning og sopsamling kan afgrænses til separate, billige maskiner og køres asynkront, så de ikke optager regnekraft eller diskbåndbredde fra onlineforespørgsler. Det sikrer stabil forsinkelse ved høj belastning.

### Eget grundlæggende kørselsmiljø og inaktivitetsbaseret forbindelsessøvn

- Eget asynkront kørselsmiljø og netværksbibliotek:

  Grundlaget er det selvudviklede [hio](https://atomgit.com/anydb/hio), som omfatter asynkron planlægning, fil-I/O samt netværksstakke til TCP, UDP, TLS, HTTP og QUIC. På Linux aktiveres `io_uring` som standard, og der er automatisk kompatibilitet med `epoll`.

  Arkitekturen anvender én enkelt tråd pr. kerne, hvor arbejdstrådene er bundet én-til-én til CPU-kerne. Hver kerne har sin egen eventloop og egen hukommelsespulje, hvilket eliminerer konkurrence om lås og kontekstskift på kritiske spor på tværs af kerner.

  I en sammenligning med 103 benchmarks på 11 fysiske maskiner på tværs af platforme var den i gennemsnit 1,4 gange hurtigere end førende asynkrone Rust-runtimes.

- Et stort antal inaktive forbindelser optager næsten ingen hukommelse:

  På Linux optager 20.000 inaktive TCP-forbindelser målt kun 311,2 KiB heap-hukommelse, svarende til 15 bytes pr. forbindelse.

  Så snart en forbindelse bliver inaktiv, frigiver systemet dens læse- og skrivecache samt dens kørselskontekst og efterlader kun et meget lille markørobjekt, der lytter efter indkommende forbindelser. Dermed forbruges der ikke længere hukommelse unødigt.

  Hvis en forbindelse forbliver inaktiv i længere tid, pakkes sessionsstatussen yderligere centraliseret. Den frigivne fysiske hukommelse ryddes regelmæssigt og returneres til operativsystemet.

  Så snart klienten sender en ny forespørgsel, vækkes forbindelsen øjeblikkeligt, og den tidligere tilstand genoprettes uden, at forretningen bemærker noget.

## Hurtig opstart

Brug én enkelt Docker-kommando til at starte en enkelt-node-instans med permanent volumen (udskift adgangskoden med din egen):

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

Se mere om lokal udvikling, sundhedskontrol og Compose-orchestrering i [Udviklingsmiljø](./deploy/dev.md); se [Produktionskluster](./deploy/cluster.md) for installation af binære filer på fysiske maskiner i produktion og oprettelse af højtilgængelige klustere.

`ANYDB_POSTGRESQL_PASSWORD` bruges udelukkende til at indstille standardadgangskoden til PostgreSQL; hvis du samtidig vil initialisere S3-objektlagringsadgangsnøgler, se [Initialisering og legitimationsoplysningstyring](./deploy/init.md).

## Dokumentationsnavigation

- [Arkitekturoversigt](./arch/overview.md): Placering af hele stakken i lag, styring af flere lejere og integration af alle lag i samme proces.
- [Objektlagringslaget](./arch/storage.md): S3-protokollkompatibilitet, eraser coding, hierarkisk komprimering, dynamisk udvidelse, konsensusbaseret routing og direkte skrivning til fysiske diske.
- [Relationsdatabaselaget](./arch/db.md): PostgreSQL-kompatibilitet, nøgle-værdi-motor til objektorienteret lagring, to-niveauers cache, tilstandsfri beregning og distribuerede transaktioner.
- [Funktionstidsløb og udvidelsestjenester](./arch/runtime.md): Indbygget `workerd`-funktionstidsløb, distribuerede tidsbestemte opgaver, e-mail, certifikater og domænenavnsoversættelse.
- [Udviklingsmiljø](./deploy/dev.md): Hurtig opstart på én node med Docker, validering af persistent lagring, styring af flere organisationer og Compose-orkestring.
- [Produktionskluster](./deploy/cluster.md): Linux-binære installationspakker med systemd-deployment, høj tilgængelighed med tre noder og adskilt beregning og lagring i klusteret.
- [Initialisering og legitimationsoplysningstyring](./deploy/init.md): Adgangskode til en enkelt node, initialisering af alle motorer (PostgreSQL og S3-nøgler) samt gendannelse af rodadministratoren.
- [Opdeling af kontrolfladen og tokens](./deploy/control.md): opdeling mellem database og HTTP-grænseflade, nativ rolleautorisering samt enhedlig tokenmodel.
- [Aktivering og rettigheder for PostgreSQL](./pg/provision.md): Styring af flere organisationer og databaser, rollebaserede rettigheder samt indbyggede udvidelser.
- [Valkey opsætning og autorisering](./valkey/provision.md), herunder [forbindelse og læs/skriv](./valkey/usage.md), [kørsel af Lua-scripts](./valkey/lua.md), [read-only-replikaer](./valkey/replica.md) og [anvendelsesforespørgsel](./valkey/metering.md).
- [Aktivering og deployment af objektlagring](./storage/provision.md): Lagerpuljer, adgangsnøgler, klientadgang og online udvidelse.
- [Aktivering og deployment af funktionstidsløb](./fn/provision.md): Publicering af funktioner, anrop via triggere og binding inden for samme proces.
- [Reference til konfigurationsfiler](./deploy/config.md): Fuldstændig beskrivelse af `node.nt`, de valgfrie rollers `.nt`-filer og miljøvariabler.
- [Domænenavnsoversættelse](./dns/provision.md): Autoritative zoner og poster samt dynamisk genererede e-mailposter.
- [Certifikatautomatisering](./cert/provision.md): Automatisk udstedelse og fornyelse via ACME, hot loading og distribution til flere endepunkter.
- [E-mailtjeneste](./mail/provision.md): Aktivering af e-maildomæner, DKIM, routing og videresendelse samt afsende konti.

## Byg fra kildekode

Hvis du ønsker at reducere den binære filstorrelse efter rolle eller deltage i kernetudvikling, kan du kloné open source-repositoryet `anydb` og bygge den direkte (installer Rust-værktøjskæden og [Bun](https://bun.sh) på forhånd):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Hent en låst version af den selvstændige workerd (nødvendig til at analysere applikationsarbejdsområdets afhængigheder)
./sync.js

# Byg serverdelen (anydbd) og kommandolinjeværktøjet (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Standardbygningen omfatter PostgreSQL, S3, objektlagring, distribueret nøgle-værdi-lagring, konsensus, tidsbestemte opgaver, domænenavnsoversættelse og e-mail-funktionalitet, så Bazel behøver ikke installeres. Hvis du også vil inkludere det serverløse funktionstidsløb (`workerd`), skal du installere Bazel og aktivere funktionen `worker_workerd`.

Eksempel på separat bygning baseret på rollekombinationer:

```sh
# Byg kun lagergrundlaget (objekter, key-value, konsensus og kompaktivering)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Byg kun PostgreSQL og S3-gatewayen
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Hvis du vil deltage i udviklingen og køre testsuiten, skal du køre `./init.sh` for at installere de delte udviklingsscripts og derefter køre `./test.sh`. Før bygningen kan du også bruge `./sync.js --dry-run` til at forkontrolere arbejdsområdets kataloger. Yderligere oplysninger om validering af arbejdsområdet, modulkort test og offlinebygning findes i [Bygning og test i ét repository](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Relaterede depoter og yderligere læsning

- [Officielle Docker Hub-images](https://hub.docker.com/r/anydb/anydb): Forbyggede images til både Linux AMD64 og ARM64.
- [Containerorkestrering og udviklingsmiljø med ét klik](https://github.com/anydb-run/docker): Orkestrering af udvikling på én maskine og med to databaser, et referencemiljø med ren PostgreSQL samt en webkonsol.
- [Kompatibilitetstestsæt](https://atomgit.com/anydb/compat): Ende-til-ende-kompatibilitetsvalidering med virkelige drivere og open source-applikationer.
- [Arbejdsområde for ydeevneevaluering](https://atomgit.com/anydb/bench): Benchmarktest med YCSB, TPC-H og blandede belastninger på objektlagring.

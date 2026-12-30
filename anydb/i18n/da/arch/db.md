# Relationelt databaslag

Oven over objektlageret opbygges en distribueret relationel database med indfødt PostgreSQL-kompatibilitet, der kombinerer letvægt på enkeltmaskine med evne til horisontal udvidelse.

## PostgreSQL-kompatibel

- Indfødt protokol- og økosystem-kompatibilitet:

  Direkte kompatibilitet med PostgresQLs wire-protocol; tilslutning sker med `psql` og eksisterende drivere i alle sprog uden omkoding af forretningslogik.

  Understøtter fulde transaktioner, query-optimering, online tabelændringer og logisk replikation; kan ud over at køre som uafhængig primærdatabase også abonnere på eksisterende PostgreSQL-logiske replikationsstrømme til backup, read-only fordeling eller gnidningsfuld migration.

- Indbyggede plugins klar uåbnet:

  Vi har genimplementeret følgende almindelige PostgreSQL-plugins i Rust, indbygget direkte i motoren uden behov for eksterne dynamiske biblioteker; aktivér ved at eksekvere `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): vektorlagring og lignhedsregering, til agent-hukommelse og semantisk søgning.
  - [pg_cron](https://github.com/citusdata/pg_cron): indbyggede tidsplanlagte opgaver i databasen, der periodisk eksekverer SQL med standard Cron-syntaks.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): trigram-baseret fuzzy matching og lignhedsregering for tekst.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): almindelige kryptofunktioner til hash, kryptering og kryptografiske resuméer.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): generering af globalt unikke UUID'er i flere standardformater.
  - [citext](https://www.postgresql.org/docs/current/citext.html): strengtype der ignorerer store/små bogstaver, ofte brugt til e-mail og brugernavne.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): fjerner diakritiske tegn i multilinguistiske tegn, lettiger enhedssøgning.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): beregner editorafstand og fonetisk lighed for strenge.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): lagring af letvægts nøgle-værdi-samlinger i én kolonne.

  Derudover understøtter motoren indfødt full-text-søgning på kinesisk og flere sprog, og tilbyder et indbygget C-udvidelseskompabilitetslag, hvorigennem eksterne PostgreSQL-plugins kan indlæses efter behov.

## Nøgle-værdi-motor opbygget på objektlager

- Distribueret motor rettet mod objektlager (se [SlateDB](https://github.com/slatedb/slatedb)):

  Konventionelle databaser skriver tabeller og indeks direkte ud som en samling af lokale filer, begrænset af enkeltmaskinens kapacitet og antal filhåndtag.

  AnyDB følger [SlateDB](https://github.com/slatedb/slatedb)'s tilgang og bygger den distribuerede LSM-motor direkte oven over objektlageret: skrive lander først i write-ahead-loggen, og data der er flushet til disk danner immutable ordnede datafiler og versionsmanifest, alt samlet i objektlageret.

  I modsætning til konventionelle trikopier-distribuerede databaser (data opbevares i tre eksemplarer, hvor hver kopi udfører sin egen redundante merge) leverer objektlageret direkte fordele ved fejlrettende koder og transparent kompression; diskenudnyttelse reduceres med mere end halvdelen, og den unødvendige skrivespild og regnekraft fra multiplikatkopier elimineres.

  Baggrundsmerge af datafiler og affaldssamling udføres kun én gang og kan overdrages til en uafhængig proces `anydb-compactd` der kører asynkront på billige maskiner, uden at konkurrere med online-spørgsler om CPU og diskbåndbredde.

- Fusion af objektlager og databasemotor, eliminering af remote-opkaldsoverhead:

  De almindelige »database plus cloud-objektlager«-løsninger på markedet kræver ved hver logflush eller cold-data henter en HTTPS-kald til et eksternt S3-tjeneste, gennem DNS-opsløsning, krypteringshåndtryk, signaturautentificering og gateway-forwarding; en enkelt forespørgsel tager typisk 10-50 ms, med lange haler på 50-150 ms eller derover, og højfrekvent skrivning genererer betydelige API-omkostninger.

  AnyDB integrerer objektlager og databasemotor i ét samlet system og omløber fuldstændigt den eksterne S3-gateway-lænke:

  På enkeltmaskiner eller kombinerede lagring/beregning-noder kalder databasemotoren objektlageret direkte inden for samme proces med nul netværksserialiseringsoverhead, direkte via lokal NVMe-læs/skriv, med enkelt-rundtur i 0,1-0,5 ms-niveau.

  I multi-node-kluster, selv ved tværgående læs/skriv, kommunikerer noderne via letvægts QUIC binære persistente forbindelser (intern net: standard u-krypteret direkte overførsel med CRC32C-verifikation; tværgående offentligt net: tovejs TLS-kryptering og -autentificering efter behov), med LAN-rundeturer typisk omkring 0,5-2 ms.

  Samlet estimeret kan AnyDB, sammenlignet med arkitekturen med eksternt cloud-objektlager, reducere latens på de to kerneveje – synkron logflush af transaktionslog og cold-query henter – typisk med 10 til 50 gange (fra ti-til-hundredvis af ms til sub-ms eller 1-2 ms), samtidig med at fuldstændigt undgå eksterne objektlager pr-request-omkostninger.

  I 8-kernet YCSB-benchmark-målinger er den end-to-end SQL-punktquery median-latens ca. 0,13 ms, læs/skriv-mix-belastning median-latens ca. 0,86 ms, med overordnet respons i nærheden af en lokal database.

## To-lags hybrid-cache og on-demand cold read

- To-lags hybrid-cache med hukommelse + lokal disk (se [foyer](https://github.com/foyer-rs/foyer)):

  For at kombinere objektlagerets lave omkostninger og uendelige kapacitet med en lokal databases lave latens, har motoren implementeret en per-kernel-låsfri to-lags hybrid-cache med reference til [foyer](https://github.com/foyer-rs/foyer).

  Første lag bruger en `S3-FIFO`-cache i hukommelsen, andet lag bruger en lokal NVMe zonering disk-cache, og en frekvensfilter sikrer at kun gentagne henvendelser til hotte data-blokke skrives til disk, så tilfældige store tabelscans ikke spuler den varme cache.

  Samtidige henter for samme data-blokke samles automatisk og dedupliceres for at undgå cache-storm ved udgang af hotte nøgler.

- Fin-kornet on-demand cold read:

  Når en cold query ikke rammer cachen, behøver man ikke at downloade hele datafilen.

  Punktqueries henter præcise intervaller med standard 16 KB data-blokke (justerbar 4-64 KB); ved første læsning af en cold-filens hale hentes indeks og filter samlet i én 64 KB-batch.

  Rangeskaninger samler automatisk naboblokke til kontinuerte læsninger op til 1 MB, hvilket balancerer cold-start latens og sekventiel gennemsats.

## Statefri beregning og persistensgaranti

- Beregningsslaget er stateless – skalérbart efter behov, nedbrud uden byrde:

  Den SQL-gateway, der håndterer forbindelse og query-udførelse, er fuldstændig stateless, lagrer ingen lokal persistent data og kan tilføje eller fjerne noder efter trafikbelægning.

  De nøgle-værdi-beregningsnoder, der håndterer sharded læsning og skrivning, er ligeledes ikke afhængige af lokal disk til autoritative data: skrivebuffer i hukommelsen og to-niveauer-cache er blot bortkasselige accelerationslag – noderne betjener shards udelukkende via leasestøttede eksklusivrettigheder.

  Uanset om en beregningsnode mister strømmen utilsigtet, dræbes eller fjernes direkte, kræves der ingen manuel redning eller kopiering af lokal disk.

  Når en tidligere nodes leje udløber (standard 15 sekunder, konfigurerbart efter behov) eller den aktive nedlukning og overdragelse er gennemført, overtager andre noder i cluster automatisk shards: først incrementeres æra-antallet atomart på object storage-laget for at oprette en fence, hvorefter eventuelle forsinkede skrivelser fra den gamle node direkte afvises for at forebygge split-brain; derefter læses den seneste liste fra object storage, og ubekræftede logposter genafspilles, hvormed servicens hurtigt genoprettes.

- Persistensgaranti (nul tab af committede transaktioner):

  Alle transaktionscommits i relationale databaser – uanset om det er single-shard eller cross-shard – skal igennem den synkroniserede gruppe-commit-sti: flere parallelle transaktionerens WAL (write-ahead log) samles i batcher, og der skal ventes på, at den persistente skrivning til object storage-laget er bekræftet, før klienten modtager commit-success.

  I multicnode-clusters går loggen gennem underliggende multi-node-redundant persistens; så længe klienten modtager `COMMIT`-success, tabes allerede committede data aldrig (nul datatab), selv hvis beregningsnoder mister strømmen næste millisekond – uncommittede transaktioner rulleres automatisk tilbage efter fault recovery.

  Det underliggende nøgle-værdi-motor har også et valgfrit asynkront batch-persistens-tilstand, tilgængeligt for cache-lignende scenarier, der tolererer et kort datatab-vindue og prioriterer maksimal throughput, mens standard SQL-transaktioner som standard strengt garanterer synkron persistens.

## Implementering af distribuerede transaktioner

- Central tidsstyring og multi-version snapshot:

  AnyDB er ikke afhængig af en uafhængig central tidsserver, hvilket undgår central single-point-of-failure og ekstra round-trips til at hente tidsstempler tværs over noder.

  Hver node bruger Hybrid Logical Clock (HLC) til at generere globalt monotont voksende versions-tidsstempler; alle data gemmes multi-version efter nøgle + tidsstempel, læseanmodninger læser direkte den relevante snapshot-version, og læs/skriv blokerer hverken den anden.

- Lokal skrivebuffer og letvægts savepoints:

  Ændringer under transaktionsudførelse bufferes først i et lokalt overlay-lag og forurener ikke underliggende lager, før commit.

  Indlejrede `SAVEPOINT` og lokal rollback undsager kun de nøgler, som selve undertransaktionen har ændret – overheaden er proportionel med undertransaktionens ændringsvolumen – velegnet til kompleks forretningslogik og exception-håndtering.

- Single-shard koordineringsfri hurtigsti:

  Overvejende flertal af single-database eller single-shard transaktioner kræver ikke den komplekse to-fase commit.

  Ved commit, hvis alle ændringer lander i samme shard, validerer motoren serielt skrivekonflikter og forudsætninger internt i shard'en – en enkelt synkron gruppe-commit-logskrivning virker atomart, uden ekstra transaktionsstatusoptegnelser og uden tværgående node-koordinering.

- Cross-shard to-fase commit efter behov:

  Når en transaktion samtidigt ændrer flere shards, opgraderes den automatisk til to-fase commit med primærnøgle som den eneste atomære commit-punkt:

  Fase 1 (prepare): parallel skrivning af persistente intention locks (registrerer primærnøgle-position og udløbstidspunkt) og pending-optegnelser til alle deltagende shards med synkron persistens; finder nogen shard en konflikt, afbrydes med øjeblikkelig oprydning af intention locks.

  Fase 2 (primærnøgle atomar commit): skrivning af committed-status og commit-tidsstempel til den shard, hvor primærnøglen befinder sig, med synkron persistens. Når dette trin er vellykket, er hele den distribuerede transaktion erklæret atomart i kraft; selv hvis koordinatornoden crasher på dette tidspunkt, vil efterfølgende anmodninger, der møder tilbagevæende intention locks, automatisk query primærnøgle-status for at fremme commit eller oprydne udløbne locks.

  Fase 3 (sekundær-shard effektivisering): parallel konvertering af de andre deltagende shards intention locks til formelle dataversioner med efterfølgende oprydning af lock-optegnelser.

- Fulde isoleringsniveauer og pessimistiske row locks:

  Indbygget understøttelse af PostgreSQL-standardens `READ COMMITTED` (standard, hver statement læser den seneste committed-snapshot), `REPEATABLE READ` (transaktionsniveau snapshot-isolering) og distribueret `SERIALIZABLE` (validér læsesæt og predikat-æra ved commit for at forebygge write skew).

  Understøtter ligeledes `SELECT ... FOR UPDATE` og `FOR SHARE` pessimistiske row locks – høj-konkurrence hot-row opdateringer køer direkte med lock, undgår optimistic retry tomkørsel.

## Uendelige databases og uendelige tabeller

Indbygget PostgreSQL kræver ved opretning af hver database eller tabel nye kataloger i filsystemet, flere fysiske filer og kopiering af systemkataloger – dette optager flere MB disk og betydelig resident hukommelse og filhåndterer; opretning af ti tusinde eller flere bringer noderne på knæ.

I AnyDB er hver organisation, database og tabel blot et letvægts numerisk prefix i et fælles sorteret nøglesrum – alle rækker, indekser og systemkataloger gemmes i en fælles nøgle-værdi-kodning.

Opretning af database eller tabel skaber ikke fysiske filer, allokerer ikke uafhængige processer eller faste hukommelsespools: opretning af en tom organisation eller tom database tilføjer kun ca. 1 KB metadata på disk; opretning af en tom tabel tilføjer kun nogle hundrede byte tabelstruktur-metadata.

Runtime-metadata og datablokke loades efter behov og evakueres automatisk ved inaktivitet. Selvom clusteren indeholder millioner af databases og tabeller, der er oprettet af agenter og siden har været i langvarig dvale, er hukommelsesforbruget næsten nul uden anmodninger, øjeblikkelig responsiv ved anmodninger, og ved forretningsmæssig eksplosion skaleres samme underliggende sharding-mekanisme automatisk horisontalt.

## Langsigtede planer

Fremadrettet udvides samme platform med support for Valkey, MariaDB og Oracle protokoller.

Dette er ikke blot en simpel pakning af flere databases i én proces, men skyldes den underliggende decoupled design:

- Decoupling af protokol og storage/eksekvering:

  Object storage, distribuerede transaktioner nøgle-værdi, indekser, fuldtekstssøgning samt generiske SQL query-planer og eksekverere er alle decoupled fra specifikke database wire protokoller.

  Tilslutning af en ny database-protokol kræver kun implementering af den respektive netværksprotokol og syntaksdialekt-adaptation, med direkte genbrug af den verificerede storage- og eksekveringskerne.

- Enet multitenancy og nøglesrum-isolation:

  Netværkslytning, organisation-isolation, rettighedsvalidering og realtids-usage-måling er fra starten abstraheret efter motor-type; forskellige protokoller gemmer data under uafhængige nøglesrum-prefixer, indbyrdes uforstyrret.

  Når flere database-protokoller fremtidigt aktiveres, kræves kun vedligeholdelse af samme storage-cluster og driftssystem, uden separat deployment og backup for hver database.

## Næste skridt

- [Funktionsruntime og udvidelsesservices](./runtime.md): Lær om same-process serverless funktioner, scheduled tasks og website-baggrundsinfrastruktur.
- [PostgreSQL etablering og rettigheder](../pg/provision.md): Opret organisation, database, roller og aktiver indbyggede udvidelser.
- [Forbindelse og daglig brug](../pg/usage.md): Brug `psql`, sprogdrivere, vektorsøgning, scheduled tasks og fakturaforespørgsler.
- [Live cluster](../deploy/cluster.md): Deployment af tre-node high-availability eller compute-storage separation cluster.

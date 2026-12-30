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

  Over for uendelige mikrobaser, der oprettes når som helst og forbliver inaktive i lange perioder, holder hverken hardwaren eller regnskabet mål.

- Høj kompleksitet i drift og vedligeholdelse:

  I takt med at udviklingsomkostningerne fortsat falder, er det blevet almindeligt at »lave et websted med én sætning«.

  At opsætte miljøer og konfigurere nøgler til intelligente agenter er ved at blive en ny driftsomkostning.

  Databaser, objektlagring, domænenavne, certifikater, e-mail, tidsplanlagte opgaver og så videre.

  Mange tjenester fungerer hver for sig, hvilket medfører høje vedligeholdelsesomkostninger.

- Begrænset skalerbarhed:

  Løsninger som [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) er bygget på SQLite og objektlagring. Selvom de er lette at komme i gang med, har en enkelt database kun en kapacitetsgrænse på 10 GB, og skrivning begrænses desuden af en enkelt serialiseret punkt.

  Så snart trafikken og datamængden i en tilfældigt oprettet applikation eksploderer, rammer den hurtigt arkitekturens loft for kapacitet og gennemstrømning.

En ny tidsalder kræver en ny arkitektur.

AnyDB er skabt til dette formål og bygget helt fra bunden i Rust.

## Teknisk arkitektur

AnyDB = objektlagring + database + serverfri funktionskørsel + tidsplanlagte opgaver + e-mailserver + automatisk certifikatansøgning + domæneløsning + …

### Objektlagringslaget

Objektlagringslaget er hele systemets persistente grundlag. Det bruger en peer-to-peer-nodedesign, der kan etablere konsensus uden at være afhængig af eksterne tjenester. Data lagres med eraserkodning og gennemsigtig komprimering i lag, og systemet understøtter online udvidelse uden nedetid.

#### Kompatibilitet med S3-protokollen

- Standardgrænseflade klar til brug:

  Systemet er indbygget kompatibelt med S3-protokollen og understøtter signaturbaseret godkendelse, delt upload, versionsstyring, server-side-kryptering, adgangsregler, CORS-konfiguration samt automatisk udløb og rydning via livscyklusregler.

  Eksisterende S3-klienter og værktøjer i forskellige sprog kan tilsluttes direkte uden ændringer.

- Fælles optimering af store og små objekter:

  Små objekter pakkes og slås automatisk sammen før skrivning, så enorme mængder små filer ikke overbelaster indekset. Store objekter læses og skrives som strømme, så hele filen ikke holdes i hukommelsen.

  Metadata for lagerbeholdere og objekter genbruger det distribuerede nøgle-værdi-lag, mens de faktiske datablokke lagres direkte i objektlagringslaget.

#### Eraserkodet lagring

- Fleksibel konfiguration efter klusterets størrelse:

  Eraserkodning deler én datamængde op i `K` datablokke og beregner derefter `M` kontrolblokke. I alt lagres `K+M` fragmenter spredt på forskellige noder eller harddiske.

  Uanset om det er datablokke eller kontrolblokke, der beskadiges, kan den oprindelige data rekonstrueres fuldstændigt ud fra de resterende `K` fragmenter, så længe højst `M` fragmenter beskadiges samtidig.

  Eksempelvis består en `2+1`-konfiguration af 3 fragmenter: Hvis ét fragment beskadiges, kan de resterende 2 gendanne data. En `4+2`-konfiguration består af 6 fragmenter: Selv hvis 2 fragmenter beskadiges samtidig, kan data gendannes fuldstændigt.

  Standardindstillingen for en enkelt maskine er direkte skrivning (`1+0`), uden ekstra redundans.

  Jo flere noder klusteret har, desto flere datablokke kan kontrolblokkene fordeles over, og desto lavere bliver omkostningen pr. enhed effektiv lagerplads.

  Et lille 3-nodes-kluster kan konfigureres som `2+1` og kræver kun 1,5 gange lagerplads, hvilket sparer 50 % harddiskplads sammenlignet med tre replikaer. Med 6 eller flere diske kan man vælge `4+2`, som med den samme 1,5-dobbelte lagerplads kan tolerere fejl på to diske samtidig. Store klustre med 10 eller flere diske kan konfigureres som `8+2` eller `16+4` og kræver kun 1,25 gange lagerplads, hvilket sparer over 58 % harddiskplads sammenlignet med tre replikaer.

- Spring langsomme diske over og læs parallelt:

  Systemet overvåger løbende hver harddisks tilstand og springer automatisk langsomme eller defekte diske over.

  Ved læsning hentes data parallelt fra flere diske. Så snart `K` fragmenter er samlet, genopbygges de fuldstændige data med det samme, så én langsom disk ikke trækker hele responstiden ned.

- Baggrundsgendannelse og automatisk prioritering:

  Baggrunden gennemgår regelmæssigt systemet og reparerer beskadigede eller manglende datafragmenter.

  Når systemet registrerer høj aktivitet i læse- og skrivningstrafikken, sænker gendannelsesopgaven automatisk farten og træder til side, så den ikke optager forretningsbandbredden.

#### Gennemsigtig komprimering i lag

- Komprimering med opdeling i varme og kolde data:

  Laget integrerer `mzstd` (Zstandard) og LZ4, begge implementeret rent i Rust.

  Varme data komprimeres med høj hastighed for at bevare latenstiden, mens varme og kolde data bruger `mzstd` med høj komprimeringsgrad og understøtter delte ordbøger. For almindelige data som databaseposter, JSON, logfiler og tekst kan der typisk spares yderligere 50 % til 75 % plads.

- Spring automatisk over ukomprimerbart data:

  Systemet identificerer automatisk allerede komprimerede formater som JPEG, PNG, WebP, MP4 og GZIP samt krypterede data med høj entropi. Hvis komprimering ikke kan gennemføres, lagres dataene uændrede, så CPU'en ikke spildes. Hvis komprimeringsgevinsten er meget lille, gemmes originalen også automatisk.

- Yderligere omkostningsreduktion:

  Ved at kombinere eraserkodning med gennemsigtig komprimering kan harddiskforbruget for almindelig tekst og strukturerede data typisk reduceres til en fjerdedel til en ottendedel af niveauet for traditionelle ukomprimerede løsninger med tre replikaer.

#### Online udvidelse og elegant nedlukning

- Onlineopgradering af eksisterende lagerpuljer (f.eks. fra `2+1` til `8+2`):

  `K+M`-dataene i den eksisterende lagerpulje låses på disken, så udvidelsen ikke kræver, at gamle diske fjernes og data beregnes på ny.

  Når klusteret udvides fra en mindre skala, skal de nye maskiner blot konfigureres som en ny pulje med et mere pladsbesparende forhold (f.eks. `8+2`). Når systemet har verificeret, at alle nye noder er online, at antallet af diske stemmer, og at der ikke er adressekonflikter, tages puljen online atomært uden nedetid.

  Hver node overvåger løbende klusterets topologi i baggrunden. Når noder føjes til eller fjernes, eller adresser ændres, opdateres forbindelserne automatisk uden genstart af tjenesterne.

- Retning af nye data efter vægt:

  Hver pulje kan justere sin skrivevægt uafhængigt. Når en ny pulje tages i brug, øges vægten, så nye data automatisk sendes til den mere pladsbesparende pulje, mens gamle data forbliver i den oprindelige pulje og kan læses som normalt.

- Begrænset tømning og sikker nedlukning af gamle puljer:

  Når en gammel `2+1`-pulje skal nedlægges eller gamle maskiner skal udfases, sættes puljens vægt til 0, så den går ind i en tømningstilstand.

  Baggrunden flytter derefter langsomt gamle data til den nye pulje med begrænset hastighed. Processen understøtter genoptagelse efter afbrydelser og indholdskontrol. Efter at indekset er skiftet, slettes de gamle data. Hvis der samtidig forekommer skrivning, undgås konflikten automatisk, og den gamle pulje kan derefter nedlægges sikkert eller de gamle maskiner genanvendes.

#### Konsensusprotokol og konsistent routing

- QuePaxa-vittneskonsensus:

  Systemet bruger den selvudviklede [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) til at administrere klustermedlemmer, fragmenttilhørsforhold og skift mellem primær og sekundær, uden at være afhængig af et separat metadatkluster.

  I normale tilfælde kræves der kun én netværksrunde frem og tilbage for at bekræfte en indsendelse. Ved netværksudsving eller nodefejl skifter systemet automatisk og konvergerer for at undgå hjerneopdeling.

- MementoHash-konsistent routing:

  Med [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) kortlægges fragmenterne jævnt til de enkelte noder, uden behov for at vedligeholde en besværlig ring af virtuelle noder.

  Når noder føjes til eller fjernes, migreres kun den lille del af dataene, der påvirkes, så en udvidelse ikke udløser en omfattende dataflytning gennem hele netværket.

#### Lokale kataloger og direkte skrivning til Linux-fysiske diske

Til udvikling og lette implementeringer kan systemet læse og skrive direkte til lokale kataloger og er klar til brug med det samme.

Linux-produktionskluster kan direkte overtage rå harddiske og omgå filsystemet for at reducere ekstra omkostninger.

### Lag for relationsdatabaser

Over objektlagringslaget opbygges en distribueret relationsdatabase med indbygget kompatibilitet til PostgreSQL, som både er letvægts på enkeltmaskiner og kan skaleres horisontalt.

#### Kompatibilitet med PostgreSQL

- Kompatibilitet med native protokoller og økosystem:

  Den er direkte kompatibel med PostgresQLs linjeprotokol og kan via `psql` forbindles problemfrit med eksisterende drivere i forskellige sprog uden at skulle ændre forretningskoden.

  Den understøtter komplette transaktioner, forespørgselsoptimering, onlineændringer af tabeller og logisk replikering. Ud over at køre som en selvstændig primær database kan den også abonnere på eksisterende logiske replikeringsstrømme fra PostgreSQL til backup, aflæsning af læsebelastning eller problemfri migration.

- Indbyggede plugins, der er klar til brug:

  Vi har omskrevet følgende almindeligt anvendte PostgreSQL-plugins i Rust og indbygget dem direkte i motoren, så der ikke kræves installation af eksterne dynamiske biblioteker. De aktiveres blot med `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): Vektorlagring og søgning efter lighed, anvendes til agenters hukommelse og semantisk søgning.
  - [pg_cron](https://github.com/citusdata/pg_cron): Indbyggede tidsplanlagte opgaver i databasen, som udfører SQL regelmæssigt med standard-Cron-syntax.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Tekstmatchning med tilladelse for fejl og søgning efter lighed baseret på trigrammer.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Almindelige krypterings- og dekrypteringsfunktioner såsom hashning, kryptering og adgangskodehashning.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Genererer globale unikke identifikatorer (UUID) i flere standardformater.
  - [citext](https://www.postgresql.org/docs/current/citext.html): En strengtype, der ignorerer skift mellem store og små bogstaver og ofte anvendes til e-mailadresser og brugernavne.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Fjerner accenttegn fra tegn i flere sprog for at muliggøre ensartet søgning.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Beregner redigeringsafstand og lighed i udtale mellem strenge.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Lagrer letvægts-samlinger af nøgle-værdi-par i en enkelt kolonne.

  Derudover understøtter motoren indbygget fuldtekstsøgning på kinesisk og flere andre sprog samt et kompatibilitetslag for C-udvidelser, så eksterne PostgreSQL-plugins kan indlæses efter behov.

#### Nøgle-værdi-motor bygget på objektlagring

- Distribueret motor med objektlagring som grundlag (se [SlateDB](https://github.com/slatedb/slatedb)):

  Traditionelle databaser skriver tabeller og indekser direkte til en række lokale filer og begrænses derfor af en enkeltmaskines kapacitet og antal åbne filhåndtag.

  AnyDB bygger, med inspiration fra [SlateDB](https://github.com/slatedb/slatedb), en distribueret LSM-motor direkte oven på objektlagringslaget: Skrivninger lagres først i et forskrivningslog, og efter at dataene er skrevet til disk, dannes uforanderlige, ordnede datafiler samt en versionsfortegnelse, som alle gemmes i objektlagringslaget.

  Sammenlignet med traditionelle distribuerede databaser med tre replikaer (hvor data gemmes i tre kopier, som hver især genforenes), arver en direkte placering i objektlagringslaget naturligt fordelene ved erasure coding og gennemsigtig komprimering. Det reducerer diskforbruget med mere end halvdelen og eliminerer samtidig det ekstra forbrug af skrivning og beregningskraft, som gentagen genforening af flere replikaer medfører.

  Baggrundsoptimering af datafiler og sletning af ubrugte data skal kun udføres én gang. Det kan desuden afleveres til den separate proces `anydb-compactd`, som køres på billige maskiner og udfører arbejdet asynkront uden at beslaglægge CPU eller diskbåndbredde til onlineforespørgsler.

- Integration af objektlagring og databasemotoren eliminerer omkostningerne ved fjernkald:

  I de almindelige løsninger på markedet, hvor en database kombineres med cloud-objektlagring, skal hver skrivning af logposter eller indlæsning af kolde data via HTTPS kalde en ekstern S3-tjeneste. Dette omfatter DNS-opslag, krypteret håndtryk, signaturbaseret godkendelse og viderestilling gennem en gateway. En enkelt forespørgsel tager normalt 10 til 50 millisekunder, mens de længste svar ofte når 50 til 150 millisekunder eller mere. Hyppige skrivninger medfører desuden betydelige regninger for API-kald.

  AnyDB integrerer objektlagring og databasemotoren i ét samlet system og omgår dermed helt den eksterne S3-gateway:

  På enkeltmaskiner eller noder med kombineret beregning og lagring kalder databasemotoren objektlagringslaget direkte inden for samme proces. Der opstår ingen omkostninger til netværksserialisering, og der læses og skrives direkte via lokal NVMe, så en enkelt tur frem og tilbage tager 0,1 til 0,5 millisekunder.

  I klustere med flere noder kommunikerer noderne direkte via letvægts, binære, langvarige QUIC-forbindelser, selv ved læsning og skrivning mellem maskiner. På det interne netværk sendes data som standard krypteringsfrit med CRC32C-validering, mens tovejs TLS-kryptering og -godkendelse aktiveres efter behov over offentlige netværk. En tur frem og tilbage på et lokalt netværk tager normalt 0,5 til 2 millisekunder.

  Samlet set kan AnyDB, sammenlignet med arkitekturer med ekstern cloud-objektlagring, reducere latenstiden på de to centrale veje – synkroniseret lagring af transaktionslog og indlæsning af kolde data – med typisk 10 til 50 gange (fra flere dusin millisekunder til submillisekunder eller 1 til 2 millisekunder). Samtidig elimineres fuldstændigt gebyrerne for enkeltkald til ekstern objektlagring.

  I praktiske YCSB-test med 8 kerner var medianlatensen for end-to-end SQL-punktsøgning omkring 0,13 millisekunder, mens medianlatensen under blandet læse- og skrivebelastning var omkring 0,86 millisekunder. Den samlede respons ligger tæt på niveauet for en lokal database.

#### To-niveaus hybridcachelag og indlæsning af kolde data efter behov

- To-niveaus hybridcachelag med hukommelse og lokal disk (se [foyer](https://github.com/foyer-rs/foyer)):

  For at kombinere objektlagringslags lave omkostninger og næsten ubegrænsede kapacitet med den lave latenstid, der kendetegner lokale databaser, har motoren med inspiration fra [foyer](https://github.com/foyer-rs/foyer) implementeret et to-niveaus hybridcachelag uden lås pr. kerne.

  Det første niveau er et `S3-FIFO`-cachelag i hukommelsen, mens det andet niveau er et cachelag på en lokal NVMe-disk. Et frekvensfilter sørger desuden for kun at lagre datablokke, der tilgås gentagne gange, på disken, så sjældne scanninger af store tabeller ikke fylder det varme cachelag op.

  Samtidige forespørgsler om at indlæse den samme datablok slås automatisk sammen og dedupliceres, så tabuering af cachelaget som følge af udløb af populære data undgås.

- Finmasket indlæsning af kolde data efter behov:

  Når en kold forespørgsel ikke rammer cachelaget, behøver hele datafilen ikke downloades.

  Punktsøgninger hentes præcist som standardblokke på 16 KB (justerbare fra 4 KB til 64 KB). Når den sidste del af en kold fil læses første gang, hentes indeks og filtre samlet i blokke på 64 KB.

  Områdescanning slår automatisk tilstødende blokke sammen til kontinuerlige læsninger på op til 1 MB, så der opnås en balance mellem latensen ved koldstart og den sekventielle gennemstrømning.

#### Garanti for tilstandsfri beregning og persistens

- Beregningslaget er tilstandsfrit og kan skaleres op og ned når som helst uden belastning ved nedbrud:

  SQL-gatewayen, der håndterer forbindelser og query-udførelse, er fuldstændig tilstandsfri og gemmer ingen persistente data lokalt, så der kan til enhver tid tilføjes eller fjernes noder alt efter trafikken.

  Noderne til key-value-beregning, som håndterer læsning og skrivning til shards, er ligeledes ikke afhængige af lokale diske til at gemme autoritative data: hukommelsesbufferen til skriveoperationer og de to cache-niveauer er blot accelerationslag, der når som helst kan kasseres. Noderne betjener shards udelukkende gennem eksklusive rettigheder med lejeperiode.

  Hvis en beregningsnode utilsigtet mister strømmen, bliver afsluttet eller tages offline, kræves der hverken manuel genopretning eller kopiering af den lokale disk.

  Når den gamle nodes lejeperiode udløber (standard 15 sekunder, men kan konfigureres efter behov), eller den frivilligt afslutter driften og overlader ansvaret, overtager andre noder i klyngen automatisk sharden: Først øges epoch-tallet atomært på objektlagringslaget for at etablere en spærre, som direkte afviser eventuelle forsinkede skrivninger, der stadig findes på den gamle node, og dermed forhindrer hjernesplittelse. Derefter læses den seneste fortegnelse fra objektlagringslaget, og logposter, der endnu ikke er skrevet til disk, afspilles igen, så tjenesten hurtigt kan genoptages.

- Garanti for persistens (nul tab af committede transaktioner):

  Alle transaktionscommit i relationsdatabasen – uanset om de omfatter én shard eller flere – tvinges gennem en synkron gruppecommit-sti: Forhåndsskrivningsloggene fra flere samtidige transaktioner samles i batcher, og først efter at de er blevet skrevet persistent til objektlagringslaget og bekræftet, returneres en succesfuld commit til klienten.

  I en klynge med flere noder lagres loggene redundant på flere maskiner på det underliggende niveau. Så længe klienten modtager en succesfuld `COMMIT`, går de committede data aldrig tabt, selv hvis beregningsnoden mister strømmen i næste millisekund (nul datatab). Ikke-committede transaktioner rulles automatisk tilbage efter genopretning fra et fejl.

  Den underliggende key-value-motor understøtter desuden en valgfri asynkron batchtilstand til disk, som kan vælges efter behov i cachelagsscenarier, hvor et meget kort tidsvindue med datatab er acceptabelt, og hvor den maksimale gennemstrømning prioriteres. Standard-SQL-transaktioner garanterer derimod som udgangspunkt streng synkron lagring til disk.

#### Implementering af distribuerede transaktioner

- Centraliseringsfri tidsstempelforsyning og multiversjonssøjler:

  AnyDB er ikke afhængig af en separat central tidsstempelsserver, hvilket undgår flaskehalse ved det centrale punkt og den ekstra frem-og-tilbage-kommunikation, der ellers kræves for at hente tidsstempler mellem noder.

  Hver node bruger en kombineret logisk klokke (HLC) til at generere globalt monotont stigende versions-tidsstempler. Alle data gemmes i flere versioner ved at kombinere nøglen med tidsstemplet, og læseforespørgsler læser direkte den relevante snapshotversion, så læsning og skrivning ikke blokerer hinanden.

- Lokal skrivebuffer og lette savepoints:

  Ændringer under en transaktions udførelse bufferes først i det lokale overlay-lag og forurener ikke det underliggende lager før commit.

  Indlejrede `SAVEPOINT`-punkter og lokal tilbagerulning annullerer kun de nøgler, som den pågældende deltransaktion selv har ændret. Omkostningerne er proportionale med deltransaktionens ændringer, hvilket gør metoden velegnet til kompleks forretningslogik og fejlhåndtering.

- Hurtigsti uden koordinering for enkeltshard-transaktioner:

  Langt de fleste transaktioner, der kun omfatter én database eller én shard, behøver ikke at starte den komplekse totrinscommit.

  Hvis alle ændringer ved commit hører til den samme shard, validerer motoren skriftkonflikter og forudsætninger sekventielt inden for sharden. En enkelt synkron gruppecommit skriver loggen, og ændringerne træder atomært i kraft uden ekstra registrering af transaktionstilstand eller omkostninger til koordinering mellem noder.

- To-trinscommit efter behov ved tværs-hard-transaktioner:

  Når en transaktion ændrer flere shards samtidig, opgraderes den automatisk til en to-trinscommit, hvor primærnøglen fungerer som det eneste atomære commit-punkt:

  Første trin (forberedelse): Der skrives parallelt persistente hensigtshængsler (som registrerer primærnøglens placering og udløbstid) samt afventende poster til alle involverede shards, og de synkroniseres til disk. Hvis nogen shard opdager en konflikt, afbrydes operationen straks, og hensigtshængslerne ryddes.

  Andet trin (atomær commit ved primærnøglen): Der skrives commit-status og commit-tidsstempel til den shard, hvor primærnøglen befinder sig, og det synkroniseres til disk. Så snart dette trin lykkes, anses hele den distribuerede transaktion for at være trådt atomært i kraft. Selv hvis koordineringsnoden bryder sammen på dette tidspunkt, vil efterfølgende forespørgsler, der støder på resterende hensigtshængsler, automatisk kontrollere primærnøglens status og enten gennemføre commit eller rydde udløbne hængsler.

  Tredje trin (aktivering i sekundære shards): Hensigtshængslerne i de øvrige involverede shards omdannes parallelt til officielle dataversioner, og hængselposterne ryddes.

- Fuld isoleringsgrad og pessimistiske rækkemulåse:

  Understøtter oprindeligt PostgreSQL-standarderne `READ COMMITTED` (standard, hvor hvert statement læser det seneste committede snapshot), `REPEATABLE READ` (transaktionsniveau snapshotisolering) samt distribueret `SERIALIZABLE` (som ved commit validerer læsesættet og predikatets epoch for at forhindre skæve skrivninger).

  Understøtter desuden pessimistiske rækkemulåse med `SELECT ... FOR UPDATE` og `FOR SHARE`. Opdateringer af populære rækker med høj konkurrence køer automatisk for at erhverve låse, så undødvige gentagelsesforsøg i optimistiske genforsøgsloop undgås.

#### Ubegrænsede databaser og tabeller

I standard-PostgreSQL kræver oprettelsen af hver database og tabel oprettelse af et nyt katalog og flere fysiske filer i filsystemet samt kopiering af systemkataloger. Det optager flere MB diskplads samt en betydelig mængde permanent hukommelse og filhåndtag, og oprettelse af titusindvis af dem kan overbelaste noden.

I AnyDB fungerer hver organisation, database og tabel blot som et letvægtsnummerpræfiks i et samlet, ordnet nøgle-rum. Alle rakedata, indekser og systemkataloger gemmes med en enhedlig key-value-kodning.

Oprettelse af databaser og tabeller skaber ingen fysiske filer og allokerer ikke separate processer eller faste hukommelsespuljer. En ny tom organisation eller database tilføjer kun omkring 1 KB metadata til disken, mens en ny tom tabel kun tilføjer nogle få hundrede bytes tabelstruktur-metadata.

Metadata og datablokke indlæses efter behov under kørsel og kasseres automatisk, når de ikke længere bruges. Selv hvis millioner af databaser og tabeller, som agenter har oprettet og derefter ladet ligge inaktive i lang tid, befinder sig i klyngen, er hukommelsesforbruget næsten nul, når der ikke er forespørgsler. Ved forespørgsler reageres der øjeblikkeligt, og ved pludselig vækst i forretningsvolumen skaleres det samme underliggende shard-system automatisk horisontalt.

#### Langsigtede planer

Fremover udvides den samme grundplatform til at understøtte Valkey, MariaDB og Oracle-protokoller.

Det handler ikke blot om at stable flere databaser i samme proces, men bygger på en grundlæggende frikobling:

- Frikobling mellem protokoller og lagerudførelse:

  Objektlagring, distribuerede transaktioner med key-value-lagring, indekser, fuldtext-søgning samt generelle SQL-queryplaner og -udførelsesmotorer er alle frikoblet fra specifikke databaseprotokoller.

  For at tilslutte en ny databaseprotokol skal man blot implementere den tilhørende netværksprotokol og syntaksanpassning og derefter genbruge den gennemprøvede kerne til lagering og udførelse.

- Enhedlig multi-tenant-isolering og nøgle-rumisolering:

  Netværkslytning, organisationsisolering, rettelseskontrol og realtidsmåling af forbrug er fra begyndelsen blevet abstraheret efter motortype. Forskellige protokoller gemmer data med separate nøgle-rumspræfikser, så de ikke forstyrrer hinanden.

  Når flere databaseprotokoller senere aktiveres, skal der stadig kun vedligeholdes ét samlet lagerklynge- og driftssystem, uden at hver database kræver sin egen implementering og sikkerhedskopiering.

### Serverfri funktionskørselslag

CloudFlares open source-motor [workerd](https://github.com/cloudflare/workerd) integreres som et serverfrit kørselsmiljø for funktioner, så agenter og udviklere kan implementere forretningslogikken direkte ved siden af dataene.

- Direkte forbindelse til database, objektlagring og e-mail i samme proces:

  Funktionerne køres inden for AnyDBs samme servicesystem og kan via indbyggede bindinger få direkte adgang til organisationens database (læse- eller skriveadgang), objektlagringsbokse og muligheder for at sende e-mails.

  Forretningskoden behøver ikke længere sammensætte eksterne forbindelsesstrenge og en lang række tredjeparts-API-nøgler, og den slipper desuden for den ekstra forsinkelse, der opstår ved kommunikation gennem gateways over det eksterne netværk.

  Der tilbydes samtidig krypteringsnøglestyring, standard-`fetch`-forespørgsler og kontrol med politikker for udgående netværk.

- Atomær publicering og transaktionsbaserede eventudløsere:

  Kodepakker publiceres og skiftes atomært via en versionsfortegnelse, og relaterede konfigurationer for tidsplanlagte opgaver synkroniseres automatisk under implementeringen.

  Der indbygges en eventudløsningsmekanisme baseret på databasens transaktionspostkasse: Samtidig med at forretningsdata skrives til databasen, registreres et udløsende event i den samme transaktion. Det sikrer streng konsistens mellem datacommit og funktionsudløsning, og fejl ved levering forsøges automatisk igen med eksponentiel backoff.

- Multi-tenant-isolering og ressourcebegrænsning:

  Kører i en isoleret V8-sandbox, begrænser antallet af samtidige instanser pr. kerne samt hukommelsen pr. instans (standard 64 MB) og tidsgrænsen for hver enkelt kørsel (standard 30 sekunder), så unormale scripts ikke kører noden kold.

### Lag for tidsplanlagte opgaver

Et centralt planlægningslag bygget oven på en distribueret nøgle-værdi-basis. Én motor håndterer både periodiske databaseopgaver og tidsplanlagt opvågning af serverløse funktioner, så der ikke længere er behov for et separat eksternt planlægningssystem.

- Kompatibel med `pg_cron` og serviceoverskridende planlægning:

  Databaseunderstøtter indbygget kompatibilitet med `pg_cron` 1.6. Periodiske og engangsopgaver kan administreres med standard-SQL, og kørselshistorikken kan forespørges.

  Samme planlægningsmotor kan desuden udløse serverløse funktioner eller eventstrømme efter planen, hvilket egner sig til regelmæssig datarensning, tidsplanlagt sammenstilling af rapporter og periodisk opvågning af agenter.

- Distribueret beskyttelse mod dobbeltkørsel og selvhealing ved fejl:

  Planlægningsstatus gemmes persistent i distribuerede nøgle-værdi-partitioner. Sammen med partitioners tidsstemplede barrierer og opgavelejemål (standard 30 sekunder) overtages opgaver af en node.

  Hver opgave, hvis lejemål udløber, overtages kun én gang af den legitime primærnode på samme tidspunkt. Hvis den kørende node bryder sammen undervejs, overtager en anden node automatisk opgaven, når lejemålet udløber – hverken opgaver springes over, eller de udføres flere gange.

- Opvågning baseret på hændelser og kontrol med samtidighed:

  Planlægningsløkken sover og vækker præcist efter den tidligst udløbende opgave. Nye opgaver eller skift mellem partitioner medieres øjeblikkeligt, så CPU'en ikke belastes af hyppige tomme pollinger. Samtidig begrænses det maksimale antal samtidige opgaver pr. maskine, så koncentrerede udløsninger ikke overbelaster efterfølgende systemer.

### E-mail, certifikater og domænenavnsoversættelse

Rettet mod scenarier, hvor et komplet websted kan sættes op med én enkelt kommando, aktiveres disse funktioner efter behov og supplerer de almindelige netværks- og kommunikationsinfrastrukturer for webstedets backend. De deler samme lager og system til fleretantsadgangskontrol:

- E-mailtjeneste: Aktiver indgående modtagelse og udgående afsendelse efter behov. Tjenesten kan også integreres med serverløse funktioner til behandling af e-mails.
- Automatisk ansøgning om certifikater: TLS-certifikater til domæner valideres, gemmes og distribueres centralt, hvilket forenkler drift af HTTPS med flere domæner.
- Autoritativ domænenavnsoversættelse: En indbygget autoritativ DNS-tjeneste til UDP/TCP gør det muligt at hoste websteder komplet med database og objektlager.

### Lag til fleretantsstyring

En enhedlig fleretantsmekanisme løber gennem alle protokoller og gør det muligt for et stort antal organisationer sikkert at dele samme kluster.

- Lysvægtsisolering:

  Datalag og rettigheder isoleres efter organisation og database. Inaktive organisationer optager næsten ingen faste tråde eller hukommelse.

- Tidsgrænser og kvoter:

  Understøtter fire niveauer af tidsgrænser – organisation, database, rolle og session – og håndterer ensartet ressourcekvotebegrænsninger for PostgreSQL og S3.

- Realtidsmåling:

  Forbruger af beregning, læsning, skrivning og lager opdateres løbende pr. organisation, så det nemt kan kobles direkte til fakturering og omkostningsfordeling.

### Hvordan lagene integreres

Laginddelingen betyder ikke, at flere mikrotjenester skal videresende data frem og tilbage. AnyDB integrerer alle funktioner i én samlet enhed gennem to mekanismer.

- Direkte forbindelse inden for samme proces og gennemsigtigt skift mellem noder:

  Ved installation på én maskine kaldes lagene direkte inden for samme proces, så der ikke opstår overhead ved netværksserialisering.

  Når systemet opdeles på flere maskiner, skifter samme grænseflade automatisk til QUIC-netværkskald mellem noder. Inden for det interne netværk er kryptering standarddeaktiveret, og CRC32C-validering reducerer overhead; over det offentlige netværk aktiveres tovejs TLS-kryptering og -autentificering, mens logikken på højere niveau forbliver uændret.

- Valgfri tilpasning og orkestrering af roller via en katalogstruktur:

  Serveren understøtter kompileringstidsbaseret tilpasning af moduler. Under kørsel skal den ønskede rolle blot angives ved at placere den tilsvarende `.nt`-fil i konfigurationskataloget.

  Samme image kan bruges til at starte en all-in-one-nod eller opdeles i rene lagernoder, konsensusvidneknoder, baggrundssammenføjningsknoder eller tilstandsfrige protokollgatewaye.

## Arkitekturfordele

### Mikrodatabase med høj densitet og minimalt ledigt forbrug

- Meget lavt grundforbrug pr. kerne:

  Underlaget bygger på den egenudviklede enkelttrådede runtime pr. kerne [hio](https://atomgit.com/anydb/hio). Den faste hukommelsesforbrug pr. kerne er under 64 KB, og planlægningen inden for kernen er låsefri.

  I en sammenligning med 103 benchmarks på 11 fysiske maskiner på tværs af platforme var den i gennemsnit 1,4 gange hurtigere end førende asynkrone Rust-runtimes.

- Et stort antal inaktive forbindelser optager næsten ingen hukommelse:

  På Linux viste målinger, at 20.000 inaktive TCP-forbindelser kun optog 311,2 KiB heap-hukommelse, svarende til 15 bytes pr. forbindelse (se [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Længe inaktive sessioner tørrer automatisk ud og går i dvale, hvorefter den ledige fysiske hukommelse returneres til operativsystemet.

- Inaktive mikrobaser optager ingen faste processer:

  Organisationer og databaser isoleres letvægts inden for det samme nøgle-rum. Der allokeres hverken separate processer eller faste hukommelsespuljer til inaktive databaser, så én maskine kan håndtere et stort antal sovende databaser.

### Markant lavere lageromkostninger

- Erasure coding kombineret med gennemsigtig komprimering:

  Erasure coding sparer først 50 % til over 58 % diskplads sammenlignet med traditionelle tre-replikka-løsninger. Med yderligere lagdelt gennemsigtig komprimering via `mzstd` og LZ4 reduceres den faktiske diskplads for strukturerede data og tekst til mellem en fjerde og en ottendedel af det traditionelle ukomprimerede tre-replikka-forbrug.

- Ingen regninger fra eksternt objektlager:

  Data lagres direkte på egne diske, så der slipper for gebyrer for anmodninger og udgående trafik fra eksterne cloud-objektlagre.

### Gennembryder grænsen for én database og muliggør jævn horisontal skalering

- Meget let at starte og ingen databaseflytning ved kraftig vækst:

  I modsætning til løsninger, hvor én database er begrænset til 10 GB og udgør et enkelt fejlpunkt, bygger AnyDB naturligt på distribueret partitioneret lager.

  Mikrobaser, der oprettes hurtigt, udvides automatisk på tværs af partitioner og noder, når trafikken eksploderer, uden behov for nedetid, opdeling eller migration mellem forskellige motorer.

- Afkobling mellem baggrundssammenføjning og onlineforespørgsler:

  Diskintensive sammenføjninger og genvinding kan afvikles på separate, omkostningseffektive maskiner, så latensen for forespørgsler forbliver stabil under høj samtidighed.

### Én basis dækker hele stakken og reducerer driftsomkostningerne

- Slut med at sammensætte flere eksterne tjenester:

  Ét image håndterer samlet database (inklusive vektor- og fuldtekstsøgning), S3-objektlager samt domænenavnsoversættelse, automatisk certifikatansøgning, e-mail, tidsplanlagte opgaver og runtime for serverløse funktioner, som aktiveres efter behov.

  Der er ikke længere behov for gentagne konfigurationer af nøgler mellem et dusin eksterne cloudtjenester. For hver organisation kan rettigheder, kvoter og ressourcefritagelse håndteres centralt med ét klik.

- Indbygget beskyttelse og måling efter forbrug:

  Fire niveauer af tidsgrænser, ressourcekvotebegrænsninger og realtidsmåling af forbrug dækker alle protokoller. Det både standser opgaver, der løber løbsk, og gør det nemt at fakturere direkte efter det faktiske forbrug.

## Vejledning til udvikling på én maskine

Det officielle image findes på [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`) og leveres i både Linux AMD64- og ARM64-udgaver. Det er bygget på den privilegiefri `distroless`.

Image'et indeholder serveren `anydbd`, klienten `anydb` og en standardkonfiguration til én node. Ved start aktiveres objektlager, PostgreSQL, S3-gateway samt grænseflader til administration og overvågning.

### Start med én kommando

Hent image'et, og start en enkelt-nod-instans med et persistent volume. Udskift adgangskoden med din egen:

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

De standardmæssigt eksponerede lokale porte er som følger:

- `127.0.0.1:5432`: Indgang til PostgreSQL-protokollen. Standardbrugernavnet og databasenavnet er begge `anydb`.
- `127.0.0.1:9000`: Indgang til S3-objektlageret. SigV4-signaturvalidering er standardaktiveret.
- `127.0.0.1:9187`: Indgang til driftsadministration. Tilbyder `/livez` til livstjek, `/healthz` til beredskabstjek og `/metrics` til overvågningsmålinger.

Hvis dataene skal knyttes direkte til et katalog på værtsmaskinen, anbefales det at angive den samme `--user` som den aktuelle bruger, så privilegiefri containere (standard-UID `65532`) ikke får utilstrækkelig skriveadgang:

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

### Kontrollér nodens helbredstilstand

Bekræft, at noden er klar, og se måledataene:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Du kan også køre den indbyggede diagnosticeringskommando i containerimage direkte for at kontrollere PostgreSQL-protokolstakken:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Opret forbindelse til databasen og verificér datapersistering

Image'et leveres med klienten `anydb`, så du kan oprette tabeller og udføre forespørgsler direkte, selv hvis `psql` ikke er installeret på værtsmaskinen:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Hvis `psql` eller en PostgreSQL-driver til et hvilket som helst sprog er installeret lokalt, oprettes forbindelsen direkte på standardvis:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Genstart containeren og bekræft, at dataene er blevet persisteret i det underliggende objektlagringssegment:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Oplev styring af flere organisationer og S3-gatewayen

Opret en organisation med den indbyggede klient og se listen over organisationer:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Kontrollér S3-gatewayens port på samme node. Anonym adgang til roden returnerer `403 AccessDenied` i overensstemmelse med S3-standarden, hvilket viser, at godkendelseskæden virker:

```sh
curl -i http://127.0.0.1:9000/
```

Når der er udstedt adgangsnøgler til organisationen, kan ethvert S3-kompatibelt SDK eller kommandolinjeværktøj pege sin endpoint mod `http://127.0.0.1:9000` og læse og skrive objekter i den samme instans.

### Orkestrér et lokalt udviklingsmiljø med Compose

Til længerevarende lokal udvikling anbefales det at bruge `compose.yaml` til at administrere adgangskoder, datavolumener og helbredskontroller:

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

Start containeren og vent, indtil helbredskontrollen består:

```sh
docker compose up -d --wait
docker compose ps
```

Hvis du ønsker en én-klik-orkestrering med en adgangskodefri webbaseret konsol (pgAdmin 4, DbGate osv.) eller et ægte PostgreSQL-sammenligningsmiljø, kan du direkte bruge det separate [containerudplaceringsarkiv](https://github.com/anydb-run/docker) (kinesisk mirror: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Vejledning til clusterudplacering

Overgangen fra en enkelt node til et cluster kræver hverken udskiftning af containerimage eller indførelse af eksterne koordineringskomponenter.

Du skal blot forberede en [NestedText](https://nestedtext.org/)-konfigurationsmappe til hver vært og montere den til `/etc/anydb`. Derefter kan du starte et højtilgængeligt tre-nodes-cluster eller yderligere opdele det i en arkitektur med adskilt beregning og lager.

### Planlægning af porte og netværk

Ud over de eksterne porte (`5432`, `9000` og `9187`) bruger QUIC-kommunikationen mellem noder tre sammenhængende UDP-porte fra `peer_listen` og opad (standardmæssigt `9200` til `9202`).

Før udplaceringen skal du åbne denne gruppe af UDP-porte i clustrets interne firewall.

### Scenarie 1: Symmetrisk højtilgængeligt tre-nodes-cluster

Antag, at de tre interne værter er `10.0.0.1` (node 1), `10.0.0.2` (node 2) og `10.0.0.3` (node 3). Sammen danner de en tre-replika-vittneskonsensus og en `2+1`-erasure-coded objektpool, som tåler nedbrud på én node uden datatab eller serviceafbrydelser.

Opret konfigurationsmappen `./conf` på node 1 og skriv følgende fire filer:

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

Brug den samme mappe på node 2 og node 3, men ændr `node_id` og `peer_listen` i `node.nt` til henholdsvis `2` / `10.0.0.2:9200` og `3` / `10.0.0.3:9200`.

Monter lokale konfigurations- og datamapper på hver af de tre værter og start containeren med værtens netværksmodus:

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

Når alle tre noder er startet, skal du verificere deres status som klar samt medlemmerne af vittneskonsensusen:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Data, der nu skrives til port `5432` eller `9000` på en hvilken som helst node, bliver automatisk persisteret på tværs af noder gennem shard-routing og objektlaget. Forretningsapplikationen kan slutte en almindelig layer-4-lastbalancer til frontenden for at tilbyde ét samlet adgangspunkt.

### Scenarie 2: Opdeling efter roller i et cluster med adskilt lager og beregning

Når forretningsgennemstrømningen fortsætter med at vokse, kan stateful-lagring og stateless-beregningsadgangspunkter udplaceres separat, så hvert lag kan skaleres uafhængigt.

- Uafhængig stateless-protokolgateway (f.eks. node 4 `10.0.0.4`):

  Deaktiver lokalt lager og konsensus i `node.nt` og behold kun listen over ruter til backend-clusteret. Placer desuden kun `pg.nt` eller `s3.nt` i konfigurationsmappen.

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

- Uafhængig node til asynkron kompaktivering:

  Konfigurer `compact.nt` på en økonomisk maskine og kør `anydbd --roles compact` eller den separate baggrundsproces `anydb-compactd`.

  Flyt LSM-merging og garbage collection væk fra noderne, der håndterer onlineforespørgsler.

- Tovejs-TLS-sikring mellem datacentre:

  Når noder kommunikerer over det offentlige netværk, skal `tls`-sektionen i `node.nt` konfigureres med komplette `peer_ca_cert`, `peer_cert` og `peer_key` for at aktivere tovejsgodkendelse og kryptering mellem noder via QUIC.

- Direkte skrivning til rå NVMe på Linux:

  Produktionslagernoder kan angive stier til rå blokenheder i `nvme_li`-sektionen i `obj.nt`.

  Ved den første initialisering af en tom rådisk skal enhedens identitet bekræftes eksplicit med `--roles obj --init-raw-cluster <32-bit hexadecimal clusteridentifikator> --init-raw-device <hovedenhedsnummer:underenhedsnummer:antal bytes>` for at forhindre utilsigtet skrivning til systemdisken.

### Hurtig reference over konfigurationsindstillinger

Forklaring af almindeligt anvendte felter i `node.nt`:

- `node_id`: Nodens unikke identifikator i clusteret.
- `worker_core_cnt`: Antallet af arbejdscores. Systemet binder hver arbejdscore til en separat eventloop og reserverer yderligere cores til infrastrukturopgaver såsom baggrundsrydning og ændringsstrømme.
- `pin_cpu_li`: En valgfri liste over CPU-cores, som noderne bindes til (f.eks. `1,2,3,4`). Den bruges i produktionsmiljøer til at isolere cores fra hinanden.
- `keyspace_prefix`: Det logiske præfiks, som alle motorer deler for keyspaces.
- `data_dir`: Stien til lokalt lagring af objektssegmenter og metadata for mapper.
- `admin_listen`: Adressen, hvor helbredskontroller, overvågningsmåledata og administrationsgrænseflader lytter.
- `peer_listen`: Adressen, hvor den interne QUIC-kanal mellem noder lytter.
- `consensus`: Clusteridentifikator `cluster_id`, konsensusmedlemmer `consensus_peer_li`, seed-adresser `seed_li`, vittnesliste `witness_li` og det oprindelige antal shards `shard_count`.
- `tls`: Sikkerhedskonfiguration for kommunikation med klienter og mellem noder, herunder `mode` (`disabled`, `allow` eller `require`), `cert`, `key` samt `peer_ca_cert`, `peer_cert` og `peer_key` til tovejsgodkendelse mellem noder.
- Valgfrie rollefiler: `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` og `mail.nt` kan føjes til eller fjernes efter behov i den samme mappe.

## Byg fra kildekode

Hvis du ønsker at skære den binære fil ned efter rolle eller deltage i udviklingen af kernen, kan du initialisere og kompilere i rodmappen for hovedarkivet:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Eksempel på separat bygning baseret på rollekombinationer:

```sh
# Byg kun lagergrundlaget (objekter, key-value, konsensus og kompaktivering)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Byg kun PostgreSQL og S3-gatewayen
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Validering af arbejdsområdet i ét depot, testkørsel pr. modul og instruktioner til offline-bygning – se [Bygning og test i ét depot](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Relaterede depoter og yderligere læsning

- [Officielle Docker Hub-images](https://hub.docker.com/r/anydb/anydb): Forbyggede images til både Linux AMD64 og ARM64.
- [Containerorkestrering og udviklingsmiljø med ét klik](https://github.com/anydb-run/docker): Orkestrering af udvikling på én maskine og med to databaser, et referencemiljø med ren PostgreSQL samt en webkonsol.
- [Kompatibilitetstestsæt](https://atomgit.com/anydb/compat): Ende-til-ende-kompatibilitetsvalidering med virkelige drivere og open source-applikationer.
- [Arbejdsområde for ydeevneevaluering](https://atomgit.com/anydb/bench): Benchmarktest med YCSB, TPC-H og blandede belastninger på objektlagring.

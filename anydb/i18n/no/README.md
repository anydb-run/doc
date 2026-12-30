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

  Når man står overfor ubegrenset antall mikrobaser som opprettes når som helst og ligger inaktivt over lang tid, går verken maskinvare eller regning opp.

- Høy kompleksitet i drift og vedlikehold:

  I takt med at utviklingskostnadene stadig synker, blir det vanlig å «lage et nettsted med én setning».

  Å sette opp miljøer og konfigurere nøkler for intelligente agenter er i ferd med å bli en ny driftskostnad.

  Database, objektlagring, domener, sertifikater, e-post og planlagte oppgaver, og så videre.

  Fleantjenester som opererer hver for seg, med høye vedlikeholdskostnader.

- Begrenset skalerbarhet:

  Løsninger i stil med [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) er bygget på SQLite og objektlagring; selv om de er lette å starte med, er kapasitetsgrensen for en enkelt database bare 10 GB, og skriving er dessuten begrenset til enkeltpunktsseriell prosessering.

  Så snart en app som ble opprettet i farten opplever kraftig trafikkøkning og dataeksplodisering, treffer den raskt taket for kapasitet og gjennomstrømning i arkitekturen.

En ny æra krever en ny arkitektur.

AnyDB er skapt for dette og er bygget fra grunnen av i Rust.

## Teknisk arkitektur

AnyDB = objektlagring + database + serverløs funksjonskjøretid + planlagte oppgaver + e-postserver + automatisk sertifikatinnhenting + domenenavnoppløsning + …

### Objektlagringslaget

Objektlagringslaget er hele systemets persistensgrunnlag. Det bruker en design med likeverdige noder som kan oppnå konsensus uten avhengighet av eksterne tjenester, lagrer data med eraserkoding og hierarkisk transparent komprimering, og støtter online utvidelse uten nedetid.

#### Kompatibilitet med S3-protokollen

- Standardgrensesnittet er klart til bruk umiddelbart:

  Ytre grensesnitt er innebygd kompatibelt med S3-protokollen og støtter signaturbasert autentisering, delt opplasting, versjonskontroll, kryptering på serversiden, tilgangspolicyer, kryssdomene-konfigurasjon og automatisk utløping basert på levetid.

  Eksisterende S3-klienter og verktøy for ulike språk kan kobles direkte til uten endringer.

- Samlet optimering for store og små objekter:

  Små objekter pakkes og slås automatisk sammen før skriving, slik at et enormt antall små filer ikke overbelaster indeksen. Store objekter leses og skrives som strømmer, slik at hele filen ikke lagres i minnet.

  Metadata for lagringsbokser og objekter gjenbrukes fra det distribuerte nøkkel-verdi-laget, mens selve datablokkene lagres direkte i objektlagringslaget.

#### Eraserkodet lagring

- Fleksibel konfigurasjon etter klynpestørrelse:

  Eraserkoding deler en datamengde opp i `K` datablokker og beregner deretter `M` kontrollblokker; til sammen `K+M` fragmenter som lagres spredt på ulike noder eller disker.

  Uansett om det er datablokker eller kontrollblokker som blir ødelagt, kan den opprinnelige datamengden gjenopprettes fullstendig ut fra de gjenværende `K` fragmentene, så lenge ikke flere enn `M` fragmenter er ødelagt samtidig.

  For eksempel gir `2+1` totalt 3 fragmenter – hvis ett blir ødelagt, kan de to gjenværende gjenopprette dataene. `4+2` gir totalt 6 fragmenter, og selv om to blir ødelagt samtidig kan alt gjenopprettes fullstendig.

  Enkelt node benytter standard direkte skriving (`1+0`) uten ekstra redundans.

  Flere noder i klyngen betyr at kontrollblokkene kan fordeles på flere datablokker, noe som gir lavere kostnad per enhet effektiv lagring.

  En liten klynge på 3 noder kan bruke `2+1`, som krever bare 1,5 ganger lagringsplass og sparer 50 % harddiskkapasitet sammenlignet med tre replikaer. Med 6 eller flere disker kan man bruke `4+2`, som ved samme 1,5-gangs plassbruk tolererer to diskfeil samtidig. Store klynger med 10 eller flere disker kan bruke `8+2` eller `16+4`, som krever bare 1,25 ganger lagringsplass og sparer over 58 % harddiskkapasitet sammenlignet med tre replikaer.

- Hopp over langsomme disker og parallell lesing:

  Systemet følger kontinuerlig med på helsen til hver disk og hopper automatisk over langsomme eller feilbehæftede disker.

  Ved lesing hentes data parallelt fra flere disker. Så snart `K` fragmenter er samlet, settes den fullstendige datamengden sammen igjen, slik at en enkelt langsom disk ikke bremser den samlede responsen.

- Automatisk selvreparering og prioritering av drift:

  Bakgrunnssystemet kontrollerer regelmessig og reparerer ødelagte eller manglende datafragmenter.

  Når systemet registrerer høy aktivitet med lesing og skriving, reduserer selvrepareringsoppgavene automatisk farten for å prioritere driftsbelastningen og ikke oppta båndbredden fra tjenestene.

#### Hierarkisk transparent komprimering

- Komprimering basert på varme- og kuldegrad:

  Underlaget integrerer `mzstd` (Zstandard) og LZ4, begge implementert rent i Rust.

  Varme data komprimeres raskt for å sikre lav latens, mens varme og kalde data bruker `mzstd` med høy komprimeringsgrad og delte ordbøker. For vanlige data som databaseposter, JSON, logger og tekst kan dette vanligvis spare ytterligere 50–75 % lagringsplass.

- Autorisering av ukomprimerbare data:

  Systemet gjenkjenner automatisk allerede komprimerte formater som JPEG, PNG, WebP, MP4 og GZIP samt kryptert data med høy entropi. Slike data skrives direkte på disken uten komprimering for å unngå unødvendig CPU-bruk; når komprimeringsgevinsten er svært liten lagres originaldataene også automatisk.

- Sammenlagte kostnadsreduksjoner:

  Ved å kombinere eraserkoding med transparent komprimering kan harddiskforbruket for vanlig tekst og strukturerte data reduseres til en fjerde–en åttendedel sammenlignet med tradisjonelle, ukomprimerte tre replikaer.

#### Online utvidelse og elegant nedstengning

- Online oppgradering av eksisterende lagringspuljer (for eksempel fra `2+1` til `8+2`):

  De eksisterende `K+M`-blokkene i lagringspuljen låses på disken, og utvidelse krever ikke at gamle disker rives ned og data beregnes på nytt.

  Når klyngen utvides fra en liten skala, setter man bare opp de nye maskinene som en ny pulje med et mer plassbesparende bredt forhold (for eksempel `8+2`). Etter at systemet har kontrollert at alle nye noder er online, at antall disker stemmer og at ingen adresser overlapper, tas puljen i bruk atomært – helt uten nedetid.

  Hver node overvåker kontinuerlig endringer i klyngetopologien. Når noder legges til eller fjernes, eller adresser endres, oppdateres forbindelsene automatisk i bakgrunnen uten at tjenestene trenger å restartes.

- Retning av ny datastrøm basert på vekt:

  Hver pulje kan justere skrivevekta uavhengig. Når en ny pulje tas i bruk, økes vekta, slik at ny datastrøm automatisk sendes til den mer plassbesparende puljen, mens gammel data fortsatt leses fra den opprinnelige puljen.

- Begrenset tømming og sikker nedlegging av gamle puljer:

  Når en gammel `2+1`-pulje skal legges ned eller gamle maskiner skal tas ut av drift, settes vekta til den gamle puljen til 0 og den går inn i tømmemodus.

  Bakgrunnssystemet flytter gammel data til den nye puljen med begrenset hastighet. Prosessen støtter gjenopptakelse etter avbrudd og innholdskontroll; indeksen byttes før gammel data slettes. Samtidig skriving unngås automatisk, og når all data er flyttet kan den gamle puljen trygt legges ned eller maskinene gjenbrukes.

#### Konsensusprotokoll og konsistent routing

- QuePaxa-vitnekonsensus:

  Basert på den egenutviklede [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) for å administrere klyngelemmer, fragmenttilhørighet og bytte mellom primær- og sekundærnode, uten avhengighet av en egen metadatanøy.

  Normale tilfeller krever bare én nettverksreise for å bekrefte en innsending. Ved nettverksustabilitet eller nodefeil bytter systemet automatisk og konvergerer for å unngå hodeskader.

- MementoHash-konsistent routing:

  Basert på [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) for å kartlegge fragmenter jevnt til hver node, uten å måtte vedlikeholde en tung ring med virtuelle noder.

  Når noder legges til eller tas ut av drift migreres bare den lille delen av data som påvirkes, slik at utvidelse ikke utløser en omfattende dataflytting over hele nettverket.

#### Lokalt katalogsystem og direkte skriving til Linux-rådisker

For utvikling og lette distribusjoner leses og skrives det direkte til lokale kataloger, klart til bruk umiddelbart.

Linux-produksjonskluster kan ta direkte over blanke harddisker og omgå filsystemet for å redusere ekstra overhead.

### Relasjonsdatabaselag

Over objektlagringslaget bygges en distribuert relasjonsdatabase som er opprinnelig kompatibel med PostgreSQL, og som kombinerer lav belastning på enkeltmaskiner med mulighet for horisontal skalering.

#### Kompatibilitet med PostgreSQL

- Opprinnelig protokoll- og økosystemkompatibilitet:

  Direkte kompatibel med PostgresQLs linjeprotokoll. `psql` og eksisterende drivere for ulike språk kan brukes til sømløs tilkobling uten å måtte endre forretningskoden.

  Støtter fullstendige transaksjoner, spørringsoptimalisering, endring av tabeller under drift og logisk replikering. I tillegg til å kjøre som en selvstendig primærdatabase kan den også abonnere på en eksisterende logisk replikeringsstrøm fra PostgreSQL for sikkerhetskopiering, avlastning av bare-les-spørringer eller problemfri migrering.

- Innebygde plugins klare til bruk:

  Vi har skrevet om følgende vanlige PostgreSQL-plugins på nytt i Rust og bygd dem direkte inn i motoren. Det kreves ingen installasjon av eksterne dynamiske biblioteker, og de aktiveres med `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): Lagring av vektorer og likhetssøk, brukt til minne for intelligente agenter og semantisk søk.
  - [pg_cron](https://github.com/citusdata/pg_cron): Innebygde tidsstyrte oppgaver i databasen som utfører SQL regelmessig med standard Cron-syntaks.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Teksttilsvarende med feiltoleranse og likhetssøk basert på trigrammer.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Vanlige krypterings- og dekrypteringsfunksjoner, blant annet hashing, kryptering og kryptografiske hashsummer.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Genererer globale unike identifikatorer (UUID) i flere standardformater.
  - [citext](https://www.postgresql.org/docs/current/citext.html): En strengtype som ignorerer skiftestatus, ofte brukt for e-postadresser og brukernavn.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Fjerner aksenttegn i flere skriftsystemer for å forenkle enhetlig søk.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Beregner redigeringsavstand og uttalelikhet mellom strenger.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Lagrer en lettvekts samling av nøkkel-verdi-par i én enkelt kolonne.

  Motoren støtter dessuten opprinnelig fulltekstsøk på kinesisk og flere andre språk, og tilbyr samtidig et kompatibilitetslag for C-utvidelser som gjør det mulig å laste eksterne PostgreSQL-plugins ved behov.

#### Nøkkel-verdi-motor bygd på objektlagring

- Distribuert motor for objektlagring (se [SlateDB](https://github.com/slatedb/slatedb)):

  Tradisjonelle databaser skriver tabeller og indekser direkte til en mengde lokale filer, noe som begrenses av kapasiteten på enkeltmaskiner og antallet filhåndtak.

  AnyDB bygger, med utgangspunkt i ideene i [SlateDB](https://github.com/slatedb/slatedb), en distribuert LSM-motor direkte på objektlagringslaget: Skriveoperasjoner legges først i en forskrivingslogg, og etter at dataene er skrevet til disk, dannes uforanderlige, ordnede datafiler og en versjonsliste som lagres permanent i objektlagringslaget.

  Sammenlignet med tradisjonelle distribuerte databaser med tre replikaer, der data lagres i tre kopier som hver må slås sammen på nytt, arver en løsning som ligger direkte på objektlagringslaget naturlig fordelene med erasure coding og gjennomsiktig komprimering. Dette reduserer diskforbruket med mer enn halvparten og eliminerer samtidig det ekstra forbruket av skrivekapasitet og regnekraft som skyldes gjentatt sammenslåing av flere replikaer.

  Sammenføring av datafiler og søppelsanking i bakgrunnen trenger bare utføres én gang. Arbeidet kan dessuten deles opp og utføres asynkront av den separate prosessen `anydb-compactd` på rimelige maskiner, slik at den ikke tar CPU eller diskbåndbredde fra online-spørringer.

- Integrasjon av objektlagring og databasemotoren eliminerer overhead fra eksterne anrop:

  I vanlige løsninger som kombinerer en database med objektlagring i skyen, må hver skriving av en loggpost eller henting av kald data tilbake til kilden gå gjennom et HTTPS-anrop til en ekstern S3-tjeneste. Dette innebærer domenenavnoppslag, kryptert håndhilsning, signaturbasert autentisering og videresending via en gateway. Et enkelt anrop tar vanligvis 10 til 50 millisekunder, mens langhaleforsinkelsene ofte når 50 til 150 millisekunder eller mer. Hyppige skriveoperasjoner fører dessuten til betydelige kostnader for API-anrop.

  AnyDB integrerer objektlagring og databasemotoren i ett og samme system og omgår dermed helt den eksterne S3-gatewayen:

  På enkeltmaskiner eller noder med blandet beregnings- og lagringskapasitet anropes objektlagringslaget direkte fra databasemotoren i samme prosess. Det oppstår ingen overhead fra nettverksserialisering, og lokale NVMe-leser- og -skriveoperasjoner brukes direkte, med en enkelt tur-retur-tid på 0,1 til 0,5 millisekunder.

  I kluster med flere noder kommuniserer nodene direkte med hverandre via lette, binære, langvarige QUIC-tilkoblinger, selv ved lesing og skriving mellom maskiner. Over det interne nettverket brukes som standard direkteoverføring uten kryptering sammen med CRC32C-validering, mens toveis TLS-kryptering og -autentisering kan aktiveres ved behov over offentlige nettverk. En tur-retur-tid på et lokalt nettverk ligger vanligvis mellom 0,5 og 2 millisekunder.

  Samlet anslås det at forsinkelsen på de to sentrale veiene – synkronisert skriving av transaksjonslogger og henting av kald data ved spørringer – kan reduseres 10 til 50 ganger med AnyDB sammenlignet med arkitekturer som kobler til ekstern objektlagring i skyen (fra flere titalls millisekunder ned til submillisekunder eller 1 til 2 millisekunder). Samtidig elimineres kostnadene for eksterne objektlagringstjenester per anrop helt.

  I praktiske YCSB-benchmarktester med 8 kjerner var medianforsinkelsen for end-to-end SQL-punktsøk omtrent 0,13 millisekunder, mens medianforsinkelsen under blandet lese- og skrivebelastning var omtrent 0,86 millisekunder. Den samlede responsen ligger nær nivået til en lokal database.

#### To-trinns hybrid hurtigbuffer og kaldlesing ved behov

- To-trinns hybrid hurtigbuffer med minne og lokal disk (se [foyer](https://github.com/foyer-rs/foyer)):

  For å kombinere den lave kostnaden og den ubegrensede kapasiteten til objektlagring med den lave forsinkelsen til en lokal database, har motoren, med inspirasjon fra [foyer](https://github.com/foyer-rs/foyer), implementert en to-trinns hybrid hurtigbuffer uten låser per kjerne.

  Det første trinnet bruker en `S3-FIFO`-hurtigbuffer i minnet, mens det andre trinnet bruker en lokal NVMe-hurtigbuffer i et dedikert diskområde. Et frekvensfilter sørger for at bare datablokker som tilganges gjentatte ganger, lagres på disken, slik at tilfeldige skanninger av store tabeller ikke tømmer hurtigbufferen for varme data.

  Samtidige anrop for å hente den samme datablokken slås dessuten automatisk sammen og duplisering fjernes, slik at tap av varme data ikke utløser en hurtigbufferkrasj.

- Finmaskig kaldlesing ved behov:

  Når en kald spørring ikke treffes i hurtigbufferen, er det ikke nødvendig å laste ned hele datafilen.

  Punktsøk henter bare det nødvendige området med standard blokkstørrelse på 16 KB (justerbar fra 4 KB til 64 KB). Når enden av en kald fil leses for første gang, hentes indeksen og filteret sammen i ett operasjon med 64 KB.

  Områdebasert scanning samler automatisk tilstøtende blokker til kontinuerlige lesninger på opptil 1 MB, og balanserer kaldstartforsinkelse mot sekvensiell gjennomstrømningshastighet.

#### Tilstandsløs beregning og perstentenhet

- Beregningslaget er tilstandsløst og kan skaleres opp eller ned når som helst, uten kostnad ved nedetid:

  SQL-gatewayen som håndterer tilkoblinger og forespørselsutførelse er fullstendig tilstandsløs, lagrer ingen varige data lokalt, og kan skaleres opp eller ned etter trafikk når som helst.

  Nøkkel/verdi-beregningsnodene som håndterer shard-lesing og -skriving er likeledes ikke avhengige av lokalt disklagring av autoritative data: minneskrivepuffer og to-trinns-cacher er bare akselereringslag som kan forkastes når som helst, og nodene leverer shard utelukkende via eksklusiv rett med leie.

  Uansett om en beregningsnode mister strømmen uventet, blir drept eller tas direkte ut av drift, kreves det ingen manuel inngrep eller kopiering av lokalt disklagring.

  Når leieperioden til den gamle noden utløper (standard 15 sekunder, konfigurerbar etter behov) eller etter aktiv nedstengingsoverlevering, overtak andre noder i klusteret automatisk shard: først inkrementeres epoke-tallet atomisk i objektlagret for å opprette en sperr som direkte forkaster eventuelle forsinkede skriveløsninger fra den gamle noden, for å hindre split-brain; deretter leses den nyeste manifesten fra objektlagret og ubekreftede loggmeldinger gjenspeiles, og tjenesten gjenopprettes raskt.

- Perstentenhet (null data tap for committed transaksjoner):

  Alle transaksjonscommits i relasjonsdataen – uansett om de berører én shard eller flere – tvangsrettes gjennom den synkroniserte gruppecommit-veien: pre-write-logg for flere parallelle transaksjoner samles i partier, og klienten mottar kun bekreftelse om vellykket commit etter at varig skriving til objektlagret er mottatt og bekreftet.

  I en fler-noder-klustering går loggmeldinger gjennom underliggende multi-maskin-redundant skriving; så lenge klienten mottar `COMMIT` vellykket, vil commited data aldri gå tapt (null data tap) selv om beregningsnoden mister strøm neste millisekund, mens ikke-committed transaksjoner rulleres tilbake automatisk ved feilgjenoppretting.

  Det underliggende nøkkel/verdi-motoren beholder også en valgfri asynkron partvis skrivingmodus, tilgjengelig for cache-lignende scenarioer som tolererer svært korte vinduer for data tap og forfølger ekstrem gjennomstrømningshastighet, mens standard SQL-transaksjoner som standard strengt sikrer synkron skriving.

#### Distribuert transaksjonsimplementasjon

- Uten sentral tidsynkronisering og flerveisjons-snapshot:

  AnyDB er ikke avhengig av en separat sentral tidsserver, og unngår dermed sentral englepunkt-bottleneck og ekstrainntil-og-tilbaketering for tidsstempling mellom noder.

  Hver node bruker hybrid logisk klokke (HLC) for å generere globalt monotont økende versjonstidsstempler, all data lagres med nøkkel-pluss-tidsstemple i flerveisjonsformat, leserequests leser direkte den tilsvarende snapshot-versjonen, og lesing og skriving blokkerer hverandre ikke.

- Lokal skrivesperring og lette savepoint:

  Endringer under transaksjonsutførelse buffres først i et lokalt overlay-lag, og forurenses ikke det underliggende lageret før commit.

  Innesatte `SAVEPOINT` og delvis tilbakерulling trekker kun tilbake nøkler endret av den aktuelle undertransaksjonen selv, med overhead proporsjonal med endringsmengden, egnet for kompleks forretningslogikk og unntakshåndtering.

- Raskvei med null koordinering for enkelt-shard:

  De aller fleste enkelt-DB- eller enkelt-shard-transaksjoner trenger ikke å starte en kompleks to-fases-commit.

  Ved commit, hvis alle endringer faller innenfor samme shard, validerer motoren direkte skrivkonflikter og forutsetninger serielt innenfor shardet, og en enkelt synkron gruppecommit av loggen får atomar effekt, uten ekstra transaksjonsstatusregistrering eller inter-node koordineringskostnad.

- To-fases-commit etter behov tvers gjennom shard:

  Når en transaksjon samtidig endrer flere shard, oppgraderes den automatisk til en to-fases-commit der primarnøkkelen fungerer som et enkelt atomar commitpunkt:

  Første fase (forberedelse): Parallel skrive varige intensjonslås (registrerer primarnøkkelposisjon og utløpstidspunkt) og ventende poster til alle deltaker-shard med synkron skriving; hvis noen shard oppdager en konflikt, avbrytes det umiddelbart og intensjonslås fjernes.

  Andre fase (primarnøkkel atomar commit): Skriv committ-status og commit-tidsstempel til shardet som inneholder primarnøkkelen med synkron skriving. Når dette trinnet er vellykket, er hele den distribuerte transaksjonen erklært atomart i kraft; selv om koordineringsnoden krasjer på dette tidspunktet, vil senere forespørsler som leser gjenværende intensjonslås automatisk slå opp primarnøkkelstatusen, fremme commit eller rydde utløpte låser.

  Tredje fase (sekundær-shard i kraft): Parallel konverter intensjonslås i andre deltaker-shard til formelle dataversjoner og rydd låseposter.

- Fullstendige isolasjonsnivåer og pessimistiske linjelåser:

  Nativ støtte for PostgreSQL-standardene `READ COMMITTED` (standard, hver setning leser nyeste commited snapshot), `REPEATABLE READ` (transaksjonsnivå snapshot-isolasjon) og distribuert `SERIALIZABLE` (validere lesett og predikat-epoke ved commit, hindre skriveskjevhet).

  Støtter samtidig `SELECT ... FOR UPDATE` og `FOR SHARE` pessimistiske linjelåser; oppdateringer av sterkt konkurrerte hete linjer stilles direkte i kø for lås, unngår optimistiske gjentaks-nullkjøring.

#### Ubegrenset antall databaser og tabeller

I original PostgreSQL kreves det for hver oppretting av en database eller tabell at nye mapper, flere fysiske filer og kopierte systemkataloger etableres i filsystemet, som opptar flere MB på disk og betydelig resident minne og filhåndtak; ved å bygge opp til titusenvis vil nodene brytes ned.

I AnyDB er hver organisasjon, database og tabell bare en lettvekts nummerert prefiks i et samlet ordnet nøkkelrom; all linjedata, indekser og systemkataloger lagres med forent nøkkel/verdi-koding.

Oppretting av database og tabell skaper ingen fysiske filer, allokerer ingen uavhengige prosesser eller faste minnepooler: en ny tom organisasjon eller database øker diskforbruket med omtrent 1 KB metadata; en ny tom tabell øker det kun med hundrevis av byte tabellstrukturmetadata.

Kjøringsmetadata og datablokker lastes etter behov og forkastes automatisk når de er inaktive. Selv om hundretusener av databaser og tabeller opprettet av agenter ligger sovende i klusteret, er minneoverhead nesten null uten forespørsler; ved forespørsler er responsen øyeblikkelig, og ved forretningsvolum-utbrudd skalerer den samme underliggende shardmekanismen horisontalt automatisk.

#### Langsiktig planlegging

Valkey-, MariaDB- og Oracle-protokollstøtte vil senere utvides på samme plattform.

Dette er ikke en enkel innpakning av flere databaser i samme prosess, men stammer fra det underliggende adskilte designet:

- Protokoll og lager/utføring adskilt:

  Objektlagring, distribuert transaksjonsnøkkel/verdi, indekser, fulltekstsøk og generiske SQL-forespørselsplaner og utførere er alle adskilt fra spesifikke database-trådprotokoller.

  For å koble til en ny databaseprotokoll behøves kun implementering av tilsvarende nettverksprotokoll og syntaksdialekt-tilpasning; det validerte lager- og utføringsekjernen gjenbrukes direkte.

- Entydig multi-tenant- og nøkkelromisolasjon:

  Nettverksovervåking, organisasjonsisolasjon, tillatelsesvalidering og sanntids forbruksmåling er fra designstarten abstrahert etter motortype; ulike protokoller lagrer data under uavhengige nøkkelromsprefikser uten å påvirke hverandre.

  Når flere databaseprotokoller aktiveres i fremtiden, kreves det fortsatt kun å vedlikeholde ett enkelt lagringskluster og drifsystem; ingen separat utroling og backup per database er nødvendig.

### Serverless-funksjonskjørelag

Integrerer Cloudflares åpne kildekode-motor [workerd](https://github.com/cloudflare/workerd) som serverless-funksjonskjører, med støtte for direkte kjøring av JavaScript- og WebAssembly-kode, slik at agenter og utviklere kanploymente forretningslogikk direkte ved siden av data.

- Samme prosess direkte tilknyttet database, objektlagring og e-post:

  Funksjonene kjører innenfor AnyDBs drifstsjem og kan gjennom innebygde bindinger direkte få tilgang til organisasjonens database (skrivebeskyttet eller skrive-les), objektlagre-bucker og e-postsendefunksjonalitet.

  Forretningskoden trenger ikke lenger å samle eksterne tilkoblingsstrenger og en mengde tredjeparts API-nøkler, og unngår samtidig ekstra forsinkelse gjennom eksternt nettverks gateway.

  Tilbyr samtidig krypteringsnøkkelforvaltning, standard `fetch`-forespørsler og utgående nettverkspolicykontroll.

- Atomar utgivelse og transaksjonshendelsesutløsing:

  Kodefiler publiseres og skiftes atomart via versjonsmanifest, og relaterte planlagte oppgaver konfigureres automatisk synkronisert under utroling.

  Innebygd hendelsesutløsningsmekanisme basert på databasetransaksjonsutgående-boks: ved forretningsdata-skriving registreres utløsende hendelser i samme transaksjon, slik at datasubmittering og funksjonsutløsning er strengt konsistente, og leveringsfeil gjentas automatisk med eksponentiell tilbakegang.

- Multi-tenant-isolasjon og ressursvakter:

  Kjøres i en isolert V8-sandbox. Samtidige instanser styres per kjerne, og det settes begrensninger på minne per instans (standard 64 MB) og kjøretid per enkeltkjøring (standard 30 sekunder) for å hindre at unormale skript tar ned noden.

### Tidsstyrte oppgaver

Et enhetlig planleggingslag bygd over en distribuert nøkkel-verdi-basis. Én motor dekker både periodiske databaseoppgaver og tidsstyrt aktivering av serverløse funksjoner, uten behov for et separat eksternt planleggingssystem.

- Kompatibel med `pg_cron` og tjenesteoverskridende planlegging:

  Databasen har innebygd kompatibilitet med `pg_cron` 1.6. Periodiske og engangsoppdrag administreres med standard SQL, og utførelseshistorikk kan sies opp.

  Samme planleggingsmotor kan også utløse serverløse funksjoner eller hendelsesstrømmer etter planen. Dette passer til regelmessig dataopprydding, tidsstyrte rapport-sammenstillinger og tidsstyrt aktivering av agenter.

- Distribuert beskyttelse mot duplisert kjøring og selvtilheling ved feil:

  Planleggingsstatusen lagres vedvarende i distribuerte nøkkel-verdi-partisjoner. Sammen med partisjonens tidsstemplede sperreverdier og oppdragsleier (standard 30 sekunder) sikres at bare én node tar over utførelsen.

  Hvert utløpte oppdrag tas kun over av den gyldige primærnoden ved ett bestemt tidspunkt. Hvis utførelsenoden går ned underveis, overtas det automatisk av en annen node når leietiden utløper – verken utelatelse eller duplisering.

- Hendelsesdrevet aktivering og samtidighetskontroll:

  Planleggingssløyfen sover og vekkes nøyaktig etter den tidligste utløpstiden. Nye oppdrag eller partisjonsbytte gir umiddelbar respons, slik at hyppig tom polling ikke belaster CPU. Samtidig begrenses maks samtidige oppdrag per maskin for å hindre at konsentrerte utløsninger overbelaster nedstrøms.

### E-post, sertifikater og domenenavnoppslag

For scenarier der et komplett nettsted skal settes i drift med én setning, kompletterer disse funksjonene, som aktiveres etter behov, de vanlige nett- og kommunikasjonsinfrastrukturene i nettstedets backend. De deler samme lagring og flerkundetilgangsstyring:

- E-posttjeneste: Aktiver mottak og sending av e-post etter behov. Tjenesten kan kobles til serverløse funksjoner for e-posthåndtering.
- Automatisk søknad om sertifikater: TLS-sertifikater for domener valideres, lagres og distribueres sentralt, noe som forenkler HTTPS-drift for flere domener.
- Autoritativ domenenavnoppslag: En innebygd autoritativ domenenavnoppslagstjeneste (UDP/TCP) i kombinasjon med database og objektlagring gjør at nettstedshosting kan gjennomføres helhetlig.

### Flerkundestyringslag

En enhetlig flerkundemekanisme løper gjennom alle protokoller og gjør det mulig for et stort antall organisasjoner å dele samme kluster på en sikker måte.

- Lettvektsisolering:

  Dataområder og tillatelser isoleres per organisasjon og database. Inaktive organisasjoner bruker nesten ingen faste tråder eller minne.

- Tidsavbrudd og kvoter:

  Støtter tidsavbrudd på fire nivåer – organisasjon, database, rolle og økt – med enhetlige ressurskvoter for både PostgreSQL og S3.

- Realkjernetelling:

  Forbruk av beregning, les/skriv og lagring måles kontinuerlig per organisasjon, slik at det enkelt kan kobles mot fakturering og kostnadsfordeling.

### Hvordan lagene integreres

At systemet er delt inn i lag betyr ikke at flere mikrotjenester sender meldinger frem og tilbake. AnyDB integrerer alle funksjonene i én helhet gjennom to mekanismer.

- Direkte anrop i samme prosess og transparent bytte mellom noder:

  Ved installasjon på én maskin anropes lagene direkte innenfor samme prosess, uten nettverksserialiserings-overhead.

  Når systemet deles opp på flere maskiner, skifter samme grensesnitt automatisk til QUIC-nettverksanrop mellom noder (internt standardvis uten kryptering + CRC32C-sjekk for redusert overhead, mens toveis TLS-kryptering og -autentisering aktiveres over offentlige nettverk). Logikken på høyere nivå endres ikke.

- Modulær tilpasning etter behov og katalogbasert rolleorganisering:

  Serveren støtter kompileringstidsbasert tilpasning av moduler. Under kjøring er det nok å legge inn den aktuelle `.nt`-filen i konfigurasjonskatalogen for å bestemme maskinens rolle.

  Samme image kan brukes til å starte en allsidig enkeltnode eller deles opp i en ren lagringsnode, en konsensusobservatørnode, en bakgrunnsfusjonsnode eller en tilstandsfri protokollgateway.

## Arkitekturfordeler

### Tettpakket mikrobibliotek og svært lavt tomgangsforbruk

- Svært lavt grunnforbruk per kjerne:

  Bunnlaget bygger på den egenutviklede enkelttråds-runtime-en per kjerne [hio](https://atomgit.com/anydb/hio). Fastminneforbruket per kjerne er under 64 KB, og planleggingen innenfor kjernen er låsefri.

  I en sammenligning over 103 benchmark-scenarier på 11 fysiske maskiner med ulike plattformer, var den i gjennomsnitt 1,4 ganger raskere enn ledende Rust-runtime for asynkron kjøring.

- Et stort antall inaktive tilkoblinger bruker nesten ingen minne:

  På Linux viste målinger at 20 000 inaktive TCP-tilkoblinger bare brukte 311,2 KiB heap-minne, tilsvarende 15 byte per tilkobling (se [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Økter som har vært inaktive over lengre tid, tørkes automatisk og sovner, og det ledige fysiske minnet returneres til operativsystemet.

- Inaktive mikrobibliotek har ingen faste prosesser:

  Organisasjoner og databaser isoleres lettvekts innenfor et felles nøkkelrom. Inaktive databaser får ikke tildelt separate prosesser eller faste minnebulker, slik at én maskin kan håndtere et stort antall sovende databaser.

### Kraftig reduserte lagringskostnader

- Eradiseringskode kombinert med transparent komprimering:

  Eradiseringskode sparer først 50–58 % eller mer lagringsplass sammenlignet med tradisjonell tredobbel replikering. Når dette kombineres med lagdelt transparent komprimering med `mzstd` og LZ4, kan den faktiske diskbruken for strukturerte data og tekst reduseres til en fjerde–en åttendedel av tradisjonell ukomprimert tredobbel replikering.

- Ingen regninger fra ekstern objektlagring:

  Data lagres direkte på egne disker, slik at man slipper gebyrer for forespørsler og utgående trafikk fra ekstern skylagring.

### Bryter grensene for én database og muliggjør jevn horisontal skalering

- Enkel start uten databasemigrering ved kraftig vekst:

  I motsetning til løsninger der én database er begrenset av 10 GB og et enkelt skrivested, bygger AnyDB fra bunnen av på distribuert partisjonert lagring.

  Mikrobiblioteker som opprettes i flyten, skalerer automatisk på tvers av partisjoner og noder når trafikken øker kraftig, uten nedetid, oppdeling eller migrering mellom motorer.

- Uavhengig bakgrunnsfusjon og online-forespørsler:

  Tung diskbasert fusjon og gjeninnhenting kan flyttes til separate, kostnadseffektive maskiner, slik at svarforsinkelsen ved høy samtidighet forblir stabil.

### Én basis dekker hele stabelen og reduserer driftskostnadene

- Slutt på å sette sammen flere eksterne tjenester:

  Ett image håndterer enhetlig database (inkludert vektor- og fulltekstsøk), S3-objektlagring samt domenenavnoppslag, automatisk sertifikatstyring, e-post, tidsstyrte oppgaver og en runtime for serverløse funksjoner – alt aktiveres etter behov.

  Man slipper å konfigurere nøkler gjentatte ganger mellom et titalls eksterne skytjenester. For hver organisasjon kan man sentralt administrere tillatelser, kvoter og gjeninnhenting med ett klikk.

- Innbygd beskyttelse og måling etter forbruk:

  Tidsavbrudd på fire nivåer, ressurskvoter og realkjernetelling dekker alle protokoller. Dette både stanser oppgaver som kommer ut av kontroll og gjør det enkelt å fakturere direkte etter faktisk forbruk.

## Veiledning for utvikling på én maskin

Det offisielle image-et publiseres på [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`) og er tilgjengelig for både Linux AMD64 og ARM64. Bygget på den privilegiefrie `distroless`-basen.

Image-et inneholder serveren `anydbd`, klienten `anydb` og en standardkonfigurasjon for én node. Ved start aktiveres objektlagring, PostgreSQL, S3-gateway samt grensesnitt for administrasjon og overvåking.

### Start med én kommando

Last ned image-et og start en enkeltnode med vedvarende volum. Erstatt passordet med ditt eget:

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

Standardportene som eksponeres lokalt, er som følger:

- `127.0.0.1:5432`: Inngang for PostgreSQL-protokollen. Standard brukernavn og database er begge `anydb`.
- `127.0.0.1:9000`: Inngang for S3-objektlagring. SigV4-signering er aktivert som standard.
- `127.0.0.1:9187`: Inngang for driftsadministrasjon. Tilbyr `/livez` for liveness-sjekk, `/healthz` for readiness-sjekk og `/metrics` for overvåkingsmålinger.

Hvis du vil knytte dataene direkte til en katalog på vertsmaskinen, anbefales det å angi samme `--user` som den lokale brukeren for å unngå utilstrekkelige skrivebehørigheter i privilegiefrie containere (standard UID `65532`):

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

### Sjekk nodens helsetilstand

Bekreft at noden er klar, og se på utdataene for måleverdiene:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Du kan også kjøre den innebygde diagnosekommandoen i avbildningen direkte for å teste PostgreSQL-protokollstabelen:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Koble til databasen og verifiser persistens

Avbildningen leveres med klienten `anydb`. Selv om vertsmaskinen ikke har `psql` installert, kan du opprette tabeller og utføre spørringer direkte:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Hvis `psql` eller en PostgreSQL-driver for et hvilket som helst språk er installert på maskinen, kobler du til på vanlig måte:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Start containeren på nytt og bekreft at dataene er blitt lagret permanent i objektslagringen på lavere nivå:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Prøv organisasjonsstyring for flere organisasjoner og S3-gatewayen

Opprett en organisasjon med den innebygde klienten, og se listen over organisasjoner:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Kontroller S3-gatewayporten på samme node. Anonym tilgang til rotstien returnerer `403 AccessDenied` i henhold til S3-spesifikasjonen, noe som bekrefter at godkjenningskjeden fungerer:

```sh
curl -i http://127.0.0.1:9000/
```

Etter at en tilgangsnøkkel har blitt utstedt for organisasjonen, kan du peke endepunktet til enhver S3-kompatibel SDK eller kommandolinjeverktøy mot `http://127.0.0.1:9000` for å lese og skrive objekter innenfor samme instans.

### Bruk Compose til å orkestrere lokal utviklingsmiljø

For langvarig lokal utvikling anbefales det å bruke `compose.yaml` for å administrere passord, datavolumer og helsetjekker:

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

Start og vent til helsetjekken består:

```sh
docker compose up -d --wait
docker compose ps
```

Hvis du trenger en helhetlig orkestrering med en passordfri nettbasert konsoll (pgAdmin 4, DbGate osv.) eller et nativt PostgreSQL-sammenligningsmiljø, kan du bruke det separate [containerdepotet](https://github.com/anydb-run/docker) direkte (kinesisk speil: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Veiledning for klusterdistribusjon

Når du går fra én node til et kluster, trenger du verken å bytte avbildning eller introdusere eksterne koordineringskomponenter.

Du trenger bare å forberede en [NestedText](https://nestedtext.org/)-konfigurasjonskatalog for hver vertsmaskin og montere den til `/etc/anydb` for å starte et høytilgjengelig kluster med tre noder, eller videre dele det opp i en arkitektur med atskilt lagring og beregning.

### Planlegging av porter og nettverk

I tillegg til portene som er eksponert eksternt (`5432`, `9000` og `9187`) bruker QUIC-kommunikasjonen mellom noder tre sammenhengende UDP-porter som starter ved `peer_listen` (standard `9200` til `9202`).

Før distribusjon, åpne denne gruppen med UDP-porter i klusterets interne brannmur.

### Scenario 1: Symmetrisk høytilgjengelig kluster med tre noder

Anta at de tre interne vertsmaskinene er henholdsvis `10.0.0.1` (node 1), `10.0.0.2` (node 2) og `10.0.0.3` (node 3). Sammen danner de en konsensus med tre replikaer og en `2+1`-erasurekodet objektpool. Systemet tåler at én node går ned, uten tap av data eller tjenestestans.

Opprett konfigurasjonskatalogen `./conf` på node 1, og skriv inn følgende fire filer:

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

Bruk den samme katalogen på node 2 og node 3, men endre bare `node_id` og `peer_listen` i `node.nt` til henholdsvis `2` / `10.0.0.2:9200` og `3` / `10.0.0.3:9200`.

Monter lokale konfigurasjons- og datakataloger på hver av de tre vertsmaskinene, og start containeren i vertsmaskinens nettverksmodus:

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

Når alle tre nodene er startet, verifiser at nodene er klare, og at konsensusmedlemmene er registrert:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Når data skrives til port `5432` eller `9000` på hvilken som helst node, blir de automatisk replikert mellom noder via shard-routing og objektlagringen. Forretningsappen kan koble til en vanlig fire-lags lastbalanser i frontenden for å tilby et enhetlig inngangspunkt eksternt.

### Scenario 2: Del klusteret i atskilte lag for lagring og beregning etter rolle

Når forretningsgjennomstrømningen fortsetter å øke, kan du distribuere stateful lagring og stateless beregningsinnganger separat, slik at hvert lag skaleres opp og ned uavhengig.

- Uavhengig stateless protokollgateway (for eksempel node 4 `10.0.0.4`):

  Deaktiver lokal lagring og konsensus i `node.nt`, og behold bare listen over ruter til backend-klusteret. Legg dessuten bare `pg.nt` eller `s3.nt` i konfigurasjonskatalogen.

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

- Uavhengig node for asynkron kompaktisering:

  Konfigurer `compact.nt` på en rimelig maskin, og kjør `anydbd --roles compact` eller den separate bakgrunnsprosessen `anydb-compactd`.

  Flytt LSM-merging og søppelsanking bort fra nodene som håndterer online-spørringer.

- Toveis TLS-sikring mellom datasentre:

  Når noder kommuniserer over det offentlige nettet, må `tls`-seksjonen i `node.nt` konfigureres med fullstendige `peer_ca_cert`, `peer_cert` og `peer_key` for å aktivere toveis autentisering og kryptering mellom noder via QUIC.

- Direkte skriving til rå NVMe på Linux:

  Produksjonslagringsnoder kan angi stien til den rå blokkenheten i `nvme_li` i `obj.nt`.

  Ved første initialisering av en tom rådisk, må enhetsidentiteten bekreftes eksplisitt med `--roles obj --init-raw-cluster <32-biters heksadesimal klusteridentifikator> --init-raw-device <hovedenhet:underenhet:antall byte>` for å forhindre utilsiktet skriving til systemdisken.

### Hurtigreferanse for konfigurasjonselementer

Forklaring av vanlige felt i `node.nt`:

- `node_id`: Nodens unike nummer i klusteret.
- `worker_core_cnt`: Antall arbeidskjerner. Systemet binder en egen eventloop til hver arbeidskjerne og reserverer dessuten infrastrukturkjerner til bakgrunnsreklamasjon og endringsstrømmer.
- `pin_cpu_li`: Valgfri liste over CPU-kjerner som skal bindes (for eksempel `1,2,3,4`). Brukes i produksjonsmiljøer for å isolere kjernene fra hverandre.
- `keyspace_prefix`: Den logiske prefiksen som deles av alle motorene for key space.
- `data_dir`: Stien der lokale objektssegmenter og katalogmetadata lagres på disk.
- `admin_listen`: Adressen der helsetjekker, overvåkingsmålinger og administrasjonsgrensesnittet lytter.
- `peer_listen`: Adressen der den interne QUIC-kanalen mellom noder lytter.
- `consensus`: Klusteridentifikator `cluster_id`, konsensusmedlemmer `consensus_peer_li`, seed-adresser `seed_li`, vitneliste `witness_li` og antall innledende sharder `shard_count`.
- `tls`: Sikkerhetsinnstillinger for kommunikasjon med klienter og mellom noder, inkludert `mode` (`disabled`, `allow`, `require`), `cert`, `key` samt `peer_ca_cert`, `peer_cert` og `peer_key` for toveis autentisering mellom noder.
- Valgfrie rollefiler: I samme katalog kan du legge til eller fjerne `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` og `mail.nt` etter behov.

## Bygg fra kildekoden

Hvis du ønsker å tilpasse binærfilens størrelse etter rolle eller delta i utviklingen av kjernen, kan du initialisere og kompilere i rotkatalogen til hoveddepotet:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Eksempel på uavhengig bygging kombinert etter rolle:

```sh
# Bygg bare lagringsgrunnlaget (objekter, nøkkel-verdi, konsensus og kompaktisering)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Bygg bare PostgreSQL og S3-gatewayen
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Informasjon om validering av arbeidsområdet for ett depot, kjøring av tester per modul og offline-bygging, se [Bygging og testing av ett depot](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Relaterte depoter og videre lesing

- [Offisielle Docker Hub-images](https://hub.docker.com/r/anydb/anydb): Forhåndsbygde images for både Linux AMD64 og ARM64.
- [Kontainerorkestrering og utviklingsmiljø med ett klikk](https://github.com/anydb-run/docker): Orkestrering for utvikling på én maskin og med to depoter, sammenligningsmiljø med opprinnelig PostgreSQL samt nettbasert kontrollpanel.
- [Kompatibilitetstestsett](https://atomgit.com/anydb/compat): Ende-til-ende-kompatibilitetsvalidering for virkelige drivere og applikasjoner med åpen kildekode.
- [Arbeidsområde for ytelsesvurdering](https://atomgit.com/anydb/bench): Benchmarktesting med YCSB, TPC-H og blandede belastninger for objektlagring.

# Relasjonsdatabaselag

Over objektlagringslaget bygges en distribuert relasjonsdatabase med innfødt kompatibilitet med PostgreSQL, som kombinerer lav belastning på enkeltmaskiner med mulighet for horisontal skalering.

## Kompatibilitet med PostgreSQL

- Innfødt protokoll- og økosystemkompatibilitet:

  Full direkte kompatibilitet med PostgreSQL-linjeprotokollen, slik at `psql` og eksisterende drivere for ulike språk kan kobles til uten endringer i forretningskoden.

  Støtter fullstendige transaksjoner, spørringsoptimalisering, endring av tabeller under drift og logisk replikering. I tillegg til å fungere som en selvstendig primærdatabase kan den også abonnere på eksisterende logiske replikeringsstrømmer fra PostgreSQL for sikkerhetskopiering, avlesning av bare-les-strømmer eller problemfri migrering.

- Innebygde ferdige tillegg:

  Vi har skrevet om følgende vanlige PostgreSQL-tillegg i Rust og bygd dem direkte inn i motoren. Det kreves ingen installasjon av eksterne dynamiske biblioteker; aktiver dem med `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): Lagring av vektorer og søk etter likhet, brukt til minne og semantisk søk i intelligente agenter.
  - [pg_cron](https://github.com/citusdata/pg_cron): Innebygde tidsstyrte oppgaver i databasen som kjører SQL regelmessig med standard Cron-syntaks.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Tekstbasert uskarpt matching og likhetssøk basert på trigrammer.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Vanlige krypterings- og dekrypteringsfunksjoner som hashing, kryptering og kryptografiske sammendrag.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Genererer globale unike identifikatorer (UUID) i flere standardformater.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Strengtype som ignorerer skiftestatus, ofte brukt for e-postadresser og brukernavn.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Fjerner aksentegn fra tegn i flere språk for å forenkle enhetlig søk.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Beregner redigeringsavstand og uttalelikhet mellom strenger.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Lagrer lette nøkkel-verdi-par i én enkelt kolonne.

  Motoren støtter dessuten innfødt fulltekstsøk på kinesisk og flere andre språk, og tilbyr et innfødt kompatibilitetslag for C-utvidelser som gjør det mulig å laste eksterne PostgreSQL-tillegg ved behov.

## Nøkkel-verdi-motor bygd på objektlagring

- Distribuert motor for objektlagring (se [SlateDB](https://github.com/slatedb/slatedb)):

  Tradisjonelle databaser skriver tabeller og indekser direkte til en samling lokale filer, noe som begrenses av kapasiteten på enkeltmaskinen og antallet filhåndtak.

  AnyDB bygger, med utgangspunkt i ideene i [SlateDB](https://github.com/slatedb/slatedb), en distribuert LSM-motor direkte over objektlagringslaget: Skrivoperasjoner legges først i en forhåndsskrivingslogg, og etter at dataene er skrevet til disk, dannes uforanderlige, ordnede datafiler og en versjonsliste som lagres i objektlagringslaget.

  Sammenlignet med tradisjonelle distribuerte databaser med tre replikker (der data lagres i tre kopier som hver replikeres og slås sammen), arver en løsning som ligger direkte over objektlagringslaget naturlig fordelene med eraser-koding og gjennomsiktig komprimering. Diskplassen reduseres med mer enn halvparten, og man slipper dessuten det ekstra forbruket av skrivekapasitet og regnekraft som skyldes gjentatt sammenslåing av flere replikker.

  Sammenslåing av datafiler og søppelsanking i bakgrunnen trenger bare å utføres én gang. Arbeidet kan dessuten deles opp og utføres asynkront av en egen prosess, `anydb-compactd`, som kjøres på rimelige maskiner, uten å ta CPU eller diskbåndbredde fra online-spørringer.

- Integrasjon av objektlagring og databasemotor eliminerer kostnadene ved eksterne anrop:

  I vanlige løsninger som kombinerer en database med skybasert objektlagring må hver lagring av en logg eller gjeninnhenting av kald data over HTTPS anropes en ekstern S3-tjeneste. Domenenavnoppslag, kryptert håndhilsning, signaturautentisering og videresending gjennom en gateway gjør at et enkelt anrop vanligvis tar 10–50 millisekunder, mens langhaleforsinkelsene ofte når 50–150 millisekunder eller mer. Hyppige skrivoperasjoner fører dessuten til betydelige kostnader til API-anrop.

  AnyDB integrerer objektlagring og databasemotor i ett system og omgår dermed helt eksterne S3-gatewayer:

  På enkeltmaskiner eller noder med blandet beregning og lagring anroper databasemotoren objektlagringslaget direkte innenfor samme prosess. Det er ingen kostnad til nettverksserialisering, og lesing og skriving skjer direkte over lokal NVMe, med en enkelt tur-retur-tid på 0,1–0,5 millisekunder.

  I klynger med flere noder kommuniserer nodene direkte med hverandre via lette, langvarige binære QUIC-tilkoblinger (over lokalt nettverk brukes som standard ukryptert direkteoverføring med CRC32C-kontroll, mens toveis TLS-kryptering og -autentisering aktiveres ved behov over offentlige nettverk). En tur-retur over et lokalt nettverk tar vanligvis 0,5–2 millisekunder.

  Samlet anslås forsinkelsen på de to sentrale veiene – synkronisert lagring av transaksjonslogger og gjeninnhenting av kald data ved spørringer – å kunne reduseres 10–50 ganger med AnyDB sammenlignet med arkitekturer som kobler til ekstern skybasert objektlagring (fra flere titalls millisekunder ned til under én millisekund eller 1–2 millisekunder). Samtidig elimineres kostnadene for eksterne objektlagringstjenester per anrop helt.

  I praktiske YCSB-benchmarktester med 8 kjerner var medianforsinkelsen for end-to-end SQL-punktsøk omtrent 0,13 millisekunder, mens medianforsinkelsen under blandet lese- og skrivebelastning var omtrent 0,86 millisekunder. Den samlede responsen ligger nær nivået til en lokal database.

## To-trinns hybrid hurtigbuffer og kaldlesing ved behov

- To-trinns hybrid hurtigbuffer med minne og lokal disk (se [foyer](https://github.com/foyer-rs/foyer)):

  For å kombinere den lave kostnaden og den ubegrensede kapasiteten til objektlagring med den lave forsinkelsen til en lokal database har motoren, med utgangspunkt i [foyer](https://github.com/foyer-rs/foyer), implementert en låsfri to-trinns hybrid hurtigbuffer per kjerne.

  Første trinn er en `S3-FIFO`-hurtigbuffer i minnet, mens andre trinn er en hurtigbuffer på en lokal NVMe-disk. Et frekvensfilter sørger for at bare datablokker som tilganges gjentatte ganger, lagres på disken, slik at tilfeldige skanninger av store tabeller ikke tømmer hurtigbufferen for varme data.

  Samtidige anrop som henter samme datablokk, slås dessuten automatisk sammen og duplisering fjernes, slik at tap av varme data ikke utløser hurtigbufferkollaps.

- Finmasket kaldlesing ved behov:

  Når en kald spørring ikke treffes i hurtigbufferen, trenger ikke hele datafilen lastes ned.

  Punktsøk henter nøyaktig det nødvendige området med standard blokkstørrelse på 16 KB (justerbar fra 4 KB til 64 KB). Ved første lesing av slutten av en kald fil slås indeks og filter sammen og hentes i én operasjon på 64 KB.

  For områdeskann slås tilstøtende blokker automatisk sammen til kontinuerlige lesinger på opptil 1 MB, noe som balanserer forsinkelsen ved kaldstart med sekvensiell gjennomstrømning.

## Tilstandsfri beregning og garantier for persistens

- Beregningslaget er tilstandsfritt og kan når som helst skaleres opp eller ned, uten belastning ved driftsstans:

  SQL-gatewayen som håndterer forbindelser og utførelse av spørringer, er fullstendig tilstandsfritt. Den lagrer ingen varige data lokalt, og noder kan legges til eller fjernes når som helst etter trafikkbehovet.

  Nodene for nøkkel-verdi-beregning som håndterer lesing og skriving til shaper, er heller ikke avhengige av lokal disk for å lagre autoritative data: skrivebufferen i minnet og hurtigbufferlagrene på to nivåer er bare akselerasjonslagre som når som helst kan forkastes. Nodene betjener shaper utelukkende gjennom eksklusive rettigheter med leieperiode.

  Dersom en beregningsnode utilsiktet mister strømmen, blir avsluttet eller tas ut av drift, kreves det verken manuell gjenoppretting eller kopiering av lokal disk.

  Når leieperioden til en gammel node utløper (standard 15 sekunder, men kan konfigureres etter behov), eller når noden frivillig avslutter driften og overfører oppgavene, tar andre noder i klyngen automatisk over shapen: Først økes epoketallet atomært i objektlagringslaget for å etablere en sperre som direkte avviser eventuelle forsinkede skriveroperasjoner fra den gamle noden og forhindrer hjernesplittelse. Deretter leses den nyeste oversikten fra objektlagringslaget, og logger som ennå ikke er skrevet til disk, gjenspiles, slik at tjenesten raskt kan gjenopprettes.

- Garanti for varig lagring (null tap av allerede kommitterte transaksjoner):

  Alle kommitterte transaksjoner i relasjonsdatabasen – enten de gjelder én shape eller flere – må følge en synkron gruppekommitteringssti: Forhåndsskrivne logger fra flere samtidige transaksjoner slås sammen i partier og må vente på å bli skrevet varig til objektlagringslaget og motta en bekreftelse før klienten får beskjed om at kommitteringen var vellykket.

  I en klynge med flere noder lagres loggene redundant på flere maskiner på et lavere nivå. Så lenge klienten mottar en vellykket `COMMIT`-bekreftelse, vil kommitterte data aldri gå tapt, selv om beregningsnoden mister strømmen neste millisekund (null datatap). Ikke-kommitterte transaksjoner rulles automatisk tilbake etter gjenoppretting fra feil.

  Nøkkel-verdi-motoren på lavt nivå tilbyr også en valgfri modus for asynkron batchlagring, som kan brukes i hurtigbufferbaserte scenarier der kortvarig datatap er akseptabelt og maksimal gjennomstrømning prioriteres. Standard SQL-transaksjoner garanterer derimot som utgangspunkt synkron lagring til disk.

## Implementering av distribuerte transaksjoner

- Uten sentralisert tidsynkronisering, med øyeblikksbilder i flere versjoner:

  AnyDB er ikke avhengig av en uavhengig sentral tidstjeneste, noe som unngår flaskehalsen ved en enkelt sentral komponent og unødvendige tur-retur-forespørsler for å hente tidstempel mellom noder.

  Hver node bruker en kombinert logisk klokke (HLC) til å generere globalt monotont økende versjonstidstempel. Alle data lagres med flere versjoner ved hjelp av nøkkel kombinert med tidstempel, og leseforespørsler leser direkte den aktuelle øyeblikksbilderversjonen, slik at lesing og skriving ikke blokkerer hverandre.

- Lokal skrivebuffer og lette sparpunkter:

  Endringer som gjøres under en transaksjon, lagres først i en lokal overdekningsbuffer og forurenser ikke det underliggende lagringslaget før kommittering.

  Innbygde `SAVEPOINT`-punkter og lokal tilbakerulling angir bare de endringene i nøkler som den aktuelle deltransaksjonen selv har gjort. Kostnaden er proporsjonal med endringene i deltransaksjonen, noe som passer godt for kompleks forretningslogikk og feilhåndtering.

- Rask sti uten koordinering for én shape:

  De aller fleste transaksjoner som gjelder én database eller én shape, trenger ikke å starte en kompleks tofasekommittering.

  Dersom alle endringene ved kommittering befinner seg i samme shape, kontrollerer motoren skriftkonflikter og forhåndsbetingelser sekvensielt innenfor shapen. Transaksjonen gjøres atomært gyldig gjennom én synkron gruppekommittering av loggen, uten ekstra registrering av transaksjonsstatus eller koordineringskostnader mellom noder.

- Tofasekommittering ved behov for flere shaper:

  Når en transaksjon endrer flere shaper samtidig, oppgraderes den automatisk til en tofasekommittering der primærnøkkelen fungerer som det eneste atomære kommitteringspunktet:

  Første fase (forberedelse): Det skrives samtidig varige intensjonslås (som registrerer primærnøkkelplasseringen og utløpstiden) og ventende poster til alle involverte shaper, og postene lagres synkront på disk. Dersom noen shape oppdager en konflikt, avbrytes operasjonen umiddelbart, og intensjonslåsen ryddes.

  Andre fase (atomær kommittering ved primærnøkkelen): Det skrives en kommittert status og et kommitteringstidstempel til shapen som eier primærnøkkelen, og dette lagres synkront på disk. Så snart dette trinnet lykkes, regnes hele den distribuerte transaksjonen som atomært gyldig. Selv om koordineringsnoden krasjer i neste øyeblikk, vil fremtidige forespørsler som oppdager gjenstående intensjonslås, automatisk undersøke primærnøkkelen sin status, fullføre kommitteringen eller rydde utløpte låser.

  Tredje fase (gyldiggjøring i sekundære shaper): Intensjonslåsene i de øvrige involverte shapene konverteres samtidig til endelige dataversjoner, og låsepostene ryddes.

- Fullt isolasjonsnivå og pessimistiske radlåser:

  Databasen støtter opprinnelig PostgreSQL-standardene `READ COMMITTED` (standardinnstillingen; hver setning leser det nyeste kommitterte øyeblikksbildet), `REPEATABLE READ` (transaksjonsnivå isolasjon med øyeblikksbilder) og distribuert `SERIALIZABLE` (ved kommittering kontrolleres lesesettet og predikatepoketallet for å forhindre skjev skriving).

  Den støtter også pessimistiske radlåser med `SELECT ... FOR UPDATE` og `FOR SHARE`. Ved høy konkurranse om populære rader settes oppdateringene i kø for å få låsen, slik at unødvendig omsending ved optimistisk gjenforsøk unngås.

## Ubegrenset antall databaser og tabeller

I opprinnelig PostgreSQL må det opprettes en ny katalog, flere fysiske filer og en kopi av systemkatalogen hver gang en database eller tabell opprettes. Dette bruker flere MB med diskplass samt betydelig fast minne og filhåndtak, og når antallet når titalls tusen, kan noden bli overbelastet.

I AnyDB fungerer hver organisasjon, database og tabell bare som et lettvektsnummerert prefiks i et enhetlig, ordnet nøkkelrom. Alle raddata, indekser og systemkataloger lagres med en enhetlig nøkkel-verdi-koding.

Opprettelse av databaser og tabeller skaper ingen fysiske filer og tildeler ingen uavhengige prosesser eller faste minnebulker: En ny tom organisasjon eller database legger bare til omtrent 1 KB med metadata på disken, mens en ny tom tabell bare legger til noen få hundre byte med tabellstrukturmetadata.

Metadata og datablokker lastes ved behov under kjøring, og ledig plass fjernes automatisk. Selv om klyngen inneholder millioner av databaser og tabeller som opprettes av intelligente agenter og deretter forblir inaktive over lang tid, er minnebruken nesten null når ingen forespørsler kommer inn. Ved forespørsel svarer systemet umiddelbart, og ved plutselig vekst i forretningsmengden skalerer det samme underliggende shapingsystemet automatisk horisontalt.

## Langsiktig planlegging

Senere skal støtte for Valkey-, MariaDB- og Oracle-protokollene utvides på samme grunnlag.

Dette innebærer ikke bare å pakke flere databaser inn i samme prosess, men bygger på en frakoblet arkitektur på lavt nivå:

- Frakobling av protokoll og lagringsutførelse:

  Objektlagring, distribuert transaksjonsnøkkel-verdi-lagring, indekser, fulltekstsøk samt generelle planleggings- og utførelsesmekanismer for SQL er alle frakoblet den spesifikke databasens protokoll.

  For å koble til en ny databaseprotokoll trenger man bare å implementere den tilhørende nettverksprotokollen og dialekttilpasningen, og deretter gjenbruke den velprøvde kjernen for lagring og utførelse.

- Enhetlig flerbrukerisolering og nøkkelromisolering:

  Nettverkslytting, organisasjonsisolering, rettighetskontroll og måling av forbruk i sanntid er fra starten av abstrahert etter motoretype. Data for ulike protokoller lagres med separate nøkkelromsprefikser og påvirker ikke hverandre.

  Når flere databaseprotokoller tas i bruk fremover, vil det fortsatt være nok å vedlikeholde ett og samme lagringsklynge- og driftssystem, uten behov for å distribuere og sikkerhetskopiere hver database separat.

## Neste steg

- [Kjøretid for funksjoner og utvidelsestjenester](./runtime.md): Lær om serverløse funksjoner, tidsstyrte oppgaver og
- [PostgreSQL aktivering og tilganger](../pg/provision.md): Opprett organisasjon, database og rolle, samt aktiver innebygde utvidelser.
- [Tilkobling og daglig bruk](../pg/usage.md): Bruk `psql`, språkdrivere, vektorsøk, planlagte oppgaver og fakturasøking.
- [Produksjonsklynge](../deploy/cluster.md): Implementer en høytilgjengelig klynge med tre noder eller en klynge med separert lagring og beregning.

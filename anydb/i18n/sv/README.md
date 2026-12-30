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

  När det gäller oändliga mikrodatabaser som skapas när som helst och sedan ligger vilande i långa perioder går varken hårdvaran eller räkningen ihop.

- Höga underhållskostnader:

  Med fallande utvecklingskostnader har det blivit vanligt att "skapa en webbplats med en mening".

  Att sätta upp miljöer och konfigurera nycklar för agenter blir en ny underhållskostnad.

  Databaser, objektlagring, domännamn, certifikat, e-post, schemalagda uppgifter – listan går att fortsätta.

  Flera tjänster agerar var för sig, vilket medför höga underhållskostnader.

- Begränsad skalbarhet:

  Lösningar som [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) bygger på SQLite och objektlagring. Lätt att komma igång, men en databas har en övre gräns på 10 GB och skrivning begränsas av seriekoppling på en enda punkt.

  Så fort trafiken och datan för en slumpmässigt skapad app exploderar stöter man snabbt på arkitekturens tak för kapacitet och genomströmning.

En ny era kräver en ny arkitektur.

AnyDB skapades för detta ändamål och byggdes från grunden i Rust.

## Teknisk arkitektur

AnyDB = objektlagring + databas + serverfri funktionsruntime + schemalagda uppgifter + e-postserver + automatiserad certifikatansökan + DNS + …

### Objektlager

Objektlagret är hela systemets persistenta grund. Det använder en design med peer-to-peer-noder som kan uppnå konsensus utan externa tjänster, lagrar data med erasurkodning och lagerindelad transparent komprimering, och stöder online-expansion utan driftstopp.

#### Kompatibilitet med S3-protokollet

- Standardgränssnittet fungerar direkt:

  Inbyggd S3-kompatibilitet, med stöd för signaturbaserad autentisering, delad uppladdning, versionshantering, kryptering på serversidan, åtkomstpolicyer, CORS-konfiguration och automatisk rensning enligt livscykelregler.

  Befintliga S3-klienter och verktyg för olika språk kan anslutas utan ändringar.

- Samordnad optimering för stora och små objekt:

  Små objekt paketeras automatiskt innan skrivning för att undvika att ett stort antal små filer överbelaster indexet. Stora objekt läses och skrivs som strömmar utan att buffra hela filen i minnet.

  Metadata för bucketar och objekt återanvänder det distribuerade key-value-lagret; faktiska datablock skrivs direkt till objektlagret.

#### Lagring med erasurkodning

- Flexibel konfiguration efter klustrets storlek:

  Erasurkodning delar upp en datamängd i `K` datablock, beräknar sedan `M` paritetsblock – totalt `K+M` fragment som sprids ut över olika noder eller diskar.

  Oavsett om det är datablock eller paritetsblock som skadas kan den ursprungliga datan återställas fullständigt från de återstående `K` fragmenten, så länge högst `M` fragment skadas samtidigt.

  Till exempel: `2+1` ger 3 fragment totalt – om vilket som helst skadas räcker de andra 2 för återställning. `4+2` ger 6 fragment – även om vilka som helst 2 skadas samtidigt kan datan återställas fullständigt.

  Enskilda maskiner skriver som standard direkt (`1+0`), utan extra redundans.

  Ju fler noder ett kluster har, desto fler datablock kan paritetsblocken fördelas över, vilket sänkar kostnaden per enhet effektivt lagringsutrymme.

  Ett litet kluster med 3 noder kan använda `2+1` – kräver bara 1,5 gånger utrymmet, 50 % mindre diskutrymme än tre repliker. Med 6 eller fler diskar kan man använda `4+2` – samma 1,5 gånger utrymme men tål fel på två diskar samtidigt. Stora kluster med 10 eller fler diskar kan använda `8+2` eller `16+4` – kräver bara 1,25 gånger utrymmet, vilket sparar över 58 % diskutrymme jämfört med tre repliker.

- Hoppa över långsamma diskar och parallell läsning:

  Systemet övervakar kontinuerligt varje disks status och hoppar automatiskt över långsamma eller felande diskar.

  Vid läsning hämtas data parallellt från flera diskar – så snart `K` fragment har samlats in slås de omedelbart ihop till fullständig data utan att en enskild långsam disk sänker den totala svarstiden.

- Automatisk återhämtning i bakgrunden och automatisk prioritering:

  Bakgrundsprocesser kontrollerar regelbundet och reparerar skadade eller saknade datadelar.

  När systemet upptäcker hög läs-/skrivbelastning sänker återhämtningsuppgifterna automatiskt sin hastighet för att inte konkurrera om bandbredden.

#### Lagerindelad transparent komprimering

- Komprimering med indelning i varma och kalla lager:

  Underlagret integrerar `mzstd` (Zstandard) och LZ4, båda rena Rust-implementationer.

  Varm data komprimeras extremt snabbt för att bibehålla låg latens; ljummen och kall data använder `mzstd` med hög komprimeringsgrad och stöd för delade ordböcker. För vanliga dataformat som databasposter, JSON, loggar och text kan detta vanligtvis spara ytterligare 50–75 % utrymme.

- Automatiskt hoppa över data som inte går att komprimera:

  Systemet identifierar automatiskt redan komprimerade format (JPEG, PNG, WebP, MP4, GZIP m.fl.) samt krypterad data med hög entropi – om komprimering inte ger resultat skrivs datan i originalform utan onödig CPU-användning. Vid minimal komprimeringsvinst sparas också originaldatan.

- Kombinerad kostnadsbesparing:

  Genom att kombinera erasurkodning med transparent komprimering kan diskutrymmet för vanlig text och strukturerad data vanligtvis reduceras till en fjärdedel–åttondedel jämfört med en traditionell okomprimerad trecopy-lösning.

#### Online-expansion och elegant urfasning

- Online-uppgradering av nya pooler (t.ex. `2+1` → `8+2`):

  Den befintliga poolens `K+M` låses på disk – expansion kräver inte att gamla diskar tas bort och data beräknas om.

  När klustret utökas behöver man bara konfigurera nya maskiner som en ny pool med en mer utrymmeseffektiv proportion (t.ex. `8+2`). Systemet verifierar att alla nya noder är online, att antalet diskar stämmer och att inga adresskonflikter finns – därefter tas poolen online atomärt, helt utan driftstopp.

  Varje nod lyssnar kontinuerligt på förändringar i klustrets topologi. När noder läggs till eller tas bort, eller adresser ändras, uppdateras anslutningarna automatiskt i realtid utan att tjänsten behöver startas om.

- Väg ny data baserat på vikt:

  Varje pool kan ha en oberoende skrivvikt. När en ny pool tas online höjs dess vikt, så att ny data automatiskt flödar till den mer utrymmeseffektiva poolen medan gamla data fortsätter att läsas från den ursprungliga poolen.

- Begränsad hastighet vid tömning och säker urfasning av gamla pooler:

  När en gammal `2+1`-pool ska fasas ut eller gamla maskiner tas ur drift sätts poolens vikt till 0 för att den ska gå in i tömningsläge.

  Bakgrundsprocesserna flyttar den gamla datan till den nya poolen med hastighetsbegränsning. Processen stöder återupptagning från avbrott och innehållsvalidering. Efter att indexet byts raderas de gamla datan. Vid konkurrens med skrivningar undviker systemet dem automatiskt – när allt är flyttat kan den gamla poolen tas ur drift eller de gamla maskinerna återanvändas.

#### Konsensusprotokoll och konsekvent routing

- QuePaxa-vittneskonsensus:

  Bygger på den egenutvecklade [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) för att hantera klustermedlemmar, tilldelning av fragment och övergång mellan primär- och sekundärnod, utan att vara beroende av ett separat metadatkluster.

  Under normala förhållanden krävs en nätverksrunda för att bekräfta en commit. Vid nätverksinstabilitet eller nodfel byter systemet automatiskt konvergensläge för att undvika split-brain.

- MementoHash-konsekvent routing:

  Bygger på [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) för att jämnt mappa fragment till noderna – inget behov av att underhålla en tung ring med virtuella noder.

  När noder läggs till eller tas ur drift migreras bara den lilla del av datan som påverkas, vilket förhindrar att en expansion utlöser en massiv dataflytt.

#### Lokala kataloger och direkt skrivning till råa Linux-diskar

Utveckling och lättviktsdrift kan läsa och skriva direkt till lokala kataloger – fungerar direkt.

Linux-produktionskluster kan direkt ta över råa hårddiskar och kringgå filsystemet för att minska extra overhead.

### Relationsdatabaslager

Ovanpå objektlagringsskiktet byggs en distribuerad relationsdatabas som är nativt kompatibel med PostgreSQL, med både lättviktsprestanda på enskilda maskiner och förmåga till horisontell skalning.

#### Kompatibilitet med PostgreSQL

- Nativ protokoll- och ekosystemkompatibilitet:

  Direkt kompatibel med PostgressQL:s linjeprotokoll; `psql` och befintliga drivrutiner för olika språk kan anslutas sömlöst utan att ändra affärskoden.

  Stödjer fullständiga transaktioner, frågeoptimering, onlineändringar av tabellstrukturer och logisk replikering. Förutom att köras som fristående primärdatabas kan den även prenumerera på befintliga logiska replikeringsströmmar från PostgreSQL för säkerhetskopiering, avlastning av skrivskyddade frågor eller smidig migrering.

- Inbyggda tillägg redo att användas direkt:

  Vi har skrivit om följande vanliga PostgreSQL-tillägg i Rust och inkluderat dem direkt i motorn. Inga externa dynamiska bibliotek behöver installeras; de aktiveras genom att köra `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): vektorlagring och likhetssökning, avsett för agenters minne och semantisk sökning.
  - [pg_cron](https://github.com/citusdata/pg_cron): inbyggda schemalagda uppgifter i databasen som kör SQL regelbundet med standard Cron-syntax.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): textmatchning med fuzzy-logik och likhetssökning baserad på trigram.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): vanliga krypterings- och dekrypteringsfunktioner som hashning, kryptering och lösenordsavkorting.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): genererar globalt unika UUID:er i flera standardformat.
  - [citext](https://www.postgresql.org/docs/current/citext.html): en strängtyp som ignorerar skiftläge, ofta använd för e-postadresser och användarnamn.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): tar bort diakritiska tecken från flera språk för att underlätta enhetlig sökning.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): beräknar redigeringsavstånd och ljudmässig likhet mellan strängar.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): lagrar lätta nyckel-värde-par i en enskild kolumn.

  Dessutom stöder motorn nativt fulltextsökning på kinesiska och flera andra språk, samt erbjuder ett kompatibilitetslager för C-tillägg så att externa PostgreSQL-tillägg kan laddas vid behov.

#### Nyckel-värde-motor byggd på objektlagring

- En distribuerad motor för objektlagring (se [SlateDB](https://github.com/slatedb/slatedb)):

  Traditionella databaser skriver tabeller och index direkt till en mängd lokala filer, begränsade av en enskild maskins kapacitet och antal filhandtag.

  AnyDB bygger, med inspiration från [SlateDB](https://github.com/slatedb/slatedb), en distribuerad LSM-motor direkt ovanpå objektlagringsskiktet: skrivningar lagras först i en förskrivningslogg, och efter att data skrivits till disk bildas oföränderliga, ordnade datafiler samt versionslistor som alla lagras i objektlagringsskiktet.

  Jämfört med traditionella distribuerade databaser med tre repliker (där data lagras i tre kopior som var för sig måste slås samman) ärver en direkt implementering på objektlagringsskiktet fördelarna med erasure coding och transparent komprimering. Hårddisksutrymmet minskar med mer än hälften, och den extra overheaden för skrivningar och beräkning som orsakas av att flera repliker slås samman elimineras helt.

  Bakgrundsprocesser för att slå samman datafiler och utföra skräpinsamling behöver endast köras en gång. De kan dessutom delas upp och köras asynkront i en separat process, `anydb-compactd`, på en billigare maskin, utan att ta CPU eller bandbredd från onlinefrågor.

- Integration av objektlagring och databasmotor eliminerar overhead från fjärranrop:

  Vanliga marknadslokaler på "databas + molnbaserad objektlagring" måste varje gång en loggfil skrivs till disk eller kall data hämtas från arkivet anropa en extern S3-tjänst via HTTPS. Detta innefattar domännamnuppslag, krypterad handskakning, signaturautentisering och vidarebefordran via en gateway. En enskild förfrågan tar vanligtvis 10 till 50 millisekunder, med svansvärden som ofta når 50 till 150 millisekunder eller mer. Högfrekventa skrivningar leder dessutom till betydande kostnader för API-anrop.

  AnyDB integrerar objektlagring och databasmotor i ett enda system och kringgår helt den externa S3-gatewaykedjan:

  På enskilda maskiner eller noder med kombinerad beräkning och lagring anropar databasmotorn objektlagringsskiktet direkt inom samma process, utan nätverkssekvialisering, och använder lokala NVMe-läsningar och -skrivningar. En enkel tur-och-retur-åtgärd tar mellan 0,1 och 0,5 millisekunder.

  I kluster med flera noder använder noderna en lättvikts QUIC-anslutning med binära, långlivade kanaler för direkt kommunikation även vid läs- och skrivåtgärder mellan maskiner (internt skickas data som standard okrypterat med CRC32C-validering, medan tvåvägs TLS-kryptering och autentisering aktiveras vid behov över offentliga nätverk). En tur-och-retur-åtgärd inom ett lokalt nätverk tar vanligtvis mellan 0,5 och 2 millisekunder.

  Sammantaget uppskattas AnyDB, jämfört med arkitekturer som använder extern molnbaserad objektlagring, kunna minska latensen på de två centrala vägarna – synkronisering av transaktionsloggar till disk och hämtning av kall data för frågor – med 10 till 50 gånger (från tiotals millisekunder till submillisekunder eller 1 till 2 millisekunder). Samtidigt elimineras helt kostnaderna för extern objektlagring baserat på anropstal.

  I praktiska YCSB-tester med 8 kärnor uppgick medianlatensen för punktvis SQL-sökning till cirka 0,13 millisekunder, medan medianlatensen för en blandad läs- och skrivbelastning var cirka 0,86 millisekunder. Den totala responstiden ligger nära en lokal databas.

#### Tvåstegs hybridcachelagring och on-demand-läsning av kall data

- Tvåstegs hybridcachelagring med minne och lokal disk (se [foyer](https://github.com/foyer-rs/foyer)):

  För att kombinera den låga kostnaden och obegränsade kapaciteten hos objektlagring med den låga latensen hos en lokal databas har motorn, med inspiration från [foyer](https://github.com/foyer-rs/foyer), implementerat en låsfri tvåstegs hybridcachelagring per kärna.

  Den första nivån använder en `S3-FIFO`-cachelagring i minnet, och den andra nivån använder en lokal NVMe-cachelagring. Ett frekvensfilter ser till att endast datablock som återkommande används skrivs till disken, för att undvika att enstaka skanningar av stora tabeller tömmer den varma cachelagringen.

  Samtidiga förfrågningar om att hämta samma datablock slås automatiskt samman och avdubbas, vilket förhindrar att en cache-miss vid en het punkt orsakar en cache-storm.

- Finkornig on-demand-läsning av kall data:

  När en kall fråga inte träffar i cachelagringen behöver hela datafilen inte laddas ner.

  Vid punktvis sökning hämtas endast det relevanta intervallet med standardstorleken 16 KB (justerbart från 4 KB till 64 KB). När en kall fil läses för första gången från slutet laddas index och filter samman i en enda åtgärd om 64 KB.

  Intervallskanningar sammanfogar automatiskt intilliggande block till sekventiella läsningar om upp till 1 MB, med balans mellan kallstartslatens och sekventiell genomströmning.

#### Tillståndslös beräkning och beståndssäkerhet

- Beräkningslagret är tillståndslöst, med fri skalning upp/ner och ingen kostnad vid krash:

  SQL-gatewayn som hanterar anslutningar och queryexekvering är helt tillståndslös, lagrar ingen persistent data lokalt och kan skala noderna upp eller ner efter trafikbelastning.

  Nyckelvärdelägsnoderna som hanterar läs- och skrivåtgärder för utdelningar beroende inte heller av lokal disk för auktoritativ data: inneskrivbuffert och tvåstegscache är bara accelerationslager som kan kastas bort när som helst, och noderna tjänar utdelningar enbart via exklusivitet med licens.

  Om en beräkningsnod tappar ström oförväntat, dödas eller tas ur drift direkt krävs ingen manuell räddning eller kopiering av lokal disk.

  När en gammal nods licens löper ut (standard 15 sekunder, konfigurerbar) eller efter ett aktivt överlämningstillfälle tar andra noder i clustret automatiskt över utdelningen: först increaseras epoch-numret atomart på objektlagringslagret och ställer upp ett stängsel, vilket direkt avvisar eventuella sena skrivningar från den gamla noden för att förhindra split-brain; sedan läses den senaste inventeringen från objektlagringen och osynkroniserade loggar spelas tillbaka för snabb återhämtning.

- Beståndssäkerhet (nolldataförlust för kommiterade transaktioner):

  Alla transaktionskommitt i relationsdatabaser – oavsett om det gäller en utdelning eller flera – tvingas genom den synkrona gruppcommit-sökvägen: flera parallella transaktioners förhandskrivloggar (WAL) slås ihop till batch, och klienten får commitbekräftelse först efter att den persistent skrivningen till objektlagringslagret är slutförd och bekräftad.

  I ett flerodskluster skrivas loggar via redundans på flera noder i underliggande lagring; så snart klienten mottar `COMMIT`-bekräftelse, kommer ingen kommitterad data att gå förlorad (nolldataförlust) även om beräkningsnoden tappar ström nästa millisekund. Ocommiterade transaktioner rullas automatiskt tillbaka vid återhämtning.

  Underliggande nyckelvärdemotorn bibehåller också ett valfritt asynkront batch-skrivläge för cache-scenarion som tolererar extremt korta dataförlustsfönster och maximal genomströmning, medan standard SQL-transaktioner som standard garanterar strikt synkron diskwriting.

#### Distribuerad transaktionsimplementering

- Ingen central tidssynchronisering och flerversionssnappshots:

  AnyDB beror inte på en fristående central tidsync-server, vilket undviker central single point of failure och extra RTT:er för att hämta tidsstämplar mellan noder.

  Varje nod använder en hybrid logisk clock (HLC) för att generera globalt monotont ökande versionstidstämplar. All data lagras flerversionerat indexerad med nyckel + tidstämpel. Läsanrop läser direkt motsvarande snapshotversion, så läsning och skrivning blockerar varandra inte.

- Lokal skrivbuffert och lätta sparpunkter:

  Ändringar under transaktionskörning cachas först i ett lokalt overlay-lager, så att underliggande lagring inte föroppnas före commit.

  Nestade `SAVEPOINT` och partiella rollbacks återställer endast de nycklar som den specifika undertransaktionen ändrat, med overhead proportionell mot antalet ändringar i undertransaktionen, lämpligt för komplex businesslogik och exceptionhantering.

- En-utdelnings nollkoordinerings snabbspår:

  De allra flesta transaktioner i en databas eller en utdelning kräver ingen komplex tvåstegscommit.

  Vid commit, om alla ändringar faller inom samma utdelning, verifierar motorn direkt seriellt skrivkonflikter och preconditions inom utdelningen. En synchron gruppcommit av loggen ger atomär effekt utan extra transaktionsstatusregistrering och utan internod-koordineringsoverhead.

- Tvåstegscommit mellan utdelningar vid behov:

  När en transaktion ändrar flera utdelningar samtidigt, eskalerar den automatiskt till en tvåstegscommit med primärnyckeln som den enda atomära commitpunkten:

  Steg 1 (prepare): Skriv parallellt persisterade intentionslås (registrerar primärnyckelposition och utgångstid) och pending-posteringar till alla deltagande utdelningar med synkron diskwriting. Om en utdelning upptäcker en konflikt stängs transaktionen genast ner och intentionslås rensas.

  Steg 2 (atomär commit av primärnyckel): Skriv commitstatus och commit-tidstämpel till utdelningen där primärnyckeln befinner sig, med synkron diskwriting. När detta steg är slutfört är hela den distribuerade transaktionen atomärt i kraft. Även om koordinatornoden kraschar vid detta tillfälle kommer anrop som senare möter kvarvarande intentionslås automatiskt att kontrollera primärnyckelns status och antingen driva commit framåt eller rensa utgångna lås.

  Steg 3 (aktivering av sekundära utdelningar): Konvertera parallellt intentionslås i övriga deltagande utdelningar till formella dataversioner och rensa låsregistreringar.

- Fullständiga isoleringsnivåer och pessimistiska radlås:

  Native stöd för PostgreSQL-standardens `READ COMMITTED` (standard, varje statement läser den senaste kommiterade snapshot), `REPEATABLE READ` (transaktionsnivå snapshot-isolation) samt distribuerad `SERIALIZABLE` (vid commit verifieras lässammanhanget och predikat-epoch för att förhindra skrivskew).

  Stöd även `SELECT ... FOR UPDATE` och `FOR SHARE` pessimistiska radlås. Uppdateringar av högt konkurrenskraftiga hotrader queueas direkt för lås, vilket undviker tomgångande optimistiska retryloopar.

#### Obegränsade databaser och tabeller

I inhemsk PostgreSQL krävs det vid varje skapande av en databas eller tabell nya kataloger, flera fysiska filer och kopiering av systemkataloger i filsystemet, vilket tar upp flera MB diskutrymme och märkbar ständig RAM samt filhandtag. Att nå tiotusentals kommer att överbelasta noden.

I AnyDB är varje organisation, databas och tabell bara ett lättviktigt numrerat prefix i ett enhetligt ordnat key space. Alla raddata, index och systemkataloger lagras i en enhetlig nyckel-värde-encoding.

Att skapa databaser och tabeller skapar inga fysiska filer, allokera inga separata processer eller fasta minnespooler: en ny tom organisation eller tom databas tillför bara ca 1 KB metadata på disken; en ny tom tabell tillför bara några hundra byte i form av tabellstruktur-metadata.

Metadata och datablock laddas efter behov vid körtid och tas automatiskt bort vid inaktivitet. Även om miljontals agent-skapta databaser och tabeller som sovit i lång tid finns i clustret, är RAM-förbrukningen nästan noll vid inaktivitet, svarar omedelbart vid anrop, och vid affärsexplosion skalar den samma underliggande utdelningsmekanism horisontellt automatiskt.

#### Framtida planer

I framtiden kommer stöd för Valkey-, MariaDB- och Oracle-protokoll att tilläggas på samma plattform.

Detta är inte att enkelt stoppa flera databaser i samma process, utan härrör från den underliggande decoupled designen:

- Protokoll decoupled från lagring och exekvering:

  Objektlagring, distribuerade transaktions nyckelvärdelager, index, fulltext-sökning samt generiska SQL query-planering och exekverare, alla decoupled från specifika databaslinje-protokoll.

  För att ansluta ett nytt databasprotokoll krävs det bara att implementera motsvarande nätverksprotokoll och syntaxdialektadapt, och direkt återanvända den beprövade lagrings- och exekveringskärnan.

- Enhetsmässig multitenancy och key space-isolation:

  Nätverkslyssnande, organisationsisolering, behörighetsvalidering och realtids metersättning är abstraherade per motortyp från grunden. Olika protokoll lagrar data i separata key space-prefixar utan att påverka varandra.

  När flera databasprotokoll aktiveras i framtiden krävs det fortfarande samma lagringskluster och operationssystem att underhålla, utan att varje databas behöver deployas och backas upp separat.

### Serverless funktionskörtidslager

Integrerar Cloudflares open source-motor [workerd](https://github.com/cloudflare/workerd) som serverless funktionskörtid, stöder direkt körning av JavaScript- och WebAssembly-kod, vilket gör att agenter och utvecklare kan deploya businesslogik direkt intill data.

- Direktanslutning till databas, objektlagring och e-post inom samma process:

  Funktioner körs inom AnyDB:s samma servicesystem och kan via inbyggda bindningar direkt åtkomma organisationens databaser (read-only eller read-write), objektlagring-buckets och e-postskickningsförmåga.

  Businesskod kräver inte längre att man sätter ihop externa anslutningssträngar och mängder av tredjepartss API-nycklar, och sparar sig för extra latens via externa nätverks gateways.

  Erbjuder även krypteringsnyckelhantering, standard-`fetch`-anrop och utgående nätverkspolicykontroll.

- Atomär publicering och transaktionshändelseutlösning:

  Kodpaket publiceras och växlas atomärt via versionsinventeringar, vid deploy synkas relaterade schematask-konfigurationer automatiskt.

  Inbyggd transaktionsutboks-baserad händelseutlösning: när business skriver till databasen registreras utlösande händelser i samma transaktion, vilket garanterar strikt konsistens mellan datacommit och funktionsutlösning. Leveransfel retryas automatiskt med exponentiell backoff.

- Multitenancy-isolering och resursguardrails:

  Körs i isolerad V8-sandbox. Parallella instanser styrs per kärna, med minnesgräns per instans (standard 64 MB) och exekveringstidsgräns (standard 30 s) för att förhindra att felaktiga skript tar ner noden.

### Planerade uppgifter

En enhetlig schemaläggare byggd på ett distribuerat nyckel–värde-lager. En motor täcker både databasperiodiska uppgifter och schemalagda uppvakningar av serverlösa funktioner – inget separat externt schemaläggarsystem krävs.

- Kompatibel med `pg_cron` och schemaläggning mellan tjänster:

  Native `pg_cron` 1.6-kompatibilitet i databasen – periodiska uppgifter och enstaka schemalagda uppgifter hanteras med standard SQL, och körhistoriken kan efterfrågas.

  Samma schemaläggarmotor kan även direkt aktivera serverlösa funktioner eller händelseströmmar enligt schema – lämpligt för regelbunden datarengöring, schemalagda rapportsummarier och schemalagda agentuppvakningar.

- Distribuerat dubbelkörningsskydd och automatisk återhämtning:

  Schemaläggningstillståndet är permanent lagrat i distribuerade nyckel–värde-shards, med shard-ära-stänglar och uppgiftslejar (standard 30 s) för exekveringsreklam.

  Varje uppgift som når sin tidpunkt hämmas endast en gång av den legitima huvudnoden. Om en exekveringsnod kraschar under körningen tar en annan nod automatiskt över när lejen utgår – varken uppgifter missas eller exekveras dubbelts.

- Händelsedriven uppvakning och parallellitetskontroll:

  Schemaläggarslingan sover exakt till tidpunkten för tidigast förfallande uppgift och vaknar omedelbart vid skrivning av nya uppgifter eller shardbyte, vilket undviker högfrekvent tom polling som slösar CPU. Max parallellitet per nod är dessutom begränsad för att förhindra att massaktiveringar överbelaster downstream-tjänster.

### E-post, certifikat och domännamnslösning

Riktad mot scenarier där en enda mening ger en komplett webbplats online. Aktiveras efter behov för att komplettera den nät- och kommunikationsinfrastruktur som vanligtvis krävs i en webbplats backend, med gemensamt lagringssystem och multi-tenant-åtkomstkontroll:

- E-posttjänst: Aktivera inkommande och utgående e-post efter behov, med stöd för samarbete med serverlösa funktioner vid e-posthantering.
- Automatisk certifikatsökning: Centraliserad verifiering, lagring och distribution av domän TLS-certifikat för förenklad HTTPS-drift med flera domäner.
- Autoritativ domännamnslösning: Inbyggt UDP/TCP-auktoritativ DNS-tjänst som tillsammans med databasen och objektlagringen möjliggör komplett webbplats-Hosting på en plats.

### Multi-tenant-styrning

En enhetlig multi-tenant-mekanism löper genom alla protokoll och gör det möjligt för ett stort antal organisationer att säkert dela samma kluster.

- Lättviksisolering:

  Datautrymme och behörigheter isoleras per organisation och databas; inaktiva organisationer kräver i princip inga permanenta trådar eller minne.

- Tidsgränser och kvoter:

  Stödjer tidsgränser på fyra nivåer – organisation, databas, roll och session – med enhetliga resurskvoter för PostgreSQL och S3.

- Realtidsmätning:

  Kontinuerlig mätning av beräkning, läsa/skriva och lagringsanvändning per organisation, direkt ansluten till fakturering och kostnadsfördelning.

### Så integreras lagren

Lagdelning innebär inte att flera mikrotjänster skickar förfrågningar fram och tillbaka. AnyDB integrerar alla funktioner till en enhet genom två mekanismer.

- Direktanrop inom samma process och transparent nodövergång:

  Vid enodens deployment anropar lagren varandra direkt inom samma process utan nätverksserialiseringskostnad.

  När uppdelat i flera maskiner växlar samma gränssnitt automatiskt till QUIC-baserade nätverksanrop mellan noder (intranet: standard utan kryptering + CRC32C för minskad kostnad; över publika nät: mottv. TLS-kryptering och -auktorisering). Översta lagrets logik förblir oförändrad.

- Moduljämnings efter behov och katalogbaserad rollstrukturering:

  Servern stödjer modulsnitt vid kompileringstid; vid körning räcker det att placera motsvarande `.nt`-fil i konfigurationskatalogen för att bestämma den lokala nodens roll.

  Samma image kan startas som en fullfunktions enod eller delas upp i en ren lagringsnod, en konsensusvittnesnod, en bakgrundssammanfogningsnod eller en stateless protokollgateway.

## Arkitekturens fördelar

### Högtäthets mikrodatabaser med minimal inaktivanvändning

- Minimal grundkostnad per kärna:

  Underliggande baserad på eget utvecklat single-thread-per-kärna-runtime [hio](https://atomgit.com/anydb/hio), med permanentt minne under 64 KB per kärna och lassoless scheduling inom kärnan.

  I jämförelse med 11 plattformsspridna riktiga maskiner och 103 benchmarkscenat, relativt mainstream Rust asynkrona runtime, medelacceleration ×1,4.

- En massiv mängd inaktiva anslutningar belaster i princip inget minne:

  Mätning på Linux visade att 20 000 inaktiva TCP-anslutningar upptar endast 311,2 KiB heap-minne, vilket motsvarar 15 byte per anslutning (se [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Långtidsinaktiva sessioner dehydreras automatiskt och sätts i viloläge, och inaktiverat fysiskt minne återlämnas till operativsystemet.

- Inaktiva mikrodatabaser har noll permanenta processer:

  Organisationer och databaser isoleras lättviktigt i ett enhetligt nyckelutrymme; inga separata processer eller fasta minnespoolar tilldelas inaktiva databaser, så att en enod kan bära en massiv mängd vilande databaser.

### Markant lägre lagringskostnad

- Erasure coding kombinerat med transparent komprimering:

  Erasure coding sparar först 50–58 % eller mer i hårddiskss utrymme jämfört med traditionell tripel replikering, och kombineras sedan med lagerad transparent komprimering via `mzstd` och LZ4 – det faktiska hårddiskss utrymmet för strukturerad och textdata kan sänkas till en fjärde- till en åttonde-del av traditionell okomprimerad tripel replikering.

- Undviker externa objektlagringss fakturor:

  Data lagras direkt på egna hårddiskar, vilket undviker kostnader för externa molnobjektlagringss anrop och utåtgående nätverkstrafik.

### Överskrida enstaka databasens gränser med problemfri horisontell skalning

- Lätt start, ingen databasmigration vid explosiv tillväxt:

  Till skillnad från lösningar där en enstaka databas är begränsad till 10 GB och enkel skrivnod, är AnyDBs underliggande arkitektur naturligt byggd på distribuerad shardlagring.

  Mikrodatabaser som skapas i fläng sträcks automatiskt över shards och noder vid trafikexplosion, utan att kräva stillestånd, databassplit eller migration mellan motorer.

- Bakgrundssammanfogning och onlinefrågor är åtskilda:

  Diskintensiv datakonsolidering och utrymmeåterhämtning kan skiljas av till en separat lågkostnadsmaskin, vilket garanterar stabil frågefördröjning vid hög parallellitet.

### En enhetlig plattform täcker hela stacken och sänker driftkostnaden

- Kasta bort sammansättning av flera externa tjänster:

  En enda image bär databas (inkl. vektor- och fulltextindexering), S3-objektlagring, samt efter behov aktiverade domännamnslösning, automatisk certifikatsökning, e-post, schemalagda uppgifter och serverlös funktionsruntime.

  Ingen längre upprepad konfiguration av nycklar i ett dussintal externa molntjänster – en enda organisation räcker för enhetlig auktorisering, kvotering och one-click-återhämtning.

- Native skyddskontroll och usage-baserad mätning:

  Fyrnivåig tidsgränsk, resurskvoter och realtidsmätning av användning täcker alla protokoll – både för att förhindra oroliga uppgifter och för att enkelt fakturera efter faktisk konsumtion.

## Ennodens utvecklingsguide

Den officiella imagen publiceras på [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`), tillhandahålls för Linux AMD64 och ARM64, byggd på privilegiarfree `distroless`.

Imagen innehåller servern `anydbd`, klienten `anydb` och standard enodkonfiguration. Vid start aktiveras automatiskt objektlagring, PostgreSQL, S3-gateway samt administrativa och monitoreringsgränssnitt.

### Starta med ett kommando

Dra ner imagen och starta en enodinstans med permanent volym, och ersätt lösenordet med ditt eget:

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

Standardexponerade lokala portar:

- `127.0.0.1:5432`: PostgreSQL-protokollet ingång, standard användarnamn och databasnamn är båda `anydb`.
- `127.0.0.1:9000`: S3-objektlagringens ingång, standard aktiverar SigV4-signaturverifiering.
- `127.0.0.1:9187`: Drift- och administrativ ingång, tillhandahåller `/livez` (levnadsprobe), `/healthz` (readinessprobe) och `/metrics` (monitoreringsmätningar).

Om data ska mountas direkt till en hostkatalog rekommenderas att skicka `--user` med matchande användare för att undvika att den privilegiarfree containern (standard UID `65532`) saknar tillräcklig skrivbehörighet:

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

### Kontrollera nodens hämtillstånd

Verifiera att noden är redo och granska utdata för mätvärden:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Du kan även köra den inbyggda diagnostikkommandot i avbildningen för att kontrollera PostgreSQL-protokollstacken:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Anslut till databasen och verifiera persistensen

Avbildningen medföljer klienten `anydb`, så du kan direkt skapa tabeller och utföra förfrågningar även om `psql` inte är installerat på värddatorn:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Om `psql` eller en PostgreSQL-drivrutin för valfritt språk är installerat lokalt, anslut direkt på standardvis:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Starta om containern och bekräfta att data har persistenserats till objektsegmentlagringen på lägre nivå:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Utforska hantering av flera organisationer och S3-gateway

Skapa en organisation med den inbyggda klienten och visa organisationslistan:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Kontrollera S3-gatewayporten på samma nod. Anonym åtkomst till rotvägen returnerar enligt S3-specifikationen `403 AccessDenied`, vilket visar att autentiseringskedjan är aktiv:

```sh
curl -i http://127.0.0.1:9000/
```

Efter att åtkomstnycklar har utfärdats för organisationen kan du rikta endpointen för valfritt S3-kompatibelt SDK eller kommandoradsverktyg mot `http://127.0.0.1:9000` för att läsa och skriva objekt inom samma instans.

### Orkestrera en lokal utvecklingsmiljö med Compose

För långvarig lokal utveckling rekommenderas `compose.yaml` för att hantera lösenord, datavolymer och hälsokontroller:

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

Starta och vänta tills hälsokontrollen godkänns:

```sh
docker compose up -d --wait
docker compose ps
```

Om du behöver en enkel orkestrering med lösenordsfri webbaserad konsol (pgAdmin 4, DbGate m.fl.) eller en inbyggd PostgreSQL-miljö för jämförelse kan du direkt använda det fristående [containerdepåeriet](https://github.com/anydb-run/docker) (inlandsspegel: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Handledning för klusterdriftsättning

Att gå från en enskild nod till ett kluster kräver varken att du byter avbildning eller introducerar externa koordineringskomponenter.

Förbered endast en [NestedText](https://nestedtext.org/)-konfigurationskatalog för varje värddator och montera den till `/etc/anydb` för att starta ett högtillgängligt kluster med tre noder, eller dela upp det vidare i en arkitektur med separerad beräkning och lagring.

### Planering av portar och nätverk

Förutom portarna som exponeras externt (`5432`, `9000`, `9187`) kommer QUIC-kommunikation mellan noder att använda tre på varandra följande UDP-portar från och med `peer_listen` (standard `9200` till `9202`).

Innan driftsättning, öppna denna grupp UDP-portar i klustrets interna brandvägg.

### Scenario 1: Symmetriskt högtillgängligt kluster med tre noder

Antag att de tre interna värdarna är `10.0.0.1` (nod 1), `10.0.0.2` (nod 2) respektive `10.0.0.3` (nod 3) och tillsammans bildar en konsensus med tre repliker och vittner samt en `2+1`-felkorrigerande kodad objekt-pool som tål att en nod går ner utan dataförlust eller tjänsteavbrott.

Skapa konfigurationskatalogen `./conf` på nod 1 och skriv följande fyra filer:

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

Använd samma katalog på nod 2 och nod 3, men ändra endast `node_id` och `peer_listen` i `node.nt` till `2` / `10.0.0.2:9200` respektive `3` / `10.0.0.3:9200`.

Montera lokala konfigurations- och datavolymer på de tre värdarna respektive starta containrarna i värddatorns nätverksläge:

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

När alla tre noderna har startat, verifiera nodernas beredskapsstatus och konsensusmedlemmarna:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Data som skrivs till någon nods port `5432` eller `9000` kommer automatiskt att persistenserats över noderna via shard-routing och objektskiktet. Affärssystemet kan ansluta en vanlig lager-4-lastbalanserare i frontenden för att erbjuda en enhetlig extern ingång.

### Scenario 2: Uppdelning i ett kluster med separerad lagring och beräkning enligt roller

När affärstrafiken fortsätter att öka kan du driftsätta stateful lagring och stateless beräkningsingångar separat så att varje lager kan skalas upp och ner oberoende.

- Fristående stateless protokollgateway (t.ex. nod 4 `10.0.0.4`):

  Inaktivera lokal lagring och konsensus i `node.nt` och behåll endast en ruttlista som pekar mot backend-klustret. Placera dessutom endast `pg.nt` eller `s3.nt` i konfigurationskatalogen.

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

- Fristående nod för asynkron kompaktering:

  Konfigurera `compact.nt` på en kostnadseffektiv maskin och kör `anydbd --roles compact` eller den fristående bakgrundstjänsten `anydb-compactd`.

  Flytta LSM-merge och skräpinsamling från noderna som hanterar onlineförfrågningar.

- Twåvägs-TLS-säkring mellan datacenter:

  När noder kommunicerar över det publika nätverket måste sektionen `tls` i `node.nt` konfigureras med kompletta `peer_ca_cert`, `peer_cert` och `peer_key` för att aktivera tvåvägsautentisering och kryptering av QUIC-kommunikation mellan noder.

- Rakt skrivande till NVMe på Linux bare metal:

  Produktionsnoder för lagring kan ange sökvägen till en rå blockenhet i `nvme_li`-sektionen i `obj.nt`.

  Vid första initialiseringen av en tom rådisk måste enhetens identitet explicit godkännas med `--roles obj --init-raw-cluster <32-siffrig hexadecimal klusteridentifierare> --init-raw-device <huvudenhetsnummer:underenhetsnummer:antal bytes>` för att undvika att data skrivs till systemdisken av misstag.

### Snabbreferens för konfigurationsalternativ

Beskrivning vanliga fält i `node.nt`:

- `node_id`: Nodens unika identifierare inom klustret.
- `worker_core_cnt`: Antalet arbetskärnor. Systemet binder en oberoende händelseloop till varje arbetskärna och reserverar dessutom infrastrukturkärnor för bakgrundsskräpinsamling och ändringsflöden.
- `pin_cpu_li`: En valfri lista över CPU-kärnor att binda till (t.ex. `1,2,3,4`), används för kärnisolering i produktionsmiljöer.
- `keyspace_prefix`: Det logiska prefix som delas av alla motorer för nyckelrymden.
- `data_dir`: Sökvägen där lokala objektsegment och katalogmetadata sparas på disk.
- `admin_listen`: Adressen där hälsokontroller, övervakningsmätvärden och administrationsgränssnitt lyssnar.
- `peer_listen`: Adressen där noder lyssnar på den interna QUIC-kanalen.
- `consensus`: Klusteridentifierare `cluster_id`, konsensusmedlemmar `consensus_peer_li`, seed-adresser `seed_li`, vittneslista `witness_li` samt det initiala antalet shardar `shard_count`.
- `tls`: Säkerhetskonfiguration för kommunikation mellan klienter och noder, inklusive `mode` (`disabled`, `allow`, `require`), `cert`, `key` samt `peer_ca_cert`, `peer_cert` och `peer_key` för tvåvägsautentisering mellan noder.
- Valfria rollfiler: I samma katalog kan `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` och `mail.nt` läggas till eller tas bort efter behov.

## Bygg från källkod

Om du vill anpassa binärfilens storlek efter roller eller delta i utvecklingen av kärnan kan du initiera och kompilera från rotkatalogen i huvuddepån:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Exempel på oberoende byggning med olika rollkombinationer:

```sh
# Bygg endast lagringsbasen (objekt, nyckel-värde, konsensus och kompaktering)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Bygg endast PostgreSQL- och S3-gateway
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Informationen om validering av arbetsytan i ett enda lager, körning av tester per modul samt offline-byggning finns i [Byggning och testning i ett enda lager](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Relaterade arkiv och vidare läsning

- [Officiella Docker Hub-avbilder](https://hub.docker.com/r/anydb/anydb): Förutbyggda avbilder för både Linux AMD64 och ARM64.
- [Kontainerorchestrering och utvecklingsmiljö med ett klick](https://github.com/anydb-run/docker): Orchestring för utveckling med en maskin eller två databaser, jämförelsemiljö med ren PostgreSQL samt webbaserad konsol.
- [Kompatibilitetstestsvit](https://atomgit.com/anydb/compat): Ände-till-ände-kompatibilitetsvalidering med verkliga drivrutiner och open source-applikationer.
- [Arbetsyta för prestandautvärdering](https://atomgit.com/anydb/bench): Benchmarktester med YCSB, TPC-H samt blandade belastningar för objektlagring.

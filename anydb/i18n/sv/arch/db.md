# Relationella databaslag

En distribuerad relationell databas, byggd ovanför lagringslagret, ursprungligt kompatibel med PostgreSQL, som kombinerar lättvikt på enstaka maskiner med möjlighet till horisontell skalning.

## Kompatibel med PostgreSQL

- Ursprunglig protokoll- och ekosystemkompatibilitet:

  Direkt kompatibel med PostgreSQL:s linje­protokoll – anslutning via `psql` och befintliga driv­rutiner i olika språk, utan att behöva omarbeta verksam­hetskod.

  Stödjer fullständiga transaktioner, fråge­optimering, online­schema­ändringar och logisk replikering; utöver att fungera som en fristående primär­databas kan man även abonnera på befintliga PostgreSQL­logiska replikering­strömmar för backup, läsläsning eller smidig migration.

- Inbyggda tillägg redo att använda direkt:

  Vi har skrivit om följande vanliga PostgreSQL­ tillägg i Rust och inbett dem direkt i motor­ern, så att externa dynamiska bibliotek inte behöver installeras – kör `CREATE EXTENSION` för att aktivera:

  - [pgvector](https://github.com/pgvector/pgvector): Vektor­lagring och likhets­retrieval, används för agent­minne och semantisk sökning.
  - [pg_cron](https://github.com/citusdata/pg_cron): Inbyggda schemalagda uppgifter i databasen, utför SQL periodiskt med standard Cron­syntax.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Text­baserad oexakt matchning och likhets­retrieval baserad på tri­grammar.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Vanliga krypterings­- och dekrypterings­funktioner, bl.a. hash, kryptering och lösen­ordssamman­fattningar.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Genererar globalt unika identifierare (UUID) i flera standard­format.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Sträng­typ som ignorerar stor­/liten bokstav, används ofta för e-post­adresser och användar­namn.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Tar bort accent­tecken i text på språk med diakritiska tecken, under­lättar enhetlig sökning.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Beräknar edita­stånd och uttals­likhet mellan strängar.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Lagrar lätta nyckel­-värde­par­konfigurationer i en enda kolumn.

  Dessutom stöder motorern ursprungligen fulltext­sökning på kinesiska och flera språk, samt till­handahåller ett ursprungligt C­tilläggs­kompatibilitets­lager där externa PostgreSQL­-tillägg kan laddas efter behov.

## Nyckel­-värde­motor byggd på objekt­lager

- Distribuerad motor riktad mot objekt­lager (se [SlateDB](https://github.com/slatedb/slatedb)):

  Traditionella databaser skriver tabeller och indexer direkt som en uppsättning lokala filer, begränsade av enstaka maskinens kapacitet och antal fil­handtag.

  AnyDB, med anledning av [SlateDB](https://github.com/slatedb/slatedb) förslag, bygger en distribuerad LSM­-motor direkt ovanför objekt­lager­: skrift­ar registreras först i en pre­write­-logg, och när data har skrivits till media bildas immutabla sorterade data­filer och versions­manifest som allt sparas i objekt­lager­.

  Jämfört med traditionella tre­replikater­-distribuerade databaser (där data lagras i tre replikater som var för sig utför över­lappande samman­fogning) får man genom att bygga direkt på objekt­lager­ naturligt tillgång till fel­korrigerande koder och genom­skinlig komprimering, vilket sparar mer än hälften av disk­utrymmet och eliminerar den extra skrivning och beräknings­resurs som annars behövs för replikater­baserad samman­fogning.

  Bakgrundssamman­fogning av data­filer och skräp­samling behöver bara utföras en gång och kan delegeras till den separata processen `anydb-compactd`, installerad på billiga maskiner för asynkron hantering, utan att konkurrera om CPU­- och disk­band­bredd med online­frågor.

- Fusion av objekt­lager­ och databas­motor, utan avseende på fjärr­anropskostnad:

  Vanliga »databas + moln­objekt­lager«­lösningar på marknaden kräver vid varje logg­skrift till media eller hämtning av kall data att ett HTTPS­-anrop görs till extern S3­tjänst, via DNS­upplösning, krypterings­handskak, signatur­autenti­cering och gateway­videresättning. En enskild förfrågan tar normalt 10–50 ms och långsvansen ofta 50–150 ms eller längre; skrift med hög frekvens ger även en märkbar API­avgiftsfaktura.

  AnyDB integrerar objekt­lager­ och databas­motor i ett enda system och kringgår helt den externa S3­gateway­kedjan:

  På enstaka maskiner eller noder där lagring och beräkning är samlo­kalis­erade anropar databas­motorn direkt objekt­lager­ i samma process, utan nät­verks­serialisering­skostnad, med direkt lokal NVMe­-läsning/skriftning. En förfrågan tar i storleks­ordningen 0,1–0,5 ms.

  I fler­nodsklytor, även för läsning/skriftning mellan maskiner, kommunicerar noder via lätta QUIC­-binära lång­anslutningar (intranet: standard direkt­över­föring utan kryptering med CRC32C­-verifiering; publika nät­verk: inbördes TLS­-krypterad autenti­cering efter behov). LAN­-förfrågan tar normalt 0,5–2 ms.

  Samman­lagt uppskattat: jämfört med arkitektur med extern moln­objekt­lager­ kan AnyDB sänka fördröjningen med 10–50 gånger på de två centrala ställena – synkron logg­skrift till media och kall­fråge­hämtning (från tiotals ms till sub­millise­kunder eller 1–2 ms) – och helt undvika per­anrops­avgifter för extern objekt­lager­.

  I 8 kärnors YCSB­benchmarking mättes slut­lokal SQL­punkt­läsning med median­fördröjning ca 0,13 ms och läs/skrift­blandad last med median­fördröjning ca 0,86 ms, vilket i helhet ger respons nära en lokal­databas.

## Tvåstegad hybrid­cache och kall­läsning efter behov

- Tvåstegad hybrid­cache i minne och lokal disk (se [foyer](https://github.com/foyer-rs/foyer)):

  För att få både objekt­lager­ låga kostnader och obegränsad kapacitet samt lokal­databas­liknande låg fördröjning har motorern, med anledning av [foyer](https://github.com/foyer-rs/foyer), implementerat en låsfri tvåstegad hybrid­cache per kärna.

  Första nivån använder `S3-FIFO`­-cache i minnet, andra nivån använder lokal NVMe­-cache. En frekvens­filter släpper endast upprep­at åtkomst­heta data­block till disk, för att förhindra att enstaka stora tabell­skanningar töjer den varma cachen.

  Parallella backfill­anrop för samma data­block fus­joneras automatiskt och av­dubblas, vilket förhindrar cache­genombrott vid heta punkter som missar cachen.

- Fin­kornig kall­läsning efter behov:

  När en kall­fråga missar cachen behövs inte hela datafilen hämtas.

  Punkt­läsningar hämtar exakta intervall med standard­block på 16 KB (inställbart till 4–64 KB). Vid första läsning av en kall­filens fots­del hämtas indexer och filter på en gång i 64 KB­-block.

  Intervall­skanningar fus­jonerar automatiskt intilliggande block till sekventiella läsningar på upp till 1 MB, vilket balanserar kall­start­fördröjning och sekventiell genom­strömning.

## Tillstånds­fria beräkningar och beståndsgaranti

- Beräkningslagret är tillståndslöst – skalning upp eller ner när som helst utan belastning vid driftstopp:

  SQL-gatewayn som hanterar anslutningar och frågeexekvering är helt tillståndslös och lagrar ingen persistent data lokalt; noder kan till- eller minsas efter trafik i realtid.

  Nyckel-värde-beräkningsnoder som hanterar shard-läs och -skrivningar förlitar sig lika lite på lokal disk för att lagra auktoritativ data: minnesbaserad skrivbuffert och två-nivåcache är enbart accelereringslager som kan kassas när som helst. Noden serverar shard enbart genom exklusiva rättigheter med lease.

  Oavsett om en beräkningsnod drabbas av oväntat strömavbrott, killas eller tas ur drift, krävs inga manuella räddningsåtgärder eller kopiering av lokal disk.

  När den äldre nodens lease uppgår (standard 15 sekunder, konfigurerbart efter behov) eller efter frivilligt driftstopp och överlämning, tar andra noder i clustret automatiskt över sharden: först atomicinkrementeras epoch-numret i objektlagret för att upprätta en spärre, vilket direkt avvisar eventuella fördröjda skrivningar från den äldre noden och förhindrar split-brain; sedan läses senaste manifestet från objektlagret och loggmoln som ej är persisterade återuppspelas, varigenom tjänsten snabbt återställs.

- Persistensgaranti (nolldataförlust för commitade transaktioner):

  Alla transaktionscommits i relationella databaser – oavsett om de avser en enskild shard eller flera shards – tvingas genom den synkrona gruppcommit-sleden: prewrite-loggar från parallella transaktioner sammanfogas i batchar och måste skrivas persistent till objektlagret och bekräftas innan commitlyckan returneras till klienten.

  I flernodskluster persisteras loggar via underliggande flernodspersistens; så länge klienten mottar ett lyckat `COMMIT`, går commitade data aldrig förlorade (nolldataförlust) även om beräkningsnoden strömsätts av nästa millisekund. Ocommitade transaktioner återskrivs automatiskt efter driftåterhämtning.

  Den underliggande nyckel-värde-motorn erbjuder även ett valfritt läge för asynkron batch-flush, avsett för cache-scenarier som tolererar mycket korta fönster med dataförlust och strävar efter maximal genomströmning. Standard SQL-transaktioner garanteras per default strikt synkron persistens.

## Implementering av distribuerade transaktioner

- Ingen central tidstjänst och flerversionssnärskott:

  AnyDB förlitar sig inte på en fristående central tidsserver, vilket undviker en central single point of failure samt onödiga rundor för att hämta tidsstämplar mellan noder.

  Varje nod använder hybrid logical clock (HLC) för att generera globalt monoton växande versions-ID. All data lagras multiversionerat med nyckel plus tidsstämpel. Läs förfrågningar läser direkt motsvarande snapshotversion; läs och skriv blockeras inte varandra.

- Lokal skrivbuffert och lätta checkpoint:

  Ändringar under transaktionsutförande cachas först i en lokal overlay och förorenar inte underliggande lagring innan commit.

  Nestade `SAVEPOINT` och delvis rollback drar endast tillbaka nycklarna som den specifika deltransaktionen själv modifierat; overhead skalar proportionellt med deltransaktionens ändringsvolym, lämpat för komplex affärslogik och felhantering.

- Snabb spår utan koordination för enstaka shard:

  Absolut majoriteten av transaktioner i enstaka databaser eller shards behöver inte starta en komplex two-phase commit.

  Vid commit, om alla ändringar faller inom samma shard, verifierar motorn seriellt skrivkonflikter och förutsättningar direkt inom sharden. En enda synkron gruppcommit skriver till loggen och gäller atomärt – inga extra transaktionsstatusposter och ingen koordination mellan noder.

- Two-phase commit på begäran över flera shards:

  När en transaktion samtidigt ändrar flera shards, uppgraderas den automatiskt till two-phase commit med primärnyckeln som den enda atomära commitpunkten:

  Fas ett (prep): Samtidskrivning av persistent intent lock (som registrerar primärnyckelns position och utgångstid) samt hängande poster till alla inblandade shards med synkron persistens; om någon shard upptäcker en konflikt, avbryts genast och intent lock rensas.

  Fas två (atomär commit av primärnyckel): Commitstatus och committidsstämpel skrivs till sharden som innehåller primärnyckeln med synkron persistens. När detta steg lyckas, gäller hela den distribuerade transaktionen atomärt; även om koordineringsnoden kraschar vid den punkten, kommer senare förfrågningar som stöter på kvarvarande intent lock automatiskt att kontrollera primärnyckelns status och antingen fortsätta commit eller rensa utgångna lås.

  Fas tre (aktivering i sekundära shards): Samtidsomvandling av intent lock i de övriga inblandade shards till officiella dataversioner och rensning av låsposter.

- Fullständiga isolationsnivåer och pessimistiska row lock:

  Inbyggt stöd för PostgreSQL-standardens `READ COMMITTED` (standard, varje påställning läser senaste commitade snapshot), `REPEATABLE READ` (transaktionsnivå snapshotisolation) samt distribuerad `SERIALIZABLE` (vid commit verifieras läsmängd och predikat-epoch, vilket förhindrar write skew).

  Stödjer även `SELECT ... FOR UPDATE` och `FOR SHARE` som pessimistiska row lock; uppdateringar av starkt kontesterade heta rader köas direkt med lås, vilket undviker onödig optimistisk retry-loop.

## Obegränsat antal databaser och tabeller

I native PostgreSQL kräver varje ny databas eller tabell att nya kataloger, flera fysiska filer och systemkataloger skapas i filsystemet, vilket förbrukar flera MB diskutrymme samt betydande ständig minnesanvändning och filhandtag. Vid tiotusentals objekt kan noderna dras ner.

I AnyDB är varje organisation, databas och tabell enbart en lättsam numrerad prefix i ett enhetligt ordnat nyckelrum. All raddata, index och systemkataloger lagras med enhetlig nyckel-värde-kodning.

Att skapa databaser och tabeller genererar inga fysiska filer, tilldelar inga separata processer eller fasta minnespooler: en ny tom organisation eller databas lägger endast till cirka 1 KB metadata på disken; en ny tom tabell lägger till några hundra byte tabellstrukturmetadata.

Metadata och datablocker vid körtid laddas efter behov och töms automatiskt när de inte används. Även om clustret innehåller flera miljoner databaser och tabeller som skapats av AI-agenter och sedan legat i långtidssömn, är minnesfootprinten nästan noll utan förfrågningar, svar sker omedelbart när det kommer trafik, och vid spetslast skalar samma underliggande shardingmekanism automatiskt horisontellt.

## Framtida planering

Framöver utökas stödet för Valkey-, MariaDB- och Oracle-protokoll på samma plattform.

Detta handlar inte om att enkelt stoppa in flera databaser i samma process, utan bygger på underliggande decoupling:

- Protokoll och lagring/exekvering är decoupled:

  Objektlagring, distribuerad transaktions nyckel-värde, index, fulltextsökning samt generell SQL-query-planering och exekverare är alla decoupled från specifika databaslinje-protokoll.

  För att ansluta ett nytt databasprotokoll krävs enbart att den motsvarande nätverksprotokoll- och syntaxdialekttillämpningen implementeras; den beprövade lagrings- och exekveringskärnan återanvänds direkt.

- Enhetlig multi-tenant och nyckelrumisolering:

  Nätverkslyssning, organisationsisolering, behörighetskontroll och realtidsmätning av resursanvändning är abstraherade efter motortyp redan från designfasen; olika protokoll lagrar data med separata nyckelrumsprefix och påverkar varandra inte.

  När flera databasprotokoll aktiveras i framtiden krävs enbart underhåll av samma lagringskluster och driftsystem; inga separata installationer eller backups krävs för respektive databas.

## Nästa steg

- [Funktionskörning och extensionstjänster](./runtime.md): Läs om serverless-funktioner i samma process, schemalagda uppgifter och webbbackend-infrastruktur.
- [PostgreSQL-provisioner och behörighet](../pg/provision.md): Skapa organisationer, databaser, roller och aktivera inbyggda extensioner.
- [Anslutning och daglig användning](../pg/usage.md): Använda `psql`, språkdrivers, vectorsökning, schemalagda uppgifter och fakturafrågeställning.
- [Produktionskluster](../deploy/cluster.md): Installera ett tre-nodigt high-availability-kluster eller ett kluster med separat lagring och beräkning.

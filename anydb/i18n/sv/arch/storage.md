# Objektlager

Objektlagret är systemets permanenta lagringsgrund. Designen är peer-to-peer, och noder bygger konsensus utan externa tjänster. Data lagras med erasureskodning och hierarkisk transparent komprimering, och systemet stöder online-dynamisk skalning utan driftstopp.

## Kompatibel med S3-protokollet

- Standardgränssnitt redo att använda direkt:

  Native S3-kompatibel utåt, med stöd för signert autentisering, delad uppladdning, versionshantering, serverbaserad kryptering, åtkomstpolicys, CORS-konfiguration och automatisk livscykelbaserad rensning.

  Existerande S3-klienter och verktyg på olika språk kan anslutas direkt utan ändringar.

- Optimering för både små och stora objekt:

  Små objekt paketas automatiskt innan skrivning för att undvika att enormt många småfiler tar ut indexet. Stora objekt hanteras med strömvis läsning och skrivning, utan att hela filen cachas i minnet.

  Behållare och objektmetadata återanvänder det distribuerade nyckel-värde-lagret, medan faktiska datablock skrivs direkt till objektlagret.

## Erasureskodningslagring

- Flexibel konfiguration efter klusterstorlek:

  Erasureskodning delar datan i `K` datablock, beräknar sedan `M` verifieringsblock – totalt `K+M` fragment som lagras fördelat på olika noder eller hårddiskar.

  Oavsett om det är datablock eller verifieringsblock som skadas kan den ursprungliga datan fullständigt rekonstrueras från vilka som helst `K` kvarvarande fragment, så länge inte fler än `M` fragment skadas samtidigt.

  Till exempel: `2+1` ger 3 fragment totalt – om ett går förlorat kan de två kvarvarande återställa datan; `4+2` ger 6 fragment – även om två skadas samtidigt kan datan fullständigt återställas.

  Standard för enstaka nod är direktinskrivning (`1+0`) utan extra redundans.

  Ju fler noder i klustret, desto mer kan verifieringsblocken fördelas över datablocken, vilket sänkar kostnaden per enhet effektiv lagring.

  Ett litet 3-nodskluster kan konfigureras som `2+1`, vilket kräver bara 1,5 ggr utrymme – 50 % mindre hårddisk än tre replikor. Vid sex eller fler diskar kan `4+2` användas, vilket vid samma 1,5 ggr utrymme tål två diskfel samtidigt. Större kluster med tio eller fler diskar kan konfigureras som `8+2` eller `16+4`, vilket kräver endast 1,25 ggr utrymme – mer än 58 % mindre hårddisk än tre replikor.

- Hoppa över långsamma diskar och parallell läsning:

  Systemet följer i realtid varje hårddisks hälsotillstånd och hoppar automatiskt över långsamma eller defekta diskar.

  Vid läsning hämtas data parallellt från flera diskar. Så snart `K` fragment samlats in kan den fullständiga datan omedelbart återställas, utan att en enskild långsam disk fördröjer hela responsen.

- Bakgrundsläkning med automatisk avvikande:

  I bakgrunden utförs regelbundna kontroller och reparationer av skadade eller saknade datafragment.

  När hög aktivitet i live-läsning/skrivning detekteras saktar läkningsjobbet ner automatiskt och avser, utan att stjäla bandbredd från affärsflödet.

## Hierarkisk transparent komprimering

- Komprimering efter temperaturlager:

  Underlagslagret integrerar `mzstd` (Zstandard) och LZ4, båda implementerade i ren Rust.

  Heta data komprimeras med extremt hög hastighet för låg latens. Varm och kall data använder `mzstd` med hög komprimeringsgrad och stöd för delade ordböcker. För vanliga datatyper som databasposter, JSON, loggar och text sparas i regel ytterligare 50–75 % utrymme.

- Automatiskt hoppa över okomprimerbar data:

  Identifierar automatiskt redan komprimerade format som JPEG, PNG, WebP, MP4, GZIP samt krypterad data med hög entropi. Om datan inte kan komprimeras skrivs den direkt till disk utan onödig CPU-användning. Även när komprimeringsvinsten är minimal sparas originaldatan automatiskt.

- Kombinerad kostnadsreduktion:

  Erasureskodning i kombination med transparent komprimering reducerar hårddiskåtgång för vanlig text och strukturerad data till en fjärde–en åtende del jämfört med konventionell ockomprimerad tredubblering.

## Online-dynamisk skalning och snygg nedstängning

- Online-uppgradering av nya pooler (t.ex. `2+1` till `8+2`):

  Existerande lagringspools `K+M`-konfiguration är låst på disk. Skalning kräver ingen omräkning eller omskrivning av befintliga diskar.

  När klustret utökas från liten skala är det tillräckligt att lägga in nya maskiner som en ny pool med bredare, mer utrymmeeffektiv ratio (t.ex. `8+2`). Efter systemets förkontroll att alla nya noder är online, antalet diskar stämmer och det saknas adresskonflikter, aktiveras poolen atomärt – helt utan driftstopp.

  Varje nod lyssnar i bakgrunden på ändringar i clustertopologin. När noder läggs till, tas bort eller byter adress uppdateras anslutningarna dynamiskt – ingen tjänstart krävs.

- Viktbaserad styrning av ny data:

  Varje pool har oberoende inställbar skrivvikt. När en ny pool är online kan vikten höjas så att ny data automatiskt strömmar till den mer utrymmeeffektiva poolen, medan befintlig data kvarstår i den ursprungliga poolen och kan läsas som vanligt.

- Hastighetsbegränsad utmatning och säker nedläggning av gamla pooler:

  När en gammal `2+1`-pool ska nedläggas eller äldre maskiner tas ur drift sätts poolens vikt till 0 och den går in i utmatningsläge.

  I bakgrunden flyttas gammal data till den nya poolen med hastighetsbegränsning. Stöd för återupptagning från avbrott och innehållsvalidering ingår. Efter att indexen har växlas tas den gamla datan bort. Samtidsskrivningar undviks automatiskt. När utmatningen är klar kan den gamla poolen säkert nedläggas och äldre maskiner återställas.

## Konsensusprotokoll och konsistent routning

- QuePaxa-witnesskonsensus:

  Baserat på egenutvecklad [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) för hantering av klustermedlemskap, fragmenttillhörighet och primär/standby-omläggning – utan beroende av ett separat metadatacluster.

  Under normala förhållanden krävs en enda nätverks-RTT för att bekräfta ett commit. Vid nätverksfluktuationer eller nodfel växlas konsensus automatiskt till ett konvergent läge för att undvika split-brain.

- MementoHash-konsistent routning:

  Baserat på [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) mappas fragment jämnt över noder utan behov av tunga virtuella nodringar.

  När noder läggs till eller tas bort flyttas endast den lilla del av datan som påverkas, vilket undviker att skalning utlöser en massiva dataflyttning i hela nätverket.

## Lokala kataloger och direktinskrivning till Linux-rådiskar

Utveckling och lätta deploymentar läser och skriver direkt i lokala kataloger – redo att använda direkt.

Linux-produktionskluster kan ta direkt över råa hårddiskar, vilket kringgår filsystemet och minskar onödig overhead.

## Nästa steg

- [Relationell databaslager](./db.md): Lär dig den distribuerade nyckel-värde-motorn som bygger ovanpå objektlagret, tvånivåscachén och den PostgreSQL-kompatibla implementationen.
- [Aktivering och deploy av objektlagring](../storage/provision.md): Konfigurera lagringspooler och åtkomstnycklar.
- [Läs/skriv och klientanslutning](../storage/usage.md): Använd AWS CLI och SDK:er för att läsa och skriva objekt.
- [Online-skalning och drift](../storage/ops.md): Förkontroller, anslutning av nya pooler, viktbaserad styrning och utmatning av gamla pooler.
- [Referens för konfigurationsfiler](../deploy/config.md): Se den fullständiga dokumentationen för konfigurationselement i `obj.nt` och `s3.nt`.

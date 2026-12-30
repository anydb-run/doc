<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Kliknite a vyskúšajte distribuovanú databázu AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

V ére umelej inteligencie sa hlavnými používateľmi databáz stávajú agenty, nie ľudia.

Jedna konverzácia, jedna úloha, jedno vygenerovanie aplikácie – databázy sa vytvárajú kedykoľvek a kdekoľvek a neustále rastú.

Tento nový model nekonečných databáz priamo preráža architektúru tradičných databáz:

- Neúnosné objemy mikrodatabáz:

  Tradičné databázy priraďujú procesy, zdieľanú pamäť a pooly pripojení podľa inštancií – aj bežiaci naprázdno zabierajú veľa pamäte.

  Pred nekonečným množstvom mikrodatabáz, ktoré sa kedykoľvek vytvárajú a dlhodobo spia, sa hardvér ani faktúry nedajú vyrovnať.

- Vysoká zložitosť prevádzky:

  So znižovanými nákladmi na vývoj sa „jedno vetou postaviť web“ stáva bežnou praxou.

  Zriaďovanie prostredí a nastavovanie kľúčov pre agentov sa stáva novou prevádzkovou nákladovkou.

  Databázy, objektové úložisko, domény, certifikáty, e-maily, plánované úlohy – a tak ďalej a ďalej.

  Každá služba pôsobí vlastným smerom, náklady na údržbu sú vysoké.

- Obmedzená škálovateľnosť:

  Riešenia typu [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) sú postavené na SQLite a objektovej pamäti – hoci štartujú ľahko, kapacita jednej databázy je stropovaná na 10 GB a zápis je viazaný na sériový jednobodový kanál.

  Stačí, aby hociktorá ľahko vytvorená aplikácia zaznamenala prudký nárast premávky a dát, a hneď narazí na architektonickú stropnú hranicu kapacity aj prechodového výkonu.

Nová éra vyžaduje novú architektúru.

AnyDB bol stvorený práve pre to – postavený od nuly v jazyku Rust.

## Technická architektúra

AnyDB = objektové úložisko + databáza + serverless runtime pre funkcie + plánované úlohy + e-mailový server + automatizované vyžiadanie certifikátov + riešenie domén + …

### Vrstva objektovej pamäte

Vrstva objektovej pamäte tvorí perzistentný základ celého systému. Postavená je na dizajne rovesných uzlov – dohodu dosiahne bez závislosti od externých služieb. Dáta sa ukladajú na základe korekčných kódov a vrstvovej transparentnej kompresie, pričom systém podporuje online horúce škálovanie bez výpadkov.

#### Kompatibilita so protokolom S3

- Štandardné rozhrania fungujú hneď po zapojení:

  Externé rozhranie je natívne kompatibilné s protokolom S3; podporuje signovanú autentifikáciu, nahrávanie v dielcoch, správu verzií, šifrovanie na strane servera, pravidlá prístupu, cross-origin nastavenia a automatické vypršanie životného cyklu.

  Existujúce S3 klienti a nástroje v rôznych jazykoch sa dajú pripojiť bez akýchkoľvek úprav.

- Optimalizácia pre veľké aj malé objekty:

  Malé objekty sa pred zápisom automaticky balíčkujú a zlučujú, čím sa predíde preťaženiu indexu obrovským množstvom malých súborov; veľké objekty sa čítajú a zapisujú prúdovo, bez držania celého súboru v pamäti.

  Metaúdaje bucketov a objektov využívajú rozloženú vrstvu kľúč-hodnota; skutočné dátové bloky sa zapisujú priamo do vrstvy objektovej pamäte.

#### Úložisko s korekčnými kódmi

- Flexibilné nastavenie podľa veľkosti klastra:

  Korekčný kód rozdelí dáta na `K` dátových blokov a vyčísli `M` kontrolných blokov – spolu `K+M` segmentov rozložených na rôznych uzloch alebo diskoch.

  Nezavisle na to, či je poškodený dátový alebo kontrolný blok, stačí, aby zároveň zlyhalo najviac `M` segmentov – z ľubovoľných zvyšných `K` segmentov sa dá úplne rekonštruovať pôvodné dáto.

  Napríklad `2+1` znamená 3 segmenty – ak zlyhá ľubovoľný 1, zvyšné 2 stačia na obnovu; `4+2` znamená 6 segmentov – aj súčasné zlyhanie ľubovoľných 2 umožňuje kompletnú obnovu.

  Na samostatnom uzle je výchozí režim priamy zápis (`1+0`) s nulovou dodatočnou redundanciou.

  Čím viac uzlov má klastér, tým viac dátových blokov dokáže obslúžiť kontrolnými blokmi a cena za jednotku efektívneho úložiska je nižšia.

  Malý klastér s 3 uzlami môže používať `2+1` – vyžaduje len 1,5-násobok priestoru a oproti trom kópiám ušetrí 50 % diskov. Pri 6 a viac diskoch sa dá nastaviť `4+2` – pri rovnakom 1,5-násobku priestoru zvládne súčasné zlyhanie dvoch diskov. Veľký klastér s 10 a viac diskmi podporuje `8+2` alebo `16+4` – stačí 1,25-násobok priestoru, čo oproti trom kópiám ušetrí viac ako 58 % diskov.

- Preskakovanie pomalých diskov a súbežné čítanie:

  Systém v reálnom čase sleduje stav každého disku a pomalý alebo zlyhávajúci disk automaticky preskočí.

  Pri čítaní sa z viacerých diskov číta súbežne; stačí, keď sa zhromaždí `K` segmentov, a celkové dáta sa okamžite zostavia – jeden pomalý disk nebrzdí celkovú odozvu.

- Samoobnova v pozadí a automatické ustúpenie:

  Systém pravidelne v pozadí kontroluje a opravuje poškodené alebo chýbajúce dátové segmenty.

  Ak zistí, že bežiaci čítanie a zápis sú preťažené, samoobnova sa automaticky spomalí a ustúpi – nekradne šírku zamerania bežnej prevádzky.

#### Vrstvová transparentná kompresia

- Kompresia rozlíšená podľa teploty dát:

  Na spodnej vrstve sú integrované `mzstd` (Zstandard) aj LZ4 – obidve v čistom Ruste.

  Teplé dáta sa komprimujú maximálnou rýchlosťou pre nízku latenciu; teplé a chladné dáta prechádzajú vysoko kompresným `mzstd` s podporou zdieľaného slovníka. Pri bežných dátach – databázové záznamy, JSON, logy, text – sa zvyčajne ešte ušetrí 50 až 75 % priestoru.

- Automatické preskakovanie nekomprimovateľných dát:

  Systém automaticky rozpozná už komprimované formáty – JPEG, PNG, WebP, MP4, GZIP – aj šifrované a vysokentropické dáta. Ak sa nedajú komprimovať, uloží sa ich v pôvodnom tvare bez plýtvania CPU; ak je úspora zanedbateľná, uloží sa pôvodný text.

- Kumulatívne zníženie nákladov:

  Kombinácia korekčných kódov a transparentnej kompresie dokáže oproti tradičnému nekomprimovanému trojnásobnému kópiu zníšiť obsadenosť diskov bežného textu aj štrukturovaných dát na štvrtinu až osminu pôvodnej hodnoty.

#### Online horúce škálovanie a elegantné vyradenie

- Online zvýšenie nového poolu (napr. z `2+1` na `8+2`):

  Parameter `K+M` existujúcich úložiskových poolov zostáva na diskoch zamknutý – pri škálovaní nie je potrebné zahodiť staré disky a prepočítavať dáta.

  Po zväčšení klastra z malej konfigurácie stačí nové stroje zapojiť do nového poolu s pomerom šetriacim priestor (napr. `8+2`). Systém predtým overí, či sú všetky nové uzly online, počet diskov sedí a adresy nekonfliktné – potom sa pool atomicky spustí, bez výpadku služieb.

  Každý uzel v pozadí neustále sleduje zmeny topológie klastra; pri pridaní, odstránení alebo zmene adresy uzla sa pripojenia automaticky horúco obnovia – bez reštartu služieb.

- Presmerovanie nových dát podľa váh:

  Váhu zápisu je možné nezávisle nastavovať pre každý pool. Po spustení nového poolu sa jeho váha zvýši a nové dáta sa automaticky presmerujú do nového, priestorovo úspornejšieho poolu; staré dáta zostávajú v pôvodnom pooli a čítajú sa bez problémov.

- Limitovaná prázdnenie a bezpečné vyradenie starého poolu:

  Ak je potrebné vyradiť starý `2+1` pool alebo odstrániť staré stroje, nastaví sa váha starého poolu na 0 a prejde do režimu prázdnenia.

  V pozadí sa staré dáta s limitovanou rýchlosťou premiestňujú do nového poolu, s podporou nadviazania prerušenej transferu a overením obsahu; po prepínaní indexu sa staré dáta odstránia. Pri súbežnom zápise sa premiestňovanie automaticky ustúpi – akonáhľon je pool prázdny, možno ho bezpečne vyradiť alebo staré stroje recyklovať.

#### Konsenzusný protokol a konzistentné smerovanie

- QuePaxa – konsenzus svedkov:

  Na základe vlastného [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) spravuje členov klastra, priradenie segmentov a prepínanie aktívno-rezervného režimu – bez potreby samostatného metadata clusteru.

  V bežnom režime stačí jeden sieťový prechod na potvrdenie zápisu; pri sieťových výkyvoch alebo poruche uzla sa automaticky aktivuje konvergentné prepínanie, čím sa predíde rozštiepeniu.

- MementoHash – konzistentné smerovanie:

  Na základe [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) sa segmenty rovnomerne mapujú na jednotlivé uzly – bez potreby udržiavať ťažké kolo virtuálnych uzlov.

  Pridanie alebo vypnutie uzla presunie iba malú časť ovplyvnených dát – škálovanie tak nenúti celoklastrové presúvanie dát.

#### Lokálne adresáre a priamy zápis na holý disk v Linuxe

Pre vývoj a ľahké nasadenie sa priamo číta a zapisuje do lokálneho adresára – hneď pripravené na použitie.

Produkčné klasterové prostredia Linuxu môžu priamo prevziať holé disky, čím obídu súborový systém a znížia dodatočnú záťaž.

### Vrstva relačnej databázy

Nad vrstvou objektového úložiska vytvárame distribuovanú relačnú databázu s natívnou kompatibilitou s PostgreSQL, ktorá spája ľahkosť samostatného uzla so schopnosťou horizontálneho škálovania.

#### Kompatibilita s PostgreSQL

- Natívna kompatibilita protokolu a ekosystému:

  Priamo podporuje lineárny protokol PostgreSQL a umožňuje bezproblémovo sa pripájať pomocou `psql` aj existujúcich ovládačov v rôznych programovacích jazykoch, bez potreby úprav aplikačného kódu.

  Podporuje úplné transakcie, optimalizáciu dotazov, online úpravu tabuĺok a logickú replikáciu; okrem prevádzky ako samostatná primárna databáza sa môže tiež odberať zo existujúceho prúdu logického replikovania PostgreSQL na účel zálohovania, odbremenenia čítania alebo plynulého presunu.

- Vstavané doplnky pripravené na okamžité použitie:

  Nasledujúce bežné doplnky PostgreSQL sme nanovo napísali v Ruste a priamo integrovali do enginu. Nie je potrebné inštalovať žiadne externé dynamické knižnice; stačí spustiť `CREATE EXTENSION` a doplnok sa aktivuje:

  - [pgvector](https://github.com/pgvector/pgvector): Ukladanie vektorov a vyhľadávanie podobnosti, využívané na pamäť agentov a sémantické vyhľadávanie.
  - [pg_cron](https://github.com/citusdata/pg_cron): Vstavané plánované úlohy databázy, ktoré pomocou štandardnej syntaxe Cron pravidelne vykonávajú SQL príkazy.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Neprísné textové porovnávanie a vyhľadávanie podobnosti založené na trigramoch.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Bežné funkcie šifrovania a dešifrovania vrátane hashovania, kryptografických digestov a šifrovania.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Generovanie globálne jedinečných identifikátorov UUID v rôznych štandardných formátoch.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Typ reťazca ignorujúci veľkosť písmen, bežne používaný pre e-mailové adresy a používateľské mená.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Odstraňovanie diakritických znamienok z viacerých jazykov, čo uľahčuje jednotné vyhľadávanie.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Výpočet editačnej vzdialenosti a podobnosti výslovnosti reťazcov.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Ukladanie ľahkých zberiek dvojíc kľúč–hodnota do jediného stĺpca.

  Okrem toho engin natívne podporuje full-textové vyhľadávanie v čínštine aj v ďalších jazykoch a poskytuje natívnu vrstvu kompatibility pre rozšírenia v C, takže externé doplnky PostgreSQL možno načítať podľa potreby.

#### Engine kľúč–hodnota postavený na objektovom úložisku

- Distribuovaný engin určený pre objektové úložiská (pozri [SlateDB](https://github.com/slatedb/slatedb)):

  Tradičné databázy zapisujú tabuľky a indexy priamo do množiny lokálnych súborov, takže ich kapacita je obmedzená výkonom jedného stroja a dostupným počtom deskriptorov súborov.

  AnyDB vychádza z konceptu [SlateDB](https://github.com/slatedb/slatedb) a umiestňuje distribuovaný LSM engine priamo nad vrstvu objektového úložiska: zápisy sa najprv zaznamenávajú do protokolu predbežného zápisu, po zadaní na disk vznikajú nemenné usporiadané dátové súbory a zoznam verzií, pričom všetky údaje sa uskladňujú v objektovom úložisku.

  V porovnaní s tradičnými distribuovanými databázami so tromi replikami (údaje sú uložené v troch kopiách, pričom každá replika samostatne a opakovane spája), engin umiestnený priamo na objektovom úložisku prirodzene zdedia výhody kódu odstraňovania chýb a transparentnej kompresie. Diskový priestor tak ušetrí viac než polovicu a zároveň eliminuje zbytočné zápisové a výpočtové straty spôsobené opakovaným spájaním viacerých replík.

  Zlučovanie dátových súborov v pozadí a odstraňovanie nepotrebných údajov sa vykonáva iba raz a ich spracovanie možno odovzdať samostatnému procesu `anydb-compactd` nasadenému na lacných strojoch, ktorý sa asynchrónne dokončí bez toho, aby obsielal CPU ani diskovú šírku pásma dostupnú pre online dotazy.

- Integrácia objektového úložiska a databázového enginu odstraňuje náklady na vzdialené volania:

  Bežné riešenia typu „databáza plus cloudové objektové úložisko" vyžadujú pri každom zadaní protokolu na disk alebo obnovení chladných údajov HTTPS volanie externého servisu S3, ktoré prechádza riešením domény, šifrovaným handshakom, overovaním podpisu a smerovaním cez bránu. Jednotlivá požiadavka zvyčajne trvá 10 až 50 ms, dlhé odozvy dosahujú 50 až 150 ms a vyššie, a vysoká frekvencia zápisov navyše generuje citeľné náklady na volania rozhraní.

  AnyDB integruje objektové úložisko a databázový engine do jedného systému, čím úplne obchádza externú bránu S3:

  Na samostatnom stroji alebo uzle s kombinovaným výpočtom a úložiskom volá databázový engine vrstvu objektového úložiska priamo v rámci rovnakého procesu – bez sieťovej serializácie, priamo cez lokálny NVMe. Jedna obojsmerná operácia trvá 0,1 až 0,5 ms.

  Vo viaczdrojovom klasteri, aj pri čítaní a zápise medzi rôznymi strojmi, uzly komunikujú priamo cez ľahké dlhodobé binárne spojenia QUIC (v internej sieti sa predvolne používa priamy prenos bez šifrovania spolu s kontrolou CRC32C; cez verejnú sieť sa podľa potreby aktivuje obojsmerné šifrovanie a overovanie TLS). Obojsmerná komunikácia v lokálnej sieti zvyčajne trvá 0,5 až 2 ms.

  Podľa približných odhadov AnyDB v porovnaní s architektúrou využívanou s externým cloudovým objektovým úložiskom znižuje latenciu na dvoch kľúčových cestách – synchronizovanom zadaní transakčných protokolov na disk a obnovení chladných údajov pri dotazoch – zvyčajne 10- až 50-násobne (z desiatok ms na submilisekundové hodnoty alebo 1 až 2 ms), pričom úplne odstraňuje poplatky za jednotlivé požiadavky na externé objektové úložisko.

  V praktickom benchmarku YCSB na 8-jadrovom systéme bola mediánová latencia koncových bodových SQL dotazov približne 0,13 ms a mediánová latencia pri zmiešanom čitateľno-zápisnom zaťažení približne 0,86 ms, takže celková odozva sa približuje úrovni lokálnej databázy.

#### Dvojstupňová hybridná vyrovnávacia pamäť a čítanie chladných údajov podľa potreby

- Dvojstupňová hybridná vyrovnávacia pamäť kombinujúca RAM a lokálny disk (pozri [foyer](https://github.com/foyer-rs/foyer)):

  Aby engine spájal nízke náklady a prakticky neobmedzenú kapacitu objektového úložiska s nízkou latenciou typickú pre lokálne databázy, implementoval podľa vzoru [foyer](https://github.com/foyer-rs/foyer) bezblokovú dvojstupňovú hybridnú vyrovnávaciu pamäť na jedno jadro.

  Prvý stupeň využíva vyrovnávaciu pamäť `S3-FIFO` v RAM a druhý stupeň vyrovnávaciu pamäť na lokálnom NVMe disku. Frekvenčný filter zároveň umožňuje uložiť na disk iba opakovan prístupné horúce dátové bloky, aby náhodné skenovanie veľkých tabuĺok nevyprázdnilo horúcu vyrovnávaciu pamäť.

  Súbežné požiadavky na načítanie rovnakého dátového bloku sa navyše automaticky zlučujú a deduplikujú, čím sa zabraňuje kolapsu vyrovnávacej pamäte spôsobenému neplatnosťou populárnych údajov.

- Podrobné čítanie chladných údajov podľa potreby:

  Pri zásahu do vyrovnávacej pamäte pri chladnom dotaze nie je potrebné sťahovať celý dátový súbor.

  Bodové dotazy sťahujú presne ten rozsah, ktorý zodpovedá predvolenému dátovému bloku 16 KB (nastaviteľné od 4 KB do 64 KB). Pri prvom načítaní konca chladného súboru sa index a filtre naraz stiahnu v jednom bloku 64 KB.

  Rozsahové skenovanie automaticky spája susedné bloky do súvislých čítaní s maximálnou veľkosťou 1 MB, čím vyvažuje oneskorenie pri studenom spustení a sekvenčnú priepustnosť.

#### Zabezpečenie stavbezbenej výpočtovej vrstvy a trvalého uloženia

- Výpočtová vrstva je bez stavu, takže ju možno kedykoľvek škálovať a jej výpadok nespôsobuje žiadnu záťaž:

  SQL brána zodpovedná za pripojenia a vykonávanie dopytov je úplne bez stavu, lokálne neuchováva žiadne trvalé údaje a počet uzlov možno podľa prevádzky kedykoľvek zvyšovať alebo znižovať.

  Uzly kľúč-hodnota, ktoré zastrešujú čítanie a zápis do fragmentov, sa takisto nespoliehajú na lokálne disky pri ukladaní autoritatívnych údajov: vyrovnávacie pamäte zápisov a dvojstupňové vyrovnávacie pamäte sú iba zrýchľovacími vrstvami, ktoré možno kedykoľvek zahodiť; uzly spravujú fragmenty výlučne prostredníctvom služieb výhradných práv s nájomnou dobou.

  Ak ktorýkoľvek výpočtový uzol nečakane stratí napájanie, bude ukončený alebo priamo odpojený, nie je potrebný žiadny manuálny zásah ani kopírovanie lokálneho disku.

  Po uplynutí nájomnej doby starého uzla (štandardne 15 sekúnd, nastaviteľné podľa potreby) alebo po jej dobrovoľnom ukončení a odovzdaní ostatné uzly v klasteri automaticky prevezmú fragmenty: najprv na úrovni objektového úložiska atomicky zvýšia číslo epochy a vytvoria bariéru, čím priamo odmietnu možné oneskorené zápisy zostávajúce zo starého uzla a zabránia rozdeleniu klastera; následne z objektového úložiska načítajú najnovší zoznam a prehrajú denníky, ktoré ešte neboli zapisované na disk, čím rýchlo obnovia službu.

- Zabezpečenie trvalého uloženia (nulová strata už potvrdených transakcií):

  Všetky potvrdenia transakcií relačnej databázy — či už v rámci jedného fragmentu, alebo medzi viacerými fragmentmi — musia prejsť cestou synchronizovaného skupinového potvrdenia: predpísané denníky viacerých súbežných transakcií sa zoskupia do dávok a klientovi sa úspešné potvrdenie vráti až po ich trvalom zapísaní do objektového úložiska a prijatí potvrdenia.

  V klasteri s viacerými uzlami sa denníky zapisujú redundantne na viaceré stroje; len čo klient prijme úspešnú odpoveď `COMMIT`, už potvrdené údaje sa nestratia ani v prípade výpadku napájania výpočtového uzla v nasledujúcej milisekunde (nulová strata údajov), zatiaľ čo nepotvrdené transakcie sa po obnovení po poruche automaticky vrátia.

  Podkladový kľúč-hodnotový engine zároveň ponúka voliteľný režim asynchrónneho hromadného zapisovania na disk, ktorý možno podľa potreby použiť v scenároch vyrovnávacích pamätí tolerujúcich stratu údajov počas veľmi krátkych časových okien a usilujúcich sa o maximálnu priepustnosť; štandardné transakcie SQL však predvolene prísne zaručujú synchronizované zapisovanie na disk.

#### Implementácia distribuovaných transakcií

- Bez centrálskeho časovania a s viacverznými snapshotmi:

  AnyDB sa nespolieha na samostatný centrálny časovací server, čím sa eliminuje centrálny úzkohrdlý bod aj dodatočné cesty tam a späť pri získavaní časových pečiatok medzi uzlami.

  Každý uzol používa hybridné logické hodiny (HLC) na generovanie globálne monotónne rastúcich verzných časových pečiatok; všetky údaje sa ukladajú vo viacerých verziách podľa kľúča a časovej pečiatky a čítacie dopyty priamo načítavajú príslušnú snapshotovú verziu, takže čítanie a zápis sa navzájom neblokuju.

- Lokálna vyrovnávacia pamäť zápisov a ľahké záchranné body:

  Zmeny počas vykonávania transakcie sa najprv vyrovnávajú v lokálnej prekrývacej vrstve a pred potvrdením neovplyvňujú podkladové úložisko.

  Vnorené `SAVEPOINT` a čiastočné vrátenie zrušia iba kľúče zmenené danou podtransakciou; náklady sú úmerné rozsahu zmien podtransakcie, čo je vhodné pre zložitú obchodnú logiku a spracovanie výnimiek.

- Rýchla cesta bez koordinácie v rámci jedného fragmentu:

  Prevažná väčšina transakcií v rámci jednej databázy alebo jedného fragmentu nemusí spúšťať zložitú dvojfázovú transakciu.

  Ak počas potvrdenia všetky zmeny spadajú do rovnakého fragmentu, engine v rámci fragmentu sekvenčne overí konflikty zápisov a predpoklady; jedným synchronizovaným skupinovým potvrdením sa zápis zapíše do denníka a nadobudne atomickú účinnosť, bez dodatočného zaznamenávania stavu transakcie ani nákladov na koordináciu medzi uzlami.

- Dvojfázová transakcia podľa potreby medzi fragmentmi:

  Keď transakcia súčasne upravuje viacero fragmentov, automaticky sa prejde na dvojfázovú transakciu, v ktorej primárny kľúč slúži ako jediný bod atomického potvrdenia:

  Prvá fáza (príprava): do všetkých zúčastnených fragmentov sa súbežne zapisujú trvalo uložené zámery zápisu (s polohou primárneho kľúča a časom vypršania) a čakajúce záznamy, pričom sa synchronizujú s diskom; ak ktorýkoľvek fragment nájde konflikt, transakciu okamžite preruší a zámery zápisu odstráni.

  Druhá fáza (atomické potvrdenie primárneho kľúča): do fragmentu, v ktorom sa nachádza primárny kľúč, sa zapisuje stav potvrdenia a časová pečiatka potvrdenia a synchronizuje sa s diskom. Len čo tento krok uspeje, celá distribuovaná transakcia nadobudne atomickú účinnosť; aj keby v tejto chvíli zlyhal koordinačný uzol, následné dopyty, ktoré nájdu zostávajúce zámery zápisu, automaticky overia stav primárneho kľúča, dotiahnu potvrdenie alebo odstránia prekonané zámky.

  Tretia fáza (účinnosť v ostatných fragmentoch): zámery zápisu v ostatných zúčastnených fragmentoch sa súbežne premenia na oficiálne verzie údajov a záznamy zámkov sa odstránia.

- Úplné úrovne izolácie a pesimistické zámky riadkov:

  Natívne podporuje štandardy PostgreSQL `READ COMMITTED` (štandardne, každý príkaz číta najnovší potvrdený snapshot), `REPEATABLE READ` (izolácia na úrovni transakcie pomocou snapshotu) a distribuovaný `SERIALIZABLE` (pri potvrdení sa overuje čítaný súbor a epocha predikátov, aby sa zabránilo šikmým zápisom).

  Zároveň podporuje pesimistické zámky riadkov `SELECT ... FOR UPDATE` a `FOR SHARE`; pri aktualizáciách riadkov s vysokou konkurenciou sa dopyty radia a získavajú zámky, čím sa predchádza zbytočnému opakovaniu pri optimistickom prekusovaní.

#### Nekonečné databázy a nekonečné tabuľky

Pri natívnom PostgreSQL musí vytvorenie každej databázy alebo tabuľky vytvoriť nový adresár v súborovom systéme, viaceré fyzické súbory a skopírovať systémové adresáre, pričom zaberie niekoľko MB disku a nemalé množstvo pevnej pamäte a otvorených súborov; vytvorenie desiatok tisíc takýchto objektov by uzol preťažilo.

V AnyDB predstavuje každá organizácia, databáza a tabuľka iba ľahký číslovaný prefix v jednotnom usporiadanom kľúčovom priestore; všetky riadky, indexy a systémové adresáre sa ukladajú pomocou jednotného kódovania kľúč-hodnota.

Vytvorenie databázy alebo tabuľky nevytvára fyzické súbory ani neprideluje samostatný proces či pevný pamäťový pool: prázdna nová organizácia alebo databáza zvýši diskové úložisko približne o 1 KB metadát; prázdna nová tabuľka len o niekoľko stoviek bajtov metadát štruktúry tabuľky.

Metadáta a bloky údajov sa počas prevádzky načítavajú podľa potreby a po uvoľnení sa automaticky odstraňujú. Aj keby v klasteri zostávali milióny databáz a tabuliek vytvorených inteligentnými agentmi, ktoré dlhodobo spia, ich náklady na pamäť pri neprítomnosti dopytov sú takmer nulové; pri dopyte reagujú okamžite a pri prudkom náraste prevádzky rovnaký podkladový mechanizmus fragmentov automaticky škáluje horizontálne.

#### Plány do budúcnosti

Neskôr bude na rovnakom základe rozšírená podpora protokolov Valkey, MariaDB a Oracle.

Nejde o jednoduché zabalenie viacerých databáz do jedného procesu, ale o výsledok odlúčenej architektúry na podkladovej úrovni:

- Odlúčenie protokolu od vykonávania úložiska:

  Objektové úložisko, kľúč-hodnotový systém distribuovaných transakcií, indexy, fulltextové vyhľadávanie, ako aj všeobecné plány a vykonávače SQL dopytov sú úplne odlúčené od konkrétnych protokolov databáz.

  Pridanie nového databázového protokolu vyžaduje iba implementáciu príslušnej sieťovej protokolejovej vrstvy a adaptácie syntaxe; overené jadro úložiska a vykonávania možno použiť priamo.

- Jednotná izolácia viacerých zákazníkov a kľúčového priestoru:

  Sieťové počúvanie, izolácia organizácií, overovanie oprávnení a meranie spotreby v reálnom čase boli od začiatku navrhnuté ako abstrakcie podľa typu enginu; rôzne protokoly ukladajú údaje do nezávislých prefixov kľúčového priestoru, takže sa navzájom neovplyvňujú.

  Keď budú v budúcnosti podporované viaceré databázové protokoly, naďalej bude stačiť udržiavať jediný klaster úložiska a jediný systém prevádzky a údržby, bez potreby samostatného nasadzovania a zálohovania pre každú databázu.

### Vrstva spúšťania bezserverových funkcií

Ako runtime bezserverových funkcií je integrovaný open-source engine Cloudflare [workerd](https://github.com/cloudflare/workerd), ktorý umožňuje priamo spúšťať kód v jazyku JavaScript a WebAssembly, takže inteligentní agenti a vývojári môžu obchodnú logiku nasadiť priamo vedľa údajov.

- Priame pripojenie k databáze, objektovému úložisku a e-mailu v rámci rovnakého procesu:

  Funkcie bežia v rámci rovnakého systému AnyDB a prostredníctvom vstavaných väzieb môžu priamo pristupovať k databáze danej organizácie (iba na čítanie alebo na čítanie a zápis), k vedrám objektového úložiska a k možnosti odosielania e-mailov.

  Obchodný kód už nemusí zostavovať externé pripojovacie reťazce ani množstvo kľúčov tretích strán, čím sa zároveň eliminuje dodatočné oneskorenie prenášania cez externé brány.

  Zároveň poskytuje správu šifrovacích kľúčov, štandardné požiadavky `fetch` a kontrolu výstupných sieťových pravidiel.

- Atomické nasadenie a spúšťanie udalostí transakciou:

  Kódové balíky sa atomicky nasadzujú a prepínajú pomocou zoznamu verzií; počas nasadenia sa automaticky synchronizujú aj súvisiace konfigurácie naplánovaných úloh.

  Vstavaný mechanizmus spúšťania udalostí založený na databázovej transakčnej pošte: pri zápise údajov do databázy sa v rámci rovnakej transakcie zaznamená aj spúšťacia udalosť, čím sa zabezpečí úplná konzistentnosť potvrdenia údajov a spustenia funkcie; pri zlyhaní doručenia sa pokus automaticky opakuje podľa exponenciálnej backoff stratégie.

- Izolácia viacerých zákazníkov a ochrana zdrojov:

  Spúšťa sa v izolovanom pieskovisku V8, počet súbežných inštancií sa riadi podľa jadier a pre jednotlivé inštancie sa obmedzuje pamäť (štandardne 64 MB) aj čas jedného spustenia (štandardne 30 sekúnd), aby výnimočné skripty nespôsobili kolaps uzla.

### Vrstva plánovaných úloh

Jednotná vrstva plánovania postavená na distribuovanom kľúčovo-hodnotovom základe. Jeden a ten istý engine zastrešuje periodické úlohy databázy aj plánované prebudenia bezserverových funkcií, takže už nie je potrebné samostatne nasadzovať externý systém plánovania.

- Kompatibilita s `pg_cron` a plánovaním naprieč službami:

  Databáza má natívnu kompatibilitu s `pg_cron` 1.6. Periodické aj jednorazové plánované úlohy možno spravovať pomocou štandardného SQL a zároveň je možné preverovať históriu ich vykonania.

  Rovnaký engine plánovania môže podľa plánu priamo spúšťať bezserverové funkcie alebo prúdy udalostí, čo je vhodné na pravidelné čistenie údajov, plánované zostavovanie súhrnných reportov a pravidelné prebúdzanie inteligentných agentov.

- Distribuované zabránenie duplicitnému spusteniu a samooprava pri zlyhaní:

  Stav plánovania sa trvalo ukladá do distribuovaných fragmentov kľúčovo-hodnotového úložiska a na prevzatie vykonania sa využíva mechanizmus epochových zábran a nájomných práv k úlohám (štandardne 30 sekúnd).

  Každá úloha, ktorej platnosť vypršala, môže byť v rovnakom okamihu prevzatá iba jednou oprávnenou hlavnou inštanciou. Ak uzol počas vykonania zlyhá, po uplynutí nájomného práva ju automaticky prevezme iný uzol, takže sa úloha ani nevynechá, ani nespustí dvakrát.

- Prebudenie na základe udalostí a riadenie súbežnosti:

  Plánovací cyklus presne uspáva a prebúdza podľa najbližšieho času vypršania platnosti. Na nové úlohy alebo prepnutie fragmentov reaguje okamžite, čím sa predchádza spotrebe CPU pri častom prázdnom vypočúvaní. Zároveň obmedzuje maximálny počet súbežných operácií na jednom stroji, aby koncentrované spustenie nezavalilo nadväzujúce systémy.

### E-mail, certifikáty a DNS

Pre scenáre „kompletný web spustený jednou vetou" možno jednotlivé funkcie aktivovať podľa potreby a doplniť tak bežne používanú sieťovú a komunikačnú infraštruktúru backendu webu. Všetky zdieľajú rovnaké úložisko a systém oprávnení pre viacerých nájomcov:

- E-mailová služba: podľa potreby možno aktivovať príjem aj odosielanie e-mailov a ich spracúvanie prepojiť s bezserverovými funkciami.
- Automatizované vybavovanie certifikátov: doménové TLS certifikáty sa centralizovane overujú, ukladajú a vydávajú, čo zjednodušuje prevádzku HTTPS pre viacero domén.
- Autoritatívne DNS: integrovaná autoritatívna DNS služba UDP/TCP spolu s databázou a objektovým úložiskom umožňuje kompletné hostenie webu na jednom mieste.

### Vrstva správy viacerých nájomcov

Jednotný mechanizmus viacerých nájomcov sa prenáša naprieč všetkými protokolmi a umožňuje veľkému počtu organizácií bezpečne zdieľať rovnaký klaster.

- Ľahká izolácia:

  Priestory údajov a oprávnenia sa izolujú podľa organizácie a databázy. Nečinné organizácie takmer nezaberajú žiadne trvalé vlákna ani pamäť.

- Časové limity a kvóty:

  Podporujú sa štyri úrovne časových limitov – organizácia, databáza, rola a relácia – a jednotne sa nimi obmedzujú aj kvóty zdrojov pre PostgreSQL a S3.

- Meranie v reálnom čase:

  Spotreba výpočtových prostriedkov, čítania, zápisu a úložiska sa priebežne zaznamenáva podľa organizácie, čo umožňuje priame prepojenie so systémom fakturácie a prideľovania nákladov.

### Ako sú jednotlivé vrstvy integrované

Vrstvenie neznamená opakované preposielanie medzi viacerými mikroslužbami. AnyDB integruje všetky funkcie do jediného celku pomocou dvoch mechanizmov.

- Priame spojenie v rámci jedného procesu a transparentné prepínanie medzi uzlami:

  Pri nasadení na jednom stroji jednotlivé vrstvy volajú priamo v rámci jediného procesu, takže nevznikajú náklady na sieťovú serializáciu.

  Po rozdelení do viacerých strojov sa rovnaké rozhranie automaticky prepne na sieťové volania QUIC medzi uzlami (v internej sieti sa štandardne používa bez šifrovania s CRC32C kontrolou na zníženie nákladov, pri prenosoch cez verejnú sieť sa zapína obojsmerné šifrovanie a overovanie TLS), pričom logika vyššej úrovne zostáva nezmenená.

- Prispôsobenie podľa potreby a orchestrácia úloh pomocou adresára:

  Server umožňuje počas kompilácie vypustiť nepotrebné moduly. Počas prevádzky stačí do konfiguračného adresára vložiť príslušný súbor `.nt`, aby sa určila úloha daného stroja.

  Z rovnakého obrazu možno spustiť všestranný jednotlivo uzlový systém alebo ho rozdeliť na čistý uzol úložiska, uzol konsenzuálneho svedka, pozadový uzol zlúčenia či bezstavový protokolový bránu.

## Výhody architektúry

### Vysoká hustota mikrodatabáz a mimoriadne nízke náklady na nečinnosť

- Mimoriadne nízka základná záťaž na jedno jadro:

  Základná vrstva využíva vlastný jedno vláknový runtime na jedno jadro [hio](https://atomgit.com/anydb/hio). Trvalá spotreba pamäte na jedno jadro je nižšia než 64 KB a plánovanie v rámci jadra nepoužíva zámky.

  V porovnaní na 11 skutočných zariadeniach s rôznymi platformami a v 103 benchmarkových scenároch dosahuje v porovnaní s bežnými asynchrónnymi runtime v Ruste priemerné zrýchlenie ×1,4.

- Obrovské množstvo nečinných pripojení takmer nezaberá pamäť:

  V testoch na systéme Linux zaberalo 20 000 nečinných TCP pripojení iba 311,2 KiB zásobníkovej pamäte, čo predstavuje 15 bajtov na každé pripojenie (pozri [hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem)).

  Dlhodobo nečinné relácie sa automaticky vysušia a uspajú a uvoľnenú fyzickú pamäť vrátia operačnému systému.

- Nečinné mikrodatabázy nemajú žiadny trvalý proces:

  Organizácie a databázy sa v rámci jednotného kľúčového priestoru izolujú ľahkým spôsobom. Pre nečinné databázy sa nepridelia samostatné procesy ani pevne vymedzené pamäťové pooly, takže jediný stroj dokáže obslúžiť obrovské množstvo spánkových databáz.

### Výrazné zníženie nákladov na úložisko

- Erózny kód spolu s transparentnou kompresiou:

  Erózny kód už v porovnaní s tradičnou trojitou replikáciou ušetrí 50 % až viac než 58 % miesta na disku. Po doplnení vrstvenej transparentnej kompresie `mzstd` a LZ4 sa skutočná spotreba disku pri štruktúrovaných a textových údajoch môže znížiť na jednu štvrtinu až jednu osminu objemu tradičnej nekomprimovanej trojitej replikácie.

- Žiadne účty za externé objektové úložisko:

  Údaje sa ukladajú priamo na vlastné disky, takže odpadajú poplatky za požiadavky a odosielanie dát cez sieť, ktoré účtuje externé cloudové objektové úložisko.

### Prekonanie limitov jednej databázy a plynulé horizontálne škálovanie

- Nízka vstupná záťaž bez presunu databáz pri prudkom náraste:

  Na rozdiel od riešení založených na jednej databáze, ktorú obmedzuje kapacita 10 GB a jediný bod zápisu, využíva AnyDB od základu distribuované fragmentované úložisko.

  Mikrodatabázy vytvorené na počkanie sa pri prudkom náraste prevádzky automaticky rozširujú naprieč fragmentmi a uzlami, bez potreby vypnutia, rozdelenia alebo migrácie medzi engine.

- Oddelenie pozadového zlúčenia od online dopytov:

  Náročné zlúčenie a údržbu údajov na disku možno presunúť na samostatné lacné stroje, čím sa pri vysokej súbežnosti zachová stabilná odozva dopytov.

### Jeden základ pokrýva celý technologický stack a znižuje náklady na prevádzku

- Koniec skladaniu riešení z viacerých externých služieb:

  Jeden obraz jednotne poskytuje databázu vrátane vektorového a fulltextového vyhľadávania, objektové úložisko S3 a podľa potreby aktivovateľné DNS, automatizované vybavovanie certifikátov, e-mail, plánované úlohy a runtime bezserverových funkcií.

  Už nie je potrebné opakovane nastavovať kľúče medzi desiatkami externých cloudových služieb. Pre každú organizáciu možno jednotne prideľovať oprávnenia, nastavovať limity a všetko jedným kliknutím odvolať.

- Natívna ochrana a meranie podľa spotreby:

  Štyri úrovne časových limitov, kvóty zdrojov a meranie spotreby v reálnom čase pokrývajú všetky protokoly. Dokážu tak zastaviť nekontrolované úlohy a zároveň umožňujú priame účtovanie podľa skutočnej spotreby.

## Návod na vývoj na jednom stroji

Oficiálny obraz je dostupný na [Docker Hub](https://hub.docker.com/r/anydb/anydb) (`anydb/anydb`). Ponúka architektúry Linux AMD64 a ARM64 a je vytvorený na základe neprivilegovaného obrazu `distroless`.

Obraz obsahuje server `anydbd`, klienta `anydb` a predvolenú konfiguráciu pre jeden uzol. Po spustení sa automaticky aktivuje objektové úložisko, PostgreSQL, brána S3 a rozhrania na správu a monitorovanie.

### Spustenie jediným príkazom

Stiahnite si obraz a spustite jednotlivo uzlovú inštanciu s trvalým zväzom. Heslo nahraďte vlastným:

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

Predvolene sa otvárajú tieto lokálne porty:

- `127.0.0.1:5432`: vstupný bod protokolu PostgreSQL. Predvolené používateľské meno aj názov databázy sú `anydb`.
- `127.0.0.1:9000`: vstupný bod objektového úložiska S3. Predvolene je zapnuté overovanie podpisu SigV4.
- `127.0.0.1:9187`: vstupný bod prevádzkovej správy, ktorý poskytuje kontrolu dostupnosti `/livez`, kontrolu pripravenosti `/healthz` a monitorovacie metriky `/metrics`.

Ak chcete údaje priamo prepojiť s adresárom hostiteľského systému, odporúča sa zadať rovnaké používateľské ID ako má aktuálny používateľ pomocou parametra `--user`, aby neprivilegovanému kontajneru (štandardne UID `65532`) nechýbali práva na zápis:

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

### Overenie stavu uzla

Overte, že je uzol pripravený, a zobrazte výstup metrík:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Môžete tiež priamo spustiť diagnostický príkaz zabudovaný v obraze a skontrolovať protokolový stack PostgreSQL:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Pripojte sa k databáze a overte perzistentnosť

Obraz obsahuje zabudovaný klient `anydb`, takže aj bez nainštalovaného `psql` na hostiteľskom počítači môžete priamo vytvárať tabuľky a spúšťať dotazy:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Ak máte na lokálnom počítači nainštalovaný `psql` alebo ovládač PostgreSQL pre ľubovoľný jazyk, pripojte sa priamo štandardným spôsobom:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Reštartujte kontajner a overte, že údaje boli trvalo uložené do podkladového úložiska objektových segmentov:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Skúšajte správu viacerých organizácií a bránu S3

Pomocou zabudovaného klienta vytvorte organizáciu a zobrazte zoznam organizácií:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Skontrolujte port brány S3 na tom istom uzle. Anonymný prístup ku koreňovej ceste vráti podľa špecifikácie S3 chybu `403 AccessDenied`, čo znamená, že overovací reťazec je už aktívny:

```sh
curl -i http://127.0.0.1:9000/
```

Po vystavení prístupového kľúča pre organizáciu môžete endpoint ľubovoľného kompatibilného SDK alebo nástroja príkazového riadka pre S3 nasmerovať na `http://127.0.0.1:9000` a v rámci tej istej inštancie čítať aj zapisovať objekty.

### Orchestrujte lokálne vývojové prostredie pomocou Compose

Pri dlhodobom lokálnom vývoji odporúčame použiť `compose.yaml` na správu hesiel, dátových zväzkov a kontrol integrity:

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

Spustite a počkajte, kým kontrola integrity prejde:

```sh
docker compose up -d --wait
docker compose ps
```

Ak potrebujete jednorazovo spustiť prostredie s webovou konzolou bez hesla (napr. pgAdmin 4, DbGate) alebo s prostredím natívneho PostgreSQL na porovnanie, môžete priamo použiť samostatný [repozitór kontajnerových nasadení](https://github.com/anydb-run/docker) (čínske zrkadlo: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Návod na nasadenie klastra

Prechod z jednotlivca na klaster nevyžaduje výmenu obrazu ani zavádzanie externých komponentov koordinácie.

Stačí pre každý hostiteľ pripraviť adresár konfigurácie [NestedText](https://nestedtext.org/) a namontovať ho do `/etc/anydb`. Potom môžete spustiť trojuzlový klaster s vysokou dostupnosťou alebo ho ďalej rozdeliť na architektúru so separovaným úložiskom a výpočtom.

### Plánovanie portov a siete

Okrem vonkajších portov (`5432`, `9000`, `9187`) bude medziuzlová komunikácia QUIC využívať tri po sebe idúce UDP porty počnúc hodnotou `peer_listen` (predvolene `9200` až `9202`).

Pred nasadením povoľte túto skupinu UDP portov v internom firewalli klastra.

### Prípad 1: Symetrický trojuzlový klaster s vysokou dostupnosťou

Predpokladajme, že tri interné hostiteľské počítače majú adresy `10.0.0.1` (uzol 1), `10.0.0.2` (uzol 2) a `10.0.0.3` (uzol 3). Spoločne tvoria tri repliky s dosiahnutím konsenzu svedkov a objektový pool s kódom na opravy chýb `2+1`, takže zvládnu výpadok jedného uzla bez straty údajov ani prerušenia služby.

Na uzle 1 vytvorte adresár konfigurácie `./conf` a doň zapíšte nasledujúce štyri súbory:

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

Na uzloch 2 a 3 použite ten istý adresár, pričom v súbore `node.nt` zmeňte `node_id` a `peer_listen` na `2` / `10.0.0.2:9200` a `3` / `10.0.0.3:9200`.

Na všetkých troch hostiteľoch namontujte lokálne adresáre konfigurácie a údajov a spustite kontajnery v režime siete hostiteľa:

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

Po spustení všetkých troch uzlov overte ich stav pripravenosti a členov konsenzu svedkov:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

V tomto bode sa údaje zapísané do ktoréhokoľvek portu `5432` alebo `9000` automaticky replikujú medzi uzlami prostredníctvom smerovania fragmentov a objektového vrstvy. Obchodná stránka môže na frontende pripojiť bežný štvorvrstvový vyrovnávač záťaže a poskytnúť tak jednotný vstupný bod.

### Prípad 2: Rozdelenie na klaster so separovaným úložiskom a výpočtom podľa úloh

Ak sa prenosná kapacita ďalej zvyšuje, môžete oddeliť stavové úložisko od bezstavových výpočetných vstupných bodov a nezávisle škálovať jednotlivé vrstvy.

- Samostatná bezstavová protokolová brána (napr. uzol 4 `10.0.0.4`):

  V súbore `node.nt` vypnite lokálne úložisko a konsenzus, ponechajte iba zoznam smerovaní do podkladového klastra a do adresára konfigurácie vložte iba `pg.nt` alebo `s3.nt`.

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

- Samostatný asynchrónny uzol kompaktácie:

  Na stroji s nižšími nákladmi nakonfigurujte `compact.nt` a spustite `anydbd --roles compact` alebo samostatný démon `anydb-compactd`.

  Presuňte zlúčenie LSM a odber nepotrebných údajov mimo uzlov obsluhujúcich online dotazy.

- Obojsmerné TLS medzi dátovými centrami:

  Pri komunikácii uzlov cez verejnú sieť je v sekcii `tls` súboru `node.nt` nevyhnutné nastaviť úplné hodnoty `peer_ca_cert`, `peer_cert` a `peer_key`, čím sa aktivovalo obojsmerné overovanie a šifrovanie QUIC medzi uzlami.

- Priame zapisovanie do surového NVMe na Linuxe:

  Na produkčných úložných uzloch môžete v `nvme_li` súboru `obj.nt` uviesť cestu k surovému blokovému zariadeniu.

  Pri prvotnej inicializácii prázdneho surového disku je potrebné explicitne potvrdiť identitu zariadenia pomocou `--roles obj --init-raw-cluster <32-miestny hexadecimálny identifikátor klastra> --init-raw-device <hlavné_zariadenie:vedľajšie_zariadenie:počet_bajtov>`, aby ste zabránili náhodnému zápisu do systémového disku.

### Rýchly prehľad konfigurácie

Vysvetlenie bežne používaných polí v súbore `node.nt`:

- `node_id`: Jedinečné číslo uzla v rámci klastra.
- `worker_core_cnt`: Počet pracovných jadier. Systém priradí ku každému pracovnému jadru samostatný udalostný obeh a navyše vyhradí jadrá infraštruktúry na spracovanie pozadia a prúdov zmien.
- `pin_cpu_li`: Voliteľný zoznam jadier CPU (napr. `1,2,3,4`) na izoláciu jadier v produkčnom prostredí.
- `keyspace_prefix`: Logická predpona kľúčového priestora zdieľaná všetkými enginmi.
- `data_dir`: Cesta, na ktorej sa lokálne zapisujú objektové segmenty a metadáta adresárov na disk.
- `admin_listen`: Adresa, na ktorej počúva rozhranie pre kontroly integrity, monitorovacie metriky a správu.
- `peer_listen`: Adresa, na ktorej počúva interný QUIC kanál medzi uzlami.
- `consensus`: Identifikátor klastra `cluster_id`, členovia konsenzu `consensus_peer_li`, seedové adresy `seed_li`, zoznam svedkov `witness_li` a počiatočný počet segmentov `shard_count`.
- `tls`: Konfigurácia zabezpečenia prenosu medzi klientmi a uzlami vrátane `mode` (`disabled`, `allow`, `require`), `cert`, `key` a obojsmerných overovacích údajov medzi uzlami `peer_ca_cert`, `peer_cert`, `peer_key`.
- Voliteľné súbory úloh: V rovnakom adresári môžete podľa potreby pridávať alebo odstraňovať súbory `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` a `mail.nt`.

## Vytvorenie zo zdrojového kódu

Ak chcete upraviť veľkosť binárneho súboru podľa úloh alebo sa zúčastniť vývoja jadra, inicializujte a skompilujte v koreňovom adresári hlavného repozitára:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Príklady nezávislých zostavení podľa kombinácie úloh:

```sh
# Vytvorte iba úložnú základňu (objekty, kľúč-hodnota, konsenzus a kompaktácia)
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Vytvorte iba bránu PostgreSQL a S3
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Overenie pracovného priestoru jednotného repozitára, spúšťanie testov podľa modulov a pokyny pre offline zostavenie nájdete v dokumente [Zostavenie a testovanie jednotného repozitára](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Súvisiace repozitáre a ďalšie zdroje

- [Oficiálne obrazy na Docker Hub](https://hub.docker.com/r/anydb/anydb): vopred zostavené obrazy pre architektúry Linux AMD64 a ARM64.
- [Orchestrácia kontajnerov a vývojové prostredie na jedno kliknutie](https://github.com/anydb-run/docker): orchestrácia vývoja pre samostatné aj dvoj-databázové prostredia, referenčné prostredie s natívnym PostgreSQL a webová konzola.
- [Sada testov kompatibility](https://atomgit.com/anydb/compat): end-to-end overenie kompatibility s reálnymi ovládačmi a open-source aplikáciami.
- [Pracovný priestor na hodnotenie výkonu](https://atomgit.com/anydb/bench): benchmarkové testy s kombinovanou záťažou YCSB, TPC-H a objektového úložiska.

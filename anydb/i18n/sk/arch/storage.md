# Vrstva objektového úložiska

Vrstva objektového úložiska je trvalou základňou celého systému. Využíva dizajn rovnocenných uzlov, vďaka ktorému dokáže dosiahnuť konsenzus bez závislosti od externých služieb, ukladá údaje na základe kódov erorovej korekcie a vrstvenej transparentnej kompresie a podporuje online rozširovanie kapacity za horúca bez prerušenia prevádzky.

## Kompatibilita s protokolom S3

- Štandardné rozhranie je pripravené na okamžité použitie:

  Navonok je natívne kompatibilné s protokolom S3 a podporuje overovanie podpisu, fragmentované nahrávanie, verziovanie, šifrovanie na strane servera, prístupové politiky, konfiguráciu CORS a automatické preberanie dát po uplynutí životného cyklu.

  Existujúce klienty a nástroje S3 pre rôzne programovacie jazyky sa dajú pripojiť priamo bez akýchkoľvek úprav.

- Jednotná optimalizácia malých aj veľkých objektov:

  Malé objekty sa pred zápisom automaticky balia a spájajú, aby nespočetné množstvo malých súborov nepreťažilo index; veľké objekty sa čítajú a zapisujú prúdovo, pričom celý súbor sa neukladá do vyrovnávacej pamäte.

  Metadáta úložísk a objektov využívajú distribuovanú vrstvu kľúč-hodnota, zatiaľ čo samotné dátové bloky sa ukladajú priamo do vrstvy objektového úložiska.

## Úložisko s kódmi erorovej korekcie

- Flexibilná konfigurácia podľa veľkosti klastra:

  Kódy erorovej korekcie rozdelia jeden údaj na `K` dátových blokov a následne vypočítajú `M` kontrolných blokov, celkovo teda `K+M` fragmentov, ktoré sa rozložia na rôzne uzly alebo disky.

  Bez ohľadu na to, či sa poškodí dátový alebo kontrolný blok, stačí, ak sa súčasne nepoškodí viac než `M` fragmentov, a z ľubovoľných zostávajúcich `K` fragmentov možno úplne spätne vypočítať pôvodné údaje.

  Napríklad `2+1` predstavuje celkovo 3 fragmenty, pri poškodení ľubovoľného 1 fragmentu stačia zostávajúce 2 na obnovu; `4+2` predstavuje celkovo 6 fragmentov a aj pri súčasnom poškodení ľubovoľných 2 fragmentov možno údaje úplne obnoviť.

  V režime jediného uzla je predvolené priame zapisovanie (`1+0`) s nulovou dodatkou redundanciou.

  Čím viac uzlov má klastr, tým sa kontrolné bloky rozložia do väčšieho počtu dátových blokov a jednotková efektívna cena úložiska klesá.

  Malý klastr s 3 uzlami možno nastaviť na `2+1`, čo vyžaduje len 1,5-násobný priestor a oproti trom kópiám ušetrí 50 % disku; pri 6 a viac diskoch možno nastaviť `4+2`, ktorý pri rovnakom 1,5-násobnom priestore zvládne zároveň výpadok dvoch diskov; veľký klastr s 10 a viac diskov možno nastaviť na `8+2` alebo `16+4`, čo vyžaduje len 1,25-násobný priestor a oproti trom kópiám ušetrí viac ako 58 % disku.

- Preskakovanie pomalých diskov a súbežné čítanie:

  Systém v reálnom čase sleduje stav každého disku a pomalé alebo poruchové disky automaticky preskočí.

  Pri čítaní sa súberejú paralelne z viacerých diskov; hneď ako sa zhromaždí `K` fragmentov, okamžite sa zrekonštruuje kompletné dáta, bez toho, aby jeden pomalý disk spomaľoval celkovú odozvu.

- Vlastné opravy v pozadí a automatické ustúpenie:

  V pozadí sa pravidelne kontrolujú a oprávajú poškodené alebo chýbajúce dátové fragmenty.

  Ak sa zistí, že online čítanie a zápis sú preťažené, opravné úlohy automaticky spomalia a uvoľnia kapacitu bez oberania o šírku pásma prevádzkového ruchu.

## Vrstvová transparentná kompresia

- Vrstvená kompresia teplých a studených dát:

  Na najnižšej vrstve sú integrované kompresné formáty `mzstd` (Zstandard) a LZ4, oboje čisto napísané v jazyku Rust.

  Teplé dáta sa komprimujú s maximálnou rýchlosťou pre nízku latenciu, teple-jemné a studené dáta sa komprimujú s vysokým pomerom pomocou `mzstd` so zdieľaným slovníkom; pre bežné dáta ako záznamy databáz, JSON, logy a texty je typicky ešte možné ušetriť 50 – 75 % priestoru.

- Automatické preskakovanie nekompresovateľných dát:

  Automaticky rozpozná už komprimované formáty (JPEG, PNG, WebP, MP4, GZIP) aj šifrované údaje s vysokou entropiou; ak sa ďalej nedajú komprimovať, zapíše ich na disk v pôvodnom tvare bez plytvania výkonom CPU; aj keď je kompresný zisk minimálny, automaticky uloží pôvodný obsah.

- Navrstvené zníženie nákladov:

  Erasure coding v kombinácii s transparentnou kompresiou: v porovnaní s tradičným riešením s tromi nekomprimovanými replikami sa disková výmera pre bežné textové a štruktúrované údaje zvyčajne zníži na jednu štvrtinu až jednu ôsmu pôvodnej hodnoty.

## Online horúce škálovanie a elegantné zrušenie

- Online upgrade nových poolov (napr. z `2+1` na `8+2`):

  Disková konfigurácia `K+M` existujúcich storage poolov je uzamknutá; škálovanie nevyžaduje rozbiť staré disky a prepočítať údaje.

  Po rozšírení klastra z menšieho rozsahu stačí nové stroje zaradiť do nového poolu s širším, priestorovo úspornejším pomerom (napr. `8+2`). Keď systémová predkontroľa potvrdí, že všetky nové uzly sú online, počet diskov sedí a adresy sa nekolidujú, pool sa aktivuje atómovým spôsobom – celá operácia prebeží bez prerušenia prevádzky.

  Každý uzel v pozadí neustále monitoruje zmeny topológie klastra; pri pridaní, odstránení alebo zmene adresy uzla sa pripojenia automaticky horúco obnovia, bez reštartu služby.

- Smerovanie nových údajov podľa váhy:

  Váhu zápisu je možné samostatne upraviť pre každý pool. Po uvedení nového poolu do prevádzky zvýšením váhy sa nové údaje automaticky smerujú do priestorovo úspornejšieho poolu, zatiaľ čo staré údaje zostávajú v pôvodnom poolu a čítajú sa bežne.

- Drainovanie s obmedzením rýchlosti a bezpečné vyradenie starých poolov:

  Ak treba vyradiť starý pool `2+1` alebo zlikvidovať staré stroje, nastavte váhu starého poolu na 0, čím prejde do stavu drainovania.

  V pozadí sa staré údaje s obmedzením rýchlosti presúvajú do nového poolu, s podporou pokračovania z kontrolného bodu a overenia obsahu; index sa prepne pred odstránením starých údajov, pri súbežnom zápise sa automaticky vyhnú a po úplnom vyprázdnení je možné bezpečne vyradiť starý pool alebo recyklovať staré stroje。

## Konzenzusný protokol a konzistentné smerovanie

- QuePaxa witness consensus:

  Na základe interného [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) sa riadi členstvo v klastru, prislúchanie shardov a prepínanie primárna/standby bez závislosti na samostatnom metadata klastru.

  V bežnom režime stačí jedno sieťové RA pre potvrdenie commitu; pri sieťovom šumu alebo výpadku uzla sa systém automaticky prepne a konverguje, čím sa zabráni split-brain situácii.

- MementoHash konzistentné smerovanie:

  Na základe [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) sa shardy rovnomerne mapujú na jednotlivé uzly bez potreby udržiavať namáhavý kruh virtuálnych uzlov.

  Pri pridaní alebo odpojení uzla sa migruje len príslušná malá časť údajov, čím sa zabráni celomrežovému hromadnému presúvaniu dát pri škálovaní。

## Lokálny adresár a priame zapisovanie na syrové disky pod Linuxom

Pre vývoj a ľahké nasadenie sa číta a zapisuje priamo do lokálneho adresára – okamžite pripravené na použitie.

Linux produkčné klastry môžu priamo prevziať syrové pevné disky a obísť súborový systém, čím sa zními dodatočná záťaž.

## Ďalšie kroky

- [Relačná databázová vrstva](./db.md): dozvedzte sa o distribuovanom kľúčovo-hodnotovom engine postavenom nad objektovým úložiskom, dvojúrovňovej kópii a implementácii kompatibilnej s PostgreSQL.
- [Nasadenie a spustenie objektového úložiska](../storage/provision.md): konfigurácia storage poolov a prístupových kľúčov.
- [Čítanie, zápis a pripojenie klienta](../storage/usage.md): práca s objektami pomocou AWS CLI a SDK.
- [Online škálovanie a prevádzka](../storage/ops.md): predkontroly, pripojenie nových poolov, smerovanie podľa váhy a drainovanie starých poolov.
- [Referencia konfiguračných súborov](../deploy/config.md): kompletný popis konfiguračných položiek pre `obj.nt` a `s3.nt`.

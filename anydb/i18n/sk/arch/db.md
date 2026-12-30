# Vrstva relačnej databázy

Nad vrstvou objektového úložiska sa buduje distribuovaná relačná databáza s natívnou kompatibilitou s PostgreSQL, ktorá spája ľahkosť samostatného uzla so schopnosťou horizontálneho škálovania.

## Kompatibilita s PostgreSQL

- Kompatibilita s natívnymi protokolmi a ekosystémom:

  Priamo kompatibilná s protokolom PostgreSQL; pripojiť sa dá pomocou `psql` aj existujúcimi ovládačmi pre jednotlivé jazyky bez akýchkoľvek úprav aplikačného kódu.

  Podporuje úplné transakcie, optimalizáciu dopytov, online úpravy tabuľiek a logickú replikáciu; okrem prevádzky ako samostatná hlavná databáza možno odoberať aj existujúci logický replikačný tok PostgreSQL na zálohovanie, odľahčenie čítania alebo plynulú migráciu.

- Vstavané rozšírenia pripravené na okamžité použitie:

  Nasledujúce bežne používané rozšírenia PostgreSQL sme opätovne napísali v jazyku Rust a integrovali ich priamo do enginu. Nie je potrebné inštalovať žiadne externé dynamické knižnice; rozšírenie sa aktivuje jednoduchým spustením `CREATE EXTENSION`:

  - [pgvector](https://github.com/pgvector/pgvector): Ukladanie vektorov a vyhľadávanie podobnosti, slúži na pamäť agentov a sémantické vyhľadávanie.
  - [pg_cron](https://github.com/citusdata/pg_cron): Vstavané plánované úlohy databázy; pomocou štandardnej syntaxe Cron pravidelne spúšťajú SQL príkazy.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): Nejasné porovnávanie textu a vyhľadávanie podobnosti na základe trigramov.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): Bežné funkcie šifrovania a dešifrovania vrátane hashovania a heslových digestov.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): Generovanie globálne jedinečných identifikátorov UUID v rôznych štandardných formátoch.
  - [citext](https://www.postgresql.org/docs/current/citext.html): Typ reťazca ignorujúci veľkosť písmen, bežne používaný pre e-mailové adresy a používateľské mená.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): Odstránenie diakritických znamienok v rôznych jazykoch, čím sa uľahčuje jednotné vyhľadávanie.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): Výpočet editačnej vzdialenosti reťazcov a fonetickej podobnosti.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): Ukladanie ľahkých súborov dvojíc kľúč–hodnota do jedného stĺpca.

  Okrem toho engin natívne podporuje fulltextové vyhľadávanie v čínskom jazyku aj ďalších jazykoch a zároveň poskytuje natívnu vrstvu kompatibility s C rozšíreniami, vďaka čomu je možné podľa potreby načítať externé rozšírenia PostgreSQL.

## Klúčovo-hodnotový engin postavený na objektovom úložisku

- Distribuovaný engin navrhnutý pre objektové úložiská (pozri [SlateDB](https://github.com/slatedb/slatedb)):

  Tradičné databázy zapisujú tabuľky a indexy priamo do množiny lokálnych súborov, čím sú obmedzené kapacitou jedného stroja a počtom otvorených súborových deskriptorov.

  AnyDB vychádza z koncepcie [SlateDB](https://github.com/slatedb/slatedb) a umiestňuje distribuovaný LSM engin priamo nad vrstvu objektového úložiska: zápisy sa najprv zaznamenávajú do protokolu predbežného zápisu, po zapisovaní údajov na disk vznikajú nemenné usporiadané dátové súbory a zoznamy verzií, ktoré sa následne všetky ukladajú do objektového úložiska.

  V porovnaní s tradičnými distribuovanými databázami s tromi replikami (údaje sa ukladajú v troch kópiách a všetky tri sa neustále zlučujú), priame využívanie objektového úložiska prirodzene prináša výhody kódu erózie a transparentnej kompresie. Obsadenie disku sa tak zníži o viac než polovicu a súčasne sa eliminuje zbytočná záťaž pri zápisoch a výpočtoch spôsobená opakovaným zlučovaním viacerých replík.

  Zlučovanie dátových súborov a zbieranie nepotrebných údajov v pozadí sa vykonáva iba raz; možno ho preniesť do samostatného procesu `anydb-compactd` nasadeného na lacných strojoch, ktorý ho spracúva asynchrónne bez toho, aby odoberal CPU a diskovú šírku pásma online dopytom.

- Integrácia objektového úložiska a databázového enginu odstraňuje náklady na vzdialené volania:

  Pri bežných riešeniach typu „databáza plus cloudové objektové úložisko“ musí každý zápis protokolu na disk alebo obnovenie chladných údajov prechádzať HTTPS volaním externú službu S3 – cez rozlíšovanie domény, šifrovací dohad, overenie podpisu a preposlanie cez bránu. Jediná požiadavka bežne trvá 10 až 50 milisekúnd, dlhé odozvy dosahujú 50 až 150 milisekúnd a viac, a časté zápisy navyše generujú značné náklady na volania rozhraní.

  AnyDB integruje objektové úložisko a databázový engin do jedného systému a tým úplne obchádza externú bránu S3:

  Na samostatnom stroji alebo uzle s kombinovaným výpočetným a úložným výkonom volá databázový engin vrstvu objektového úložiska priamo v rámci toho istého procesu – bez akéhokoľvek sieťovej serializácie. Čítanie a zápis sa vykonávajú priamo cez lokálny NVMe a odozva tam a späť dosahuje 0,1 až 0,5 milisekundy.

  V viaczdrojovom klasteri, aj pri čítaní a zápise medzi strojmi, uzly komunikujú priamo cez ľahké dlhodobé binárne spojenia QUIC (v internej sieti sa predvolne používa priamy prenos bez šifrovania spolu s kontrolou CRC32C; pri prechode cez verejnú sieť sa podľa potreby aktivuje obojsmerné šifrovanie a overenie TLS). Odozva v rámci lokálnej siete zvyčajne trvá 0,5 až 2 milisekundy.

  Podľa približného odhadu možno v porovnaní s architektúrou pripojenou k cloudovému objektovému úložisku latenciu na dvoch kľúčových cestách – synchronizovanom zápise transakčných protokolov a načítavaní chladných údajov – znížiť zvyčajne 10- až 50-násobne (z desiatok milisekúnd na submilisekundové hodnoty alebo 1 až 2 milisekundy). Zároveň sa úplne odstraňujú poplatky za jednotlivé požiadavky externému objektovému úložisku.

  V praktickom benchmarku YCSB na 8-jadrovom procesore dosiahla mediánová latencia koncového bodového SQL dopytu približne 0,13 milisekundy a mediánová latencia pri zmiešanom čítaczo-písacom zaťažení približne 0,86 milisekundy, takže celková odozva sa približuje úrovni lokálnej databázy.

## Dvojstupňová hybridná vyrovnávacia pamäť a načítavanie chladných údajov podľa potreby

- Dvojstupňová hybridná vyrovnávacia pamäť kombinujúca pamäť RAM a lokálny disk (pozri [foyer](https://github.com/foyer-rs/foyer)):

  Aby engin spájal nízke náklady a prakticky neobmedzenú kapacitu objektového úložiska s nízkou latenciou typickou pre lokálne databázy, implementoval podľa vzoru [foyer](https://github.com/foyer-rs/foyer) bezblokovú dvojstupňovú hybridnú vyrovnávaciu pamäť pre každý jadro.

  Prvý stupeň využíva vyrovnávaciu pamäť `S3-FIFO` v pamäti RAM, druhý stupeň vyrovnávaciu pamäť na lokálnom disku NVMe. Frekvenčný filter zároveň povoľuje uloženie na disk iba opakovan prístupné horúce dátové bloky, čím zabraňuje tomu, aby náhodné skenovanie veľkých tabuľiek vyprázdnilo horúcu vyrovnávaciu pamäť.

  Súbežné požiadavky na obnovenie toho istého dátového bloku sa navyše automaticky zlučujú a odstraňujú duplikáty, čím sa zabraňuje pokazeniu vyrovnávacej pamäte spôsobenému vyprázdneniu horúcich údajov.

- Granulárne načítavanie chladných údajov podľa potreby:

  Keď chladný dopyt nenájde údaj vo vyrovnávacej pamäti, nie je potrebné sťahovať celý dátový súbor.

  Bodový dopyt presne načítava údaje v predvolených 16 KB blokoch (nastaviteľne od 4 KB do 64 KB). Pri prvom čítaní konca chladného súboru sa index a filtre naraz načítajú v jednom 64 KB bliku.

  Rozsahové skenovanie susedné bloky automaticky zlučuje do súvislých čítaní s maximálnou veľkosťou 1 MB, čím vyvažuje latenciu prvého načítania a sekvenčnú priepustnosť.

## Bezstavová výpočtová vrstva a záruka trvalého uloženia

- Výpočtová vrstva je bezstavová, kedykoľvek škálovateľná, výpadky nie sú problémom:

  SQL brána zodpovedná za pripojenia a vykonávanie dotazov je úplne bezstavová, lokálne neukladá žiadne trvalé dáta a uzly možno podľa záťaže kedykoľvek pridať alebo odstrániť.

  Kľúč-hodnotové výpočtové uzly spracúvajúce čítanie aj zápis špartitionov tiež nezávisia na lokálnom disku na uchovanie autoritatívnych dát: pamäťový zápisný bufor a dvojúrovňová keša sú len kedykoľvek odstrániteľné urýchľujúce vrstvy, uzly obsluhujú špartitiony výhradne cez exkluzívne právo so záväzkom (leasom).

  Akýkoľvek výpočtový uzol, či stratí napájanie, bude ukončený alebo odpojený, nepotrebuje rušnú záchrannú intervenciu ani kopírovanie lokálneho disku.

  Po vypršaní záväzku starého uzla (predvolaných 15 s, konfigurovateľných podľa potreby) alebo po úmyselnom vypnutí s prevzatím obsluhy ostatné uzly v klástri automaticky prevzímajú špartition: najprv sa atómovým inkrementovaním epochového čísla na vrstve objektového úložiska vytvorí bariéra, ktorá priamo zamietne akékoľvek oneskorené zápisy, ktoré by zo starého uzla mohli zostať, čím sa zabráni rozpadu na dve strany (split-brain); následne sa z objektového úložiska načíta najnovší manifest a prehrajú sa logy ešte nezapísané na disk, čím sa služba rýchlo obnoví.

- Záruka perzistentnosti (nulová strata odobrených transakcií):

  Všetky odobrenia transakcií v relacionálnej databáze — či už ide o jednu špartitionu alebo o viacero — sa vynútene prechádzajú synchronnou cestou hromadného odobrenia: predzapisové záznamy (WAL) viacerých súbežných transakcií sa zlúčia do dávky a klient dostane potvrdenie úspešného odobrenia až po tom, ako sa trvalý zápis do vrstvy objektového úložiska potvrdí.

  V klástri s viacerými uzlami sa logy presúvajú na trvalé úložisko s viaciuzlovou redundanciou na spodnej vrstve; akonáhle klient dostane potvrdenie úspešného `COMMIT`, aj keď by výpočtový uzol o milisekundu stratil napájanie, odobrené dáta sa nikdy nestratia (nulová strata dát), nedokončené transakcie sa po obnove z poruchy automaticky vrútia späť (rollback).

  Spodný kľúč-hodnotový mechanizmus zároveň udržiava voliteľný asynchrónny režim hromadného trvalého zapisu, určený pre cache scenáre, ktoré tolerujú veľmi krátky okno straty dát a usilujú o maximálnu prenosovú kapacitu; štandardné SQL transakcie však vo výchozom nastavení prísne garantujú synchronné trvalé zapisovanie.

## Implementácia distribúovaných transakcií

- Bez centrálskeho časového servera a s viacverziými snímkami:

  AnyDB nezávisí od samostatného centrálskeho časového servera, čím sa eliminuje centrálny jednobodový úzky hrdlo aj dodatočný prechádzkový cyklus pri získavaní časových pečiatok medzi uzlami.

  Každý uzol generuje globálne monotónne rastúce verzné časové pečiatky pomocou hybridných logických hodín (HLC); všetky dáta sa ukladajú vo viacerých verziách podľa kľúča + časovej pečate, čítacie požiadavky priamo čítajú príslušnú verziu snímky, čítanie a zapis sa navzájom neblokujú.

- Lokálny zápisný bufor a ľahké kontrolné body (savepoint):

  Zmeny počas vykonávania transakcie sa najprv ukladajú do lokálnej prekrývacej vrstvy (overlay), takže spodné úložisko sa pred odobrením transakcie nenaruší.

  Vložené `SAVEPOINT` a čiastkový rollback zrušia iba kľúče zmenené danou podtransakciou, náklady sú úmerne množstvu zmien v podtransakcii, čo vyhovuje zložitej obchodnej logike a správe výnimiek.

- Rýchla cesta bez koordinácie pre jednu špartitionu:

  Prevažná väčšina transakcií v jednej databáze alebo jednej špartícii nepotrebuje spúšťať zložité dvojrozdelené odobrenie (two-phase commit).

  Ak pri odobrení všetky zmeny spádajú do tej istej špartitiony, mechanizmus priamo v rámci špartitiony sériovo overí konflikty zápisov a predpoklady; jediný zápis do synchronného hromadného odobrenia logu spôsobí atómový účinok, bez dodatkového stavu transakcie a bez nákladov na medzizuľovú koordináciu.

- Dvojrozdelené odobrenie medzi špartíciami na požiadanie:

  Ak transakcia súčasne mení viacero špartitionov, automaticky prebieha dvojrozdelené odobrenie, kde primárny kľúč slúži ako jediný atómový bod odobrenia:

  Prvá fáza (príprava): súbežne sa do všetkých zúčastnených špartitionov zapisujú trvalé intent locks (zaznamenávajúce polohu primárneho kľúča a čas vypršania) a čakajúce záznamy, s synchronným zapisom na disk; ak ktorákoľvek špartícia zistí konflikt, okamžite sa transakcia preruší a intent locks sa vyčistia.

  Druhá fáza (atómové odobrenie primárneho kľúča): do špartitiony, kde sa nachádza primárny kľúč, sa zapíše stav odobrenia a časová pečať odobrenia, s synchronným zapisom na disk. Akonáhle táto fáza úspešne skončí, celá distribúovaná transakcia sa vyhlási za atómovo efektívnu; aj v prípade, že koordinačný uzol v túto chvílu spadne, následné požiadavky, ktoré narazia na zostávajúce intent locks, automaticky skontrolujú stav primárneho kľúča a buď dokončia odobrenie, alebo vyčistia vypršané uzamknutia.

  Tretia fáza (od účinnosti fragmentácie): paralelne sa zámky zámerov ostatných účastníkov fragmentácie prevedú na oficiálne verzie údajov a záznamy zámkov sa vyčistia.

- Úplná úroveň izolácie a pesimistické riadkové zámky:

  Natívna podpora štandardov PostgreSQL: `READ COMMITTED` (predvolené, každý príkaz číta najnovší odoslaný snímok), `REPEATABLE READ` (izolácia snímku na úrovni transakcie) a distribuované `SERIALIZABLE` (pri odoslaní sa overí čítací súbor a epocha predikátov, čím sa zabráni šikmému zápisu).

  Zároveň podporuje pesimistické riadkové zámky `SELECT ... FOR UPDATE` aj `FOR SHARE`. Pri vysokej konkurencii sa aktualizácie horúcich riadkov priamo zaradia do fronty na získanie zámku, čím sa zabráni zbytočnému opakovaniu pri optimistickom prekusovaní.

## Nekonečné databázy a nekonečné tabuľky

Pri natívnom PostgreSQL sa pri každom vytvorení databázy alebo tabuľky musia vo fileovom systéme vytvoriť nové priečinky, viaceré fyzické súbory a skopírovať systémové katalógy. To zaberá niekoľko MB disku, značné množstvo trvalej pamäte a súborových deskriptorov. Pri vytvorení desiatok tisíc takýchto objektov sa uzol preťaží.

V AnyDB je každá organizácia, databáza a tabuľka iba ľahkou číselnou predponou v jednotnom usporiadanom kľúčovom priestore. Všetky riadkové údaje, indexy aj systémové katalógy sa ukladajú v jednotnom kódovaní kľúč–hodnota.

Vytvorenie databázy alebo tabuľky nevytvára fyzické súbory a neprideluje samostatný proces ani pevný pamäťový pool: prázdna nová organizácia alebo databáza zvýši diskové úložisko iba približne o 1 KB metadát; prázdna nová tabuľka iba o niekoľko stoviek bajtov metadát štruktúry tabuľky.

Metadáta a dátové bloky sa počas prevádzky načítavajú podľa potreby a po uvoľnení sa automaticky odstraňujú. Aj keď v klasteri ležia milióny databáz a tabuliek vytvorených inteligentnými agentmi, ktoré dlhodobo spia, pri neprítomnosti žiadostí je spotreba pamäte takmer nulová. Po príchode žiadosti sa okamžite odpovedá a pri prudkom náraste prevádzky sa rovnaký podkladový mechanizmus fragmentácie automaticky horizontálne rozšíri.

## Plány do budúcnosti

Neskôr sa na rovnakom podklade rozšíri podpora protokolov Valkey, MariaDB a Oracle.

Nejde o jednoduché vloženie viacerých databáz do jedného procesu, ale o dôsledok odlúčenej architektúry na podkladovej úrovni:

- Odlúčenie protokolu od ukladania a vykonávania:

  Objektové úložisko, distribuované transakčné kľúč–hodnotové úložisko, indexy, fulltextové vyhľadávanie aj všeobecné plány a vykonávače SQL sú úplne odlúčené od konkrétnych databázových sieťových protokolov.

  Na pripojenie nového databázového protokolu stačí implementovať príslušný sieťový protokol a prispôsobiť syntaktickú dialektu; overené jadro ukladania a vykonávania možno použiť priamo.

- Jednotná izolácia viacerých zákazníkov a kľúčového priestoru:

  Sieťové počúvanie, izolácia organizácií, overovanie oprávnení a meranie spotreby v reálnom čase boli od začiatku navrhnuté ako abstrakcie podľa typu enginu. Údaje rôznych protokolov sa ukladajú s vlastnými predponami kľúčového priestoru a navzájom sa neovplyvňujú.

  Keď sa v budúcnosti povolia rôzne databázové protokoly, bude naďalej stačiť spravovať len ten istý súbor úložných klasterov a systém prevádzky a údržby, bez potreby samostatného nasadzovania a zálohovania pre každú databázu.

## Ďalší krok

- [Spustenie funkcií a rozširujúce služby](./runtime.md): Zoznámenie sa s bezserverovými funkciami bežiacimi v rovnakom procese, plánovanými úlohami a infraštruktúrou backendu webových stránok.
- [Aktivácia a oprávnenia PostgreSQL](../pg/provision.md): Vytvorenie organizácie, databázy a roly a aktivácia vstavaných rozšírení.
- [Pripojenie a bežné používanie](../pg/usage.md): Používanie `psql`, jazykových ovládačov, vektorového vyhľadávania, plánovaných úloh a dopytov na fakturáciu.
- [Online klaster](../deploy/cluster.md): Nasadenie trojuzlového klastra s vysokou dostupnosťou alebo klastra so separovaným výpočtom a úložiskom.

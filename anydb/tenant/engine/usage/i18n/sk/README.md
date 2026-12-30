# anydb_usage

Hromadovo sa zapisuje čas CPU a zmeny úložiska pre rôzne organizácie do TiKV. Frontendové požiadavky odovzdávajú len prírastky do lokálneho frontu. Služby PostgreSQL a Valkey používajú `UsageReceiver::into_metered` a zapisujú iba podrobnosti fakturácie a pokrok odovzdávania. Diagnostické metriky, napr. prihlásené role, sieťová prevádzka a počet operácií čítania a zápisu, zostávajú v pamäťovom zobrazení správcovského rozhrania.

## Zhrnutie CPU podľa používateľa

Kumulovať skutočné nanosekundy CPU na vlákno podľa organizácie, engine, inštancie databázy, hodiny UTC a identifikátora používateľa databázy. Viacero pripojení, rolí a uzlov s rovnakým identifikátorom sa zlúči. Rozdielne organizácie, enginy alebo inštancie s rovnakým identifikátorom sú nezávislé. Požiadavky bez priradeného identifikátora používateľa sa uvádzajú samostatne. Systémové požiadavky a vyhradené správne databázy sa neúčtujú.

`TiKvUsageStore::cpu_usage` načíta podľa `UsagePeriod` celý hodinový interval pre danú databázu, vrátane počiatku a bez konca. Kumulované nanosekundy všetkých používateľov sa načítajú jednou stránkovanou operáciou v rozsahu kľúčov; hodnota `None` označuje nepriradené využitie. Celkový súčet pre databázu je súčtom všetkých podrobností; samostatná celková položka sa neukladá ani neúčtuje. Jednotky sa prevádzkujú iba pri výstupe: dva príkady po 500 ns spolu robia 1 µs.

`cpu_usage`, `storage_usage` a `database_usage` sú rozhrania na nižšej úrovni na overenie zhody, používajú interval zadaný volajúcou stranou. Zverejnenie výstavy používa `confirmed_usage` a súčasne overuje perzistentný pokrok.

## Overenie zhody celej databázy

`TiKvUsageStore::database_usage` číta CPU aj kapacitu z rovnakého snímkového stavu TiKV. CPU sa číta len v zadanom intervale. Kapacitu sa číta stránkovo podľa vlastníka a hodiny z histórie zmien danej databázy; saldo sa rekonštruuje z čistých zmien pred začiatkom obdobia. Naprieč stránkami sa udržiava len výpočtový stav aktuálneho vlastníka a už zhrnuté merania používateľov.

Napr. ak sa minulý mesiac zapísalo 24 B a prvý deň tohto mesiaca sa nerobila žiadna operácia, stále platí obsadenie 24 B·deň. Toto obdobie sa dopĺňa pri pozadovom čítaní; nie je potrebné zapisovať hodinové záznamy pre nečinnú databázu. Historické zmeny slúžia aj na obnovenie začiatkového salda; kým sa nezavedú prenášacie záznamy, musia byť úplne zachované.

Vrátené hodnoty sú rozdelené podľa identifikátora používateľa do `Share`. CPU patrí výkoncovi, kapacita vlastníkovi. Nepriradené položky sa uvádzajú samostatne. Využitie čítania sa nezapisuje do TiKV; čím viac historických zmien, tým viac čítaní potrebuje prepočet.

## Vypustenie

- `UsageCollector::flush_in` vráta čas do ďalšieho odovzdania. Zaregistrovaný zapisovateľ v bezčinnosti čaká len na nasledujúce celé hodiny UTC; pre každú organizáciu sa nespúšta samostatný časovač. Všetky organizácie v tom istom zberači zdieľajú jednu časovú hranicu.
- Podrobnosti a pokrok zápisu PostgreSQL sú v `<prefix>_pg`, Valkey v `<prefix>_valkey`. Zmeny v každom cieľovom kľúčovom priestore sa zoradia podľa kľúča a odovzdávajú sa v blokoch. Pri opakovaní už odovzdaného batcha sa preskočia dokončené bloky. Medziodstava opakovania je menšia z konfigurovaného cyklu a 5 s; nie je potrebné čakať na nové požiadavky.
- Pri zmiešanom nasadení zosútažia PostgreSQL a Valkey využitie všetkých pracovných jadier každý samostatne. Zdieľajú si zobrazenie na správcovskom rozhraní, pokrok odovzdávania však zapisujú nezávisle. Zobrazenie na správcovskom rozhraní slúži len na monitorovanie; nie je možné ho opätovne zapísať do účtovnosti.

Keď je front plný, PostgreSQL opakuje pred ďalším meraním. Ak opakovanie zistí, že front je stále plný, nové príkazy sa odmietnu, aby zabudovaný volajúci v rámci rovnakej úlohy nečekal, kým sám uvoľní front. Valkey pri prepnutí identity alebo databázy udrží staré priradenie a čaká, kým sa vo fronte neotvorí voľné miesto, a až potom odovzdá. Doba čakania sa nezapočítava do CPU. Pri zlyhaní perzistentácie a dosiahnutí prahu čakajúcich podrobností CPU zberač zastaví čerpanie nových údajov z frontu a odovzdá ich znova podľa pôvodných batchov. Pri vypínaní PostgreSQL sa pomocou `finish_input` vyberie zvyšné dáta z frontu a odovzdá sa posledný batch. Opakovanie batchov spracuje len záznamy, ktoré je ešte možné obnoviť; dáta v pamäti, ktoré neboli odovzdané pred abnormalným ukončením procesu, nie je možné nájsť späť.

## Zapisovať len zmenuté využitie úložiska

Každý proces nezávisle kumuluje lokálne zmeny kapacity. CPU sa za predpokladu odovzdáva hromadne raz za minútu. Ak čistá zmena úložiska dosiahne 128 MB, odovzdá sa na hranici minúty. Zvyšné zmeny sa odložia až do nasledujúcej hodiny UTC. Databázy bez zmien nevytvárajú záznamy. Normálne ukončenie, explicitné vypustenie a tlak kapacity umožňujú predčasné odovzdanie.

## Odstránenie duplikátov na viacerých uzloch

Odstránenie duplikátov sa vykonáva len pre opakované odovzdanie toho istého batcha. Dva uzly, z ktorých každý spotrebuje 5 ms, sa sčítajú na 10 ms, aj keď sú hodnoty rovnaké. Ak sa každý z dvoch uzlov zvýši o 80 MB, zmeny zostanú na lokálnom uzle a odovzdajú sa na celú hodinu; na overenie, či sa prekročilo 128 MB, sa neposielajú žiadne medziuzlové dotazy.

Ak sa každý z dvoch uzlov zvýši o 128 MB, celková zmena má byť 256 MB. TiKV v tej istej transakcii hromadne načíta pokrok odovzdania aj riadky zmien, zlučí a atomárne zapíše. Opakovanie po vypršaní času opäť použije pôvodné číslo batcha. Odovzdané bloky sa preskočia, pri konflikte sa bloky znova načítajú. Každý zapisovateľ musí mať samostatné číslo uzla; rovnaká zmena biznisových údajov sa odovzdá len jednému zapisovateľovi.

- Lokálny odhad používa čisté zmeny nahlásené reláciou a priraďuje ich hodine podľa času zberu. PostgreSQL dočasne počíta dáta riadkov; pri odstraňovaní indexu chýba úplná veľkosť pôvodných hodnôt. Valkey pri prekrytí reťazca počíta čistý rozdiel podľa staršej dĺžky načítanej v transakcii zapísania; hromadné nastavenie rovnakého kľúča sa počíta len posledná hodnota. Kapacita s nejasným priradením sa uvádza samostatne. Zmeny, ktoré sa do odoslania nahlásenia relácie vzájomne vyvážili, nie je možné obnoviť.
- Ak je možné získať každú zmenu, použite `StorageBatch::record` s vlastníkom, časom odovzdania a počtom bajtov pred a po zmene. Potom volajte `advance` na potvrdenú minútu podľa zdroja a ďalej `flush` zberača. Pre rovnaký batch zmien vyberte len jeden zdroj.
- `TiKvUsageStore::storage_usage` vráta koncovú kapacitu a kumulované bajt·milisekundy podľa počiatočnej kapacity a potvrzených celých hodinových intervalov. Dotaz preskočí nečinné obdobia a počíta priamo zo solda a intervalu. Ak sa po zvýšení o 100 MB počas pol hodiny obsah zruší a obe zmeny boli nahlásené, vypočíta sa 50 MB·hod.

## Určenie, či boli nahlásené všetky údaje

Každý uzel každého engine rekurzuje jeden riadok pokroku odovzdania. Pri spustení služby sa volá `register_writer`, ktorý do TiKV zaregistruje časovú značku daného procesu. Pracovné jadro prijíma biznisové požiadavky až po dokončení registrácie. Číslo batcha sa zvýšuje samostatne pre každý cieľový kľúčový priestor; pri prehrávaní nezávisí od spracovania v iných engine. Počas rolovaného uvedenia do prevádzky musí každý súčasne bežiaci zapisovateľ mať samostatné číslo uzla.

Každú celú hodinu `flush_metered` najprv spracuje záznamy vo fronte; pokrok sa aktualizuje až po odovzdaní všetkých blokov. Aj ak daný uzel nemal žiadne využitie, aktualizuje sa len tento jeden riadok. Zberač potvrdzuje podľa odovzdaných prírastkov. CPU odovzdané po uzatvorení obdobia sa priraďuje ešte neuzatvorenej hodine; odhad kapacity sa zapísaná v čase zberu. Zmeny, ktoré sa ešte neodovzdali alebo sa vzájomne vyvážili, nie je možné obnoviť.

`source_progress` vráta číslo uzla a stav. Hodina je koncová hodnota, ktorá nie je zahrnutá v potvrdenom intervale.

- `Starting` znamená, že číslo uzla je zaregistrované a overujú sa časy potvrdenia jednotlivých uzlov daného engine. V tomto bode nie je možné zapisovať využitie. Pri neúspešnom overení sa môže opakovieť s tým istým číslom uzla; nemožno tým vytvoriť medzeru.
- `Active` znamená, že zápis je povolený. Po strate pripojenia uzla pokrok zostane na poslednom potvrdenom stave.
- `Closed` označuje, že odstavenie bolo dokončené. Ak stále existujú zápisové koncové body, nie je potrebné čakať na uzly, ktoré sú už uzavreté. Ak sú všetky uzavreté, prečíta sa najviac posledne potvrdená celá hodina.
- `Gap` označuje prebratie v anomálii, neodčerpanie pri odstavení alebo stratu záznamu kapacity. Zber je možné pokračovať; reštartovanie medzeru automaticky neodstráni.
- `Unknown` označuje existenciu nezaregistrovaného zápisu. Ak neexistujú žiadne záznamy o registrácii alebo je zdroj neznámy, potvrdenie sa odmieta.

`confirmed_usage` v rámci rovnakého snímku TiKV prečíta využitie všetkých uzlov daného engina aj jednej databázy. Ako čas potvrdenia sa vezme minimálna hodnota medzi aktívnymi a uzlami s nedostatočným hlásením. Uzly v procese registrácie môžu tento čas iba obmedziť, samy osebe nedokážu preukázať nulové využitie. Medzera v jednom uzle zabráni všetkým organizáciám v rámci rovnakého engina zverejniť údaje za nasledujúce obdobie. Pri riešení najprv overte číslo uzla, čas a pôvodné podrobnosti, zachovajte postup odosielania a pozastavte vyúčtovanie ovplyvneného obdobia. Oprava medzery a opätovné potvrdenie zatiaľ nie sú prepojené.

Tentoraz sa upravil binárny formát postupu odosielania. Pri prototypovej spoločnej prevádzke sa používa prázdny testovací kľúčový priestor. Čítanie starého formátu vyvolá chybu; staré dávky nemožno priamo znovu spustiť po odstránení riadkov postupu.

Neodoslané údaje v pamäti, opätovný zber rovnakej udalosti viacerými uzlami aj opätovné spustenie po reštartovaní s novým číslom dávky si vyžadujú kalibráciu zo strany nadradeného systému. Odhadované údaje sa nepoužívajú na priame vyúčtovanie.

## Príklad čítania

`examples/read_cpu.rs` demonštruje, ako dôveryhodný backend prečíta potvrdený interval. Príklad iba číta existujúci kľúčový priestor a nevytvára žiadne prostriedky. Koncoví používatelia by mali údaje zisťovať prostredníctvom autorizovaného rozhrania na čítanie faktúr a nemali by distribuovať poverenia TiKV.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Výstup najprv uvádza postup uzlov začínajúcich na `source`, pričom každý nasledujúci riadok postupne obsahuje číslo používateľa databázy a hodnotu v nanosekundách CPU. Číslo používateľa nula označuje nepriradenie. Čísla hodín sa počítajú od unixskej epochy; potvrdený čas v príklade treba nahradiť skutočným časom, do ktorého zdroj odoslal všetky hlásenia.

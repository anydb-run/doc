# Tvorba kontajnerových obrazov AnyDB a ich zverejnenie do verejného úložiska

Ponúka definície kontajnerových obrazov pre viacero architektúr pre AnyDB, konfiguráciu základných služieb a nástroje na automatizovanú kompiláciu aj odosielanie.

Obraz je založený na minimalistickej dynamicky spúšťanej základni, ktorá pri súčasnom znížení veľkosti zachováva schopnosť dynamicky načítavať externé rozširujúce moduly. Pripravený je hneď na pripojenie k distribuovanému clusteru úložiska kľúč–hodnota a na poskytovanie služieb s kompatibilným protokolom.

## Vysvetlenie adresára

- `.dockerignore`: Biely zoznam kontextu zostavenia, ktorý povoľuje iba produkty krížovej kompilácie a priečinok predvolených nastavení.
- `Dockerfile`: Definícia ľahkého runtime obrazu určeného na balenie výstupov pre viacero architektúr
- `Dockerfile.source`: Definícia nezávislého viacfázového zostavenia zo zdrojového kódu pre prostredia bez krížovej kompilácie
- `dist.js`: Skript založený na Bun na kompiláciu pre viaceré architektúry, odosielanie do verejného úložiska a synchronizáciu stránky s prehľadom.
- `conf/anydb.nt`: Predvolená šablóna konfigurácie servera zabalená do obrazu.

## Rýchle spustenie kontajnerového clusteru

Príležitostné skúšanie, orchestrácia prednážok a lokálne vývojové prostredie na jedno kliknutie vrátane administratívnej konzoly boli rozdelené do samostatného podrepozitára. Pre spustenie ho priamo naklónujte:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Spustenie ľahkého démonštracieho clusteru (automaticky sa pripojí ./data/pd a ./data/tikv)
mkdir -p data/pd data/tikv
docker compose up -d

# Alebo spustenie kompletného lokálneho prostredia vrátane integrovanej konzoly pomocou skriptu na vývoj a ladenie na jedno kliknutie
cd dev && ./up.js
```

Ak nemáte prístup k GitHubu, môžete na klonovanie použiť adresu AtomGit: `https://atomgit.com/anydb/docker.git`. Ďalšie informácie o priečinkoch a možnostiach nájdete v [repozitári na nasadenie kontajnerov](https://github.com/anydb-run/docker).

## Výber obrazu a stratégia zostavenia

- Spúšťacia základňa používa neprivilegovanú variantu [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), ktorá zachováva iba minimálne dynamické knižnice a certifikáty potrebné na spustenie, odstraňuje interpret príkazov aj správca balíkov, no zároveň ponecháva schopnosť dynamicky načítavať externé rozširovania.
- Počas kompilácie sa zapnú úplná optimalizácia pri linkovaní, jednotné jednotky kompilácie, stratégia okamžitého ukončenia pri výnimkách a orezávanie symbolov. Na hostiteľskom stroji sa krížovou kompiláciou vytvoria spustiteľné súbory pre dve architektúry a priamo sa nainštalujú do základného obrazu.
- Pokiaľ ide o základnú sadu inštrukcií procesora, stolné a serverové platformy musia podporovať sady inštrukcií AVX2 a AES, zatiaľ čo vstavané systémy a vysokohustotné servery musia podporovať rozšírené šifrovacie a vektorové sady inštrukcií.

## Kompilácia a zverejnenie vo verejnej sieti

### Požiadavky na prostredie

- Runtime prostredie Bun potrebné na spustenie skriptu zverejnenia
- Konfigurácia nástrojového reťazca s určenou nočnou verziou kompilátora Rust a komponentmi zdrojového kódu štandardnej knižnice
- Zig a obalovací zostavovateľ určené na krížovú kompiláciu pre viacero architektúr
- Prostredie kontajnerového enginu s vopred dokončeným overením a prihlásením do cieľového verejného úložiska obrazov

### Jednokrokový postup zverejnenia

Po vstupe do priečinka s balením obrazu môžete podľa potreby vykonať náhľad, oficiálne odoslanie do verejného úložiska, len aktualizáciu stránky s prehľadom alebo lokálne overenie pre jednu architektúru:

```bash
cd anydb/docker/anydb

# Náhľad identifikovaného kontextu, názvu úložiska, verzie a poradia príkazov, ktoré sa majú vykonať
./dist.js --dry-run

# Krížová kompilácia produktov pre dve architektúry, vytvorenie obrazu so zmiešaným zoznamom, odoslanie do verejného úložiska a synchronizácia anglickej stránky s prehľadom
./dist.js

# Len synchronizácia anglickej stránky s prehľadom úložiska na Docker Hub, bez spustenia kompilácie aj odoslania obrazu
./dist.js --readme-only

# Lokálne zostavenie iba obrazu pre aktuálnu architektúru na overenie bez odosielania do verejnej siete
./dist.js --no-push --platforms linux/arm64
```

Vysvetlenie bežne používaných možností skriptu:

- `--image`: Prepíše názov cieľového úložiska obrazu; ak sa neposkytne, uprední sa hodnota premennej prostredia alebo predvolené úložisko aktuálne prihláseného účtu
- `--tag`: Doplní určenú značku zverejňovaného obrazu; predvolene sa zverejnia značka verzie, značka verzie so stručným popisom komitu a predvolená značka najnovšej verzie
- `--platforms`：Prepísanie zoznamu cieľových platforiem zostavenia; predvolene zahŕňa bežné procesorové architektúry osobných počítačov a cloudových hostiteľov
- `--glibc`：Prepísanie prípony minimálnej kompatibilnej verzie cieľovej základnej knižnice
- `--context`：Explicitné určenie názvu kontextu kontajnerového enginu; ak sa nepredá, automaticky sa postupne zistia aktívne uzly
- `--builder`：Prepísanie názvu inštancie multiarchitektúrneho zostavovača
- `--skip-build`：Preskočenie kroku zostavenia kompilátora; priame opätovné zabalenie existujúcich výstupných produktov v miestnom cieľovom adresári
- `--no-push`：Vypnutie akcie zverejnenia do verejnej siete; pri zostavení jednej platformy sa priamo nainštaluje do miestnej knižnice obrazov
- `--readme`: Explicitne určuje cestu k dokumentu použitému na aktualizáciu stránky s prehľadom úložiska Docker Hub (predvolene sa uprednostňuje dokument v koreni repozitára nasadenia; po prekročení limitu sa prejde na vstavaný výlučne anglický zdrojový dokument).
- `--readme-only`: Aktualizuje iba stránku s prehľadom úložiska Docker Hub a preskočí kompiláciu aj odoslanie obrazu.
- `--no-readme`: Po odoslaní obrazu preskočí synchronizáciu stránky s prehľadom úložiska Docker Hub.
- `--dry-run`：Len vypísanie výsledkov analýzy a plánu príkazov bez spustenia skutočného zostavenia alebo zverejnenia obrazu

### Nezávislé viacfázové zostavenie zo zdrojového kódu

V prostredí nepretržitej integrácie bez predinštalovaného nástroja na krížovú kompiláciu môžete v koreni hlavného pracovného priestoru kódu spustiť štandardný súbor s popisom viacfázového zostavenia a dokončiť tak balenie aj odoslanie:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```

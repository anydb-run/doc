# Kontajnerové nasadenie a zverejňovanie obrazov AnyDB

Ponúkame obrazov kontajnerov pre viacero architektúr určený pre AnyDB, lokálny demonštračný orchestrý klaster aj nástroje na zverejnenie vo verejnej sieti.

Obraz je založený na minimalizovanom dynamickom runtime prostredí, ktoré spája kompaktnú veľkosť s možnosťou externého rozšírenia. Po spustení sa dá bez ďalšej konfigurácie pripojiť k klastru TiKV a vyskúšať si služby s protokólmi PostgreSQL, MariaDB aj Valkey.

## Vysvetlenie adresára

- `.dockerignore`: Zoznam povolených položiek v kontexte zostavenia; púšťa len kompilačné výstupy a adresáre predvolených konfigurácií
- `.env`: Premenné prostredia s predvolenými značkami obrazov a mapovanými portmi hostiteľského stroja pre demonštračnú orchestráciu
- `Dockerfile`: Definícia ľahkého runtime obrazu určeného na balenie výstupov pre viacero architektúr
- `Dockerfile.source`: Definícia nezávislého viacfázového zostavenia zo zdrojového kódu pre prostredia bez krížovej kompilácie
- `dist.js`: Skript založený na Bune na krížovú kompiláciu pre viacero architektúr a odoslanie do verejného úložiska
- `docker-compose.yml`: Orchestračný súbor pre jedenúzelový demonštračný klaster s explicitným pripojením adresára perzistentných údajov
- `conf/anydb.nt`: Šablóna konfigurácie hlavnej služby v kontajneri, ktorá sa predvolene pripája k uzlu PD v rovnakej sieti
- `conf/pd.toml`: Konfigurácia služby PD s jediným replikátom
- `conf/tikv.toml`: Konfigurácia úložiska TiKV s zapnutým rozhraním druhej generácie a TTL

## Výber obrazu a stratégia zostavenia

- Spodná runtime platforma používa neprivilegovanú variantu [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), ktorá zachováva iba minimálne dynamické knižnice runtime prostredia a certifikáty, pričom odstraňuje interpret príkazov a správcu balíkov. Tým sa znižuje veľkosť a zároveň si zachováva schopnosť dynamicky načítavať externé rozšírenia PostgreSQL.
- Počas kompilácie sa zapnú úplná optimalizácia pri linkovaní, jednotné jednotky kompilácie, stratégia okamžitého ukončenia pri výnimkách a orezávanie symbolov. Na hostiteľskom stroji sa krížovou kompiláciou vytvoria spustiteľné súbory pre dve architektúry a priamo sa nainštalujú do základného obrazu.
- Pokiaľ ide o základnú sadu inštrukcií procesora, stolné a serverové platformy musia podporovať sady inštrukcií AVX2 a AES, zatiaľ čo vstavané systémy a vysokohustotné servery musia podporovať rozšírené šifrovacie a vektorové sady inštrukcií.

## Spustenie demonštračného klastera

Nasledujúca orchestrácia súčasne spustí uzol plánovania metadát, uzol distribuovaného úložiska kľúč-hodnota a hlavnú službu. Adresár perzistentných údajov sa priamo pripojí k pracovnému adresáru hostiteľského stroja, čo umožňuje sledovať zápisy na disk a zachovať stav aj po znovuzostavení kontajnera.

1. Vytvorte na hostiteľskom stroji adresár pre perzistentné pripojenie a spustite klaster na pozadí:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Mapovanie dátových zväzkov medzi hostiteľským strojom a kontajnerom je nasledujúce:

- `./data/pd` sa pripája k adresáru `/pd-data` uzla plánovania a slúži na perzistentné ukladanie topológie klastera a stavu prideľovania časových pečiatok
- `./data/tikv` sa pripája k adresáru `/tikv-data` uzla úložiska a slúži na perzistentné ukladanie podkladových údajov kľúč-hodnota a protokolov

3. Skontrolujte stav zdravia klastera a zabudované sondy:

```bash
# Zobrazenie stavu spúšťania kontajnerov a kontrol zdravia
docker compose ps

# Spustenie zabudovaných diagnostických nástrojov na overenie konektivity uzla metadát, úložného enginu a počúvania protokolov
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Prístup ku kontrolám zdravia a životaschopnosti na strane správcu
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Pripojte sa k jednotlivým portom počúvania protokolov a vyskúšajte čítanie aj zápis:

```bash
# Pripojenie k portu protokolu PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Pripojenie k portu protokolu MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Pripojenie k portu protokolu Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Zobrazenie perzistentných adresárov, zastavenie a resetovanie údajov:

```bash
# Kontrola súborov perzistentných údajov v pripojenom adresári hostiteľského stroja
ls -lh data/tikv data/pd

# Zastavenie a odmontovanie iba kontajnera so zachovaním údajov na disku hostiteľského stroja pre nasledujúce obnovenie
docker compose down

# Vymazanie lokálneho adresára údajov pri potrebe úplne nového inicializovania klastera
rm -rf data/pd data/tikv
```

Ak je na hostiteľskom stroji povolený samostatne pomenovaný kontext démona, pred spustením príkazu orchestrácie pridajte parameter `--context` alebo exportujte príslušnú premennú prostredia.

## Kompilácia a zverejnenie vo verejnej sieti

### Požiadavky na prostredie

- Runtime prostredie Bun potrebné na spustenie skriptu zverejnenia
- Konfigurácia nástrojového reťazca s určenou nočnou verziou kompilátora Rust a komponentmi zdrojového kódu štandardnej knižnice
- Zig a obalovací zostavovateľ určené na krížovú kompiláciu pre viacero architektúr
- Prostredie kontajnerového enginu s vopred dokončeným overením a prihlásením do cieľového verejného úložiska obrazov

### Jednokrokový postup zverejnenia

Po prechode do adresára kontajnera možno podľa potreby vykonať náhľad, oficiálne odoslanie do verejnej siete alebo lokálne overenie pre jednu architektúru:

```bash
cd anydb/docker/anydb

# Náhľad identifikovaného kontextu, názvu úložiska, verzie a poradia príkazov, ktoré sa majú vykonať
./dist.js --dry-run

# Krížová kompilácia výstupov pre dve architektúry, vytvorenie obrazu so zmiešaným zoznamom a odoslanie do verejného úložiska
./dist.js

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
- `--dry-run`：Len vypísanie výsledkov analýzy a plánu príkazov bez spustenia skutočného zostavenia alebo zverejnenia obrazu

### Nezávislé viacfázové zostavenie zo zdrojového kódu

V prostredí nepretržitej integrácie bez predinštalovaného crosskompilátora možno v koreňovom adresári pracovného priestoru kódu spustiť štandardný súbor popisujúci viacfázové zostavenie a dokončiť zabalenie a zverejnenie:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```

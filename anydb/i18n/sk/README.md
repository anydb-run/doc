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

  Vzhľadom na nekonečné mikróbázy, ktoré sa kedykoľvek dajú vytvoriť a dlhodovo zostávajú v spánku, je hardvér preťažený – siahame po ňom len málo.

- Vysoká zložitosť prevádzky:

  So znižovanými nákladmi na vývoj sa „jedno vetou postaviť web“ stáva bežnou praxou.

  Zriaďovanie prostredí a nastavovanie kľúčov pre agentov sa stáva novou prevádzkovou nákladovkou.

  Databázy, objektové úložisko, domény, certifikáty, e-maily, plánované úlohy – a tak ďalej a ďalej.

  Každá služba pôsobí vlastným smerom, náklady na údržbu sú vysoké.

- Obmedzená škálovateľnosť:

  Riešenia typu [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) sú postavené na SQLite a objektovej pamäti – hoci štartujú ľahko, kapacita jednej databázy je stropovaná na 10 GB a zápis je viazaný na sériový jednobodový kanál.

  Stačí, aby hociktorá ľahko vytvorená aplikácia zaznamenala prudký nárast premávky a dát, a hneď narazí na architektonickú stropnú hranicu kapacity aj prechodového výkonu.

Nová éra vyžaduje novú architektúru.

AnyDB bol stvorený práve pre tento účel: postavený od základov v jazyku Rust, kompletný celoštackový základ navrhnutý špeciálne pre éru umelej inteligencie, schopný podporovať nekonečné databázy.

AnyDB = objektové úložisko + databáza + serverless runtime pre funkcie + plánované úlohy + e-mailový server + automatizované vyžiadanie certifikátov + riešenie domén + …

## Výhody architektúry

### Podpora nekonečných databáz a nekonečného počtu tabuliek

Tradičné databázy pri každom vytvorení databázy či tabuľky musia v súborovom systéme založiť nový adresár a viacero fyzických súborov, skopírovať systémové adresáre, čím obsadzujú niekoľko MB disku, značné množstvo pamäte a súborových handle; pri desaťtisícoch tabuliek uvalia uzel doslova do kolapsu.

V AnyDB je každá organizácia, databáza aj tabuľka len ľahký číslovaný prefix v jednotnom kľúčovom priestore – nevytvárajú sa fyzické súbory, nedefinujú sa samostatné procesy ani fixné pamätové siete.

Nová prázdna organizácia alebo prázdna databáza pridá na disk len cca 1 kB metadát; nová prázdna tabuľka len niekoľko stoviek bajtov metadát.

Dáta aj metadáta sa načítavajú na požiadanie a v nečinnosti sa automaticky vyhadzujú: aj keď v klaстере leží niekoľko miliónov databáz a tabuliek vytvorených agentmi, ktoré dlhodovo zostávajú v spánku, pamäťová záťaž pri absencii požiadaviek je takmer nulová a po príchode požiadavky sa systém okamžite odozve.

### Jeden základ pokrýva celý technologický stack a znižuje náklady na prevádzku

Jedinečný image zoskupuje všetky schopnosti potrebné pre kompletný webový back-end – aktivujte ich podľa potreby:

- Distribuovaná relačná databáza (kompatibilná s PostgreSQL, so zabudovaným vektorovým a fulltextovým vyhľadávaním)
- Objektové úložisko kompatibilné s S3
- Serverless runtime pre funkcie
- Distribuované plánované úlohy
- E-mailový server
- Automatizovaná žiadosť o certifikáty
- Autoritatívne riešenie domén (DNS)

Už nie je potrebné opakovane nastavovať kľúče medzi desiatkami externých cloudových služieb. Pre každú organizáciu možno jednotne prideľovať oprávnenia, nastavovať limity a všetko jedným kliknutím odvolať.

Integráciou serverless runtime, databázového engine a objektového úložiska do jedného procesu sa priamo eliminuje medzizlužobná komunikácia a dosahuje sa významný prírastok výkonu:

- Úspora viacerych sietových skokov a bránisk:

  V tradičných cloudových architektúrach musí funkcia na prístup k databáze prechádzať sieťou, TLS handshake a proxy poolom spojení (v rámci jedného DC typicky 1 – 5 ms, medzi zónami alebo cez HTTP bránisko často 10 – 30 ms); čítanie a zápis do cloudového objektového úložiska zo strany funkcie alebo databázy navyše prechádza HTTPS, signovaným overovaním a forwardovaním cez bránisko (jednotlivé operácie 10 – 50 ms, v dlhom chvoste často 50 – 150 ms).

  Jednotlivá obchodná požiadavka, ktorá zahŕňa niekoľko databázových dotazov a jedno až dve operácie so súbormi, stratí len na sietových retných cestách medzi službami desiatky až stovky milisekúnd.

- Priamy prístup v procese – výrazné zrýchlenie end-to-end:

  AnyDB integruje zabudovaný `workerd` runtime pre funkcie, databázový engine a objektové úložisko do toho istého procesu a zdieľa jednotný `hio` event loop. Prístup funkcie k databáze, objektovému úložisku a udalostným triggerom v danom uzle prebieha priamo v procese – nula HTTP, nula ďalších šifrovaných handshake, nula externého brániskového forwardovania.

  V rámci jedného uzla klesne jednorazový dotaz do databázy aj čítanie/zápis objektov na úroveň 0,1 – 0,5 ms (medziuzel v klaстере cez internú sieť QUIC 0,5 – 2 ms).

  V porovnaní s tradičnou architektúrou skladanou z viacerých služieb sa latencia jednotlivých komunikácií s úložiskom a databázou zníži o 10- až 50-násobok; pri typických rozhraniach a agentických úlohách, kde jedna požiadavka zahŕňa viaceré databázové dotazy, čítanie/zápis súborov a vyvolanie callbackov, sa end-to-end rýchlosť odozvy zvyčajne zvýši o 5- až 20-násobok a aj dlhý chvost latencie pri vysokom konkurencii sa výrazne zúži.

### Výrazné zníženie nákladov na úložisko

- Objektové úložisko: korekčné kódovanie a vrstvená priehľadná kompresia

  V porovnaní s tradičnými tromi kópiami, ktoré vyžadujú 3-násobný objem disku, korekčné kódovanie stačí len 1,5-násobok (malé klastry `2+1`, `4+2`) alebo 1,25-násobok (veľké klastry `8+2`, `16+4`) – samotný spôsob redundancy ušetrí 50 – 58 % a viac miesta.

  Pridaním vrstvenej priehľadnej kompresie `mzstd` (čisto v Raste) a LZ4 sa pri logoch, JSON a textových objektoch typicky ušetrí ďalších 50 – 75 % (už skomprimované audio, video a obrázky sa automaticky preskočia, čím sa neplytva výpočtovým výkonom).

- Relačná databáza: výrazné zníženie nákladov v porovnaní s tradičným PostgreSQL s tromi kópiami

  Tradične vysoko-dostupný PostgreSQL sa zvyčajne nasadzuje ako jeden primár s dvoma sekundárnymi – tri kópie; dáta tabuľok, indexy aj logy sa musia ukladať v troch kompletných kopiách.

  Okrem toho PostgreSQL vo výchozom nastavení spúšťa kompresiu jednotlivých hodnôt (TOAST, pomocou `pglz` alebo `lz4`) len pre stĺpce nad 2 kB; bežné menšie riadky, krátke texty aj indexové stránky v bežných operáciách zostávajú vo výchozom stave prakticky nekomprimované.

  AnyDB komprimuje tabuľky aj indexy ako celé dátové bloky vrstvenou stratégiou (teplá vrstva LZ4, teplej-chladsia vrstva s vyšším pomerom kompresie `mzstd` so zdieľaným slovníkom), potom ich zapisuje podľa korekčných kódov (1,5-násobok alebo 1,25-násobok) a backend spája len raz.

  Komplexný pomer kompresie a výhoda korekčných kódov: aj keď je prevážna časť údajov dlhý text (v PostgreSQL už aktivovaná TOAST kompresia), celková disková záber bude typicky len 1/3 až 1/5 tradičných troch kópií; ak ide o bežné krátke riadky s viacerými indexmi, disková záber klesne až na 1/5 – 1/10.

### Prekonanie limitov jednej databázy a plynulé horizontálne škálovanie

- Nízka vstupná záťaž bez presunu databáz pri prudkom náraste:

  AnyDB je na svojom základe prirodzene založený na distribuovanom úložisku s šikovaním (sharding).

  Mikrodatabázy vytvorené na počkanie sa pri prudkom náraste prevádzky automaticky rozširujú naprieč fragmentmi a uzlami, bez potreby vypnutia, rozdelenia alebo migrácie medzi engine.

- Stateless výpočtová vrstva:

  Všetky perzistentné údaje sa uskladňujú v vrstve objektového úložiska; výpočtové uzly si lokálne ponechávajú len akcelačnú cache, ktorá sa kedykoľvek dá zahodiť.

  Výpočtové uzly sa môžu podľa prílivu/odtoku kedykoľvek škálovať nahor aj nadol; aj pri neočakávanom výpade nie je potrebné zachraňovať lokálny disk – po vypršaní nájmu (výchozo 15 s, konfigurovateľné) ostatné uzly automaticky preberú úlohu a žiadne commitnuté transakcie sa nestratia.

- Podpora horúceho škálovania:

  Úložiskové uzly aj úložiskové pooly podporujú online rozširovanie bez prerušenia – nie je nutné vypnúť službu, presúvať údaje ani prebudovať staré dáta.

  Príklad: na štarte sa z 3 strojov vytvoril `2+1` úložiskový pool; keď dáta rastú a pridajú sa nové stroje, stačí ihneď pripojiť nový pool s úspornejším pomerom `8+2` a zvýšiť jeho váhu – nové údaje budú automaticky tečieť do nového poolu.

  Keď je potrebné stiahnuť staré stroje, stačí znížiť váhu starého poolu na 0; backend automaticky s obmedzenou rýchlosťou presunie staré údaje do nového poolu a pri tom uvoľní priestor pre online čítanie/zápis – po presune starý pool možno bezpečne vyradiť.

- Oddelenie pozadového zlúčenia od online dopytov:

  Náročná disková kompaktácia údajov a zber nepotrebných dát sa dá odstrihnúť na nezávislé, lacnejšie stroje a spúšťať asynchrone – bez krádeže výpočtového výkonu ani diskového pásma pre online dotazy, čím sa udržiava stabilná latencia aj pri vysokom konkurencii.

### Vlastný základený runtime a spánok spojení

- Vlastný asynchrónny runtime a sieťová knižnica:

  Základná vrstva je postavená na vlastnej knižnici [hio](https://atomgit.com/anydb/hio), ktorá komplečne pokrýva asynchrónne plánovanie, I/O súborov a sieťové stacky TCP, UDP, TLS, HTTP a QUIC; na Linuxe sa výchozo povoľuje `io_uring` s automatickou kompatibilitou s `epoll`.

  Architektúra s jedným vláknom na každé jadro: pracovné vlákna sú viazané 1:1 na CPU jadrá, každé jadro má exkluzívny event loop a pamäťový pool, čím sa odstráni konkurencia zámkov a prepínanie kontextu v horúcej ceste.

  V porovnaní na 11 skutočných zariadeniach s rôznymi platformami a v 103 benchmarkových scenároch dosahuje v porovnaní s bežnými asynchrónnymi runtime v Ruste priemerné zrýchlenie ×1,4.

- Obrovské množstvo nečinných pripojení takmer nezaberá pamäť:

  Meranie na Linuxe: 20 000 neaktívnych TCP spojení obsadí len 311,2 KiB heap pamäte – čo zodpovedá 15 bajtom na spojenie.

  Ak spojenie prejde do nečinnosti, systém uvoľní jeho čítacie a zápisové buffer aj exekučný kontext; ponechá sa len minimálny marker na naslúchanom porte, čím sa prestane plytvať pamäťou.

  U dlhodobo neaktívnych spojení sa stav relácie ďalej konsoliduje a balí dohromady; uvoľnená fyzická pamäť sa periodicky upratuje a vracia sa operačnému systému.

  V momente, keď klient pošle novú požiadavku, systém sa okamžite prebudí a obnoví kontext – pre obchodné procesy je to neviditeľné.

## Rýchly štart

Spustenie jednouzelovej inštancie s persistentým zväzom jedným Docker príkazom (heslo nahraďte vlastným):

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

Ďalšie informácie o lokálnom vývoji, health checkoch a Compose orchestri nájdete v [Vývojové prostredie](./deploy/dev.md); inštaláciu binárky na productívnom stroji a vysoko-dostupný klastr nájdete v [Productívny klastr](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` slúži len na nastavenie predvolkaného hesla PostgreSQL; ak chcete súčasne inicializovať kľúč prístupu S3 úložiska objektov, pozrite si [Inicializácia a správa prístupových údajov](./deploy/init.md).

## Navigácia v dokumentácii

- [Prehľad architektúry](./arch/overview.md): vrstvové usporiadanie celého technického steku, spravovanie viacerých nájomcov a mechanizmy zosúladenia jednotlivých vrstiev do jediného procesu.
- [Vrstva úložiska objektov](./arch/storage.md): kompatibilita s protokolom S3, erasure coding, vrstvové kompresovanie, online rozširovanie, konsenzusné smerovanie a priamy zápis na syrové disky.
- [Vrstva relačnej databázy](./arch/db.md): kompatibilita s PostgreSQLom, kľúčovo-hodnotový engine orientovaný na objekty, dvojúrovňové kešovanie, bezstavový výpočet a distribuované transakcie.
- [Vykonačné prostredie funkcií a rozšírené služby](./arch/runtime.md): zabudované vykonačné prostredie funkcií `workerd`, distribuované plánované úlohy, e-mail, certifikáty a riešenie doménových mien.
- [Vývojové prostredie](./deploy/dev.md): rýchle spustenie jedného uzla cez Docker, overenie perzistentnosti, spravovanie viacerých organizácií a orchestračia pomocou Compose.
- [Produkčné klastre](./deploy/cluster.md): inštalácia binárneho balíka pre Linux a nasadenie cez systemd, vysokodostupný trojuglový cluster s oddeleným úložiskom a výpočtovou vrstvou.
- [Inicializácia a správa prístupových údajov](./deploy/init.md): heslo na jednotlivom uzle, inicializácia všetkých engineov (kľúče PostgreSQL a S3) a obnova root správcu.
- [Rozdelenie rolí riadiacej roviny a tokeny](./deploy/control.md): rozdelenie úloh medzi databázové a HTTP rozhrania a jednotný tokenový model
- [Aktivácia a oprávnenia PostgreSQL](./pg/provision.md): Správa viacerých organizácií a databáz, pridelenie rolí a zabudované rozšírenia.
- [Aktivácia a nasadenie objektového úložiska](./storage/provision.md): Pooly úložiska, prístupové kľúče, pripojenie klientov a online rozšírenie kapacity.
- [Aktivácia a nasadenie runtime pre funkcie](./fn/provision.md): Publikovanie funkcií, volanie spúšťačov a viazanie v procese.
- [Príručka konfiguračných súborov](./deploy/config.md): Úplné popisy súboru `node.nt`, voliteľných súborov `.nt` pre jednotlivé role a premenných prostredia.
- [Rozklad doménového mena](./dns/provision.md): Autoritatívne zóny a záznamy, dynamicke syntetizované záznamy e-mailu.
- [Automatizácia certifikátov](./cert/provision.md): Automatické vydávanie a obnovovanie cez ACME, načítanie za chodu a odosielanie na viac koncov.
- [Poštová služba](./mail/provision.md): Aktivácia poštovej domény, DKIM, smerovanie a presmerovanie a účty na odosielanie.

## Vytvorenie zo zdrojového kódu

Ak potrebujete podľa role zmenšiť veľkosť binárneho súboru alebo sa zúčastniť vývoja jadra, môžete priamo naklonovať open-source repozitár `anydb` a zostaviť ho (predtým nainštalujte nástrojový reťazec Rust a [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Stiahnutie pevne priradeného samostatného workerd (potrebné na riešenie závislostí pracovného priestora aplikácie)
./sync.js

# Zostavenie serverovej časti (anydbd) a príkazového riadka (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Predvolený build už obsahuje PostgreSQL, S3, objektové úložisko, distribuovanú kľúč–hodnotu, konsenzus, plánované úlohy, rozklad doménového mena a poštovú schopnosť – nie je potrebné inštalovať Bazel. Ak chcete zahrnúť aj bezserverový runtime pre funkcie (`workerd`), po inštalácii Bazelu stačí aktivovať vlastnosť `worker_workerd`.

Príklady nezávislých zostavení podľa kombinácie úloh:

```sh
# Vytvorte iba úložnú základňu (objekty, kľúč-hodnota, konsenzus a kompaktácia)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Vytvorte iba bránu PostgreSQL a S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Ak sa chcete zúčastniť vývoja a spustiť testovú sadu, spustite `./init.sh` na inštaláciu zdieľaných vývojových skriptov a potom `./test.sh`; pred zostavením môžete použiť `./sync.js --dry-run` na predbežnú kontrolu adresára pracovného priestora. Ďalšie informácie o overovaní pracovného priestora, testovaní podľa modulov a offline zostavaní nájdete v [Zostavenie a testovanie v jednom repozitári](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Súvisiace repozitáre a ďalšie zdroje

- [Oficiálne obrazy na Docker Hub](https://hub.docker.com/r/anydb/anydb): vopred zostavené obrazy pre architektúry Linux AMD64 a ARM64.
- [Orchestrácia kontajnerov a vývojové prostredie na jedno kliknutie](https://github.com/anydb-run/docker): orchestrácia vývoja pre samostatné aj dvoj-databázové prostredia, referenčné prostredie s natívnym PostgreSQL a webová konzola.
- [Sada testov kompatibility](https://atomgit.com/anydb/compat): end-to-end overenie kompatibility s reálnymi ovládačmi a open-source aplikáciami.
- [Pracovný priestor na hodnotenie výkonu](https://atomgit.com/anydb/bench): benchmarkové testy s kombinovanou záťažou YCSB, TPC-H a objektového úložiska.

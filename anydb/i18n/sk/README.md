<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sk/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sk/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sk/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sk/mobile.24.svg" width="100%" alt="Vyskúšajte distribuovanú databázu AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

V ére umelej inteligencie sa hlavnými používateľmi databáz stávajú agenty, nie ľudia.

Jedna konverzácia, jedna úloha, jedno vygenerovanie aplikácie – databázy sa vytvárajú kedykoľvek a kdekoľvek a neustále rastú.

Tento nový model nekonečných databáz priamo preráža architektúru tradičných databáz:

- Neúnosné objemy mikrodatabáz:

  Tradičné databázy priraďujú procesy, zdieľanú pamäť a pooly pripojení podľa inštancií – aj bežiaci naprázdno zabierajú veľa pamäte.

  Vzhľadom na nespočetné mikrodatabázy, ktoré sa vytvárajú kedykoľvek a dlhodobo spia, zostáva hardvér bezmocný a môže len obdivovať rozmer výzvy.

- Vysoká zložitosť prevádzky:

  So znižovanými nákladmi na vývoj sa „jedno vetou postaviť web“ stáva bežnou praxou.

  Zriaďovanie prostredí a nastavovanie kľúčov pre agentov sa stáva novou prevádzkovou nákladovkou.

  Databázy, objektové úložisko, domény, certifikáty, e-maily, plánované úlohy – a tak ďalej a ďalej.

  Každá služba pôsobí vlastným smerom, náklady na údržbu sú vysoké.

- Obmedzená škálovateľnosť:

  Riešenia typu [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) sú postavené na SQLite a objektovej pamäti – hoci štartujú ľahko, kapacita jednej databázy je stropovaná na 10 GB a zápis je viazaný na sériový jednobodový kanál.

  Stačí, aby hociktorá ľahko vytvorená aplikácia zaznamenala prudký nárast premávky a dát, a hneď narazí na architektonickú stropnú hranicu kapacity aj prechodového výkonu.

Nová éra vyžaduje novú architektúru.

AnyDB vzniklo práve na tento účel. Je postavené od nuly v jazyku Rust a ako celokomplexná základňa pre neobmedzené databázy bolo navrhnuté špeciálne pre éru umelej inteligencie.

AnyDB = objektové úložisko + databáza + serverless runtime pre funkcie + plánované úlohy + e-mailový server + automatizované vyžiadanie certifikátov + riešenie domén + …

## Výhody architektúry

### Podpora neobmedzeného počtu databáz a tabuliek

Každé vytvorenie databázy alebo tabuľky v tradičnom databázovom systéme si vyžaduje založiť nový adresár a viacero fyzických súborov v súborovom systéme, skopírovať systémové adresáre, čím sa zaberá niekoľko MB disku, nemalé množstvo pamäte a súborových deskriptorov. Pri desiatkach tisíc takýchto objektov by bol uzel zahliadnutý.

V AnyDB predstavuje každá organizácia, databáza aj tabuľka iba ľahkú číselnú predponu v jednotnom kľúčovom priestore. Nevytvárajú sa žiadne fyzické súbory ani nepridelujú samostatné procesy či pevne stanovené pamäťové pooly.

Vytvorenie prázdnej organizácie alebo prázdnej databázy zvýši využitie disku len o približne 1 KB metadát; vytvorenie prázdnej tabuľky o niekoľko stoviek bajtov metadát.

Dáta aj metadáta sa načítavajú podľa potreby a pri nečinnosti sa automaticky odstraňujú. Aj keď by sa v klasteri nachádzali milióny databáz a tabuliek vytvorených inteligentnými agentmi, ktoré dlhodobo spia, pri absencii požiadaviek je spotreba pamäte takmer nulová a po príchode požiadavky sa okamžite reaguje.

### Jeden základ pokrýva celý technologický stack a znižuje náklady na prevádzku

Jedna obrazová verzia obsahuje kompletné komponenty backendu webovej stránky, ktoré možno aktivovať podľa potreby:

- Distribuovaná relačná databáza (kompatibilná s PostgreSQL, so zabudovanou podporou vektorov a fulltextového vyhľadávania)
- Operácie čítania a zápisu kľúč-hodnota v Valkey, skripty Lua a iba čitateľné repliky
- Úložisko objektov kompatibilné so S3
- Bezserverový runtime funkcií
- Distribuované plánované úlohy
- Poštový server
- Automatizované vybavovanie certifikátov
- Autoritatívne riešenie DNS

Centralizované spravovanie oprávnení, limitov a obnovenia všetkých služieb v rámci jednej organizácie.

Spojenie bezserverového runtime funkcií, databázového engina a objektového úložiska do jediného procesu úplne odstraňuje náklady na medzislužbovú komunikáciu a prináša citeľné zvýšenie výkonu:

- Odpadnú náklady na viaceré sieťové skoky a brány:

  V tradičnej cloudovej architektúre musí funkcia pri prístupe do databázy prejsť sieťou, absolvovať TLS handshake a prejsť cez proxy konekčného poolu (v rovnakom dátovom centre zvyčajne 1 až 5 ms, medzi regiónmi alebo cez HTTP bránu často 10 až 30 ms). Pri čítaní alebo zápise funkciou či databázou do cloudového objektového úložiska navyše prebieha HTTPS, podpisové overenie a preposlanie cez bránu (jeden cyklus 10 až 50 ms, dlhý chvost často 50 až 150 ms).

  Ak jedna obchodná požiadavka obsahuje len niekoľko prístupov do databázy a jedno až dve operácie so súbormi, samotné cesty medzi službami môžu spotrebovať desiatky až stovky milisekúnd.

- Priame pripojenie v rámci procesu výrazne znižuje oneskorenie:

  AnyDB integruje zabudovaný runtime funkcií `workerd`, databázový engin a objektové úložisko do jediného procesu, pričom všetky zdieľajú rovnaký eventový cyklus `hio`. Funkcie pristupujúce k databáze, objektovému úložisku a spúšťačom udalostí na rovnakom uzle používajú priamo vnútroprocesové kanály – bez HTTP, bez dodatočného šifrovacieho handshake a bez preposielania cez externú bránu.

  Jednotlivé prístupy do databázy a objektového úložiska na rovnakom uzle klesnú na úroveň 0,1 až 0,5 ms (medziuzlové priame spojenie QUIC cez internú sieť v klasteri sú len 0,5 až 2 ms).

  V porovnaní s tradičnou architektúrou zostavenou z viacerých služieb možno oneskorenie jednej komunikácie so skladovaním a databázou znížiť 10- až 50-násobne. Pri bežných rozhraniach a úlohách inteligentných agentov, ktoré v rámci jednej požiadavky postupne čítajú z databázy, zapisujú a čítajú súbory a spúšťajú spätné volania, sa celková rýchlosť odozvy zvyčajne zvýši 5- až 20-násobne a pri vysokej súbežnosti sa výrazne zúži aj dlhý chvost oneskorení.

### Výrazné zníženie nákladov na úložisko

- Objektové úložisko: erózny kód a vrstvená transparentná kompresia

  Tradičné trojité replikovanie zaberá 3-násobok priestoru na disku, zatiaľ čo erózny kód potrebuje iba 1,5-násobok (pri malých klasteroch `2+1`, `4+2`) alebo dokonca 1,25-násobok (pri veľkých klasteroch `8+2`, `16+4`). Už samotný spôsob redundancie tak ušetrí 50 % až vyše 58 % priestoru.

  Keď sa k tomu pridá vrstvená transparentná kompresia `mzstd` a LZ4 (implementovaná úplne v Ruste), pri logoch, objektoch vo formáte JSON a textových údajoch možno zvyčajne ušetriť ďalších 50 % až 75 % (už komprimované audio, video a obrázky sa automaticky preskočia, aby sa nemárnila výpočetná kapacita).

- Relačná databáza: výrazné zníženie nákladov oproti tradičnej trojitej replike PostgreSQL

  Tradične nasadzovaná vysokodostupná PostgreSQL používa jednu primárnu a dve sekundárne inštancie, teda trojitú repliku, pričom údaje tabuliek, indexy aj logy sa ukladajú v troch úplných kópiách.

  Navyše PostgreSQL predvolene spúšťa kompresiu jednotlivých hodnôt (TOAST, pomocou `pglz` alebo `lz4`) iba pri veľkých poliach väčších než 2 KB. Bežné obchodné tabuľky s množstvom malých riadkov, krátkych textov a indexových strán sa preto v zásade nekomprimujú.

  AnyDB komprimuje tabuľky a indexy ako celky po dátových blokoch pomocou vrstvenej kompresie (teplá vrstva používa LZ4, teplá a studená vrstva `mzstd` s vyšším kompresným pomerom a podporou zdieľaných slovníkov) a následne ich zapisuje na disk podľa erózneho kódu (1,5- alebo 1,25-násobok). Pozadie navyše potrebuje vykonať iba jednu zlúčeniu.

  Kombináciou kompresného pomeru a výhod erózneho kódu: aj keď prevládajú veľké textové údaje (PostgreSQL už spustila kompresiu TOAST), celkové využitie disku je zvyčajne len jedna tretina až jedna pätina priestoru tradičnej trojitej repliky. Ak prevažujú bežné malé riadky a početné indexy, môže klesnúť dokonca na jednu pätinu až jednu desatinu.

### Prekonanie limitov jednej databázy a plynulé horizontálne škálovanie

- Nízka vstupná záťaž bez presunu databáz pri prudkom náraste:

  Základ AnyDB je od počiatku postavený na distribuovanom fragmentovanom úložisku.

  Mikrodatabázy vytvorené jednoducho sa pri prudkom náraste prevádzky automaticky rozširujú naprieč fragmentmi a uzlami, pričom celý proces prebieha online bez odstávky.

- Bezstavová výpočetná vrstva:

  Všetky trvalé údaje sú uložené vo vrstve objektového úložiska; výpočetné uzly si lokálne uchovávajú iba zrýchľovaciu vyrovnávaciu pamäť, ktorú možno kedykoľvek zahodiť.

  Počítacie uzly možno podľa potreby kedykoľvek pridávať alebo odoberať. Po výpadku uzla ho po uplynutí prenájmu (štandardne 15 sekúnd, nastaviteľne) automaticky prevezmú ostatné uzly a žiadne odoslané transakcie sa nestratia.

- Podpora rozširovania za chodu:

  Uzly úložiska a úložiskové pooly podporujú online rozširovanie. Počas rozširovania pokračuje čítanie a zápis bez prerušenia a staré údaje zostávajú na pôvodných miestach.

  Napríklad na začiatku možno na 3 strojoch vytvoriť úložiskový pool `2+1`. Po pridaní nových strojov v priebehu rastu údajov možno priamo pripojiť nový pool s úspornejším pomerom `8+2` a zvýšením jeho váhy sa nové údaje automaticky presmerujú doňho.

  Ak je potrebné starý pool vypnúť, znížte jeho váhu na 0, čím prejde do stavu `Draining` a prestane prijímať nové zápisy. Existujúce údaje sa naďalej čítajú, pokiaľ aspoň `K` fragmentov zostane dostupných. Automatická migrácia údajov medzi poolmi zatiaľ nie je integrovaná na strane servera.

- Oddelenie pozadového zlúčenia od online dopytov:

  Zlučovanie údajov a odstraňovanie nepotrebných údajov, ktoré intenzívne zaťažujú disk, možno presunúť na samostatné lacnejšie stroje a spúšťať ich asynchrónne. Tým sa neovplyvňuje výpočetná kapacita ani disková šírka pásma potrebná pre online dotazy a latencia pri vysokej konkurencii zostáva stabilná.

### Vlastný základný runtime a uspávanie pripojení

- Vlastný asynchrónny runtime a sieťová knižnica:

  Základ tvorí vlastná knižnica [hio](https://atomgit.com/anydb/hio), ktorá úplne pokrýva asynchrónne plánovanie, vstupno-výstupné operácie so súbormi a sieťové stohy TCP, UDP, TLS, HTTP a QUIC. Pod Linuxom sa predvolene používa `io_uring` a automaticky sa prispôsobuje aj `epoll`.

  Používa sa architektúra s jedným vláknom na jedno jadro, pričom pracovné vlákna sú jednoznačne priradené k jadrám CPU. Každé jadro má vlastný eventový cyklus a pamäťový pool, čím sa na kritických cestách eliminuje pretekanie o zámky medzi jadrami aj prepínanie kontextu.

  V porovnaní na 11 skutočných zariadeniach s rôznymi platformami a v 103 benchmarkových scenároch dosahuje v porovnaní s bežnými asynchrónnymi runtime v Ruste priemerné zrýchlenie ×1,4.

- Obrovské množstvo nečinných pripojení takmer nezaberá pamäť:

  Merania na Linuxe ukazujú, že 20 000 nečinných TCP pripojení zaberá iba 311,2 KiB heapovej pamäte, čo predstavuje 15 bajtov na jedno pripojenie.

  Počas nečinnosti pripojenia systém uvoľní vyrovnávacie pamäte čítania a zápisu aj kontexty vykonávania a ponechá iba veľmi malú značku, ktorá pokračuje v počúvaní portu.

  Ak pripojenie dlhší čas nevykazuje žiadnu aktivitu, jeho stav relácie sa ďalej centralizovane zabalí. Uvoľnená fyzická pamäť sa pravidelne usporiada a vráti operačnému systému.

  Len čo klient pošle novú požiadavku, systém pripojenie okamžite prebudí a obnoví jeho stav, pričom aplikácia si nič nevšimne.

## Rýchly začiatok

Jediným príkazom v Dockeri spustíte jednouzlovú inštanciu s trvalým zväzkom (heslo nahraďte svojím):

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:6379:6379 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Miestne mapované porty slúžia na tieto účely:

- `127.0.0.1:5432`: vstupný bod protokolu PostgreSQL, kompatibilný s `psql` a štandardnými ovládačmi; používateľ aj databáza majú predvolene hodnotu `anydb`.
- `127.0.0.1:6379`: vstupný bod protokolu Valkey (kompatibilný s klientmi Redis), overovanie prebieha podľa čísla zdroja a tokenu tenantu.
- `127.0.0.1:9000`: HTTP brána objektového úložiska kompatibilná so S3; predvolene je zapnuté overovanie podpisu SigV4.
- `127.0.0.1:9187`: vstupný bod pre správu a monitorovanie prevádzky, ktorý poskytuje sondy `/livez` a `/healthz`, metriky `/metrics` a rozhrania na správu.

Ďalšie informácie o lokálnom vývoji, kontrolách stavu a orchestrácii pomocou Compose nájdete v časti [Vývojové prostredie](./deploy/dev.md); inštaláciu binárnych súborov na fyzické stroje v produkčnom prostredí a vysokodostupné klastery opisuje časť [Online klaster](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` slúži iba na nastavenie predvoleného hesla PostgreSQL; prístupový kľúč S3 je potrebné získať prostredníctvom [inicializácie a správy poverení](./deploy/init.md), pričom zdroje a tokeny Valkey je potrebné v PostgreSQL aktivovať podľa pokynov v časti [aktivácia a autorizácia Valkey](./valkey/provision.md).

## Navigácia v dokumentácii

- [Prehľad architektúry](./arch/overview.md): vrstvené rozloženie celého stacku, správa viacerých tenantov a mechanizmy integrácie jednotlivých vrstiev v rámci jedného procesu.
- [Vrstva objektového úložiska](./arch/storage.md): kompatibilita s protokolom S3, kód erázie, vrstvená kompresia, dynamické rozširovanie, konsenzuálne smerovanie a priame zapisovanie na fyzické disky.
- [Vrstva relačnej databázy](./arch/db.md): kompatibilita s PostgreSQL, kľúčovo-hodnotový engine pre objektové úložisko, dvojrýchlostná vyrovnávacia pamäť, bezstavové výpočty a distribuované transakcie.
- [Spustenie funkcií a rozširujúce služby](./arch/runtime.md): integrované spustenie funkcií `workerd`, distribuované časovačové úlohy, e-mailové služby, certifikáty a DNS.
- [Vývojové prostredie](./deploy/dev.md): rýchle spustenie jedného uzla pomocou Dockera, overenie trvalého ukladania, správa viacerých organizácií a orchesterácia pomocou Compose.
- [Produkčný klaster](./deploy/cluster.md): inštalačné balíčky v binárnej podobe pre Linux a nasadenie pomocou systemd, vysoká dostupnosť na troch uzloch a klaster s oddelením výpočtov a úložiska.
- [Inicializácia a správa poverení](./deploy/init.md): heslo pre samostatný uzol, inicializácia všetkých enginov (PostgreSQL a kľúče S3) a obnovenie prístupu správcu root.
- [Rozdelenie úloh a tokeny riadiacej roviny](./deploy/control.md): rozdelenie úloh medzi databázové a HTTP rozhrania, autorizácia pomocou natívnych rolí a jednotný model tokenov.
- [Aktivácia a oprávnenia PostgreSQL](./pg/provision.md): správa viacerých organizácií a databáz, udeľovanie oprávnení roliam a zabudované rozšírenia.
- [Aktivácia a autorizácia Valkey](./valkey/provision.md), vrátane [Pripojenie a čítanie/zápis](./valkey/usage.md), [Spúšťanie skriptov Lua](./valkey/lua.md), [Len na čítanie replika](./valkey/replica.md) a [Zisťovanie spotreby](./valkey/metering.md).
- [Aktivácia a nasadenie objektového úložiska](./storage/provision.md): úložiskové pooly, prístupové kľúče, pripojenie klientov, online rozširovanie a [obnova po zlyhaní](./storage/recovery.md).
- [Aktivácia a nasadenie spustenia funkcií](./fn/provision.md): zverejňovanie funkcií, volania spúšťačov a väzba v rámci procesu.
- [Referencia konfiguračných súborov](./deploy/config.md): kompletný popis súboru `node.nt`, súborov `.nt` pre jednotlivé voliteľné roly a environmentálnych premenných.
- [DNS](./dns/provision.md): autoritatívne zóny a záznamy, dynamické vytváranie e-mailových záznamov.
- [Automatizácia certifikátov](./cert/provision.md): automatické vydávanie a obnovovanie certifikátov prostredníctvom ACME, dynamické načítavanie a doručovanie do viacerých koncov.
- [E-mailová služba](./mail/provision.md): aktivácia e-mailovej domény, DKIM, smerovanie a preposielanie e-mailov a účty na odosielanie e-mailov.

## Vytvorenie zo zdrojového kódu

Ak chcete zmenšiť veľkosť binárnych súborov podľa jednotlivých rolí alebo sa zapojiť do vývoja jadra, môžete si priamo naklonovať open-source úložisko `anydb` a zostaviť ho (vopred nainštalujte nástrojový reťazec Rust a [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Stiahnutie samostatného workerd uzamknutou verziou (potrebné na vyriešenie závislostí pracovného priestoru aplikácie)
./sync.js

# Zostavenie serverovej časti (anydbd) a príkazového nástroja (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Predvolená zostava obsahuje PostgreSQL, Valkey, S3, objektové úložisko, distribuované kľúč-hodnota, konsenzus, plánované úlohy, DNS a e-mailové funkcie a závisí iba od nástrojového reťazca Rust. Ak chcete do zostavy zahrnúť aj bežné prostredie bezserverových funkcií (`workerd`), po nainštalovaní Bazelu stačí aktivovať funkciu `worker_workerd`.

Príklady nezávislých zostavení podľa kombinácie úloh:

```sh
# Vytvorte iba úložnú základňu (objekty, kľúč-hodnota, konsenzus a kompaktácia)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Vytvorte iba bránu PostgreSQL a S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Ak chcete prispievať do vývoja a spúšťať testovaciu sadu, vykonajte `./init.sh` na inštaláciu zdieľaných vývojových skriptov a potom spustite `./test.sh`; pred zostavením môžete tiež použiť `./sync.js --dry-run` na predbežnú kontrolu adresára pracovného priestoru. Ďalšie informácie o overovaní pracovného priestoru, testovaní podľa modulov a offline zostavaní nájdete v časti [Zostavenie a testovanie v jedinom repozitári](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Súvisiace repozitáre a ďalšie zdroje

- [Oficiálne obrazy na Docker Hub](https://hub.docker.com/r/anydb/anydb): vopred zostavené obrazy pre architektúry Linux AMD64 a ARM64.
- [Orchestrácia kontajnerov a vývojové prostredie na jedno kliknutie](https://github.com/anydb-run/docker): orchestrácia vývoja pre samostatné aj dvoj-databázové prostredia, referenčné prostredie s natívnym PostgreSQL a webová konzola.
- [Súbor testov kompatibility](https://atomgit.com/anydb/compat): overenie kompatibility so skutočnými ovládačmi a open-source aplikáciami.
- [Pracovný priestor na hodnotenie výkonu](https://atomgit.com/anydb/bench): benchmarkové testy s kombinovanou záťažou YCSB, TPC-H a objektového úložiska.

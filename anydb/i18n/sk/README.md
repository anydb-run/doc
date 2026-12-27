<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Kliknutím vyskúšajte distribuovanú databázu AnyDB podporujúcu viacero protokolov" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB je databáza podporujúca viacero protokolov, napísaná výlučne v jazyku Rust, postavená na jednotnom rozhraní úložiska kľúč-hodnota, jednojadrovom zdieľanom behovom prostredí bez zámkov a lokálnom úložnom motore s vysokou hustotou.

Integruje viacero protokolov na základe jednotného úložného motora, podpory viacerých zákazníkov a merania využívania, čím odstraňuje potrebu udržiavať samostatné inštancie pre rôzne motory. Umožňuje plynulé škálovanie a dehydratačné pozastavenie miliónov nečinných pripojení.

Okrem spúšťania ako samostatnej hlavnej databázy možno AnyDB namontovať aj priamo ako repliku existujúcej hlavnej databázy PostgreSQL (PG) alebo Valkey (Redis) na zálohovanie mimo lokality, odľahčovanie analýz iba na čítanie a inkrementálnu migráciu. Ekvivalentné možnosti pre MariaDB a Oracle zostávajú v pláne.

## Podpora protokolov

PostgreSQL a Valkey sú na serveri povolené predvolene a podľa potreby ich možno vypnúť pomocou príznakov funkcií Cargo. MariaDB a Oracle nie sú súčasťou predvolenej sady funkcií a musia byť explicitne povolené. Každý protokol počúva na vlastnom porte a izoluje svoj vyhradený rozsah údajov prostredníctvom predponí kľúčového priestoru, takže jedna inštancia môže hostiť viacero pracovných priestorov bez vzájomného rušenia.

- PostgreSQL (`pg`, povolené predvolene, predvolený port `5432`): protokol PostgreSQL 19 a obojsmerná logická replikácia založená na `pgoutput`.
- Valkey (`valkey`, povolené predvolene, predvolený port `6379`): protokol Valkey 9.2 (predvolene RESP2, aktualizovaný na RESP3 prostredníctvom `HELLO 3`), Lua 5.1/funkcie (predvolene RESP2, RESP3 povolené prostredníctvom `setresp(3)`) a replikácia `PSYNC2`/AOF.
- MariaDB (`mariadb`, vypnuté predvolene, v pláne, predvolený port `3306`): protokol MariaDB 13.2 a obojsmerná replikácia Binlog.
- Oracle (`oracle`, vypnuté predvolene, v pláne, predvolený port `1521`): sémantika založená na [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol TNS a prúdy logických zmien.

End-to-end regresné testy pokrývajúce kompatibilitu s kľúčovými pracovnými postupmi aplikácií s otvoreným zdrojovým kódom a nástrojov na správu; podrobnosti nájdete v [compat](https://atomgit.com/anydb/compat).

## Replikácia a off-site zálohovanie

Spracovaním natívnych replikačných tokov jednotlivých protokolov dokáže AnyDB synchronizovať údaje ako replika bez úprav existujúcich primárnych databáz alebo aplikačného kódu:

- Zálohovanie na účel zotavenia po havárii medzi dátovými centrami: Odoberajte zmeny z nadradených primárnych databáz v rôznych dátových centrách a ukladajte ich do jednotného úložiska kľúč-hodnota.
- Odľahčenie čitateľných operácií a reportovania: Zabezpečujte čitateľné obchodné dotazy, exporty štatistík a sťahovanie záloh, čím sa zníži zaťaženie zdrojovej primárnej databázy.
- Zabránenie obojsmerným slučkám a fázové preradenie: Pomocou identifikátorov pôvodu transakcií zabraňujte replikačným slučkám a umožnite porovnávanie dvojitých zápisov i skúšky preradenia počas migrácie.

## Viacnájomnosť a správa

- Izolácia organizácií a databáz: Podporuje identifikátory organizácií typu `u64` a identifikátory databáz typu `u64`. Nečinná organizácia spotrebuje približne 1 KB metadát a neprideľuje si samostatné vlákna ani arény.
- Plánovanie pripojení a deshydratácia stavu: Väzba na jednotlivé jadrá a bezblokové slučky sieťových udalostí sú implementované pomocou [hio](https://crates.io/crates/hio). Stav nečinných pripojení možno deshydratovať a pozastaviť, aby sa základná spotreba pamäte udržala v rozumných medziach.
- Štvorúrovňová správa časových limitov: Najmenšia nenulová hodnota na úrovni organizácie, databázy, používateľa a relácie slúži ako horná hranica časového limitu a zavádza jednotné obmedzenie pre pomalé dotazy a dlhotrvajúce transakcie.
- Merenie využívania a prideľovanie nákladov: Využívanie čítania a zápisu, výpočtových prostriedkov a úložiska sa v reálnom čase sleduje na úrovni organizácie, databázy a používateľa, čo uľahčuje vytváranie fakturačných systémov pre viaceré organizácie.

## Ultraveľké kontajnery a segmentácia čínskych slov

- Ukladanie kontajnerov v rozsahu stoviek miliónov prvkov: Kontajnery Hash, Set, ZSet, List, Stream a Bitmap v systéme Valkey (Redis) sa rozkladajú na verziované podkľúče a ukladajú do úložiska kľúč-hodnota. Veľké kontajnery sa odstraňujú prepínaním verzií v kombinácii s asynchrónnym čistením na pozadí, zatiaľ čo prebúdzanie blokujúcich frontov sa riadi tokmi zmien a medzijadrovými oznámeniami.
- Segmentácia čínskych slov a full-textové vyhľadávanie: Full-textové vyhľadávanie v SQL aj Valkey Search používajú na segmentáciu čínskych slov [mcut](https://crates.io/crates/mcut) a na lematizáciu [lexf](https://crates.io/crates/lexf) pri vytváraní invertovaných indexov.

## Plán vývoja: MariaDB a Oracle

Rozsah dodávok orientovaný na používateľa v tejto fáze zahŕňa PostgreSQL, Valkey a zdieľanú infraštruktúru. Protokoly, dialekty, systémové pohľady, replikácia a súbory testov kompatibility pre MariaDB a Oracle zostávajú v kóde a bránach regresných testov, ale nie sú súčasťou predvolenej distribúcie:

- Predvolené funkcie Cargo pre `app/srv` a `app/embed` zahŕňajú iba `pg`, `valkey`, `builtin_all` a `pg_abi`; na zostavenie MariaDB alebo Oracle je potrebné explicitne povoliť funkciu `mariadb` alebo `oracle`.
- Konfigurácie kontajnerov a lokálneho vývoja majú predvolene nastavené `mariadb.enabled` a `oracle.enabled` na `false`; špeciálne integračné profily ich môžu opätovne povoliť.
- Súvisiace karty úloh sa nachádzajú v priečinku `issue/next/` a sú zoradené podľa kategórií, ako sú súbory testov kompatibility, správa, replikácia, aplikačné nástroje ekosystému a výkon. Na súčasnej hlavnej vývojovej vetve im nie sú priradené žiadne paralelné vývojové trasy.
- `./test.sh` a `./sh/clippy.sh` stále používajú `--all-features`, takže existujúce testy oboch enginov zostávajú bránami regresných testov namiesto aktuálnych kritérií prijatia.

Aby bolo možné opätovne ich povoliť, najprv musia byť dokončené položky z backlogu P0/P1 pre PostgreSQL, Valkey a zdieľanú infraštruktúru, musí byť poskytnutá aspoň jedna reprodukovateľná cesta prijatia pre reálnu aplikáciu a musí byť potvrdené, že sa opätovne nebudú uchádzať o zdieľané exekútory ani protokolové cesty.

## Štruktúra modulov

- `core/`: Protokolo-agnostické primitívne typy, aritmetické kódovanie, serializácia tuplov, infraštruktúra plnotextového vyhľadávania a vektorované vyhodnocovanie výrazov.
- `net/`: Zdieľané sieťové primitíva a zostavovanie počúvačov naprieč protokolmi.
- `kv/`: Zjednotené rozhranie úložiska (`spi`), kompaktné formáty, lokálny LSM engine, MVCC transakcie, smerovanie podľa shardov, RPC a asynchrónna kompresia.
- `engine/`: Metadáta katalógu, AutoID, indexy, transakčné úložisko, online DDL, partícionovanie, plnotextové vyhľadávanie, adresár organizácie, meranie využívania a zachytávanie zmien údajov.
- `sql/`: Dialekty SQL, intermediárna reprezentácia, optimalizácia plánov, exekútor, virtuálny stroj a spúšťače.
- `db/pg/`: Protokol PostgreSQL, analýza, viazanie, sieťový prístup, engine, systémové pohľady a logická replikácia.
- `db/valkey/`: Protokol Valkey, úložisko, server, replikácia, fronty, Lua, JSON a vyhľadávanie.
- `db/mariadb/`, `db/oracle/`: Protokoly a implementácie MariaDB a Oracle zaradené do vývojového plánu.
- `plugin/`: Vstavané rozširujúce doplnky a adaptéry kompatibilné s PG C ABI.
- `app/`: Vložený runtime, démoni služieb, správcovské rozhrania a nástroje príkazového riadka.
- Testovacie zásterky a vývojové pomocné runtime
- Testovacie prípady na hodnotenie základnej kompatibility a end-to-end overenie v `tests/`.

## Rýchly štart s kontajnermi

Klonujte samostatné [repozitárium nasadenia kontajnera AnyDB](https://github.com/anydb-run/docker), aby ste jediným príkazom spustili lokálne jednouzlové alebo integrované konzolové vývojové prostredie:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimálna jednouzlová služba (dáta sa ukladajú do ./data/anydb)
./up.js

# Alebo spustite lokálne vývojové prostredie jedným kliknutím, ktoré obsahuje konzoly pgAdmin 4, phpMyAdmin a DbGate bez potreby hesla
./dev.js
```

V prípade sietí v pevninskej Číne môžete namiesto toho použiť adresu AtomGit `https://atomgit.com/anydb/docker.git`; ďalšie informácie o možnostiach konfigurácie a parametroch nájdete v [docker](https://atomgit.com/anydb/docker).

## Tvorenie a spustenie

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Spustenie testov

Spustením `./test.sh` v koreňovom priečinku úložiska aktivujete všetky funkcie, spustíte bežné testy a zhrniete zlyhania. Počas vývoja použite `-p` na výber balíkov a `--test` na výber skupín testov, aby ste sa vyhli kompilácii nesúvisiacich testov. Na konci môžete uviesť aj fragment názvu testovacieho prípadu.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Testovacie prípady Valkey pre oprávnenia, príkazy, sieť, pipeline a úložisko sa nachádzajú v priečinkoch `access`, `command`, `network`, `pipeline` a `storage`. Nové testovacie prípady vložte do príslušného priečinka a modul zaregistrujte v `main.rs`. Testy, ktoré vyžadujú nezávislý globálny alokátor, musia byť kompilované samostatne.

Správne rozhranie má vlastný pracovný priestor; spustením `./app/admin/test.sh` overíte lokálne oprávnenia a čítanie/zápis používania. Pridanie `--all` overí aj skutočné vytvorenie databázy, výpočtových skupín a pracovných postupov merania, najprv však musíte zostaviť `anydbd`.

### Konfigurácia

Konfiguračné súbory používajú formát [NestedText](https://nestedtext.org/) a analyzuje ich [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
```

- `keyspace_prefix`: Predpona priestoru kľúčov zdieľaná medzi jednotlivými enginmi.
- `node_id`: Globálne jedinečný identifikátor uzla.
- `auto_create_keyspace`: Určuje, či sa má priestor kľúčov automaticky vytvoriť, ak neexistuje.
- `worker_core_cnt`: Počet pracovných jadier. Systém automaticky pridá ďalšie infraštruktúrne jadro pre CDC a GC.
- `admin_listen`: Adresa načúvania správneho rozhrania a monitorovacích metrík.
- `default_org_timeout`: Predvolaná šablóna časového limitu pre novo vytvorené organizácie v milisekundách (`0` znamená neobmedzene).
- `tls_mode`: Režim zabezpečenia prenosu; podporuje hodnoty `disabled`, `allow` a `require`, pričom posledné dva vyžadujú nakonfigurovanie oboch `tls_cert` aj `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Nezávislé konfiguračné sekcie pre každý engine; `enabled` určuje, či je počúvateľ povolený, a `plain_listen` nastavuje adresu počúvania v plain text podobe.
- `valkey.inline_value_max_byte`: Maximálna veľkosť priamo vložených hodnôt; hodnoty presahujúce túto hranicu sa spracúvajú cez chunked cestu.

## Predkompilované vydania a multiplatformové zostavenia

Keď sa odošle značka `pg-v*`, pracovný postup súbežne zostaví vydávacie balíky pre šesť cieľov v systémoch Linux, macOS a Windows (MSVC) v kontajneri Linux (`anydb.pg-<os>-<arch>.tar.zst` a `SHA256SUMS.txt`) a zverejní ich v GitHub Releases.

Miestny proces skúšobného zostavenia, overenia a vydania na jedno kliknutie:

```bash
# Lokálne prekompilujte a overte všetky cieľové platformy pomocou Dockeru (predvolene sa používa zrkadlový zdroj ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Náhľad alebo spustenie vydania na jedno kliknutie (aktualizácia VERSION, commit, značka a odoslanie na GitHub cez SSH)
./dist.js --dry-run
./dist.js
```

Informácie o vrstvovaných premenných prostredia (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), plánovaných aktualizáciách obrazov a dokumentácii skriptov pracovného postupu nájdete v časti [Multiplatformové vydávanie a kontinuálna integrácia](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Výsledky záťažových testov výkonu a ich porovnanie nájdete v časti [bench](https://atomgit.com/anydb/bench).

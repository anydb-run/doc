<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sk/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sk/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sk/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/sk/mobile.24.svg" width="100%" alt="Kliknutím vyskúšajte viacprotokolovú distribuovanú databázu AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB je distribuovaná viacprotokolová databáza napísaná výlučne v jazyku Rust. Postavuje sa na kľúčoch [TiKV](https://github.com/tikv/tikv)

Spája viacero protokolov na jednotnom základe distribuovaného úložiska, multitenantnosti a merania využitia, bez potreby udržiavania nezávislých klastrôv pre rôzne enginy. Podporuje plynulé horizontálne škálovanie do mieras desiatok miliónov a zvládne milióny nečinných pripojení.

Okrem samostatného fungovania ako primárna databáza možno AnyDB priamo pripojiť ako repliku existujúcej primárnej databázy PostgreSQL (PG) alebo Valkey (Redis) na účely geograficky vzdialenej zálohy, offload analýz len na čítanie a inkrementálnej migrácie. Ekvalentná schopnosť pre MariaDB a Oracle je stále v roadmap.

## Podpora protokolov

PostgreSQL a Valkey sú na serveri zapnuté predvolene a dajú sa podľa potreby prispôsobiť pomocou Cargo feature flagov. MariaDB a Oracle nepatria do predvoleného súboru funkcií a vyžadujú explicitné zapnutie. Každý protokol počúva na nezávislom porte a pomocou nastaviteľného prefixu izoluje svoj výlučný kľúčový priestor, čím môže jediný klastor TiKV hostiť viacero inštancií AnyDB navzájom nezávisle.

| Protokol | Predvolený port | Feature flag | Predvolený stav | Kompatibilita a rozsah replikácie |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Zapnuté | Protokol PostgreSQL 19 a obojsmerná logická replikácia založená na `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Zapnuté | Protokol Valkey 9.2 (predvolene RESP2, upgrade na RESP3 cez `HELLO 3`), Lua 5.1/funkcie (predvolene RESP2, RESP3 zapnuté cez `setresp(3)`) a replikácia `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Vypnuté, roadmap | Protokol MariaDB 13.2 a obojsmerná Binlog replikácia |
| Oracle(IvorySQL) | `1521` | `oracle` | Vypnuté, roadmap | Semantika založená na [IvorySQL](https://github.com/IvorySQL/IvorySQL), TNS protokol a logický tok zmien |

E2O regresné testy pokrývajúce kompatibilitu s jadrnými workflowmi open-source aplikácií a správnych nástrojov, viz [compat](https://atomgit.com/anydb/compat).

## Replika a geograficky vzdialená záloha

Využívaním natívnych replikačných tokov jednotlivých protokolov dokáže AnyDB synchronizovať údaje ako replika bez nutnosti modifikácie existujúcich primárnych databáz alebo aplikačného kódu:

- Geograficky vzdialená záloha pri výpadku: odber zmien z primárnych inštancií v iných dátových centrách a ich centralizované perzistentné uloženie do rovnakého klastra TiKV.
- Rozlíšenie záťaže len na čítanie a reportov: spracovanie len-na-čítanie obchodných dotazov, exportov štatistík a záloh, zníženie záťaže zdrojovej primárnej databázy.
- Prevencia obojsmerných slučok a fázové prepínanie: použitie identifikátorov zdroja transakcie na zabránenie replikačných slučok, podpora porovnávania dual-write a cvičení prepínania počas migrácie.

## Multitenant a správa

- Izolácia organizácií a databáz: podpora identifikátorov organizácií typu `u64` a identifikátorov databáz typu `u64`. Nečinné organizácie konzumujú len cca 1 KB metadát, nealokujú sa pre ne vyhradené vlákna ani prázdne Regiony.
- Distribúcia pripojení a dehydratácia stavu: vďaka [hio](https://crates.io/crates/hio) je možné viazať na jadro a používať bezúzamkovú sieťovú udalostnú slučku. Nečinné stav pripojenia možno dehydrovať a pozastaviť, čím sa udržuje pamäťová základňa v rozumných hraniciach.
- Štyri úrovne správy time-outov: ako horná hranica time-outu sa berie najmenšia nenulová hodnota z hierarchie organizácia, databáza, používateľ a relácia, čím sa pomalým dotazom a dlhým transakciám ukladá jednotný limit.
- Meranie využitia a rozdeľovanie nákladov: v reálnom čase meranie čítania, zápisu, výpočtov a úložného využitia podľa organizácie, databázy a používateľa, čo uľahčuje výstavbu multi-organizácieho facturacieho systému.

## Ultraveľké kontajnerové úložisko a čínska slovná segmentácia

- Úložisko kontajnerov v škále stoviek miliónov: kontajnery Hash, Set, ZSet, List, Stream a Bitmap v Valkey (Redis) sa rozdelia na verzné podkľúče a uložia do TiKV. Veľké kontajnery sa odstraňujú prepínaním verzie kombinovaným s asynchrónnym pozadovým upratovaním; prebúdanie blokujúcich frontov riadia toky zmien a medzijadrové notifikácie.
- Čínska slovná segmentácia a fulltext vyhľadávanie: SQL fulltext vyhľadávanie aj Valkey Search používajú [mcut](https://crates.io/crates/mcut) na čínsku slovnú segmentáciu a [lexf](https://crates.io/crates/lexf) na morfológickú normalizáciu pre zostavenie inverzného indexu.

## Roadmap: MariaDB a Oracle

Scoop predávania koncovému používateľovi v tejto fáze zahŕňa PostgreSQL, Valkey a zdieľané základné komponenty. Protokoly, dialekty, systémové pohľady, replikácia a kompatibility súpravy pre MariaDB a Oracle zostávajú v kóde aj v regresných testovacích bránach, no nie sú súčasťou predvoleného vydania:

- Predvolené Cargo feature pre `app/srv` a `app/embed` zahŕňajú len `pg`, `valkey`, `builtin_all` a `pg_abi`; build pre MariaDB alebo Oracle vyžaduje explicitné zapnutie feature `mariadb` alebo `oracle`.
- Kontajnerové a lokálne vývojové konfigurácie predvolene nastavujú `mariadb.enabled` a `oracle.enabled` na `false`; špecializované integračné konfigurácie ich môžu znova zapnúť.
- Súvislé úlohové karty sa nachádzajú v adresári `issue/next/`, zoskupené podľa kategórií: kompatibility súpravy, správa, replikácia, ekosystémové aplikácie a výkon. Aktuálna mainline pre ne nepriradzuje paralelné vývojové kanály.
- `./test.sh` a `./sh/clippy.sh` stále používajú `--all-features`, takže existujúce testy pre obe enginy zostávajú ako regresné testovacie brány, nie však ako aktuálne akceptačné ciele.

Pre ich znovuzapnutie je najprv nutné dokončiť P0/P1 backlogged úlohy pre PostgreSQL, Valkey a zdieľané základné komponenty, poskytnúť aspoň jednu reprodukovateľnú akceptačnú cestu skutočnej aplikácie a potvrdiť, že znova nezaberajú zdieľaný executor ani protokolové cesty.

## Štruktúra modulov

| Adresár | Odpovednosť |
| --- | --- |
| `core/` | Protokolvé-nezávislé typy, frame kódovanie/dekódovanie, aritmetické kódovanie, tupel serializácia, fulltext základná štruktúra a vektorizované hodnotenie výrazov |
| `net/` | Medzuprotokolové sieťové primy a zoskupovanie listenerov |
| `kv/` | TiKV gRPC prenosová vrstva, coprocesory, riadenie toku, Keyspace rukoväti a transakčná koordinácia |
| `engine/` | Katalógové metadáta, AutoID, indexy, transakčné úložisko, online DDL, partície, fulltext vyhľadávanie, katalóg organizácií, meranie využitia a zachytenie zmien |
| `sql/` | Dialekty SQL, stredné reprezentácie, optimalizácia plánov, vykonávač, virtuálny stroj a spúšťače |
| `db/pg/` | Protokol PostgreSQL, analýza, viazanie, sieťový prístup, engine, systémové pohľady a logická replikácia |
| `db/valkey/` | Protokol Valkey, úložisko, server, replikácia, fronty, Lua, JSON a vyhľadávanie |
| `db/mariadb/`、`db/oracle/` | Protokoly a implementácie MariaDB a Oracle uvedené v cestovnej mape |
| `plugin/` | Vstavané rozširujúce doplnky a adaptéry kompatibilné s PG C ABI |
| `app/` | Vstavaný runtime, servisné démoni, správacie rozhranie a nástroje príkazového riadka |
| `dev/` | Testovacie náhrady a runtime na podporu vývoja |
| `tests/` | Testovacie prípady na hodnotenie základnej kompatibility a end-to-end overenie |

## Rýchly štart pomocou kontajnerov

Klonujte samostatné [úložisko nasadenia kontajnerov AnyDB](https://github.com/anydb-run/docker), aby ste jediným príkazom spustili demo klaster alebo lokálne vývojové prostredie so vstavanou konzolou:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimálny základný klaster (trvalé úložisko údajov sa pripája do ./data/pd a ./data/tikv)
./up.js

# Alebo spustenie cez jednošpičkové lokálne vývojové prostredie, ktoré obsahuje konzoly pgAdmin 4 a phpMyAdmin bez hesla
./dev.js
```

Pre siete v pevninskej Číne možno namiesto toho použiť adresu AtomGit `https://atomgit.com/anydb/docker.git`. Ďalšie informácie o možnostiach konfigurácie a parametroch nájdete v [docker](https://atomgit.com/anydb/docker).

## Build a spustenie

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Spúšťanie testov

V koreňovom adresári úložiska spustite `./test.sh`, čím aktivujete všetky funkcie, vykonáte bežné testy a zosumarizujete zlyhania. Počas vývoja použite `-p` na výber balíka a `--test` na výber testovacej skupiny, aby ste predišli kompilácii nesúvisiacich testov. Na záver môžete pridať fragment názvu testovacieho prípadu.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Testovacie prípady Valkey pre oprávnenia, príkazy, sieť, potrubia a úložisko sa nachádzajú v adresároch `access`, `command`, `network`, `pipeline` a `storage`. Nové testovacie prípady vložte do príslušného adresára a zaregistrujte modul v `main.rs`. Testy, ktoré vyžadujú samostatný globálny alokátor, kompilujte osobitne.

Správacie rozhranie má samostatný pracovný priestor. Spustením `./app/admin/test.sh` skontrolujete lokálne oprávnenia a operácie čítania a zápisu spotreby. Pridaním `--all` môžete súčasne overiť skutočné otvorenie databázy, výpočtovú skupinu a proces merania spotreby; najprv je potrebné zostaviť `anydbd`.

### Konfigurácia

Konfiguračný súbor používa formát [NestedText](https://nestedtext.org/), ktorý analyzuje [serde_nt](https://crates.io/crates/serde_nt):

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
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: Predpona kľúčového priestoru pre API v2, ktorú zdieľajú všetky enginy.
- `node_id`: Globálne jedinečné číslo výpočtového uzla.
- `auto_create_keyspace`: Určuje, či sa kľúčový priestor v prípade, že neexistuje, automaticky vytvorí prostredníctvom PD.
- `worker_core_cnt`: Počet pracovných jadier. Systém automaticky pridá jedno infraštruktúrne jadro určené pre CDC a GC.
- `admin_listen`: Adresa počúvania pre správcovské rozhranie a metriky monitorovania.
- `default_org_timeout`: Predvolená šablóna časového limitu pre novo vytvorené organizácie, v milisekundách (`0` znamená neobmedzený čas).
- `tls_mode`: Režim zabezpečenia prenosu; podporované sú `disabled`, `allow` a `require`, pri posledných dvoch je potrebné súčasne nastaviť `tls_cert` a `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Nezávislé konfiguračné bloky jednotlivých enginov; `enabled` ovláda prepínanie počúvania, `plain_listen` nastavuje adresu počúvania v nešifrovanej podobe.
- `valkey.inline_value_max_byte`: Horný limit veľkosti hodnoty ukládanej inline; po prekročení sa hodnota presunie do blokovanej cesty.
- `tikv.pd_endpoint_li`: Zoznam adries uzlov PD oddelených čiarkami.

## Predkompilované vydania a krížoplatforomové zostavovanie

Pri každom odoslaní značky `pg-v*` pracovný tok súbežne zostaví v kontajneri Linuxa vydávacie balíky pre šesť cieľov (Linux, macOS a Windows (MSVC)) (`anydb.pg-<os>-<arch>.tar.zst` a `SHA256SUMS.txt`) a zverejní ich v GitHub Releases.

Lokálna predbežná zostava, overenie a proces vydania jedným kliknutím:

```bash
# Lokálne pomocou Dockeru vykonajte krížovú kompiláciu a overenie všetkých cieľov (predvolene sa používa zdroj obrazu ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Náhľad alebo vykonanie vydania jedným kliknutím (aktualizácia VERSION, odoslanie zmien, vytvorenie značky a odoslanie do GitHubu cez SSH)
./dist.js --dry-run
./dist.js
```

Hierarchické premenné prostredia (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), pravidelná aktualizácia obrazov a dokumentácia skriptov pracovného toku – pozri [Multiplatformové vydávanie a kontinuálna integrácia](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Informácie o záťažových testoch výkonu a porovnávacích výsledkoch nájdete v [bench](https://atomgit.com/anydb/bench).

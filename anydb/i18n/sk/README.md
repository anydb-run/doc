# AnyDB

AnyDB je distribuovaná viaceroprotokolová databáza napísaná výlučne v jazyku Rust. Postavená na kľúč-hodnotovom úložisku [TiKV](https://github.com/tikv/tikv) a bezblokovom plánovaní pre jednotlivé jadrá, v súčasnosti ako hlavné protokoly ponúka PostgreSQL (PG) a Valkey (Redis), pričom neustále zdokonaľuje spoločnú základňu organizácie, katalógu, transakcií, indexov a zhromažďovania odpadu. Implementácie a testy pre MariaDB (MySQL) a Oracle (IvorySQL) zostávajú zachované, no sú predvolne deaktivované a zaradené do plánu vývoja.

Konsoliduje viaceré protokoly na jedinej distribuovanej úložnej základni s podporou viacerých tenantov a merania spotreby, čím odstraňuje potrebu udržiavať samostatné kláštory pre rôzne enginy. Zároveň podporuje plynulé horizontálne škálovanie až na úroveň desiatok miliónov a dokáže hostiť milióny nečinných pripojení.

Okrem spustenia ako samostatnú primárnu databázu možno AnyDB priamo pripojiť aj ako repliku existujúcej primárnej databázy PostgreSQL (PG) alebo Valkey (Redis) s cieľom zabezpečiť zálohovanie mimo lokality, odľahčenie analýz iba na čítanie a inkrementálnu migráciu. Rovnaké možnosti pre MariaDB a Oracle zostávajú v pláne vývoja.

## Podpora protokolov

PostgreSQL a Valkey sú na serveri predvolne povolené a možno ich selektívne vypnúť pomocou funkcií Cargo. MariaDB a Oracle nie sú súčasťou predvolenej sady funkcií a vyžadujú explicitné povolenie. Každý protokol počúva na samostatnom porte a izoluje vlastný keyspace pomocou konfigurovateľnej predpony, čo umožňuje jedinému klášteru TiKV hostiť viacero inštancií AnyDB bez vzájomného rušenia.

| Protokol | Predvolený port | Funkčná vlajka | Predvolený stav | Rozsah kompatibility a replikácie |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Povolený | Protokol PostgreSQL 19 a obojsmerná logická replikácia prostredníctvom `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Povolený | Protokol Valkey 9.2 (predvolne RESP2, s prechodom na RESP3 cez `HELLO 3`), Lua 5.1/Funkcie (predvolne RESP2, s povolením RESP3 cez `setresp(3)`) a replikácia `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Deaktivovaný, v pláne vývoja | Protokol MariaDB 11.8 a obojsmerná replikácia Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Deaktivovaný, v pláne vývoja | Sémantika založená na [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol TNS a logické prúdy zmien |

Komplexné regresné testy od začiatku do konca pokrývajúce kompatibilitu základného pracovného postupu s open-source aplikáciami a administračnými nástrojmi sú dostupné v [compat](https://atomgit.com/anydb/compat).

## Repliky a zálohovanie mimo lokality

Vstrebovaním natívnych replikačných tokov jednotlivých protokolov dokáže AnyDB synchronizovať údaje ako replika bez úprav existujúcich primárnych databáz ani aplikačného kódu:

- Zálohovanie na vzdialenom mieste pre obnovu po havárii: odber zmien z nadradenej primárnej databázy naprieč dátovými centrami a ich centralizované uchovanie v tom istom klasteri TiKV.
- Odľahčenie čítania a reportovania: spracovanie čítacích obchodných dopytov, štatistických exportov a ťahania záloh na zníženie záťaže zdrojovej primárnej databázy.
- Zabránenie obojsmerným slučkám a fázové prepnutie: použitie identifikátorov pôvodu transakcií na zabránenie replikačným slučkám, s podporou porovnávania duálneho zápisu a cvičení prepnutia počas migrácie.

## Viacnájomnosť a správa

- Izolácia organizácií a databáz: podporuje identifikátory organizácií `u64` a identifikátory databáz `u64`. Nečinná organizácia spotrebuje len približne 1 KB metadát a neprislúchajú jej dedikované vlákna ani prázdne oblasti Regions.
- Plánovanie pripojení a dehydratácia: implementácia priraďovania ku konkrétnemu jadru a bezblokových slučiek sieťových udalostí pomocou [hio](https://crates.io/crates/hio). Stav nečinných pripojení možno dehydratovať a pozastaviť, čím sa udržiava spodná hranica pamäte pod kontrolou.
- Správa časových limitov na štyroch úrovniach: ako limit sa použije najmenšia nenulová hodnota na úrovni organizácie, databázy, používateľa a relácie, čím sa zavedú jednotné obmedzenia pre pomalé dopyty a dlhotrvajúce transakcie.
- Mierenie využívania a prideľovanie nákladov: poskytuje štatistiky v reálnom čase o čítaní a zápise, výpočtovej kapacite a využití úložiska podľa organizácie, databázy a používateľa, čím uľahčuje vytvorenie fakturačného systému pre viac organizácií.

## Kontajnery v masívnom meradle a segmentácia čínskych slov

- Úložisko pre stovky miliónov kontajnerov: kontajnery Hash, Set, ZSet, List, Stream a Bitmap vo Valkey (Redis) sa rozdeľujú na verziované podpovede a ukladajú do TiKV. Veľké kontajnery sa odstraňujú prepínaním verzií v kombinácii s asynchrónnym pozadovým čistením, pričom prebúdzanie blokovacích frontov riadia toky zmien a medzijadrové oznámenia.
- Segmentácia čínskych slov a fulltextové vyhľadávanie: fulltextové vyhľadávanie v SQL aj Valkey Search používajú [mcut](https://crates.io/crates/mcut) na segmentáciu čínskych slov a [lexf](https://crates.io/crates/lexf) na normalizáciu tvarov slov pri budovaní inverzných indexov.

## Plán vývoja: MariaDB a Oracle

Viditeľným rozsahom dodania pre používateľa v tejto fáze sú PostgreSQL, Valkey a spoločná základňa. Protokoly, dialekty, systémové pohľady, replikácia a súbory testov kompatibility pre MariaDB a Oracle zostávajú v úložisku a podliehajú regresnej bráne, no nie sú súčasťou predvolenej distribúcie:

- Predvolené funkcie Cargo pre `app/srv` a `app/embed` obsahujú iba `pg`, `valkey`, `builtin_all` a `pg_abi`; na zostavenie MariaDB alebo Oracle je potrebné explicitne aktivovať funkciu `mariadb` alebo `oracle`.
- Konfigurácie kontajnerov a lokálneho vývoja predvolene nastavujú `mariadb.enabled` a `oracle.enabled` na `false`; špecializované integračné konfigurácie ich môžu opäť zapnúť.
- Ich karty úloh sa nachádzajú v priečinku `issue/next/`, zoradené podľa súboru testov kompatibility, administrácie, replikácie, aplikačných nástrojov ekosystému a výkonu. Aktuálna hlavná vetva pre ne nespúšťa súbežné pracovné cesty.
- `./test.sh` a `./sh/clippy.sh` naďalej používajú `--all-features`, takže existujúce testy pre obe enginy zostávajú regresnou bránou, nie cieľom aktuálnej akceptácie.

Ich opätovné zapnutie vyžaduje vyčerpanie zálohy P0/P1 pre PostgreSQL, Valkey a spoločnú základňu, zabezpečenie aspoň jednej reprodukovateľnej akceptačnej cesty založenej na reálnej aplikácii a potvrdenie, že opäť neovládnu spoločné cesty vykonávateľa ani protokolu.

## Štruktúra modulov

| Priečinok | Zodpovednosti |
| --- | --- |
| `core/` | Typy nezávislé od protokolu, aritmetické kódovanie, serializácia tuplov a vektorované vyhodnocovanie výrazov |
| `codec/` | Nástroje na binárne kódovanie a generovanie kódu |
| `kv/` | Transportná vrstva TiKV gRPC, riadenie toku, obsluha Keyspace a koordinácia transakcií |
| `engine/` | Metadáta katalógu, AutoID, indexy, transakčné úložisko, online DDL, partícionovanie a fulltextové vyhľadávanie |
| `pg/` | Drôtový protokol PostgreSQL, sieťový vstup, SPI, logická replikácia a server |
| `sql/` | Parse SQL, optimalizátor, generovanie plánu realizácie, systémové pohľady, procedurálne jazyky a spúšťače |
| `plugin/` | Vstavané rozširujúce doplnky a adaptéry kompatibility s PG C ABI |
| `app/` | Vložený runtime, démon služby a nástroje príkazového riadka |
| `tests/` | Hlavné hodnotenia kompatibility a end-to-end validačné testovacie prípady |

## Rýchly štart pomocou kontajnerov

Klonujte samostatné [úložisko nasadenia kontajnerov AnyDB](https://github.com/anydb-run/docker), aby ste jediným kliknutím spustili ukážkový klaster alebo lokálne vývojové prostredie so vstavanou konzolou:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimálny základný klaster (trvalé úložisko je namontované v ./data/pd a ./data/tikv)
./up.js

# Alebo spustite lokálne vývojové prostredie jedným kliknutím s pgAdmin 4 bez hesla a konzolou phpMyAdmin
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
./test.sh
```

Konfiguračné súbory používajú formát [NestedText](https://nestedtext.org/) a analyzuje ich [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: Názov Keyspace pre API v2.
- `auto_create_keyspace`: určuje, či sa Keyspace automaticky vytvorí prostredníctvom PD, ak chýba.
- `worker_core_cnt`: Počet pracovných jadier. Jedno ďalšie infraštruktúrne jadro sa automaticky vyhradí pre CDC a GC.
- `plain_listen`: Adresa načúvania pre služby v nešifrovanom režime.
- `admin_listen`: Adresa načúvania pre administračné rozhranie a monitorovacie metriky.
- `default_org_timeout`: Predvolená šablóna časového limitu pre novo vytvorené organizácie v milisekundách (`0` znamená žiadny limit).
- `tls_mode`: Režim zabezpečenia prenosu; podporuje `disabled`, `allow` a `require`.
- `tikv.pd_endpoint_li`: Zoznam adries uzlov PD oddelených čiarkou.

Ďalšie informácie o záťažových testoch výkonu a porovnávacích výsledkoch nájdete v [bench](https://atomgit.com/anydb/bench).

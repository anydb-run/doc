# AnyDB

AnyDB je distribuovaná viacprotokolová databáza napísaná čisto v Rust, postavená na kľúčovo-hodnotovom úložisku [TiKV](https://github.com/tikv/tikv) a bezuzemkovanom plánovaní per-core, s natívnou kompatibilitou so štyromi protokolmi: PostgreSQL (PG), MariaDB (MySQL), Oracle (IvorySQL) a Valkey (Redis).

Zlučuje viacero protokolov do jedného distribuovaného úložiskového, multitenantného a meracieho podkladu, čím sa vyhýba udržiavaniu samostatných klasterov pre rôzne engine; zároveň podporuje hladkú horizontálnu expanziu do desiatok miliónov a správu miliónov neaktívnych pripojení.

Okrem bežania ako nezávislá primárna databáza môže AnyDB slúžiť aj priamo ako replika existujúcich primárnych inštancií PostgreSQL (PG), MariaDB (MySQL), Oracle a Valkey (Redis), na účely zálohovania mimo lokalitu, oddelenia len na čítanie pre analýzu a postupnej migrácie.

## Podpora protokolov

Server má predvolene povolené všetky protokoly, ktoré je podľa potreby možné prispôsobiť prekapiami vlastností Cargo; každý protokol počúva na nezávislom porte a izoluje si vlastný Keyspace konfigurovateľnou predponou, preto jeden klaster TiKV môže hostiť viacero navzájom neovplyvňujúcich inštancií AnyDB.

| Protokol | Predvolený port | Prekap vlastnosti | Rozsah kompatibility a replikácie |
| --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | Protokol PostgreSQL 19 a obojsmerná logická replikácia `pgoutput` |
| MariaDB (MySQL) | `3306` | `mariadb` | Protokol MariaDB 11.8 a obojsmerná replikácia Binlog |
| Oracle (IvorySQL) | `1521` | `oracle` | Semantika podľa [IvorySQL](https://github.com/IvorySQL/IvorySQL), protokol TNS a logický tok zmien |
| Valkey (Redis) | `6379` | `valkey` | Protokol Valkey 9.2 (predvolene RESP2, podporuje aktualizáciu na RESP3 cez `HELLO 3`), Lua 5.1/Function (predvolene RESP2, podporuje povolenie RESP3 cez `setresp(3)`) a replikácia `PSYNC2`/AOF |

Regresné testy kompatibility hlavného toku a end-to-end testy pre open-source aplikácie a administratívne nástroje sa nachádzajú v [compat](https://atomgit.com/anydb/compat).

## Repliky a zálohy mimo lokalitu

Vďaka pripojeniu natívnych replikačných tokov jednotlivých protokolov môže AnyDB synchronizovať údaje ako replika bez nutnosti meniť existujúcu primárnu obchodnú databázu ani aplikácny kód:

- Zálohovanie mimolokálneho zálohovania: odber zmien z primárnej databázy naprieč dátovými centrami, centralizované perzistentné uloženie do jedného klasteru TiKV.
- Oddelenie len na čítanie a reportov: preberá obchodné dotazy len na čítanie, export štatistík a načítanie zálohy, čím znížuje záťaž na primárnom uzle.
- Obojsmerná ochrana proti slučke a postupné prepnutie: pomocou identifikátora pôvodu transakcie sa zabráni slučkovej replikácii, podporuje sa porovnávanie dvojitého zápisu počas migrácie a cvičenie prepnutia.

## Multitenant a správa

- Izolácia tenanta a databázy: podpora identifikátorov tenanta a databázy na úrovni `u64`; neaktívny tenant používa iba približne 1 KB metadát, nealokuje sa samostatné vlákno ani prázdny Region.
- Správa pripojení a odľahčenie: na základe [hio](https://crates.io/crates/hio) implementované viazanie per-core a bezuzemkovaný sieťový event loop; stav neaktívnych pripojení sa dá odľahčiť do spánku, čím sa ovláda spodná hranica pamäte.
- Štvorstupňové riadenie časových limitov: pre štyri úrovne (tenant, databáza, používateľ, relácia) sa ako horný limit časy vezme najmenšia nenulová hodnota, jednotne obmedzuje pomalé dotazy a dlhé transakcie.
- Rozdelenie spotreby: v reálnom čase sa pre tenanta, databázu a používateľa sleduje čítanie, zápis, výpočet a spotreba úložiska, čo uľahčuje budovanie multitenantného tarifického systému.

## Hromadné kontajnery a delenie čínskych slov

- Úložisko kontajnerov v škále stoviek miliónov: typy Hash, Set, ZSet, List, Stream, Bitmap v Valkey (Redis) sa rozdeľujú podľa verzovaných podkľúčov a skladujú v TiKV; odstránenie veľkých kontajnerov sa vykonáva prepínaním verzií spolu s asynchrónnym pozadím, blokovacie fronty sa budia pomocou toku zmien a oznámení medzi jadrmi.
- Delenie čínskych slov a plnotextové vyhľadávanie: SQL plnotextové vyhľadávanie a vyhľadávanie v Valkey spoločne využívajú [mcut](https://crates.io/crates/mcut) pre delenie čínskych slov a [lexf](https://crates.io/crates/lexf) pre morfologickú normalizáciu na vytvorenie invertného indexu.

## Štruktúra modulov

| Adresár | Odpovednosť |
| --- | --- |
| `core/` | Protokoly-nezávislé typy, aritmetické kódovanie, serializácia tuplov a vektorizované hodnotenie výrazov |
| `codec/` | Binárne kódovanie a nástroje na generovanie kódu |
| `kv/` | gRPC transportová vrstva TiKV, ovládanie prúdu, handle na Keyspace a koordinácia transakcií |
| `engine/` | Metadáta adresára, AutoID, indexy, transakčné úložisko, online DDL, členenie a plnotextové vyhľadávanie |
| `pg/` | Drátový protokol PostgreSQL, sieťové pripojenie, SPI, logická replikácia a serverová časť |
| `sql/` | SQL parsovanie, optimalizátor, generovanie plánu vykonávania, systémové pohľady, procedurálne jazyky a triggery |
| `plugin/` | Vstavané rozšíreacie pluginy a kompatibility s PG C ABI |
| `app/` | Vstavaný runtime, démon služby a nástroj príkazového riadku |
| `tests/` | Testy centrálnej kompatibility a end-to-end overovacie prípady |

## Rýchle spustenie kontajnera

Naklonujte samostatný [repozitár nasadenia kontajnerov AnyDB](https://github.com/anydb-run/docker) a jedným klikom vyskúšajte ukážkový klaster alebo lokálne vývojové prostredie so vstavanou konzolou:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimálny ukážkový klaster (trvalé ukladanie údajov je pripojené do ./data/pd a ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Alebo spustite lokálne vývojové prostredie jedným klikom s konzolou pgAdmin bez hesla
cd dev && ./up.js
```

Pri sieti v Číne môžete namiesto toho použiť adresu AtomGit `https://atomgit.com/anydb/docker.git`; ďalšie informácie o konfigurácii a parametroch nájdete v [docker](https://atomgit.com/anydb/docker).

## Build a spustenie

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Konfiguračný súbor používa formát [NestedText](https://nestedtext.org/) (parsovaný pomocou [serde_nt](https://crates.io/crates/serde_nt)):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: Názov Keyspace pre API v2.
- `auto_create_keyspace`: Či má pri chýbajúcom Keyspace automaticky vytvoriť cez PD.
- `worker_core_cnt`: Počet pracovných jádiel, navyše sa automaticky priradí 1 infraštruktúrne jadro pre CDC a GC.
- `plain_listen`: Adresa počúvania nešifrovanej služby.
- `admin_listen`: Adresa počúvania administratívnej konzoly a monitorovacích metrík.
- `default_tenant_timeout`: Predvolená šablóna časového limitu pre nové tenancy (v ms, `0` znamená bez obmedzenia).
- `tls_mode`: Režim bezpečnosti prenosu, podporuje `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: Zoznam adries uzlov PD oddelených čiarkou.

Výsledky testov výkonu a porovnanie nájdete v [bench](https://atomgit.com/anydb/bench).

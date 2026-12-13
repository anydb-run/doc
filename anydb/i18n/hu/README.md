# AnyDB

AnyDB egy tisztán Rustban írt, elosztott, több protokolt támogató adatbázis, amely a [TiKV](https://github.com/tikv/tikv) kulcs-érték tárolóra és a magonkénti záras ütemezésre épül, és natívan kompatibilis a PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) és Valkey(Redis) négy protokolltal.

A több protokollt egyetlen elosztott tárolási, több tenanszt kezelő és mérési alrendszerre von össze, így elkerülhető a külön-különi klaszterek karbantartása más-más motorhoz; emellett sima horizontális skálázást tesz lehetővel tízmillió méretig, és egymillió szabad kapcsolat kezelését is támogatja.

Független elsődleges adatbázisként való működés mellett az AnyDB közvetlenül csatlakoztatható meglévő PostgreSQL(PG), MariaDB(MySQL), Oracle és Valkey(Redis) elsődleges adatbázisok másolataként, távoli mentéshez, olvasás-kizáró analitikai terhelés elosztásához és fokozatos migrációhoz.

## Protokoltámogatás

A szerver alapértelmezetten minden protokolt engedélyez; a Cargo funkciókapcsolókkal igény szerint szűkíthető. Minden protokoll saját portot figyel, és konfigurálható prefixszel izolálja a saját Keyspace-ét, így egyetlen TiKV klaszter több egymást nem zavaró AnyDB példányt tud üzemeltetni.

| Protokoll | Alapértelmezett port | Funkciókapcsoló | Kompatibilitási és replikációs hatókör |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL 19 protokoll és `pgoutput` kétféle irányú logikai replikáció |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB 11.8 protokoll és Binlog kétféle irányú replikáció |
| Oracle(IvorySQL) | `1521` | `oracle` | Az [IvorySQL](https://github.com/IvorySQL/IvorySQL) szemantika, TNS protokoll és logikai változási áram referenciája |
| Valkey(Redis) | `6379` | `valkey` | Valkey 9.2 protokoll (alapértelmezetten RESP2, `HELLO 3`-mal RESP3-ra frissíthető), Lua 5.1/Function (alapértelmezetten RESP2, `setresp(3)`-al RESP3 aktíválható) és `PSYNC2`/AOF replikáció |

A fő folyamatok kompatibilitását és a nyílt forráskódú alkalmazások, kezelőeszközök végponttól végpontig terjedő regressziós tesztjei a [compat](https://atomgit.com/anydb/compat) repóban találhatók.

## Másolatként és távoli mentés

A protokollok natív replikációs áramai segítségével az AnyDB meglévő üzleti elsődleges adatbázisok és alkalmazáskód módosítása nélkül másolatként szinkronizálhat adatot:

- Távoli katasztrófavédelmi mentés: adatközpözön átívelő feliratkozás a felső szintű elsődleges adatbázis változásaira, központi perzisztálás egyetlen TiKV klaszterbe.
- Olvasási és riport terhelés elosztása: az üzleti olvasási lekérdezések, statisztikai exportok és mentéshúzások átvétele, a forrás elsődleges adatbázis terhelésének csökkentése.
- Kétirányú védelem a csapdagyan ellen és fokozatos átállás: tranzakció-forrás azonosítók használata a replikációs csapdák elkerülésére, migráció során dupla írás összehasonlítás és váltás próbaképek támogatása.

## Több tenansz és governance

- Tenansz és adatbázis szeparáció: `u64` szintű tenansz- és `u64` szintű adatbázis-azonosítókat támogat; az inaktív tenanszok mindössze kb. 1 KB metaadatot foglalnak el, nem alloig nem sziget szál vagy üres Region.
- Kapcsolat ütemezés és kiszáraztatás: az [hio](https://crates.io/crates/hio) alapú magonkénti kötés és záras hálózati eseménykör; a szabad kapcsolat állapotai kiszáraztatva parkolhatók a memóriamenedzsment aljának kontrollja érdekében.
- Negyedszintű időtúllépés-kezelés: tenansz, adatbázis, felhasználó és session négy rétegen a legkisebb nem nulla érték határozza meg az időtúllépés plafont, egységesen korlátozva a lassú lekérdezéseket és a hosszú tranzakciókat.
- Használati elszámolás: tenansz-, adatbázis- és felhasználó-alapú valós idejű olvasás-írás, számítás és tárolási használati statisztika, több tenanszt kezelő díszabályozási rendszerek kiépítéséhez.

## Nagy létszámú konténerek és kínai szófagadás

- Százmilliónyi konténer tárolása: Valkey(Redis) Hash, Set, ZSet, List, Stream és Bitmap objektumai versionált al-kulcsokra szedve tárolódnak a TiKV-ben; a nagy konténerek törlése verzióváltással, háttérben aszinkron tisztítással történik, az eldugott sorokat a változási áram és magközi értesítés ébreszti.
- Kínai szófagadás és teljes szöveges keresés: az SQL teljes szöveges keresés és a Valkey keresés közösen használja a [mcut](https://crates.io/crates/mcut) kínai szófagadót és a [lexf](https://crates.io/crates/lexf) szóalak-egyesítést a fordított indexek felépítéséhez.

## Modulstruktúra

| Könyvtár | Feladat |
| --- | --- |
| `core/` | Protokollfüggetlen típusok, aritmetikai kódolás, tuple-szerializálás és vektoros kifejezés-kiértékelés |
| `codec/` | Bináris kódolás és kódgeneráló eszközök |
| `kv/` | TiKV gRPC transportszint, áramszabályozás, Keyspace-fogantyúk és tranzakciókoordináció |
| `engine/` | Könyvtár-metaadatok, AutoID, indexek, tranzakciós tárolás, online DDL, partícionálás és teljes szöveges keresés |
| `pg/` | PostgreSQL vezérlőprotokoll, hálózati csatlakozás, SPI, logikai replikáció és szerveroldal |
| `sql/` | SQL-grammatika, optimalizáló, végrehajtási terv generálása, rendszer nézetek, eljárási nyelvek és trigger-ek |
| `plugin/` | Beépített bővítmények és PG C ABI kompatibilis adapterek |
| `app/` | Beágyazott futásidő, szolgáltatási démonok és parancssori eszközök |
| `tests/` | Fő kompatibilitási értékelések és végponttól végpontig terjedő ellenőrzési tesztesetek |

## Konténerek gyors indítása

Klónozza a független [AnyDB-konténer-telepítési tárolót](https://github.com/anydb-run/docker), és egyetlen paranccsal kipróbálhatja a bemutatóklasztert vagy a beépített konzolos helyi fejlesztői környezetet:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimális bemutatóklaszter (az adatok perzisztens köte a ./data/pd és a ./data/tikv útvonalakon)
mkdir -p data/pd data/tikv && docker compose up -d

# Vagy indítsa el a jelszómentes pgAdmin-konzolos, egyetlen paranccsal elérhető helyi fejlesztői környezetet
cd dev && ./up.js
```

Belföldi hálózaton az AtomGit-cím használható: `https://atomgit.com/anydb/docker.git`; további konfigurációs és paraméterleírások a [docker](https://atomgit.com/anydb/docker) oldalon.

## Fordítás és futtatás

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

A konfigurációs fájl a [NestedText](https://nestedtext.org/) formátumot használja (a [serde_nt](https://crates.io/crates/serde_nt) elemzi):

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

- `keyspace`: API v2 Keyspace név.
- `auto_create_keyspace`: ha a Keyspace hiányzik, a PD által automatikusan létrehozzák-e.
- `worker_core_cnt`: munkamagok száma; ezenkívül 1 infrastruktúramagot oszt ki automatikusan CDC és GC kezelésére.
- `plain_listen`: szövegértelmezés szerver figyelési címe.
- `admin_listen`: kezelőfelület és monitorozási mutatók figyelési címe.
- `default_tenant_timeout`: új tenanszok alapértelmezett időtúllépési sablonja (milliszekundumban, `0` = korlátlan).
- `tls_mode`: átviteli biztonsági mód, támogatva: `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: vesszővel elválasztott PD-csomópont-címek listája.

A teljesítményterhelési és összehasonlító eredmények itt tekinthetők meg: [bench](https://atomgit.com/anydb/bench).

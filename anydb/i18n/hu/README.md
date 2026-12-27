<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Kattintson az AnyDB többprotokollú, elosztott adatbázis kipróbálásához" />
    </picture>
  </a>
</p>

# AnyDB

Az AnyDB egy teljesen Rust nyelven írt, többprotokollú adatbázis, amely egy egységes kulcs-érték tárolási interfészen, egy magos, megosztott, zárolásmentes futtatókörnyezeten és egy helyi, nagy sűrűségű tárolómotoron alapul.

Több protokollt integrál egy egységes tárolómotor, többfelhasználós támogatás és felhasználásmérés alapjaira, így nincs szükség külön példányok karbantartására az eltérő motorokhoz. Zökkenőmentes skálázást, valamint több millió inaktív kapcsolat felfüggesztését támogatja.

Az AnyDB önálló elsődleges adatbázisként való futtatás mellett közvetlenül csatolható meglévő PostgreSQL (PG) vagy Valkey (Redis) elsődleges példány másodlagos példányaként is, távoli biztonsági mentéshez, kizárólagos olvasású elemzések kiszolgálásához és fokozatos migráláshoz. A MariaDB és az Oracle esetében hasonló képességek továbbra is a fejlesztési terv részei.

## Protokoltámogatás

A PostgreSQL és a Valkey alapértelmezés szerint engedélyezve van a szerveren, és igény szerint a Cargo funkcióflagjein keresztül kikapcsolhatók. A MariaDB és az Oracle nem része az alapértelmezett funkciókészletnek, ezért kifejezetten engedélyezni kell őket. Minden protokoll a saját portján figyel, és kulcselőtagokon keresztül elkülöníti a hozzá rendelt adathalmazt, így egyetlen példány több munkateret is üzemeltethet anélkül, hogy kölcsönösen befolyásolnák egymást.

- PostgreSQL (`pg`, alapértelmezés szerint engedélyezve, alapértelmezett port: `5432`): PostgreSQL 19 protokoll és kétirányú logikai replikáció a `pgoutput` alapján.
- Valkey (`valkey`, alapértelmezés szerint engedélyezve, alapértelmezett port: `6379`): Valkey 9.2 protokoll (alapértelmezés szerint RESP2, `HELLO 3` használatával RESP3-ra frissíthető), Lua 5.1/függvények (alapértelmezés szerint RESP2, `setresp(3)` használatával RESP3 engedélyezhető), valamint `PSYNC2`/AOF replikáció.
- MariaDB (`mariadb`, alapértelmezés szerint letiltva, fejlesztési tervben, alapértelmezett port: `3306`): MariaDB 13.2 protokoll és kétirányú Binlog-replikáció.
- Oracle (`oracle`, alapértelmezés szerint letiltva, fejlesztési tervben, alapértelmezett port: `1521`): [IvorySQL](https://github.com/IvorySQL/IvorySQL)-alapú szemantika, TNS-protokoll és logikai változási adatfolyamok.

Végponttól végpontig terjedő regressziós tesztek, amelyek lefedik a nyílt forráskódú alkalmazások és kezelőeszközök alapvető munkafolyamataival való kompatibilitást; további részletekért lásd: [compat](https://atomgit.com/anydb/compat).

## Másolás és helyszínen kívüli mentés

Az AnyDB az egyes protokollok natív replikációs folyamatainak befogadásával szinkronizálhatja az adatokat replikaként anélkihogy módosítaná a meglévő elsődleges adatbázisokat vagy az alkalmazáskódot:

- Adatközpontokon átívelő katasztrófaelhárítási mentés: Feliratkozás az adatközpontokon belüli, felfelé irányuló elsődleges adatbázisok változásaira, majd azok mentése az egységes kulcs-érték tárolóba.
- Csak olvasási és jelentéskészítési leterhelés-csökkentés: A csak olvasási üzleti lekérdezések, statisztikai exportok és mentésből történő betöltések kezelése az eredeti elsődleges adatbázis terhelésének csökkentésére.
- Kétirányú hurokmegelőzés és fokozatos átállás: A replikációs hurkok megelőzéséhez tranzakcióforrás-azonosítók használata, támogatva a kettős írási összehasonlítást és az átállási próbákat a migráció során.

## Többbérlőség és felügyelet

- Szervezeti és adatbázis-izoláció: Támogatja az `u64`-es szervezeti azonosítókat és az `u64`-es adatbázis-azonosítókat. Egy inaktív szervezet körülbelül 1 KB metaadatot fogyaszt, és nem foglal le dedikált szálakat vagy memóriaterületeket.
- Csatlakozás-ütemezés és állapot-dehidratálás: A magonkénti kötés és a zárolásmentes hálózati eseményhurok a [hio](https://crates.io/crates/hio) segítségével valósul meg. Az inaktív csatlakozások állapotai dehidratálhatók és felfüggeszthetők, így a memória alapvető szintje észszerű határokon belül marad.
- Négyszintű időtúllépés-kezelés: A szervezet, az adatbázis, a felhasználó és a munkamenet szintjén meghatározott legkisebb nem nulla érték szolgál időtúllépési korlátként, egységes korlátot szabva a lassú lekérdezéseknek és a hosszú ideig futó tranzakcióknak.
- Felhasználás-mérés és költségelosztás: A be- és kimeneti műveletek, a számítási kapacitás és a tárhelyhasználat valós időben, szervezet, adatbázis és felhasználó szerint kerül nyilvántartásra, megkönnyítve a többszervezeti számlázási rendszerek kialakítását.

## Ultra-nagy tárolók és kínai szótöredék-meghatározás

- Több százmillió elemre terjedő tárolókapacitás: A Valkey (Redis) Hash, Set, ZSet, List, Stream és Bitmap tárolói verziózott alkulcsokra bonthatók, majd a kulcs-érték tárolóban kerülnek mentésre. A nagy tárolók törlése verzióváltással és aszinkron háttértakarítással történik, miközben a blokkoló sorok ébresztéseit változási folyamatok és magok közötti értesítések hajtják végre.
- Kínai szótöredék-meghatározás és teljes szöveges keresés: Mind az SQL teljes szöveges keresése, mind a Valkey Search a [mcut](https://crates.io/crates/mcut) segítségével végzi a kínai szótöredék-meghatározást, a [lexf](https://crates.io/crates/lexf) pedig a szótőalakításért felelős az invertált indexek létrehozásához.

## Ütemterv: MariaDB & Oracle

A felhasználók számára elérhető szállítási kör ebben a szakaszban a PostgreSQLt, a Valkeyt és a megosztott infrastruktúrát foglalja magában. A MariaDB és az Oracle protokolljai, nyelvjárásai, rendszernézetei, replikációja és kompatibilitási csomagjai továbbra is benne vannak a kódbázisban és a regressziós tesztelési kapukban, de az alapértelmezett elosztásba nem kerülnek bele:

- `app/srv` és `app/embed` alapértelmezett Cargo-funkciói közé csak a `pg`, a `valkey`, a `builtin_all` és a `pg_abi` tartozik; a MariaDB vagy az Oracle összeállításához kifejezetten engedélyezni kell a `mariadb` vagy az `oracle` funkciót.
- A konténeres és helyi fejlesztési konfigurációk alapértelmezés szerint `mariadb.enabled` és `oracle.enabled` értéket állítanak be `false` értékre; a dedikált integrációs profilok ismét engedélyezhetik őket.
- A kapcsolódó feladatkártyák az `issue/next/` alatt találhatók, és olyan kategóriákba vannak csoportosítva, mint a kompatibilitási csomagok, a rendszergazdálkodás, a replikáció, az ökoszisztémaalkalmazások és a teljesítmény. A jelenlegi főágban ezekhez nem rendeltek párhuzamos fejlesztési irányokat.
- A `./test.sh` és a `./sh/clippy.sh` továbbra is a `--all-features` kapcsolót használja, így a két motorhoz tartozó meglévő tesztek továbbra is regressziós tesztelési kapuk maradnak, nem pedig aktuális elfogadási kritériumok.

Az ismételt engedélyezéshez először be kell fejezni a PostgreSQLre, a Valkeyre és a megosztott infrastruktúrára vonatkozó P0/P1 hátralékbejegyzéseket, meg kell adni legalább egy reprodukálható, valós alkalmazáson alapuló elfogadási útvonalat, és igazolni kell, hogy ezek már nem fognak újra versengeni a megosztott futtatók vagy protokollútvonalakért.

## Modulszerkezet

- `core/`: Protokollfüggetlen primitív típusok, számtani kódolás, tuple-sorozatosítás, teljes szövegű infrastruktúra és vektorizált kifejezésértékelés.
- `net/`: Protokollokon átívelő megosztott hálózati primitívek és hallgatóösszerakás.
- `kv/`: Egységes tárolási interfész (`spi`), tömörített formátumok, helyi LSM-motor, MVCC-tranzakciók, shard-útvonalválasztás, RPC és aszinkron tömörítés.
- `engine/`: Katalógusmetadatok, AutoID, indexek, tranzakciós tárolás, online DDL, partícionálás, teljes szövegű keresés, szervezeti könyvtár, használati mérés és változásadatok rögzítése.
- `sql/`: SQL-nyelvjárások, köztes reprezentáció, tervoptimalizálás, futtató, virtuális gép és triggerek.
- `db/pg/`: PostgreSQL-protokoll, elemzés, kötés, hálózati hozzáférés, motor, rendszernézetek és logikai replikáció.
- `db/valkey/`: Valkey-protokoll, tárolás, szerver, replikáció, sorok, Lua, JSON és keresés.
- `db/mariadb/`, `db/oracle/`: A MariaDB és az Oracle protokolljai és megvalósításai a fejlesztési útvonalon.
- `plugin/`: Beépített bővítmények és PG C ABI-kompatibilis adapterek.
- `app/`: Beágyazott futtatókörnyezet, szolgáltatásdémonok, kezelőfelületek és parancssori eszközök.
- Tesztcsonkok és fejlesztési segéd-futtatókörnyezetek.
- Alapvető kompatibilitásértékelési és végponttól végpontig terjedő ellenőrzési tesztesetek.

## Gyorsindítás konténerekkel

Klónozd a [különálló AnyDB konténertelepítési tárolót](https://github.com/anydb-run/docker), hogy egyetlen paranccsal helyi egycsomópontos vagy beépített konzolos fejlesztői környezetet indíts:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimális egycsomópontos szolgáltatás (az adatok a ./data/anydb könyvtárba mentődnek)
./up.js

# Vagy indíts egy kattintással működő helyi fejlesztőkörnyezetet, amely jelszó nélküli pgAdmin 4, phpMyAdmin és DbGate konzolokat tartalmaz
./dev.js
```

Kínai szárazföldi hálózatok esetén használhatod helyette az AtomGit-címet `https://atomgit.com/anydb/docker.git`; a konfigurációs lehetőségekről és paraméterekről további információt a [docker](https://atomgit.com/anydb/docker) oldalon találsz.

## Építés és futtatás

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Tesztek futtatása

Futtasd a `./test.sh` parancsot a tároló gyökérkönyvtárában az összes funkció engedélyezéséhez, a rendszeres tesztek végrehajtásához és a hibák összegzéséhez. Fejlesztés közben a `-p` opcióval csomagokat, a `--test` opcióval tesztcsoportokat választhatsz, elkerülve a nem kapcsolódó tesztek fordítását. A végére egy tesztesetnév-töredéket is hozzáfűzhetsz.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

A Valkey engedélyezési, parancs-, hálózati, folyamat- és tárolási tesztesetei rendre az `access`, `command`, `network`, `pipeline` és `storage` könyvtárban találhatók. Az új teszteseteket tedd a megfelelő könyvtárba, és regisztráld a modult a `main.rs` fájlban. Az önálló globális allokátort igénylő teszteket külön kell fordítani.

A kezelőfelületnek saját munkaterülete van; futtasd a `./app/admin/test.sh` parancsot a helyi engedélyek és a használati olvasás/írás ellenőrzéséhez. Az `--all` hozzáadásával a tényleges adatbázis-létrehozás, a számítási csoportok és a mérési munkafolyamatok is ellenőrződnek, de ehhez előbb fel kell építened az `anydbd` programot.

### Konfiguráció

A konfigurációs fájlok a [NestedText](https://nestedtext.org/) formátumot használják, a [serde_nt](https://crates.io/crates/serde_nt) elemzi őket:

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

- `keyspace_prefix`: A motorok között megosztott kulcstér-előtag.
- `node_id`: Globálisan egyedi csomópontazonosító.
- `auto_create_keyspace`: Azt szabályozza, hogy a kulcstér automatikusan létrejöjjön-e, ha nem létezik.
- `worker_core_cnt`: A munkamagok száma. A rendszer automatikusan további egy infrastruktúramagot oszt ki a CDC és a GC számára.
- `admin_listen`: A kezelőfelület és a monitorozási mérőszámok figyelési címe.
- `default_org_timeout`: Az újonnan létrehozott szervezetek alapértelmezett időtúllépési sablonja millimásodpercben (`0` korlátlan időt jelent).
- `tls_mode`: A közlekedési biztonsági mód; támogatja a `disabled`, `allow` és `require` értékeket, amelyek közül az utóbbi kettőhöz mind a `tls_cert`, mind a `tls_key` beállítása szükséges.
- `pg`, `mariadb`, `oracle`, `valkey`: Minden motorhoz tartozó független konfigurációs szakasz; az `enabled` vezérli, hogy a figyelő engedélyezve van-e, a `plain_listen` pedig a nem titkosított figyelőcímet konfigurálja.
- `valkey.inline_value_max_byte`: Az inline értékek maximális mérete; az ennél nagyobb értékek a darabolt útvonalon keresztül futnak.

## Előre fordított kiadások és platformokon átívelő összeállítások

Valahányszor egy `pg-v*` címkét feltöltenek, a munkafolyamat párhuzamosan hat célplatformra készít kiadási csomagokat Linux, macOS és Windows (MSVC) esetén, Linux-konténerben (`anydb.pg-<os>-<arch>.tar.zst` és `SHA256SUMS.txt`), majd közzéteszi őket a GitHub Kiadásokban.

Helyi próbaüzemű összeállítás, ellenőrzés és egykattintásos kiadási folyamat:

```bash
# Platformokon átívelő fordítás és az összes célplatform helyi ellenőrzése Dockerrel (alapértelmezés szerint a ci/env/local.env tükörforrást használja)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Előnézet vagy az egykattintásos kiadás végrehajtása (frissíti a VERSION-t, commit, tag, és SSH-n keresztül feltölti a GitHubra)
./dist.js --dry-run
./dist.js
```

A rétegzett környezetváltozókért (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), az ütemezett képfelvásrlásokért és a munkafolyamati szkriptek dokumentációjáért tekintse meg a [Platformokon átívelő kiadás és folyamatos integráció](https://atomgit.com/anydb/anydb/blob/main/ci/README.md) oldalt.

A teljesítményterhelési tesztek és összehasonlítások eredményeiért tekintse meg a [bench](https://atomgit.com/anydb/bench) oldalt.

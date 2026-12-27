<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/hu/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/hu/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/hu/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/hu/mobile.24.svg" width="100%" alt="Kattintson az AnyDB többprotokollú, elosztott adatbázis kipróbálásához" />
    </picture>
  </a>
</p>

# AnyDB

Az AnyDB egy teljesen Rust nyelven írt többprotokollú adatbázis, amely egységes kulcs-érték tárolási interfészen, egymagos megosztott zárolásmentes futtatókörnyezeten és helyi nagy sűrűségű tárolómotoron alapul.

Több protokollt integrál egy egységes tárolómotorba, valamint többbérlős és felhasználásmérő alrendszerbe, így nem kell külön példányokat fenntartani az egyes motorokhoz. Sima skálázást és többmillió inaktív kapcsolat kiszáradásos felfüggesztését támogatja.

Független fő adatbázisként üzemeltetés mellett az AnyDB közvetlenül csatolható meglévő PostgreSQL (PG) vagy Valkey (Redis) fő adatbázis másolataként távoli mentéshez, csak olvasható elemzési terhelés átvételére és inkrementális migrációra. A MariaDB és Oracle megfelelő képességei még az útirvason vannak.

## Protokoltámogatás

A PostgreSQL és a Valkey alapértelmezés szerint engedélyezve van a szerveroldalon, és Cargo-funkciók címkéivel igény szerint karcsúsíthatók. A MariaDB és az Oracle nem része az alapértelmezett funkciókészletnek, ezért kifejezetten engedélyezni kell őket. Minden protokoll külön portot figyel, és kulcsrésprefix segítségével elkülöníti a saját adathalmazát, így ugyanazon példányon több, egymást nem zavaró munkaterület is futtatható.

- PostgreSQL (`pg`, alapértelmezés szerint engedélyezve, alapport: `5432`): PostgreSQL 19 protokoll, valamint kétirányú logikai replikáció a `pgoutput` segítségével.
- Valkey (`valkey`, alapértelmezés szerint engedélyezve, alapértelmezett port: `6379`): Valkey 9.2 protokoll (alapértelmezett RESP2, `HELLO 3` paranccsal RESP3-ra frissíthető), Lua 5.1/függvények (alapértelmezett RESP2, `setresp(3)` paranccsal RESP3 engedélyezhető) és `PSYNC2`/AOF replikáció.
- MariaDB (`mariadb`, alapértelmezés szerint letiltva, útiterv, alapértelmezett port: `3306`): MariaDB 13.2 protokoll és kétirányú Binlog-replikáció.
- Oracle (`oracle`, alapértelmezés szerint letiltva, útiterv, alapértelmezett port: `1521`): [IvorySQL](https://github.com/IvorySQL/IvorySQL) alapú szemantika, TNS-protokoll és logikai változási folyamat.

A nyílt forráskódú alkalmazások és kezelőeszközök alapvető munkafolyamataival való kompatibilitást fedő végpont-tesztek, lásd: [compat](https://atomgit.com/anydb/compat).

## Másolat és távoli mentés

A különböző protokollok natív replikációs áramainak beolvasásával az AnyDB másolatként szinkronizálhatja az adatokat anélkül, hogy a meglévő fő adatbázist vagy az alkalmazáskódot módosítaná:

- Távolsági katasztrófavédelmi mentés: Felsőbbrendű, adatközpontokon átívelő master adatbázis változásainak előfizetése és azok tartós mentése egy egységes kulcs-érték tárolóba.
- Csak olvasható és jelentéskészítő terhelés átvétele: Csak olvasható üzleti lekérdezések, statisztikai exportok és mentéshozzáférések feldolgozása a forrás fő adatbázis terhelésének csökkentése érdekében.
- Kétfelé hurokmegelőzés és fokozatos átállás: Tranzakciós forrás-azonosítók használata a replikációs hurokok megakadályozására, dual-write összehasonlítás és átállási gyakorlat támogatása migráció során.

## Több tenansz és governance

- Szervezeti és adatbázis-elválasztás: `u64` szervezeti azonosítókat és `u64` adatbázis-azonosítókat támogat. A tevékenytelen szervezetek mindössze körülbelül 1 KB metaadatot fogyasztanak, nem kapnak dedikált szálat vagy üres területet.
- Kapcsolat-ütemezés és állapot-dehidratáció: A [hio](https://crates.io/crates/hio) segítségével magonkénti kötés és zármentes hálózati eseménykezelő. Az inaktív kapcsolatok állapota dehidratálható és felfüggeszthető, hogy a memória-alapvonalat kontrollálható szinten tartsák.
- Négy szintű időtúllépés-kezelés: A szervezeti, adatbázis, felhasználói és munkameneti szintek közül a legkisebb nem nulla érték határozza meg az időtúllépés felső korlátját, egységes korlátot szabva a lassú lekérdezésekre és hosszú tranzakciókra.
- Használatmérés és költségelosztás: Szervezeten, adatbázison és felhasználósonként valós idejű olvasás-írás, számítási és tárolási használat nyomon követése, több szervezetre vonatkozó számlázási rendszerek megépítéséhez.

## Nagyméretű konténerek és kínai szótagolás

- Százmillió nagyságrendű konténer-tárolás: A Valkey (Redis) Hash, Set, ZSet, List, Stream és Bitmap konténerei verzióval ellátott alkulcsokra bontva kerülnek a kulcs-érték tárolóba. A nagy konténerek törlése verzióváltással és aszinkron háttérbeli tisztítással történik, a blokkoló sorok ébresztését pedig a változási folyamat és a magok közti értesítések hajtják végre.
- Kínai szótagolás és teljesszöveges keresés: Az SQL teljesszöveges keresés és a Valkey Search egyaránt a [mcut](https://crates.io/crates/mcut)-t használja kínai szótagolásra, és a [lexf](https://crates.io/crates/lexf)-t szói normalizálásra a fordított indexek építéséhez.

## Útirva: MariaDB és Oracle

Ez a fázis felhasználói kiszállítási határa a PostgreSQL, a Valkey és a megosztott alkatrészek terét fedi le. A MariaDB és Oracle protokollok, dialektusok, rendszerkatalógusok, replikáció és kompatibilitási szettek a kódbázisban és a regressziós tesztkapukban maradtak, de nem kerülnek az alapértelmezett kiadásba:

- Az `app/srv` és `app/embed` alapértelmezett Cargo-feature-jei csak a `pg`, `valkey`, `builtin_all` és `pg_abi`-t tartalmazzák; a MariaDB vagy Oracle építéséhez explicit `mariadb` vagy `oracle` feature engedélyezése szükséges.
- A konténer- és helyi fejlesztési konfigurációk alapértelmezés szerint `false`-ra állítják a `mariadb.enabled` és `oracle.enabled` értékeket; a szpecializált integrációs konfigurációk újrakapcsolhatják őket.
- A kapcsolatos feladatkártyák az `issue/next/` könyvtárban találhatók, kompatibilitási szett, adminisztráció, replikáció, ökoszisztéma-alkalmazások és teljesítmény kategóriákba csoportosítva. A jelenlegi főág nem rendel párhuzamos fejlesztői csatornát számukra.
- A `./test.sh` és a `./sh/clippy.sh` még mindig a `--all-features`-t használja, így mindkét motorra vonatkozó meglévő tesztek továbbra is regressziós tesztkapusként szolgálnak, nem jelenlegi elfogadási célokként.

Újraengedélyezésükhöz először be kell fejezni a PostgreSQL, Valkey és a megosztott alkatrészek P0/P1 hátralék feladatait, legalább egy reprodukálható, valós alkalmazásos elfogadási útvonalat kell biztosítani, és meg kell erősíteni, hogy nem fogják ismét megterhelni a megosztott végrehajtót vagy protokollutat.

## Modulstruktúra

- `core/`: Protokollfüggetlen alaptípusok, aritmetikai kódolás, tuple-sorozatosítás, teljes szövegű alapstruktúrák és vektorizált kifejezés-kiértékelés.
- `net/`: Protokollokon átívelő közös hálózati primitívek és figyelők összeállítása.
- `kv/`: Egységes tárolási interfész (`spi`), kompakt formátum, helyi LSM-motor, MVCC-transzakciók, shard-alapú útválasztás, RPC és aszinkron tömörítés.
- `engine/`: Könyvtár-metaadatok, AutoID, indexek, tranzakciós tárolás, online DDL, partíciók, teljes szövegű keresés, szervezeti könyvtárak, felhasználás-mérés és változás-követés.
- `sql/`: SQL-dialektusok, köztes reprezentáció, lekérdezésterv-optimalizálás, végrehajtó, virtuális gép és triggerek.
- `db/pg/`: PostgreSQL-protokoll, elemzés, lekötés, hálózati hozzáférés, motor, rendszernézetek és logikai replikáció.
- `db/valkey/`: Valkey-protokoll, tárolás, szerver, replikáció, sorok, Lua, JSON és keresés.
- `db/mariadb/`, `db/oracle/`: Az útitervben szereplő MariaDB- és Oracle-protokollok, valamint megvalósításaik.
- `plugin/`: Be
- `app/`: beágyazott futtatókörnyezet, szolgáltatási démon, kezelőfelület és parancssori eszközök.
- `dev/`: teszthelyettesítők és fejlesztési segédfuttatókörnyezet.
- `tests/`: alapvető kompatibilitás-értékelési és végponttól végpontig terjedő validációs tesztesetek.

## Gyors kezdés konténerekkel

Klónozza az [AnyDB konténeres telepítési tárhelyét](https://github.com/anydb-run/docker), és egyetlen kattintással elindíthat egy helyi egycsomópontú vagy beépített konzollal rendelkező fejlesztőkörnyezetet:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimális egycsomópontú szolgáltatás (az adatok tartósan a ./data/anydb könyvtárhoz csatolva)
./up.js

# Vagy indítható egyetlen lépésben a helyi fejlesztőkörnyezet, amely jelszómentes pgAdmin 4, phpMyAdmin és DbGate konzolokat tartalmaz
./dev.js
```

Kínai hálózatok esetén az AtomGit-cím, `https://atomgit.com/anydb/docker.git`, használható helyette. A konfigurációs lehetőségekről és paraméterekről további információkért tekintse meg a [docker](https://atomgit.com/anydb/docker) dokumentációt.

## Fordítás és futtatás

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Tesztek futtatása

A tárhely gyökérkönyvtárában futtassa a `./test.sh` parancsot az összes funkció engedélyezéséhez, a szokásos tesztek végrehajtásához és a hibás elemek összesítéséhez. Fejlesztés közben a `-p` opcióval csomagokat, a `--test` opcióval pedig tesztcsoportokat választhat, így elkerülhetők a nem kapcsolódó tesztek fordítása. A végén teszteset-nevrészlet is megadható.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

A Valkey jogosultsági, parancs-, hálózati, pipeline- és tárolási esetei rendre az `access`, `command`, `network`, `pipeline` és `storage` könyvtárakban találhatók. Az új eseteket a megfelelő könyvtárba helyezze, majd regisztrálja a modult a `main.rs`-ben. Az önálló globális allokátort igénylő tesztek külön fordítandók.

A kezelőfelületnek külön munkaterülete van: futtassa a `./app/admin/test.sh` parancsot a helyi jogosultságok és az olvasási-írási használat ellenőrzéséhez. Az `--all` opcióval egyszerre ellenőrizhető a valódi adatbázisnyitás, a számítási csoportok és a mérési folyamat; ehhez előbb össze kell állítani az `anydbd` programot.

### Konfiguráció

A konfigurációs fájlok [NestedText](https://nestedtext.org/) formátumban készülnek, és a [serde_nt](https://crates.io/crates/serde_nt) értelmezi őket:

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

- `keyspace_prefix`: az egyes motorok által közösen használt kulcstér-előtag.
- `node_id`: globálisan egyedi csomópontazonosító.
- `auto_create_keyspace`: ha a kulcstér nem létezik, automatikusan létrehozható-e.
- `worker_core_cnt`: a munkaerőmagok száma. A rendszer automatikusan további egy infrastruktúra-magot rendel hozzá a CDC és a GC számára.
- `admin_listen`: a kezelőfelület és a figyelési metrikák figyelési címe.
- `default_org_timeout`: az újonnan létrehozott szervezetek alapértelmezett időtúllépési sablonja, millimásodpercben (`0` korlátlan időt jelent).
- `tls_mode`: a transzportbiztonsági mód; a `disabled`, `allow` és `require` értékek támogatottak, az utóbbi kettőhöz a `tls_cert` és a `tls_key` együttes konfigurálása szükséges.
- `pg`, `mariadb`, `oracle`, `valkey`: az egyes motorok külön konfigurációs szakaszai; az `enabled` beállítás kapcsolja be vagy ki a figyelést, a `plain_listen` pedig a nem titkosított figyelési címet állítja be.
- `valkey.inline_value_max_byte`: a beágyazott értékek maximális mérete; ennél nagyobb értékek esetén a rendszer tömbösített útvonalra vált.

## Előre fordított kiadás és platformon átívelő fordítás

Minden alkalommal, amikor `pg-v*` címkét push-olnak, a munkafolyamat Linux konténerben párhuzamosan előállítja a Linux, macOS és Windows (MSVC) hat célplatformra szánt kiadói csomagokat (`anydb.pg-<os>-<arch>.tar.zst` és `SHA256SUMS.txt`), majd közzéteszi őket GitHub Releases-en.

Helyi szinten a fordítás, validálás és egygombos kiadás folyamatának szárazfutása:

```bash
# Helyi Docker kereszt-fordítás és validálás minden célplatformra (alapértelmezett image-tár: ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Egygombos kiadás előnézete vagy végrehajtása (VERSION frissítése, commit, címkézés és SSH-en keresztüli GitHub push)
./dist.js --dry-run
./dist.js
```

A rétegzett környezetváltozók (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), az időzített image-frissítések és a munkafolyamat-szkript dokumentáció megtalálhatók itt: [Platformon átívelő kiadás és folyamatos integráció](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

A teljesítményterheléses tesztek és az összehasonlító eredményekről lásd a [bench](https://atomgit.com/anydb/bench) dokumentációt.

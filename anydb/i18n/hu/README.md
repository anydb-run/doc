<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/hu/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/hu/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/hu/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/hu/mobile.24.svg" width="100%" alt="Kattints, hogy kipróbáld az AnyDB többprotokolos elosztított adatbázist" />
    </picture>
  </a>
</p>

# AnyDB

Az AnyDB egy teljesen Rustban írt, elosztott, több protokolt támogató adatbázis. A(z) [TiKV](https://github.com/tikv/tikv) kulcs

Egyesíti a különböző protokollokat egységes elosztott tárolási, több bérlős és használatmérési alaprendszeren, így nem szükséges különálló klaszterek üzemeltetése motoronként. Sima vízszintes skálázást támogat, tízmilliók nagyságrendjéig méretezhető, és több millió inaktív kapcsolatot is képes kiszolgálni.

Független fő adatbázisként üzemeltetés mellett az AnyDB közvetlenül csatolható meglévő PostgreSQL (PG) vagy Valkey (Redis) fő adatbázis másolataként távoli mentéshez, csak olvasható elemzési terhelés átvételére és inkrementális migrációra. A MariaDB és Oracle megfelelő képességei még az útirvason vannak.

## Protokoltámogatás

A PostgreSQL és a Valkey alapértelmezés szerint engedélyezve van a szerver oldalon, Cargo feature-jelekkel igény szerint testreszabható. A MariaDB és Oracle nem része az alapértelmezett feature-halmaznak, explicit engedélyezés szükséges. Minden protokoll saját portot figyel, és konfigurálható előtaggal szegregálja a saját kulcsterületét, így egyetlen TiKV klaszter több AnyDB példányt is zavarmentesen képes üzemeltetni.

| Protokoll | Alapértelmezett port | Feature-jel | Alapértelmezett állapot | Kompatibilitás és replikáció határa |
| --- | --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | Engedélyezve | PostgreSQL 19 protokoll és `pgoutput`-on alapuló kétfelé logikai replikáció |
| Valkey (Redis) | `6379` | `valkey` | Engedélyezve | Valkey 9.2 protokoll (alapértelmezett RESP2, `HELLO 3`-mal RESP3-ra váltható), Lua 5.1/függvény (alapértelmezett RESP2, `setresp(3)`-mal RESP3 engedélyezhető) és `PSYNC2`/AOF replikáció |
| MariaDB (MySQL) | `3306` | `mariadb` | Letiltva, útirvason | MariaDB 13.2 protokoll és kétfelé Binlog-replikáció |
| Oracle (IvorySQL) | `1521` | `oracle` | Letiltva, útirvason | [IvorySQL](https://github.com/IvorySQL/IvorySQL)-on alapuló szemantika, TNS-protokoll és logikai módosítási áram |

A nyílt forráskódú alkalmazások és kezelőeszközök alapvető munkafolyamataival való kompatibilitást fedő végpont-tesztek, lásd: [compat](https://atomgit.com/anydb/compat).

## Másolat és távoli mentés

A különböző protokollok natív replikációs áramainak beolvasásával az AnyDB másolatként szinkronizálhatja az adatokat anélkül, hogy a meglévő fő adatbázist vagy az alkalmazáskódot módosítaná:

- Távoli katasztrófakorlátos mentés: Feliratkozás a távoli adatközpontban lévő upstream fő adatbázis módosításaira, és azok központi perzisztálása ugyanabba a TiKV klaszterbe.
- Csak olvasható és jelentéskészítő terhelés átvétele: Csak olvasható üzleti lekérdezések, statisztikai exportok és mentéshozzáférések feldolgozása a forrás fő adatbázis terhelésének csökkentése érdekében.
- Kétfelé hurokmegelőzés és fokozatos átállás: Tranzakciós forrás-azonosítók használata a replikációs hurokok megakadályozására, dual-write összehasonlítás és átállási gyakorlat támogatása migráció során.

## Több tenansz és governance

- Szervezeti és adatbázis-szegregáció: `u64` szervezeti azonosítók és `u64` adatbázis-azonosítók támogatása. Az inaktív szervezetek csak kb. 1 KB metaadatot használnak, nem kapnak dedikált szálakat vagy üres Regiókat.
- Kapcsolat-ütemezés és állapot-dehidratáció: A [hio](https://crates.io/crates/hio) segítségével magonkénti kötés és zármentes hálózati eseménykezelő. Az inaktív kapcsolatok állapota dehidratálható és felfüggeszthető, hogy a memória-alapvonalat kontrollálható szinten tartsák.
- Négy szintű időtúllépés-kezelés: A szervezeti, adatbázis, felhasználói és munkameneti szintek közül a legkisebb nem nulla érték határozza meg az időtúllépés felső korlátját, egységes korlátot szabva a lassú lekérdezésekre és hosszú tranzakciókra.
- Használatmérés és költségelosztás: Szervezeten, adatbázison és felhasználósonként valós idejű olvasás-írás, számítási és tárolási használat nyomon követése, több szervezetre vonatkozó számlázási rendszerek megépítéséhez.

## Nagyméretű konténerek és kínai szótagolás

- Százezermilliók nagyságrendjének konténertárolás: A Valkey (Redis) Hash, Set, ZSet, List, Stream és Bitmap konténereit verziózott alkulcsokként szétválasztja és a TiKV-ba helyezi. A nagy konténerek verzióváltással és aszinkron háttér-takarítással törlődnek, míg a blokkolós sorok ébresztését a módosítási áram és a magok közti értesítések hajtják.
- Kínai szótagolás és teljesszöveges keresés: Az SQL teljesszöveges keresés és a Valkey Search egyaránt a [mcut](https://crates.io/crates/mcut)-t használja kínai szótagolásra, és a [lexf](https://crates.io/crates/lexf)-t szói normalizálásra a fordított indexek építéséhez.

## Útirva: MariaDB és Oracle

Ez a fázis felhasználói kiszállítási határa a PostgreSQL, a Valkey és a megosztott alkatrészek terét fedi le. A MariaDB és Oracle protokollok, dialektusok, rendszerkatalógusok, replikáció és kompatibilitási szettek a kódbázisban és a regressziós tesztkapukban maradtak, de nem kerülnek az alapértelmezett kiadásba:

- Az `app/srv` és `app/embed` alapértelmezett Cargo-feature-jei csak a `pg`, `valkey`, `builtin_all` és `pg_abi`-t tartalmazzák; a MariaDB vagy Oracle építéséhez explicit `mariadb` vagy `oracle` feature engedélyezése szükséges.
- A konténer- és helyi fejlesztési konfigurációk alapértelmezés szerint `false`-ra állítják a `mariadb.enabled` és `oracle.enabled` értékeket; a szpecializált integrációs konfigurációk újrakapcsolhatják őket.
- A kapcsolatos feladatkártyák az `issue/next/` könyvtárban találhatók, kompatibilitási szett, adminisztráció, replikáció, ökoszisztéma-alkalmazások és teljesítmény kategóriákba csoportosítva. A jelenlegi főág nem rendel párhuzamos fejlesztői csatornát számukra.
- A `./test.sh` és a `./sh/clippy.sh` még mindig a `--all-features`-t használja, így mindkét motorra vonatkozó meglévő tesztek továbbra is regressziós tesztkapusként szolgálnak, nem jelenlegi elfogadási célokként.

Újraengedélyezésükhöz először be kell fejezni a PostgreSQL, Valkey és a megosztott alkatrészek P0/P1 hátralék feladatait, legalább egy reprodukálható, valós alkalmazásos elfogadási útvonalat kell biztosítani, és meg kell erősíteni, hogy nem fogják ismét megterhelni a megosztott végrehajtót vagy protokollutat.

## Modulstruktúra

| Könyvtár | Feladat |
| --- | --- |
| `core/` | Protokollfüggetlen típusok, keret-kódolás/dekódolás, aritmetikus kódolás, tuple-szerializálás, teljesszöveges alapszerkezet és vektoros kifejezéskiszámítás |
| `net/` | Több protokollt átfogó hálózati primitívek és listener-szerelés |
| `kv/` | TiKV gRPC-transzportszint, coprocessorok, sávszabályozás, Keyspace-kezelők és tranzakció-koordinálás |
| `engine/` | Katalógus-metaadatok, AutoID, indexek, tranzakciós tárolás, online DDL, partíciók, teljesszöveges keresés, szervezeti katalógus, használatmérés és módosításfogás (change capture) |
| `sql/` | SQL-dialektusok, köztes reprezentáció, tervek optimalizálása, végrehajtó, virtuális gép és triggerek |
| `db/pg/` | PostgreSQL-protokoll, elemzés, lekötés, hálózati hozzáférés, motor, rendszeres nézetek és logikai replikáció |
| `db/valkey/` | Valkey-protokoll, tárolás, szerver, replikáció, sorok, Lua, JSON és keresés |
| `db/mariadb/`、`db/oracle/` | A MariaDB- és Oracle-protokollok, valamint megvalósításaik az útitervben |
| `plugin/` | Beépített bővítmények és PG C ABI-kompatibilis adapterek |
| `app/` | Beágyazott futtatókörnyezet, szolgáltatási démonok, kezelőfelületek és parancssori eszközök |
| `dev/` | Tesztdobok és fejlesztési segédfuttatókörnyezet |
| `tests/` | Mag kompatibilitási értékelések és végponttól végpontig terjedő validációs tesztesetek |

## Gyors kezdés konténerekkel

Klónozza le a [AnyDB konténeres telepítési tárhelyét](https://github.com/anydb-run/docker), és egyetlen paranccsal indíthat el egy bemutatóklasztert vagy beépített kezelőfelülettel rendelkező helyi fejlesztési környezetet:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimális magklaszter (az adatok tartósan a ./data/pd és a ./data/tikv könyvtárakba vannak rögzítve)
./up.js

# Vagy indítsa el az egy kattintással létrehozható helyi fejlesztési környezetet, amely jelszó nélkül elérhető pgAdmin 4- és phpMyAdmin-kezelőfelületet tartalmaz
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
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: az egyes motorok által közösen használt API v2 kulcstér-előtag.
- `node_id`: a számítási csomópont globálisan egyedi azonosítója.
- `auto_create_keyspace`: ha a kulcstér nem létezik, automatikusan létrehozza-e a PD.
- `worker_core_cnt`: a munkaerőmagok száma. A rendszer automatikusan további egy infrastruktúra-magot rendel hozzá a CDC és a GC számára.
- `admin_listen`: a kezelőfelület és a figyelési metrikák figyelési címe.
- `default_org_timeout`: az újonnan létrehozott szervezetek alapértelmezett időtúllépési sablonja, millimásodpercben (`0` korlátlan időt jelent).
- `tls_mode`: a transzportbiztonsági mód; a `disabled`, `allow` és `require` értékek támogatottak, az utóbbi kettőhöz a `tls_cert` és a `tls_key` együttes konfigurálása szükséges.
- `pg`, `mariadb`, `oracle`, `valkey`: az egyes motorok külön konfigurációs szakaszai; az `enabled` beállítás kapcsolja be vagy ki a figyelést, a `plain_listen` pedig a nem titkosított figyelési címet állítja be.
- `valkey.inline_value_max_byte`: a beágyazott értékek maximális mérete; ennél nagyobb értékek esetén a rendszer tömbösített útvonalra vált.
- `tikv.pd_endpoint_li`: a PD-csomópontok címeinek vesszővel elválasztott listája.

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

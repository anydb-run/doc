# AnyDB

Az AnyDB egy elosztott, többprotokollú adatbázis, amely teljesen Rust nyelven íródott. A [TiKV](https://github.com/tikv/tikv) kulcs-érték tárolóra és a zárszabad, processzor-onkénti ütemezésre építve jelenleg a PostgreSQLt (PG) és a Valkeyt (Redis) szolgáltatja elsődleges vonalon, miközben folyamatosan erősíti a közös org, katalógus, tranzakció, index és szemétgyűjtési alapját. A MariaDB (MySQL) és az Oracle (IvorySQL) megőrzi implementációit és tesztjeit, de alapértelmezetten letiltottak, és az útitervbe kerültek.

Több protokollt egységesít egyetlen elosztott tárolási, több bérlős és mérési alapra, így elhagyható a különböző motorokhoz tartozó külön kluszterek karbantartása. Emellett sima vízszintes skálázást támogat több tízmilliós méretig, és több millió inaktív kapcsolatot is képes kiszolgálni.

Az önálló elsődleges adatbázisként való futás mellett az AnyDB közvetlenül csatolható meglévő PostgreSQL (PG) vagy Valkey (Redis) elsődleges adatbázis replikájaként távoli mentésre, csak olvasható analitikai teherátvitelre és inkrementális migrációra. Ugyanazok a képességek a MariaDB-re és az Oracle-re vonatkozóan az útiterven maradtak.

## Protokoltámogatás

A PostgreSQL és a Valkey szerveroldalon alapértelmezetten engedélyezett, és Cargo funkciókapcsolókkal szelektíven csökkenthető. A MariaDB és az Oracle nem része az alapértelmezett funkciócsomagnak, és explicit opt-in szükséges hozzájuk. Minden protokoll külön porton figyel, és konfigurálható előkéssel izolálja a saját Keyspace-ét, így egyetlen TiKV kluszter több AnyDB példányt is üzemeltethet zavarok nélkül.

| Protokoll | Alapértelmezett port | Funkciókapcsoló | Alapértelmezett állapot | Kompatibilitási és replikációs hatókör |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Engedélyezve | PostgreSQL 19 protokoll és kétirányú logikai replikáció `pgoutput`-on keresztül |
| Valkey(Redis) | `6379` | `valkey` | Engedélyezve | Valkey 9.2 protokoll (alapértelmezetten RESP2, `HELLO 3`-al történő RESP3-ra frissítéssel), Lua 5.1/Függvény (alapértelmezetten RESP2, `setresp(3)`-al engedélyezett RESP3), valamint `PSYNC2`/AOF replikáció |
| MariaDB(MySQL) | `3306` | `mariadb` | Letiltva, útiterv | MariaDB 11.8 protokoll és kétirányú Binlog-replikáció |
| Oracle(IvorySQL) | `1521` | `oracle` | Letiltva, útiterv | [IvorySQL](https://github.com/IvorySQL/IvorySQL)-on alapuló szemantika, TNS protokoll és logikai változási áramok |

A nyílt forráskódú alkalmazások és kezelési eszközökkel való alapfolyamat-kompatibilitást lefedő végpont-végpont regressziós tesztek a [compat](https://atomgit.com/anydb/compat) tárházon érhetők el.

## Replikák és távoli mentés

Az egyes protokollok natív replikációs folyamatainak beolvasásával az AnyDB replikaként szinkronizálhatja az adatok meglévő elsődleges adatbázisok vagy alkalmazási kód módosítása nélkül:

- Távoli katasztrófavédelmi mentés: előfizetés a data center-eken átívelő felsőbbrendű elsődleges adatbázis változásaira, központi megőrzés ugyanabban a TiKV-környezetben.
- Csak olvasható és riportoló terheléselosztás: csak olvasható üzleti lekérdezések, statisztikai exportok és mentések kezelése a forrás elsődleges adatbázis terhelésének csökkentése érdekében.
- Kétirányú hurokmentesség és fázisozott átkötés: tranzakció-származási azonosítók használata a replikációs hurkok megakadályozására, kettős írás összehasonlítások és átkötési gyakorlatok támogatásával migrálás során.

## Többbérlőség és felügyelet

- Szervezet- és adatbázis-elválasztás: `u64` szervezeti és `u64` adatbázis-azonosítókat támogat. Egy tehetetlen szervezet mindössze kb. 1 KB metaadatot fogyaszt, és nem kap szentelt szálakat vagy üres Regionokat.
- Kapcsolatütemezés és kiszárítás: magonkénti rögzítést és zárszabad hálózati eseményfolyamatokat valósít meg [hio](https://crates.io/crates/hio) használatával. A tehetetlen állapotú kapcsolatok kiszáríthatók és parkolhatók a memória alsó korlátjának karbantartása érdekében.
- Négy szintű időtúllépési felügyelet: a szervezeti, adatbázis-, felhasználói és munkameneti szintek közül a legkisebb nem nulla értéket használja időtúllépési korlátként, egyenletes korlátot biztosítva a lassú lekérdezésekre és a hosszú futású tranzakciókra.
- Használatmérés és költségelosztás: valós idejű statisztikákat biztosít az olvasásokra és írásokra, a számítóerő- és tárolókapacitás-felhasználásra szervezet, adatbázis és felhasználó szinten, megkönnyítve a több szervezeti számlázási rendszer kidolgozását.

## Nagykapacitású konténerek és kínai szószétvágás

- Százmilliók nagyságrendjű konténerek tárolása: a Valkey (Redis) Hash, Set, ZSet, List, Stream és Bitmap konténerjei verziózott kulcsokba bontva a TiKV-ben tárolódnak. A nagy konténerek verzióváltással kombinálva aszinkron háttértakarítással törlődnek, a blokkolódó sorok felébresztését pedig a változási áramok és a magok közti értesítések hajtják.
- Kínai szószétvágás és teljes szöveges keresés: az SQL teljes szöveges keresés és a Valkey Search egyaránt a [mcut](https://crates.io/crates/mcut)-at használja kínai szószétvágásra, és a [lexf](https://crates.io/crates/lexf)-et szókifejezés-normalizálásra fordított indexek építéséhez.

## Útterrajz: MariaDB és Oracle

Ezen fázis felhasználói szempontból látható szállítási tartománya a PostgreSQL, a Valkey és a közös alrendszer. A MariaDB és Oracle protokoll-, dialektus-, rendszernézet-, replikációs és kompatibilitási tesztcsomagok a kódtárában és a regressziós kapunál maradnak, de nem tartoznak az alapértelmezett terjesztéshez:

- Az `app/srv` és `app/embed` alapértelmezett Cargo-jelzői csak a `pg`, `valkey`, `builtin_all` és `pg_abi` jelzőket tartalmazzák; a MariaDB vagy Oracle fordításához explicit `mariadb` vagy `oracle` jelző szükséges.
- A konténeres és a helyi fejlesztői konfigurációk alapértelmezése szerint a `mariadb.enabled` és az `oracle.enabled` értéke `false`; a dedikált integrációs konfigurációk viszont újra engedélyezhetik őket.
- Feladatlapjaik az `issue/next/` almappában találhatók, kompatibilitási tesztcsomag, adminisztráció, replikáció, ökoszisztéma-alkalmazások és teljesítmény szerint csoportosítva. A jelenlegi fő ág nem indít párhuzamos sávokat számukra.
- A `./test.sh` és a `./sh/clippy.sh` továbbra is a `--all-features` kapcsolóval fut, így a mindkét motorra vonatkozó meglévő tesztek regressziós kaput jelentenek, nem pedig aktuális elfogadási célt.

Újra engedélyezésükhöz szükséges a PostgreSQL, a Valkey és a közös alrendszer P0/P1 lemaradásának lebonyolítása, legalább egy reprodukálható valós alkalmazási elfogadási útvonal biztosítása, valamint annak megerősítése, hogy ismét nem veszik át a közös végrehajtói vagy protokoll útvonalakat.

## Modulszerkezet

| Mappa | Feladatkör |
| --- | --- |
| `core/` | Protokoltól független típusok, számtani kódolás, tuple-szerializálás és vektorizált kifejezések kiértékelése |
| `codec/` | Bináris kódolás és kódgeneráló eszközök |
| `kv/` | TiKV gRPC transzportréteg, áramvezérlés, Keyspace-kezelők és tranzakciókoordináció |
| `engine/` | Katalógus-metaadatok, AutoID, indexek, tranzakciós tárolás, online DDL, partícionálás és szövegkeresés |
| `pg/` | PostgreSQL vezetékes protokoll, hálózati belépési pont, SPI, logikai replikáció és szerver |
| `sql/` | SQL-feldolgozás, optimalizáló, futtatási terv generálása, rendszernézetek, eljárásszerű nyelvek és trigger-ek |
| `plugin/` | Beépített bővítménymodulok és PG C ABI kompatibilitási adapterek |
| `app/` | Beágyazott futtatókörnyezet, szerverdaemon és parancssori eszközök |
| `tests/` | Alapkompatibilitás-elemzések és végponttól végpontig tartó ellenőrző tesztesetek |

## Gyors indulás konténerekkel

Klónozza a különálló [AnyDB konténer-ügyesítő kódtárat](https://github.com/anydb-run/docker), amellyel egy kattintással indíthat demó klasztert vagy beépített konzolos helyi fejlesztői környezetet:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimális magcluster (az adattartó ./data/pd és ./data/tikv útvonalakhoz van csatolva)
./up.js

# Vagy indítsa el az egykattintásos helyi fejlesztői környezetet jelszó nélküli pgAdmin 4-gyel és phpMyAdmin konzollal
./dev.js
```

Kontinentális Kínában lévő hálózatok esetén az AtomGit-cím: `https://atomgit.com/anydb/docker.git` használható ehelyett; a konfigurációs lehetőségek és paraméterek további adataiért lásd a [docker](https://atomgit.com/anydb/docker) oldalt.

## Építés és futtatás

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

A konfigurációs fájlok a [NestedText](https://nestedtext.org/) formátumot használják, a [serde_nt](https://crates.io/crates/serde_nt) elemzi őket:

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

- `keyspace`: az API v2 Keyspace-neve.
- `auto_create_keyspace`: meghatározza, hogy a PD automatikusan létrehozza-e a Keyspace-et, ha az hiányzik.
- `worker_core_cnt`: a munkamagok száma. Egy további infrastruktúramag automatikusan lefoglalásra kerül a CDC és a GC számára.
- `plain_listen`: a nem titkosított szolgáltatások figyelési címe.
- `admin_listen`: a kezelőfelület és a figyelési mérőszámok figyelési címe.
- `default_org_timeout`: az újonnan létrehozott szervezetek alapértelmezett időtúllépési sablonja millimásodpercben (`0` korlátlan időt jelent).
- `tls_mode`: a hálózati kommunikáció biztonsági módja; támogatja a `disabled`, `allow` és `require` értékeket.
- `tikv.pd_endpoint_li`: a PD-csomópontok címeinek vesszővel elválasztott listája.

A teljesítményterhelési teszethez és az összehasonlító eredményekért tekintse meg a [bench](https://atomgit.com/anydb/bench) oldalt.

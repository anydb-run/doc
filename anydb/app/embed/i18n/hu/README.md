# anydb

`anydb` az anydb beágyazott motorját megvalósító crate: egy folyamatban belül összeállít „egy Infra/CDC/GC magot + N SQL-munkamagot", közvetlenül hívja meg a katalógust, a végrehajtót és a TiKV-klienset, kihagyva a PostgreSQL Wire kódolását és dekódolását.

Kétféle problémát old meg:

- az alkalmazásnak vagy a tesztelésnek ugyanabban a folyamatban kell futtatnia egy valódi, többtárolós SQL-motort, hálózati és protokollköltségek nélkül;
- az `anydbd` démonfolyamathoz szükség van egy újrahasznosítható futtatóalapra: a magok kiválasztását, lekötését, a magok közötti meghibásodás-biztosítás terjesztését, a díjszámítás összesítését és a tisztaságos leállítást egyaránt itt kezelik.

## Gyors kezdés

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // további 1 Infra-mag, összesen 3 mag
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance`-nek az aktuális szálon egyetlen példányhelye van. Ismételt létrehozás esetén `Error::DuplicateInstance` kerül visszaadásra; az első példány destrukciója után újra létrehozható.

## Alaptípusok

- `AnyDbInstance`: Infra-maggal és `worker_core_cnt` munkamaggal rendelkezik; felelős a magok kiválasztásáért, a CDC-meghibásodás rendezett terjesztéséért, valamint a díjszámításért és a vezérlési sorokért.
- `SessionHandle`: `!Send` típusú, beágyazott SQL-kézfogó, amely az aktuális reaktorhoz van kötve. Az utasítások az `anydb_parser -> anydb_plan -> anydb_exec` úton mennek végrehajtásra; a virtuális táblákat az `anydb_sysview` állítja elő, az `EXPLAIN`-t pedig az `anydb_gen` rendereli. Támogat többtáblás JOIN-t, `WHERE`-t, aggregációt, ablakfüggvényeket, `ORDER BY`-t, `MERGE`-t, `COPY ... TO`-t, `UPDATE`-t, `DELETE`-t, `ON CONFLICT`-et, explicit tranzakciókat és kiterjesztett protokollparamétereket.
- `PgTenantAuth`: a `TenantPlane` alapján végzi a bejelentkezés elemzését és a csatlakozás engedélyezését; a TLS SNI, a `tenant` paraméter, a `user@tenant` és az alapértelmezett bérlő sorrendjében irányítja át a kapcsolatot, majd a `SYS_CONN_LEASE` segítségével a bérlő/adatbázis/szerepkör három szintjén érvényesíti a csatlakozások maximális számát.
- `EmbedSqlSession`: megvalósítja a `SqlSessionSpi` interfészt, így a `pg/server` közvetlenül vezérelheti a PG Wire-csatlakozáson keresztül.
- `EmbedReplBackend`: megvalósítja a `pg/repl` `ReplBackend` interfészét; a slotokat és a pillanatképek vízállását optimista Percolator-tranzakciók segítségével, atomi compare-and-put művelettel kezeli, a változási adatfolyam pedig ugyanabból a keyspace-ből származó CDC-ből érkezik.
- `UsageFlushMsg`: `Copy` díjszámítási szelet, amelyet a `hio::chan` segítségével küldenek el a munkamagról az Infra-magra.

## Jellemzőkapcsolók

A `pg` jellemző engedélyezésekor a teljes SQL-végrehajtási lánc, a Tier-2, a teljes szöveges keresés és a particionálás képességei is elérhetővé válnak, továbbá betöltődnek az `sql/*`, az `anydb_fts` és az `anydb_partition` függőségek. A `mariadb`, az `oracle` és a `valkey` jelenleg csak a saját `EngineModuleSpi`-leírásaikat regisztrálják, az SQL-stacket nem vonják be.

Ha csak nem PostgreSQL-motorra van szükség, használható a `--no-default-features --features valkey` (vagy `mariadb`, illetve `oracle`): az integrációs réteg ilyenkor csak a konfigurációt, a modulleírásokat, a futtatóidő-mutatókat és a díjszámítási szeleteket teszi közzé; az `AnyDbInstance`, az `EmbedSqlSession` és más SQL-típusok nem kerülnek be a fordításba.

## Konfiguráció

`AnyDbConfig` felülírja a keyspace-t, a magkiválasztást, a work_mem-et, a TiKV 9 optimalizálását, a gRPC-tömörítést, az AutoID-gyorsítótárat, a TLS-t, a díjszámítás kiírását és a hidegréteg-helyőrzőket. Ha a `pd_endpoint_li` üres, folyamatbeli determinisztikus mock-klasztert használnak; ha nem üres, csatlakozik a PD-hez, elemzi vagy létrehozza a keyspace-t, felderíti a store-okat és valódi TiKV-klienset hoz létre.

`tls_mode_explicit` megőrzi, hogy a módot a kezelő explicit módon adta-e meg: csak az automatikusan kikövetkeztetett mód emelkedik `allow` szintre, ha a tanúsítványok hiánytalanul rendelkezésre állnak; az explicit `disabled` változatlanul marad. Az `auto_create_keyspace` azt szabályozza, hogy hiányzó keyspace esetén létrehozzák-e azt.

Főbb korlátozások:

- `default_tenant_timeout` csupán a `CREATE TENANT` létrehozási időszakára szolgáló sablon; az alapértelmezett `0` azt jelenti, hogy nincs korlát. Futtatási időben nincs globális, merev időkorlát.
- A munkamenet-időtúllépés a bérlő, adatbázis, szerepkör és munkamenet négy szintjén vett nem nulla értékek közül a legkisebbet veszi. Sem a `SET ... = 0`, sem a túlságosan nagy érték nem lépheti át a felsőbb szint nem nulla korlátját.
- `autoid` alapértelmezett értékei: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` alapértelmezés szerint `None`.

## Utasításvégrehajtási szemantika

- Egy `SimpleQuery` több utasítást is tartalmazhat: az `execute_simple` az elemző által meghatározott utasításhatárok mentén, soronként hajtja végre őket, és minden utasítás kimenetét visszaadja; az első sikertelen utasításnál leáll. Egy explicit tranzakción belüli hiba visszavonja az aktuális tranzakciót, és a rendszer `Failed` állapotba lép. A `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` az aktuális tranzakción belül kezeli a mentési pontok mélységét; tranzakción kívüli használatukkor `25P01` kerül visszaadásra. A `BEGIN ISOLATION LEVEL ...` a kért izolációs szinten indít tranzakciót; a szerializálható tranzakciók írási ferdeségét a commitkor predikátum-ellenőrzés utasítja vissza, és `40001` kerül visszaadásra.
- A függőben lévő Portal az első `Execute` során az összes sort materiálizálja és gyorsítótárba menti; a későbbi `Execute` műveletek csak az eltolás szerinti szeleteket dolgozzák fel, és nem futtatják újra a DML-t. Az időtúllépést a lekötés előtt ellenőrzik.
- A módosító CTE-k először végrehajtják a `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` részt, majd a visszaadott sorokat `VALUES`-relációként materiałizálják, mielőtt a fő utasítást végeznék el; a `RETURNING` nélküli módosító CTE-k nem támogatottak. Implicit tranzakció esetén a teljes utasítás ugyanabban a tranzakcióban kerül commitolásra.
- Az SQL-kurzorokat a `DECLARE ... CURSOR FOR` utasítás egy tranzakció keretén belül materializálja; a `FETCH`/`MOVE` a `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` és `BACKWARD` műveleteket támogatja, a `CLOSE` pedig egyetlen vagy az összes kurzort bezárja. Commit vagy rollback esetén a nem megtartott kurzorok bezáródnak, a `WITH HOLD` pedig `0A000` hibakódot ad vissza.
- A `now()`, `current_timestamp` stb. utasításszintű időpontok az azonos utasítás valamennyi sorában és kifejezésében konzisztensek maradnak.
- A `RETURNING`-nélküli DML-műveletek továbbra is a ténylegesen érintett sorok száma alapján generálnak `INSERT 0 N`, `UPDATE N`, `DELETE N` eredményeket.
- Az `ON CONFLICT DO UPDATE` a konfliktusos sorból indulva kizárólag a `SET` oszlopokat írja felül; az `EXCLUDED` és a céltábla oszlopai egyidejűleg is részt vehetnek a kifejezésekben. Amennyiben az `anydb.on_conflict_defer_autoid` be van kapcsolva, először a primerkulcs- és egyediindex-konfliktusokat detektálják, utána osztják ki az AutoID-őt; írási hiba esetén az utolsó kiosztás visszavonásra kerül. Ugyanazon parancson belül ugyanarra a konfliktuscélpontba második alkalommal történő ütközés esetén `21000` hiba érkezik; a `DO UPDATE`, `DO SELECT` és `MERGE` mindegyike tartalmazza a PostgreSQL eredeti hibaüzenetét.

## Tier-2 képességek

A `SessionHandle` a planner előtt kezeli az alábbi kiterjesztett utasítások csoportját:

- A `DO $$ ... $$`, a `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, a `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, a `CALL` és a paraméter nélküli `SELECT func()` utasításokat az `anydb_plpgsql` fordítja le és hajtja végre. A jelenlegi gazdagép kizárólag az irányítási ágakat, a hozzárendeléseket, a `RAISE` utasítást és a kifejezéseket futtatja le; a függvénytestbe beágyazott SQL `0A000` hibát eredményez.
- A `CREATE TRIGGER` / `DROP TRIGGER` bejegyzést tesz az `anydb_trigger` leírói közé; az `INSERT`/`UPDATE`/`DELETE` előtt és után eseményenként egy-egy utasításszintű `BEFORE`/`AFTER` trigger lör. Az egyszerű és a kiterjesztett lekérdezési protokollok ugyanazt a trigger-útvonalat követik, a sorsintű és transition table triggerek pedig továbbra is az execátor soros adatfolyamát igénylik.
- A `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` egy `anydb_partition` katalógust hoz létre; a `partition_for(table, key)` visszaadja a talált fizikai partíciót.
- A `to_tsvector(...) @@ to_tsquery(...)` kifejezést közvetlenül az `anydb_fts` értékeli ki; a paramétereket a legfelső szintű vesszők mentén bontják szét, a karakterláncokon belüli vesszők nem szedik szét. A `LISTEN`/`UNLISTEN`/`NOTIFY` üzeneteket a motor belső munkamenet-figyelő táblája teríti szét, a `take_notification_li()` veszi fel és továbbítja azokat. A `NOTIFY` csak tranzakciós commit esetén kerül továbbításra; rollback vagy utasításhiba esetén a várakozó elemek eldobásra kerülnek. Az `rls_visible(table, cmd, ...)` az `RlsPolicy`/`RlsPlan` alapján állapítja meg a sorok láthatóságát.

## Topológia és leállítás

A `new()` a `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` hívással választ magot; ha a `pin_cpu_li` nem üres, akkor a `Placement::PinList` kerül alkalmazásra. Korlátozott konténerekben a CPU-hoz való csatolás elutasítása esetén a kiválasztott magot megtartják, és egy egyértelmű figyelmeztetést rögzítenek.

A `run_topology()` a `hio::run_each` segítségével elindít valós `N + 1` csatolt szálat: minden szál belsőleg meghívja a `pin_verify` függvényt; az Infra-mag összegyűjti az egyes munka-magok `CoreState` állapotát, a `ChangeWatcher` által kinyert fogadó végpontokat a megfelelő munka-magoknak adja át, véglegesíti a számlálási szeleteket, és a valós klaszteren előrehaladztatja a GC biztonságos pontokat. A munka-magok egyenként felépítik a motort, majd futtatják a hívó fél által biztosított munkaciklust.

Az Infra-mag kizárólagosan kezeli a rendezett catalog CDC-adatfolyamot, a GC-koordinációt és a számlálási véglegesítést; a munka-magok között nem osztanak meg írható üzleti állapotot. A `CdcPipeline` a commitált módosításokat kompakt `InvalidationKey` elemekre vetíti; a `ChangeWatcher` commit-sorrendben továbbítja őket minden munka-mag catalog-, tenant-, AutoID- és partícióérvénytelenítő kezelőjéhez. Ha egy munka-mag körkörös sorosa megtelik, az elemeket egyetlen teljes érvénytelenítéssé egyesítik, majd a helyreállás után továbbítják őket, némítás nélkül. A beágyazott egyszálú összeállítás és a `run_topology` ugyanazt a `ChangeWatcher` végpontkészletet használja.

Az egypéldányos slot folyamat-szintű atomi jelölő: ugyanabban a folyamatban a második példány létrehozása `Error::DuplicateInstance` hibát ad vissza; az első példány destrukciója után felszabadul. A `shutdown()` leállítja a munkafeldolgozást és felszabadítja a jelzőt; nem marad hátra nyitott kezelő.

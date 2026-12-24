# anydb

Az `anydb` az anydb beágyazott motor crate-je: folyamatokon belül összeállít „egy Infra/CDC/GC magot + N SQL-munkamagot", közvetlenül hívja meg a könyvtárat, a végrehajtót és a TiKV-klienset, megkerülve a PostgreSQL Wire kódolását és dekódolását.

Két problémakört kezel:

- Az alkalmazásnak vagy a tesztelésnek ugyanabban a folyamatban kell futtatnia egy valódi, többtenant SQL-motort, anélkül, hogy hálózati vagy protokollköltséget kellene viselnie;
- Az `anydbd` démonfolyamathoz újrahasználható futtatóalapra van szükség: a magok kiválasztása, lekötése, a magok közötti érvénytelenség-szétosztás, a díjszámítási aggregálás és a rendezett leállítás mind itt kerülnek központosságra.

## Gyors bevezető

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // 1 Infra-mag hozzáadása, összesen 3 mag
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

Az `AnyDbInstance` minden szál számára csak egyetlen példányrést biztosít. Ismételt létrehozás esetén `Error::DuplicateInstance` kerül visszaadásra; az első példány felszabadítása után hozható létre újra.

## Magtípusok

- `AnyDbInstance`: Infra-maggal és `worker_core_cnt` munkamaggal rendelkezik; felelős a magok kiválasztásáért, a rendezett CDC-érvénytelenség-szétosztásért, a díjszámításért és a vezérlési sorokért.
- `SessionHandle`: a jelenlegi Reactorhoz kötött, `!Send` tulajdonságú beágyazott SQL-kezelő. Az utasítások az `anydb_parser -> anydb_plan -> anydb_exec` útvonalon mennek keresztül; a virtuális táblákat az `anydb_sysview` állítja elő, az `EXPLAIN`-t pedig az `anydb_gen` rendereli. Támogatja a többtáblás JOIN-eket, a `WHERE`-t, az aggregációt, az ablakfüggvényeket, az `ORDER BY`-t, a `MERGE`-t, a `COPY ... TO`-t, az `UPDATE`-t, a `DELETE`-t, az `ON CONFLICT`-t, a kifejezett tranzakciókat és a kiterjesztett protokollparamétereket.
- `PgOrgAuth`: az `OrgPlane`-en alapuló bejelentkezési elemzés és csatlakozási engedélyezés; a TLS SNI, az `org` paraméter, a `user@org` és az alapértelmezett tenant sorrendjében irányítja az útvonalat, majd a `SYS_CONN_LEASE` segítségével tenant-/adatbázis-/szerepkör-szinten erősen érvényesíti a csatlakozási korlátokat.
- `EmbedSqlSession`: a `SqlSessionSpi` megvalósítása, amely lehetővé teszi, hogy a `pg/server` közvetlenül a PG Wire-on keresztül csatlakozhasson a meghajtóhoz.
- `EmbedReplBackend`: a `pg/repl` területén szereplő `ReplBackend` megvalósítása; a rések és a pillanatképek vízszintje optimista Percolator-tranzakciókkal valósítja meg az atomi összehasonlításos beillesztést (CAS), a változási folyamat pedig ugyanabból a kulcstérből származó CDC-ből ered.
- `UsageFlushMsg`: a munkamagok által `hio::chan` segítségével az Infra-maghoz küldött `Copy` díjszámítási szeletek.

## Funkciókapcsolók

A `pg` funkció engedélyezheti a teljes SQL-végrehajtási láncot, a Tier-2-t, a teljes szöveges keresést és a partíciós funkciókat, továbbá olyan függőségeket vezet be, mint a `sql/*`, az `anydb_fts` és az `anydb_partition`; míg a `mariadb`, az `oracle` és a `valkey` jelenleg csak a saját `EngineModuleSpi`-leírásait regisztrálja, és nem vezet be SQL-stacket.

Ha csak nem PostgreSQL-motorra van szükség, használja a `--no-default-features --features valkey` (vagy `mariadb`, illetve `oracle`) beállítást: ebben az esetben a beágyazott réteg csak konfigurációt, modulleírásokat, futtatómutatókat és díjszámítási szeleteket tár fel, míg az `AnyDbInstance` és az `EmbedSqlSession` típusai nem kerülnek befordításra.

## Konfiguráció

A `AnyDbConfig` a kulcsteret, a magkiválasztást, a munkamemóriát, a TiKV 9 optimalizálását, a gRPC-tömörítést, az AutoID-gyorsítótárat, a TLS-t, a díjszámítási kiírást és a hidegtároló-helyettesítőket fogja magában. Ha a `pd_endpoint_li` üres, folyamatbeli determinisztikus szimulációs kluszter kerül használatba; ha nem üres, akkor csatlakozik a PD-hez, elemez vagy létrehoz kulcsteret, felderíti a tárolócsomópontokat, és valódi TiKV-klienset állít fel.

A `tls_mode_explicit` azt rögzíti, hogy ezt a módot kifejezetten meghatározta-e az üzemeltető: ha elérhetők a tanúsítványok, csak a kinyert mód kerül `allow` értékre emelve, míg a kifejezetten megadott `disabled` változatlan marad. Az `auto_create_keyspace` azt szabályozza, hogy hiányzó kulcster esetén automatikusan létrehozható-e az.

A kulcsokra vonatkozó korlátozások:

- A `default_org_timeout` csak a `CREATE ORG` létrehozásakor szolgál sablonként; az alapértelmezett `0` érték korlátozás nélküli működést jelent. A futtatóidőben nincs globális, merev időkorlát.
- A munkamenet-időtartamát a szervezeti-, adatbázis-, szerepkör- és munkamenetszinteken megadott nem nulla értékek közül a legkisebb határozza meg; a `SET ... = 0` vagy a túl nagy értékek nem írhatják felül a nem nulla, felsőbb szinten ható korlátokat.
- `autoid` alapértelmezett értékei: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- A `cold_store` alapértelmezése `None`.

## Nyilatkozat-végrehajtási szemantika

- A `SimpleQuery` több utasítást is tartalmazhat: az `execute_simple` az elemző által megadott határok szerint egyesével hajtja végre ezeket az utasításokat, mindegyik eredményét visszaadva, és az első hiba esetén leáll. Kifejezett tranzakción belüli hiba esetén a jelenlegi tranzakció visszaállításra kerül, és a rendszer `Failed` állapotba lép. A `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` a jelenlegi tranzakción belül kezeli a mentési pontok mélységét; tranzakción kívüli használatuk esetén a `25P01` hiba kerül visszaadásra. A `BEGIN ISOLATION LEVEL ...` a kért izolációs szinten indít tranzakciót; a sorozatosítható tranzakciókban előforduló írási eltéréseket a véglegesítés során predikátum-ellenőrzéssel elutasítják, és a `40001` hiba kerül visszaadásra.
- A feldolgozásra váró Portal az első `Execute` során anyagosítja és gyorsítótárazza az összes sort; a későbbi `Execute` hívások csak az eltolás alapján vágják ki az eredményt, és nem futtatják újra a DML-t. Az időtúllépést a lekötés előtt ellenőrzik.
- A módosító CTE-k először végrehajtják a `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` részt, majd a visszaadott sorokat `VALUES`-kapcsolatként anyagosítják, végül pedig végrehajtják a fő utasítást; a `RETURNING` nélküli módosító CTE-k nem támogatottak. Rejtett tranzakció esetén a teljes utasítást ugyanabban a tranzakcióban véglegesítik.
- Az SQL-kurzorok a `DECLARE ... CURSOR FOR` utasítással materializálódnak egy tranzakció belsejében。 A `FETCH`/`MOVE` a `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` és `BACKWARD` irányokat támogatja。 A `CLOSE` egyetlen kurzort vagy az összes kurzort bezár。 A nem birtokolt kurzorok commit vagy rollback esetén bezáródnak。 A `WITH HOLD` a `0A000` kódot adja vissza。
- Az utasítás időbélyegei, például a `now()` és a `current_timestamp`, az adott utasítás összes sora és kifejezése között konzisztensek maradnak。
- A `RETURNING` nélkül végrehajtott DML műveletek is a ténylegesen érintett sorok száma alapján `INSERT 0 N`, `UPDATE N` és `DELETE N` eredményt adnak。
- Az `ON CONFLICT DO UPDATE` kizárólag az ütköző sor értékeivel írja felül a `SET` záradékban szereplő oszlopokat。 Az `EXCLUDED` és a cél-tábla oszlopai egyaránt beleszámíthatók a kifejezések kiszámításába。 Ha az `anydb.on_conflict_defer_autoid` engedélyezve van, először a primerkulcs- és egyediindex-ütközéseket vizsgálja, majd csak azután osztja ki az AutoID-t。 Írási hiba esetén a legutóbbi AutoID-kiadás visszavonására kerül sor。 Ugyanazon paranccsal ugyanarra az ütközési célpontra érkező második eltalálás a `21000` kódot adja vissza。 Az `DO UPDATE`, `DO SELECT` és `MERGE` utasítások mindegyike a PostgreSQL natív hibaüzenetét hordozza。

## Másodlagos képességek

A `SessionHandle` a tervező előtt egy csomag kiterjesztett utasítást kezel：

- A `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, valamint a paraméter nélküli `SELECT func()` utasításokat az `anydb_plpgsql` fordítja le és hajtja végre。 A jelenlegi host kizárólag az irányítási áramlást, a hozzárendeléseket, a `RAISE` utasítást és a kifejezéseket hajtja végre。 A függvénytestben elhelyezett SQL-utasitas a `0A000` kódot adja vissza。
- A `CREATE TRIGGER`/`DROP TRIGGER` leírókat regisztrál az `anydb_trigger` számára。 Az `INSERT`/`UPDATE`/`DELETE` előtt és után az utasításszintű `BEFORE`/`AFTER` triggerek minden esemény esetén egyszer aktiválódnak。 Az egyszerű lekérdezési protokoll és a kiterjesztett lekérdezési protokoll ugyanazt a trigger-útvonalat használja。 A sorszintű és az átmeneti táblás triggerek továbbra is a végrehajtó sorpipeline-támogatását igényelik。
- A `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` utasítás egy `anydb_partition` könyvtárat hoz létre。 A `partition_for(table, key)` visszaadja a megadott kulccsal illeszkedő fizikai partíciót。
- A `to_tsvector(...) @@ to_tsquery(...)` kifejezést közvetlenül az `anydb_fts` értékeli ki。 A paramétereket a legfelső szintű vesszők választják el; a karakterláncokon belüli vesszők nem szolgálnak elválasztónak。 A `LISTEN`/`UNLISTEN`/`NOTIFY` üzeneteket a motor munkamenet-figyelő tábláján keresztül osztja szét。 A `take_notification_li()` lekéri és kézbesíti az értesítéseket。 A `NOTIFY` kizárólag a tranzakció commitálásakor kézbesít。 Rollback vagy utasításhiba esetén a feldolgozásra váró elemeket elvetik。 A `rls_visible(table, cmd, ...)` az `RlsPolicy`/`RlsPlan` segítségével határozza meg a sorok láthatóságát。

## Topológia és lezárás

A `new()` a `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` segítségével választ magot。 Ha a `pin_cpu_li` nem üres, akkor a `Placement::PinList` kerül használatba。 Ha korlátozott konténerben a CPU-hozzárendelést visszautasítják, a kiválasztott mag megmarad, és egy egyértelmű figyelmeztető naplóbejegyzés készül。

A `run_topology()` a `hio::run_each` segítségével elindítja a tényleges `N + 1` megkötött szálat。 Minden szál belsejében a `pin_verify` hívásra kerül。 Az Infra-mag az összes munkamagról gyűjti a `CoreState` adatokat, a `ChangeWatcher` által szétválasztott fogadó végpontokat a megfelelő munkamagoknak adja át, befejezi a számlázási szeletek kialakítását, és egy valódi klaszteren előrehalad a GC-biztonsági pontokkal。 Minden munkamag felépíti saját motorját, és futtatja a hívó által biztosított munkaciklust。

Az Infra-mag kizárólagosan kezeli a rendezett katalógus CDC-csatornáját, a GC-koordinációt és a számlázási elszámolást。 A munkamagok között nincs megosztott, írható üzleti állapot。 A `CdcPipeline` a commitált módosításokat tömör `InvalidationKey` bejegyzésekbe vetíti。 A `ChangeWatcher` a commit sorrendjében osztja szét a bejegyzéseket az egyes munkamagok katalógus-, szervezeti, AutoID- és partíció-érvénytelenítő kezelői számára。 Ha egy munkamag gyűrűs sorja megtelik, a frissítések egyetlen teljes érvénytelenítési értesítéssé egyesülnek, és helyreállítás után kézbesítésre kerülnek, anélkül, hogy csendes adatvesztés lépne fel。 A beágyazott egyszálú assembly és a `run_topology` ugyanazt a `ChangeWatcher` végpontot használja。

Az egypéldányos foglalat folyamat-szintű atomi jelző。 Ha ugyanabban a folyamatban második példányt hoznak létre, akkor `Error::DuplicateInstance` hiba adódik vissza。 Az első példány felszabadításakor a jelző felszabadul。 A `shutdown()` leállítja a feladatok fogadását, felszabadítja a jelzőt, és nem hagy hátra maradványkezelőt。

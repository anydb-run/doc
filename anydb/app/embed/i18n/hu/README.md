# anydb

Az `anydb` az anydb beágyazott motoros crate-je: egy „1 Infra/CDC/GC mag + N SQL-munkamag" architektúrát épít fel egy folyamatban, közvetlenül hívva a katalógust, a végrehajtót és a TiKV-klienset, megkerülve a PostgreSQL Wire-kódolást és -dekódolást.

Két problémakört kezel:

- Az alkalmazásoknak vagy teszteknek valódi többorgás SQL-motor futtatása szükséges ugyanabban a folyamatban, hálózati vagy protokollterhelés nélkül;
- Az `anydbd` démonnak újrahasználható futtatóalapot igényel: a magkiválasztás, a kötés, a magok közötti érvénytelenítési terjesztés, a számlázási összesítés és a szakszerű leállítás mind itt kerül központosításra.

## Gyors kezdés

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // 1 Infra-magot ad hozzá, összesen 3 mag
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` szálanként egyetlen példányszlotot biztosít. Ismételt létrehozás esetén `Error::DuplicateInstance` hiba adódik vissza; az első példány eldobása után az újraforgatható.

## Magtípusok

- `AnyDbInstance`: birtokolja az Infra-magot és a `worker_core_cnt` munkamagot; felelős a magkiválasztásért, a soros CDC-érvénytelenítési terjesztésért, a számlázásért és az irányítási sorokért.
- `SessionHandle`: `!Send` beágyazott SQL-kezelő, amely az aktuális reaktorhoz kötődik. Az utasítások az `anydb_parser -> anydb_plan -> anydb_exec` úton futnak le; a virtuális táblákat az `anydb_sysview` állítja elő, az `EXPLAIN`-t pedig az `anydb_gen` rendereli. Támogatja a többtáblás JOIN-eket, a `WHERE`-t, az aggregációt, az ablakfüggvényeket, az `ORDER BY`-t, a `MERGE`-t, a `COPY ... TO`-t, az `UPDATE`-t, a `DELETE`-t, az `ON CONFLICT`-et, az explicit tranzakciókat és a kiterjesztett protokollparamétereket.
- `PgOrgAuth`: bejelentkezési feloldás és csatlakozási engedélyezés az `OrgPlane` alapján, az útválasztás TLS SNI, `org` paraméter, `user@org`, illetve alapértelmezett org sorrendben, a csatlakozáskorlátok szakszerű érvényesítésével org/adatbázis/szerep szinten az `SYS_CONN_LEASE` révén.
- `EmbedSqlSession`: megvalósítja a `SqlSessionSpi`-t, lehetővé téve, hogy a `pg/server` közvetlenül vezérelje PG Wire kapcsolatokon keresztül.
- `EmbedReplBackend`: megvalósítja a `pg/repl` modulból származó `ReplBackend`-et; a slotok és a pillanatképvízjelzők optimista Percolator-tranzakciókat használnak atomi összehasonlítás–beillesztéshez, a változási áram pedig ugyanannak a kulcsterületnek a CDC-jéből ered.
- `UsageFlushMsg`: `Copy` számlázási szelet, amelyet a munkamagok az `hio::chan` közreműködésével küldenek az Infra-magnak.

## Funkciókapuk

A `pg` funkció a teljes SQL-végrehajtási láncot, a Tier-2-t, a teljes szövegű keresést és a particionálási képességeket teszi lehetővé, és bevonja a `sql/*`, `anydb_fts` és `anydb_partition` függőségeket; a `mariadb`, `oracle` és `valkey` jelenleg csak a saját `EngineModuleSpi` leíróikat regisztrálja anélkül, hogy bevonná a SQL-stackt.

Amennyiben csak egy nem-PostgreSQL motorra van szükség, a `--no-default-features --features valkey` (vagy `mariadb`, `oracle`) használatát javasoljuk: így a beágyazott réteg csak a konfigurációt, a modul-leírókat, a futási idejű metrikákat és a számlázási vágatokat teszi elérhetővé, miközben SQL típusok, például a `AnyDbInstance` és `EmbedSqlSession` kizárásra kerülnek a fordítási folyamatból.

## Konfiguráció

Az `AnyDbConfig` a keyspace-t, a magválasztást, a work_mem-et, a TiKV 9 finomhangolását, a gRPC tömörítést, az AutoID gyorsítótárat, az TLS-t, a számlázási flush-ot és a hideg tier helytartókat fogja magában. Amikor a `pd_endpoint_li` üres, egy folyamatbelső determinisztikus mock clustert használ; amikor nem üres, kapcsolódik a PD-höz, feloldja vagy létrehozza a keyspace-t, felfedezi a store-eket, és létrehozza a valódi TiKV kliens-öt.

A `tls_mode_explicit` rögzíti, hogy a módot kifejezetten az operátor adta-e meg: csak az általánosított mód lép fel `allow`-ra akkor, ha tanúsítványok állnak rendelkezésre, míg a kifejezett `disabled` változatlanul marad. Az `auto_create_keyspace` szabályozza, hogy a keyspace hiánya esetén létre kell-e hozni azt.

Fő korlátok:

- A `default_org_timeout` csak a `CREATE ORG` létrehozási idejű sablonja; a `0` alapérték korlát hiányát jelenti. Futási időben nincs globális időtúllépési hard limít.
- A session időtúllépés úgy határozódik meg, hogy az org-, adatbázis-, szerep- és session-szinteken átnézi a nem nulla minimumot; a `SET ... = 0` vagy egy túl nagy érték nem tudja felülbírni a nem nulla felső szintű korlátot.
- `autoid` alapértékek: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- A `cold_store` alapértéke a `None`.

## Nyilatkozat-végrehajtási szemantika

- Egy `SimpleQuery` több utasítást is tartalmazhat: az `execute_simple` ezeket egymás után hajtja végre a parser által megadott határokon, visszaadja az egyes utasítások kimenetét, és az első hiba esetén leáll. Egy explicit tranzakción belüli hiba visszavonja az aktuális tranzakciót, és a rendszer `Failed` állapotba kerül. A `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` műveletek fenntartják a mentési pont mélységét az aktuális tranzakción belül; tranzakcióon kívüli használatuk esetén `25P01` kerül visszaadásra. A `BEGIN ISOLATION LEVEL ...` a kért izolációs szinten indít tranzakciót; a sorrendes tranzakciókban a write-skew-t a commit idején a predikátum-érvényesítés elutasítja, és `40001` kódot ad vissza.
- Egy függőben lévő Portal az első `Execute` során materializálja és gyorsítótárba helyezi az összes sort; a későbbi `Execute` hívások már csak offset szerint szeletelnek, és nem hajtják újra a DML-t. Az időtúllépéseket a kötés előtt ellenőrzi.
- Az adatmódosító CTE-k először végrehajtják a `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` részt, a visszaadott sorokat egy `VALUES` relációként materializálják, majd végrehajtják a fő utasítást; `RETURNING` nélküli módosító CTE-k nem támogatottak. Implicit tranzakciók esetén a teljes utasítás ugyanazon tranzakcióban kerül commitolásra.
- Az SQL-kurzorok egy tranzakción belül a `DECLARE ... CURSOR FOR` segítségével materializálódnak. A `FETCH`/`MOVE` műveletek a `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` és `BACKWARD` irányokat támogatják. A `CLOSE` egyetlen vagy az összes kurzort bezárja. A nem megtartott kurzorok commit vagy rollback esetén bezáródnak. A `WITH HOLD` a `0A000` kódot adja vissza.
- A `now()` és `current_timestamp` típusú utasítási időbélyegek ugyanazon utasítás minden sorában és kifejezésében konzisztensek maradnak.
- A `RETURNING` nélkül írt DML továbbra is `INSERT 0 N`, `UPDATE N` és `DELETE N` eredményeket generál az érintett sorok tényleges száma alapján.
- A `ON CONFLICT DO UPDATE` csak a konfliktusban érintett sor `SET` oszlopait írja felül. Az `EXCLUDED` és a céltábla oszlopai egyaránt részt vehetnek kifejezésekben. Amikor az `anydb.on_conflict_defer_autoid` be van kapcsolva, az elsődleges kulcsra és egyedi indexre vonatkozó konfliktusokat az AutoID-hozzárendelés előtt észleli. Egy írási hiba visszavonja az utolsó AutoID-hozzárendelést. Ugyanazon konfliktuscél második eltalálása ugyanazon paranccsal a `21000` kódot adja vissza. A `DO UPDATE`, `DO SELECT` és `MERGE` műveletek mindegyike saját, PostgreSQL-natív hibaüzenetet tartalmaz.

## 2. szintű képességek

A `SessionHandle` a tervező előtt feldolgozza a bővítmény-utasítások egy halmazát:

- Az `DO $$ ... $$`, a `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, a `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, a `CALL`, valamint a paraméter nélküli `SELECT func()` utasításokat az `anydb_plpgsql` fordítja le és hajtja végre. A jelenlegi gazdagép kizárólag az irányítási áramlást, a hozzárendeléseket, a `RAISE` utasítást és a kifejezéseket hajtja végre. A függvénytestbe ágyazott SQL `0A000` hibakódot ad vissza.
- A `CREATE TRIGGER`/`DROP TRIGGER` leírókat regisztrál az `anydb_trigger` számára. Az `INSERT`/`UPDATE`/`DELETE` műveletek előtt és után az utasításszintű `BEFORE`/`AFTER` trigger-ek eseményenként egyszer futnak le. Az egyszerű és a bővített lekérdezési protokollok ugyanazt a trigger-utat használják. A sorszintű és az átmeneti táblás trigger-ek továbbra is szükségük van a végrehajtó sorfolyamára.
- A `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` utasítás létrehoz egy `anydb_partition` könyvtárat. A `partition_for(table, key)` visszaadja a megfelelő fizikai partíciót.
- A `to_tsvector(...) @@ to_tsquery(...)` kifejezést közvetlenül az `anydb_fts` értékeli ki. A paramétereket a felső szintű vesszők mentén választja szét. A karakterláncokon belüli vesszőket nem választja szét. A `LISTEN`/`UNLISTEN`/`NOTIFY` utasításokat a motor munkamenetfigyelő tábláján keresztül továbbítja. A `take_notification_li()` lekéri és kézbesíti az értesítéseket. A `NOTIFY` csak az tranzakció véglegesítésekor kerül kézbesítésre. A függőben lévő elemeket visszaállítás vagy utasításhiba esetén eldobják. Az `rls_visible(table, cmd, ...)` az `RlsPolicy`/`RlsPlan` segítségével meghatározza a sorok láthatóságát.

## Topológia és leállítás

A `new()` egy magot választ ki a `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` függvény segítségével. Ha a `pin_cpu_li` nem üres, akkor a `Placement::PinList` kerül használatba. Ha a CPU-hozzárendelést egy korlátozott konténerben elutasítják, a kiválasztott magot megtartják, és egyetlen explicit figyelmeztetést naplóznak.

A `run_topology()` a `hio::run_each` függvényt használja a tényleges `N + 1` lekötött szál elindításához. Minden szál belsőleg meghívja a `pin_verify` függvényt. Az Infra-mag összegyűjti az összes munkaerő-magról származó `CoreState` adatokat, átadja a `ChangeWatcher`-ből kinyert fogadási végpontokat a megfelelő munkaerő-magoknak, véglegesíti a számlázási szeleteket, és előrelépteti a gyűjtőcsomagolás biztonságos pontjait a valódi klaszteren. Minden munkaerő-mag létrehozza a saját motorját, és futtatja a hívó által biztosított munkahurokot.

Az Infra mag kizárólagosan kezeli a rendezett katalógus CDC-folyamát, a GC-koordinációt és a számlázás véglegesítését. A munkamagok nem osztanak meg írható üzleti állapotot. A `CdcPipeline` a véglegesített módosításokat tömörített `InvalidationKey`-bejegyzésekké alakítja. A `ChangeWatcher` ezeket a commit sorrendjében továbbítja az egyes munkamagok katalógus-, szervezet-, AutoID- és partíció-érvénytelenítő kezelőinek. Amikor egy munkamag gyűrűs sorja megtelik, a frissítéseket egyetlen teljes érvénytelenítéssé egyesítik, és a helyreállítás után továbbítják, néma elvesztés nélkül. A beágyazott egyszálú összeszerelés és a `run_topology` ugyanazokat a `ChangeWatcher`-végpontokat használja.

A singleton slot folyamat szintű atomi zászló. Ugyanabban a folyamatban lévő második példány `Error::DuplicateInstance` hibát ad vissza. A zászló az első példány eldobása után felszabadul. A `shutdown()` leállítja a feladatok elfogadását, és felszabadítja a zászlót. Nem keletkezik maradék-kezelő.

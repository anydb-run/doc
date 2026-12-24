# anydb_ddl

Az anydb online DDL és anyagi nézet frissítési rétege.

A `DdlJob` a `hash64(org_id)` alapján a `SYS_DDL_JOB` több shardjára oszlik; a különböző szervezetek `CREATE`, `ALTER` és `DROP` műveletei külön-külön a saját kulcsukon keresztül futnak, nincs globális zárolás, és forró sor sincs.

A `TRUNCATE` és a `DROP TABLE` egyetlen katalógus-transactionban cseréli a fizikai táblaszámot vagy a hatályt, eltávolítja a táblaleírást, és a régi sorintervallumokat valamint minden indexintervallumot a GC-sorba írja. Az intervallumok megsemmisítését a Keyspace-enkénti `GcCoordinator` hajtja végre: csak akkor hívja meg az `unsafe_destroy_range`-t, ha a PD API v2 GC biztonságos pontja és a szolgálati biztonságos pont egyarát meghaladta a `drop_ts`-t, így az elsőszintű időigény nem függ a tábla méretétől.

A `CREATE INDEX` négy szakaszban halad előre: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`. A `WriteOnly`-tól a új írások az indexet karbantartják, a `WriteReorg` alatt korlátos transactionokban tölti vissza a meglévő sorokat, csak a `Public` állapot elérhető az optimalizátor számára, és minden szakasz előrehaladását a `SYS_DDL_JOB`-ba írja.

Az `ADD COLUMN DEFAULT <konstans>` csak a `ColumnMeta::default_val`-t frissíti, és növeli a `table_version`-t; az olvasó oldalt a névérték alapján egészíti ki az oszlopot, szkennelés nélkül. A `random()`, sorozatok és egyéb változó névértékek korlátos adagokban történő visszatöltéssel helyettesítendők.

Az `ALTER TABLE` csak a katalógusleírást és az OID-mappinget írja át; a fizikai táblaszám vagy hatály megváltoztatása tilos; a fizikai azonosító megváltoztatásához kötelező a `TRUNCATE` használata.

A megosztott Region Mode A táblái `StaleRead(target_ts)`-et és transactionális differencia-visszatérést használnak, nem fagyasztják le a Regiont; a Region-szintű flashbackot csak kizárólagos fizikai tábla esetén, adminisztrátori engedéllyel és `target_ts >= gc_safe_point` feltétel teljesülésekor hívják.

Az anyagi nézetek atomi táblacserés teljes frissítést és egyedi kulcsra alapozott külső csatolású párhuzamos frissítést támogatnak. A párhuzamos frissítés az egyedi kulcs szerint lapozottan olvassa mindkét oldat snapshotját, korlátos transactionokban küldi a minimális differenciát, egyik snapshotot sem tölti be teljes egészében memóriába. A CDC inkrementális karbantartás csak algebraikusan karbantartható lekérdezéseket fogad el, és a `SYS_IVM_LEASE` egyes-író leasingjével keretezi a többcsompon frissítést.

Minden katalógusírás a saját `commit_ts`-ével ugyanabban a transactionban kerül elközdözésre; a CDC által megfigyelt strukturális változások és a DML-műveletek szigorúan közzététel sorrendben állnak.

## Használat

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // Ugyanazon szervezet DDL-jei sorosan futnak, a többi shardot nem érinti.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interface

### Shard-sorok

- `DdlQueue::new`, `shard_of`: szervezetenként hash-eli a fix shardokba.
- `DdlQueue::submit`, `next`, `pending`, `complete`: feladat beírása, olvasása és törlése a shardon belül.
- `DdlQueue::try_lease`: egy shard bérlése; a különböző shardok egyszerre bérlesek.

### Tábla-újraépítés és felszabadítás

- `DdlExecutor::truncate_table`: Mode B új fizikai táblaszámot rendel, Mode A a hatályt előrébb viszi, a régi intervallumokhoz tartozó GC-feladatot ad vissza.
- `DdlExecutor::drop_table`: a táblaleírás és az OID-mapping eltávolítása, minden intervallum bejegyzése.
- `DdlExecutor::alter_table`: táblaverszió növelése és a leírás, valamint az OID-mapping atomi újraindítása; a fizikai azonosító változása elutasítva van.
- `DdlExecutor::create_index`: online index létrehozása, a végső leírás, a visszatöltött sorszámság, a `job_id` és a shard visszatérítése; hiba esetén a feladatot `Failed` státuszra állítja, az elközdözött szakaszok ezt alapul véve folytatják.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: a `DROP`, `TRUNCATE` elközdözéskor nullázza a megfelelő táblák logikai bájszámlálóját, így a számlázó oldalt nem kell drift-egyeztesre várnia.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: csak akkor törli az intervallumokat, ha a biztonságos pont meghaladta a `drop_ts`-t.
- `GcQueue::acquire_lease`: a katalógus-sorok compare-and-write műveletével szerzi vagy megújságit a leasinget; párhuzamos versenykor csak egy core sikeres, a lejárta leasingeket magasabb `lease_epoch`-val keretezi.
- `prefix_next`, `table_range`: átlökés nélküli intervallum felső határa, `i64::MAX` esetén `b'u`-val ér véget.

### Oszlopok és visszaállítás

- `DdlExecutor::add_column`: konstans névérték közvetlenül a katalógusba íródik; változó névérték esetén `BackfillJob`-t ad vissza.
- `DdlExecutor::run_backfill`: a helyi Region-cache mentén vágja fel a szkennelési feladatot, adagokban írja át újra a meglévő sorokat; a kérés `not_fill_cache` és `internal_ddl` forrást hordoz, írási ütközés esetén a csapadékot csökkentve próbálja újra, a ciklusok között kooperatívan ad időt az ütemezőnek, az egész `TimeoutBudget`-dal korlátozott.
- `DdlExecutor::flashback_shared`: `StaleRead` szkennelés és differencia-visszatérés, a sorok és minden másodlagos index ugyanabban a transactionban állítódik vissza, a Region nem fagy le.
- `DdlExecutor::flashback_isolated`: az adminisztrátori engedély és a biztonságos pont ellenőrzése után meghívja a `RegionFlashbackHook`-ot.
- `load_table`: a katalógus objektum-kulcsa alapján a legfrissebb táblaleírás beolvasása.

### Anyagi nézetek és inkrementális karbantartás

- `MatView`: nézet-azonosító, név, látható fizikai tábla, monoton frissítési generáció, kitöltöttségi állapot és jelölt egyedi indexek listája; a `MatView::new` kitöltött nézetet hoz létre, a `MatView::new_without_data` kitöltetlen nézetet.
- `UniqueIndex`, `UniqueIndexSpec`: a párhuzamos frissítéshez szükséges egyedi index leírása; csak érvényes, nem részleges, nem késleltetett, nem kifejezésalapú egyszerű oszlop-egyes index használható a differencia-illesztéshez.
- `validate_concurrent`: elutasítja a kitöltetlen nézetek vagy az alkalmas egyedi index hiányában indított párhuzamos frissítést, `55000`-t ad vissza.
- `refresh_full`: atomi táblacserén a `phys_table_id`-t cseréli, a régi tábla intervallumait a `DestroyHost` késleltetett felszabadításának adja át, és előrébb viszi a frissítési generációt.
- `refresh_concurrently`: az egyedi kulcs alapján lapozva olvassa be az új és a régi pillanatfelvételeket, majd korlátozott tranzakcióban alkalmazza a minimális eltéréseket; a `begin_refresh` először lefoglalja a nézethez tartozó frissítési kerítést, a második párhelyes frissítés pedig közvetlenül `RefreshEpochChanged` hibát kap. Ha a folyamat félbeszakad, a kerítés felszabadul, a nézet pedig teljes áttöltést igénylőként kerül megjelölésre, így a látható tábla nem marad megjelöletlen, félig frissített állapotban.
- `MatViewHost`: a táblacsere, a megosztott olvasási időbélyeg, a pillanatfelvétel lapozásos beolvasása, az eltérések egyetlen tranzakcióban történő alkalmazása, valamint a frissítési kerítés lefoglalása és hiba esetén történő felszabadítása házigazda szereplője; az eltérések alkalmazásakor ellenőrizni kell az `expected_phys_table_id` és az `expected_refresh_epoch` értékeket.
- `ViewShape`, `action_for`: eldönti, hogy a lekérdezés inkrementálisan karbantartható-e; egyetlen táblára vonatkozó szűrés és projekció, korlátozott fő- és külső kulcsú belső kapcsolás, valamint `COUNT`/`SUM`/`AVG` aggregáció esetén `Delta`-t állít elő, minden más esetben teljes frissítésre tér vissza.
- `ivm_lease_key`: az inkrementális karbantartási bérlet a `SYS_IVM_LEASE` táblában található; a kulcs a szervezet, az adatbázis és a nézet alapján áll össze.
- `acquire`, `renew`, `mark_applied`, `release`: az összehasonlító írással karbantartják a bérletet; az `acquire` elutasítja a nulla-tulajdonosú őrértéket (`22023`-at ad vissza), a lejárt bérletet magasabb epoch-számot használva veszi át, a régi író folyamatot pedig a következő íráskor kerítés alá vonják.

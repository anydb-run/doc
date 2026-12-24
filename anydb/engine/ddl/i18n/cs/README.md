# anydb_ddl

Vrstva online DDL a obnovy materializovaných pohledů v anydb.

`DdlJob` se podle `hash64(org_id)` rozkládá do více shantů `SYS_DDL_JOB`; operace `CREATE`, `ALTER` a `DROP` různých organizací putují vlastními klíči, bez globálního zámku ani horkých řádků.

`TRUNCATE` i `DROP TABLE` pouze ve transakci katalogu zamění fyzické číslo tabulky nebo rozsah, odpojí popis tabulky a zapíší staré intervaly řádků i všechny intervaly indexů do fronty GC. Hruzení intervalů řídí `GcCoordinator` pro každý Keyspace: `unsafe_destroy_range` se vyvolá až tehdy, když bezpečnostní bod GC podle PD API v2 i bezpečnostní bod služby překročí `drop_ts`, takže doba zpracování ve foregrundu nezávisí na velikosti tabulky.

`CREATE INDEX` postupuje ve čtyech fázích `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`: od fáze `WriteOnly` nové zápisy udržují index, ve fázi `WriteReorg` se existující řádky zpětně doplnují v omezených transakcích, pouze fáze `Public` je viditelná pro optimalizátor a pokrok každé fáze se zapisuje do `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <konstanta>` pouze aktualizuje `ColumnMeta::default_val` a zvýší `table_version`; čtecí strana doplní sloupec podle výchozí hodnoty bez skenování. Proměnlivé výchozí hodnoty, jako `random()` nebo sekvence, se zpětně doplní v omezených dávkách.

`ALTER TABLE` pouze přepíše popis katalogu a OID mapování; změna fyzického čísla tabulky nebo rozsahu je zakázána, změna fyzické identity vyžaduje `TRUNCATE`.

Tabulky Mode A se sdíleným Regionem používají `StaleRead(target_ts)` s transakčním zápisem rozdílu, Region se nezmrazuje; flashback na úrovni Regionu se volá pouze pro exkluzivní fyzickou tabulku, a to po autorizaci správce a pokud `target_ts >= gc_safe_point`.

Materializované pohledy podporují plnou obnovu s atomickou výměnou tabulky i souběžnou obnovu založenou na vnějším spojení podle unikátního klíče. Souběžná obnova čte snapshoty obou stran stránkově podle unikátního klíče, v omezených transakcích odesílá minimální rozdíly a nečte žádný snapshot celý do paměti. Inkrementální údržba CDC přijímá pouze algebričně udržovatelné dotazy a využívá single-writer lease `SYS_IVM_LEASE` jako fencing pro víceuzlovou obnovu.

Všechny zápisy do katalogu se s `commit_ts` odesílají ve stejné transakci; strukturální změny a DML pozorované CDC jsou striktně seřazeny podle pořadí commitů.

## Použití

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
  // DDL téže organizace probíhá sekvenčně, ostatní shanty nejsou ovlivněny.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Rozhraní

### Fronty shantů

- `DdlQueue::new`, `shard_of`: rozkládá podle organizace do pevného shantu.
- `DdlQueue::submit`, `next`, `pending`, `complete`: zápis, čtení a odstraňování úloh ve shantu.
- `DdlQueue::try_lease`: získá lease na jeden shant; různé shanty lze obsadit současně.

### Přestavba a úklid tabulek

- `DdlExecutor::truncate_table`: Mode B přiřadí nové fyzické číslo tabulky, Mode A posune rozsah, vrátí GC úlohu odpovídající starému intervalu.
- `DdlExecutor::drop_table`: odpojí popis tabulky a OID mapování a registruje všechny intervaly.
- `DdlExecutor::alter_table`: zvýší verzi tabulky a atomicky přepíše popis i OID mapování; změna fyzické identity bude zamítnuta.
- `DdlExecutor::create_index`: vytvoří index online, vrátí finální popis, počet zpětně doplněných řádků, `job_id` a shant; při selhání označí úlohu jako `Failed` a již odeslané fáze lze na tomto základě pokračovat v běhu.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP` i `TRUNCATE` při commitu vynulují logické počty bajtů příslušné tabulky, účtová strana nemusí čekat na vyrovnání driftu.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: odstraňují intervaly pouze poté, co bezpečnostní bod překročí `drop_ts`.
- `GcQueue::acquire_lease`: získá nebo prodlouží lease pomocí porovnání a zápisu řádku katalogu; při konkurenci uspěje pouze jedno jádro a expirovaná lease se ohraničí vyšším `lease_epoch`.
- `prefix_next`, `table_range`: horní mez intervalu bez přetékání, při `i64::MAX` končí na `b'u'`.

### Sloupce a obnova

- `DdlExecutor::add_column`: konstantní výchozí hodnoty se přímo zapisují do katalogu; proměnlivé výchozí hodnoty vrací `BackfillJob`.
- `DdlExecutor::run_backfill`: rozdelí úlohy skenování podle lokálního cache Region, zpětně přepíše existující řádky po dávkách; požadavky nesou značky původu `not_fill_cache` a `internal_ddl`, při konfliktech zápisu se zmenší dávka a požadavek se zopakuje, mezi iteracemi se kooperativně vrací řízení a celý proces je omezen `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: skenování pomocí `StaleRead` se zápisem rozdílu, řádky i všechny sekundární indexy se obnoví ve stejné transakci, Region se nezmrazuje.
- `DdlExecutor::flashback_isolated`: po ověření autorizace správce i bezpečnostního bodu volá `RegionFlashbackHook`.
- `load_table`: přečte nejnovější popis tabulky podle klíče objektu katalogu.

### Materializované pohledy a inkrementální údržba

- `MatView`: identifikátor pohledu, název, viditelná fyzická tabulka, monotónní generace obnovy, zda je vyplněný a seznam kandidátských unikátních indexů; `MatView::new` vytvoří vyplněný pohled, `MatView::new_without_data` vytvoří nevyplněný pohled.
- `UniqueIndex`, `UniqueIndexSpec`: popis unikátního indexu potřebného pro souběžnou obnovu; pro určení rozdílů lze použít jen platný jednoduchý sloupcový unikátní index, který není parciální, odložený ani založený na výrazu.
- `validate_concurrent`: zamítne souběžnou obnovu nevyplněného pohledu nebo pohledu bez vhodného unikátního indexu a vrátí `55000`.
- `refresh_full`: atomicky vymění `phys_table_id`, předá intervaly staré tabulky `DestroyHost` pro odložené uvolnění a posune generaci obnovy.
- `refresh_concurrently`: Stránkově načítá staré i nové snímky podle jedinečného klíče a v omezené transakci odesílá minimální rozdíly; `begin_refresh` nejprve obsadí bariéru aktualizace pro dané zobrazení, druhá souběžná aktualizace přímo obdrží `RefreshEpochChanged`, při selhání v průběhu se bariéra uvolní a zobrazení se označí pro úplné přeložení, aby viditelná tabulka nezůstala v neoznačeném stavu poloviční aktualizace.
- `MatViewHost`: Hostitelská role pro výměnu tabulek, sdílené časové razítko pro čtení, stránkovou skenaci snímků, aplikování rozdílů v jedné transakci, obsazení bariéry aktualizace a její uvolnění při selhání; při aplikaci rozdílů je nutné ověřit `expected_phys_table_id` a `expected_refresh_epoch`.
- `ViewShape`, `action_for`: Určují, zda lze dotaz udržovat inkrementálně; filtrování a projekce jedné tabulky, omezené vnitřní spojení primárních a cizích klíčů a operace `COUNT`/`SUM`/`AVG` generují `Delta`, v ostatních případech se přechází na úplnou aktualizaci.
- `ivm_lease_key`: Pronájem pro inkrementální údržbu se nachází v `SYS_IVM_LEASE`, klíč se skládá z organizace, databáze a zobrazení.
- `acquire`, `renew`, `mark_applied`, `release`: Udržují pronájem pomocí operace porovnání a zápisu; `acquire` odmítá strážnou hodnotu s nulovým vlastníkem (vrací `22023`), prošlý pronájem převezme vyšší epocha a starší zapisovatel je při příštím zápisu zablokován bariérou.

# anydb_ddl

Vrstva online DDL a aktualizácie materiálových pohľadov v anydb.

`DdlJob` sa podľa `hash64(org_id)` rozdeľuje medzi viaceré fragmenty `SYS_DDL_JOB`; príkazy `CREATE`, `ALTER` a `DROP` rôznych organizácií používajú vlastné kľúče, takže nedochádza k globálnemu zamykaniu ani k horúcim riadkom.

`TRUNCATE` a `DROP TABLE` v rámci jednej adresárovej transakcie iba vymenia fyzické číslo tabuľky alebo rozsah, odstránia popis tabuľky a zapíšu staré intervaly riadkov aj všetky intervaly indexov do frontu GC. Odstránenie intervalov riadi `GcCoordinator` každého keyspace: `unsafe_destroy_range` sa zavolá až po prekročení `drop_ts` bezpečnostným bodom GC v PD API v2 aj bezpečnostným bodom služby, takže čas predného procesu nezávisí od veľkosti tabuľky.

`CREATE INDEX` postupuje cez štyri fázy: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`. Vo fáze `WriteOnly` sa pri nových zápisoch začne udržiavať index, počas `WriteReorg` sa v ohraničených transakciách doplnia existujúce riadky a optimalizátoru sa index stane viditeľný až vo fáze `Public`; postup každej fázy sa zapisuje do `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <konštanta>` iba aktualizuje `ColumnMeta::default_val` a zvýši `table_version`; čítajúca strana dopĺňa stĺpec predvolenou hodnotou bez potreby skenovania. Premenlivé predvolené hodnoty, napr. `random()` či sekvencie, sa namiesto toho dopĺňajú v ohraničených dávkach.

`ALTER TABLE` prepisuje iba popis adresára a mapovanie OID a zakazuje zmenu fyzického čísla tabuľky alebo rozsahu; na zmenu fyzickej identity sa musí použiť `TRUNCATE`.

Tabuľky v režime A zdieľajúce Region používajú `StaleRead(target_ts)` spolu s prepisom rozdielov transakcií bez zmrazenia Region; flashback na úrovni Region sa zavolá iba pri výhradne vlastnenej fyzickej tabuľke, po autorizácii administrátora a za podmienky `target_ts >= gc_safe_point`.

Materiálne pohľady podporujú atomickú výmenu tabuľky pri úplnej aktualizácii aj súbežnú aktualizáciu založenú na vonkajšom spojení cez unikátny kľúč. Súbežná aktualizácia načítava snímky oboch strán po stránkach podľa unikátneho kľúča, v ohraničených transakciách odovzdá iba minimálne rozdiely a celú snímku nenačíta do pamäte. Inkrementálna údržba CDC prijíma iba algebraicky udržiavateľné dotazy a pomocou jednosmerného prenájmu `SYS_IVM_LEASE` ohraničuje súbežnú aktualizáciu viacerých uzlov.

Všetky zápisy do adresára sa odovzdávajú v rovnakej transakcii ako ich `commit_ts`; zmeny štruktúry a DML pozorované CDC sú prísne zoradené podľa poradia odovzdania.

## Použitie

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
  // DDL rovnakej organizácie sa vykonáva sekvenčne; ostatné fragmenty nie sú ovplyvnené.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Rozhrania

### Fronty fragmentov

- `DdlQueue::new`, `shard_of`: rozdeľujú úlohy podľa hashu organizácie do pevne určených fragmentov.
- `DdlQueue::submit`, `next`, `pending`, `complete`: zapisujú, načítavajú a odstraňujú úlohy v rámci fragmentu.
- `DdlQueue::try_lease`: prenajme jeden fragment; rôzne fragmenty možno prenajímať súčasne.

### Prebudovanie a uvoľňovanie tabuľiek

- `DdlExecutor::truncate_table`: v režime B pridelí nové fyzické číslo tabuľky, v režime A posunie rozsah a vráti GC úlohy pre príslušné staré intervaly.
- `DdlExecutor::drop_table`: odstráni popis tabuľky a mapovanie OID a zaregistruje všetky intervaly.
- `DdlExecutor::alter_table`: zvýši verziu tabuľky a atomicky prepíše popis a mapovanie OID; zmenu fyzickej identity sa odmietne.
- `DdlExecutor::create_index`: vytvorí index online a vráti konečný popis, počet doplnených riadkov, `job_id` a fragment; pri zlyhaní označí úlohu ako `Failed`, pričom už odovzdané fázy možno na tomto základe pokračovať.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: pri odovzdaní príkazov `DROP` a `TRUNCATE` vynuluje logický počet bajtov príslušnej tabuľky, takže fakturačná strana nemusí čakať na vyrovnávaciu kontrolu odchýlok.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: intervaly odstraňujú iba po prekročení `drop_ts` bezpečnostným bodom.
- `GcQueue::acquire_lease`: získava alebo obnovuje prenájom porovnávacím zápisom do riadkov adresára; pri súbežnom súboji uspeje iba jedno jadro, prekonané prenájmy sa ohraničujú vyššou hodnotou `lease_epoch`.
- `prefix_next`, `table_range`: horná hranica intervalu bez prekročenia; pri `i64::MAX` končí na `b'u'`.

### Stĺpce a obnova

- `DdlExecutor::add_column`: konštantné predvolené hodnoty zapisuje priamo do adresára; premenlivé predvolené hodnoty vracajú `BackfillJob`.
- `DdlExecutor::run_backfill`: rozdeľuje úlohy skenovania podľa lokálnej vyrovnávacej pamäte Region a dávkovo prepisuje existujúce riadky. Požiadavky nesú príznaky `not_fill_cache` a zdroj `internal_ddl`; pri konflikte zápisov sa dávky zmenšujú a pokus sa opakuje, medzi iteráciami sa kooperatívnym spôsobom uvoľní plánovač a celý proces je obmedzený pomocou `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: skenuje pomocou `StaleRead` a dopĺňa rozdiely; riadky aj všetky sekundárne indexy sa obnovia v rovnakej transakcii bez zmrazenia Region.
- `DdlExecutor::flashback_isolated`: po overení autorizácie administrátora a bezpečnostného bodu zavolá `RegionFlashbackHook`.
- `load_table`: načíta najnovší popis tabuľky podľa kľúča objektu v adresári.

### Materiálne pohľady a inkrementálna údržba

- `MatView`: identifikátor pohľadu, názov, viditeľná fyzická tabuľka, monotónne rastúca algebra aktualizácie, informácia o naplnení a zoznam kandidátnych unikátnych indexov; `MatView::new` vytvorí naplnený pohľad a `MatView::new_without_data` nenaplnený pohľad.
- `UniqueIndex`, `UniqueIndexSpec`: popis unikátneho indexu potrebný na súbežnú aktualizáciu; na porovnávanie rozdielov možno použiť iba platný, úplný, bez oneskorenia a neexpresívny jednoduchý unikátny index založený na stĺpcoch.
- `validate_concurrent`: odmietne súbežnú aktualizáciu nenaplneného pohľadu alebo pohľadu bez vhodného unikátneho indexu a vráti `55000`.
- `refresh_full`: atomicky vymení `phys_table_id`, odovzdá intervaly starej tabuľky mechanizmu `DestroyHost` na oneskorené uvoľnenie a zvýši algebru aktualizácie.
- `refresh_concurrently`: stránkované čítanie starých a nových snímok podľa jedinečného kľúča a odoslanie minimálnych rozdielov v ohraničenej transakcii; `begin_refresh` najprv obsadzuje bariéru obnovenia podľa zobrazenia, druhý súbežný proces obnovenia okamžite obdrží `RefreshEpochChanged`, pri zlyhaní v priebehu sa bariéra uvoľní a zobrazenie sa označí pre úplné prečítanie, čím sa zabráni tomu, aby viditeľná tabuľka zostala v neoznačenom stave čiastočného obnovenia.
- `MatViewHost`: hostiteľská úloha pre výmenu tabuľky, zdieľané časové pečiatky pri čítaní, stránkované skenovanie snímok, aplikovanie rozdielov v jedinej transakcii, obsadenie bariéry obnovenia a jej uvoľnenie pri zlyhaní; pri aplikovaní rozdielov je nevyhnutné overiť `expected_phys_table_id` a `expected_refresh_epoch`.
- `ViewShape`, `action_for`: určujú, či je dopyt možné udržiavať inkrementálne; pri projekcii s filtrom na jednej tabuľke, ohraničenom vnútornom spojení primárnych a cudzích kľúčov a operáciách `COUNT`/`SUM`/`AVG` generujú `Delta`, v ostatných prípadoch prejdú na úplné obnovenie.
- `ivm_lease_key`: nájom na inkrementálne udržiavanie sa nachádza v `SYS_IVM_LEASE`; kľúč tvoria organizácia, databáza a zobrazenie.
- `acquire`, `renew`, `mark_applied`, `release`: nájom sa udržiava prostredníctvom operácií porovnania a zápisu; `acquire` odmieta strážny záznam s nulovým vlastníkom (vráti `22023`), po uplynutí platnosti nájom prevezme vyššia epocha a starý zapisovateľ bude pri nasledujúcom zápise blokovaný bariérou.

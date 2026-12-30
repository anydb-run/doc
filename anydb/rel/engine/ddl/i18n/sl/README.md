# anydb_ddl

Sloja za online DDL in osveževanje materializiranih pogledov v anydb.

`DdlJob` je razporejen po več podstvih `SYS_DDL_JOB` prek `hash64(org_id)`; `CREATE`, `ALTER` in `DROP` različnih organizacij uporabljajo lastne ključe, brez globalnega zaklena in brez toplotnih vrstic.

`TRUNCATE` in `DROP TABLE` zamenjata fizično številko tabele ali obseg, odstranita opis tabele in zapišeta stare razpone vrstic ter vse razpone indeksov v GC vrsto, vse v eni katalogski transakciji. Uničenje razponov poganja `GcCoordinator` za vsak keyspace: klic `unsafe_destroy_range` se izvede šele, ko varna točka GC v PD API v2 in varna točka storitve skupaj prečka `drop_ts`, zato trajanje operacije v pogledni strani ni odvisno od velikosti tabele.

`CREATE INDEX` napreduje prek štirih faz `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`: od faze `WriteOnly` naprej nove zapiske vzdržujejo indeks, med `WriteReorg` se obstoječe vrstice vrnejo z omejenimi transakcijami, le `Public` je viden optimizatorju, napredek vsake faze pa je zabeležen v `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <konstanta>` posodobi samo `ColumnMeta::default_val` in poveča `table_version`; bralna stran vrstico dopolni s privorom brez pregledovanja. Spremenljivi privori, kot so `random()` in zaporedja, se namesto tega vrnejo z omejenimi serijami.

`ALTER TABLE` ponovno zapiše samo katalogski opis in OID preslikavo; sprememba fizične številke tabele ali obsega ni dovoljena. Za spremembo fizične identitete je obvezen `TRUNCATE`.

Tabele Mode A s skupnim Regionom uporabljajo `StaleRead(target_ts)` s transakcijskim vrnjenim razlikovanjem, ne da bi zamrznile Region; Region-stopnja flashback se pokliče le za izključno fizične tabele, ob pooblastilu skrbnika in pogoju `target_ts >= gc_safe_point`.

Materializirani pogledi podpirajo atomske zamenjave tabele za polno osvežitev ter vzporedno osveževanje prek zunanjega združitvenja na edinstvenem ključu. Vzporedno osveževanje v stranicah po edinstvenem ključu bereta obe posnetki, omejena transakcija odda minimalno razliko in noben posnetek se v celoti ne prebere v pomnilnik. Inkrementalno vzdrževanje CDC sprejme le algebrsko vzdržljive izpise in z edinstvenim zapisom izposojenja `SYS_IVM_LEASE` omejuje osveževanje na več vozlih.

Vsi katalogski zapisi se oddajo v isti transakciji kot njihov `commit_ts`; strukturne spremembe in DML, ki jih opazi CDC, so strogo razvrščene po vrstnem redu oddaje.

## Uporaba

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
  // DDL iste organizacije se izvajajo zaporedno; drugi podstvi niso prizadeti.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Vmesnik

### Vrste podstvkov

- `DdlQueue::new`, `shard_of`: razporejanje po organizaciji v fiksni podstvek.
- `DdlQueue::submit`, `next`, `pending`, `complete`: vnos, branje in brisanje nalog v podstavku.
- `DdlQueue::try_lease`: izposoja enega podstavka; različni podstvi se lahko izposojajo hkrati.

### Obnova in povrnitev tabele

- `DdlExecutor::truncate_table`: Mode B dodeli novo fizično številko tabele, Mode A premakne obseg; vrne GC nalogo, ki ustreza starim razponom.
- `DdlExecutor::drop_table`: odstrani opis tabele in OID preslikavo ter zabeleži vse razpone.
- `DdlExecutor::alter_table`: poveča različico tabele in atomsko ponovno zapiše opis ter OID preslikavo; sprememba fizične identitete se zavrne.
- `DdlExecutor::create_index`: izdelava indeкса na spletu; vrne končni opis, število vrnjenih vrstic, `job_id` in podstvek; ob neuspehu nalogo označi kot `Failed`, odobrene faze pa se lahko na tej podlagi nadaljujejo.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP` in `TRUNCATE` ob oddaji na nič postavita število logičnih bajtov ustrezne tabele; obračunska stran ne čaka uskladitve odstopanja.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: razpone se izbrišejo le, ko varna točka prečka `drop_ts`.
- `GcQueue::acquire_lease`: pridobitev ali podaljšanje izposojenja prek primerjane in zapisane katalogske vrstice; ob vzporednem tekmovanju uspešno konča le eno jedro, poteklo izposojenje pa se omeji z višjim `lease_epoch`.
- `prefix_next`, `table_range`: zgornja meja razpona brez preliva; pri `i64::MAX` konča na `b'u'`.

### Stolpci in obnova

- `DdlExecutor::add_column`: konstantni privor se neposredno zapiše v katalog; spremenljiv privor vrne `BackfillJob`.
- `DdlExecutor::run_backfill`: naloge pregledovanja so razdeljene po lokalnem predpomnilniku Regiona, obstoječe vrstice se ponovno zapišejo po seri; zahteve nosita izvora `not_fill_cache` in `internal_ddl`, ob zapisnem trčenju se serija zmanjša in ponovi, med iteracijami se sodelujoče preda obdelavi, celoten proces pa je omejen z `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: pregledovanje `StaleRead` z vrnjenim razlikovanjem; vrstice in vsi sekundarni indeksi se obnovijo v isti transakciji, Region se ne zamrzne.
- `DdlExecutor::flashback_isolated`: po preverjanju pooblastila skrbnika in varne točke pokliče `RegionFlashbackHook`.
- `load_table`: prebere najnovejši opis tabele prek katalogskega ključa objekta.

### Materializirani pogledi in inkrementalno vzdrževanje

- `MatView`: identifikator pogleda, ime, vidne fizične tabele, monotono naraščajoča generacija osveževanja, ali je pogled poln in seznam kandidatnih edinstvenih indeksov; `MatView::new` ustvari poln pogled, `MatView::new_without_data` pogled brez podatkov.
- `UniqueIndex`, `UniqueIndexSpec`: opis edinstvenega indeksa, potrebnega za vzporedno osveževanje; za uskladitev razlik so primerni le veljavni, nedelni, neodloženi, neizrazeni enostavni edinstveni indeksi na stolpcih.
- `validate_concurrent`: zavrne vzporedno osveževanje nepolnih pogledov ali pogledov brez ustreznega edinstvenega indeksa, vrne `55000`.
- `refresh_full`: atomska zamenjava `phys_table_id`, razpone stare tabele se za zamaknjeno povrnitev izročijo `DestroyHost`, generacija osveževanja pa se napreduje.
- `refresh_concurrently`: Postranski pregled starih in novih posnetkov po enačeven ključ, oddaja minimalnih razlik v omejeni transakciji; `begin_refresh` najprej pridre osvežitveno ograjo za pogled, druga sočasna osvežitev neposredno prejme `RefreshEpochChanged`, ob neuspehu med postopkom se ograja sprosti in pogled se označi za popolno ponovno nalaganje, da se vidna tabela ne zadrži v polovseosveženem stanju brez označbe.
- `MatViewHost`: Gostiteljska vloga za menjavo tabel, časovni žig skupnega branja, postranski pregled posnetkov, upoštevanje razlik v eni transakciji ter pridobitev in sproščanje osvežitvene ograde ob neuspehu; upoštevanje razlik mora preveriti `expected_phys_table_id` in `expected_refresh_epoch`.
- `ViewShape`, `action_for`: Odloči, ali se povpraševanje lahko inkrementalno vzdržuje; filtrirana projekcija ene tabele, omejena notranja združitev glavnih in tujih ključev ter `COUNT`/`SUM`/`AVG` ustvarijo `Delta`, v ostalih primerih se povrne na popolno osvežitev.
- `ivm_lease_key`: Najem za inkrementalno vzdrževanje se nahaja v `SYS_IVM_LEASE`; ključ sestavljajo organizacija, baza podatkov in pogled.
- `acquire`, `renew`, `mark_applied`, `release`: Najemi se vzdržujejo s postopkom primerjaj-zapiši; `acquire` zavrne sentinel s polničnim lastnikom (vrne `22023`), potekli najem prevzeme višji epoch, star pisalec pa se ogradi ob naslednjem zapisu.

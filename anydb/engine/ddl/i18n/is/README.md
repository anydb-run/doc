# anydb_ddl

Endurnýjunarlag anydb fyrir net-DDL og efnisgerðar sýnir.

`DdlJob` er dreifð eftir `hash64(org_id)` yfir mörg skipti í `SYS_DDL_JOB`; `CREATE`, `ALTER` og `DROP` mismunandi samtaka keyra hver sín lykla, og hvorki heildar lás né heitir raðir koma við sögu.

`TRUNCATE` og `DROP TABLE` skipta aðeins um eðlisfræðilegt töfunúmer eða svið í einum skrárafráfalli, fjarlægja taflalýsing og skrífa gaml röðbil og öll vísibil í GC-queue. Bil-eyðing er drifið af `GcCoordinator` fyrir hvert lyklasvið: `unsafe_destroy_range` er aðeins kallað þegar bæði GC-öruggi punkturinn hjá PD API v2 og öruggi punktur þjónustunnar hafa farið yfir `drop_ts`, svo framkvæmdartími í framan er óháður taflastærð.

`CREATE INDEX` fer í fjórum stökum: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`: `WriteOnly` byrjar að umhirða vísan við nýjar skriftir, `WriteReorg` bakaflar tilgöngulegar raðir í takmarkað fráfalli, aðeins `Public` er sýnilegur optimaliseranum, og framför hverrar stigs er skriveð í `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <fasti>` uppfærir aðeins `ColumnMeta::default_val` og eykur `table_version`; lesandi fyllir dálk eftir sjálfsskilgildinu án skönnunar. `random()`, raðnar og aðrir breytilegir sjálfsskilgildi eru flutt yfir í takmarkaða bakafl-batch.

`ALTER TABLE` endurskrifar aðeins skráralýsing og OID-skipan, breyta eðlisfræðilegum töfunúmeri eða sviði er háð; breyta eðlisfræðilegu auðkenni þarf að nota `TRUNCATE`.

Deildar Region Mode A töflur nota `StaleRead(target_ts)` með fráfallsmun-skrift, Region er ekki fryst; aðeins eiginleg eðlisfræðileg tafla notar Region-áfalls afturvirkjun þegar stjórnendur hafa veitt leyfi og `target_ts >= gc_safe_point`.

Efnileg sjá styður atómíska töfuskifti-heildarendurneyta og samhliða endurneyta byggða á einkvæmum lykil-utaniðbending. Samhliða endurneyta les báðar snapshotta með síðuskilnum eftir einkvæmum lykli, skrifar lágmarks mun í takmarkað fráfalli og les ekki heilsnapshot í minni. CDC-vextiúthald tekur aðeins álgebrulega viðhaldanlegar fyrirspurnir og notar `SYS_IVM_LEASE` einra-skrifanda leigu til að hindra fjölda knúta.

Allar skráraskrift eru skriftar í sama fráfalli og `commit_ts`, CDC-sjáandi strúkturbreytingar og DML eru strangt raðaðar eftir skriftunarröð.

## Notkun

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
  // DDL í sömu samtökum er röð, aðrir skurðir eru óhunvarðaðir.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Gæti

### Skurðaöðlu

- `DdlQueue::new`, `shard_of`: skiptir samtökum í fastan skurð með töflufræðilegri skiptingu.
- `DdlQueue::submit`, `next`, `pending`, `complete`: skrafa, lesa og eyða verkefni innan skurðar.
- `DdlQueue::try_lease`: leiga einn skurð; ólíkir skurðir geta verið leigðir samfellt.

### Tafla endurgerð og upphirða

- `DdlExecutor::truncate_table`: Mode B tilvísar nýtt eðlisfræðilegt töfunúmer, Mode A frambroti svið, skilar GC-verkefni fyrir gaml bil.
- `DdlExecutor::drop_table`: fjarlægir taflalýsing og OID-skipan og skráir öll bil.
- `DdlExecutor::alter_table`: eykur taflaútgáfu og endurskrifar lýsing og OID-skipan atómískt; eðlisfræðileg auðkennt breyting er hvarfð.
- `DdlExecutor::create_index`: vinnandi vísasetning, skilar lokalýsingu, bakaflaröð, `job_id` og skurð; við mistök er verkefni merkt `Failed`, innan ramma skref getur haldið áfram.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP`, `TRUNCATE` núllar lógíska bútatal töflu við skrift, gjöldum þarf ekki að bíða með drif-samskeyti.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: eyða bil aðeins eftir öruggri punktur hafi farið yfir `drop_ts`.
- `GcQueue::acquire_lease`: með skráralínu samanburð og skrift fá eða framlengja leigu; við samkeppni hefur aðeins einur kjarni árangur, útrúmað leigutími er hindrað með hærri `lease_epoch`.
- `prefix_next`, `table_range`: ofranmörk bil án yfurgangs, `i64::MAX` endar við `b'u'`.

### Dálkar og upphirða

- `DdlExecutor::add_column`: fasti sjálfsskilgildi skrafið beint í skrár; breytileg sjálfsskilgildi skilar `BackfillJob`.
- `DdlExecutor::run_backfill`: skiptir skanna-verkefni samkvæmt staðbundu Region biðminni, endurskrifar tilgöngulegar raðir í batch; forsendur ber `not_fill_cache` og `internal_ddl` uppruna, við skrifthurð er batch minnkað og endurprófað, samvinnu-frumflutningur á milli hleðra, heildin er í `TimeoutBudget` mörkum.
- `DdlExecutor::flashback_shared`: `StaleRead` skönnun með mun-skrift, raðir og allir annars stigs vísir endurheimdir í sama fráfalli, Region er ekki fryst.
- `DdlExecutor::flashback_isolated`: staðfestir stjórnendaleyfni og öruggan punkt þarft `RegionFlashbackHook`.
- `load_table`: les nýjasta taflalýsing samkvæmt skrárahlut lykli.

### Efnileg sjá og vextiúthald

- `MatView`: sjámerki, nafn, sýnileg eðlisfræðileg tafla, einbeint endurneyta stig, hvort fyllt er og valgreind einkvæmir vísir listi; `MatView::new` skapar fyllda sjá, `MatView::new_without_data` skapar ófyllta sjá.
- `UniqueIndex`, `UniqueIndexSpec`: einkvæmir vísir lýsing sem samhliða endurneyta þarf; aðeins gilt, ekki hluta, ekki seinkuð, ekki formúlubundin einfalt dálkur einkvæmir vísir geta verið notaðir til mun-matching.
- `validate_concurrent`: hvarfðir samhliða endurneyta fyrir ófyllta sjá eða vantar hentaðan einkvæman vísir, skilar `55000`.
- `refresh_full`: atómískt skipti `phys_table_id`, gefur gaml töfubil til `DestroyHost` seinkaðri upphirðslu, og frambroti endurneyta stíg.
- `refresh_concurrently`: Lesur gömlu og nýju upplýsingaútskráir blað í blaði eftir einingareyði og skýrir lágmarksbreytingu í takmörkuðu atvinnutölvunni; `begin_refresh` tekur fyrst uppfresunarumsjónarrás eftir sýni, önnur samhliða uppfresun fær beint `RefreshEpochChanged`, ef áfall kemur upp á leiðinni er umsjónarrásin frjálsuð og sýnið merkt sem þarf heildarendurgerð, til að koma í veg fyrir að sýnilega taflan standi í ómerkri hálfgerðri uppfresun.
- `MatViewHost`: Veðurlingur fyrir tafluskifti, deildan les-tímastampi, blaðaða upplýsingaútskrárskönnun, framtíð breytinga í einri atvinnutölvu, uppfresunarumsjónarrás og frelsun við áfall; framtíð breytinga verður að sannreyna `expected_phys_table_id` og `expected_refresh_epoch`.
- `ViewShape`, `action_for`: Ákvarðar hvort skvöl sé hægt við hliðrun; síuð prójektíon á einni taflu, takmörkuð höfuð-/lykil-tengsl og `COUNT`/`SUM`/`AVG` skynja `Delta`, í öðrum tilvikum er farað aftur í heildarendurgerð.
- `ivm_lease_key`: Hliðrunarútleigslur eru í `SYS_IVM_LEASE`, lykillinn samanstendur af samtökum, gagnagrunni og sýni.
- `acquire`, `renew`, `mark_applied`, `release`: Viðhald útleigslu með samanburði og ritskrifun; `acquire` hafnar núll eiganda (skilaður `22023`), útrásin útleigsla tekur yfir með hærri epoch, gömlur ritarinn verður umsjónarrásar við næstu ritskrifun.

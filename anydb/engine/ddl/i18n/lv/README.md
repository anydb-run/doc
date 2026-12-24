# anydb_ddl

anydb tiešsaistes DDL un materializēto skatu atjaunošanas slānis.

`DdlJob` saskaņā ar `hash64(org_id)` tiek izkliedēts pa `SYS_DDL_JOB` vairākām šķeldām; dažādu organizāciju `CREATE`, `ALTER`, `DROP` katrs izmanto savas atslēgas, nav globālas slēgnes, nav arī karsto rindu.

`TRUNCATE` un `DROP TABLE` tikai vienā kataloga transakcijā nomaina fizisko tabulas numuru vai apgabalu, noņem tabulas aprakstu un ieraksta vecos rindu intervālus un visu indeksu intervālus GC rindā. Intervālu iznīcināšanu vadina katras Keyspace `GcCoordinator`: tikai tad, kad PD API v2 GC drošais punkts un pakalpojuma drošais punkts ir pārsnieguši `drop_ts`, tiek izsaukts `unsafe_destroy_range`, tāpēc priekšplāna darbības ilgums nav atkarīgs no tabulas lieluma.

`CREATE INDEX` pēc četriem posmiem `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`: no `WriteOnly` jaunie raksti uztur indeksu, `WriteReorg` periodā esošās rindas tiek atpildītas ar ierobežotām transakcijām, tikai `Public` ir redzams optimizatoram, un katra posma progress tiek ierakstīts `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <konstante>` tikai atjaunina `ColumnMeta::default_val` un palielina `table_version`; lasīšanas pusē kolonnu tiek papildināta ar noklusētās vērtības, nav nepieciešama skenēšana. Mainītās noklusētās vērtības, piemēram, `random()` un sekvences, tiek aizvietotas ar ierobežotas partijas atpildīšanu.

`ALTER TABLE` tikai pārraksta kataloga aprakstu un OID karti; fiziskā tabulas numura vai apgabala maiņa ir aizliegta, fiziskās identitātes maiņai ir jāizmanto `TRUNCATE`.

Mode A tabulas ar kopīgo Region izmanto `StaleRead(target_ts)` ar transakcijas atšķirības atpakaļrakstīšanu, Region netiek iesaldēts; tikai ekskluzīvās fiziskās tabulas, ar administratora atļauju un `target_ts >= gc_safe_point`, izsauc Region līmeņa flashback.

Materializētie skati atbalsta atomāras tabulas nomaiņas pilna atjaunošana un paralēlu atjaunošanu, balstītu uz unikālas atslēgas ārējo savienojumu. Paralēla atjaunošana pēc unikālās atslēgas lapās lasa abpusējos snapshotos, ar ierobežotām transakcijām iesniedz minimālās atšķirības, un nevienu snapshota netiek lasīts atmiņā vesels. CDC inkrementālā uzturēšana pieņem tikai alģiski uzturējamus vaicājumus un izmanto `SYS_IVM_LEASE` viena rakstītāja nomas, lai ierobežotu daudzu mezglu atjaunošanu.

Visi kataloga raksti tiek iesniegti tajā pašā transakcijā kā `commit_ts`, un CDC novērotās struktūras izmaiņas un DML ir stingri kārtotas pēc iesniegšanas secības.

## Lietošana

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
  // Tās pašas organizācijas DDL ir secīgi, citas šķeldas netiek ietekmētas.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interfeiss

### Šķelžu rinda

- `DdlQueue::new`, `shard_of`: pēc organizācijas izkliedē pa fiksētām šķeldām.
- `DdlQueue::submit`, `next`, `pending`, `complete`: rakstīšana, lasīšana un dzēšana uzdevumiem šķeldā.
- `DdlQueue::try_lease`: izlietom vienu šķeldu; dažādas šķeldas var tikt izlietotas vienlaicīgi.

### Tabulu atjaunošana un atkārtota izmantošana

- `DdlExecutor::truncate_table`: Mode B piešķir jaunu fizisko tabulas numuru, Mode A virza apgabalu, atgriež GC uzdevumu, kas atbilst vecajam intervālam.
- `DdlExecutor::drop_table`: noņem tabulas aprakstu un OID karti un reģistrē visus intervālus.
- `DdlExecutor::alter_table`: palielina tabulas versiju un atomāri pārraksta aprakstu un OID karti; fiziskās identitātes maiņa tiks noraidīta.
- `DdlExecutor::create_index`: tiešsaistes indeksa izveide, atgriež gala aprakstu, atpildīto rindu skaitu, `job_id` un šķeldu; kļūdas gadījumā uzdevums tiek marķēts kā `Failed`, un jau iesniegtie posmi var tikt turpināti, balstoties uz to.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP` un `TRUNCATE` iesniegšanas laikā atiestata atbilstošās tabulas loģisko bajtu skaitītāju nullē, rēķināšanas pusei nav jāgaida noviržu salīdzināšana.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: dzēst intervālus tikai tad, kad drošais punkts ir pārsniedzis `drop_ts`.
- `GcQueue::acquire_lease`: iegūst vai atjauno nomu, izmantojot kataloga rindu salīdzinājumu un rakstīšanu; paralēlā sacīkstē izdodas tikai vienam kodolam, un beigušos nomas tiek ierobežotas ar augstāku `lease_epoch`.
- `prefix_next`, `table_range`: intervāla augšējā robeža bez pārpildes, `i64::MAX` gadījumā beidzas ar `b'u'`.

### Kolonnas un atjaunošana

- `DdlExecutor::add_column`: konstantes noklusētās vērtības tiek tieši ierakstītas katalogā; mainītās noklusētās vērtības atgriež `BackfillJob`.
- `DdlExecutor::run_backfill`: pa vietējo Region kešatmiņu sadala skenēšanas uzdevumu, partijās pārraksta esošās rindas; pieprasījumā ir `not_fill_cache` un `internal_ddl` izcelsme, rakstīšanas konfliktos samazina partiju un atkārto, cikla starpā sadarbojoties atdod izpildi, kopumā ar `TimeoutBudget` ierobežojumu.
- `DdlExecutor::flashback_shared`: `StaleRead` skenēšana ar atšķirību atpakaļrakstīšanu, rindas un visi sekundārie indeksi tiek atjaunoti tajā pašā transakcijā, Region netiek iesaldēts.
- `DdlExecutor::flashback_isolated`: pārbaudot administratora atļauju un drošo punktu, izsauc `RegionFlashbackHook`.
- `load_table`: lasa jaunāko tabulas aprakstu pēc kataloga objektu atslēgas.

### Materializētie skati un inkrementālā uzturēšana

- `MatView`: skata identifikators, nosaukums, redzamās fiziskās tabulas, monotonā atjaunošanas paaudze, vai ir aizpildīts un kandidātu unikālo indeksu saraksts; `MatView::new` izveido aizpildītu skatu, `MatView::new_without_data` izveido neaizpildītu skatu.
- `UniqueIndex`, `UniqueIndexSpec`: unikālā indeksa apraksts, kas nepieciešams paralēlai atjaunošanai; tikai derīgs, nedalīts, neaizkavēts un neizteiksmes vienkāršās kolonnas unikālais indekss ir lietojams atšķirību saskaņošanai.
- `validate_concurrent`: noraida paralēlu atjaunošanu neaizpildītam skatam vai bez piemērota unikāla indeksa, atgriež `55000`.
- `refresh_full`: atomāri nomaina `phys_table_id`, vecās tabulas intervālu nodod `DestroyHost` atkārtotai izmantošanai ar aizkavi un virza atjaunošanas paaudzi.
- `refresh_concurrently`: pēc unikālās atslēgas pa lapām nolasa jaunus un vecus momentuzņēmumus un ar ierobežotu darījumu iesniedz minimālās atšķirības; `begin_refresh` vispirms rezervē skata atjaunināšanas žogu, otrais paralēlais atjauninājums uzreiz saņem `RefreshEpochChanged`, ja darbība starpā neizdodas, žogs tiek atbrīvots un skats tiek atzīmēts kā nepieciešama pilna pārladēšana, lai redzamā tabula nepaliktu nenomarķētā pusatjauninātā stāvoklī.
- `MatViewHost`: hosta loma, kas veic tabulas nomaiņu, kopīgo lasīšanas laika zīmogu, lapoto momentuzņēmuma skenēšanu, viena darījuma atšķirību piemērošanu, atjaunināšanas žoga rezervēšanu un atbrīvošanu neveiksmes gadījumā; piemērojot atšķirības, obligāti jāpārbauda `expected_phys_table_id` un `expected_refresh_epoch`.
- `ViewShape`, `action_for`: nosaka, vai vaicājumu var inkrementāli uzturēt; vienas tabulas filtrēšanas projekcija, ierobežota primārās un ārējās atslēgas iekšējā apvienošana un `COUNT`/`SUM`/`AVG` ģenerē `Delta`, pārējos gadījumos notiek atgriezenis uz pilnu atjauninājumu.
- `ivm_lease_key`: inkrementālās uzturēšanas līzings atrodas `SYS_IVM_LEASE`, atslēgu veido organizācija, datubāze un skats.
- `acquire`, `renew`, `mark_applied`, `release`: līzingu uztur ar salīdzināt-un-rakstīt pieeju; `acquire` noraida nulles īpašnieka sardzes ierakstu (atgriež `22023`), noveicojušu līzingu pārņem ar augstāku epoch, bet vecais rakstītājs nākamās rakstīšanas laikā tiek ierobežots ar žogu.

# anydb_ddl

anydb se aanlyn-DDL- en gematerialiseerde-aansigverversingslaag.

`DdlJob` word volgens `hash64(org_id)` oor verskeie skyfies in `SYS_DDL_JOB` versprei; `CREATE`, `ALTER` en `DROP` van verskillende organisasies gebruik elk hul eie sleutels, sonder globale slotte of warmhotte.

`TRUNCATE` en `DROP TABLE` verrig binne een katalogustransaksie slegs die uitruil van fisiese tabelnommers of omvang, verwyder die tabelbeskrywings, en skryf die ou reëlsreekse en alle indeksreekse na die GC-koeël. Die vernietiging van reekse word deur elke Keyspace se `GcCoordinator` aangedryf: `unsafe_destroy_range` word slegs aangeroep nadat sowel die PD API v2 GC-veiligheidspunt as die diens se veiligheidspunt `drop_ts` oorskry het, en die voorgrondtydsduur hang dus nie van die tabelgrootte af nie.

`CREATE INDEX` vorder deur vier fases: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`. Vanaf `WriteOnly` word nuwe skrywings om die indeks te onderhou begin; gedurende `WriteReorg` word bestaande reëls met begrensde transaksies terugbeskryf. Slegs `Public` is vir die optimeerder sigbaar, en die vordering van elke fase word in `SYS_DDL_JOB` aangeteken.

`ADD COLUMN DEFAULT <konstante>` werk slegs `ColumnMeta::default_val` by en verhoog `table_version`; die leesvyer vul die kolom met die verstekwaarde sonder om die tabel te skandeer. Veranderlike verstekwaardes soos `random()` en sekvensse word met begrensde terugbeskrywingspartye vervang.

`ALTER TABLE` herskryf slegs die katalogusbeskrywing en die OID-toewysing; dit is verbode om die fisiese tabelnommer of omvang te verander. 'n Verandering in fisiese identiteit vereis `TRUNCATE`.

Mode A-tabelle wat 'n gedeelde Region gebruik, gebruik `StaleRead(target_ts)` saam met transaksieverskil-terugskrywings, sonder om die Region te vries. Slegs 'n eksklusiewe fisiese tabel roep 'n Regionvlak-flashback aan, en slegs wanneer 'n administrator dit geautoriseer het en `target_ts >= gc_safe_point` geld.

Gematerialiseerde aansigte ondersteun atoriese tabelvervanging met 'n volledige verversing, asook gelyktydige verversing op grond van 'n eksterne skakel met 'n unieke sleutel. Gelyktydige verversing lees skoonbeelde van albei kante in bladsye volgens die unieke sleutel en skryf die minimale verskille met begrensde transaksies; geen volledige skoonbeeld word in geheue gelaai nie. Inkrementele onderhou deur CDC aanvaar slegs algebraïes onderhoubare vrae en gebruik `SYS_IVM_LEASE` se enkel-skrywer-lease om verversings oor verskeie nodusse te omheining.

Alle katalogusskrywings word saam met hul `commit_ts` in dieselfde transaksie vasgelê. Strukturele veranderinge en DML wat deur CDC waargeneem word, word streng volgens die vasleggingsvolgor

## Gebruik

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
  // DDL's binne dieselfde organisasie word sekwensieel uitgevoer; ander shards word nie beïnvloed nie.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Koppelvlakke

### Shard-wagrye

- `DdlQueue::new`, `shard_of`: Word volgens organisasie na vaste shards gehas.
- `DdlQueue::submit`, `next`, `pending`, `complete`: Skryf, lees en verwyder take binne 'n shard.
- `DdlQueue::try_lease`: Leas 'n enkele shard; verskillende shards kan gelyktydig geleen word.

### Tabelherbouing en -herwinning

- `DdlExecutor::truncate_table`: Mode B ken 'n nuwe fisiese tabelnommer toe; Mode A vorder die omvang en gee die GC-taak vir die ou interval terug.
- `DdlExecutor::drop_table`: Verwyder die tabelbeskrywing en OID-kaart en registreer alle intervalle.
- `DdlExecutor::alter_table`: Verhoog die tabelweergawe en skryf die beskrywing en OID-kaart atomies oor; veranderinge aan die fisiese identiteit word geweier.
- `DdlExecutor::create_index`: Skep 'n indeks aanlyn; gee die finale beskrywing, die teruggeplaasde rytellings, `job_id` en die shard terug. By mislukking word die taak as `Failed` gemerk, sodat reeds ingediende fases hergevat kan word.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP` en `TRUNCATE` sit die logiese byte-tellings van die betrokke tabel op nul terug by inhandiging; die faktureringkant hoef nie op drift-afstemming te wag nie.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: Verwyder intervalle slegs nadat `drop_ts` by 'n veiligheidspunt oorskry is.
- `GcQueue::acquire_lease`: Verkry of hernu 'n leas deur 'n vergelyk-en-skryf-operasie op die katalogusry; by gelyktydige mededinging slaag slegs een kern, en verstrykte leases word met 'n hoër `lease_epoch` omhein.
- `prefix_next`, `table_range`: Die boonste grens van 'n interval sonder oorstroom; wanneer `i64::MAX` bereik word, eindig dit by `b'u'`.

### Kolomme en herstel

- `DdlExecutor::add_column`: Konstante verstekwaardes word direk in die katalogus geskryf; veranderlike verstekwaardes gee 'n `BackfillJob` terug.
- `DdlExecutor::run_backfill`: Verdeel skanderingstake langs die plaaslike Region-kas en skryf bestaande rye in batches oor; versoeken dra `not_fill_cache` en die bron `internal_ddl`. By skryfkonflikte word die batchgrootte verklein en die poging herhaal; tussen lusse word samewerking gebruik om skeduleringskrag af te staan, en die geheel word deur `TimeoutBudget` beperk.
- `DdlExecutor::flashback_shared`: `StaleRead`-skandering met verskil-terugsywing; die ry en al sy sekondêre indekse word binne dieselfde transaksie herstel, sonder om die Region te vries.
- `DdlExecutor::flashback_isolated`: Verifieer die bestuurderouteurisasie en veiligheidspunt, en roep daarna `RegionFlashbackHook` aan.
- `load_table`: Lees die nuutste tabelbeskrywing volgens die katalogusvoorwerpssleutel.

### Gematerialiseerde aansigte en inkrementele instandhouding

- `MatView`: die kyk-identifikator, naam, sigbare fisiese tabel, monotoon verversgenerasie, of dit gevul is en die lys van kandidaat-unieke indekse; `MatView::new` skep ’n gevulde kyk, `MatView::new_without_data` skep ’n ongevulde kyk.
- `UniqueIndex`, `UniqueIndexSpec`: beskrywings van unieke indekse wat vir gelyktydige verversing vereis word; slegs eenvoudige kolom-unieke indekse wat geldig, nie-gedeeltelik, nie-gesteld en nie op uitdrukkings gebaseer is, kan vir verskilpassing gebruik word.
- `validate_concurrent`: weier gelyktydige verversing vir ongevulde kyke of kyke sonder ’n geskikte unieke indeks, en gee `55000` terug.
- `refresh_full`: ruil `phys_table_id` atomies, dra die ou tabelinterval oor aan `DestroyHost` vir gestelde herwinning, en verhoog die verversgenerasie.
- `refresh_concurrently`: Lees nuwe en oue stoope in blaaie volgens die unieke sleutel en reik die kleinste verskille toe in begrensde transaksies; `begin_refresh` beset eers die per-aansig verversingsperke, die tweede gelyneerde verversing ontvang direk `RefreshEpochChanged`, 'n faling halfpad vrystel die perke en merk die aansig vir 'n volledige herlaai, sodat sigbare tabelle nie in 'n ongemerkte half-verserde toestand bly nie.
- `MatViewHost`: Die gasheerrol vir tabelwissel, gedeelde leestydstempel, bladsie-stoopscan, enkeldtransaksie-verskilletoepassing, verversingsperke-besetting en misluk-vrystelling; die verskilletoepassing moet `expected_phys_table_id` en `expected_refresh_epoch` verifieer.
- `ViewShape`, `action_for`: Bepaal of 'n query inkrementeel onderhou kan word; enkel-tabel-filterprojeksie, begrensde primêre-buitem-sleutel-inverbinding met `COUNT`/`SUM`/`AVG` genereer `Delta`, ander gevalle val terug op 'n volledige verversing.
- `ivm_lease_key`: Inkrementele onderhoudhuring is geleë in `SYS_IVM_LEASE`; die sleutel bestaan uit organisasie, databasis en aansig.
- `acquire`, `renew`, `mark_applied`, `release`: Onderhoud die huring met vergelyk-en-skryf; `acquire` weier die nul-eienaars-sentinelle (keer terug `22023`), verouderde hurings word oorgeneem met 'n hoër epoch, en die ou skrywer word by die volgende skryf geper.

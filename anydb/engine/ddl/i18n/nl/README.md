# anydb_ddl

De online DDL- en gematerialiseerde-weergaveverversingslaag van anydb.

`DdlJob` wordt via `hash64(org_id)` verdeeld over meerdere shards van `SYS_DDL_JOB`; `CREATE`, `ALTER` en `DROP` van verschillende organisaties gebruiken elk een eigen sleutel, zonder globale lock of hotspot-rij.

`TRUNCATE` en `DROP TABLE` wisselen in één catalogustransactie alleen het fysieke tabelnummer of de scope, verwijderen de tabelbeschrijving en schrijven de oude rij-intervallen en alle index-intervallen naar de GC-wachtrij. Het vernietigen van intervallen wordt aangestuurd door de `GcCoordinator` per keyspace: `unsafe_destroy_range` wordt pas aangeroepen nadat zowel het GC-veiligheidspunt van PD API v2 als het service-veiligheidspunt `drop_ts` hebben overschreden, waardoor de front-end-duur onafhankelijk is van de tabelgrootte.

`CREATE INDEX` vordert in vier fasen: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`. Vanaf `WriteOnly` onderhouden nieuwe schrijfoperaties de index; tijdens `WriteReorg` worden bestaande rijen in begrensde transacties teruggeschreven. Alleen in fase `Public` is de index zichtbaar voor de optimizer; de voortgang van elke fase wordt geschreven naar `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <constante>` werkt alleen `ColumnMeta::default_val` bij en verhoogt `table_version`; de lees-kant vult de kolom aan met de standaardwaarde zonder een scan uit te voeren. Variabele standaardwaarden zoals `random()` en sequenties worden in plaats daarvan in begrensde batches teruggeschreven.

`ALTER TABLE` schrijft alleen de catalogusbeschrijving en de OID-mapping opnieuw; wijziging van het fysieke tabelnummer of de scope is verboden. Voor een wijziging van de fysieke identiteit moet `TRUNCATE` worden gebruikt.

Mode A-tabellen die een Region delen gebruiken `StaleRead(target_ts)` met transactieverschil-terugschrijven, zonder de Region te bevriezen. Alleen exclusieve fysieke tabellen roepen, na beheerdersautorisatie en indien `target_ts >= gc_safe_point`, een flashback op Region-niveau aan.

Gematerialiseerde weergaven ondersteunen een atomieke full-refresh door tabelvervanging en een gelijktijdige refresh op basis van een externe join op een unieke sleutel. De gelijktijdige refresh leest paginawijs de snapshots van beide zijden op de unieke sleutel en committeert de minimale verschillen in begrensde transacties, zonder een volledige snapshot in het geheugen te laden. CDC-incrementaal onderhoud accepteert alleen algebraïsch onderhoudbare queries en gebruikt een `SYS_IVM_LEASE`-enkel-schrijver-lease om refreshes op meerdere nodes af te bakenen.

Alle catalogusschrijvingen worden samen met hun `commit_ts` in dezelfde transactie vastgelegd; structuurwijzigingen en DML die door CDC worden waargenomen, staan strikt in commit-reeksvolgorde.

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
  // DDL binnen dezelfde organisatie wordt serieel uitgevoerd; andere shards worden niet beïnvloed.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interfaces

### Shard-wachtrijen

- `DdlQueue::new`, `shard_of`: hashen op organisatie naar een vaste shard.
- `DdlQueue::submit`, `next`, `pending`, `complete`: schrijven, lezen en verwijderen van taken binnen een shard.
- `DdlQueue::try_lease`: lease een enkele shard; verschillende shards kunnen tegelijkertijd gelast zijn.

### Tabelreconstructie en recycling

- `DdlExecutor::truncate_table`: in Mode B wordt een nieuw fysiek tabelnummer toegewezen, in Mode A wordt de scope vooruitgeschoven; geeft de GC-taken terug die overeenkomen met de oude intervallen.
- `DdlExecutor::drop_table`: verwijdert de tabelbeschrijving en de OID-mapping en registreert alle intervallen.
- `DdlExecutor::alter_table`: verhoogt de tabelversie en schrijft de beschrijving en de OID-mapping atomair opnieuw; wijziging van de fysieke identiteit wordt geweigerd.
- `DdlExecutor::create_index`: bouwt de index online; geeft de uiteindelijke beschrijving, het aantal teruggeschreven rijen, `job_id` en de shard terug. Bij een fout wordt de taak als `Failed` gemarkeerd; reeds gecommitte fases kunnen hierop worden hervat.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: bij `DROP` en `TRUNCATE` wordt bij de commit de logische byte-telling van de betreffende tabel gereset, zodat de facturatiezijde niet hoeft te wachten op drift-afstemming.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: verwijderen intervallen pas nadat het veiligheidspunt `drop_ts` heeft overschreden.
- `GcQueue::acquire_lease`: verkrijgt of verlengt een lease via een compare-and-swap op de catalogusregel; bij gelijktijdige concurrentie slaagt slechts één core, en verlopen leases worden afgebakend met een hogere `lease_epoch`.
- `prefix_next`, `table_range`: de bovengrens van een interval zonder overflow; bij `i64::MAX` eindigt deze op `b'u'`.

### Kolommen en herstel

- `DdlExecutor::add_column`: constante standaardwaarden worden direct in de catalogus geschreven; variabele standaardwaarden leveren een `BackfillJob` op.
- `DdlExecutor::run_backfill`: splitst scantaken langs de lokale Region-cache en schrijft bestaande rijen batchgewijs opnieuw. Verzoeken dragen `not_fill_cache` en de bron `internal_ddl`; bij schrijfconflicten wordt de batchgrootte verkleind en opnieuw geprobeerd. Tussen de loopiteraties wordt coöperatief de scheduler afgestaan, en het geheel wordt begrensd door `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: scant met `StaleRead` en schrijft de verschillen terug; rijen en alle secundaire indexen worden in dezelfde transactie hersteld, zonder de Region te bevriezen.
- `DdlExecutor::flashback_isolated`: valideert de beheerdersautorisatie en het veiligheidspunt en roept vervolgens `RegionFlashbackHook` aan.
- `load_table`: leest de meest recente tabelbeschrijving op basis van de catalogusobject-sleutel.

### Gematerialiseerde weergaven en incrementaal onderhoud

- `MatView`: weergave-identificatie, naam, zichtbare fysieke tabel, monotoon stijgende verversingsalgebra, vulling-status en lijst met kandidaat-unique indexen. `MatView::new` creëert een gevulde weergave; `MatView::new_without_data` creëert een ongevulde weergave.
- `UniqueIndex`, `UniqueIndexSpec`: beschrijving van de unieke indexen die nodig zijn voor gelijktijdige refresh. Alleen geldige, niet-partiële, niet-uitgestelde en niet-expressie-unieke indexen op eenvoudige kolommen mogen worden gebruikt voor verschilmatching.
- `validate_concurrent`: weigert gelijktijdige refresh voor ongevulde weergaven of weergaven zonder geschikte unieke index en keert `55000` terug.
- `refresh_full`: vervangt atomair `phys_table_id`, draagt de intervallen van de oude tabel over aan `DestroyHost` voor vertraagde recycling en verhoogt de verversingsalgebra.
- `refresh_concurrently`: leest nieuwe en oude snapshots paginering op basis van een unieke sleutel en commit de minimale verschillen binnen een begrensde transactie; `begin_refresh` reserveert eerst de refresh-fence per view, waarna een tweede gelijktijdige refresh direct `RefreshEpochChanged` ontvangt. Bij een fout halverwege wordt de fence vrijgegeven en wordt het view gemarkeerd voor een volledige herlading, zodat de zichtbare tabel niet in een ongemarkeerde, half-verversde staat achterblijft.
- `MatViewHost`: de host die het wisselen van tabellen, het delen van leestijdstempels, paginerende snapshot-scans, het toepassen van verschillen binnen één transactie, en het reserveren en bij een fout vrijgeven van de refresh-fence verzorgt; bij het toepassen van verschillen moeten `expected_phys_table_id` en `expected_refresh_epoch` worden gevalideerd.
- `ViewShape`, `action_for`: bepalen of een query incrementeel onderhouden kan worden; voor één tabel worden filtering en projectie, begrensde inner joins op primaire- en buitenlandse sleutels, en `COUNT`/`SUM`/`AVG` gebruikt om een `Delta` te genereren. In alle andere gevallen wordt teruggevallen op een volledige verversing.
- `ivm_lease_key`: de lease voor incrementeel onderhoud bevindt zich in `SYS_IVM_LEASE` en de sleutel bestaat uit de organisatie, de database en het view.
- `acquire`, `renew`, `mark_applied`, `release`: onderhouden de lease met compare-and-write; `acquire` weigert een sentinel met een nuleigenaar (geeft `22023` terug), een verlopen lease wordt overgenomen door een hogere epoch, en de oude schrijver wordt bij de volgende schrijfactie door de fence geblokkeerd.

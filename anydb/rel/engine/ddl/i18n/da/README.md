# anydb_ddl

anydb's online DDL- og materialiserede visningsopdateringslag.

`DdlJob` fordeles efter `hash64(org_id)` til flere fragmenter i `SYS_DDL_JOB`. `CREATE`, `ALTER` og `DROP` for forskellige organisationer anvender hver sin nøgle; der er hverken globale låse eller hotte rækker.

`TRUNCATE` og `DROP TABLE` udveksler kun det fysiske tabellnummer eller omfanget inden for én katalogtransaktion, fjerner tabelbeskrivelsen og skriver de gamle rækkeintervaller samt alle indeksintervaller til GC-køen. Sletning af intervaller styres af `GcCoordinator` for hver Keyspace: `unsafe_destroy_range` kaldes først, når både GC-sikkerhedspunktet i PD API v2 og service-sikkerhedspunktet er passeret `drop_ts`. Frontendens køretid afhænger derfor ikke af tabelstørrelsen.

`CREATE INDEX` gennemføres i fire faser: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`. I `WriteOnly` oprettes vedligeholdelse af indekset for nye indskrivninger. Under `WriteReorg` genindspilles eksisterende rækker med afgrænsede transaktioner. Først i `Public` bliver indekset synligt for optimereren. Fremskridtene for hver fase registreres i `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <konstant>` opdaterer kun `ColumnMeta::default_val` og øger `table_version`. Læseoperationer supplerer kolonnen med standardværdien uden scanning. Variable standardværdier som `random()` og sekvenser ændres til genindspilning i afgrænsede partier.

`ALTER TABLE` overskriver kun katalogbeskrivelsen og OID-mappingen. Det er ikke tilladt at ændre det fysiske tabellnummer eller omfanget. Ændringer af den fysiske identitet kræver `TRUNCATE`.

Mode A-tabeller i delte Regioner anvender `StaleRead(target_ts)` med transaktionsbaseret tilbageføring af forskelle uden at fryse Regionen. Region-niveau-flashback kaldes kun for isolerede fysiske tabeller, når en administrator har givet tilladelse og `target_ts >= gc_safe_point`.

Materialiserede visninger understøtter atomar udskiftning af tabeller til fuld opdatering samt parallell opdatering baseret på unikkenøgler og ydre joins. Parallell opdatering læser snapshots fra begge sider side om side efter unikkenøgler, committerer de mindste forskelle med afgrænsede transaktioner og læser aldrig et snapshot fuldstændigt ind i hukommelsen. CDC-incrementel vedligeholdelse accepterer kun algebraisk vedligeholdelige forespørgsler og anvender en enkelt-skribent-leje i `SYS_IVM_LEASE` til at afgrænse opdateringer på tværs af flere noder.

Alle katalogskrivninger committeres i samme transaktion som deres `commit_ts`. Strukturændringer og DML, som CDC observerer, er strengt ordnet efter commit-orden.

## Anvendelse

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
  // DDL for den samme organisation køres sekventielt; andre fragmenter påvirkes ikke.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Grænseflader

### Fragmentkøer

- `DdlQueue::new`, `shard_of`: Fordeler efter organisation til faste fragmenter.
- `DdlQueue::submit`, `next`, `pending`, `complete`: Skriver, læser og sletter opgaver inden for et fragment.
- `DdlQueue::try_lease`: Lejer ét fragment; forskellige fragmenter kan lejes samtidigt.

### Tabelgenopbygning og -genvinding

- `DdlExecutor::truncate_table`: Tildeler i Mode B et nyt fysisk tabellnummer og fremrykker omfanget i Mode A. Returnerer GC-opgaver for de gamle intervaller.
- `DdlExecutor::drop_table`: Fjerner tabelbeskrivelsen og OID-mappingen samt registrerer alle intervaller.
- `DdlExecutor::alter_table`: Øger tabelversionen og overskriver atomatisk beskrivelsen og OID-mappingen. Ændringer af den fysiske identitet afvises.
- `DdlExecutor::create_index`: Opretter indekset online og returnerer den endelige beskrivelse, antallet af genindspillede rækker, `job_id` og fragmentet. Ved fejl markeres opgaven som `Failed`, så allerede gennemførte faser kan genoptages.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: Ved commit af `DROP` eller `TRUNCATE` nulstilles den logiske byte-tælling for den pågældende tabel, så faktureringssystemet ikke behøver at vente på afstemning efter drift.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: Sletter kun intervaller, når sikkerhedspunktet er passeret `drop_ts`.
- `GcQueue::acquire_lease`: Erhverver eller fornyer lejen ved sammenlignende skrivning af katalogrækker. Ved parallell konkurrence lykkes det kun én kerne; udløbne lejer afgrænses med en højere `lease_epoch`.
- `prefix_next`, `table_range`: Overskridelsesfrie øvre grænse for intervallet; ved `i64::MAX` slutter intervallet ved `b'u'`.

### Kolonner og gendannelse

- `DdlExecutor::add_column`: Konstante standardværdier skrives direkte til kataloget; variable standardværdier returnerer en `BackfillJob`.
- `DdlExecutor::run_backfill`: Opdele scanningopgaver langs den lokale Region-cache og overskrive eksisterende rækker i partier. Forespørgslerne medtages med `not_fill_cache` og kilden `internal_ddl`. Ved skrivekonflikter reduceres partistørrelsen og operationen gentages. Mellem iterationer afstås cooperativt til planlæggeren, og hele processen begrænses af `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: Scanner med `StaleRead` og fører forskelle tilbage. Rækker og alle sekundære indekser gendannes i samme transaktion uden at fryse Regionen.
- `DdlExecutor::flashback_isolated`: Validerer administratorbemyndigelsen og sikkerhedspunktet, hvorefter `RegionFlashbackHook` kaldes.
- `load_table`: Læser den nyeste tabelbeskrivelse ud fra katalogobjektets nøgle.

### Materialiserede visninger og incrementel vedligeholdelse

- `MatView`: Visningsidentifikator, navn, synlig fysisk tabel, monotonisk opdateringsalgebra, oplysning om, hvorvidt visningen er udfyldt, samt liste over kandidatindekser med unikke nøgler. `MatView::new` opretter en udfyldt visning, mens `MatView::new_without_data` opretter en ikke-udfyldt visning.
- `UniqueIndex`, `UniqueIndexSpec`: Beskrivelser af de unikke indekser, der kræves til parallell opdatering. Kun gyldige, ikke-delvise, ikke-forsinkede og ikke-ekspresive unikke indekser over enkle kolonner kan anvendes til matchning af forskelle.
- `validate_concurrent`: Afviser parallell opdatering for ikke-udfyldte visninger eller visninger uden et passende unikt indeks og returnerer `55000`.
- `refresh_full`: Udskifter atomart `phys_table_id`, overlader intervallerne fra den gamle tabel til `DestroyHost` for forsinket genvinding og øger opdateringsalgebraen.
- `refresh_concurrently`: Læser nye og gamle snapshots sidevist efter den unikt identificerende nøgle og commit'erer den minimale diff i en begrænset transaktion; `begin_refresh` optager først en view-baseret refresh-fence, en anden koncurrent refresh modtager straks `RefreshEpochChanged`, ved fejl undervejs frigives fence'et og view'et markeres til at kræve fuld genindlæsning, så den synlige tabel ikke efterlades i en halv-refreshet tilstand uden markering.
- `MatViewHost`: Værterolle for tabellskift, fælles læse-tidstempel, sidevis snapshot-scanning, diff-ansættelse i en enkelt transaktion samt optagelse og fejlfrigivelse af refresh-fence; diff-ansættelse skal verificere `expected_phys_table_id` og `expected_refresh_epoch`.
- `ViewShape`, `action_for`: Bestemmer, om en forespørgsel kan vedligeholdes inkrementelt; filter-projektion på enkelttable, begrænset PK-FK-inner join samt `COUNT`/`SUM`/`AVG` genererer `Delta`, alle øvrige tilfælde faller tilbage på fuld refresh.
- `ivm_lease_key`: Lejen for inkrementel vedligeholdelse befinder sig i `SYS_IVM_LEASE`, nøglen sammensættes af organisation, database og view.
- `acquire`, `renew`, `mark_applied`, `release`: Vedligeholder lejen via sammenlign-og-skriv; `acquire` afviser nul-ejer-sentinel (returnerer `22023`), udløbt leje overtages med højere epoch, ældre skribenter hekses ved næste skrivning.

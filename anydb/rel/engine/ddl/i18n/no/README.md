# anydb_ddl

Online DDL- og materialiserte visningsoppfriskningslag for anydb.

`DdlJob` spres basert på `hash64(org_id)` til flere fragmenter i `SYS_DDL_JOB`. `CREATE`, `ALTER` og `DROP` for ulike organisasjoner bruker hver sin nøkkel, uten globale låser eller hotspots.

`TRUNCATE` og `DROP TABLE` utfører bare en utveksling av fysisk tabellnummer eller omfang innen én katalogtransaksjon, fjerner tabellbeskrivelsen og legger de gamle radintervallene og alle indeksintervallene til GC-køen. Sletting av intervallene styres av `GcCoordinator` for hver Keyspace: `unsafe_destroy_range` kalles først når både GC-sikkerhetspunktet i PD API v2 og tjenestens sikkerhetspunkt har passert `drop_ts`. Derfor er kjøretiden for frontendbrukeren uavhengig av tabellstørrelsen.

`CREATE INDEX` går gjennom fire faser: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`. I `WriteOnly` opprettes en ny indeks som vedlikeholdes for nye skriveroperasjoner. Under `WriteReorg` fylles eksisterende rader tilbake innenfor begrensede transaksjoner. Indeksen blir først synlig for optimereren i `Public`, og fremdriften i hver fase skrives til `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <konstant>` oppdaterer bare `ColumnMeta::default_val` og øker `table_version`; leseeier fyller inn kolonnen med standardverdien uten å skanne. Ustabile standardverdier som `random()` og sekvenser erstattes med begrenset batchtilbakefylling.

`ALTER TABLE` overskriver bare katalogbeskrivelsen og OID-mappingen; det er forbudt å endre det fysiske tabellnummeret eller omfanget; endring av fysisk identitet må gjøres med `TRUNCATE`.

Tabeller i Mode A som deler Region bruker `StaleRead(target_ts)` med transaksjonsbasert differansetilbakeskriving uten å fryse Region; flashbacks på Region-nivå kalles bare ut når en eksklusiv fysisk tabell er autorisert av administratoren og `target_ts >= gc_safe_point`.

Materialiserte visninger støtter atomær tabellutskifting med full oppdatering samt parallell oppdatering basert på eksterne koblinger med unike nøkler. Parallell oppdatering leser øyeblikksbilder fra begge sider paginert basert på den unike nøkkelen og committerer den minste differansen innenfor begrensede transaksjoner, uten å laste hele et øyeblikksbilde inn i minnet. Inkrementelt vedlikehold med CDC godtar bare algebraisk vedlikeholdbare spørringer, og bruker `SYS_IVM_LEASE`-leieavtale for én skriver for å begrense oppdateringer på flere noder.

Alle katalogskrivinger committeres i samme transaksjon som `commit_ts`-en deres, og strukturelle endringer og DML-operasjoner som CDC observerer, rangeres strengt i committeringsrekkefølge.

## Bruk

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
  // DDL innenfor samme organisasjon utføres sekvensielt, mens andre fragmenter ikke påvirkes.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Grensesnitt

### Fragmentkø

- `DdlQueue::new`, `shard_of`: Hasher oppgaver til faste fragmenter basert på organisasjon.
- `DdlQueue::submit`, `next`, `pending`, `complete`: Skriver, leser og sletter oppgaver innenfor et fragment.
- `DdlQueue::try_lease`: Leier ett enkelt fragment; forskjellige fragmenter kan leies samtidig.

### Tabellrekonstruksjon og gjeninnhenting

- `DdlExecutor::truncate_table`: Mode B tildeler et nytt fysisk tabellnummer, Mode A flytter omfanget fremover og returnerer GC-oppgaven som svarer til det gamle intervallet.
- `DdlExecutor::drop_table`: Fjerner tabellbeskrivelsen og OID-mappingen og registrerer alle intervallene.
- `DdlExecutor::alter_table`: Øker tabellversjonen og overskriver beskrivelsen og OID-mappingen atomært; endringer av fysisk identitet avslås.
- `DdlExecutor::create_index`: Oppretter indekser online og returnerer den endelige beskrivelsen, antall tilbakefylte rader, `job_id` og fragmenter; ved feil merkes oppgaven som `Failed`, slik at allerede committede faser kan gjenopptas.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: Ved committ av `DROP` og `TRUNCATE` nullstilles det logiske byteantallet for den aktuelle tabellen, slik at faktureringssystemet ikke trenger å vente på avstemming etter drift.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: Sletter bare intervaller etter at sikkerhetspunktet har passert `drop_ts`.
- `GcQueue::acquire_lease`: Skaffer eller fornyer leieavtalen ved sammenligning-og-skrift på katalogposter; ved parallell konkurranse lykkes bare én kjerne, og utløpte leieavtaler begrenses av en høyere `lease_epoch`.
- `prefix_next`, `table_range`: Ikke-overskytende øvre grense for et intervall; når verdien er `i64::MAX`, slutter intervallet ved `b'u'`.

### Kolonner og gjenoppretting

- `DdlExecutor::add_column`: Konstante standardverdier skrives direkte til katalogen; ustabile standardverdier returnerer en `BackfillJob`.
- `DdlExecutor::run_backfill`: Deler opp skanneoppgaver langs den lokale Region-cachen og overskriver eksisterende rader i partier; forespørsler inneholder `not_fill_cache` og kilden `internal_ddl`. Ved skrivekonflikter reduseres partiene og forsøket gjentas; mellom iterasjonene samarbeides det om å gi avkall på planlegging, og hele prosessen begrenses av `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: Skanner med `StaleRead` og skriver tilbake differanser; rader og alle sekundære indekser gjenopprettes i samme transaksjon uten å fryse Region.
- `DdlExecutor::flashback_isolated`: Kontrollerer administratortillatelsen og sikkerhetspunktet før `RegionFlashbackHook` kalles.
- `load_table`: Lese den nyeste tabellbeskrivelsen ved hjelp av nøkkelen til katalogobjektet.

### Materialiserte visninger og inkrementelt vedlikehold

- `MatView`: Visningsidentifikator, navn, synlig fysisk tabell, monoton oppdateringsalgebra, om visningen er ferdigfylt, og en liste over kandidater til unike indekser; `MatView::new` oppretter en ferdigfylt visning, mens `MatView::new_without_data` oppretter en ikke-fylt visning.
- `UniqueIndex`, `UniqueIndexSpec`: Beskrivelser av unike indekser som kreves for parallell oppdatering; bare gyldige, ikke-delvise, ikke-forsinkede og ikke-uttryksbaserte enkle unike indekser over kolonner kan brukes til differansetilordning.
- `validate_concurrent`: Avslår parallell oppdatering for ikke-fylte visninger eller visninger som mangler en egnet unik indeks, og returnerer `55000`.
- `refresh_full`: Bytter ut `phys_table_id` atomært, overlater det gamle tabellintervallet til `DestroyHost` for forsinket gjeninnhenting og øker oppdateringsalgebraen.
- `refresh_concurrently`: Sidevis lesing av nye og gamle øyeblikksbilder basert på unike nøkler, med sending av minste forskjell i en avgrenset transaksjon; `begin_refresh` reserverer først oppdateringsbarrieren for visningen, den andre samtidige oppdateringen mottar direkte `RefreshEpochChanged`, og ved feil midtveis frigjøres barrieren og visningen markeres som krevede full ny lasting, slik at den synlige tabellen ikke står i en umarkert halvoppdatert tilstand.
- `MatViewHost`: Vertens rolle for tabellbytte, delt lesningstidstempel, sidevis øyeblikksbilsskanning, anvending av forskjeller i én transaksjon samt reservasjon og frigjøring ved feil for oppdateringsbarrieren; anvendingen av forskjeller må validere `expected_phys_table_id` og `expected_refresh_epoch`.
- `ViewShape`, `action_for`: Avgjøre om spørringen kan vedlikeholdes inkrementelt; filtrering og projeksjon for én tabell, avgrenset indre kobling mellom primær- og fremmednøkler samt `COUNT`/`SUM`/`AVG` genererer `Delta`, ellers tilbakestilles til full oppdatering.
- `ivm_lease_key`: Leien for inkrementelt vedlikehold ligger i `SYS_IVM_LEASE`, og nøkkelen består av organisasjon, database og visning.
- `acquire`, `renew`, `mark_applied`, `release`: Opprettholder leien ved sammenlign-og-skriv; `acquire` avslår null-eier-sentinell (returnerer `22023`), utgått leie overtas med høyere epoch, og den gamle skriveren sperres ved neste skriving.

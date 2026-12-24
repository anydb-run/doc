# anydb_ddl

Oppfraskinglaget for online DDL og materialiserte visingar i anydb.

`DdlJob` blir fordelt over fleire shardar i `SYS_DDL_JOB` via `hash64(org_id)`. `CREATE`, `ALTER` og `DROP` frå ulike organisasjonar følgjer kvar sin nøkkel – det finst ingen global lås og ingen hotspotrader.

`TRUNCATE` og `DROP TABLE` bytter berre det fysiske tabellnummeret eller verknadsområdet i éin katalogtransaksjon, fjernar tabellbeskrivinga og skriv de gamle radintervalla og alle indeksintervalla til GC-køa. Intervallødelegging drivast av `GcCoordinator` for kvar Keyspace: `unsafe_destroy_range` blir kalla først når både GC-sikkerpunktet i PD API v2 og tenesterens sikkerpunkt har passert `drop_ts`, slik at framtidig køytid ikkje heng saman med tabellstorleik.

`CREATE INDEX` gjer fram i fire fasar: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`. Frå `WriteOnly` vedlikeheld nye skrivingar indeksen, under `WriteReorg` skrivast eksisterande rader tilbake i avgrensa transaksjonar, berre `Public` er synleg for optimeraren, og frede i kvar fase skrivast til `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <konstant>` oppdaterer berre `ColumnMeta::default_val` og aukar `table_version`; lesesida fyller kolonnen med standardverdien utan å skanne. `random()`, sekvensar og andre flytbare standardverdiar skrivast i staden tilbake i avgrensa grupper.

`ALTER TABLE` skriver berre om katalogbeskrivinga og OID-kartlegginga, og forbyr endring av det fysiske tabellnummeret eller verknadsområdet; endring av fysisk identitet krev `TRUNCATE`.

Mode A-tabellar med delte Regionar brukar `StaleRead(target_ts)` med transaksjonsbasert diff-skriving, utan å fryse Regionen. Berre eksklusive fysiske tabellar kallar Region-nivå flashback når ein administratør har gjeve tillat og `target_ts >= gc_safe_point`.

Materialiserte visingar støttar atomar bytte av tabell for full oppfrasking, og samtidleg oppfrasking basert på eksterne samanslutningar på unik nøkkel. Samtidig oppfrasking lesar snapshots på begge sider sidevis etter unik nøkkel, sender minst endringar i avgrensa transaksjonar, og lesar ikkje nokon snapshot heilt inn i minnet. Inkrementelt vedlikehald med CDC tek berre imot algebraisk vedlikehaldbare spørjingar, og brukar éin-skrivar-lease i `SYS_IVM_LEASE` for å inngjerde oppfrasking over fleire noder.

Alle katalogskrivingar commitast i same transaksjon som `commit_ts`; strukturelle endringar som CDC observerer og DML er strengt rekkefølgd etter sendingsrekkjefølgje.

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
  // DDL for same organisasjon er serielt, andre shardar blir ikkje påverka.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Grensesnitt

### Shard-kø

- `DdlQueue::new`, `shard_of`: Hasher organisasjon til fast shard.
- `DdlQueue::submit`, `next`, `pending`, `complete`: Skriv, les og slett oppgåver innanfor ein shard.
- `DdlQueue::try_lease`: Leiar éin shard; ulike shardar kan leias samstundes.

### Tabellrebygging og gjenvinning

- `DdlExecutor::truncate_table`: Mode B tildele nytt fysisk tabellnummer, Mode A flyttar fram verknadsområdet, og gir att GC-oppgåver for gamle intervall.
- `DdlExecutor::drop_table`: Fjernar tabellbeskrivinga og OID-kartlegginga, og registrerar alle intervall.
- `DdlExecutor::alter_table`: Aukar tabellversjon og skriver atomært om beskrivinga og OID-kartlegginga; endring av fysisk identitet blir avvist.
- `DdlExecutor::create_index`: Oppretting av indeks i gang, gir att sluttbeskriving, antall bakre-oppførte rader, `job_id` og shard; ved feil merkast oppgåva som `Failed`, allereie commitade faser kan setjast i gang att frå dette.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP` og `TRUNCATE` nullstiller den logiske bytesjålskalkinga for den tilhøyrande tabellen ved commit, slik at avrekningssida ikkje treng å vente på driftsforlik.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: Slett intervall berre etter at sikkerpunktet har passert `drop_ts`.
- `GcQueue::acquire_lease`: Hent eller forny leasen via samanlikning-og-skriving på katalograder; ved samstundes konkurranse klarar berre éin kjerne, utløpte leasar blir inngjerda med høgare `lease_epoch`.
- `prefix_next`, `table_range`: Intervalltak utan overflow, endar på `b'u'` ved `i64::MAX`.

### Kolonnar og gjenoppretting

- `DdlExecutor::add_column`: Konstante standardverdiar skrivast direkte i katalogen; flytbare standardverdiar gir att `BackfillJob`.
- `DdlExecutor::run_backfill`: Delar skanneoppgåvar langs lokal Region-cache, skriver om eksisterande rader i grupper; førespørjingar med `not_fill_cache` og `internal_ddl` som kjelde, minkar gruppa ved skrivekonflikt, gjev frå seg skeduling mellom løyper, alt avgrensa av `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: `StaleRead`-skanning med diff-skriving, rader og alle sekundærindeksar gjenopprettast i same transaksjon, utan å fryse Regionen.
- `DdlExecutor::flashback_isolated`: Validerar administratørrett og sikkerpunkt før `RegionFlashbackHook` blir kalla.
- `load_table`: Les nyaste tabellbeskrivinga etter katalogobjekt-nøkkel.

### Materialiserte visingar og inkrementelt vedlikehald

- `MatView`: Visingens identifikator, namn, synleg fysisk tabell, monotont aukande oppfrasking-generasjon, om ho er fyllt, og liste over kandidatar for unike indeksar; `MatView::new` oppretter ein fyllt vising, `MatView::new_without_data` oppretter ein ufylt vising.
- `UniqueIndex`, `UniqueIndexSpec`: Beskrivinga av unik indeks som trengst for samtidleg oppfrasking; berre gyldige, ikkje-delvise, ikkje-utsette, ikkje-uttrykksbaserte enkeltkolonnar med unik indeks kan brukast for diff-matching.
- `validate_concurrent`: Avslår ufylte visingar eller samtidleg oppfrasking utan eigna unik indeks, gir att `55000`.
- `refresh_full`: Bytt atomært ut `phys_table_id`, lever gamle tabellintervall til `DestroyHost` for utsett gjenvinning, og aukar oppfrasking-generasjonen.
- `refresh_concurrently`: les gamle og nye skott sidevis etter unike nøklar og forentle den minste differansen i ein avgrensa transaksjon; `begin_refresh` reserverte fyrst oppdateringsbarrieren for visninga, den andre samtidige oppdateringen får `RefreshEpochChanged` direkte, ved mislukking underveigs frigjer ein barrieren og merkar at visninga krev full omlegging, slik at den synlege tabellen ikkje blir hengande i ein halvoppdatert tilstand utan merke.
- `MatViewHost`: vertskapens rolle for tabellskifte, delt lesetidstempel, sidevis skottskanning, differanselegging i éin transaksjon, samt opptaking og frigjering ved mislukking av oppdateringsbarrieren; differanselegginga må validerast mot `expected_phys_table_id` og `expected_refresh_epoch`.
- `ViewShape`, `action_for`: vurdere om spørsja kan vedast inkrementelt; filtrering og projeksjon på éin tabell, avgrensa primær-/sekundærnøkkelinnsjøv og `COUNT`/`SUM`/`AVG` gir `Delta`, annars fell ein tilbake til full omlegging.
- `ivm_lease_key`: lei for inkrementelt vedhald ligg i `SYS_IVM_LEASE`, nøkkelen er sammensett av organisasjon, database og visning.
- `acquire`, `renew`, `mark_applied`, `release`: handtere lei med samanlikn-og-skriv; `acquire` avvísar null-eigar-sentinel (returer `22023`), utgonge lei overtekst med høgare epoch, og gamle skribentar blir sperra ved neste skrift.

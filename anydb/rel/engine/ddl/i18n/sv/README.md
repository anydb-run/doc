# anydb_ddl

anydb:s online DDL- och materialiserade vy-uppdateringslager.

`DdlJob` fördelas via `hash64(org_id)` till flera shardar i `SYS_DDL_JOB`; olika organisationers `CREATE`, `ALTER` och `DROP` använder var sin nyckel – utan globala lås och utan hetpunktrader.

`TRUNCATE` och `DROP TABLE` byter i en enda katalogtransaktion ut fysiktabellnummer eller scope, tar bort tabellbeskrivningen och skriver de gamla rad- samt alla indexintervall till GC-kön. Intervallförstöring drivs av respektive keyspace:s `GcCoordinator`: `unsafe_destroy_range` anropas först när både PD API v2:s GC-säkerhetspunkt och tjänstens säkerhetspunkt har passerat `drop_ts`, varför klientlatensen är oberoende av tabellstorlek.

`CREATE INDEX` drivs genom fyra faser `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`: från `WriteOnly` underhålls indexet av nya skrifter, under `WriteReorg` backfills befintliga rader i begränsade transaktioner, endast `Public` är synligt för optimeraren, och varje fasens förlopp skrivs till `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <konstant>` uppdaterar endast `ColumnMeta::default_val` och ökar `table_version`; lässidan fyller i kolumnen med standardvärdet utan skanning. Volatila standardvärden som `random()` och sekvenser backfills i begränsade partier.

`ALTER TABLE` skriver om endast katalogbeskrivningen och OID-mappningen; att ändra fysiktabellnummer eller scope är förbjudet – för att byta fysisk identitet krävs `TRUNCATE`.

Mode A-tabeller med delade regioner använder `StaleRead(target_ts)` med transaktionsbaserad diffåterskrivning utan att frysa regionen; endast exklusive fysiktabeller anropar regionnivå-flashback när administratör har gett åtkomst och `target_ts >= gc_safe_point`.

Materialiserade vyer stödjer atomär tabellbytning vid fullständig uppdatering samt parallell uppdatering baserad på unika nycklar med yttre joiner. Parallell uppdatering läser snapshots från båda sidor paginerat via unika nycklar, återskriver minimidifferensen i begränsade transaktioner och läser aldrig en hel snapshot till minnet. CDC-incrementell underhåll accepterar endast algebraiskt underhållbara forfrågningar och använder `SYS_IVM_LEASE` enskrivare-lease för att omgärda flernodsuppdateringar.

Alla katalogskrivningar återskrivs i samma transaktion som sin `commit_ts`; strukturomvandringar och DML som CDC observerar är exakt ordnade efter återskrivningsföljd.

## Användning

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
  // Samma organisations DDL är seriellt; andra shardar påverkas inte.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Gränssnitt

### Shardkö

- `DdlQueue::new`, `shard_of`: hashar organisationen till en fast shard.
- `DdlQueue::submit`, `next`, `pending`, `complete`: skriver, läser och tar bort uppgifter i en shard.
- `DdlQueue::try_lease`: uthyr en enskild shard; olika shardar kan vara uthyrda samtidigt.

### Tabellåterbyggnad och återvinning

- `DdlExecutor::truncate_table`: Mode B tilldelar nytt fysiktabellnummer, Mode A flyttar scopen; returnerar GC-uppgiften som motsvarar de gamla intervallen.
- `DdlExecutor::drop_table`: tar bort tabellbeskrivningen och OID-mappningen samt registrerar alla intervall.
- `DdlExecutor::alter_table`: ökar tabellversionen och skriver atomärt om beskrivningen och OID-mappningen; fysiska identitetsändringar avslås.
- `DdlExecutor::create_index`: bygger index online och returnerar slutgiltig beskrivning, antal backfillade rader, `job_id` samt shard; vid fel markeras uppgiften som `Failed`, och återskrivna faser kan återupptas utifrån detta.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP` och `TRUNCATE` nollställer den logiska byteräknaren för respektive tabell vid återskrivning; biljningsfunktionen behövä inte vänta på driftrekoncilation.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: raderar intervall först när säkerhetspunkten har passerat `drop_ts`.
- `GcQueue::acquire_lease`: förvärvar eller förlänger lease via compare-and-write på katalograden; vid konkurrens lyckas endast en kärna, ogiltiga leases omgärdas med högre `lease_epoch`.
- `prefix_next`, `table_range`: överflödesfria intervalls övre gränser; vid `i64::MAX` avslutas med `b'u'`.

### Kolumner och återställning

- `DdlExecutor::add_column`: konstanta standardvärden skrivs direkt till katalogen; volatila standardvärden returnerar en `BackfillJob`.
- `DdlExecutor::run_backfill`: delar upp skanningar i steg utifrån lokal regioncache, skriver om befintliga rader i partier; anropen bär `not_fill_cache` och `internal_ddl` som källa, vid skrivkonflikt krymps partiet och försöker igen, mellan iterationer lämnas schemaläggningen samarbetsvis, och helheten begränsas av `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: `StaleRead`-skanning med diffåterskrivning; rader samt alla sekundära index återställs i en och samma transaktion, regionen fryses inte.
- `DdlExecutor::flashback_isolated`: verifierar administratöråtkomst och säkerhetspunkt innan anrop av `RegionFlashbackHook`.
- `load_table`: läser senaste tabellbeskrivningen via katalogobjektets nyckel.

### Materialiserade vyer och incrementell underhåll

- `MatView`: vy-identitet, namn, synlig fysiktabell, monotont uppdateringsalgebra, fylltstatus samt lista över kandidata unika index; `MatView::new` skapar en fyllt vy, `MatView::new_without_data` skapar en ofyllt vy.
- `UniqueIndex`, `UniqueIndexSpec`: beskrivning av unika index krävt för parallell uppdatering; endast giltiga, icke-partialla, icke-fördröjda och icke-expressionsbaserade enkla kolumnindex kan användas för diffmatchning.
- `validate_concurrent`: avslår parallell uppdatering av ofyllda vyer eller utan lämpligt unikt index; returnerar `55000`.
- `refresh_full`: byter atomärt `phys_table_id`, överlåter den gamla tabellens intervall till `DestroyHost` för fördröjd återvinning och flyttar fram uppdateringsalgebran.
- `refresh_concurrently`: Läser nya och gamla ögonblicksbilder sidvisat enligt unik nyckel och committar den minsta skillnaden inom en begränsad transaktion; `begin_refresh` reserverar först en uppdateringsbarriär per vy, och en andra samtidiga uppdatering får direkt `RefreshEpochChanged`; vid misslyckande mitt i frigörs barriären och vyn markeras för fullständig omladdning, så att den synliga tabellen inte fastnar i ett omarkerat, delvis uppdaterat tillstånd.
- `MatViewHost`: Värdrollen för tabellbyte, delad lästidsstämpel, sidvisad skanning av ögonblicksbilder, tillämpning av skillnader inom en enda transaktion samt reservation och frigöring av uppdateringsbarriärer vid misslyckande; vid tillämpning av skillnader måste `expected_phys_table_id` och `expected_refresh_epoch` verifieras.
- `ViewShape`, `action_for`: Avgör om en fråga kan underhållas inkrementellt; filtration och projektion över en enstaka tabell, begränsad innerjoin mellan primär- och främmande nycklar samt `COUNT`/`SUM`/`AVG` genererar en `Delta`, i övriga fall återgår man till fullständig uppdatering.
- `ivm_lease_key`: Hyran för inkrementellt underhåll finns i `SYS_IVM_LEASE`, och nyckeln består av organisation, databas och vy.
- `acquire`, `renew`, `mark_applied`, `release`: Upprätthåller hyran med jämför-och-skriv-operationer; `acquire` nekar sentinel för nollägare (returnerar `22023`), en utgången hyra övertas med en högre epoch, och den gamla skrivaren blockeras vid nästa skrivning.

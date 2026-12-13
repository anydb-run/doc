# anydb_autoid

anydb's adaptiv allokering af auto-increment-ID'er og vindue med begrænset hukommelse.

Hver sekvens bevarer et interval af udleverede ID'er i hukommelsen, så almindelige indsætninger ikke længere adspørger TiKV; først når vinduet er udbrugt, bruges én betinget opdatering til at hente næste interval. Trinlængden starter på 8, fordobles hvis den er udbrugt inden for 1 minut, og trækkes tilbage efter faktisk forbrug ved inaktiv tidsudløb, så bulk-indsætninger holder RPC'erne nede, og huller efter genstart eller udstødelse holdes minimale.

Vinduer gemmes i en LRU med fast kapacitet, hvor der pr. kernel maksimalt kan bo `65536` sekvenser, så en stigning i antallet af lejere ikke øger stak-hukommelsen.

## Brug

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Ved konfliktsprøgn af den sidste ubrugte ID genbruges pladsen på stedet, uden at efterlade huller.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // En multi-række INSERT henter et sammenhængende interval med ét enkelt kald.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` overføres af kalleren, så tests kan styre TTL-grænser præcist; produktionsmiljøet bruger en monotont millisekundur.

## Grænseflade

### Vinduer og trinlængder

- `AutoIdKey`: Konstrukeres med `AutoIdKey::system(kind, tenant_id, db_id)` eller `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`; sekvenser for kolonner koder et 31-bits tabelnummer og et 32-bits kolonnenummer ind i `seq_id`, mens systemidentifikatorområdet markeres med den højest bit. `from_raw(tenant_id, db_id, seq_id)` genopbygger den samme nøgle ud fra den trespild, der udlæses fra `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` svarer til SQL-sekvenser; `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` svarer til klusterets globale identifikatorområder.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Ved koldstart `step = 8`; hvis vinduet udbruges inden for TTL, sættes `step = (step * 2).min(max_step)`.
- Kassér de resterende ID'er, når TTL er udløbet, men vinduet ikke er udtømt: uforbrugte eller inaktive i mere end to TTL'er nulstilles til 8; hvis mere end halvdelen er forbrugt, bevares det oprindelige skridt for at undgå svingninger nær tærsklen; ellers reduceres et niveau ifølge `used.next_power_of_two()`.
- Ved hver henting begrænses værdien med `type_max - current`, så den aldrig overstiger kolonnens typegrænse; ved faktisk udtømning returneres `AutoIdErr::Overflow` med SQLSTATE `22003`.

### Afgrænset cache

- `BoundedAutoIdCache`: `hio_slab::Slab`-pladser, en invasiv `u32`-dobbeltkoblet liste og `ihash::HashMap`-indeks; träff, indsættelse og udkastning er alle O(1).
- Registrer `hio::try_register_reclaim`, som reducerer til halvdelen af kapaciteten ved hukommelsespress; `reclaim(target_cnt)` tillader aktiv reduktion.
- `sweep_expired(now_ms)` rydder inaktive vinduer; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` bruges til at ugyldiggøre ved DROP og fjern-DDL, mens `clear()` tømmer hele cachen.
- Samtidig allokering af den samme populære nøgle slås sammen til én lager-RPC via lokal `SingleFlight`, så ventende tråde deler det nye vindue.

### Batch og livscyklus

- `alloc_batch(key, kind, count, now_ms)`: Hvis cachen har tilstrækkelig restkapacitet, deles den direkte; ellers hentes ét enkelt parti ifølge `step.max(count.next_power_of_two()).max(count)`, hvilket sikrer et sammenhængende og strengt voksende interval. Ved utilstrækkelig typekapacitet returneres `Overflow`, mens de tilbageværende ID'er i cachen bevares til allokering af enkelte rækker.
- `try_rollback_last(key, allocated_id)`: Trækker `next` kun tilbage, hvis ID'et stadig er den sidste leverede værdi i det lokale vindue, beregnet til genforsøg med `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: Fremrykker lagerets vandstand monoton og synkroniserer det lokale vindue med den returnerede vandstand; efter eksplicitte `INSERT`, `setval` eller `RESTART` opstår der ingen kollisioner. Enden af det lokale vindue hæves synkront til vandstanden, og når typegrænsen nås, udsendes der ikke længere unødvendige lagerforespørgsler.

### Lager

- Nøglen er `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: Læser først og skriver derefter på `SYS_AUTOID` med samme `start_ts`; manglende rækker bruger `Assertion::NotExist`, eksisterende rækker bruger `Assertion::Exist`. Ved konflikter genforsøges med afgrænset jitter på 1–16 millisekunder, op til 16 runder; ved udtømning returneres `40001`.
- `AutoIdStore::fetch_add_budget`: Overfører kaldesidens `TimeoutBudget` til læsning, forudskrivning og fastlæggelse; tidsgrænsen kontrolleres før hver runde, og ved overskridelse returneres `57014`.
- `MemAutoIdStore`: Entrådet hukommelsesimplementering til test og enkeltmaskinskørsel; `pause_next_fetch()` er en deterministisk testkrog, som kun hukommelsesimplementeringen eksponerer.
- `SysIdAllocator`: Bygger på samme adaptive vinduescache og tilbyder allokering af tabeller, skemaer, visninger, sekvenser, OID'er, rækkenumre, GIN-dokumentnumre, GC-opgavenumre og DDL-jobnumre; alle tilstandsfriske noder deler den samme vandstandsrekord.

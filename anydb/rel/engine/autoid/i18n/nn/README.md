# anydb_autoid

Adaptiv ID-tildeling med sjølvaukande verdiar og avgrensa minnevindauge i anydb.

Kvar sekvens held ei mengd allereie tildelte ID-ar i minnet, og vanlege innsetjingar treng ikkje lenger kontakte TiKV; først når vindauget er tomt, blir det brukt eitt vilkårleg oppdateringsforsøk til å hente neste mengd. Steglengda startar på 8; dersom vindauget blir tomt innan eitt minutt, blir ho dobla. Etter inaktivitetstidsavbrot blir ho skrumpa ned etter faktisk forbruk, slik at batch-innsetjingar held RPC-antalet lågt og tomrom etter omstart eller fordriving blir reduserte kraftig.

Vindauga blir lagra i ein LRU med fast kapasitet; eitt kjerne kan ha høgst `65536` sekvensar samstundes, så vekst i talet på organisasjonar aukar ikkje heap-minnebruken.

## Bruk

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Når ein prøver på nytt med den siste ikkje-forbrukte ID-en etter ein konflikt, blir han teken tilbake på staden utan å etterlate tomrom.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Fleire radar i éin INSERT hentar eitt samanhengande intervall om gongen.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` blir overlevert av kallaren; i testar kan ein styre TTL-grensene nøyaktig, medan ein i produksjonsmiljø bruker ein monoton millisekundklokke.

## Grensesnitt

### Vindauge og steglengder

- `AutoIdKey`: blir konstruert med `AutoIdKey::system(kind, org_id, db_id)` eller `AutoIdKey::column(org_id, db_id, table_id, col_id)`; kolonnesekvensar kodar 31-bits tabellnummer og 32-bits kolonnenummer inn i `seq_id`, medan systemidentifikatorfeltet blir markert med det høgaste bitet. `from_raw(org_id, db_id, seq_id)` byggjer opp den same nøkkelen på nytt frå trippelen som er løyst ut frå `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` svarar til SQL-sekvensar; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask` og `DdlJob` svarar til globale identifikatorfelt i klyngja.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Ved kaldstart er `step = 8`; dersom vindauget blir tømt innan TTL-en, blir `step = (step * 2).min(max_step)`.
- Når TTL-en er gått ut, men vindauget ikkje er tømt, blir dei attverande ID-ane kasta: ID-ar som ikkje er brukte, eller som har vore ledige i meir enn to TTL-ar, blir sette tilbake til 8; dersom meir enn halvparten er brukte, blir steglengda halden uendra for å unngå svingingar nær terskelen; elles blir ho redusert med eitt nivå etter `used.next_power_of_two()`.
- Kvar gong ein ID blir henta, blir han avgrensa etter `type_max - current` og går aldri over øvre grense for kolonnetypen; når typen verkeleg er uttømd, blir `AutoIdErr::Overflow` returnert, med SQLSTATE `22003`.

### Avgrensa hurtiglagring

- `BoundedAutoIdCache`: `hio_slab::Slab`-spor, invasiv dobbeltlenkja liste med `u32` og `ihash::HashMap`-indeks; treff, innsetting og kasting er alle O(1).
- Registrerer `hio::try_register_reclaim`, som reduserer til halv kapasitet ved minnetrykk; `reclaim(target_cnt)` kan utføre aktiv nedskjering.
- `sweep_expired(now_ms)` ryddar ledige vindauge; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` blir brukte til ugyldiggjering ved DROP og ekstern DDL, medan `clear()` tømmer heile hurtiglagringa.
- Samtidige tildelingar for same varme nøkkel blir slått saman av den lokale `SingleFlight`-mekanismen til éin lagrings-RPC, og dei ventande deler det nye vindauget.

### Parti og livssyklus

- `alloc_batch(key, kind, count, now_ms)`: når det er nok plass att i hurtiglagringa, blir tildelinga delt direkte; elles blir det henta éin gong etter `step.max(count.next_power_of_two()).max(count)`, slik at det returnerte intervallet er samanhengande og strengt aukande; dersom det ikkje er nok plass att i typen, blir `Overflow` returnert, og dei attverande ID-ane i hurtiglagringa blir haldne att for tildeling av éi rad.
- `try_rollback_last(key, allocated_id)`: berre dersom denne ID-en framleis er den siste leverte verdien i det lokale vindauget, blir `next` rulla tilbake, slik at han kan brukast ved nye forsøk med `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: flyttar lagringsnivået monotont framover og synkroniserer det lokale vindauget med det returnerte nivået; etter eksplisitt `INSERT`, `setval` eller `RESTART` oppstår det ingen kollisjonar. Den lokale enden av vindauget blir heva samstundes til lagringsnivået, og når øvre grense for typen er nådd, blir det ikkje sendt fleire unødige lagringsforespurnader.

### Lagring

- Nøkkelen er `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: på `SYS_AUTOID` les han først og skriv deretter med same `start_ts`; manglande rader brukar `Assertion::NotExist`, medan eksisterande rader brukar `Assertion::Exist`; etter konflikt blir det prøvd på nytt med avgrensa jitter på 1–16 millisekund, i høgst 16 rundar, og når forsøka er brukte opp, blir `40001` returnert.
- `AutoIdStore::fetch_add_budget`: sender `TimeoutBudget` for setninga til kallaren vidare til lesing, førehandsskriving og innsending, og kontrollerer tidsfristen før kvar runde; ved tidsoverskriding blir `57014` returnert.
- `MemAutoIdStore`: eintråda minneimplementering for testing og køyring på éin maskin; `pause_next_fetch()` er ein deterministisk testkrok som berre er tilgjengeleg i minneimplementeringa.
- `SysIdAllocator`: tilbyr tildeling av tabell-, skjema-, visnings-, sekvens-, OID-, radnummer-, GIN-dokument-, GC-oppgåve- og DDL-jobbnummer over same adaptive vindauge- og hurtiglagringsløysing; alle tilstandsfrie nodar deler same lagringsnivårad.

# anydb_autoid

Tilpasset tildeling av selvøkende ID-er i anydb med et begrenset minnevindue.

Hver sekvens holder et segment med allerede tilskrevne ID-er i minnet, slik at vanlige innsettinger ikke lenger behøver å kontakte TiKV. Først når vinduet er tomt, hentes neste segment med én betinget oppdatering. Trinnstørrelsen starter på 8, dobles dersom vinduet tømmes innen ett minutt, og reduseres etter inaktivitetstid i samsvar med faktisk forbruk. Dette sikrer at masseinnsettinger krever få RPC-er, samtidig som hull etter omstart eller utkastelse holdes svært små.

Vinduene lagres i en LRU med fast kapasitet. Hver kjerne kan ha opptil `65536` sekvenser stående, slik at økende antall leietakere ikke øker heap-minnebruken.

## Bruk

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Ved gjenforsøk på grunn av konflikt gjenbrukes den siste ikke-forbrukte ID-en på stedet, slik at det ikke blir igjen hull.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // En INSERT med flere rader henter ett sammenhengende intervall i én operasjon.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` overføres av anropende kode, slik at tester kan kontrollere TTL

## Grensesnitt

### Vinduer og steglengde

- `AutoIdKey`: Konstrueres av `AutoIdKey::system(kind, tenant_id, db_id)` eller `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`; kolonnesekvensen koder 31-biters tabellnummer og 32-biters kolonnummer inn i `seq_id`, og systemidentifikatorfeltet markeres med det høyeste bitet. `from_raw(tenant_id, db_id, seq_id)` rekonstruerer samme nøkkel fra trippelen hentet fra `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` svarer til SQL-sekvenser; `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` svarer til globale identifikatorfelt i klyngen.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Ved kaldstart er `step = 8`; hvis vinduet tomes innenfor TTL, settes `step = (step * 2).min(max_step)`.
- Når TTL har gått ut men vinduet ikke er tomt, forkastes gjenværende ID-er: ubrukte eller inaktive over to TTL tilbakestilles til 8; hvis mer enn halvparten er brukt, beholdes den opprinnelige steglengden for å unngå svingninger ved terskelen; ellers reduseres steglengden ett nivå via `used.next_power_of_two()`.
- Hver henting begrenses til `type_max - current` og overskrider aldri øvre grense for kolonnetypen; ved faktisk uttømming returneres `AutoIdErr::Overflow` med SQLSTATE `22003`.

### Begrenset hurtigbuffer

- `BoundedAutoIdCache`: `hio_slab::Slab`-blokker, invasiv dobbeltlenket liste over `u32` og `ihash::HashMap`-indeks; treff, innsetting og utskifting er alle O(1).
- Registrerer `hio::try_register_reclaim` for å redusere til halve kapasiteten ved minnetrykk; `reclaim(target_cnt)` kan redusere aktivt.
- `sweep_expired(now_ms)` rydder inaktive vinduer; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` brukes til ugyldiggjøring ved DROP og ekstern DDL, mens `clear()` tømmer hele hurtigbufferen.
- Samtidig tildeling av samme varme nøkkel slås lokalt sammen via `SingleFlight` til én lagrings-RPC, og ventende deler det nye vinduet.

### Batch og livssyklus

- `alloc_batch(key, kind, count, now_ms)`: Hvis hurtigbufferen har nok, kuttes direkte; ellers hentes én gang basert på `step.max(count.next_power_of_two()).max(count)`, slik at det returnerte intervallet er sammenhengende og strengt voksende; hvis typen har for lite igjen, returneres `Overflow`, mens gjenværende ID-er i hurtigbufferen beholdes for enkelttildeling.
- `try_rollback_last(key, allocated_id)`: Tilbakestiller bare `next` dersom ID-en fortsatt er den siste leverte verdien i det lokale vinduet, tilgjengelig for gjenforsøk ved `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: Flytter lagringsnivået monotont fremover og synkroniserer det lokale vinduet med det returnerte nivået; etter eksplisitt `INSERT`, `setval` eller `RESTART` oppstår ingen kollisjon. Enden av det lokale vinduet heves synkront til nivået, og når typens øvre grense nås, sendes det ikke lenger unødvendige lagringsforespørsler.

### Lagring

- Nøkkelen er `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: På `SYS_AUTOID` utføres først lesing og deretter skriving med samme `start_ts`; manglende rader bruker `Assertion::NotExist`, eksisterende rader bruker `Assertion::Exist`. Ved konflikt ventes det med begrenset tilfeldighet på 1–16 millisekunder før gjenforsøk, opptil 16 runder; ved uttømming returneres `40001`.
- `AutoIdStore::fetch_add_budget`: Sender kallerens setnings `TimeoutBudget` inn i lesing, forhåndsskriving og committing; tidsfristen sjekkes før hver runde, og ved utløp returneres `57014`.
- `MemAutoIdStore`: Entrådet minneimplementering for testing og enkeltmaskinkjøring; `pause_next_fetch()` er en deterministisk testkrok som kun er tilgjengelig i minneimplementeringen.
- `SysIdAllocator`: Tilbyr tildeling av tabell-, skjema-, visning-, sekvens-, OID-, rad-, GIN-dokument-, GC-oppgave- og DDL-jobb-ID-er over samme adaptive vinduhurtigbuffer; alle statiløse noder deler samme lagringsnivåpost.

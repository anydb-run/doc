# anydb_autoid

anydb adaptīvā pašpieaugošo ID piešķiršana un ierobežota atmiņas loga izmantošana.

Katrai secībai atmiņā tiek saglabāts jau piešķirto ID diapazons, tāpēc parastās ievietošanas darbības vairs nesasniedz TiKV; nākamo diapazonu iegūst ar vienu nosacījuma atjaunināšanu tikai tad, kad logs ir izsmelts. Sākuma solis ir 8; ja tas tiek izsmelts 1 minūtes laikā, solis tiek divkāršots, bet pēc bezdarbības laika pārsniegšanas tas tiek samazināts atbilstoši faktiskajam lietojumam. Tādējādi masveida ievietošana saglabā nelielu RPC skaitu, bet pēc restarta vai izspiešanas radušās tukšās vietas tiek samazinātas līdz minimumam.

Logi tiek glabāti fiksēta tilpuma LRU struktūrā, un katrā kodolā vienlaikus var atrasties ne vairāk kā `65536` secības, tādēļ organizāciju skaita pieaugums nepalielina kaudzes atmiņas patēriņu.

## Izmantošana

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Atkārtota mēģinājuma gadījumā neizmantoto pēdējo ID atgūst tajā pašā vietā, neatstājot tukšas vietas.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Daudzrindu INSERT vienā reizē iegūst nepārtrauktu diapazonu.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` norāda izsaukējs, tādēļ testos var precīzi kontrolēt TTL robežas; ražošanas vidē tiek izmantots monotons milisekundu pulkstenis.

## Interfeiss

### Logi un soļi

- `AutoIdKey`: tiek konstruēts ar `AutoIdKey::system(kind, org_id, db_id)` vai `AutoIdKey::column(org_id, db_id, table_id, col_id)`; kolonnas secībā 31 bitu tabulas numurs un 32 bitu kolonnas numurs tiek kodēti `seq_id`, bet sistēmas identifikatora laukam tiek izmantots augstākais bits. `from_raw(org_id, db_id, seq_id)` no `SYS_AUTOID` izdabūtajām trim vērtībām atjauno to pašu atslēgu.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` atbilst SQL secībām; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` atbilst klastera globālajiem identifikatoru laukiem.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Sākotnējā palaišanā `step = 8`; ja logs tiek izsmelts TTL laikā, `step = (step * 2).min(max_step)`.
- Ja TTL ir beidzies, bet logs vēl nav izsmelts, atlikušie ID tiek atmesti: neizmantotas vai bezdarbīgas secības pēc diviem TTL tiek atiestatītas uz 8; ja vairāk nekā puse ID ir izmantota, solis tiek saglabāts, lai izvairītos no svārstībām ap slieksni; citādi solis tiek samazināts par vienu pakāpi, izmantojot `used.next_power_of_two()`.
- Katra piešķiršana tiek ierobežota ar `type_max - current`, tāpēc tā nekad nepārsniedz kolonnas tipa maksimālo vērtību; pēc patiešām izsmeltas vērtības tiek atgriezts `AutoIdErr::Overflow` ar SQLSTATE `22003`.

### Ierobežots kešatmiņas krājums

- `BoundedAutoIdCache`: `hio_slab::Slab` slāņi, intruzīva divvirzienu saraksta struktūra ar `u32` elementiem un `ihash::HashMap` indekss; trāpījums, ievietošana un izspiešana katrā gadījumā darbojas O(1).
- Reģistrēts `hio::try_register_reclaim`, kas atmiņas spiediena gadījumā samazina tilpumu līdz pusei; `reclaim(target_cnt)` ļauj aktīvi samazināt tilpumu.
- `sweep_expired(now_ms)` notīra bezdarbīgos logus; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` tiek izmantoti DROP un attālinātas DDL darbības invalidēšanai, bet `clear()` iztīra visu kešatmiņu.
- Vienas un tās pašas karstās atslēgas paralēlās piešķiršanas tiek apvienotas vietējā `SingleFlight` vienā glabāšanas RPC, un gaidītāji kopīgi izmanto jauno logu.

### Masveida piešķiršana un dzīvescikls

- `alloc_batch(key, kind, count, now_ms)`: ja kešatmiņā ir pietiekami daudz atlikumu, diapazons tiek sadalīts tieši; ja to nav, vienā reizē tiek iegūts diapazons ar `step.max(count.next_power_of_two()).max(count)`, nodrošinot nepārtrauktu un stingri augošu atgriežamo diapazonu; ja tipa atlikums nepietiek, tiek atgriezts `Overflow`, bet kešatmiņā saglabātie atlikušie ID tiek atstāti vienas rindas piešķiršanai.
- `try_rollback_last(key, allocated_id)`: atceļ `next` tikai tad, ja šis ID joprojām ir pēdējā vietējam logam piegādātā vērtība; paredzēts `ON CONFLICT` atkārtotiem mēģinājumiem.
- `rebase(key, kind, min_next_val, now_ms)`: monotoni paaugstina glabāšanas ūdens līmeni un ar atgriezto līmeni sinhronizē vietējo logu; pēc skaidras `INSERT`, `setval` vai `RESTART` darbības sadursmes nerodas. Vietējā loga beigas tiek paaugstinātas līdz ūdens līmenim, un pēc tipa maksimālās vērtības sasniegšanas vairs netiek izdarīti bezjēdzīgi glabāšanas pieprasījumi.

### Glabāšana

- Atslēga ir `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: `SYS_AUTOID` ierakstā ar to pašu `start_ts` vispirms veic lasīšanu un pēc tam — rakstīšanu; ja rinda nepastāv, tiek izmantots `Assertion::NotExist`, bet, ja tā pastāv, — `Assertion::Exist`; pēc konflikta mēģinājumi tiek atkārtoti ar 1–16 milisekundes ierobežotu nejaušu nobīdi, ne vairāk kā 16 reizes; pēc visu mēģinājumu izsmelšanas tiek atgriezts `40001`.
- `AutoIdStore::fetch_add_budget`: izsaukēja instrukcijas `TimeoutBudget` tiek nodota lasīšanai, priekšrakstīšanai un fiksēšanai; pirms katras kārtas tiek pārbaudīts termiņš, un tā pārsniegšanas gadījumā tiek atgriezts `57014`.
- `MemAutoIdStore`: viena pavediena atmiņas implementācija testēšanai un darbībai vienā mašīnā; `pause_next_fetch()` ir deterministisks testa āķis, ko nodrošina tikai atmiņas implementācija.
- `SysIdAllocator`: izmantojot vienu un to pašu adaptīvā loga kešatmiņu, piešķir tabulu, shēmu, skatījumu, secību, OID, rindu numuru, GIN dokumenta numuru, GC uzdevuma numuru un DDL darba numuru; visi bezstāvokļa mezgli kopīgi izmanto vienu un to pašu ūdens līmeņa rindu.

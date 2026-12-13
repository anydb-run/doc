# anydb_autoid

„anydb" adaptivaus automatinio didinimo ID skyrimas ir riboto dydžio atminties langas.

Kiekviena seka atmintyje išlaiko jau gautų ID intervalą, todėl įprasti įterpimai nebesikreipia į TiKV; tik išsenkant langui viena sąlygine atnaujintine operacija gaunamas kitas intervalas. Žingsnis pradedamas nuo 8; jei per 1 minutę jis išsenka, padvigubinamas, o pasibaigus neaktyvumo limitui mažinamas pagal faktinį naudojimą – taip masiniai įterpimai išlieka su mažu RPC skaičiumi, o po per paleidimo ar išstūmimo atsiradusios spragos tampa labai mažos.

Langai saugomi fiksuoto talpos LRU struktūroje; viename branduolyje vienu metu gali būti ne daugiau kaip `65536` sekų, todėl didėjantis nuomininkų skaičius nedidina krūtinės atminties naudojimo.

## Naudojimas

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Konfliktui kartojant nepanaudotą paskutinį ID, atgaunamas vietoje, nepaliekant spragos.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Įterpiant kelias eilutes vienu kartu gaunamas vientisas intervalas.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` perduodamas kvičiamojo; testuojant galima tiksliai valdyti TTL ribas, o gamybos aplinkoje naudojamas monotoniškas milisekundžių laikrodis.

## Sąsajos

### Langas ir žingsnis

- `AutoIdKey`: sukuriamas naudojant `AutoIdKey::system(kind, tenant_id, db_id)` arba `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`; stulpelio sekose 31 bitas lentelės numerio ir 32 bitai stulpelio numerio koduojami į `seq_id`, o sistemos identifikatoriaus srityje žymima vyriausuoju bitu. `from_raw(tenant_id, db_id, seq_id)` iš `SYS_AUTOID` išskaidytos triadės atkuria tą patį raktą.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` atitinka SQL sekas; `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` atitinka viso klasterio globalius identifikatorius.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Pradinio paleidimo metu `step = 8`; jei langas išsenka per TTL laikotarpį, `step = (step * 2).min(max_step)`.
- Pasibaigus TTL, bet dar neišsenkant langui, likę ID atmetami: nepanaudoti arba neaktyvūs ilgiau nei du TTL laikotarpiai grąžinami į 8; jei panaudota daugiau nei pusė, žingsnis išlaikomas, kad išvengtumėte svyravimų ties riba; kitu atveju mažinamas vienu lygiu pagal `used.next_power_of_two()`.
- Kiekvieną kartą gaunant reikšmė apribojama pagal `type_max - current` ir jokiu atveju neviršija stulpelio tipo viršutinės ribos; reikšmei iš tiesų išsenkant grąžinama `AutoIdErr::Overflow`, o SQLSTATE yra `22003`.

### Ribota talpykla

- `BoundedAutoIdCache`: `hio_slab::Slab` lizdai, invazinė dvigubai susieta `u32` sąrašo struktūra ir `ihash::HashMap` indeksas; pataikymas, įterpimas ir pašalinimas atliekami O(1) laiku.
- Registruojamas `hio::try_register_reclaim`, kad esant atminties apkrovai talpykla sumažintų savo talpą iki pusės; `reclaim(target_cnt)` leidžia ją sumažinti aktyviai.
- `sweep_expired(now_ms)` išvalo neaktyvius langus; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` naudojami atliekant DROP ir nutraukiant nuotolinius DDL veiksmus, o `clear()` išvalo visą talpyklą.
- Tų pačių dažnai naudojamų raktų lygiagretus skyrimas sujungiamas vietiniu `SingleFlight` į vieną saugyklos RPC, o laukiantys dalijasi nauju langu.

### Masinis skyrimas ir gyvavimo ciklas

- `alloc_batch(key, kind, count, now_ms)`: jei talpykloje pakanka likučių, jie tiesiogiai suskaidomi; nepakanka – vienu kartu gaunamas intervalas pagal `step.max(count.next_power_of_two()).max(count)`, užtikrinant vientisą ir griežtai didėjančią seką; jei tipo likutis nepakankamas, grąžinama `Overflow`, o talpykloje likę ID išsaugomi vienos eilutės skyrimui.
- `try_rollback_last(key, allocated_id)`: jei šis ID vis dar yra paskutinė vietiniame lange pristatyta reikšmė, atšaukiamas `next`, naudojant `ON CONFLICT` kartojimui.
- `rebase(key, kind, min_next_val, now_ms)`: monotoniškai padidina saugyklos žymę ir sinchronizuoja vietinį langą su grąžinta žyma; po aiškaus `INSERT`, `setval` ar `RESTART` konfliktų nekyla. Vietinio lango galas pakeliamas iki žymės, o pasiekus tipo viršutinę ribą beprasmiški saugyklos užklausimai nebesiunčiami.

### Saugykla

- Raktas yra `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: naudojant `SYS_AUTOID` su tuo pačiu `start_ts` pirmiausia atliekamas skaitymas, o tada – rašymas; trūkstamai eilei naudojama `Assertion::NotExist`, o esamai – `Assertion::Exist`. Susidarius konfliktui kartojama su 1–16 ms ribotu atsitiktiniu delsos laiku, ne daugiau kaip 16 kartų; bandymams išsenkant grąžinama `40001`.
- `AutoIdStore::fetch_add_budget`: kvičiamojo operacijos `TimeoutBudget` perduodami skaitymui, išankstiniam rašymui ir fiksavimui; prieš kiekvieną bandymą tikrinamas galutinis terminas, o jam pasibaigus grąžinama `57014`.
- `MemAutoIdStore`: viengijinis atminties implementavimas, skirtas testavimui ir veikimui viename mazge; `pause_next_fetch()` – deterministinis testavimo kabliukas, pateikiamas tik atminties implementavime.
- `SysIdAllocator`: remdamasis ta pačia adaptyvia lango talpykla, skyria lentelių, schemų, vaizdų, sekų, OID, eilučių numerių, GIN dokumentų numerių, GC užduočių ir DDL darbų numerius; visi be būsenos mazgai dalijasi ta pačia žymės eile.

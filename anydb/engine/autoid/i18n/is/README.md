# anydb_autoid

Aðlögunarhæf úthlutun sjálfvaxandi ID í anydb með takmarkuðum minnisgluggum.

Hver röð varðveitir í minni bil þegar úthlutaðra ID. Venjulegar innfæðingar ná þá ekki lengur til TiKV; aðeins þegar glugginn er tæmdur er ein skilyrðbundin uppfærsla notuð til að sækja næsta bil. Skrefstærðin byrjar á 8; ef glugginn tæmist innan 1 mínútu er hún tvöfölduð. Eftir hlé yfir tímamarkið er hún lækkuð í samræmi við raunverulega notkun. Þannig haldast fáir RPC við hópinnfæðingar og holur eftir endurræsingu eða útrýmingu verða lágmark.

Gluggarnir eru geymdir í LRU-safni með föstu rúmmáli; hver kjarni getur haldið að hámarki `65536` röðum virkum, þannig að vöxtur fjölda leigjenda eykur ekki notkun steyplaminnis.

## Notkun

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Við endurraun vegna áreksturs er síðasta ónotaða ID endurheimt á staðnum svo engar holur verði eftir.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Fjölaröðar INSERT sækir eitt samfellt bil í einu.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` er sent inn af kallandanum; í prófunum er hægt að stjórna TTL-mörkum nákvæmlega. Í framleiðslu er notaður einhalla millisekúnduklukkan.

## Viðmót

### Gluggar og skrefstærð

- `AutoIdKey`: Smíðað með `AutoIdKey::system(kind, tenant_id, db_id)` eða `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`. Í dálkraðgildum eru 31 bitur af töflunúmeri og 32 bitur af dálknúmeri kóðuð í `seq_id`, en efsti bitinn í auðkennisfæri kerfisins er notaður sem merki. `from_raw(tenant_id, db_id, seq_id)` endurskapar sama lykil úr þremur hlutum sem leystir eru úr `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` samsvara SQL-raðgildum; `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` samsvara alhliða auðkennisfærum klustersins.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Við kalda ræsingu er `step = 8`; ef glugginn tæmist innan TTL-tímans verður `step = (step * 2).min(max_step)`.
- Ef TTL rann út en glugginn er ekki tæmdur eru eftirstandandi ID hafnað: ónotað eða óvirkt ID endurstillist í 8 eftir tvö TTL; ef meira en helmingur hefur verið notaður er skrefstærðin haldin óbreytt til að koma í veg fyrir sveiflur nálægt mörkunum; annars er hún lækkuð um eitt stig með `used.next_power_of_two()`.
- Við hverja úthlutun er gildið takmarkað af `type_max - current` og má aldrei fara yfir hámark dálkagerðarinnar. Ef gildið tæmist í raun er `AutoIdErr::Overflow` skilað og SQLSTATE verður `22003`.

### Takmarkað goymslusafn

- `BoundedAutoIdCache`: Notar `hio_slab::Slab`-rúm, innbyggða tvíhliða tengda listu með `u32`-gildum og `ihash::HashMap`-vísbendingu; fundir, innfæðingar og útrýmingar eru allar O(1).
- `hio::try_register_reclaim` er skráð; við mikla minnispílag er safnið skorið niður í helming rúmmálsins. `reclaim(target_cnt)` getur skorið það niður að frumkvæði.
- `sweep_expired(now_ms)` hreinsar óvirka glugga; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` eru notuð til að ógilda gögn við DROP og fjar-DDL; `clear()` eyðir öllu safninu.
- Samhliða úthlutun á sama heita lykli er sameinuð með staðbundnum `SingleFlight` í eitt RPC-samskipti við goymsluna og biðjendur deila nýja glugganum.

### Hópur og lífshringur

- `alloc_batch(key, kind, count, now_ms)`: Ef nóg er eftir í safninu er bilið einfaldlega skipt niður; annars er eitt bil sótt í einu samkvæmt `step.max(count.next_power_of_two()).max(count)`, sem tryggir samfellt og stranglega vaxandi bil. Ef ekki er nóg pláss eftir í gerðinni er `Overflow` skilað en eftirstandandi ID í safninu varðveitt fyrir úthlutun á einni röð.
- `try_rollback_last(key, allocated_id)`: Aðeins þegar þetta ID er enn síðasta afhilda gildið í staðbundna glugganum er `next` afturkallað; notað við endurraunir með `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: Hækkað vatnsfæri goymslunnar á einhalla hátt og samstillir staðbundna gluggann með skiluðu vatnsfæri. Eftir skýra `INSERT`, `setval` eða `RESTART` verða engir árekstrar. Endi staðbundna gluggans er hækkaður í samræmi við vatnsfærið; þegar hámark gerðarinnar er náð eru engar óþarfarar fyrirspurnir til goymslunnar sendar lengur.

### Geymsla

- Lykillinn er `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: Lesur fyrst og skrifar síðan á `SYS_AUTOID` með sama `start_ts`. Ef lína vantar er `Assertion::NotExist` notað; ef hún er til er `Assertion::Exist` notað. Eftir árekstur eru endurraunir gerðar með takmörkuðum tafir á bilinu 1–16 millisekúndur, að hámarki 16 umferðir; ef þær eiga alla leið er `40001` skilað.
- `AutoIdStore::fetch_add_budget`: Sendir `TimeoutBudget` fyrirspurnar kallandans með í lestur, forskrift og staðfestingu. Fyrir hverja umferð er athugað hvort tímamarkið hafi runnið út; ef það hefur gert er `57014` skilað.
- `MemAutoIdStore`: Einnþráðað útfærsla í minni fyrir prófanir og keyrslu á einum tæki; `pause_next_fetch()` er ákvarðandi prófunarfesti sem aðeins minnisútfærslan veitir.
- `SysIdAllocator`: Veitir úthlutun á töflum, skemum, sýnum, raðgildum, OID, raðnúmerum, GIN-dokumentum, GC-verkefnum og DDL-verkefnum yfir sama aðlögunarhæfa gluggasafn. Allir ástandalausir hnutar deila sömu vatnsfærilínu.

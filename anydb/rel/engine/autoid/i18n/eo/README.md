# anydb_autoid

Adaptiva asigno de aŭtomate kreskantaj ID-oj kaj limigita memorfenestro por anydb.

Ĉiu sekvenco konservas en memoro segmenton da jam akiritaj ID-oj; ordinaraj enmetoj ne plu aliras TiKV; nur kiam la fenestro elĉerpiĝas, oni per unufoja kondiĉa ĝustigo akiras la sekvan segmenton. La paŝo komenciĝas je 8; se ĝi elĉerpiĝas ene de 1 minuto, ĝi duobliĝas; post senaktiveca tempolimo ĝi malpliiĝas laŭ la reala uzado, tiel ke amasaj enmetoj konservas malmultajn RPC-ojn kaj post restartigo aŭ forpelo la kavaĵoj restas tre malgrandaj.

La fenestroj estas konservataj en LRU kun fiksa kapacito; unu kerno entenas maksimume `65536` sekvencojn, do kresko de la nombro da organizoj ne altigas la amasmemoran uzon.

## Uzo

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Kiam pro konflikto oni reprovu la lastan nekonsumitan ID-on, resanigu ĝin surloke sen lasi kavaĵon.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Por plurliniaj INSERT-oj, akiru unufoje kontinuan intervalon.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` estas transdonata de la vokanto; en testoj oni povas precize regi la limojn de TTL; en produktada medio oni uzas monotonan milisekundan horloĝon.

## Interfacoj

### Fenestroj kaj paŝoj

- `AutoIdKey`: konstruata per `AutoIdKey::system(kind, org_id, db_id)` aŭ `AutoIdKey::column(org_id, db_id, table_id, col_id)`; por kolumnaj sekvencoj, 31 bitoj de la tabelnumero kaj 32 bitoj de la kolumnnumero estas koditaj en `seq_id`, dum la plej alta bito markas la sisteman identigilan kampon. `from_raw(org_id, db_id, seq_id)` rekonstruas la saman ŝlosilon el la triopo elprenita el `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` respondas al SQL-sekvencoj; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` respondas al tutkluĉaj globalaj identigilaj kampoj.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Ĉe malvarma starto `step = 8`; se la fenestro elĉerpiĝas ene de TTL, `step = (step * 2).min(max_step)`.
- Se TTL eksvalidiĝas sed la fenestro ankoraŭ ne elĉerpiĝis, la restantaj ID-oj estas forĵetitaj: se nekonsumitaj aŭ senaktivaj dum pli ol du TTL-oj, la paŝo estas reseta al 8; se pli ol duono estis konsumita, la origina paŝo estas konservata por eviti osciladon proksime de la sojlo; alie ĝi malpliiĝas je unu nivelo laŭ `used.next_power_of_two()`.
- Ĉiu akiro estas limigita laŭ `type_max - current` kaj neniam superas la supran limon de la kolumna tipo; se ĝi vere elĉerpiĝas, estas redonata `AutoIdErr::Overflow` kun SQLSTATE `22003`.

### Limigita bufero

- `BoundedAutoIdCache`: fendoj de `hio_slab::Slab`, invada duflanka ĉenlisto per `u32` kaj indekso per `ihash::HashMap`; trafoj, enmetoj kaj forpelado ĉiuj estas O(1).
- Registras `hio::try_register_reclaim`; sub memorpremo la kapacito estas reduktita al duono; `reclaim(target_cnt)` povas aktive redukti ĝin.
- `sweep_expired(now_ms)` forigas senaktivajn fenestrojn; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` estas uzataj por malvalidigo pro DROP kaj foraj DDL-oj; `clear()` malplenigas la tutan buferon.
- Konkurencaj asignoj de la sama varma ŝlosilo estas kunigitaj per loka `SingleFlight` en unu RPC al la stokejo, kaj atendantoj kunhavas la novan fenestron.

### Amasaj asignoj kaj vivociklo

- `alloc_batch(key, kind, count, now_ms)`: se restas sufiĉe da ID-oj en la bufero, ili estas rekte dividitaj; alie unufoje estas akirita laŭ `step.max(count.next_power_of_two()).max(count)`, garantiante kontinuan kaj strikte kreskantan intervalon; se restas malsufiĉe da valoroj laŭ la tipo, estas redonata `Overflow`, kaj la restantaj ID-oj en la bufero estas konservataj por unu-liniaj asignoj.
- `try_rollback_last(key, allocated_id)`: nur se tiu ID ankoraŭ estas la lasta jam liverita valoro en la loka fenestro, ĝi malpliiĝigas `next` por uzo en reprovado de `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: monotone antaŭenigas la akvunivelon en la stokejo kaj per la redonita akvunivelo sinkronigas la lokan fenestron; post eksplicitaj `INSERT`, `setval` aŭ `RESTART` ne okazas kolizioj. La fino de la loka fenestro estas altega ĝis la akvunivelo; kiam ĝi atingas la supran limon de la tipo, ne plu estas farataj senutilaj petoj al la stokejo.

### Stokejo

- La ŝlosilo estas `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: sur `SYS_AUTOID` ĝi unue legas kaj poste skribas per la sama `start_ts`; por mankantaj registroj ĝi uzas `Assertion::NotExist`, kaj por ekzistantaj `Assertion::Exist`; post konflikto ĝi reprovu kun limigita hazarda prokrasto de 1–16 milisekundoj, maksimume 16 fojojn; se ĉio elĉerpiĝas, ĝi redonas `40001`.
- `AutoIdStore::fetch_add_budget`: transdonas la `TimeoutBudget` de la instrukcio de la vokanto al legado, antaŭskribado kaj submetado; antaŭ ĉiu rondo ĝi kontrolas la limtempon, kaj ĉe eksvalidiĝo redonas `57014`.
- `MemAutoIdStore`: unuflada memora implemento por testoj kaj funkciado sur unu maŝino; `pause_next_fetch()` estas determinisma testa hoko disponebla nur en la memora implemento.
- `SysIdAllocator`: surbaze de la sama adaptiva fenestra bufero, ĝi disponigas asignojn por tabeloj, skemoj, rigardoj, sekvencoj, OID-oj, linnumeroj, GIN-dokumentnumeroj, GC-tasknumeroj kaj DDL-labornumeroj; ĉiuj senstataj nodoj kunhavas la saman akvunivelan registraron.

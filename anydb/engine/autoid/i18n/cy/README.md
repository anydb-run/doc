# anydb_autoid

Ddosbarth ID hunanynyddol addasol a ffenestr gofod wedi'i chyfyngu mewn anydb.

Cadwrrir ranbarth o IDau a dderbynnir eisoes mewn cof ar gyfer pob dilyniant; nid yw mewnosodiadau arferol bellach yn cyrchu TiKV; dim ond pan fydd y ffenestr yn cael ei ddefnyddio'n llawn y defnyddir diweddariad amodol unwaith i dderbyn y ranbarth nesaf. Dechreir â cham o 8; os yw'n cael ei ddefnyddio'n llawn o fewn munud, mae'n dwbl; ar ôl tempus gwag, mae'n crebachu yn ôl y defnydd gwirioneddol, gan gadw nifer bach o RPC i mewnosodiadau swmp ac yn lleihau'r bylchau ar ôl ailgychwyn neu gael eu gwaredu i lefel isel iawn.

Caiff y ffenestri eu storio mewn LRU â chynhwysedd sefydlog; gall un craidd gadw hyd at `65536` dilyniant ar y pryd, felly ni fydd cynnydd mewn nifer y tenantiaid yn codi gofod y gwrthrychau.

## Defnydd

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Ar dgeisio gwrthdrawiad yr ID olaf heb ei fwyta, addefir ef yn ei le, heb adael bylchau.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Mae INSERT lluosoglinell yn derbyn ystod gyfagos unwaith.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` yn cael ei basio gan y galw; gall profion reoli ffiniau TTL yn fanwl; mae amgylchedd cynhyrchu yn defnyddio cloc milieiliad monotonig.

## Rhyngwyneb

### Ffenestr a Cham

- `AutoIdKey`: adeiladwyd gan `AutoIdKey::system(kind, tenant_id, db_id)` neu `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`; codir rhif tabl 31-bit a rhif colofn 32-bit mewn `seq_id` ar gyfer dilyniannau colofn, gan ddefnyddio'r bit uchaf i nodi meysydd nodiant system. Mae `from_raw(tenant_id, db_id, seq_id)` yn ailadeiladu'r un allwedd o'r triphlyg a ddeilliodd o `SYS_AUTOID`.
- `AutoIdKind`: mae `Int2` / `Int4` / `Int8` yn cyfateb i ddilyniannau SQL; mae `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` yn cyfateb i feysydd nodiant cyffredinol y clwstwr.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Ar ddechrau oer, `step = 8`; os yw'r ffenestr yn cael ei ddefnyddio'n llawn o fewn y TTL, `step = (step * 2).min(max_step)`.
- Pan fydd y TTL yn dod i ben ond heb y ffenestr gael ei ddefnyddio'n llawn, taflir yr IDau sy'n weddill: os nad ydynt wedi'u defnyddio neu wedi bod yn wag am fwy na ddwy ddyddiad TTL, ailosodir i 8; os yw mwy na hanner wedi'u defnyddio, cadwyd y cam gwreiddiol i osgoi osgiliad ger y trothwy; fel arall, crebachir un lefel yn ôl `used.next_power_of_two()`.
- Mae pob derbyniad yn cael ei gyfyngu yn ôl `type_max - current`, heb fynd y tu hwnt i uchafswm math y golofn byth; pan fydd wedi'i ddefnyddio'n llawn yn wirioneddol, dychwelir `AutoIdErr::Overflow`, gyda SQLSTATE `22003`.

### Cof wedi'i Gyfyngu

- `BoundedAutoIdCache`: slotiau `hio_slab::Slab`, cadwyn ddwyochrog ymylol `u32` a mynegai `ihash::HashMap`; mae cyffwrdd, mewnosod a gwaredu i gyd yn O(1).
- Cofrestrir `hio::try_register_reclaim`; pan fydd pwysau cof yn uchel, lleihir i hanner y cynhwysedd; gall `reclaim(target_cnt)` leihau'n weithredol.
- Mae `sweep_expired(now_ms)` yn glirio ffenestri gwag; defnyddir `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` ar gyfer DROP a dadsefydlu DDL pellter, ac `clear()` yn glirio'r holl gof.
- Caiff dosbarthu cyfochrog yr un allwedd poeth ei uno gan `SingleFlight` lleol i un RPC storio, ac mae'r rhai sy'n aros yn rhannu'r ffenestr newydd.

### Swmp a Chylch Bywyd

- `alloc_batch(key, kind, count, now_ms)`: pan fydd digon o le yn y cof, rhennir yn uniongyrchol; os nad yw'n ddigon, caiff un derbyniad yn ôl `step.max(count.next_power_of_two()).max(count)`, gan sicrhau ystod gyfagos a chynyddu'n llym; os nad yw'r gweddill math yn ddigon, dychwelir `Overflow`, a chadewir yr IDau sy'n weddill yn y cof ar gyfer dosbarthu un llinell.
- `try_rollback_last(key, allocated_id)`: dim ond pan fydd yr ID hwnnw'n dal yn werth olaf a ddarparwyd yn y ffenestr leol y caiff `next` ei adio yn ôl, ar gyfer geisiau ail `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: yn symud lefel y storio ymlaen yn monotonig, ac yn cydamseru'r ffenestr leol â'r lefel a ddychwelir; ar ôl `INSERT` eglur, `setval`, neu `RESTART`, ni fydd gwrthdrawiadau. Caiff pen y ffenestr leol ei godi'n gyfagos i'r lefel; pan fydd yn cyrraedd uchafswm y math, ni chaiff cais storio diangen ei gychwyn mwyach.

### Storio

- Mae'r allwedd yn `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: ar `SYS_AUTOID`, darllen cyn ysgrifennu ar yr un `start_ts`; os yw'r rhes ar goll, defnyddir `Assertion::NotExist`; os yw'n bodoli, defnyddir `Assertion::Exist`; ar ôl gwrthdrawiad, ailgeisir gyda chwympo cyfyngedig o 1–16 milieiliad, hyd at 16 rownd; pan fydd wedi'i ddefnyddio'n llawn, dychwelir `40001`.
- `AutoIdStore::fetch_add_budget`: yn pasio `TimeoutBudget` y galw i ddarllen, rhag-ysgrifennu a chyflwyno; cyn dechrau pob rownd, gwirir y dyddiad cau, ac os yw'n dod i ben, dychwelir `57014`.
- `MemAutoIdStore`: gweithrediad cof un thread, ar gyfer profion a gweithredu un peiriant; mae `pause_next_fetch()` yn fflat profi pendant a ddatgelir gan y gweithrediad cof yn unig.
- `SysIdAllocator`: ar ben yr un cof ffenestr addasol, yn darparu dosbarthu ar gyfer tablau, patrymau, golwg, dilyniannau, OID, rhifau rhes, rhifau dogfen GIN, rhifau tasgau GC a rhifau gweithrediadau DDL; mae pob nod heb ddedwyddiaeth yn rhannu'r un rhes lefel.

# anydb_autoid

Dabînkirina ID-ya xwezêde ya adaptev a anydb û pencereya bîra bi sînor.

Her rêzike di bîrê de beşeke ID-yên hatine standin diparêze; têxistina asayî êdî TiKV-ê nadinê. Dema pencere biqede, bi nûvekirineke şertî carekê beşa paşîn tê standin. Dirêjahiya gavê ji 8 dest pê dike; heke di nav 1 deqîqeyê de biqede, duqat dibe. Piştî demeke bêkarî ya derbasbûyî, li gorî bikaranîna rastîn k

Pencerên di LRU-ya bi qebareya sabît de tên hilanîn; di yek navokê de herî zêde `65536` rêz di bîrê de dimînin, ji ber vê yekê mezinbûna hejmara rêxistanan bîra heapê bilind nake.

## Bikaranîn

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Dema ID-ya dawî ya nehatî-xerakkirin di ceribandina nakokiyê de, li cihê xwe tê vegerandin û valahî namîne.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // INSERT-a pir-rêzî carekê navbereke berdewam dixwize.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` ji aliyê bangker ve tê derbas kirin; di ceribandinan de sînorên TTL bi rastî tên kontrolkirin; di jîngeha hilberînê de saeta mîlîçirkeyan a monoton tê bikaranîn.

## Navgîn

### Pencer û gava

- `AutoIdKey`: Bi `AutoIdKey::system(kind, org_id, db_id)` an jî `AutoIdKey::column(org_id, db_id, table_id, col_id)` tê çêkirin; rêza stûnê 31 bitên hejmara tabloyê û 32 bitên hejmara stûnê di `seq_id` de dikode dike, qada nîşana pergalê bi bita herî bilind tê nîşankirin. `from_raw(org_id, db_id, seq_id)` sêyariya ku ji `SYS_AUTOID` tê derxistin ji nû ve heman mifteyê ava dike.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` bi rêzên SQL-ê re têkildar in; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` bi qadên nîşandana giştî yên klasterê re têkildar in.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Di destpêka sar de `step = 8`; heke pencer di nav TTL-ê de biqede, `step = (step * 2).min(max_step)`.
- Dema ku TTL derbas bibe lê pencer hîn biqediyaye ne, ID-ên mayî tên avêtin: yên nehatî-xerakkirin an ji du TTL-an zêdetir vala mayî ji nû ve tên sazkirin li 8; yên ku nîvê wan hatiye xerakkirin gava xwe ya berê diparêzin da ku li dora sînorê hejîn nekevin; wekî din, li gorî `used.next_power_of_two()` yek ast tê biçûkkirin.
- Her carê xwazî bi `type_max - current` tê sînordarkirin û qet ji sînorê jorîn ê cureya stûnê derbas nabe; piştî ku bi rastî biqede, `AutoIdErr::Overflow` tê vegerandin, SQLSTATE jî `22003` e.

### Bîra sînordarkirî

- `BoundedAutoIdCache`: Şaneyên `hio_slab::Slab`, zincîra lîsteya dualî ya `u32` ya navxweyî û nîşangera `ihash::HashMap`; dîtina li bîrê, zêdekirin û derxistin hemû O(1) in.
- `hio::try_register_reclaim` tê qeydkirin; dema zexta bîrê zêde bibe, heta nîv qebare tê kurtkirin; `reclaim(target_cnt)` dikare bi çalakî bibe kurtker.
- `sweep_expired(now_ms)` pencerên vala paqij dike; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` ji bo DROP û bê-bandorkirina DDL-a dûr tên bikaranîn, `clear()` hemû bîrê vala dike.
- Dabeşkirina hevdem a heman mifteya germ bi `SingleFlight`-a herêmî tê yekxistin dibe carekê RPC-ya depokirinê; yên li bendê ne pencerê nû bi hevpar bikar tînin.

### Komek û çerxa jiyanê

- `alloc_batch(key, kind, count, now_ms)`: Heke di bîrê de cih têr be, rasterast tê parçekirin; heke têr nebe, bi `step.max(count.next_power_of_two()).max(count)` carekê tê xwazîkirin, da ku navbereke berdewam û bi awayê hişk zêdebûyî were vegerandin; heke cihê cureyê têr nebe, `Overflow` tê vegerandin û ID-ên mayî yên di bîrê de ji bo dabeşkirina yek-rêzî tên parastin.
- `try_rollback_last(key, allocated_id)`: Tenê heke ew ID hîn jî nirxa dawî ya hatî-radestkirin a pencerê herêmî be, `next` paşve dixe; ev ji bo ceribandina `ON CONFLICT` tê bikaranîn.
- `rebase(key, kind, min_next_val, now_ms)`: Asta depokirinê bi awayê monoton pêş ve dixe û bi asta vegerandî pencerê herêmî hevdem dike; piştî `INSERT`-a eşkerekirî, `setval`, `RESTART` tu pevçûn çênabe. Dawiya pencerê herêmî bi asta depokirinê re bilind dibe; piştî gihîştina sînorê jorîn ê cureyê, êdî daxwazên depokirinê yên bê-encam nayên şandin.

### Depokirin

- Mifte `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be` e.
- `TiKvAutoIdStore`: Li ser `SYS_AUTOID` bi heman `start_ts`-ê pêşî dixwîne û paşê dinivîse; ji bo rêza ku tune ye `Assertion::NotExist` û ji bo rêza ku heye `Assertion::Exist` bikar tîne; piştî nakokiyê bi hejandina sînordarkirî ya 1–16 mîlîçirkeyan ji nû ve diceribîne, herî zêde 16 dor; dema hewl biqedin, `40001` tê vegerandin.
- `AutoIdStore::fetch_add_budget`: `TimeoutBudget`-a daxuyaniya bangkerê ji bo xwendinê, nivîsandina pêşîn û pejirandinê derbas dike; berî destpêka her dorê dema dawî kontrol dike û heke dem derbas bibe, `57014` vedigerîne.
- `MemAutoIdStore`: Pêkanîna bîrê ya yek-têl e, ji bo ceribandinan û xebitandina yek-makîne tê bikaranîn; `pause_next_fetch()` xaleke ceribandinê ya diyarker e ku tenê ji hêla pêkanîna bîrê ve tê eşkerekirin.
- `SysIdAllocator`: Li ser heman bîra pencerê ya xwe-guncav, dabeşkirina hejmarên tablo, şema, dîtin, rêz, OID, hejmara rêzê, hejmara belgeya GIN, hejmara peywira GC û hejmara kar a DDL pêşkêş dike; hemû guhêzgirên bê-dewlemendî heman rêza asta giştî bi hevpar bikar tînin.

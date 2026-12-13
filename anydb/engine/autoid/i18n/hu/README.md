# anydb_autoid

Az anydb adaptív auto-increment azonosító-kiosztása és korlátos memóriaablak.

Minden szekvencia a memória tart egy már leadott azonosító-intervallumot; a normál beillesztés nem fér többé a TiKV-hoz, csak az ablak kimerülésekor kér az következő intervallumot egyetlen feltételes frissítéssel. A lépésköz 8-nál indul; ha 1 percen belül kimerül, duplázódik. Inaktív időtúllépés után a tényleges használat szerint zsugorodik. Így a csoportos beillesztés kevés RPC-t igényel, az újraindítás vagy elüldözés utáni üres helyek pedig minimálisak maradnak.

Az ablakok fix kapacitású LRU-ban tárolódnak; egyetlen magon legfeljebb `65536` szekvencia tartható meg egyszerre, ezért a bérlők számának növekedése nem emeli a heap-memóriaigényt.

## Használat

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Ha a konfliktus miatt újra próbálják a még nem használt utolsó azonosítót, az eredeti helyén kerül vissza, üres helyet nem hagyva.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // A több soros INSERT egyben kér le egy folyamatos intervallumot.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

Az `now_ms`-t a hívó adja meg, így a tesztek pontosan irányíthatják a TTL-határokat; éles környezetben monoton milliszekundumos óra szolgál.

## Interfész

### Ablak és lépésköz

- Az `AutoIdKey`-t az `AutoIdKey::system(kind, tenant_id, db_id)` vagy az `AutoIdKey::column(tenant_id, db_id, table_id, col_id)` hozza létre; az oszlop-szekvencia a 31 bites táblaszámot és a 32 bites oszlopszámot kódolja be a `seq_id`-ba, a rendszerazonosító domain pedig a legfelső bittel jelöli meg. Az `from_raw(tenant_id, db_id, seq_id)` a `SYS_AUTOID`-ból kibontott hármasból visszaállítja ugyanazt a kulcsot.
- Az `AutoIdKind`: az `Int2` / `Int4` / `Int8` az SQL-szekvenciákhoz tartozik; az `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` a klasterglobális azonosító-domainekhez.
- Az `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Hideg indításkor `step = 8`; ha az ablak a TTL-en belül kimerül, akkor `step = (step * 2).min(max_step)`.
- Ha a TTL lejár, de az ablak még nem kimerült, a maradék azonosítókat eldobja: ha a fogyasztatlan, vagy két TTL-nél tovább inaktív, visszaáll 8-ra; ha fele felett elhasznált, megőrzi az eredeti lépésközt, hogy elkerülje a küszöb körüli ingadozást; egyébként a `used.next_power_of_two()` szerint egy fokozattal zsugorodik.
- Minden leadásnál a `type_max - current` szerint vágjuk le; sosem haladja meg az oszloptípus felső határát. Valódi kimerüléskor `AutoIdErr::Overflow`-t ad vissza, SQLSTATE: `22003`.

### Korlátos gyorsítótár

- A `BoundedAutoIdCache`: `hio_slab::Slab` cellák, invazív `u32` kétszeresen láncolt lista és `ihash::HashMap` index; találat, beszúrás és eldobás mind O(1).
- Regisztrálja az `hio::try_register_reclaim`-t; memória-nyomás esetén a felére zsugorítja. A `reclaim(target_cnt)` aktíven vág.
- A `sweep_expired(now_ms)` a felesleges inaktív ablakokat takarítja; az `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` a DROP és a távoli DDL érvénytelenné tételéhez szolgál; a `clear()` az egész gyorsítótárat üríti ki.
- Ugyanazon forró kulcs párhuzamos kiadása a helyi `SingleFlight` révén egyetlen tárházi RPC-be olvad össze; a várakozók az új ablakot osztják meg.

### Csoportos műveletek és életciklus

- Az `alloc_batch(key, kind, count, now_ms)`: ha a gyorsítótár maradványa elég, közvetlenül szeleteli; egyébként a `step.max(count.next_power_of_two()).max(count)` szerint egyetlen alkalommal kér le, garantálva, hogy a visszaadott intervallum folyamatos és szigorúan növekvő; ha a típusmaradék nem elég, `Overflow`-t ad vissza, és a gyorsítótárban maradt azonosítókat továbbra is egyedi kiadáshoz tartja fenn.
- A `try_rollback_last(key, allocated_id)`: csak akkor lép vissza a `next`-et, ha az adott azonosító még mindig a helyi ablak utolsó leadott értéke; az `ON CONFLICT` újrapróbálkozáshoz szolgál.
- A `rebase(key, kind, min_next_val, now_ms)`: monotonan tolja előre a tárházi vízsínt, és a visszaadott vízsínnel szinkronizálja a helyi ablakot; a nyilvános `INSERT`, `setval`, `RESTART` után ütközés nem történik. A helyi ablak végét a vízszinthez emeli; ha eléri a típus felső határát, további felesleges tárházi kérést nem indít.

### Tárolás

- A kulcs: `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- A `TiKvAutoIdStore`: a `SYS_AUTOID`-en ugyanazzal a `start_ts`-sel először olvas, majd ír; hiányzó sorhoz `Assertion::NotExist`-t, meglévő sorhoz `Assertion::Exist`-et használ; konfliktus után 1–16 ms közötti korlátos véletlen elhalasztással újrapróbál, maximum 16 fordulóig, kimerüléskor `40001`-t ad vissza.
- Az `AutoIdStore::fetch_add_budget`: a hívó nyílt `TimeoutBudget`-ját átüti az olvasásra, előírási és commit műveletre; minden forduló elején ellenőrzi a határidőt, túllépéskor `57014`-et ad vissza.
- A `MemAutoIdStore`: egy szálú memóriás implementáció, tesztekhez és egyszerveres futáshoz; a `pause_next_fetch()` kizárólag memóriás implementációnál elérható determinisztikus teszt-horgony.
- A `SysIdAllocator`: ugyanazon adaptív ablakos gyorsítótár tetején biztosít tábla-, séma-, nézet-, szekvencia-, OID-, sorszámozás-, GIN-dokumentum-, GC-feladat- és DDL-munkajob-azonosító-kiadást; minden állapot nélküli csomópont ugyanazzal a vízsint-sorral dolgozik.

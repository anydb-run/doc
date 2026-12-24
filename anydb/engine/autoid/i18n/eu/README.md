# anydb_autoid

anydb-ren ID auto-incrementalen esleipen adaptiboak eta memoria-leiho mugatuak.

Segizio bakoitzak memoria barruan jada eskuratutako IDen tarte bat gordetzen du; sarbide arruntek ez dute TiKV-era jo behar. Leihoa agortzen denean soilik egiten da eguneratze baldintzadun bakarra hurrengo tarta eskuratzeko. Urratsa 8tik abiatzen da; minutu batean agortuz gero bikoitzen da, eta eserita egon eta denbora-gainditzea gertatuz gero benetako erabileraren arabera txikitzen da. Horrela, sarrera multzoek RPC gutxi erabiltzen dute, eta birabiarazpen edo kanporatze ondorengo hutsuneak ahalik eta txikien mantentzen dira.

Leihoak edukiera finkoko LRU batean gordetzen dira; nukleo bakarrak gehienez `65536` segizio gorde daitezke etengabe, beraz antolakuntza-kopuruaren hazkundeak ez du heap-eko memoria handitzen.

## Erabilera

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Gatazka baten ondorengo berriz saioak kontsumitu gabeko azken IDa bere lekuan berriro erabiltzen du, hutsunik utzi gabe.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // INSERT anitzek tarteki jarraitu bat eskuratzen dute behin bakarrik.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` deitzaileak ematen du; probetan TTLaren mugak zehaztasunez kontrola daitezke. Produzio-inguruneetan, milisegundoko erloju monotonoa erabiltzen da.

## Interfazea

### Leihoak eta urratsak

- `AutoIdKey`: `AutoIdKey::system(kind, org_id, db_id)` edo `AutoIdKey::column(org_id, db_id, table_id, col_id)` bidez sortzen da; zutabeko segizioek taula-zenbakiaren 31 bit eta zutabe-zenbakiaren 32 bit `seq_id`-n kodetzen dituzte, eta sistema-identifikatzailearen eremua bit gorenean markatzen da. `from_raw(org_id, db_id, seq_id)` funtzioak `SYS_AUTOID`-tik ateratako hirukotearen bidez giltza bera berreraikitzen du.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` SQL segizioei dagozkie; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` klusterreko identifikatzaile globalen eremuei dagozkie.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Hot-startean `step = 8`; leihoa TTLaren barruan agortuz gero, `step = (step * 2).min(max_step)`.
- TTLa amaitu baina leihoa agortu gabe geratzen bada, geratzen diren IDak baztertzen dira: kontsumitu gabekoak edo bi TTL baino gehiagoz eserita egon direnak 8ra berrabiarazten dira; erdi baino gehiago kontsumitu badira, urrats jatorrizkoa mantentzen da, mugaren inguruko oszilazioak saihesteko; bestela, `used.next_power_of_two()` arabera maila bat txikitzen da.
- Eskuratze bakoitzean `type_max - current` balioaren arabera mugatzen da, inola ere zutabe-motaren muga gainditu gabe; benetan agortzen denean, `AutoIdErr::Overflow` itzultzen da, SQLSTATE `22003`-rekin.

### Kuxa mugatua

- `BoundedAutoIdCache`: `hio_slab::Slab`-eko zuloak, `u32`-en sarkidetzako zerrenda bikoitzak eta `ihash::HashMap`-eko indizeak; aurkikuntza, txertatze eta kanporatze guztiak O(1) dira.
- `hio::try_register_reclaim` erregistratzen da; memoria-presioa dagoenean edukiera erdira murrizten da. `reclaim(target_cnt)` funtzioak eskuz murriztea ahalbidetzen du.
- `sweep_expired(now_ms)` funtzioak eserita dauden leiho zaharkituak garbitzen ditu; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` DROP-ek eta urruneko DDL-ek giltzak baliogabetzeko erabiltzen dira, eta `clear()` kuxa osoa garbitzen du.
- Giltza bero baten esleipen konkurrenteak `SingleFlight` lokalez bateratzen dira, biltegiratze-RPC bakarra egiteko; itxaroten dutenek leiho berria partekatzen dute.

### Multzoak eta bizi-zikloa

- `alloc_batch(key, kind, count, now_ms)`: kuxan nahikoa geratzen bada, zuzenean zatitzen da; nahikorik ez bada, `step.max(count.next_power_of_two()).max(count)` balioarekin behin bakarrik eskuratzen da, tarteki jarraituak eta zorrotz geroagokoak diren balioak itzultzeko. Motaren edukiera nahikorik ez bada, `Overflow` itzultzen da, eta kuxako ID geratzen direnak sarrera bakarreko esleipenetarako gordetzen dira.
- `try_rollback_last(key, allocated_id)`: ID hori oraindik leiho lokalean entregatutako azken balioa bada soilik, `next` atzera egiten da; `ON CONFLICT`-en berriz saioetarako erabiltzen da.
- `rebase(key, kind, min_next_val, now_ms)`: biltegiratze-maila modu monotonoan aurrera eramaten du, eta itzulitako mailarekin leiho lokala sinkronizatzen du. `INSERT` argiak, `setval`, `RESTART` ondoren ez da gatazkarik sortzen. Leiho lokalaren amaiera maila horretara igo egiten da; motaren muga lortu eta gero, ez da biltegiratze-eskaerarik egiten.

### Biltegiratzea

- Giltza: `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: `SYS_AUTOID`-n, `start_ts` bera erabiliz lehenik irakurtzen du eta gero idazten; falta den erregistro baterako `Assertion::NotExist` erabiltzen du, eta existitzen den baterako `Assertion::Exist`. Gatazka baten ondoren, 1–16 milisegundoko atzerapen ausazko mugatuarekin berriz saiatzen da, gehienez 16 aldiz; saio guztiak agortuz gero, `40001` itzultzen du.
- `AutoIdStore::fetch_add_budget`: deitzailearen esaldiaren `TimeoutBudget` irakurketara, aurre-idazketara eta konfirmaziora transmititzen du. Ziklo bakoitzaren hasieran azken ordua egiaztatzen du; denbora gaindituz gero, `57014` itzultzen du.
- `MemAutoIdStore`: memoriako implementazio serialekoa, probetarako eta makina bakarreko exekuziorako. `pause_next_fetch()` memorian soilik dagoen implementazioak eskaintzen duen proba-atalase determinista da.
- `SysIdAllocator`: leiho adaptibo eta kuxatu berean oinarrituta, taula, eskema, ikuspegi, segizio, OID, ilara-zenbaki, GIN dokumentu-zenbaki, GC zeregin-zenbaki eta DDL lan-zenbakiak esleitzen ditu. Egoerarik gabeko nodo guztiek biltegiratze-mailaren erregistro bera partekatzen dute.

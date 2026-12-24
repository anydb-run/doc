# anydb_autoid

anydb uchun moslashuvchan avto-oshuvchi ID taqsimoti va chegaralangan xotira oynasi.

Har bir ketma-ketlik xotirada oldindan olingan ID segmentini ushlab turadi; oddiy kiritishlar TiKV'ga yo'nalishmaydi; keyingi segment faqat oyna tugaganda bitta shartli yangilanish orqali olinadi. Qadam 8 dan boshlanadi, 1 daqiqa ichida tugasa ikki baravar ortadi, bo'sh tanaffus muddati o'tgandan keyin haqiqiy iste'mol bo'yicha kamaytiriladi; bu jihatdan to'plam kiritishlar kam RPC bilan saqlanadi va qayta ishga tushirish yoki chiqarib tashlashdan keyingi bo'shliqlar minimal darajaga tushiriladi.

Oynalar o'zgarmas sig'imga ega LRU'da saqlanadi; yadro boshiga doimiy joylanishda eng ko'pi bilan `65536` ta ketma-ketlik bo'ladi, shu sabab tashkilotlar sonining o'sishi dastgoh xotirasini oshirmaydi.

## Ishlatish

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // To'qnashuv qayta urinishi va'tasalluf qilinmagan oxirgi ID ni joyida qayta foydalanish uchun qaytarib oladi, bo'shliq qoldirmaydi.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Ko'p qatorli INSERT bir martada uzluksiz oralig'ni oladi.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` chaqiruvchi tomonidan uzatiladi, testlarda TTL chegarasini aniq nazorat qilish mumkin; ishlab chiqarish muhitida monoton millisekund soati ishlatiladi.

## Interfeys

### Oyna va qadam

- `AutoIdKey`: `AutoIdKey::system(kind, org_id, db_id)` yoki `AutoIdKey::column(org_id, db_id, table_id, col_id)` orqali tuziladi; ustun ketma-ketligi 31 bitli jadval raqamini va 32 bitli ustun raqamini `seq_id` ichiga kodlaydi, tizim identifikatori sohasi eng yuqori bit bilan belgilanadi. `from_raw(org_id, db_id, seq_id)` `SYS_AUTOID` dan ajratilgan uchlik asosida ayni kalitni qayta hosil qiladi.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` SQL ketma-ketliklariga; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` klaster global identifikator sohalarga mos keladi.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- So'vuq ishga tushishda `step = 8`; oyna TTL ichida tugasa `step = (step * 2).min(max_step)`.
- TTL muddati o'tgan bo'lsa-yu oyna hali tugamagan bo'lsa, qolgan ID lar tashlanadi: iste'mol qilinmagan yoki ikki TTL dan ortiq bo'sh turgan bo'lsa 8 ga tiklanadi; yarmidan ortig'i iste'mol qilingan bo'lsa dastlabki qadam saqlanadi, shart qo'shig'ida tebranishdan qochiladi; aks holda `used.next_power_of_two()` asosida bir daraja kamaytiriladi.
- Har bir olish `type_max - current` bo'yicha cheklanadi, ustun turi yuqori chegarasidan o'tib ketmaydi; haqiqiy tugashda `AutoIdErr::Overflow` qaytariladi, SQLSTATE qiymati `22003`.

### Chegaralangan kesh

- `BoundedAutoIdCache`: `hio_slab::Slab` slotlari, invaziv `u32` ikki tomonlama bog'langan ro'yxat va `ihash::HashMap` indeksi; tegish, kiritish va chiqarib tashlash barchasi O(1).
- `hio::try_register_reclaim` ro'yxatga olinadi, xotira bosimi paytida sig'imning yarmini qoldirib qisqartiriladi; `reclaim(target_cnt)` faol ravishda qisqartirish imkonini beradi.
- `sweep_expired(now_ms)` befaol oynalarni tozalaydi; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` DROP va masofaviy DDL natijasida keshni bekor qilish uchun ishlatiladi, `clear()` esa butun keshni tozalaydi.
- Berilgan issiq kalitning parallel taqsimoti yerli `SingleFlight` orqali bitta saqlash RPC gacha birlashtiriladi, kutib turganlar yangi oynani birgalikda ishlatadi.

### To'plam va turmush davri

- `alloc_batch(key, kind, count, now_ms)`: kesh qoldig'i yetarli bo'lsa to'g'ridan-to'g'ri bo'lakka ajratiladi; yetarli bo'lmasa `step.max(count.next_power_of_two()).max(count)` bo'yicha bir marta olinadi, qaytarilgan oralig' uzluksiz va qat'iy o'suvchanligi kafolatlanadi; tur qoldig'i yetarli bo'lmasa `Overflow` qaytariladi va keshda qolgan ID lar bir qatorli taqsimot uchun saqlanib qoladi.
- `try_rollback_last(key, allocated_id)`: faqat shu ID yerli oynaning oxirgi yetkazilgan qiymati bo'lganda `next` ni ortga qaytaradi, `ON CONFLICT` qayta urinishlari uchun mo'ljallangan.
- `rebase(key, kind, min_next_val, now_ms)`: saqlash darajasini monoton ravishda oldinga siljitadi va qaytarilgan daraja asosida yerli oynani sinxronlashtiradi; aniq `INSERT`, `setval`, `RESTART` dan keyin to'qnashuv bo'lmaydi. Yerli oynaning oxirgi qiymati darajaga ko'tariladi, tur chegarasiga yetgandan so'ng tushkun saqlash so'rovlarini boshlamaydi.

### Saqlash

- Kalit `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be` ko'rinishida.
- `TiKvAutoIdStore`: `SYS_AUTOID` da xuddi bir `start_ts` asosida avval o'qish, keyin yozish; yo'q qator uchun `Assertion::NotExist`, mavjud qator uchun `Assertion::Exist`; to'qnashuvdan keyin 1–16 millisekund chegarali siljitma bilan qayta urinish, ko'pi bilan 16 marta, muddati tugashi `40001` qaytaradi.
- `AutoIdStore::fetch_add_budget`: chaqiruvchi `TimeoutBudget` ni o'qish, oldindan yozish va tasdiqlash operatsiyalariga uzatadi, har bir davr boshida muddatni tekshiradi, muddati o'tsa `57014` qaytaradi.
- `MemAutoIdStore`: yakkaxatli xotirada amalga oshirilgan variant, test va yakkalashuv ishlash rejimi uchun; `pause_next_fetch()` faqat xotirada amalga oshirilgan variantda ochilgan aniq test iligi.
- `SysIdAllocator`: xuddi shu moslashuvchan oyna keshi asosida jadval, sxema, ko'rinish, ketma-ketlik, OID, qator raqami, GIN hujjat raqami, GC vazifa raqami va DDL ish raqamini taqsimotini taqdim etadi; holatsiz tugunlarning barchasi xuddi bir daraja qatorini ulashadi.

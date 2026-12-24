# anydb_ddl

`anydb` ning onlayn DDL va materializatsiyalangan ko'rinishlarni yangilash qatlami.

`DdlJob` `hash64(org_id)` asosida `SYS_DDL_JOB` ning bir nechta shard'lariga tarqatiladi; har xil tashkilotlarning `CREATE`, `ALTER`, `DROP` amallari o'z-ozining kalitidan o'tadi, global qulf yoki issiq qatorlar yo'q.

`TRUNCATE` va `DROP TABLE` faqat bitta katalog tranzaksiyasida fizik jadval raqamini yoki sohani almashtiradi, jadval tavsifini olib tashlaydi va eski qator oraliqlari hamda barcha indeks oraliqlarini GC navbatiga yozadi. Oraliklarni yo'qotish har bir Keyspace uchun `GcCoordinator` tomonidan boshqariladi: faqat PD API v2 ning GC xavfsiz nuqtasi va xizmat xavfsiz nuqtasi ikkalasi ham `drop_ts` dan oshib ketgachgina `unsafe_destroy_range` chaqiriladi, shu sababli old qatlamdagi sarflangan vaqt jadval hajmiga bog'liq emas.

`CREATE INDEX` `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` to'rt bosqichda oldinga suriladi: `WriteOnly` dan boshlab yangi yozuvlar indekssni yangilaydi, `WriteReorg` davomida mawjud qatorlar chegaralangan tranzaksialar orqali ortiqcha yoziladi, faqat `Public` holati optimizator uchun ko'rinadi, har bir bosqich progressi `SYS_DDL_JOB` ga yoziladi.

`ADD COLUMN DEFAULT <konstanta>` faqat `ColumnMeta::default_val` ni yangilaydi va `table_version` ni oshiradi; o'qish tomoni ustunni kiritilgan qiymat bo'yicha to'ldiradi, skanerlash talab qilinmaydi. `random()`, ketma-ketliklar kabi o'zgaruvchan kiritilgan qiymatlar chegaralangan partiya bo'yicha ortiqcha yozishga o'tkaziladi.

`ALTER TABLE` faqat katalog tavsifini va OID xaritalanishini qayta yozadi; fizik jadval raqami yoki sohani o'zgartirish taqiqlangan; fizik identifikatsiyani o'zgartirish uchun `TRUNCATE` dan foydalanish shart.

Umumiy Region'ga ega Mode A jadvalari `StaleRead(target_ts)` va tranzaksiya asosidagi farqlarni yozish usulidan foydalanadi, Regionni muzlatmaydi; faqat ekskluziv fizik jadvallar administrator ruxsati mavjud bo'lib, `target_ts >= gc_safe_point` sharti bajarilganda Region darajasidagi flashback chaqiriladi.

Materializatsiyalangan ko'rinishlar atomar jadval almashtirish orqali to'liq yangilanishni hamda unikal kalit asosidagi tashqi qo'shishga asoslangan parallel yangilanishni qo'llab-quvvatlaydi. Parallel yangilanish unikal kalit bo'yicha sahifa usulida ikkala snapshot'ni o'qiydi, minimal farqlarni chegaralangan tranzaksialarda joriyat qiladi va hech qanday snapshot'ni butunlay xotiraga o'qimaydi. CDC inkremental nazorati faqat algebraik jihatdan saqlash mumkin bo'lgan so'rovlar qabul qiladi va `SYS_IVM_LEASE` yagona yozuvchi ijara orqali ko'p tugunli yangilanishni o'rovlashadi.

Barcha katalog yozuvlari ularning `commit_ts` bilan bir tranzaksiyada tasdiqlanadi; CDC kuzatilgan struktura o'zgarishlari va DML amalari qat'iy tasdiq tartibida joylashadi.

## Ishlatish

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // Bir tashkilot DDL'lari ketma-ket bajariladi, boshqa shard'lar ta'sirlanmaydi.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interfeys

### Shard navbati

- `DdlQueue::new`, `shard_of`: tashkilotga mos shakllantirilgan shard'ga xeshlash.
- `DdlQueue::submit`, `next`, `pending`, `complete`: shard ichidagi vazifalarni yozish, o'qish va o'chirish.
- `DdlQueue::try_lease`: bir shard'ga ijara olish; har xil shard'larga bir vaqtda ijara olish mumkin.

### Jadvalni qayta qurish va qayta tiklash

- `DdlExecutor::truncate_table`: Mode B yangi fizik jadval raqamini ajratadi, Mode A sohani ilgari suradi, eski oraliqqa mos GC vazifasini qaytaradi.
- `DdlExecutor::drop_table`: jadval tavsifini va OID xaritalanishini olib tashlaydi, barcha oraliqlarni ro'yxatga oladi.
- `DdlExecutor::alter_table`: jadval versiyasini oshiradi va tavsifni hamda OID xaritalanishini atomar qayta yozadi; fizik identifikatsiya o'zgarishi rad etiladi.
- `DdlExecutor::create_index`: onlayn indeks qurish; yakuniy tavsifni, ortiqcha yozilgan qatorlar sonini, `job_id` ni va shard'ni qaytaradi; xatolikda vazifani `Failed` deb belgilaydi, tasdiqlangan bosqichlar shu asosda davom ettirilishi mumkin.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP` va `TRUNCATE` tasdiq paytida mos jadval uchun mantiqiy bayt sanagichini nolga keltiradi, hisob-kitob tomoni drift moslashini kutib turishni talab qilmaydi.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: faqat xavfsiz nuqta `drop_ts` dan oshib ketgach oraliqlarni o'chiradi.
- `GcQueue::acquire_lease`: katalog qatorida taqqoslash-yozish orqali ijara olish yoki uzaytirish; parallel raqobatda faqat bitta yadro muvaffaqiyatli bo'ladi, muddati o'tgan ijara yuqori `lease_epoch` bilan o'rovlashadi.
- `prefix_next`, `table_range`: ofisiz oraliq yuqori chegarasi, `i64::MAX` da `b'u'` bilan tugaydi.

### Ustunlar va tiklash

- `DdlExecutor::add_column`: konstanta kiritilgan qiymat katalogga to'g'ridan-to'g'ri yoziladi; o'zgaruvchan kiritilgan qiymatlar `BackfillJob` ni qaytaradi.
- `DdlExecutor::run_backfill`: lokal Region keshi bo'ylab skanerlash vazifalarini bo'laklab, mawjud qatorlarni partiya bo'yicha qayta yozadi; so'rovlar `not_fill_cache` va `internal_ddl` manba belgilari bilan beriladi, yozuv to'qnashuvida partiya kichraytirilib takrorlanadi, sikllar orasida hamkorlik bilan jadvaldan bo'shatish, umumiy `TimeoutBudget` bilan cheklanadi.
- `DdlExecutor::flashback_shared`: `StaleRead` skanerlash va farqlarni yozish orqali qatorlar va barcha ikkilamchi indekslar bir tranzaksiyada tiklanadi, Region muzlatilmaydi.
- `DdlExecutor::flashback_isolated`: administrator ruxsati va xavfsiz nuqta tasdiqlanganidan so'ng `RegionFlashbackHook` ni chaqiradi.
- `load_table`: katalog obyekti kaliti bo'yicha eng so'nggi jadval tavsifini o'qiydi.

### Materializatsiyalangan ko'rinishlar va inkremental nazorat

- `MatView`: ko'rinish identifikatori, nomi, ko'rinadigan fizik jadval, monoton yangilanish algebrasi, to'ldirilgan yoki to'ldirilmagan holati va nomzod unikal indekslar ro'yxati; `MatView::new` to'ldirilgan ko'rinish yaratadi, `MatView::new_without_data` to'ldirilmagan ko'rinish yaratadi.
- `UniqueIndex`, `UniqueIndexSpec`: parallel yangilanish uchun zarur unikal indeks tavsifi; faqat yaroqli, qismiy emas, kechiktirilgan emas, ifodali emas oddiy ustun unikal indeksi farq moslashi uchun ishlatilishi mumkin.
- `validate_concurrent`: to'ldirilmagan ko'rinish yoki mos unikal indeks yo'q bo'lganda parallel yangilanishni rad etadi, `55000` qaytaradi.
- `refresh_full`: atomar `phys_table_id` almashtirish, eski jadval oraliqini `DestroyHost` ga kechiktirilgan qayta tiklash uchun topshirish va yangilanish algebrasi ilgari surish.
- `refresh_concurrently`: unikal kalit bo'yicha sahifalab eski va yangi snapshotlarni o'qish hamda chegaralangan tranzaksiyada minimal farqlarni qo'llash; `begin_refresh` avval ko'rinish bo'yicha yangilanish fencingini band qiladi, ikkinchi parallel yangilanish bevosita `RefreshEpochChanged` qaytaradi, o'rta yo'lda muvaffaqiyatsizlik yuz bersa fencing bo'shatiladi va ko'rinish uchun to'liq qayta yuklash belgilanadi, shu orqali ko'rinadigan jadval belgisiz yarim yangilangan holatda qolishining oldi olinadi.
- `MatViewHost`: jadval almashtirish, umumiy o'qish vaqti, sahifalangan snapshot skanerlashi, bitta tranzaksiyada farqlarni qo'llash, yangilanish fencingini band qilish va muvaffaqiyatsizlikda bo'shatish uchun host roli; farqlarni qo'llashda `expected_phys_table_id` va `expected_refresh_epoch` larni tasdiqlash shart.
- `ViewShape`, `action_for`: so'rovni inkremental yuritishga yaroqli yoki yo'qligini aniqlash; bitta jadval filtri/proyeksiyasi, chegaralangan asosiy–tashqi kalit ichki birlashtirish hamda `COUNT`/`SUM`/`AVG` uchun `Delta` hosil qilinadi, qolgan hollarda to'liq qayta yangilashga o'tiladi.
- `ivm_lease_key`: inkremental yurish ijarasi `SYS_IVM_LEASE` da joylashgan; kalit tashkilot, baza va ko'rinishdan tashkil topadi.
- `acquire`, `renew`, `mark_applied`, `release`: taqqoslash–yozish (CAS) usulida ijarani yuritish; `acquire` nol egalar sentinelini rad etadi (`22023` qaytaradi), muddati o'tgan ijarani yuqori epoch bilan devraladi, eski yozuvchi keyingi yozilishda fencing to'sig'idan ushlanadi.

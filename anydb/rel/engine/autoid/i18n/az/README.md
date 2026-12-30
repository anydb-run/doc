# anydb_autoid

anydb-nin adaptiv avtomatik artan ID təyinatı və məhdud yaddaş pəncərəsi.

Hər bir sıra yaddaşda artıq götürülmüş ID-lərin bir aralığını saxlayır; adi daxil etmələr artıq TiKV-ə müraciət etmir. Pəncərə tükəndikdə yalnız bir dəfə şərti yeniləmə ilə növbəti aralıq götürülür. Addım 8-dən başlayır; 1 dəqiqə ərzində tükənirsə ikiqat artır, fəaliyyətsizlik müddəti bitdikdə isə faktiki istifadəyə uyğun kiçildilir. Beləliklə, toplu daxil etmələr az sayda RPC saxlayır, yenidən başladılma və ya çıxarılma nəticəsində yaranan boşluqlar isə minimuma endirilir.

Pəncərələr sabit tutumlu LRU-da saxlanılır; bir nüvədə ən çox `65536` sıra daim qala bilər. Buna görə təşkilatların sayının artması yığın yaddaşını yüksəltmir.

## İstifadə

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Ziddiyyət zamanı istehlak olunmamış sonuncu ID-ni yenidən cəhd edərkən o, yerində bərpa edilir və boşluq qalmır.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Bir neçə sətirli INSERT zamanı ardıcıl aralıq bir dəfə götürülür.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` çağırış tərəfindən ötürülür; sınaqlarda TTL sərhədləri dəqiq idarə edilə bilər, istehsal mühitində isə monoton millisekund saatı istifadə olunur.

## Arayüz

### Pəncərə və addım

- `AutoIdKey`: `AutoIdKey::system(kind, org_id, db_id)` və ya `AutoIdKey::column(org_id, db_id, table_id, col_id)` vasitəsilə yaradılır; sütun sıraları 31 bitlik cədvəl nömrəsini və 32 bitlik sütun nömrəsini `seq_id`-yə kodlayır, sistem tanıtma sahəsində isə ən yüksək bit işarə kimi istifadə olunur. `from_raw(org_id, db_id, seq_id)` funksiyası `SYS_AUTOID`-dən çıxarılan üçlükdən eyni açarı bərpa edir.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` SQL sıralarına uyğundur; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` isə klasterin qlobal tanıtma sahələrinə uyğundur.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Soyuq başladılma zamanı `step = 8`; pəncərə TTL müddəti ərzində tükənirsə, `step = (step * 2).min(max_step)` olur.
- TTL müddəti bitdikdə, lakin pəncərə hələ tükənmədikdə qalan ID-lər atılır: istehlak olunmamış və ya iki TTL müddəti ərzində fəaliyyətsiz qalanlar 8-ə sıfırlanır; yarısından çoxu istehlak olunmuşsa, hədd ətrafında dalğalanmanı qarşılamaq üçün əvvəlki addım saxlanılır; əks halda `used.next_power_of_two()` əsasında bir səviyyə kiçildilir.
- Hər götürmə zamanı `type_max - current` qiyməti ilə məhdudlaşdırılır və sütun növünün yuxarı həddindən heç vaxt keçilmir. Pəncərə həqiqətən tükəndikdə `AutoIdErr::Overflow` qaytarılır və SQLSTATE `22003` olur.

### Məhdud keş

- `BoundedAutoIdCache`: `hio_slab::Slab` yuvaları, daxilolmalı `u32` ikitərəfli siyahı və `ihash::HashMap` indeksi; uyğunluq, daxil etmə və çıxarma əməliyyatlarının hamısı O(1)dir.
- `hio::try_register_reclaim` qeydiyyatdan keçirilir; yaddaş sıxıntısı yarandıqda tutum yarıya endirilir. `reclaim(target_cnt)` funksiyası ilə keş əl ilə də kiçildilə bilər.
- `sweep_expired(now_ms)` fəaliyyətsiz pəncərələri təmizləyir; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` DROP və uzaq DDL əməliyyatları zamanı keşi etibarsızlaşdırmaq üçün istifadə olunur, `clear()` isə bütün keşi təmizləyir.
- Eyni aktiv açar üzrə paralel təyinatlar yerli `SingleFlight` vasitəsilə bir yaddaş RPC-sində birləşdirilir və gözləyən nüsxələr yeni pəncərədən istifadə edir.

### Toplu təyinat və həyat dövrü

- `alloc_batch(key, kind, count, now_ms)`: keşdə kifayət qədər qalıq varsa, aralıq birbaşa bölünür; kifayət etmədikdə `step.max(count.next_power_of_two()).max(count)` əsasında bir dəfəyə götürülür. Bu, ardıcıl və ciddi şəkildə artan aralığın qaytarılmasını təmin edir. Növün qalan payı çatmırsa, `Overflow` qaytarılır və keşdə qalan ID-lər bir sətirlik təyinat üçün saxlanılır.
- `try_rollback_last(key, allocated_id)`: yalnız həmin ID yerli pəncərədə təhvil verilmiş sonuncu qiymət qaldıqda `next` dəyərini geri çəkir və `ON CONFLICT` yenidən cəhdlərində istifadə olunur.
- `rebase(key, kind, min_next_val, now_ms)`: yaddaşdakı su səviyyəsini monoton şəkildə irəli aparır və qaytarılan su səviyyəsi ilə yerli pəncərəni sinxronlaşdırır; açıq `INSERT`, `setval` və `RESTART` əməliyyatlarından sonra toqquşma baş vermir. Yerli pəncərənin sonu su səviyyəsinə uyğun olaraq qaldırılır; növün yuxarı həddinə çatdıqda isə mənasız yaddaş sorğuları göndərilmir.

### Yaddaş

- Açar: `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: `SYS_AUTOID` üzrə eyni `start_ts` ilə əvvəl oxuyub sonra yazır; yox sətir üçün `Assertion::NotExist`, mövcud sətir üçün isə `Assertion::Exist` istifadə olunur. Ziddiyyətdən sonra 1–16 millisekundluq məhdud təsadüfi gecikmə ilə yenidən cəhd edilir; ən çox 16 dövrə icazə verilir və bütün cəhdlər tükəndikdə `40001` qaytarılır.
- `AutoIdStore::fetch_add_budget`: çağırış tərəfinin `TimeoutBudget` göstəricisini oxuma, əvvəlcədən yazma və təsdiqləmə mərhələlərinə ötürür; hər dövrün əvvəlində son müddəti yoxlayır və vaxt bitdikdə `57014` qaytarır.
- `MemAutoIdStore`: sınaqlar və tək maşın rejimi üçün tək iplikli yaddaş implementasiyasıdır; `pause_next_fetch()` yalnız yaddaş implementasiyasında mövcud olan deterministik sınaq qoşasıdır.
- `SysIdAllocator`: eyni adaptiv pəncərə keşi əsasında cədvəl, şema, görünüş, sıra, OID, sətir nömrəsi, GIN sənəd nömrəsi, GC vəzifəsi nömrəsi və DDL işi nömrəsi təyinatı təmin edir; bütün vəziyyətsiz düyünlər eyni su səviyyəsi sətrini paylaşır.

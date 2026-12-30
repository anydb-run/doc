# anydb_ddl

anydb üçün onlayn DDL və materiallaşdırılmış görünüşlərin yenilənmə qatı.

`DdlJob` `hash64(org_id)` əsasında `SYS_DDL_JOB`-un bir neçə fraqmentinə paylanır; müxtəlif təşkilatların `CREATE`, `ALTER`, `DROP` əməliyyatları ayrı-ayrı açarlardan istifadə edir, qlobal kilid və isti sətirlər yoxdur.

`TRUNCATE` və `DROP TABLE` yalnız bir kataloq tranzaksiyasında fiziki cədvəl nömrəsini və ya əhatə dairəsini dəyişdirir, cədvəl təsvirini çıxarır, köhnə sətir aralıqlarını və bütün indeks aralıqlarını GC növbəsinə yazır. Aralıqların məhv edilməsini hər Keyspace-dəki `GcCoordinator` idarə edir: yalnız PD API v2-nin GC təhlükəsizlik nöqtəsi və xidmət təhlükəsizlik nöqtəsi `drop_ts`-i keçdikdən sonra `unsafe_destroy_range` çağırılır; buna görə də ön plan icra müddəti cədvəlin ölçüsündən asılı deyil.

`CREATE INDEX` dörd mərhələdə irəliləyir: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`. `WriteOnly` mərhələsindən başlayaraq yeni yazılışlar indeksi saxlayır, `WriteReorg` zamanı mövcud sətirlər məhdud tranzaksiyalarla yenidən doldurulur, yalnız `Public` optimallaşdırıcı üçün görünür və hər mərhələnin irəliləyişi `SYS_DDL_JOB`-a yazılır.

`ADD COLUMN DEFAULT <sabit>` yalnız `ColumnMeta::default_val`-ı yeniləyir və `table_version`-u artırır; oxuma tərəfi sütunu standart dəyərlə tamamlayır, skanlama tələb olunmur. `random()`, ardıcıllıqlar və digər dəyişkən standart dəyərlər məhdud partiyalarla yenidən doldurulur.

`ALTER TABLE` yalnız kataloq təsvirini və OID uyğunlaşdırmasını yenidən yazır; fiziki cədvəl nömrəsinin və ya əhatə dairəsinin dəyişdirilməsi qadağandır; fiziki kimliyi dəyişdirmək üçün mütləq `TRUNCATE` istifadə edilməlidir.

Ortaq Region-dan istifadə edən Mode A cədvəlləri Region-u dondurmadan `StaleRead(target_ts)` və tranzaksiya fərqlərinin geri yazılması üsulundan istifadə edir; yalnız eksklüziv fiziki cədvəllər administrator icazəsi verildikdə və `target_ts >= gc_safe_point` olduqda Region səviyyəli flashback çağırır.

Materiallaşdırılmış görünüşlər atomik cədvəl dəyişdirməli tam yenilənməni, həmçinin yeganə açar üzrə xarici birləşməyə əsaslanan paralel yenilənməni dəstəkləyir. Paralel yenilənmə zamanı hər iki tərəfin anbarları yeganə açar üzrə səhifələrlə oxunur və minimal fərqlər məhdud tranzaksiyalarla təsdiqlənir; heç bir anbar bütövlükdə yaddaşa oxunmur. CDC artımlı saxlanması yalnız cəbri olaraq saxlanıla bilən sorğuları qəbul edir və çoxdüyünlü yenilənməni `SYS_IVM_LEASE`-in tək yazıçı lizinqi ilə hasarlayır.

Bütün kataloq yazılışları öz `commit_ts`-i ilə eyni tranzaksiyada təsdiqlənir; CDC-nin müşahidə etdiyi struktur dəyişiklikləri və DML-lər ciddi şəkildə təsdiqləmə sırası ilə düzülür.

## İstifadə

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
  // Eyni təşkilata aid DDL-lər ardıcıl icra olunur, digər fraqmentlər təsirlənmir.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Arayüz

### Fraqment növbələri

- `DdlQueue::new`, `shard_of`: təşkilata görə sabit fraqmentlərə heşlənir.
- `DdlQueue::submit`, `next`, `pending`, `complete`: fraqment daxilindəki tapşırıqların yazılması, oxunması və silinməsi.
- `DdlQueue::try_lease`: bir fraqmenti lizinqə götürür; müxtəlif fraqmentlər eyni anda lizinqə götürülə bilər.

### Cədvəlin yenidən qurulması və geri qazanılması

- `DdlExecutor::truncate_table`: Mode B yeni fiziki cədvəl nömrəsi ayırır, Mode A əhatə dairəsini irəlilədir və köhnə aralıqlara uyğun GC tapşırıqlarını qaytarır.
- `DdlExecutor::drop_table`: cədvəl təsvirini və OID uyğunlaşdırmasını çıxarır və bütün aralıqları qeydiyyata alır.
- `DdlExecutor::alter_table`: cədvəl versiyasını artırır və təsvirlə OID uyğunlaşdırmasını atomik şəkildə yenidən yazır; fiziki kimliyin dəyişməsi rədd edilir.
- `DdlExecutor::create_index`: onlayn indeks yaradır və yekun təsviri, yenidən doldurulan sətr sayını, `job_id`-ni və fraqmenti qaytarır; uğursuzluq zamanı tapşırıq `Failed` kimi işarələnir, təsdiqlənmiş mərhələlər isə buna əsasən davam etdirilə bilər.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP`, `TRUNCATE` təsdiqlənərkən müvafiq cədvəlin məntiqi bayt sayğacını sıfırlayır; hesablama tərəfi sürüşmə üzrə hesablaşmanı gözləməli olmur.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: aralıqları yalnız təhlükəsizlik nöqtəsi `drop_ts`-i keçdikdən sonra silir.
- `GcQueue::acquire_lease`: kataloq sətirlərinin müqayisə edib yazma əməliyyatı ilə lizinq əldə edir və ya onu uzadır; paralel rəqabət zamanı yalnız bir nüvə uğur qazanır, vaxtı keçmiş lizinq isə daha yüksək `lease_epoch` ilə hasarlanır.
- `prefix_next`, `table_range`: daşma yaratmayan aralıq yuxarı həddi; `i64::MAX` olduqda `b'u'` ilə bitir.

### Sütunlar və bərpa

- `DdlExecutor::add_column`: sabit standart dəyərlər birbaşa kataloqa yazılır; dəyişkən standart dəyərlər isə `BackfillJob` qaytarır.
- `DdlExecutor::run_backfill`: yerli Region keşinə uyğun skanlama tapşırıqlarını bölür və mövcud sətirləri partiyalarla yenidən yazır; sorğular `not_fill_cache` və `internal_ddl` mənbə işarələrini daşıyır, yazma toqquşması zamanı partiyalar kiçildilərək təkrar cəhd edilir, dövrələr arasında əməkdaşlıqla planlaşdırmaya yol verilir və bütün proses `TimeoutBudget` ilə məhdudlaşdırılır.
- `DdlExecutor::flashback_shared`: `StaleRead` skanlaması və fərqlərin geri yazılması üsulundan istifadə edir; sətirlər və bütün ikinci dərəcəli indekslər eyni tranzaksiyada bərpa olunur və Region dondurulmur.
- `DdlExecutor::flashback_isolated`: administrator icazəsini və təhlükəsizlik nöqtəsini yoxladıqdan sonra `RegionFlashbackHook`-u çağırır.
- `load_table`: kataloq obyekt açarı ilə cədvəlin ən son təsvirini oxuyur.

### Materiallaşdırılmış görünüşlər və artımlı saxlama

- `MatView`: görünüş identifikatoru, adı, görünən fiziki cədvəl, monoton yenilənmə nəsli, doldurulub-doldurulmadığı və namizəd yeganə indekslər siyahısı; `MatView::new` doldurulmuş görünüş yaradır, `MatView::new_without_data` isə doldurulmamış görünüş yaradır.
- `UniqueIndex`, `UniqueIndexSpec`: paralel yenilənmə üçün tələb olunan yeganə indeks təsvirləri; yalnız etibarlı, qismən olmayan, gecikdirilməmiş və ifadəli olmayan sadə sütun yeganə indeksləri fərq uyğunlaşdırması üçün istifadə edilə bilər.
- `validate_concurrent`: doldurulmamış görünüşlərin və ya uyğun yeganə indeksi olmayan paralel yenilənmələrin qarşısını alır və `55000` qaytarır.
- `refresh_full`: `phys_table_id`-ni atomik şəkildə dəyişir, köhnə cədvəlin aralıqlarını gecikdirilmiş geri qazanma üçün `DestroyHost`-a təhvil verir və yenilənmə nəslini irəlilədir.
- `refresh_concurrently`: unikal açar əsasında səhifələndirilmiş şəkildə köhnə və yeni snapşotları oxuyur, minimum fərqləri həddi məhdud transaksiya ilə təsdiqləyir; `begin_refresh` əvvəlcə görünüşə xas yeniləmə barrikadasını tutur, ikinci eyni vaxtdakı yeniləmə birbaşa `RefreshEpochChanged` alar, əməliyyat yarım qalarsa barrikadayı buraxır və görünüş üçün tam yenidən yükləmə tələb olunduğunu qeyd edir, beləliklə görün cədvəlinin işarəsiz yarımçıq yenilənmə vəziyyətində qalmasının qarşısını alır.
- `MatViewHost`: cədvəl dəyişmə, ortaq oxu vaxt damğaları, səhifə-səhifə snapşot skanlanması, tək transaksiya ilə fərq tətbiqi, yeniləmə barrikadasının tutulması və uğursuzluqda buraxılması üçün host rolunu icra edən komponent; fərq tətbiqi zamanı `expected_phys_table_id` və `expected_refresh_epoch` mütləq yoxlanmalıdır.
- `ViewShape`, `action_for`: sorğunun artım şəkildə saxlanmağa uyğub-uyğun olmadığını müəyyən edir; tək cədvəl filteri/proyeksiyası, həddi məhdud əsas-ixtiyarli daxil bağlantı və `COUNT`/`SUM`/`AVG` üçün `Delta` yaradılır, qalan hallarda tam yeniləməyə keçilir.
- `ivm_lease_key`: artım saxlanma icazəsi `SYS_IVM_LEASE`-də saxlanılır, açar təşkilat, məlumat bazası və görünüşdən ibarətdir.
- `acquire`, `renew`, `mark_applied`, `release`: müqayisə və yazma əsasında icazəni saxlayır; `acquire` sıfır sahib sentineli rədd edir (`22023` qaytarır), müddəti keçən icazə daha yüksək epoch ilə devralınır, köhnə yazıcı isə növbəti yazı zamanı barrikada ilə əngəllənir.

# anydb_store

anydb üçün sətr saxlanması və tranzaksiya marşrutlaşdırması.

Sətr məlumatları TiKV Row Format v2 əsasən kodlaşdırılır və CRC32 yoxlaması ilə yanaşı verilir; `values` daxilində etiketlərdən təmizlənmiş v2 yükləməsi yerləşir (tam ədədlər minimal en ilə kiçik-tamam, sürüşən vergul ədədləri 8 baytlıq müqayisəli kodlaşdırma, mətnlər və vektorlar ilkin baytlar kimi), TiKV `write_v2_as_datum` ilə uyğun gəlir; yoxlama baytları isə `encode_for_checksum`-un `i64_le`, `u64_le`, `u32_le(len) || raw` qaydasına əsasən hesablanır. Yoxlama birbaşa ilkin yükləmə kəsiyində yenidən hesablanaşır, qismən sütun proyeksiyası tələb edilməyən sütunları dekodlaşdırmır və ya kopyalamır. Oxuma zamanı sütun maskası üzrə proyeksiya edilir, tapılmayan sütunlar avtomatik `ColumnMeta::default_val` qiymətini alır, beləliklə `ADD COLUMN DEFAULT <sabit>` mövcud sətrlərin yenidən yazılmasını tələb etmir.

Mode A ümumi cədvəllərinin hər oxuma-yazma açarı `_scope_id` daşıyır; skan intervalı `[0x04 || scope, 0x04 || (scope + 1))` sərhədlərinə qısqırılır, orqanlar arasında xaç oxuma baş vermir.

Tranzaksiya qatı pesimist, optimist və konveyer formada üç rejimi bərabər idarə edir: tək açar nöqtə qəlibi `WakeUpModeForceLock`-dan istifadə edir, çox açarlı partlayış qəlibi `WakeUpModeNormal`-dan; `FOR SHARE` / `FOR KEY SHARE` TiKV 9 ümumi qəlibinə xəritələnir, `FOR UPDATE` / `FOR NO KEY UPDATE` isə ekskluziv qəlibinə, hər ikisi `NOWAIT` və `SKIP LOCKED`-i dəstəkləyir.

`READ COMMITTED` defolt rejimdə `RcCheckTs` aktivdir: toqquşma `TimeoutBudget` daxilində məhdud təkrardan keçir; səhifəli skan vaxt damqasını yeniləyən zaman bütün skanı yenidən başladır, beləliklə eyni ifadə fərqli səhifələrdə fərqli snapşot görmür.

`SAVEPOINT` lokal üstə qatda dərinlik üzrə yazma əməliyyatlarını, `NOTIFY` bildirişlərini və hər açar üçün qəlib gücünü saxlayır; alt tranzaksiyanın geri qaytarılması yalnız bu qata əlavə edilmiş sətr qəliblərini azad edir; bu qat xarici ümumi qəlibi ekskluziv qəlibə yüksəltdikdə, geri qaytarma qəlibi ümumi qəlibə aşağı salır, xarici qəlib isə dəyişməz qalır. Azad edilməli qəliblər heş çoxluğu ilə dublikatlaşdırılır, geri qaytarma dərdi bu qatdakı qəlib sayına düz mütənasibdir.

`SERIALIZABLE` nöqtə oxuma açarlarının `Mutation::Lock` qəlibləri və cədvəl səviyyəli `SYS_SSI_EPOCH` versiya sətiri yoxlaması vasitəsilə commit zamanı konkurrent yazma əyiliyini rədd edib `40001` qaytarır. Oxuma dəsti qəlibləri və epox sətirlərinin əvvəlcədən yazılması `DoConstraintCheck` ilə yanaşı aparılır, beləliklə TiKV 9 versiya toqquşması yoxlamasını atlamır. `SqlTxn::scan*` birbaşa çağırıldıqda epoxlar interval prefiksi üzrə qeydiyyatdan keçir: işarəsiz və ya ictimai əmələnmə başlıq açarı ilə Mode A sərhədi bayt səviyyəsində fərqləndirilmədiyi üçün, həm sərhədsiz, həm də namizəd sərhəd epoxları eyni anda qeydə alınır, beləliklə Mode B skanı cədvəl səviyyəli fantom oxumanı buraxmır. Eyni cədvəl və ya sərhəd üçün epox yalnız bir dəfə oxunur.

## İstifadə

Aşağıdakı nümunə `mock` xüsusiyyətini aktivləşdirib proses daxilində simulasiya klasterini birbaşa idarə edir:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Yazma lokal üstə qatda qalır, commit zamanı TiKV-ya daxil olur.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## İnterfeys

### Sətr saxlanması

- `TableStore::new`: cədvəl təsviri və başlıq açar sütunlarını bağlayır, fiziki cədvəl nömrəsini və Mode A sərhədini yoxlayır.
- `TableStore::row_key`, `row_range`: sərhədlə sətr açarı və intervalı.
- `TableStore::get`, `batch_get`, `scan`: sütun maskası üzrə oxuma, tapılmayan sütunlar üçün katalog defolt qiyməti əlavə olunur; `batch_get` əvvəlcə tranzaksiya üstə qatını yoxlayır, qalan açarlar bir snapşot partlayış oxumasında birləşdirilir, `BatchPointGet` və `IndexLookUp` cədvələ qayıdış üçün istifadə olunur.
- `TableStore::scan_index`: ikinci dərəcə indeksini skan edir; `SERIALIZABLE` altında cədvəl səviyyəli predikat versiyası eyni anda qeydiyyatdan keçir. Açar intervalı `Included` / `Excluded` son nöqtələri yarım-açıq skan sərhədlərinə çevirir.
- `TableStore::put_row`, `insert`, `update`, `delete`: yazma əməliyyatları və ikinci dərəcə indeksinin idarə edilməsi; `put_row` indeksi idarə etmir; `tier_policy` yazmanı rədd etdikdə `Error::ReadOnlyTier` (`25006`) qaytarır. `insert` başlıq açar və aşağı salınmamış `NULL` unikal indeks açarları üçün `Assertion::NotExist` əlavə edir, təkrar insert əvvəlcədən yazma tərəfindən rədd olunur. Silmə və yeniləmə oxunmuş ilkin sətr uzunluğundan yenidən istifadə edir; silmə yalnız açar və predikat üçün zəruri sütunları dekodlaşdırır; örtmə indeksinin silinməsi yalnız `IndexSpec::key_of` vasitəsilə açar qurur, beləliklə `INCLUDE` sütunlarının silmə proyeksiyasına daxil edilməsi tələb olunmur.
- `TableStore::prepare_backfill`: onlayn indeks qurma üçün yenidən istifadə oluna bilən indeks spesifikasiyası yaradır, DDL geri doldurma üçün sətr-sətr yenidən istifadə olunması təmin edilir.
- `encode_row`, `decode_row`: Row v2 kodlaşdırma/dekodlaşdırma; yükləmə etiketlərdən təmizlənir, `decode_row` TiKV qaydasına əsasən ilkin yükləmə üzrə CRC32-ni yenidən hesablayır.

### Tranzaksiyalar

- `SqlTxn::begin_mock`, `begin_tikv`: tranzaksiya yaradır, `SqlTxnCfg` izolasiya səviyyəsini, konkurrent rejimini, `txn_source`-u və vaxt keçməsi büdcəsini təyin edir. `begin_mock` yalnız `mock` xüsusiyyəti aktiv olduqda kompilasiya olunur; istehsalat quruluşu defolt olaraq proses daxilində simulasiya klasterini daxil etmir.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: nöqtə oxuma əvvəlcə üstə qatı yoxlayır, sonra TiKV snapşotunu oxuyur; `batch_get` yalnız üstə qatda tapılmayan açarları bir partlayış snapşot oxumasına göndərir; skan səhifə üzrə oxuyub lokal yazmaları birləşdirir, lokal silmə nəticəni `limit`-dən aşağı salmur; konveyer təmizləmə yazmasından sonra diapazon skanı dəstəklənmir.
- `SqlTxn::lock_key_li`, `get_for_update`: `LockStrength` və `LockWait` üzrə qəlibləyir; `NoWait` `55P03` qaytarır, `SkipLocked` toqquşan açarları atlayır.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: alt tranzaksiya yazmaları və bildiriş buferləri; əsas dərinlik üstə qat ləğv jurnalını qeyd etmir, `RELEASE` və `ROLLBACK TO` alt tranzaksiya jurnalını birbaşa çıxarıb valideyn qata birləşdirir, hər açar üçün klon yaratmur.
- `SqlTxn::flush_chunk`: yalnız pessimist kilidlər və saxlama nöqtələri olmadığı halda axın yuyulması aktivləşdirilir; yuyulmadan sonra `ROLLBACK TO SAVEPOINT` rədd edilir.
- `SqlTxn::commit`, `rollback`: commitdən əvvəl SSI yoxlaması həyata keçirilir, rollback zamanı bütün kilidlər dərhal buraxılır. Həqiqi TiKV `start_ts` üzərindəki `RcCheckTs` nöqtə oxuma dəstini eyni anda paralel commit-ləri bir dəfədə müəyyən etmək üçün istifadə edir, əlavə PD vuruş damğası tələb olunmur; simulyator lokal versiya cədvəlindən sorğu göndərir.
- `SqlTxn::attach_schema_validator`: düyünün lokal icazə sübutunu bağlayır; icazə qüvvədədirsə və versiya uyğundursa, commit zamanı kataloq oxuma atlanır, mürəkkəb və ya versiya uyğunlaşmırsa, avtoritar kataloq qorunma yoxlamasına geriyə qaytarılır.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: saxlama nöqtəsi dərinliyinə görə `UsageDelta` (sətir baytları, indeks baytları, yazılmış sətir sayı) qeydə alınır; `RELEASE` birləşdirir, `ROLLBACK TO` ləğv edir, yalnız `COMMIT`-in `TxnOutcome.usage`-ında qatlanır.

### Həllət və Xətalər

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; uğursuzluqdan sonra yalnız rollback icazəlidir, xəta kodu `25P02`.
- `Error::sqlstate`: `40001` serializasiya uğursuzluğu, `55P03` kilid mövcud deyil, `57014` cümlə vaxt aşımı, `25P04` tranzaksiya vaxt aşımı, `25P03` tranzaksiya daxilində boş qalma vaxt aşımı, `25006` yalnız oxuma qatılaşması, `0A000` dəstəklənmir; sarılmış kataloq və indeks xətaları öz SQLSTATE-lərini saxlayır və `to_pg_diag().sqlstate` ilə uyğunluq göstərir.

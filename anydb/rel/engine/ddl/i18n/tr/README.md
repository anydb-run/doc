# anydb_ddl

anydb'nin çevrimiçi DDL ve materyalleştirilmiş görünüm yenileme katmanı.

`DdlJob`, `hash64(org_id)` ile `SYS_DDL_JOB` içindeki birden çok parçaya dağıtılır; farklı organizasyonların `CREATE`, `ALTER` ve `DROP` işlemleri kendi anahtar yollarını izler, küresel kilit veya sıcak nokta satırı bulunmaz.

`TRUNCATE` ve `DROP TABLE`, yalnızca tek bir dizin işleminde fiziksel tablo numarasını veya kapsamı değiştirir, tablo tanımını kaldırır ve eski satır aralıkları ile tüm indeks aralıklarını GC kuyruğuna yazar. Aralık silme işlemi, her Keyspace'teki `GcCoordinator` tarafından yönetilir: yalnızca PD API v2'nin GC güvenlik noktası ile hizmet güvenlik noktası `drop_ts` değerini aştıktan sonra `unsafe_destroy_range` çağrılır; bu nedenle ön yüzdeki işlem süresi tablo boyutundan bağımsızdır.

`CREATE INDEX`, `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` şeklinde dört aşamada ilerler: `WriteOnly` aşamasında yeni yazmaların indeksi sürdürmesi başlatılır, `WriteReorg` sırasında sınırlı işlemlerle mevcut satırlar geri doldurulur ve yalnızca `Public` aşaması optimizör tarafından görülebilir; her aşamanın ilerlemesi `SYS_DDL_JOB` içine yazılır.

`ADD COLUMN DEFAULT <sabit>` yalnızca `ColumnMeta::default_val` alanını günceller ve `table_version` değerini artırır; okuma tarafı varsayılan değeri kullanarak sütunu tamamlar, tarama gerekmez. `random()`, dizi gibi değişken varsayılan değerler sınırlı toplu işlemlerle geri doldurulur.

`ALTER TABLE` yalnızca dizin tanımını ve OID eşlemesini yeniden yazar; fiziksel tablo numarasının veya kapsamın değiştirilmesine izin verilmez. Fiziksel kimliğin değiştirilmesi için `TRUNCATE` kullanılmalıdır.

Paylaşılan Region'lardaki Mode A tabloları, Region'u dondurmadan `StaleRead(target_ts)` ve işlem farklarının geri yazılması yöntemini kullanır; yalnızca özel fiziksel tablolarda, yönetici yetkilendirmesi ve `target_ts >= gc_safe_point` koşulu sağlandığında Region düzeyinde flashback çağrılır.

Materyalleştirilmiş görünümler, atomik tablo değiştirmeyle tam yenilemeyi ve benzersiz anahtar dış birleşmesine dayalı eşzamanlı yenilemeyi destekler. Eşzamanlı yenileme, benzersiz anahtara göre her iki tarafın anlık görüntülerini sayfalayarak okur, sınırlı işlemlerle minimum farkı gönderir ve hiçbir anlık görüntüyü tamamıyla belleğe yüklemez. CDC artımlı bakımı yalnızca cebirsel olarak sürdürülebilir sorguları kabul eder ve çok düğümlü yenilemeyi `SYS_IVM_LEASE` tek yazar kiralama kilidiyle yönetir.

Tüm dizin yazmaları, kendi `commit_ts` değerleriyle aynı işlemde gönderilir; CDC tarafından görülen yapısal değişiklikler ve DML işlemleri kesinlikle gönderim sırasına göre sıralanır.

## Kullanım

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
  // Aynı organizasyondaki DDL işlemleri sıralı yürütülür, diğer parçalar etkilenmez.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Arayüzler

### Parça kuyrukları

- `DdlQueue::new`, `shard_of`: Organizasyona göre sabit parçalara dağıtım yapar.
- `DdlQueue::submit`, `next`, `pending`, `complete`: Parça içindeki görevleri yazar, okur ve siler.
- `DdlQueue::try_lease`: Tek bir parçayı kiralar; farklı parçalar aynı anda kiralanabilir.

### Tablo yeniden oluşturma ve geri kazanım

- `DdlExecutor::truncate_table`: Mode B'de yeni bir fiziksel tablo numarası atar, Mode A'da kapsamı ilerletir ve eski aralıklara karşılık gelen GC görevlerini döndürür.
- `DdlExecutor::drop_table`: Tablo tanımını ve OID eşlemesini kaldırır, ayrıca tüm aralıkları kaydeder.
- `DdlExecutor::alter_table`: Tablo sürümünü artırır ve tanımı ile OID eşlemesini atomik olarak yeniden yazar; fiziksel kimlik değişiklikleri reddedilir.
- `DdlExecutor::create_index`: Çevrimiçi indeks oluşturur; nihai tanımı, geri doldurulan satır sayısını, `job_id`'yi ve parçayı döndürür. Hata durumunda görevi `Failed` olarak işaretler; gönderilmiş aşamalar bu bilgiye göre yeniden başlatılabilir.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: `DROP` ve `TRUNCATE` işlemleri gönderildiğinde ilgili tablonun mantıksal bayt sayacını sıfırlar; faturalandırma tarafının sapma mutabakatını beklemesi gerekmez.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: Aralıkları yalnızca güvenlik noktası `drop_ts` değerini aştıktan sonra siler.
- `GcQueue::acquire_lease`: Dizin satırlarının karşılaştırmalı yazma işlemleriyle kiralama alır veya kiralamayı yeniler; eşzamanlı rekabette yalnızca bir çekirdek başarılı olur, süresi dolan kiralamalar daha yüksek `lease_epoch` değeriyle korunur.
- `prefix_next`, `table_range`: Taşma olmaksızın aralığın üst sınırı; `i64::MAX` olduğunda `b'u'` ile sonlanır.

### Sütunlar ve kurtarma

- `DdlExecutor::add_column`: Sabit varsayılan değerler doğrudan dizine yazılır; değişken varsayılan değerler bir `BackfillJob` döndürür.
- `DdlExecutor::run_backfill`: Yerel Region önbelleği boyunca tarama görevlerini böler ve mevcut satırları toplu işlemlerle yeniden yazar. İstekler `not_fill_cache` ve `internal_ddl` kaynak bayraklarını taşır; yazma çakışmasında toplu işlem boyutu küçültülerek yeniden denenir, döngüler arası iş birliğiyle zamanlayıcıya kaynak bırakılır ve tüm süreç `TimeoutBudget` ile sınırlandırılır.
- `DdlExecutor::flashback_shared`: `StaleRead` taraması ve farkların geri yazılmasıyla çalışır; satırlar ve tüm ikincil indeksler aynı işlemde kurtarılır, Region dondurulmaz.
- `DdlExecutor::flashback_isolated`: Yönetici yetkilendirmesini ve güvenlik koşullarını doğruladıktan sonra `RegionFlashbackHook` çağrılır.
- `load_table`: Dizin nesne anahtarına göre en güncel tablo tanımını okur.

### Materyalleştirilmiş görünümler ve artımlı bakım

- `MatView`: Görünüm kimliği, adı, görünen fiziksel tablo, monoton yenileme cebirsel sayısı, doldurulup doldurulmadığı ve aday benzersiz indeks listesi bilgilerini içerir; `MatView::new` doldurulmuş bir görünüm, `MatView::new_without_data` doldurulmamış bir görünüm oluşturur.
- `UniqueIndex`, `UniqueIndexSpec`: Eşzamanlı yenileme için gerekli benzersiz indeks tanımlarıdır; yalnızca geçerli, kısmi olmayan, gecikmeli olmayan ve ifade tabanlı olmayan basit sütun benzersiz indeksleri fark eşleştirmesi için kullanılabilir.
- `validate_concurrent`: Doldurulmamış görünümleri veya uygun benzersiz indeksi olmayan eşzamanlı yenileme girişimlerini reddeder ve `55000` döndürür.
- `refresh_full`: `phys_table_id` değerini atomik olarak değiştirir, eski tablo aralıklarını gecikmeli geri kazanım için `DestroyHost`'e devreder ve yenileme cebirsel sayısını ilerletir.
- `refresh_concurrently`: Eski ve yeni snapshotları benzersiz anahtar üzerinde sayfalama ile okur, minimal farkları sınırlı bir işlemle iletir; `begin_refresh` önce görünüm bazlı yenileme fence'ını işgal eder, ikinci eşzamanlı yenileme doğrudan `RefreshEpochChanged` alır, yarıda başarısızlık durumunda fence serbest bırakılır ve görünüm tam yeniden yükleme gerektirdiği yönünde işaretlenir; böylece görünür tablonun işaretsiz yarı-yenilenmiş durumda kalması önlenir.
- `MatViewHost`: Tablo değişimi, paylaşılan okuma zaman damgası, sayfalı snapshot taraması, tek işlemli fark uygulaması, yenileme fence'ı işgal ve başarısızlıkta serbest bırakma konularında host rolü; fark uygulaması `expected_phys_table_id` ile `expected_refresh_epoch` doğrulamalarını içermelidir.
- `ViewShape` ve `action_for`: Sorgunun artımlı olarak sürdürülebilirliğini belirler; tek tablo filtreli projeksiyon, sınırlı birincil–yabancı anahtar iç bağlantı ve `COUNT`/`SUM`/`AVG` için `Delta` üretilir, diğer durumlarda tam yenilemeye geri dönülür.
- `ivm_lease_key`: Artımlı bakım kira anahtarı `SYS_IVM_LEASE` içinde tutulur; anahtar, organizasyon, veritabanı ve görünümden oluşur.
- `acquire`, `renew`, `mark_applied`, `release`: Karşılaştır–yaz yöntemiyle kira yönetimi yapılır; `acquire` sıfır sahibi sentinel'ini reddeder (`22023` döndürür), süresi dolan kira daha yüksek bir epoch ile devralınır ve eski yazıcı bir sonraki yazım işleminde fence tarafından engellenir.

# anydb_store

anydb'nin satır depolaması ve işlem yönlendirmesi.

Satır verileri TiKV Row Format v2 ile kodlanır ve CRC32 doğrulaması eklenir; `values` içinde etiketleri kaldırılmış v2 yükü bulunur (tamsayılar minimum genişlikte little-endian, kayan noktalar 8 baytlık karşılaştırılabilir kodlama, metin ve vektörler ham bayt olarak), TiKV `write_v2_as_datum` ile uyumludur. Doğrulama baytları `encode_for_checksum` içindeki `i64_le`, `u64_le`, `u32_le(len) || raw` kurallarına göre hesaplanır. Doğrulama, ham yük dilimi üzerinden doğrudan yeniden hesaplanır; kısmi sütun projeksiyonları istenmeyen sütunları dekoder veya kopyalamaz. Okuma sırasında sütun maskesine göre projeksiyon yapılır, eksik sütunlar için otomatik olarak `ColumnMeta::default_val` alınır; bu nedenle `ADD COLUMN DEFAULT <sabit>` mevcut satırları yeniden yazmayı gerektirmez.

Mode A'da paylaşılan tabloların her okuma/yazma anahtarı `_scope_id` içerir; tarama aralığı `[0x04 || scope, 0x04 || (scope + 1))` içinde sınırlandırılır, organizasyonlar arası yanlış okuma olmaz.

İşlem katmanı karamsar, iyimser ve hat olmak üzere üç modu birleşik olarak yönetir: tek anahtarlı nokta kilidi `WakeUpModeForceLock` kullanır, çok anahtarlı toplu kilit `WakeUpModeNormal` kullanır; `FOR SHARE` / `FOR KEY SHARE` TiKV 9 paylaşımlı kilitlerine, `FOR UPDATE` / `FOR NO KEY UPDATE` hariç tutucu kilitlere eşlenir, her ikisi de `NOWAIT` ve `SKIP LOCKED` destekler.

`READ COMMITTED` varsayılan olarak `RcCheckTs`'i etkinleştirir: çakışmalar `TimeoutBudget` süresi içinde sınırlı sayıda yeniden denenebilir; sayfalı tarama, zaman damgası yenilendiğinde tüm taramayı yeniden başlatarak aynı ifadenin sayfalar arasında farklı anlık görüntüler görmesini engeller.

`SAVEPOINT`, yerel yığınlama katmanında derinliğe göre yazılanları, `NOTIFY` mesajlarını ve her anahtarın kilit gücünü kaydeder; alt işlemin geri alınması yalnızca bu katmanda eklenen satır kilitlerini serbest bırakır. Bu katman, dış katmandaki paylaşımlı kilidi hariç tutucu kilide yükselttiğinde, geri alma kilidi tekrar paylaşımlı kilide düşürür, dış katmandaki kilit değişmeden kalır. Serbest bırakılacak kilitler bir hash kümesiyle benzersizleştirilir, geri alma maliyeti bu katmandaki kilit sayısıyla doğru orantılıdır.

`SERIALIZABLE`, nokta okuma anahtarlarındaki `Mutation::Lock` ve tablo düzeyindeki `SYS_SSI_EPOCH` sürüm satır doğrulaması aracılığıyla, commit sırasında eşzamanlı yazma sapmalarını reddeder ve `40001` döndürür. Okuma kümesi kilitleri ve dönem satırı ön yazımı, TiKV 9'un sürüm çakışma denetimlerini atlamasını önlemek için `DoConstraintCheck` içerir. Doğrudan `SqlTxn::scan*` çağrıldığında, tarama aralığının ön ekiyle dönem kaydı yapılır: işaretsiz veya ortak anahtarlı birincil anahtarlar ile Mode A kapsamları bayt düzeyinde ayırt edilemediğinden, hem kapsamsız hem de aday kapsamlı dönemler birlikte kaydedilir; bu, Mode B taramalarının tablo düzeyindeki hayali okumaları kaçırmasını önler. Aynı tablo veya kapsam için dönem yalnızca bir kez okunur.

## Kullanım

Aşağıdaki örnek `mock` özelliğini etkinleştirerek işlem içi simüle edilmiş kümeyi doğrudan çalıştırır:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Yazma işlemleri yerel yığınlama katmanında kalır, yalnızca commit edildiğinde TiKV'ye girer.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Arayüz

### Satır depolaması

- `TableStore::new`: Tablo tanımını ve birincil anahtar sütunlarını bağlar, fiziksel tablo numarasını ve Mode A kapsamını doğrular.
- `TableStore::row_key`, `row_range`: Kapsam bilgisiyle birlikte satır anahtarı ve aralığı.
- `TableStore::get`, `batch_get`, `scan`: Sütun maskesine göre okuma yapar, eksik sütunlar için dizin varsayılan değerlerini doldurur; `batch_get` önce işlem yığınlama katmanını kontrol eder, kalan anahtarları tek bir anlık görüntü toplu okumasında birleştirerek `BatchPointGet` ve `IndexLookUp`'un tabloya geri dönerek veri almasını sağlar.
- `TableStore::scan_index`: İkincil indeksi tarar; `SERIALIZABLE` modunda tablo düzeyindeki predikat sürümünü de kaydeder. Anahtar aralığı `Included` / `Excluded` uç noktaları yarı açık tarama sınırlarına dönüştürür.
- `TableStore::put_row`, `insert`, `update`, `delete`: Yazma ve ikincil indeks bakımı; `put_row` indeksi yönetmez; `tier_policy` yazmayı reddettiğinde `Error::ReadOnlyTier` (`25006`) döndürür. `insert`, birincil satır anahtarı ve düşürülmemiş `NULL` benzersiz indeks anahtarlarına `Assertion::NotExist` ekler; yinelenen ekleme ön yazım sırasında reddedilir. Silme ve güncelleme, okunmuş orijinal satır uzunluğunu yeniden kullanır; silme yalnızca anahtar ve predikat için gerekli sütunları dekoder; kapsayan indeks silme işlemleri yalnızca `IndexSpec::key_of` ile anahtar oluşturduğundan `INCLUDE` sütunları silme projeksiyonuna dahil edilmemektedir.
- `TableStore::prepare_backfill`: Çevrimiçi indeks oluşturma için yeniden kullanılabilir indeks özellikleri üretir; DDL geri doldurma işlemlerinin satır satır yeniden kullanması için hazırlar.
- `encode_row`, `decode_row`: Row v2 kodlama ve kod çözme; yükten etiketler kaldırılır, `decode_row` TiKV kurallarına göre ham yükün CRC32 değerini yeniden hesaplar.

### İşlemler

- `SqlTxn::begin_mock`, `begin_tikv`: İşlem oluşturur; `SqlTxnCfg` ile izolasyon seviyesi, eşzamanlılık modu, `txn_source` ve zaman aşımı bütçesi belirlenir. `begin_mock` yalnızca `mock` özelliği etkinleştirildiğinde derlenir; üretim derlemeleri varsayılan olarak işlem içi simüle edilmiş kümeyi içermez.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: Nokta okumalar önce yığınlama katmanını kontrol eder, ardından TiKV anlık görüntüsünü okur; `batch_get` yalnızca yığınlama katmanında bulunamayan anahtarları tek bir toplu anlık görüntü okumasına gönderir; tarama sayfalı okuma yapar ve yerel yazmaları birleştirir, yerel silme işlemleri sonucu `limit` değerinin altına düşürmez; hatlı yazma sonrası aralık taraması desteklenmediği için desteklenmeyen işlem olarak döndürülür.
- `SqlTxn::lock_key_li`, `get_for_update`: `LockStrength` ve `LockWait` değerlerine göre kilitlendirme yapar; `NoWait` `55P03` döndürür, `SkipLocked` çakışan anahtarları atlar.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: Alt işlem yazma ve bildirim tamponlama işlemleri; temel derinlik yığınlama katmanının üstündeki geri alma günlüklerini kaydetmez, `RELEASE` ve `ROLLBACK TO` alt işlem günlüğünü doğrudan kaldırarak üst katmana aktarır, her anahtar için klonlama yapmaz.
- `SqlTxn::flush_chunk`: Yalnızca karamsar kilit ve savepoint bulunmadığında pipeline yazma etkinleştirilir; yazma işleminden sonra `ROLLBACK TO SAVEPOINT` reddedilir.
- `SqlTxn::commit`, `rollback`: Commit öncesinde SSI doğrulaması yapılır, rollback sırasında tüm kilitler derhal serbest bırakılır. Gerçek TiKV, `start_ts` üzerindeki `RcCheckTs` nokta okuma kümesini kullanarak eşzamanlı commit'leri tek seferde tespit eder ve ek PD zaman damgası talep etmez; simülatör yerel sürüm tablosunu sorgular.
- `SqlTxn::attach_schema_validator`: Düğümün yerel kira kanıtını bağlar; kira geçerli ve sürüm tutarlı olduğunda commit sırasında dizin okuması atlanır, kira süresi dolduğunda veya sürüm uyuşmadığında yetkili dizin bariyeri kontrolüne geri dönülür.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: Savepoint derinliğine göre `UsageDelta` (satır baytı, indeks baytı, yazılan satır sayısı) kaydedilir; `RELEASE` sırasında birleştirilir, `ROLLBACK TO` sırasında atılır ve yalnızca `COMMIT`'in `TxnOutcome.usage` alanına indirgenir.

### Durum ve Hatalar

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; hata sonrası yalnızca rollback'e izin verilir, hata kodu `25P02`.
- `Error::sqlstate`: `40001` serileştirme hatası, `55P03` kilit kullanılamaz, `57014` ifade zaman aşımı, `25P04` işlem zaman aşımı, `25P03` işlem içi boşta kalma zaman aşımı, `25006` salt okunur katman, `0A000` desteklenmiyor; kapsanan dizin ve indeks hataları kendi SQLSTATE değerlerini korur ve `to_pg_diag().sqlstate` ile tutarlıdır.

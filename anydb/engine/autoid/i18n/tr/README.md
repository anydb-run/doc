# anydb_autoid

anydb'nin uyarlanabilir otomatik artırılan ID tahsisi ve sınırlı bellek penceresi.

Her dizi, bellekte daha önce alınmış ID'lerden oluşan bir aralığı tutar; sıradan ekleme işlemleri artık TiKV'e erişmez. Pencere tükendiğinde yalnızca bir kez koşullu güncelleme kullanılarak bir sonraki aralık alınır. Adım boyutu 8'den başlar; 1 dakika içinde tükenirse iki katına çıkar, boşta kalma zaman aşımından sonra ise fiili kullanıma göre küçültülür. Bu sayede toplu eklemeler az sayıda RPC ile gerçekleştirilirken, yeniden başlatma veya silme sonrası oluşan boşluklar da minimuma indirilir.

Pencereler, sabit kapasiteli bir LRU yapısında saklanır. Tek bir çekirdek en fazla `65536` diziyi kalıcı olarak tutabilir; bu nedenle kiracı sayısındaki artış yığın bellek kullanımını yükseltmez.

## Kullanım

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Çakışma durumunda tüketilmemiş son ID'yi yeniden denerken yerinde geri kazanım yapılır, boşluk bırakılmaz.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Çok satırlı INSERT işlemleri tek seferde ardışık bir aralık alır.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` çağırıcı tarafından iletilir; testlerde TTL sınırları hassas bir şekilde kontrol edilebilir. Üretim ortamında ise monoton milisaniye saati kullanılır.

## Arayüz

### Pencere ve adım boyutu

- `AutoIdKey`: `AutoIdKey::system(kind, tenant_id, db_id)` veya `AutoIdKey::column(tenant_id, db_id, table_id, col_id)` ile oluşturulur. Sütun dizileri, 31 bitlik tablo numarası ile 32 bitlik sütun numarasını `seq_id` içine kodlar; sistem tanımlayıcı alanı en yüksek bitiyle işaretlenir. `from_raw(tenant_id, db_id, seq_id)`, `SYS_AUTOID`'den çıkarılan üçlüyü kullanarak aynı anahtarı yeniden oluşturur.
- `AutoIdKind`: `Int2` / `Int4` / `Int8`, SQL dizilerine karşılık gelir; `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` ise küme genelindeki tanımlayıcı alanlara karşılık gelir.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Soğuk başlangıçta `step = 8` olur; pencere TTL süresi içinde tükenirse `step = (step * 2).min(max_step)` olarak ayarlanır.
- TTL süresi dolmuş ancak pencere henüz tükenmemişse kalan ID'ler atılır: Tüketilmemiş veya iki TTL süresince boşta kalmışsa adım 8'e sıfırlanır; yarısından fazlası tüketilmişse eşik civarında salınımı önlemek için mevcut adım korunur; aksi takdirde `used.next_power_of_two()` ile bir seviye küçültülür.
- Her alım işlemi `type_max - current` değerine göre sınırlandırılır ve asla sütun türünün üst sınırını aşmaz. Gerçekten tükendiğinde `AutoIdErr::Overflow` döndürülür ve SQLSTATE değeri `22003` olur.

### Sınırlı önbellek

- `BoundedAutoIdCache`: `hio_slab::Slab` yuvaları, dahili `u32` çift yönlü bağlı liste ve `ihash::HashMap` dizininden oluşur; isabet, ekleme ve silme işlemlerinin tümü O(1)'dir.
- `hio::try_register_reclaim` kaydedilir, bellek baskısı altında kapasite yarıya düşürülür; `reclaim(target_cnt)` ile aktif olarak budanabilir.
- `sweep_expired(now_ms)` boşta bekleyen pencereleri temizler; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` DROP ve uzak DDL geçersiz kılma işlemlerinde kullanılır, `clear()` tüm önbelleği boşaltır.
- Aynı sıcak anahtarın eşzamanlı tahsisleri yerel `SingleFlight` aracılığıyla tek bir depolama RPC'sine birleştirilir; bekleyenler yeni pencereyi paylaşır.

### Toplu İşlemler ve Yaşam Döngüsü

- `alloc_batch(key, kind, count, now_ms)`: önbellek kotası yeterliyse doğrudan ayrılır; yetersizse `step.max(count.next_power_of_two()).max(count)` formülüyle tek seferde tahsis edilir, döndürülen aralığın sürekli ve katı şekilde artan olması garantilenir; tip kotası yetersizse `Overflow` döndürülür ve önbellekteki kalan ID'ler satır bazlı tahsis için korunur.
- `try_rollback_last(key, allocated_id)`: yalnızca söz konusu ID yerel pencerenin son teslim edilen değeri olarak kaldığında `next` geri alınır; `ON CONFLICT` yeniden denemeleri için kullanılır.
- `rebase(key, kind, min_next_val, now_ms)`: depolama su seviyesini monotone olarak ileri sürer ve döndürülen su seviyesiyle yerel pencere senkronize edilir; açık `INSERT`, `setval`, `RESTART` sonrası çakışma olmaz. Yerel pencere ucu su seviyesine senkronize olarak yükseltilir; tip üst sınırına ulaşıldığında gereksiz depolama istekleri gönderilmez.

### Depolama

- Anahtar `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be` şeklindedir.
- `TiKvAutoIdStore`: `SYS_AUTOID` üzerinde aynı `start_ts` ile önce oku sonra yaz; eksik satır için `Assertion::NotExist`, mevcut satır için `Assertion::Exist` kullanılır; çakışma sonrası 1–16 ms sınırlı salınımlı geri çekilme ile yeniden deneme yapılır, en fazla 16 tur, tükendiğinde `40001` döndürülür.
- `AutoIdStore::fetch_add_budget`: çağıran tarafın ifade `TimeoutBudget`'ı okuma, ön-yazma ve işlemlere aktarılır; her turun başında son tarih kontrol edilir, zaman aşımı durumunda `57014` döndürülür.
- `MemAutoIdStore`: tek iş parçacıklı bellek içi uygulama, test ve tek düğüm çalıştırma için; `pause_next_fetch()` yalnızca bellek içi uygulamanın sunduğu deterministik test kancasıdır.
- `SysIdAllocator`: aynı adaptif pencere önbelleği üzerinde tablo, şema, görünüm, dizinin, OID, satır numarası, GIN belge numarası, GC görev numarası ve DDL iş numarası tahsisi sağlar; tüm durum dışı düğümler aynı su seviyesi satırını paylaşır.

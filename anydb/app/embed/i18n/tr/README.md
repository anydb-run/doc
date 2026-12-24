# anydb

`anydb`, anydb'nin gömülü motor crate'idir: süreç içinde "bir Infra/CDC/GC çekirdeği + N adet SQL iş çekirdeği" bir araya getirir; dizinleri, yürütücüleri ve TiKV istemcisini doğrudan çağırarak PostgreSQL Wire kodlama/kod çözme katmanını atlar.

İki tür sorunu çözer:

- Uygulama veya testler, aynı süreç içinde gerçek bir çok kiracılı SQL motoru çalıştırmalı ve ağ ya da protokol ek yükü üstlenmemelidir;
- `anydbd` arka plan süreci, yeniden kullanılabilir bir çalışma zamanı temel yapısı gerektirir: çekirdek seçimi, bağlama, çekirdekler arası arıza yayını, ücretlendirme birleştirme ve zarif kapatma işlemlerinin tümü burada merkezileştirilmiştir.

## Hızlı başlangıç

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // 1 adet Infra çekirdeği ekleyerek toplam 3 çekirdek yapar
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` için her iş parçacığında yalnızca bir örnek yuvası bulunur. Tekrar oluşturma denemesi `Error::DuplicateInstance` döndürür; ilk örnek serbest bırakıldıktan sonra yeniden oluşturulabilir.

## Çekirdek Türleri

- `AnyDbInstance`: bir Infra çekirdeğine ve `worker_core_cnt` adet iş çekirdeğine sahiptir; çekirdek seçimi, sıralı CDC arıza yayını, ücretlendirme ve kontrol kuyruklarından sorumludur.
- `SessionHandle`: mevcut Reactor'a bağlı, `!Send` nitelikli gömülü bir SQL tutamacıdır. İfadeler `anydb_parser -> anydb_plan -> anydb_exec` zinciriyle yürütülür; sanal tablolar `anydb_sysview` tarafından sentezlenir, `EXPLAIN` ise `anydb_gen` tarafından işlenir. Çoklu tablo JOIN, `WHERE`, toplama, pencere fonksiyonları, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, açık işlemler ve genişletilmiş protokol parametreleri desteklenir.
- `PgOrgAuth`: `OrgPlane` tabanlı oturum açma ayrıştırma ve bağlantı kabul mekanizmasıdır; TLS SNI, `org` parametresi, `user@org` ve varsayılan kiracı sırasına göre yönlendirme yapar ve `SYS_CONN_LEASE` aracılığıyla kiracı/veritabanı/rol düzeyinde bağlantı kısıtlamalarını zorunlu kılar.
- `EmbedSqlSession`: `SqlSessionSpi` arayüzünü uygulayarak `pg/server` bileşeninin doğrudan PG Wire üzerinden bağlantı kurarak sürülmesini sağlar.
- `EmbedReplBackend`: `pg/repl` içindeki `ReplBackend` arayüzünü uygular; yuvalar ve anlık görüntü su seviyeleri, atomik karşılaştırma ve yerleştirme (CAS) işlemlerini gerçekleştirmek için iyimser Percolator işlemlerini kullanır; değişiklik akışı aynı anahtar uzayından gelen CDC'den beslenir.
- `UsageFlushMsg`: iş çekirdekleri tarafından `hio::chan` aracılığıyla Infra çekirdeğine gönderilen `Copy` ücretlendirme dilimleridir.

## Özellik anahtarları

`pg` özelliği, tam SQL yürütme zincirini, Tier-2, tam metin arama ve bölümlendirme özelliklerini etkinleştirir; ayrıca `sql/*`, `anydb_fts` ve `anydb_partition` gibi bağımlılıkları da dahil eder. `mariadb`, `oracle` ve `valkey` ise şu anda yalnızca kendi `EngineModuleSpi` tanımlayıcılarını kaydeder ve SQL yığınına dahil edilmez.

Yalnızca PostgreSQL dışı bir motora ihtiyaç duyulduğunda `--no-default-features --features valkey` (veya `mariadb`, `oracle`) kullanın: bu durumda gömülü katman yalnızca yapılandırmayı, modül tanımlayıcılarını, çalışma zamanı metriklerini ve ücretlendirme dilimlerini açığa çıkarır; `AnyDbInstance` ve `EmbedSqlSession` gibi SQL türleri derlenmez.

## Yapılandırma

`AnyDbConfig`, anahtar uzayı, çekirdek seçimi, iş belleği, TiKV 9 ayarları, gRPC sıkıştırma, AutoID önbelleği, TLS, ücretlendirme boşaltma ve soğuk depolama yer tutucularını kapsar. `pd_endpoint_li` boş olduğunda süreç içi deterministik bir simüle edilmiş küme kullanılır; boş değilse PD'ye bağlanır, anahtar uzayını ayrıştırır veya oluşturur, depolama düğümlerini keşfeder ve gerçek bir TiKV istemcisi kurar.

`tls_mode_explicit`, bu modun operatör tarafından açıkça belirtilip belirtilmediğini kaydeder: sertifikalar mevcut olduğunda yalnızca çıkarım yoluyla belirlenen mod `allow` seviyesine yükseltilir; açıkça belirtilen `disabled` ise değiştirilmeden kalır. `auto_create_keyspace`, anahtar uzayının mevcut olmaması durumunda otomatik olarak oluşturulup oluşturulmayacağını kontrol eder.

Anahtar kısıtlamaları:

- `default_org_timeout` yalnızca `CREATE ORG` ile oluşturma sırasında bir şablon olarak kullanılır; varsayılan `0` değeri sınırsız anlamına gelir. Çalışma zamanında genel bir zaman aşımı üst sınırı bulunmaz.
- Oturum zaman aşımı; organizasyon, veritabanı, rol ve oturum düzeylerindeki sıfır olmayan değerler arasından en küçük olanıyla belirlenir; `SET ... = 0` veya çok büyük değerler, sıfır olmayan üst düzey sınırlarını geçersiz kılamaz.
- `autoid` varsayılan değerleri: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` varsayılan olarak `None` değerindedir.

## İfade Yürütme Semantiği

- `SimpleQuery` birden fazla ifade içerebilir: `execute_simple`, bu ifadeleri ayrıştırıcı tarafından sağlanan sınırlara göre tek tek yürütür, her ifadenin çıktısını döndürür ve ilk hata anında durur. Açık bir işlem içindeki hata, mevcut işlemi geri alır ve sistemi `Failed` durumuna geçirir. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` komutları mevcut işlem içindeki kaydetme noktası derinliğini yönetir; işlem dışı kullanıldıklarında `25P01` döndürürler. `BEGIN ISOLATION LEVEL ...` komutu, istenen izolasyon seviyesiyle bir işlem başlatır; serileştirilebilir işlemlerdeki yazma sapmaları, onaylama sırasında predikat doğrulaması yoluyla reddedilir ve `40001` döndürülür.
- Bekleyen Portal'lar ilk `Execute` çağrısında tüm satırları somutlaştırıp önbelleğe alır; sonraki `Execute` çağrıları yalnızca ofsete göre sonuçları keser ve DML'yi yeniden oynatmaz. Zaman aşımı denetimi bağlama öncesinde yapılır.
- Veri değiştirme CTE'leri önce `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ifadesini yürütür ve döndürülen satırları bir `VALUES` ilişkisi olarak somutlaştırır, ardından ana ifadeyi yürütür; `RETURNING` içermeyen değiştirme tipi CTE'ler desteklenmez. Gizli işlem bağlamında tüm ifade aynı işlem içinde onaylanır.
- SQL imleçleri, işlem içinde `DECLARE ... CURSOR FOR` aracılığıyla somutlaştırılır. `FETCH`/`MOVE` komutları `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` ve `BACKWARD` seçeneklerini destekler. `CLOSE`, tek bir imleci ya da tüm imleçleri kapatır. Sahiplenilmeyen imleçler commit veya rollback anında kapatılır. `WITH HOLD` ifadesi `0A000` döndürür.
- İfade zaman damgaları (ör. `now()` ve `current_timestamp`), aynı ifade içindeki tüm satırlar ve ifadeler arasında tutarlı kalır.
- `RETURNING` içermeyen DML işlemleri de fiilen etkilenen satır sayısına göre `INSERT 0 N`, `UPDATE N` ve `DELETE N` üretir.
- `ON CONFLICT DO UPDATE`, yalnızca çakışan satırdaki değerlerle `SET` alt ifadesindeki sütunları yazar. `EXCLUDED` ve hedef tablo sütunları ifade hesaplamalarında kullanılabilir. `anydb.on_conflict_defer_autoid` etkinleştirildiğinde önce birincil anahtar ve benzersiz indeks çakışmaları denetlenir, ardından AutoID atanır. Yazma işlemi başarısız olursa en son AutoID ataması geri alınır. Aynı komut içinde aynı çakışma hedefine ikinci kez rastlandığında `21000` döndürülür. `DO UPDATE`, `DO SELECT` ve `MERGE` işlemlerinin her biri PostgreSQL'in yerel hata mesajını taşır.

## İkincil yetenekler

`SessionHandle`, planlayıcıdan önce bir dizi genişletilmiş ifadeyi işler:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` ve parametresiz `SELECT func()` ifadeleri `anydb_plpgsql` tarafından derlenir ve yürütülür. Mevcut ana süreç yalnızca kontrol akışını, atamaları, `RAISE` işlemini ve ifadeleri yürütür. İşlev gövdesine gömülü SQL, `0A000` döndürür.
- `CREATE TRIGGER`/`DROP TRIGGER`, `anydb_trigger` için tanımlayıcıları kaydeder. `INSERT`/`UPDATE`/`DELETE` işlemlerinden önce ve sonra ifade düzeyindeki `BEFORE`/`AFTER` tetikleyicileri her olay için bir kez tetiklenir. Basit sorgu protokolü ile genişletilmiş sorgu protokolü aynı tetikleyici yolunu paylaşır. Satır düzeyindeki tetikleyiciler ve geçiş tablosu tetikleyicileri hâlâ yürütücünün satır hattı desteğini gerektirir.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n`, bir `anydb_partition` dizini oluşturur. `partition_for(table, key)`, eşleşen fiziksel bölümü döndürür.
- `to_tsvector(...) @@ to_tsquery(...)` ifadesi `anydb_fts` tarafından doğrudan değerlendirilir. Parametreler en üst düzey virgüllere göre ayrılır; dizelerin içindeki virgüller ayrım olarak kullanılmaz. `LISTEN`/`UNLISTEN`/`NOTIFY` işlemleri motorun oturum dinleme tablosu aracılığıyla dağıtılır. `take_notification_li()`, bildirimleri alır ve iletir. `NOTIFY` yalnızca işlem commit edildiğinde iletilir. Rollback veya ifade başarısızlığı durumunda bekleyen öğeler atılır. `rls_visible(table, cmd, ...)` satır görünürlüğünü belirlemek için `RlsPolicy`/`RlsPlan` kullanır.

## Topoloji ve kapatma

`new()`, `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` aracılığıyla bir çekirdek seçer. `pin_cpu_li` boş değilse `Placement::PinList` kullanılır. Kısıtlanmış bir konteyner içinde CPU bağlama reddedilirse seçilen çekirdek korunur ve bu durumu belirten bir uyarı günlüğü kaydedilir.

`run_topology()`, `hio::run_each` kullanarak fiili `N + 1` adet bağlı iş parçacığı başlatır. Her iş parçacığı kendi içinde `pin_verify` çağrısını yapar. Altyapı çekirdeği tüm çalışma çekirdeklerinden `CoreState` bilgilerini toplar, `ChangeWatcher` tarafından bölünen alıcı uç noktalarını ilgili çalışma çekirdeklerine devreder, ücretlendirme dilimlerini tamamlar ve gerçek kümede GC güvenlik noktalarını ilerletir. Her çalışma çekirdeği kendi motorunu oluşturur ve çağırıcı tarafından sağlanan iş döngüsünü çalıştırır.

Altyapı çekirdeği, sıralı dizin CDC boru hattı, GC koordinasyonu ve faturalandırma uzlaşması üzerinde münhasır hakka sahiptir. Çalışma çekirdekleri arasında yazılabilir iş durumu paylaşılmaz. `CdcPipeline`, commit edilen değişiklikleri sıkıştırılmış `InvalidationKey` girdileri olarak yansıtır. `ChangeWatcher`, bu girdileri commit sırasına göre çalışma çekirdeklerinin dizin, organizasyon, AutoID ve bölüm geçersizleştirme işleyicilerine dağıtır. Bir çalışma çekirdeğinin halka kuyruğu dolduğunda güncellemeler tek bir tam geçersizleştirme bildirimi hâlinde birleştirilir ve kurtarma sonrasında iletilir; sessizce kaybolmazlar. Gömülü tek iş parçacıklı derleme ile `run_topology` aynı `ChangeWatcher` uç noktasını paylaşır.

Tekil örnek yuvası, işlem düzeyinde atomik bir bayraktır. Aynı işlem içinde ikinci bir örnek oluşturulduğunda `Error::DuplicateInstance` döndürülür. İlk örnek serbest bırakıldığında bu bayrak da temizlenir. `shutdown()`, görev almayı durdurur ve bayrağı serbest bırakır; herhangi bir kalıntı tutucu oluşturmaz.

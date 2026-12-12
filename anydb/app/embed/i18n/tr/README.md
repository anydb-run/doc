# anydb

`anydb`, anydb'nin gömülü motor crate'idir: süreç içinde "bir Infra/CDC/GC çekirdeği + N adet SQL iş çekirdeği" oluşturur; catalog, yürütücü ve TiKV istemcisini doğrudan çağırarak PostgreSQL Wire kodlama/çözme işlemlerini atlar.

İki tür sorunu çözer:

- Uygulamaların veya testlerin, ağ ve protokol ek yükü getirmeden aynı süreç içinde gerçek çok kiracılı bir SQL motorunu çalıştırması gerekir;
- `anydbd` arka plan süreci, yeniden kullanılabilir bir çalışma zamanı altyapısına ihtiyaç duyar: çekirdek seçimi, bağlama, çekirdekler arası hata yayını, ücretlendirme birleştirme ve zarif kapatma işlemlerinin tümü burada merkezileştirilmiştir.

## Hızlı Başlangıç

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Bir Infra çekirdeği daha ekleyerek toplam 3 çekirdek
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` mevcut iş parçacığında yalnızca bir örnek yuvasına sahiptir. Tekrar oluşturma denemesi `Error::DuplicateInstance` döndürür; ilk örnek yok edildikten sonra yeniden oluşturulabilir.

## Temel Tipler

- `AnyDbInstance`: Bir Infra çekirdeğine ve `worker_core_cnt` adet iş çekirdeğine sahiptir; çekirdek seçimi, sıralı CDC hata yayını, ücretlendirme ve kontrol kuyruklarından sorumludur.
- `SessionHandle`: `!Send` olan, mevcut reactor'a bağlı gömülü bir SQL tutamacıdır. İfadeler `anydb_parser -> anydb_plan -> anydb_exec` üzerinden yürütülür; sanal tablolar `anydb_sysview` tarafından sentezlenir, `EXPLAIN` ise `anydb_gen` tarafından işlenir; çoklu tablo JOIN, `WHERE`, toplama, pencere fonksiyonları, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, açık işlemler ve genişletilmiş protokol parametrelerini destekler.
- `PgTenantAuth`: `TenantPlane` tabanlı oturum açma ayrıştırma ve bağlantı erişim kontrolüdür; TLS SNI, `tenant` parametresi, `user@tenant` ve varsayılan kiracı sırasına göre yönlendirme yapar ve `SYS_CONN_LEASE` aracılığıyla kiracı/veritabanı/rol olmak üzere üç katmanda bağlantı sayısı üst sınırını uygular.
- `EmbedSqlSession`: `SqlSessionSpi` arayüzünü uygular ve `pg/server`'in PG Wire bağlantıları üzerinden doğrudan sürücü olarak kullanmasını sağlar.
- `EmbedReplBackend`: `pg/repl`'in `ReplBackend` arayüzünü uygular; yuva ve anlık görüntü su seviyeleri, iyimser Percolator işlemleriyle atomik compare-and-put olarak yönetilir ve değişiklik akışı aynı keyspace'ten gelen CDC'den beslenir.
- `UsageFlushMsg`: `Copy` ücretlendirme dilimleri, `hio::chan` aracılığıyla iş çekirdeklerinden Infra çekirdeğine gönderilir.

## Özellik Kontrolü

`pg` özelliği tam SQL yürütme zincirini, Tier-2, tam metin arama ve bölümlendirme yeteneklerini etkinleştirir; ayrıca `sql/*`, `anydb_fts`, `anydb_partition` gibi bağımlılıkları da dahil eder. `mariadb`, `oracle` ve `valkey` ise şu anda yalnızca kendi `EngineModuleSpi` tanımlayıcılarını kaydeder ve SQL yığınını dahil etmez.

Sadece PostgreSQL dışı motorlara ihtiyaç duyulduğunda `--no-default-features --features valkey` (veya `mariadb`, `oracle`) kullanılabilir: gömülü katman yalnızca yapılandırma, modül tanımlayıcıları, çalışma zamanı metrikleri ve ücretlendirme dilimlerini açığa çıkarır; `AnyDbInstance`, `EmbedSqlSession` gibi SQL tipleri derlemeye dahil edilmez.

## Yapılandırma

`AnyDbConfig`, keyspace, çekirdek seçimi, work_mem, TiKV 9 ayarları, gRPC sıkıştırma, AutoID önbelleği, TLS, ücretlendirme yazma ve soğuk katman yer tutucularını kapsar. `pd_endpoint_li` boş olduğunda süreç içi deterministik mock küme kullanılır; boş değilse PD'ye bağlanır, keyspace'i ayrıştırır veya oluşturur, store'ları keşfeder ve gerçek bir TiKV istemcisi kurar.

`tls_mode_explicit`, modun operatör tarafından açıkça belirtilip belirtilmediğini kaydeder: yalnızca otomatik olarak belirlenen modlar sertifikalar eksiksiz olduğunda `allow` seviyesine yükseltilir; açıkça `disabled` olarak ayarlanan modlar değişmeden kalır. `auto_create_keyspace`, keyspace mevcut değilse oluşturulup oluşturulmayacağını kontrol eder.

Önemli Kısıtlamalar:

- `default_tenant_timeout` yalnızca `CREATE TENANT`'ın oluşturma aşaması için bir şablondur; varsayılan `0` değeri sınırsız anlamına gelir ve çalışma zamanında herhangi bir genel zaman aşımı üst sınırı bulunmaz.
- Oturum zaman aşımı, kiracı, veritabanı, rol ve oturum olmak üzere dört katmandaki sıfır olmayan en küçük değer alınarak belirlenir; `SET ... = 0` veya çok büyük değerler bile üst katmandaki sıfır olmayan üst sınırı aşamaz.
- `autoid` varsayılan ayarları: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` varsayılan olarak `None`'dur.

## İfade Yürütme Semantiği

- Bir `SimpleQuery` birden fazla ifade içerebilir: `execute_simple`, ayrıştırıcı tarafından belirtilen ifade sınırlarına göre ifadeleri tek tek yürütür, her ifadenin çıktısını döndürür ve ilk hata oluştuğunda durur. Açık bir işlem içindeki hata mevcut işlemi geri alır ve durumu `Failed`'e geçirir. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` işlemleri mevcut işlem içinde savepoint derinliğini yönetir; işlem dışında kullanıldıklarında `25P01` döndürür. `BEGIN ISOLATION LEVEL ...` istenen izolasyon seviyesine göre bir işlem başlatır; serializable işlemlerdeki yazma sapmaları commit sırasında predikat doğrulaması ile reddedilir ve `40001` döndürülür.
- Asılı kalmış bir Portal, ilk `Execute` çağrısında tüm satırları somutlaştırır ve önbelleğe alır; sonraki `Execute` çağrıları yalnızca ofset dilimlerini kullanır ve DML'leri yeniden oynatmaz. Zaman aşımı kontrolü, bağlama işleminden önce yapılır.
- Veri değiştirici CTE'ler önce `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ifadesini yürütür, döndürülen satırları bir `VALUES` ilişkisi olarak somutlaştırır ve ardından ana ifadeyi yürütür; `RETURNING` içermeyen değiştirici CTE'ler desteklenmez. Gizli işlemlerde tüm ifade aynı işlem kapsamında commit edilir.
- SQL imleçleri, işlem içinde `DECLARE ... CURSOR FOR` ile somutlaştırılır; `FETCH`/`MOVE` komutları `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` ve `BACKWARD` desteği sunar, `CLOSE` tek bir imleci veya tüm imleçleri kapatır; commit veya rollback sırasında sahip olunmayan imleçler kapatılır, `WITH HOLD` ise `0A000` döndürür.
- `now()`, `current_timestamp` gibi ifade zaman değerleri, aynı ifadenin tüm satırları ve ifadeleri arasında tutarlı kalır.
- `RETURNING` içermeyen DML işlemleri de fiili etki edilen satır sayısına göre `INSERT 0 N`, `UPDATE N` ve `DELETE N` üretir.
- `ON CONFLICT DO UPDATE`, çakışan satırdan yola çıkarak yalnızca `SET` sütunlarını yazar; `EXCLUDED` ile hedef tablo sütunları aynı anda ifadeye dahil edilebilir. `anydb.on_conflict_defer_autoid` etkinleştirildiğinde önce birincil anahtar ve benzersiz indeks çakışmaları tespit edilir, ardından AutoID atanır; yazma işlemi başarısız olursa son atama geri alınır. Aynı komut içinde aynı çakışma hedefine ikinci kez rastlandığında `21000` döndürülür; `DO UPDATE`, `DO SELECT` ve `MERGE` komutları kendi PostgreSQL kaynak uyarılarını taşır.

## Tier-2 yetenekleri

`SessionHandle`, planlayıcıdan önce bir dizi uzatma ifadesini işler:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` ve parametresiz `SELECT func()` ifadeleri `anydb_plpgsql` tarafından derlenip yürütülür. Mevcut ana süreç yalnızca kontrol akışı, atama, `RAISE` ve ifadeleri yürütür; fonksiyon gövdesine gömülü SQL `0A000` döndürür.
- `CREATE TRIGGER` / `DROP TRIGGER`, `anydb_trigger` tanımlayıcılarını kaydeder; `INSERT`/`UPDATE`/`DELETE` işlemlerinden önce ve sonra olaya göre birer kez ifade düzeyinde `BEFORE`/`AFTER` tetikleyicileri çalıştırılır. Basit sorgular ve uzatılmış sorgu protokolleri aynı tetikleyici yolundan geçer; satır düzeyi ve geçiş tablosu tetikleyicileri ise hâlâ yürütücü satır hattını gerektirir.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n`, `anydb_partition` dizinini oluşturur; `partition_for(table, key)` ise isabet eden fiziksel bölümü döndürür.
- `to_tsvector(...) @@ to_tsquery(...)` doğrudan `anydb_fts` tarafından değerlendirilir; parametreler üst düzeydeki virgüle göre ayrılır, dize içindeki virgüller bölünmez. `LISTEN`/`UNLISTEN`/`NOTIFY` işlemleri, motor içindeki oturum izleme tablosu aracılığıyla dağıtılır ve `take_notification_li()` ile alınıp iletilir. `NOTIFY` yalnızca işlem commit edildiğinde iletilir; rollback veya ifade başarısızlığı durumunda geçici öğeler atılır. `rls_visible(table, cmd, ...)`, satır görünürlüğünü belirlemek için `RlsPolicy`/`RlsPlan` kullanır.

## Topoloji ve kapatma

`new()`, `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` aracılığıyla bir çekirdek seçer; `pin_cpu_li` boş değilse `Placement::PinList` kullanılır. Kısıtlanmış bir konteyner CPU bağlamayı reddederse seçilen çekirdek korunur ve bir kez açık uyarı kaydedilir.

`run_topology()`, `hio::run_each` kullanarak gerçek `N + 1` adet bağlı iş parçacığı başlatır: her iş parçacığı kendi içinde `pin_verify` çağrısını yapar, Infra çekirdeği tüm iş çekirdeklerinin `CoreState` bilgilerini toplar, `ChangeWatcher` tarafından ayrıştırılan alıcı uç noktalarını ilgili iş çekirdeklerine atar, faturalandırma dilimlerini sıkıştırır ve gerçek kümede GC güvenlik noktalarını ilerletir. Her iş çekirdeği kendi motorunu kurar ve çağırıcı tarafından sağlanan iş döngüsünü çalıştırır.

Infra çekirdeği, sıralı katalog CDC iş hattını, GC koordinasyonunu ve faturalandırma sıkıştırmasını özel olarak yönetir; iş çekirdekleri arasında yazılabilir iş durumu paylaşılmaz. `CdcPipeline`, commit edilmiş değişiklikleri sıkıştırılmış `InvalidationKey` biçimine dönüştürür; `ChangeWatcher` ise commit sırasına göre bu değişiklikleri her iş çekirdeğinin katalog, kiracı, AutoID ve bölüm geçersizleştirme işleyicilerine iletir. İş çekirdeğinin halka kuyruğu dolduğunda değişiklikler tek bir toplu geçersizleştirme olarak birleştirilir, sistem toparlandıktan sonra iletilmeye devam edilir ve sessizce paket kaybı yaşanmaz. Gömülü tek iş parçacıklı kurulum ile `run_topology`, aynı `ChangeWatcher` uç noktalarını kullanır.

Tekil örnek yuvası, işlem düzeyinde atomik bir işarettir: aynı işlemin ikinci örneği `Error::DuplicateInstance` döndürür; ilk örnek ayrıştırıldığında bu işaret serbest bırakılır. `shutdown()`, iş almayı durdurur ve bu işareti serbest bırakır; kalan bir tanımlayıcı bırakmaz.

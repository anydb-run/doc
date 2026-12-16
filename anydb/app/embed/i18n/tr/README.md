# anydb

`anydb`, anydb için gömülü motor kütüphanesidir: "bir Infra/CDC/GC çekirdeği + N SQL işçi çekirdeği"ni işlem içinde bir araya getirir; katalog, yürütücü ve TiKV istemcisine doğrudan çağrı yaparak PostgreSQL Wire kodlama/çözme işlemlerini atlar.

İki tür sorunu çözer:

- Uygulamaların veya testlerin, ağ veya protokol ek yükü olmaksızın aynı işlem içinde gerçek bir çoklu-organizasyon SQL motoru çalıştırması gerekir;
- `anydbd` arka plan programının yeniden kullanılabilir bir çalışma zamanı altyapısına ihtiyacı vardır: çekirdek seçimi, bağlama, çekirdekler arası geçersiz kılma yayını, faturalandırma birleştirme ve sorunsuz kapatma işlemlerinin tümü burada merkezileştirilmiştir.

## Hızlı Başlangıç

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // 1 Infra çekirdeği ekler, toplam 3 çekirdek
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance`, her iş parçacığı başına yalnızca bir örnek yuvasına sahiptir. Tekrarlı oluşturma `Error::DuplicateInstance` döndürür; ilk örnek serbest bırakıldıktan sonra örnek yeniden oluşturulabilir.

## Çekirdek Türleri

- `AnyDbInstance`: Infra çekirdeğini ve `worker_core_cnt` kadar işçi çekirdeğini yönetir; çekirdek seçimi, sıralı CDC geçersiz kılma yayını, faturalandırma ve kontrol kuyruklarından sorumludur.
- `SessionHandle`: mevcut reaktöre bağlı, `!Send` niteliğine sahip gömülü bir SQL tutamacıdır. İfadeler `anydb_parser -> anydb_plan -> anydb_exec` aracılığıyla yürütülür; sanal tablolar `anydb_sysview` tarafından sentezlenir ve `EXPLAIN` komutu `anydb_gen` tarafından işlenir. Çoklu-tablo JOIN, `WHERE`, toplama, pencere fonksiyonları, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, açık işlemler ve genişletilmiş protokol parametrelerini destekler.
- `PgOrgAuth`: `OrgPlane` tabanlı oturum açma çözümü ve bağlantı kabulü; TLS SNI, `org` parametresi, `user@org` ve varsayılan organizasyon sırasına göre yönlendirme yapar ve `SYS_CONN_LEASE` aracılığıyla organizasyon/veritabanı/rol düzeylerinde bağlantı sınırlarını uygular.
- `EmbedSqlSession`: `SqlSessionSpi` arayüzünü uygular; böylece `pg/server`'in doğrudan PG Wire bağlantıları üzerinden kontrol etmesine olanak tanır.
- `EmbedReplBackend`: `pg/repl`'den gelen `ReplBackend` arayüzünü uygular; yuvalar ve anlık görüntü su işaretleri, atomik karşılaştırma-ve-ekleme işlemleri için iyimser Percolator işlemlerini kullanır ve değişiklik akışı aynı anahtar uzayının CDC'sinden elde edilir.
- `UsageFlushMsg`: işçi çekirdeklerinden `hio::chan` aracılığıyla Infra çekirdeğine gönderilen bir `Copy` faturalandırma dilimidir.

## Özellik Geçitleri

`pg` özelliği, tam SQL yürütme zincirini, Tier-2'yi, tam metin aramasını ve bölümlendirme yeteneklerini etkinleştirir; `sql/*`, `anydb_fts` ve `anydb_partition` gibi bağımlılıkları da beraberinde getirir. `mariadb`, `oracle` ve `valkey` ise şu anda SQL yığınını dahil etmeden yalnızca kendi `EngineModuleSpi` tanımlayıcılarını kaydeder.

Yalnızca PostgreSQL dışı bir motor gerektiğinde `--no-default-features --features valkey` (veya `mariadb`, `oracle`) kullanın: bu durumda gömülü katman yalnızca yapılandırma, modül tanımlayıcıları, çalışma zamanı metrikleri ve faturalandırma dilimlerini sunar; `AnyDbInstance` ve `EmbedSqlSession` gibi SQL türleri derlemeden hariç tutulur.

## Yapılandırma

`AnyDbConfig`, anahtar uzayını, çekirdek seçimini, work_mem'i, TiKV 9 ayarlamalarını, gRPC sıkıştırmasını, AutoID önbelleğini, TLS'yi, faturalandırma boşaltımını ve soğuk katman yer tutucularını kapsar. `pd_endpoint_li` boş olduğunda işlem içi deterministik bir sahte küme kullanılır; boş değilse PD'ye bağlanır, anahtar uzayını çözer veya oluşturur, depoları keşfeder ve gerçek bir TiKV istemcisi kurar.

`tls_mode_explicit`, modun operatör tarafından açıkça belirtilip belirtilmediğini kaydeder: yalnızca türetilmiş bir mod, sertifikalar mevcut olduğunda `allow` seviyesine yükseltilirken, açıkça `disabled` olarak ayarlanan bir mod değişmeden kalır. `auto_create_keyspace`, anahtar uzayının mevcut olmaması durumunda oluşturulup oluşturulmayacağını kontrol eder.

Temel kısıtlamalar:

- `default_org_timeout`, yalnızca `CREATE ORG` için bir oluşturma zamanı şablonudur; varsayılan `0` değeri sınırsız olduğu anlamına gelir. Çalışma zamanında global bir zaman aşımı sert üst sınırı bulunmaz.
- Oturum zaman aşımı; org, veritabanı, rol ve oturum seviyelerindeki sıfır olmayan değerler arasından en küçük olanı alınarak belirlenir; `SET ... = 0` veya aşırı büyük bir değer, sıfır olmayan üst düzey bir sınırı geçersiz kılamaz.
- `autoid` varsayılanları: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store`, varsayılan olarak `None` değerini alır.

## İfade Yürütme Semantiği

- Bir `SimpleQuery` birden fazla ifade içerebilir: `execute_simple` bunları ayrıştırıcı tarafından sağlanan sınırlarda tek tek yürütür, her ifadenin çıktısını döndürür ve ilk hata durumunda durur. Açık bir işlem içindeki bir hata, mevcut işlemi geri alır ve `Failed` durumuna geçer. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mevcut işlem içinde kaydetme noktası derinliğini korur; bunları bir işlemin dışında kullanmak `25P01` döndürür. `BEGIN ISOLATION LEVEL ...` istenen izolasyon seviyesinde bir işlem başlatır; serializable işlemlerdeki yazma çarpışması, commit sırasında predikat doğrulamasıyla reddedilir ve `40001` döndürür.
- Bekleyen bir Portal, ilk `Execute` çağrısında tüm satırları gerçekleştirir ve önbelleğe alır; sonraki `Execute` çağrıları yalnızca ofsete göre dilimler ve DML'yi yeniden oynatmaz. Zaman aşımları bağlanmadan önce kontrol edilir.
- Veri değiştiren CTE'ler önce `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ifadesini yürütür, döndürülen satırları bir `VALUES` ilişkisine dönüştürür ve ardından ana ifadeyi yürütür; `RETURNING` içermeyen değiştirme CTE'leri desteklenmez. Gizli işlemler altında, tüm ifade aynı işlem içinde commit edilir.
- SQL imleçleri, `DECLARE ... CURSOR FOR` yoluyla bir işlem içinde gerçekleştirilir. `FETCH`/`MOVE` komutları `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` ve `BACKWARD` seçeneklerini destekler. `CLOSE` tek bir imleci veya tüm imleçleri kapatır. Tutulmayan imleçler commit veya rollback sırasında kapatılır. `WITH HOLD` `0A000` döndürür.
- `now()` ve `current_timestamp` gibi ifade zaman damgaları, aynı ifade içindeki tüm satırlar ve ifadeler arasında tutarlı kalır.
- `RETURNING` içermeyen DML, etkilenen gerçek satır sayısına göre yine `INSERT 0 N`, `UPDATE N` ve `DELETE N` üretir.
- `ON CONFLICT DO UPDATE` yalnızca çakışan satırdan gelen `SET` sütunlarını geçersiz kılar. Hem `EXCLUDED` hem de hedef-tablo sütunları ifadelerde yer alabilir. `anydb.on_conflict_defer_autoid` etkinleştirildiğinde, AutoID atanmadan önce birincil anahtar ve benzersiz indeks çakışmaları önce tespit edilir. Bir yazma hatası, son AutoID atamasını geri alır. Aynı komut içinde aynı çakışma hedefine ikinci kez ulaşmak `21000` döndürür. `DO UPDATE`, `DO SELECT` ve `MERGE` her biri kendi PostgreSQL-native hata mesajını taşır.

## Tier-2 yetenekleri

`SessionHandle`, planlayıcıdan önce bir dizi uzantı ifadesini işler:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` ve parametresiz `SELECT func()` ifadeleri `anydb_plpgsql` tarafından derlenir ve çalıştırılır. Geçerlik ana konak yalnızca akış kontrolü, atamalar, `RAISE` ve ifadeleri yürütür. Bir fonksiyon gövdesine gömülü SQL `0A000` döndürür.
- `CREATE TRIGGER`/`DROP TRIGGER`, `anydb_trigger` için betimleyiciler kaydeder. `INSERT`/`UPDATE`/`DELETE` işlemlerinden önce ve sonra, söz düzeyi `BEFORE`/`AFTER` tetikleyiciler her olay için bir kez tetiklenir. Basit ve genişletilmiş sorgu protokolleri aynı tetikleyici yolunu paylaşır. Satır düzeyi ve geçiş tablosu tetikleyicileri hâlâ çalıştırıcının satır hattını gerektirir.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` bir `anydb_partition` dizini oluşturur. `partition_for(table, key)` eşleşen fiziksel paritasyonu döndürür.
- `to_tsvector(...) @@ to_tsquery(...)` ifadesi doğrudan `anydb_fts` tarafından değerlendirilir. Parametreler üst düzey virgüllere göre ayrılır. Tırnak içindeki virgüller ayrılmaz. `LISTEN`/`UNLISTEN`/`NOTIFY` komutları, motorun oturum dinleme tablosu aracılığıyla yönlendirilir. `take_notification_li()` bildirimleri alır ve iletir. `NOTIFY` yalnızca işlem onaylandığında iletilir. Bekleyen öğeler geri alımda veya sözce hatasında atılır. `rls_visible(table, cmd, ...)`, satır görünürlüğünü `RlsPolicy`/`RlsPlan` kullanarak belirler.

## Topoloji ve kapanış

`new()`, `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` üzerinden bir çekirdek seçer. `pin_cpu_li` boş değilse `Placement::PinList` kullanılır. Kısıtlı bir konteynerde CPU sabitlemesi reddedilirse seçilen çekirdek korunur ve tek bir açık uyarı kaydedilir.

`run_topology()`, `hio::run_each` kullanarak fiili `N + 1` bağlı işlemi başlatır. Her iş, içsel olarak `pin_verify` çağırır. Infra çekirdeği tüm çalışan çekirdeklerden `CoreState` toplar, `ChangeWatcher`'dan ayrılan alma uç noktalarını ilgili çalışan çekirdeklere iletir, faturalama dilimlerini nihayetlendirir ve gerçek kümede GC güvenli noktalarını ileri taşır. Her çalışan çekirdek kendi motorunu oluşturur ve çağırıcının sağladığı çalışma döngüsünü yürütür.

Altyapı çekirdeği, sıralı katalog CDC boru hattına, GC koordinasyonuna ve faturalandırma kesinleştirmesine münhasıran sahiptir. İşçi çekirdekleri yazılabilir iş durumu paylaşmaz. `CdcPipeline`, onaylanmış değişiklikleri kompakt `InvalidationKey` girdilerine dönüştürür. `ChangeWatcher` bunları onaylama sırasına göre her işçi çekirdeğinin katalog, organizasyon, AutoID ve bölüm geçersiz kılma işleyicilerine iletir. Bir işçi çekirdeğinin halka kuyruğu dolduğunda, güncellemeler tek bir tam geçersiz kılma işlemiyle birleştirilir ve sessiz kayıp olmaksızın kurtarma sonrasında iletilir. Gömülü tek iş parçacıklı derleme ile `run_topology` aynı `ChangeWatcher` uç noktalarını paylaşır.

Tekil örnek yuvası, işlem düzeyinde atomik bir bayraktır. Aynı işlemdeki ikinci bir örnek `Error::DuplicateInstance` hatasını döndürür. Bayrak, ilk örnek yok edildikten sonra serbest bırakılır. `shutdown()` iş kabul etmeyi durdurur ve bayrağı serbest bırakır. Kalıntı tutucu üretilmez.

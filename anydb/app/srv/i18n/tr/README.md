# anydbd

`anydbd`, anydb'nin hizmet daemon'ıdır: `N` adet iş çekirdeğinde PostgreSQL dinleyicilerini bağlar, katalog CDC, GC ve faturalandırmayı bağımsız bir Infra çekirdeği üzerinde çalıştırır ve aynı zamanda Prometheus yönetim uç noktası sağlar.

Tek makinede veya konteyner içinde çoklu organizasyon destekli PostgreSQL uyumlu servis çalıştırma ihtiyacı olan senaryolara yöneliktir. Her iş çekirdeği kendi `SO_REUSEPORT` dinleyicisine bağlanır; merkezi bir planlayıcı yoktur, her oturum yalnızca tek bir çekirdeğe aittir.

Gerçek küme başlatma `server::run_topology` üzerinden yürür: `anydb::run_topology` `N + 1` bağlama topolojisi oluşturur (Altyapı çekirdeği + iş çekirdekleri); her iş çekirdeği kendi dinleyicisine bağlanır, ilk iş çekirdeği aynı zamanda yönetim katmanını taşır.

Birden fazla motor özelliği aynı anda etkinleştirildiğinde, aynı iş çekirdeği PostgreSQL dinleyicisine bağlanmanın yanı sıra, `EngineModuleSpi` tanımlayıcısına göre diğer motorlar için varsayılan portları da bağlar (MariaDB `3306`, Oracle `1521`, Valkey `6379`). Tüm protokoller aynı `hio` olay döngüsünü paylaşır. PostgreSQL dışı motorların protokol işleme kısımları daha sonra ilgili hizmet crate'leri tarafından eklenir; mevcut yapılandırma dinlemeyi, iş çekirdeği sayısını ve zarif kapatmayı yönetir.

`pg` özelliği hem Wire hizmetini hem de yönetim uç noktasını aynı anda etkinleştirir; yalnızca `mariadb`, `oracle` veya `valkey` etkinleştirildiğinde `serve`, yalnızca ilgili motorun varsayılan portuna bağlanır ve yönetim uç noktası kullanılamaz hale gelir. Her bir özellik bağımsız olarak derlenebilir ve ilgisiz protokol yığınlarını çekmez.

## Organizasyon Yönetimi ve Hesaplama Grubu

Özel dağıtımlarda `ANYDB_VALKEY_PLANE=sys` ayarlanarak organizasyon dizini açılabilir veya `usage` olarak ayarlanarak bu organizasyonun kullanım sorguları açılabilir. İkisi ayrı dağıtılır; bağımsız anahtar alanları ve kimlik bilgileri kullanılır. Başlatırken `ANYDB_VALKEY_PASSWORD` verilmesi zorunludur. Kullanım amacı belirlenmemişse normal dinleyici bu komutları sağlamaz. `SELECT` ile amaç değiştirilemez. Ayrıntılar için bkz. [Yönetim Arayüzü](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

Organizasyon devre dışı bırakma durumu sistem anahtar alanında saklanır. PostgreSQL dizini sistem dizininden ayrı olduğunda iş düğümleri organizasyon meta verisine ek olarak abone olur ve her biri kendi ilerlemesine göre aboneliği yeniden başlatır. Valkey, sistem değişiklik akışını yeniden kullanır. Devre dışı bırakma onaylandıktan sonra her düğüm bildirim aldığında eski bağlantıları kapatır. Ayrı dağıtılan yönetim hesabı ve kullanım okuma hesabı için yetkiler ayrıca kaldırılmalıdır.

Prototip, yeni organizasyon ve veritabanı kayıt formatını kullanır. Sürüm değiştirirken boş anahtar alanı kullanılır; hesaplama grupları ve hesap yetkileri yeniden başlatılır. Eski veriler otomatik olarak taşınmaz.

`ANYDB_POLICY_SOCKET` ve `ANYDB_POLICY_PASSWORD` birlikte ayarlanır; böylece PostgreSQL ve Valkey iş çekirdekleri yerel soket üzerinden yönetim veritabanını okur. Önce `anydb_admin::AdminExt::set_policy_password` ile servis salt okunur hesabı açılır. Değişkenlerden biri eksikse veya boşsa hata verilir. İkisi de ayarlanmamışsa yerel varsayılan grup kullanılır; tek istek için CPU sınırı 1 saniyedir.

Her iş çekirdeği, organizasyon ve bağlanmış kullanıcıya göre süre limitini önbelleğe alır. Bağlı kullanıcı olmayanlar salt okunur 1. grupta yer alır. Platform, `group` hashini sayısal grup numarasıyla yapılandırır; organizasyon hesapları salt okunurdur. İlk okumada eşzamanlı istekler birleştirilir; önbellek isabetinde yönetim veritabanı beklenmez. Aktif kullanıcılar, önbellek 2,5 saniyeyi doldurunca arka planda yenilemeyi tetikler; 5 saniyeyi aşınca yeni değer alınması zorunludur. Boşta kullanıcılar sorgu döngüsü başlatmaz.

Grup okumada kuyrukta bekleme en fazla 2 saniyedir; bekleme süresi iş CPU'suna dahil edilmez. Geçerli bir politika yoksa yürütme reddedilir; PostgreSQL, açılmış işlemi geri alır. Zaten başlamış istekler orijinal bütçeye devam eder. Grup yapılandırması veritabanı yetkilerini veya geçmiş kullanımı değiştirmez.

## Özel eklentiler

`ServerApp`, varsayılan olarak o anda etkinleştirilmiş tüm yerleşik uzantıları yükler ve bunların üzerine özel uzantılar eklenebilir. Durumsuz eklentiler, başlatma sırasında `with_auto_plugin` tarafından otomatik olarak kurulurken, `with_plugin` yalnızca uzantıyı kaydeder ve `CREATE EXTENSION` komutunu bekler:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Özel uzantı örneği")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc`, `Cell` gibi çekirdek içi durum tutan eklentiler için `with_plugin_factory` veya `with_auto_plugin_factory` kullanılır. Fabrika kapanışı çekirdekler arası aktarılır ve eklenti örneklerinin kendisinin `Send` gereksinimi yoktur; her iş çekirdeği tarafından yeniden oluşturulurlar:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Tam örnek için `examples/custom_plugin.rs` dosyasına bakın.

Gerekli olmayan yerleşik uzantılar, ihtiyaç duyulan motor özellikleri korunarak `Cargo.toml` dosyasından çıkarılabilir:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` ve `hstore` özelliklerinden hangileri etkinleştirilmişse yalnızca bunlar derlemeye dahil edilir; etkinleştirilmeyen uzantılar ve bağımlılıkları ikili dosyaya dahil edilmez.

## Derleme ve çalıştırma

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Önce PD ve TiKV başlatılır. PD adresi `--pd-endpoint-li` veya yapılandırma dosyası ile belirtilir. Hizmet, PD üzerinden anahtar alanını çözüp TiKV'ye bağlanır; ilk kez anahtar alanı oluşturulurken `--auto-create-keyspace` etkinleştirilmelidir.

İşlemi durdurmak için `SIGTERM` veya `SIGINT` sinyalleri kullanılır: Hizmet yeni bağlantıları kabul etmeyi durdurur, boşta olan bağlantılar `FATAL 57P01` hatasını aldıktan sonra kapatılır; hâlâ aktif olan oturumlar en fazla `--shutdown-grace-ms` kadar bekletilir, zaman aşımında ise iptal jetonu aracılığıyla geri alınır ve serbest bırakılır.

`/metrics` üzerindeki `anydb_conn{state="active"|"idle"}` değerleri, her bir `ServerStat`'ten alınır ve komut yürütme sayısını değil, mevcut oturumlar ile beklemedeki bağlantı sayısını yansıtır.

### Hata Ayıklama Derlemesi

Çalışma alanında `anydb_srv` için geliştirme ve test derlemeleri birinci seviye optimizasyonu etkinleştirir; hata ayıklama önbilgileri ve istisna sıyrımı korunur. Bu, protokolün tamamı için derlendiğinde yığın sıyrım tablosunu küçültür ve macOS'un sıkı sıyrım biçimindeki ofset aralığını aşmayı önler.

Sunucu tarafı `cargo build -p anydb_srv --all-features --bin anydbd` ile derlenebilir; ardından `size -m target/debug/anydbd` komutuyla `__eh_frame` boyutu görüntülenebilir.

## Komut satırı seçenekleri

- `--config <PATH>`: `.nt` yapılandırma dosyasını okur.
- `--keyspace <NAME>`: API v2 keyspace adı, varsayılan `anydb`.
- `--keyspace-id <24-BIT>`: Açık keyspace tanımlayıcısı.
- `--auto-create-keyspace <true|false>`: Keyspace mevcut değilse PD API v2 aracılığıyla oluşturulur, varsayılan olarak etkindir; açık `false` değeri varsayılanı geçersiz kılar.
- `--worker-core-cnt <N>`: SQL iş çekirdeği sayısı; ayrıca 1 adet Infra çekirdeği bulunur.
- `--pin-cpu-li <0,2,4>`: Açık CPU bağlama listesi.
- `--default-org-timeout <MS>`: `CREATE ORG` oluşturma aşaması şablonu; varsayılan `0`, sınırsız demektir.
- `--tls-mode <disabled|allow|require>`: Aktarım güvenlik modu; açık `disabled` değeri, sertifikalar tarafından `allow` olarak değiştirilmez.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Sunucu sertifikası ve özel anahtarı.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Düz metin ve ayrı TLS dinleme adresleri; her ikisi de aynı anda etkindir.
- `--admin-listen <ADDR>`: Yönetim uç noktası adresi, varsayılan `127.0.0.1:9187`.
- `--pg-port <PORT>`: Yerel soket dosya adındaki port.
- `--uds-dir <DIR>`: Yerel soket dizini; ayarlandığında ek olarak `.s.PGSQL.<port>` dinlenir.
- `--shutdown-grace-ms <MS>`: Kapatma için tanımlanan bekleme süresi, varsayılan `30000`.
- `--grpc-compression <none|gzip>` ve `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC sıkıştırma ayarları.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID önbellek ayarları.
- `--pd-endpoint-li <A,B>`: Virgülle ayrılmış PD adresleri.

Öncelik sırası sabittir: komut satırı > `.nt` dosyası > yerleşik varsayılan.

## Yapılandırma dosyası

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` ve `autoid.max_entry` ikisi de kullanılabilir; eşdeğerdir.

`default_org_timeout`, yalnızca `CREATE ORG` ile açıkça bir üst sınır verilmediğinde oluşturma aşaması şablonunu etkiler; çalıştırma zamanı sert sınırı değildir.

## Kullanım Toplu Yazma

`usage.flush_interval_ms`, arka planda TiKV'ye kullanım verisinin yazılma aralığını belirler; varsayılan 60 saniyedir. Sorgular, hesaplama grubuna göre CPU süresini gerçek zamanlı olarak denetler. Bu iki yapılandırma bağımsızdır.

İşletim veritabanı, kararlı kullanıcı kimlik numarasına göre iş parçacığı CPU nanosaniyeleri toplar; tanınamayan kullanıcılar ayrı listelenir. Depolama, her işlemin yerel net değişimine göre hesaplanır; her dakika 128 MB eşiğine ulaşılıp ulaşmadığı denetlenir, kalan fark UTC tam saatine kadar ertelenir. Organizasyon dizini ve kullanım sorgusu için ayrılmış veritabanları faturalama kuyruğuna bağlanmaz. Yönetim panelinin role göre gösterdiği teşhis istatistikleri artık faturalama veritabanına yazılmaz.

Aynı toplayıcı, organizasyonlar arası artıkları birleştirir ve ilk kayıt alındığında zamanlamaya başlar. Sürekli sorgular gönderimi erteletmez. Boşta iken veritabanı kullanımı yazılmaz; her motorun her düğümü yalnızca tam saatte gönderim ilerlemesini günceller. Yazılacak kayıt sayısı kapasitenin yarısına ulaştığında, açık yenileme yapıldığında veya normal kapatma anında erken gönderim denemesi yapılır. Tek bir yenileme, hedef anahtar alanına göre bloklanır; başarısızlıkta parti numarası yeniden kullanılarak deneme tekrarlanır.

Tek olay döngüsü kullanan PostgreSQL servisi, her 10 saniyede kalp atışıyla artıkları toplayıp vade kontrolü yapar. Varsayılan yapılandırmada, kalp atışını az önce kaçıran bir artığın yazılmaya başlaması yaklaşık 70 saniye sürebilir. Çok çekirdekli servis, artık alındığında toplayıcıyı uyandırır.

Çok çekirdekli PostgreSQL kapatılırken iş çekirdeklerinin tamamlanması ve kalan artıkların alınması beklenir. Valkey, işletim dinleyicisi açılmadan önce yazan tarafın kaydını bekler; normal kapatmada kuyruğun boşaltılması için en fazla 1 saniye beklenir. Zaman aşımında bile alınmış veri gönderilmeye çalışılır ve eksik bildirim durumu korunur. İşlemin anormal olarak sonlanması, gönderilmemiş artıkları kaybettirebilir. Aralığı kısaltmak, normal çalışmadaki risk penceresini daraltır ancak yazma sayısını artırır.

## Veritabanı Başına Kullanım Yayınlama

Güvenilir arka plan, `server::ledger::publish_database` çağrısı yapar; işletim anahtar alanındaki kullanım depolaması, faturalama veritabanı bağlantısı, dizinden doğrulanan veritabanı açma onayı ve `end_hour` parametre olarak aktarılır. Her veritabanı, tek bir yayınlama görevi tarafından kronolojik sırada işlenir. Normal sorgular faturalama veritabanına bağlanmaz.

- `end_hour`, istatistiklere dahil edilmeyen son saati belirtir. Birikimler UTC doğal ayına göre yapılır; ayın birinci günü sıfır, önceki ayın kapanışı için kullanılır.
- İşletim motorunun TiKV görüntüsünden düğüm ilerlemesi otomatik okunur. Kayıt, aktif ve eksik bildirim düğümleri hepsi doğrulamaya katılır. İstenen kesim saati en yavaş düğümün onay saatini aşıyorsa yayınlama reddedilir. Sorun giderme için `TiKvUsageStore::source_progress` kullanılır. Arka plan otomasyon zamanlaması ve eksik bildirim düzeltmesi henüz entegre edilmemiş durumda.
- Varsayılan kullanıcı, boşta olsa bile sıfır değerini korur. Atanamayan kullanım, kullanıcı numarası sıfır olarak ayrı listelenir. Veritabanı geneli özeti ve kırılım aynı okumadan gelir; çift faturalama yapılamaz. Yayınlama başarısızlığında önce aynı parti yeniden denenir.

Depo kök dizininde `./app/admin/test.sh --ledger` komutunu çalıştırın. Docker test imajı, `valkey-server` ve `valkey-cli` gereklidir. Program yolunu belirtmek için `VALKEY_SERVER` kullanılabilir. Betik, geçici bir TiKV ve Valkey başlatarak çift düğüm yeniden oynatma, ay aşan kapasite, eksik rapor reddi ve salt okunur sorguları doğrular; çıkışta temizlik yapar. `ANYDB_TEST_PD` belirtilirse harici test kümesi yeniden kullanılır ve içindeki test verileri korunur.

## Valkey arka plan geri dönüşümünü doğrulama

`cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` komutunu çalıştırın; yeniden başlatma sonrası birikmiş görevlerin temizlenip temizlenmediğini, her tur üst sınıra ulaştıktan sonra hemen devam edilebildiğini ve boşta olunduğunda taramanın durdurulup durdurulmadığını kontrol edin. Küçük ölçekli veriler anahtar anahtar silinir, büyük ölçekli veriler toplu geri dönüşüme uygundur. Test, geri dönüşüm kuyruğunu doğrulamalıdır; silinen tam bölüm sayısından işlenen görev sayısı veya depolama kullanımı tahmin edilemez.

## Yönetim arayüzü

- `GET /healthz`: Hazırlık kontrolü, `ok` döndürür.
- `GET /livez`: Canlılık kontrolü, `ok` döndürür.
- `GET /metrics`: Prometheus metrikleri; bağlantı sayısı, TSO gecikmesi, TiKV `slow_score`, CDC gecikmesi, faturalandırma yazma işlemleri, paging/bucket geri alması, kilit çözümlemesi, Region yeniden denemeleri ve replikasyon gecikmesi gibi bilgileri içerir. Bağlantı sayısı ve istek sayımı çalışma çekirdeklerinin gerçek zamanlı sayaçlarından alınır; sorgulandıktan hemen sonra değişir.

Her yönetim arayüzü bağlantısı ayrı bir görevde işlenir; istek başlığı okuma işleminde zaman aşımı ve eşzamanlılık sınırı vardır. Yavaş istemciler `/metrics`, `/healthz` veya `/livez` isteklerini engellemez.

## Ağ ve çekirdek

Dinleyici, `SO_REUSEPORT` ve `TCP_DEFER_ACCEPT` özelliklerini etkinleştirir; bağlantılar için keep-alive ve mümkün olan en iyi `TCP_USER_TIMEOUT` ayarını yapar. Yalnızca `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl ayarlarına dayalı otomatik optimizasyona güvenir, `SO_RCVBUF` değerini sabitlemez; böylece alıcı penceresi otomatik optimizasyonunun devre dışı kalmasını önler.

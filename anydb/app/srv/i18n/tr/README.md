# anydbd

`anydbd`, anydb'nin hizmet daemon'ıdır: `N` adet iş çekirdeğinde PostgreSQL dinleyicilerini bağlar, katalog CDC, GC ve faturalandırmayı bağımsız bir Infra çekirdeği üzerinde çalıştırır ve aynı zamanda Prometheus yönetim uç noktası sağlar.

Bu yapı, tek bir makine veya konteyner içinde çok kiracılı PostgreSQL uyumlu hizmetler çalıştırma gereksinimi olan senaryolar için tasarlanmıştır. Her iş çekirdeği kendi `SO_REUSEPORT` dinleyicisine bağlanır ve merkezi bir görev dağıtıcısı bulunmaz; her oturum yalnızca tek bir çekirdeğe aittir.

Gerçek bir küme başlatıldığında `server::run_topology` yürütülür: `anydb::run_topology`, `N + 1` adet bağlama topolojisi (Infra çekirdeği + iş çekirdekleri) oluşturur. Her iş çekirdeği kendi dinleyicisine bağlanır ve ilk iş çekirdeği aynı zamanda yönetim uç noktasını da barındırır. `--mock` yapılandırması ise deterministik testlerde doğrudan sürümlemek için tek iş parçacıklı `serve` modunu kullanmaya devam eder.

Birden fazla motor özelliği aynı anda etkinleştirildiğinde, aynı iş çekirdeği PostgreSQL dinleyicisine bağlanmanın yanı sıra, `EngineModuleSpi` tanımlayıcısına göre diğer motorlar için varsayılan portları da bağlar (MariaDB `3306`, Oracle `1521`, Valkey `6379`). Tüm protokoller aynı `hio` olay döngüsünü paylaşır. PostgreSQL dışı motorların protokol işleme kısımları daha sonra ilgili hizmet crate'leri tarafından eklenir; mevcut yapılandırma dinlemeyi, iş çekirdeği sayısını ve zarif kapatmayı yönetir.

`pg` özelliği hem Wire hizmetini hem de yönetim uç noktasını aynı anda etkinleştirir; yalnızca `mariadb`, `oracle` veya `valkey` etkinleştirildiğinde `serve`, yalnızca ilgili motorun varsayılan portuna bağlanır ve yönetim uç noktası kullanılamaz hale gelir. Her bir özellik bağımsız olarak derlenebilir ve ilgisiz protokol yığınlarını çekmez.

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
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` seçeneği, geliştirme ve entegrasyon testleri için uygun olan süreç içi deterministik bir küme kullanır. Bu parametre belirtilmediğinde `--pd-endpoint-li` değeri okunur, PD aracılığıyla keyspace ayrıştırılır, store'lar keşfedilir ve gerçek bir TiKV istemcisi oluşturulur.

İşlemi durdurmak için `SIGTERM` veya `SIGINT` sinyalleri kullanılır: Hizmet yeni bağlantıları kabul etmeyi durdurur, boşta olan bağlantılar `FATAL 57P01` hatasını aldıktan sonra kapatılır; hâlâ aktif olan oturumlar en fazla `--shutdown-grace-ms` kadar bekletilir, zaman aşımında ise iptal jetonu aracılığıyla geri alınır ve serbest bırakılır.

`/metrics` üzerindeki `anydb_conn{state="active"|"idle"}` değerleri, her bir `ServerStat`'ten alınır ve komut yürütme sayısını değil, mevcut oturumlar ile beklemedeki bağlantı sayısını yansıtır.

## Komut satırı seçenekleri

- `--config <PATH>`: `.nt` yapılandırma dosyasını okur.
- `--keyspace <NAME>`: API v2 keyspace adı, varsayılan `anydb`.
- `--keyspace-id <24-BIT>`: Açık keyspace tanımlayıcısı.
- `--auto-create-keyspace <true|false>`: Keyspace mevcut değilse PD API v2 aracılığıyla oluşturulur, varsayılan olarak etkindir; açık `false` değeri varsayılanı geçersiz kılar.
- `--worker-core-cnt <N>`: SQL iş çekirdeği sayısı; ayrıca 1 adet Infra çekirdeği bulunur.
- `--pin-cpu-li <0,2,4>`: Açık CPU bağlama listesi.
- `--default-tenant-timeout <MS>`: `CREATE TENANT` oluşturma süresi şablonu, varsayılan `0` sınırsız anlamına gelir.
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
- `--mock`: Süreç içi deterministik küme kullanır.

Öncelik sırası sabittir: komut satırı > `.nt` dosyası > yerleşik varsayılan.

## Yapılandırma dosyası

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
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
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` ve `autoid.max_entry` ikisi de kullanılabilir; eşdeğerdir.

`default_tenant_timeout` yalnızca `CREATE TENANT` komutunda açıkça bir limit belirtilmediğinde oluşturma aşaması şablonunu etkiler; çalışma zamanı katı üst sınırı değildir.

## Yönetim arayüzü

- `GET /healthz`: Hazırlık kontrolü, `ok` döndürür.
- `GET /livez`: Canlılık kontrolü, `ok` döndürür.
- `GET /metrics`: Prometheus metrikleri; bağlantı sayısı, TSO gecikmesi, TiKV `slow_score`, CDC gecikmesi, faturalandırma yazma işlemleri, paging/bucket geri alması, kilit çözümlemesi, Region yeniden denemeleri ve replikasyon gecikmesi gibi bilgileri içerir. Bağlantı sayısı ve istek sayımı çalışma çekirdeklerinin gerçek zamanlı sayaçlarından alınır; sorgulandıktan hemen sonra değişir.

Her yönetim arayüzü bağlantısı ayrı bir görevde işlenir; istek başlığı okuma işleminde zaman aşımı ve eşzamanlılık sınırı vardır. Yavaş istemciler `/metrics`, `/healthz` veya `/livez` isteklerini engellemez.

## Ağ ve çekirdek

Dinleyici, `SO_REUSEPORT` ve `TCP_DEFER_ACCEPT` özelliklerini etkinleştirir; bağlantılar için keep-alive ve mümkün olan en iyi `TCP_USER_TIMEOUT` ayarını yapar. Yalnızca `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl ayarlarına dayalı otomatik optimizasyona güvenir, `SO_RCVBUF` değerini sabitlemez; böylece alıcı penceresi otomatik optimizasyonunun devre dışı kalmasını önler.

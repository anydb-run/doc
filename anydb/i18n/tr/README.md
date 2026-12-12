# AnyDB

AnyDB, tamamen Rust ile yazılmış dağıtık çok protokollü bir veritabanıdır; [TiKV](https://github.com/tikv/tikv) anahtar-değer depolaması ve çekirdek başına kilit-olmayan zamanlamaya dayalı olarak inşa edilmiştir. PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) ve Valkey(Redis) olmak üzere dört protokolü yerel olarak destekler.

Çeşitli protokolleri aynı dağıtık depolama, çok kiracılı ve ölçüm altyapısına bir araya getirir; böylece farklı motorlar için ayrı küme bakımı yapılmasını önler. Aynı zamanda on milyon ölçeğinin altındaki sorunsuz yatay ölçekleme ve milyon ölçeğindeki boş bağlantı yönetimini destekler.

Bağımsız bir ana veritabanı olarak çalışmasının yanı sıra, AnyDB mevcut PostgreSQL(PG), MariaDB(MySQL), Oracle, Valkey(Redis) ana veritabanlarının ikincil veritabanı olarak doğrudan bağlanabilir; uzak yedekleme, salt okunur analiz dağıtımı ve kademeli geçiş için kullanılır.

## Protokol Desteği

Sunucu varsayılan olarak tüm protokolleri etkinleştirir; Cargo özellik anahtarları ile ihtiyaca göre daraltılabilir. Her protokol bağımsız bir porta dinler ve yapılandırılabilir bir önek ile kendi Keyspace'ini izole eder; bu nedenle tek bir TiKV kümesi, birbirini etkilemeyen birden fazla AnyDB örneğini barındırabilir.

| Protokol | Varsayılan Port | Özellik Anahtarı | Uyumluluk ve Replikasyon Kapsamı |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL 19 protokolü ve `pgoutput` çift yönlü mantıksal replikasyon |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB 11.8 protokolü ve Binlog çift yönlü replikasyon |
| Oracle(IvorySQL) | `1521` | `oracle` | [IvorySQL](https://github.com/IvorySQL/IvorySQL) semantiğine, TNS protokolüne ve mantıksal değişiklik akışına referans |
| Valkey(Redis) | `6379` | `valkey` | Valkey 9.2 protokolü (varsayılan RESP2, `HELLO 3` ile RESP3 yükseltmesi desteklenir), Lua 5.1/Function (varsayılan RESP2, `setresp(3)` ile RESP3 etkinleştirilebilir) ve `PSYNC2`/AOF replikasyon |

Ana akış uyumluluğu ile açık kaynak uygulama ve yönetim tarafı araçları için uçtan uca regresyon testleri [compat](https://atomgit.com/anydb/compat) adresinde bulunmaktadır.

## İkincil Veritabanı ve Uzak Yedekleme

Her protokolün yerel replikasyon akışına erişim sağlayarak, AnyDB mevcut iş ana veritabanı ve uygulama kodunda değişiklik yapmadan ikincil veritabanı olarak veri senkronizasyonu gerçekleştirebilir:

- Uzak felaket kurtarma yedeklemesi: Veri merkezleri arasında üst akış ana veritabanı değişikliklerini abone olarak, tümünü aynı TiKV kümesine kalıcı olarak yazar.
- Salt okunur ve rapor yönlendirme: İş salt okunur sorguları, istatistik dışa aktarma ve yedekleme çekme taleplerini karşılayarak kaynak ana veritabanı üzerindeki yükü azaltır.
- Çift yönlü döngü önleme ve kademeli geçiş: İşlem kaynağı kimliği ile döngü replikasyonunu önler; geçiş sırasında çift yazma karşılaştırması ve geçiş provalarını destekler.

## Çok Kiracılı Yapı ve Yönetim

- Kiracı ve veritabanı yalıtımı: `u64` düzeyinde kiracı ve `u64` düzeyinde veritabanı kimlikleri desteklenir; boşta kiracı yalnızca yaklaşık 1 KB meta veri işgal eder, bağımsız iş parçacığı veya boş Region ayrılmaz.
- Bağlantı zamanlaması ve susuzlaştırma: [hio](https://crates.io/crates/hio) tabanlı her çekirdeğe bağlama ve kilit-olmayan ağ olay döngüsü; boş bağlantı durumu, bellek alt sınırını kontrol etmek için susuzlaştırılıp park edilebilir.
- Dört düzeyli zaman aşımı yönetimi: Kiracı, veritabanı, kullanıcı ve oturum dört katmanında en küçük sıfır-olmayan değer zaman aşımı üst sınırı olarak alınır; yavaş sorgular ve uzun işlemler bir biçimde kısıtlanır.
- Kullanım dağıtımı: Kiracıya, veritabanına ve kullanıcıya göre okuma/yazma, hesaplama ve depolama kullanımı gerçek zamanlı olarak istatistik altına alınır; çok kiracılı faturalandırma sistemi kurulmasını kolaylaştırır.

## Büyük Ölçekli Konteyner ve Çince Kelime Bölme

- Yüzmilyon ölçeğinde konteyner depolama: Valkey(Redis) altındaki Hash, Set, ZSet, List, Stream, Bitmap yapıları sürümlendirilmiş alt anahtarlarla bölünüp TiKV içinde saklanır; büyük konteyner silme, sürüm değişimi ve arka plan asenkron temizliği ile tamamlanır; engellenmiş kuyruklar değişiklik akışı ve çekirdekler arası bildirimle uyandırılır.
- Çince kelime bölme ve tam metin arama: SQL tam metin araması ve Valkey araması, [mcut](https://crates.io/crates/mcut) Çince kelime bölme ve [lexf](https://crates.io/crates/lexf) kök birleştirme kullanarak ters dizin oluşturur.

## Modül Yapısı

| Dizin | Sorumluluk |
| --- | --- |
| `core/` | Protokolden bağımsız tipler, aritmetik kodlama, demet serileştirme ve vektörlü ifade değerlendirme |
| `codec/` | İkili kodlama ve kod üretim araçları |
| `kv/` | TiKV gRPC aktarım katmanı, akış kontrolü, Keyspace kolu ve işlem koordinasyonu |
| `engine/` | Katalog meta verisi, AutoID, dizinler, işlem deposu, çevrimiçi DDL, bölümlendirme ve tam metin arama |
| `pg/` | PostgreSQL kablosu protokolü, ağ erişimi, SPI, mantıksal replikasyon ve sunucu tarafı |
| `sql/` | SQL ayrıştırma, optimizatör, çalışma planı üretimi, sistem görünümleri, prosedürel dil ve tetikleyiciler |
| `plugin/` | Yerleşik eklenti genişletmeleri ve PG C ABI uyumlu adaptör |
| `app/` | Gömülü çalışma zamanı, servis sürücü süreci ve komut satırı araçları |
| `tests/` | Çekirdek uyumluluk değerlendirmesi ve uçtan uca doğrulama test vakaları |

## Derleme ve Çalıştırma

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Yapılandırma dosyası [NestedText](https://nestedtext.org/) biçimini kullanır ([serde_nt](https://crates.io/crates/serde_nt) ile ayrıştırılır):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: API v2 Keyspace adı.
- `auto_create_keyspace`: Keyspace mevcut değilse PD üzerinden otomatik oluşturulup oluşturulmayacağı.
- `worker_core_cnt`: İş çekirdeği sayısı; ayrıca CDC ve GC'den sorumlu 1 altyapı çekirdeği otomatik olarak ayrılır.
- `plain_listen`: Düz metin servis dinleme adresi.
- `admin_listen`: Yönetim tarafı ve izleme metrikleri dinleme adresi.
- `default_tenant_timeout`: Yeni kiracı için varsayılan zaman aşımı şablonu (milisaniye, `0` sınırsız anlamına gelir).
- `tls_mode`: Aktarım güvenliği modu; `disabled`, `allow`, `require` desteklenir.
- `tikv.pd_endpoint_li`: Virgülle ayrılmış PD düğüm adresi listesi.

Performans yük testi ve karşılaştırma sonuçları için bkz. [bench](https://atomgit.com/anydb/bench).

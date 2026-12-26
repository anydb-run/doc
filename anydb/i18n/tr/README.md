<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/tr/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/tr/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/tr/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/tr/mobile.24.svg" width="100%" alt="AnyDB Çok Protokollü Dağıtık Veritabanı'nı denemek için tıklayın" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB, tamamen Rust ile geliştirilmiş dağıtık çok protokol veritabanıdır. [TiKV](https://github.com/tikv/tikv) anahtar

Birçok protokolü birleşik dağıtık depolama, çok kiracılı ve kullanım ölçümleme altyapısı üzerinde birleştirir; farklı motorlar için ayrı kümelerin bakımını gerektirmez. Pürüzsüz yatay ölçeklenmeyi destekler; on milyonlarca ölçeğe kadar genişletilebilir ve milyonlarca boş bağlantıyı barındırabilir.

Bağımsız bir ana veritabanı olarak çalışmanın ötesinde AnyDB, mevcut bir PostgreSQL (PG) veya Valkey (Redis) ana veritabanına doğrudan replika olarak bağlanabilir; bu sayede coğrafi yedekleme, salt okunur analiz yükü azaltma ve artımlı geçiş sağlanır. MariaDB ve Oracle için benzer yetenekler hâlâ yol haritasındadır.

## Protokol Desteği

PostgreSQL ve Valkey varsayılan olarak sunucu tarafında etkinleştirilmiştir; Cargo özellik bayrakları aracılığıyla ihtiyaç duyulduğunda daraltılabilir. MariaDB ve Oracle varsayılan özellik setine dahil değildir ve açıkça etkinleştirilmelidir. Her protokol bağımsız bir port dinler ve yapılandırılabilir bir önek aracılığıyla kendi anahtar uzayını izole eder; böylece tek bir TiKV kümesi, birbirini etkilemeden birden fazla AnyDB örneğini barındırabilir.

| Protokol | Varsayılan Port | Özellik Bayrağı | Varsayılan Durum | Uyumluluk ve Replikasyon Kapsamı |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Etkin | PostgreSQL 19 protokolü ve `pgoutput` tabanlı çift yönlü mantıksal replikasyon |
| Valkey(Redis) | `6379` | `valkey` | Etkin | Valkey 9.2 protokolü (varsayılan RESP2, `HELLO 3` ile RESP3'e yükseltilebilir), Lua 5.1/fonksiyonlar (varsayılan RESP2, `setresp(3)` ile RESP3 etkinleştirilebilir) ve `PSYNC2`/AOF replikasyonu |
| MariaDB(MySQL) | `3306` | `mariadb` | Devre dışı, yol haritasında | MariaDB 13.2 protokolü ve çift yönlü Binlog replikasyonu |
| Oracle(IvorySQL) | `1521` | `oracle` | Devre dışı, yol haritasında | [IvorySQL](https://github.com/IvorySQL/IvorySQL) tabanlı semantik, TNS protokolü ve mantıksal değişiklik akışı |

Açık kaynak uygulamalar ve yönetim araçlarının temel iş akışlarıyla uyumluluğu kapsayan uçtan uca regresyon testleri için ayrıntılar [compat](https://atomgit.com/anydb/compat) adresinde yer almaktadır.

## Replikalar ve Coğrafi Yedekleme

Her protokolün yerel replikasyon akışlarını işleyerek AnyDB, mevcut ana veritabanını veya uygulama kodunu değiştirmeden verileri replika olarak senkronize edebilir:

- Coğrafi felaket kurtarma yedeklemesi: Veri merkezleri arası üst akış ana veritabanı değişikliklerini abonelik olarak alır ve bunları aynı TiKV kümesinde merkezi olarak kalıcı hale getirir.
- Salt okuma ve raporlama yükü dağıtımı: Salt okuma iş sorgularını, istatistik dışa aktarmalarını ve yedek çekme işlemlerini işleyerek kaynak ana veritabanının yükünü azaltır.
- Çift yönlü döngü önleme ve aşamalı geçiş: İşlem kaynak tanımlayıcılarını kullanarak replikasyon döngülerini önler; geçiş döneminde çift yazma karşılaştırması ve geçiş alıştırmasını destekler.

## Çok Kiracılı Yapı ve Yönetim

- Organizasyon ve veritabanı izolasyonu: `u64` organizasyon tanımlayıcılarını ve `u64` veritabanı tanımlayıcılarını destekler. Boşta bekleyen organizasyonlar yalnızca yaklaşık 1 KB meta veri tüketir; özel iş parçacığı veya boş Region tahsis edilmez.
- Bağlantı zamanlaması ve durum susuzlaştırma: [hio](https://crates.io/crates/hio) ile çekirdek başına bağlama ve kilitsiz ağ olay döngüsü sağlanır. Boşta bağlantı durumları susuzlaştırılıp askıya alınarak bellek taban çizgisi makul bir aralıkta tutulur.
- Dört düzeyli zaman aşımı yönetimi: Organizasyon, veritabanı, kullanıcı ve oturum düzeylerindeki en küçük sıfır olmayan değer zaman aşımı üst sınırı olarak alınır; yavaş sorgular ve uzun işlemlere tek tip kısıtlama uygulanır.
- Kullanım ölçümü ve maliyet paylaşımı: Organizasyon, veritabanı ve kullanıcı bazında okuma/yazma, hesaplama ve depolama kullanımı gerçek zamanlı olarak istatistiklenir; böylece çoklu organizasyonlu faturalandırma sistemleri kurulması kolaylaşır.

## Süper Büyük Ölçekli Konteynerler ve Çince Kelime Ayrıştırma

- Yüz milyonlarca düzeyinde konteyner depolama: Valkey (Redis) içindeki Hash, Set, ZSet, List, Stream ve Bitmap konteynerleri, sürüm bilgisi içeren alt anahtarlara bölünerek TiKV'ye yazılır. Büyük konteynerler, sürüm geçişi ile birlikte asenkron arka plan temizliği yoluyla silinir; bloklayıcı kuyrukların uyandırılması ise değişiklik akışları ve çekirdekler arası bildirimler tarafından yönlendirilir.
- Çince kelime ayrıştırma ve tam metin arama: SQL tam metin araması ve Valkey Search, Çince kelime ayrıştırma için [mcut](https://crates.io/crates/mcut), terim normalleştirme için [lexf](https://crates.io/crates/lexf) kullanarak tersten indeks oluşturur.

## Yol Haritası: MariaDB ve Oracle

Bu aşamanın kullanıcıya yönelik teslimat kapsamı PostgreSQL, Valkey ve paylaşılan temel bileşenleri içerir. MariaDB ve Oracle'ın protokolleri, lehçeleri, sistem görünümleri, replikasyonu ve uyumluluk kiti hâlâ kod deposunda ve regresyon testi denetiminde tutulmaktadır, ancak varsayılan sürüme dahil edilmeyecektir:

- `app/srv` ve `app/embed` için varsayılan Cargo özellikleri yalnızca `pg`, `valkey`, `builtin_all` ve `pg_abi`'yi içerir; MariaDB veya Oracle derlemek için `mariadb` veya `oracle` özelliklerinin açıkça etkinleştirilmesi gerekir.
- Konteyner ve yerel geliştirme yapılandırmaları varsayılan olarak `mariadb.enabled` ve `oracle.enabled` değerlerini `false` olarak ayarlar; özel entegrasyon yapılandırmaları bunları yeniden etkinleştirebilir.
- İlgili görev kartları `issue/next/` dizininde, uyumluluk kiti, yönetim, replikasyon, ekosistem uygulamaları ve performans gibi kategorilere göre gruplandırılmış olarak yer alır. Mevcut ana dal henüz bunlar için paralel geliştirme kanalları tahsis etmemiştir.
- `./test.sh` ve `./sh/clippy.sh` hâlâ `--all-features` kullanmaktadır; bu nedenle iki motor için mevcut testler, mevcut kabul hedefleri yerine regresyon testi denetimi olarak kalmaya devam etmektedir.

Bunları yeniden etkinleştirmek için önce PostgreSQL, Valkey ve paylaşılan temel bileşenlerin P0/P1 birikmiş görevlerinin tamamlanması, en az bir tekrarlanabilir gerçek uygulama kabul yolunun sunulması ve bu bileşenlerin paylaşılan yürütücüleri veya protokol yollarını tekrar işgal etmeyeceğinin doğrulanması gerekir.

## Modül Yapısı

| Dizin | Sorumluluk |
| --- | --- |
| `core/` | Protokolden bağımsız türler, çerçeve kodlama/çözme, aritmetik kodlama, demet serileştirme, tam metin temel yapıları ve vektörleştirilmiş ifade değerlendirme |
| `net/` | Protokoller arası ortak ağ ilkelikleri ve dinleyici kurulumu |
| `kv/` | TiKV gRPC aktarım katmanı, yardımcı işlemci, trafik kontrolü, Keyspace işleyicileri ve işlem koordinasyonu |
| `engine/` | Dizin meta verileri, AutoID, indeksler, işlem depolama, çevrimiçi DDL, bölümlendirme, tam metin arama, organizasyon dizini, kullanım ölçümü ve değişiklik yakalama |
| `sql/` | SQL diyalektleri, ara gösterim, plan optimizasyonu, yürütücü, sanal makine ve tetikleyiciler |
| `db/pg/` | PostgreSQL protokolü, ayrıştırma, bağlama, ağ erişimi, motor, sistem görünümleri ve mantıksal replikasyon |
| `db/valkey/` | Valkey protokolü, depolama, sunucu, replikasyon, kuyruklar, Lua, JSON ve arama |
| `db/mariadb/`, `db/oracle/` | Yol haritasındaki MariaDB ve Oracle protokolleri ile uygulamaları |
| `plugin/` | Yerleşik genişletme eklentileri ve PG C ABI uyumlu adaptörler |
| `app/` | Gömülü çalışma zamanı, hizmet daemon'ları, yönetim arayüzü ve komut satırı araçları |
| `dev/` | Test dublörleri ve geliştirme yardımcı çalışma zamanları |
| `tests/` | Çekirdek uyumluluk değerlendirmesi ve uçtan uca doğrulama test senaryoları |

## Konteynerlerle hızlı başlangıç

Bağımsız [AnyDB konteyner dağıtım deposunu](https://github.com/anydb-run/docker) klonlayarak tek tıkla bir gösteri kümesi veya yerleşik konsollu yerel geliştirme ortamı başlatabilirsiniz:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimum çekirdek kümesi (veri kalıcılığı ./data/pd ve ./data/tikv dizinlerine bağlanır)
./up.js

# Veya şifresiz pgAdmin 4 ve phpMyAdmin konsollarını içeren tek tıkla yerel geliştirme ortamını başlatın
./dev.js
```

Çin anakarasındaki ağlar için AtomGit adresi `https://atomgit.com/anydb/docker.git` kullanılabilir; yapılandırma seçenekleri ve parametreleri hakkında daha fazla bilgi için [docker](https://atomgit.com/anydb/docker) belgelerine bakın.

## Derleme ve Çalıştırma

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Testleri çalıştırma

Depo kök dizininde `./test.sh` komutunu çalıştırarak tüm özellikleri etkinleştirin, rutin testleri yürütün ve başarısız olanları özetleyin. Geliştirme sırasında `-p` ile paket, `--test` ile test grubu seçerek alakasız testlerin derlenmesini önleyin. Sonuna test senaryosu parçacıkları eklenebilir.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey'in izin, komut, ağ, boru hattı ve depolama test senaryoları sırasıyla `access`, `command`, `network`, `pipeline` ve `storage` alt dizinlerindedir. Yeni senaryoları ilgili dizine ekleyin ve `main.rs` içinde modülü kaydedin. Bağımsız genel bellek yöneticisi gerektiren testler ayrı olarak derlenmelidir.

Yönetim arayüzünün bağımsız bir çalışma alanı vardır; yerel izinleri ve kullanım okuma/yazma işlemlerini kontrol etmek için `./app/admin/test.sh` komutunu çalıştırın. `--all` ekleyerek gerçek veritabanı açma, hesaplama grupları ve ölçüm süreçlerini de doğrulayabilirsiniz; bunun için önce `anydbd` derlenmelidir.

### Yapılandırma

Yapılandırma dosyaları [NestedText](https://nestedtext.org/) formatındadır ve [serde_nt](https://crates.io/crates/serde_nt) tarafından ayrıştırılır:

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: Tüm motorlar tarafından ortak kullanılan API v2 anahtar uzayı ön eki.
- `node_id`: Küresel olarak benzersiz hesaplama düğümü numarası.
- `auto_create_keyspace`: Anahtar uzayı mevcut değilse PD tarafından otomatik olarak oluşturulup oluşturulmayacağı.
- `worker_core_cnt`: Çalışma çekirdeği sayısı. Sistem, CDC ve GC için otomatik olarak ek bir altyapı çekirdeği ayırır.
- `admin_listen`: Yönetim arayüzü ve izleme metriklerinin dinleme adresi.
- `default_org_timeout`: Yeni oluşturulan organizasyonlar için varsayılan zaman aşımı şablonu; birimi milisaniyedir (`0` sınırsız anlamına gelir).
- `tls_mode`: Aktarım güvenlik modu; `disabled`, `allow` ve `require` desteklenir. Son ikisi için `tls_cert` ve `tls_key` birlikte yapılandırılmalıdır.
- `pg`, `mariadb`, `oracle`, `valkey`: Her motor için bağımsız yapılandırma bölümleri; `enabled` dinlemeyi etkinleştirir/devre dışı bırakır, `plain_listen` ise şifrelenmemiş dinleme adresini yapılandırır.
- `valkey.inline_value_max_byte`: Değerin satır içi kaydedilebileceği üst sınır; bu değeri aşanlar parçalı yola aktarılır.
- `tikv.pd_endpoint_li`: PD düğüm adreslerinin virgülle ayrılmış listesi.

## Ön Derlenmiş Yayın ve Çok Platformlu Derleme

Her `pg-v*` etiketi itildiğinde iş akışı, Linux konteynerinde Linux, macOS ve Windows (MSVC) için altı hedefin yayın paketlerini (`anydb.pg-<os>-<arch>.tar.zst` ve `SHA256SUMS.txt`) eşzamanlı olarak derler ve GitHub Releases'a yükler.

Yerel ön derleme, doğrulama ve tek tıkla yayın akışı:

```bash
# Yerel Docker çapraz derleme ile tüm hedefleri doğrula (varsayılan olarak ci/env/local.env ayna kaynağı kullanılır)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Tek tıkla yayını önizle veya çalıştır (VERSION'ı güncelle, commit oluştur, etiket ata ve SSH ile GitHub'a it)
./dist.js --dry-run
./dist.js
```

Katmanlı çevre değişkenleri (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), zamanlanmış ayna güncellemeleri ve iş akışı betik açıklamaları için bkz. [Çok Platformlu Yayın ve Sürekli Entegrasyon](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Performans stres testleri ve karşılaştırma sonuçları için [bench](https://atomgit.com/anydb/bench) belgelerine bakın.

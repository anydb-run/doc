<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/tr/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/tr/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/tr/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/tr/mobile.24.svg" width="100%" alt="AnyDB çok protokollü dağıtık veritabanını denemek için tıklayın" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB, tamamen Rust ile yazılmış, birleşik anahtar-değer depolama arayüzü, tek çekirdekli paylaşımlı kilitsiz çalışma zamanı ve yerel yüksek yoğunluklu depolama motoru üzerine kurulu çok protokollü bir veritabanıdır.

Birden fazla protokolü birleşik bir depolama motoru, çoklu kiracı desteği ve kullanım ölçümü temeli üzerinde bütünleştirir; farklı motorlar için ayrı örnekler yönetmeye gerek kalmaz. Sorunsuz ölçeklendirmeyi ve milyonlarca boşta bağlantının susuzlandırılıp askıya alınmasını destekler.

Bağımsız bir ana veritabanı olarak çalışmanın ötesinde AnyDB, mevcut bir PostgreSQL (PG) veya Valkey (Redis) ana veritabanına doğrudan replika olarak bağlanabilir; bu sayede coğrafi yedekleme, salt okunur analiz yükü azaltma ve artımlı geçiş sağlanır. MariaDB ve Oracle için benzer yetenekler hâlâ yol haritasındadır.

## Protokol Desteği

PostgreSQL ve Valkey varsayılan olarak sunucu tarafında etkinleştirilir ve Cargo özellik bayraklarıyla isteğe göre ayıklanabilir. MariaDB ve Oracle varsayılan özellik setine dahil değildir; açıkça etkinleştirilmeleri gerekir. Her protokol bağımsız bir portu dinler ve anahtar uzayı öneki aracılığıyla kendi özel veri aralığını izole eder; böylece aynı örnek, birbirini etkilemeden birden fazla çalışma alanı barındırabilir.

- PostgreSQL (`pg`, varsayılan olarak etkin, varsayılan port `5432`): PostgreSQL 19 protokolü ve `pgoutput` tabanlı çift yönlü mantıksal replikasyon.
- Valkey (`valkey`, varsayılan olarak etkin, varsayılan port `6379`): Valkey 9.2 protokolü (varsayılan olarak RESP2, `HELLO 3` ile RESP3'e yükseltilir), Lua 5.1/fonksiyonlar (varsayılan olarak RESP2, `setresp(3)` ile RESP3 etkinleştirilir) ve `PSYNC2`/AOF replikasyonu.
- MariaDB (`mariadb`, varsayılan olarak devre dışı, yol haritasında, varsayılan port `3306`): MariaDB 13.2 protokolü ve çift yönlü Binlog replikasyonu.
- Oracle (`oracle`, varsayılan olarak devre dışı, yol haritasında, varsayılan port `1521`): [IvorySQL](https://github.com/IvorySQL/IvorySQL) semantiğine, TNS protokolüne ve mantıksal değişiklik akışına dayanır.

Açık kaynak uygulamalar ve yönetim araçlarının temel iş akışlarıyla uyumluluğu kapsayan uçtan uca regresyon testleri için ayrıntılar [compat](https://atomgit.com/anydb/compat) adresinde yer almaktadır.

## Replikalar ve Coğrafi Yedekleme

Her protokolün yerel replikasyon akışlarını işleyerek AnyDB, mevcut ana veritabanını veya uygulama kodunu değiştirmeden verileri replika olarak senkronize edebilir:

- Coğrafi olarak dağıtık felaket kurtarma yedeklemesi: Veri merkezleri arası üst akış ana veritabanı değişikliklerine abone olur ve bunları birleşik anahtar-değer depolamasında kalıcı olarak saklar.
- Salt okuma ve raporlama yükü dağıtımı: Salt okuma iş sorgularını, istatistik dışa aktarmalarını ve yedek çekme işlemlerini işleyerek kaynak ana veritabanının yükünü azaltır.
- Çift yönlü döngü önleme ve aşamalı geçiş: İşlem kaynak tanımlayıcılarını kullanarak replikasyon döngülerini önler; geçiş döneminde çift yazma karşılaştırması ve geçiş alıştırmasını destekler.

## Çok Kiracılı Yapı ve Yönetim

- Organizasyon ve veritabanı izolasyonu: `u64` organizasyon tanımlayıcılarını ve `u64` veritabanı tanımlayıcılarını destekler. Boşta olan organizasyonlar yalnızca yaklaşık 1 KB meta veri tüketir; özel iş parçacığı veya boş alan tahsis edilmez.
- Bağlantı zamanlaması ve durum susuzlaştırma: [hio](https://crates.io/crates/hio) ile çekirdek başına bağlama ve kilitsiz ağ olay döngüsü sağlanır. Boşta bağlantı durumları susuzlaştırılıp askıya alınarak bellek taban çizgisi makul bir aralıkta tutulur.
- Dört düzeyli zaman aşımı yönetimi: Organizasyon, veritabanı, kullanıcı ve oturum düzeylerindeki en küçük sıfır olmayan değer zaman aşımı üst sınırı olarak alınır; yavaş sorgular ve uzun işlemlere tek tip kısıtlama uygulanır.
- Kullanım ölçümü ve maliyet paylaşımı: Organizasyon, veritabanı ve kullanıcı bazında okuma/yazma, hesaplama ve depolama kullanımı gerçek zamanlı olarak istatistiklenir; böylece çoklu organizasyonlu faturalandırma sistemleri kurulması kolaylaşır.

## Süper Büyük Ölçekli Konteynerler ve Çince Kelime Ayrıştırma

- Yüz milyonlarca kapsayıcı depolaması: Valkey (Redis) içindeki Hash, Set, ZSet, List, Stream ve Bitmap kapsayıcıları sürüm bilgisi içeren alt anahtarlara bölünerek anahtar-değer depolamasına kaydedilir. Büyük kapsayıcılar, sürüm geçişleri ile asenkron arka plan temizleme mekanizması aracılığıyla silinir; bloklayan kuyrukların uyandırılması ise değişiklik akışları ve çekirdekler arası bildirimler tarafından yönetilir.
- Çince kelime ayrıştırma ve tam metin arama: SQL tam metin araması ve Valkey Search, Çince kelime ayrıştırma için [mcut](https://crates.io/crates/mcut), terim normalleştirme için [lexf](https://crates.io/crates/lexf) kullanarak tersten indeks oluşturur.

## Yol Haritası: MariaDB ve Oracle

Bu aşamanın kullanıcıya yönelik teslimat kapsamı PostgreSQL, Valkey ve paylaşılan temel bileşenleri içerir. MariaDB ve Oracle'ın protokolleri, lehçeleri, sistem görünümleri, replikasyonu ve uyumluluk kiti hâlâ kod deposunda ve regresyon testi denetiminde tutulmaktadır, ancak varsayılan sürüme dahil edilmeyecektir:

- `app/srv` ve `app/embed` için varsayılan Cargo özellikleri yalnızca `pg`, `valkey`, `builtin_all` ve `pg_abi`'yi içerir; MariaDB veya Oracle derlemek için `mariadb` veya `oracle` özelliklerinin açıkça etkinleştirilmesi gerekir.
- Konteyner ve yerel geliştirme yapılandırmaları varsayılan olarak `mariadb.enabled` ve `oracle.enabled` değerlerini `false` olarak ayarlar; özel entegrasyon yapılandırmaları bunları yeniden etkinleştirebilir.
- İlgili görev kartları `issue/next/` dizininde, uyumluluk kiti, yönetim, replikasyon, ekosistem uygulamaları ve performans gibi kategorilere göre gruplandırılmış olarak yer alır. Mevcut ana dal henüz bunlar için paralel geliştirme kanalları tahsis etmemiştir.
- `./test.sh` ve `./sh/clippy.sh` hâlâ `--all-features` kullanmaktadır; bu nedenle iki motor için mevcut testler, mevcut kabul hedefleri yerine regresyon testi denetimi olarak kalmaya devam etmektedir.

Bunları yeniden etkinleştirmek için önce PostgreSQL, Valkey ve paylaşılan temel bileşenlerin P0/P1 birikmiş görevlerinin tamamlanması, en az bir tekrarlanabilir gerçek uygulama kabul yolunun sunulması ve bu bileşenlerin paylaşılan yürütücüleri veya protokol yollarını tekrar işgal etmeyeceğinin doğrulanması gerekir.

## Modül Yapısı

- `core/`: Protokolden bağımsız temel türler, aritmetik kodlama, demet serileştirme, tam metin temel yapıları ve vektörleştirilmiş ifade değerlendirme.
- `net/`: Protokoller arası ortak ağ ilkelleri ve dinleyici kurulumu.
- `kv/`: Birleşik depolama arayüzü (`spi`), kompakt format, yerel LSM motoru, MVCC işlemleri, parça yönlendirme, RPC ve asenkron sıkıştırma.
- `engine/`: Katalog meta verileri, AutoID, indeksler, işlem depolaması, çevrimiçi DDL, bölümleme, tam metin arama, organizasyon kataloğu, kullanım ölçümü ve değişiklik yakalama.
- `sql/`: SQL lehçeleri, ara temsil, plan optimizasyonu, yürütücü, sanal makine ve tetikleyiciler.
- `db/pg/`: PostgreSQL protokolü, ayrıştırma, bağlama, ağ erişimi, motor, sistem görünümleri ve mantıksal replikasyon.
- `db/valkey/`: Valkey protokolü, depolama, sunucu, replikasyon, kuyruklar, Lua, JSON ve arama.
- `db/mariadb/`, `db/oracle/`: Yol haritasındaki MariaDB ve Oracle protokolleri ile uygulamaları.
- `plugin/`: Yerleşik genişletme eklentileri ve PG C ABI uyumlu adaptörler.
- `app/`: Gömülü çalışma zamanı, hizmet arka plan süreci, yönetim arayüzü ve komut satırı araçları.
- `dev/`: Test taklitleri ve geliştirme yardımcı çalışma zamanı.
- `tests/`: Çekirdek uyumluluk değerlendirmeleri ve uçtan uca doğrulama test durumları.

## Konteynerlerle hızlı başlangıç

Bağımsız [AnyDB kapsayıcı dağıtım deposunu](https://github.com/anydb-run/docker) klonlayarak tek tıkla yerel tek düğümlü veya yerleşik kontrol konsollu bir geliştirme ortamı başlatabilirsiniz:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimum tek düğümlü hizmet (veriler ./data/anydb konumuna kalıcı olarak bağlanır)
./up.js

# Veya şifresiz pgAdmin 4, phpMyAdmin ve DbGate konsollarını içeren tek tıkla yerel geliştirme ortamıyla başlatın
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
```

- `keyspace_prefix`: Tüm motorların ortak kullandığı anahtar uzayı öneki.
- `node_id`: Global olarak benzersiz düğüm numarası.
- `auto_create_keyspace`: Anahtar uzayı mevcut değilse otomatik olarak oluşturulup oluşturulmayacağı.
- `worker_core_cnt`: Çalışma çekirdeği sayısı. Sistem, CDC ve GC için otomatik olarak ek bir altyapı çekirdeği ayırır.
- `admin_listen`: Yönetim arayüzü ve izleme metriklerinin dinleme adresi.
- `default_org_timeout`: Yeni oluşturulan organizasyonlar için varsayılan zaman aşımı şablonu; birimi milisaniyedir (`0` sınırsız anlamına gelir).
- `tls_mode`: Aktarım güvenlik modu; `disabled`, `allow` ve `require` desteklenir. Son ikisi için `tls_cert` ve `tls_key` birlikte yapılandırılmalıdır.
- `pg`, `mariadb`, `oracle`, `valkey`: Her motor için bağımsız yapılandırma bölümleri; `enabled` dinlemeyi etkinleştirir/devre dışı bırakır, `plain_listen` ise şifrelenmemiş dinleme adresini yapılandırır.
- `valkey.inline_value_max_byte`: Değerin satır içi kaydedilebileceği üst sınır; bu değeri aşanlar parçalı yola aktarılır.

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

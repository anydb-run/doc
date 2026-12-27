<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="AnyDB çok protokollü dağıtık veritabanını denemek için tıklayın" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB, tamamen Rust ile yazılmış, birleşik bir anahtar-değer depolama arayüzü, tek çekirdekli paylaşımlı kilit içermeyen bir çalışma zamanı ve yerel yüksek yoğunluklu bir depolama motoru üzerine kurulu çok protokollü bir veritabanıdır.

Birden fazla protokolü birleşik bir depolama motoru, çoklu kiracılık ve kullanım ölçümü altyapısı üzerinde birleştirerek farklı motorlar için ayrı örnekler yönetme ihtiyacını ortadan kaldırır. Milyonlarca boşta olan bağlantının sorunsuz ölçeklenmesini ve askıya alınmasını destekler.

AnyDB, bağımsız bir birincil veritabanı olarak çalışmanın yanı sıra, saha dışı yedekleme, salt okunur analitik yükünün azaltılması ve kademeli geçiş için mevcut bir PostgreSQL (PG) veya Valkey (Redis) birincil örneğinin kopyası olarak da doğrudan bağlanabilir. MariaDB ve Oracle için benzer yetenekler ise yol haritasında yer almaktadır.

## Protokol Desteği

PostgreSQL ve Valkey sunucuda varsayılan olarak etkinleştirilmiştir ve Cargo özellik bayrakları aracılığıyla isteğe bağlı olarak devre dışı bırakılabilir. MariaDB ve Oracle varsayılan özellik setinin bir parçası değildir ve açıkça etkinleştirilmelidir. Her protokol kendi portunu dinler ve anahtar uzayı önekleri aracılığıyla kendine ait veri aralığını izole eder; bu da tek bir örneğin müdahale olmaksızın birden çok çalışma alanı barındırmasına olanak tanır.

- PostgreSQL (`pg`, varsayılan olarak etkin, varsayılan port `5432`): PostgreSQL 19 protokolü ve `pgoutput` tabanlı çift yönlü mantıksal replikasyon.
- Valkey (`valkey`, varsayılan olarak etkin, varsayılan port `6379`): Valkey 9.2 protokolü (varsayılan olarak RESP2, `HELLO 3` ile RESP3'e yükseltilir), Lua 5.1/fonksiyonlar (varsayılan olarak RESP2, `setresp(3)` ile RESP3 etkinleştirilir) ve `PSYNC2`/AOF replikasyonu.
- MariaDB (`mariadb`, varsayılan olarak devre dışı, yol haritasında, varsayılan port `3306`): MariaDB 13.2 protokolü ve çift yönlü Binlog replikasyonu.
- Oracle (`oracle`, varsayılan olarak devre dışı, yol haritasında, varsayılan port `1521`): [IvorySQL](https://github.com/IvorySQL/IvorySQL) tabanlı anlambilim, TNS protokolü ve mantıksal değişiklik akışları.

Açık kaynak uygulamaların ve yönetim araçlarının temel iş akışlarıyla uyumluluğu kapsayan uçtan uca regresyon testleri; ayrıntılar için [compat](https://atomgit.com/anydb/compat) bölümüne bakın.

## Tekrarlama ve Yer Dışı Yedekleme

Her protokolün yerel tekrarlama akışlarını işleyerek AnyDB, mevcut birincil veritabanlarını veya uygulama kodunu değiştirmeden verileri bir replika olarak senkronize edebilir:

- Veri merkezi arası felaket kurtarma yedeklemesi: Farklı veri merkezlerindeki yukarı akış birincil veritabanlarındaki değişikliklere abone olun ve bunları birleşik anahtar-değer deposuna kalıcı olarak kaydedin.
- Salt okunur ve raporlama yük aktarımı: Kaynak birincil üzerindeki yükü azaltmak için salt okunur iş sorgularını, istatistik dışa aktarmalarını ve yedekleme çekme işlemlerini yönetin.
- Çift yönlü döngü önleme ve aşamalı geçiş: Tekrarlama döngülerini önlemek için işlem kökeni tanımlayıcılarını kullanın; geçiş sırasında çift yazma karşılaştırmasını ve geçiş tatbikatlarını destekleyin.

## Çoklu Kiracılık ve Yönetim

- Kuruluş ve veritabanı izolasyonu: `u64` kuruluş tanımlayıcılarını ve `u64` veritabanı tanımlayıcılarını destekler. Boşta bir kuruluş yaklaşık 1 KB meta veri tüketir ve özel iş parçacıkları veya alanlar tahsis etmez.
- Bağlantı zamanlaması ve durum susuzlaştırma: Çekirdek başına bağlama ve kilitsiz ağ olay döngüleri [hio](https://crates.io/crates/hio) aracılığıyla uygulanır. Boşta bağlantı durumu, bellek tabanını makul sınırlar içinde tutmak için susuzlaştırılıp askıya alınabilir.
- Dört seviyeli zaman aşımı yönetimi: Kuruluş, veritabanı, kullanıcı ve oturum seviyeleri arasındaki en küçük sıfır-olmayan değer, zaman aşımı tavanı olarak hizmet eder ve yavaş sorgular ile uzun süren işlemler üzerinde tek tip bir kısıtlama uygular.
- Kullanım ölçümü ve maliyet tahsisi: Okuma/yazma, hesaplama ve depolama kullanımı kuruluş, veritabanı ve kullanıcı başına gerçek zamanlı olarak izlenir; bu da çoklu kuruluş faturalandırma sistemlerini kolaylaştırır.

## Ultra-Büyük Konteynerler ve Çince Kelime Ayırma

- Yüz milyonlarca ölçeğinde konteyner depolama: Valkey (Redis) içindeki Hash, Set, ZSet, List, Stream ve Bitmap konteynerleri, sürümlemiş alt anahtarlara ayrıştırılır ve anahtar-değer deposunda saklanır. Büyük konteynerler, sürüm geçişi ile birlikte asenkron arka plan temizliği yoluyla silinir; engellenmiş kuyruk uyanışları ise değişiklik akışları ve çekirdekler arası bildirimler tarafından yönlendirilir.
- Çince kelime ayırma ve tam metin arama: Hem SQL tam metin araması hem de Valkey Search, ters indeksler oluşturmak için Çince kelime ayırma amacıyla [mcut](https://crates.io/crates/mcut) ve kökleştirme amacıyla [lexf](https://crates.io/crates/lexf) kullanır.

## Yol Haritası: MariaDB & Oracle

Bu aşamanın kullanıcıya yönelik teslimat kapsamı PostgreSQL, Valkey ve paylaşılan altyapıyı içerir. MariaDB ve Oracle'a ait protokoller, lehçeler, sistem görünümleri, replikasyon ve uyumluluk test paketleri kod tabanında ve regresyon testi engellerinde kalmaya devam etse de varsayılan dağıtıma dahil edilmemiştir:

- `app/srv` ve `app/embed` için varsayılan Cargo özellikleri yalnızca `pg`, `valkey`, `builtin_all` ve `pg_abi`'yi içerir; MariaDB veya Oracle derlemesi için `mariadb` veya `oracle` özelliğinin açıkça etkinleştirilmesi gerekir.
- Konteyner ve yerel geliştirme yapılandırmalarında `mariadb.enabled` ve `oracle.enabled` varsayılan olarak `false` şeklindedir; özel entegrasyon profilleri bunları yeniden etkinleştirebilir.
- İlgili görev kartları `issue/next/` altında yer alır ve uyumluluk test paketleri, yönetim, replikasyon, ekosistem uygulamaları ve performans gibi kategorilere göre gruplandırılmıştır. Mevcut ana hat üzerinde bunlara atanmış paralel geliştirme kolları bulunmamaktadır.
- `./test.sh` ve `./sh/clippy.sh` hâlâ `--all-features` kullanmaktadır, bu nedenle her iki motora ait mevcut testler güncel kabul kriterleri yerine regresyon testi engelleri olarak kalmaya devam etmektedir.

Bunları yeniden etkinleştirmek için önce PostgreSQL, Valkey ve paylaşılan altyapıya ilişkin P0/P1 biriktirme listesi maddelerinin tamamlanması, en az bir tekrarlanabilir gerçek uygulama kabul yolunun sunulması ve paylaşılan yürütücüler veya protokol yolları için yeniden rekabet etmeyeceklerinin teyit edilmesi gerekmektedir.

## Modül Yapısı

- `core/`: Protokolden bağımsız ilkel türler, aritmetik kodlama, demet serileştirme, tam metin altyapısı ve vektörleştirilmiş ifade değerlendirme.
- `net/`: Paylaşılan ağ ilkel türleri ve protokoller arası dinleyici birleştirme.
- `kv/`: Birleşik depolama arayüzü (`spi`), kompakt formatlar, yerel LSM motoru, MVCC işlemleri, parça yönlendirmesi, RPC ve asenkron sıkıştırma.
- `engine/`: Katalog üst verileri, AutoID, indeksler, işlemsel depolama, çevrimiçi DDL, bölümlendirme, tam metin arama, organizasyon dizini, kullanım ölçümü ve veri değişikliği yakalama.
- `sql/`: SQL lehçeleri, ara temsil, plan optimizasyonu, yürütücü, sanal makine ve tetikleyiciler.
- `db/pg/`: PostgreSQL protokolü, ayrıştırma, bağlama, ağ erişimi, motor, sistem görünümleri ve mantıksal replikasyon.
- `db/valkey/`: Valkey protokolü, depolama, sunucu, replikasyon, kuyruklar, Lua, JSON ve arama.
- `db/mariadb/`, `db/oracle/`: Yol haritasında yer alan MariaDB ve Oracle protokolü ile uygulamaları.
- `plugin/`: Yerleşik uzantı eklentileri ve PG C ABI uyumlu adaptörler.
- `app/`: Gömülü çalışma zamanı, hizmet arka plan süreçleri, yönetim arayüzleri ve komut satırı araçları.
- `dev/`: Test taslakları ve geliştirme yardımcı çalışma zamanları.
- `tests/`: Temel uyumluluk değerlendirmesi ve uçtan uca doğrulama test durumları.

## Konteynerlerle hızlı başlangıç

Yerel tek düğümlü veya dahili konsol geliştirme ortamını tek komutla başlatmak için bağımsız [AnyDB konteyner dağıtım deposunu](https://github.com/anydb-run/docker) klonlayın:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal tek düğümlü hizmet (veriler ./data/anydb konumuna kalıcı olarak kaydedilir)
./up.js

# Veya şifresiz pgAdmin 4, phpMyAdmin ve DbGate konsollarını içeren tek tıkla yerel geliştirme ortamını başlatın
./dev.js
```

Çin anakarasındaki ağlar için bunun yerine `https://atomgit.com/anydb/docker.git` AtomGit adresini kullanabilirsiniz; yapılandırma seçenekleri ve parametreleri hakkında daha fazla bilgi için [docker](https://atomgit.com/anydb/docker) bölümüne bakın.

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

Depo kök dizininde `./test.sh` komutunu çalıştırarak tüm özellikleri etkinleştirin, düzenli testleri çalıştırın ve başarısızlıkları özetleyin. Geliştirme sırasında, alakasız testlerin derlenmesini önlemek için paketleri seçmek üzere `-p` ve test gruplarını seçmek üzere `--test` parametrelerini kullanın. Sonuna bir test durumu adı parçası ekleyebilirsiniz.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey'in izin, komut, ağ, boru hattı ve depolama test durumları sırasıyla `access`, `command`, `network`, `pipeline` ve `storage` dizinleri altındadır. Yeni test durumlarını ilgili dizine koyun ve modülü `main.rs` dosyasında kaydedin. Bağımsız bir küresel bellek yöneticisi gerektiren testlerin ayrı olarak derlenmesi gerekir.

Yönetim arayüzünün kendine ait bir çalışma alanı vardır; yerel izinleri ve okuma/yazma kullanımını doğrulamak için `./app/admin/test.sh` komutunu çalıştırın. `--all` eklemek, gerçek veritabanı oluşturma, hesaplama grupları ve ölçüm iş akışlarını da doğrular, ancak önce `anydbd`'yi derlemeniz gerekir.

### Yapılandırma

Yapılandırma dosyaları [NestedText](https://nestedtext.org/) formatını kullanır ve [serde_nt](https://crates.io/crates/serde_nt) tarafından ayrıştırılır:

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

- `keyspace_prefix`: Motorlar arasında paylaşılan anahtar uzayı ön eki.
- `node_id`: Küresel olarak benzersiz düğüm tanımlayıcısı.
- `auto_create_keyspace`: Anahtar uzayı mevcut değilse otomatik olarak oluşturulup oluşturulmayacağı.
- `worker_core_cnt`: İşçi çekirdeklerinin sayısı. Sistem, CDC ve GC için ek bir altyapı çekirdeğini otomatik olarak tahsis eder.
- `admin_listen`: Yönetim arayüzü ve izleme metrikleri için dinleme adresi.
- `default_org_timeout`: Yeni oluşturulan kuruluşlar için varsayılan zaman aşımı şablonu, milisaniye cinsinden (`0` sınırsız anlamına gelir).
- `tls_mode`: Taşıma güvenlik modu; `disabled`, `allow` ve `require` değerlerini destekler. Son iki mod için hem `tls_cert` hem de `tls_key` yapılandırılmalıdır.
- `pg`, `mariadb`, `oracle`, `valkey`: Her motor için bağımsız yapılandırma bölümleri; `enabled` dinleyicinin etkin olup olmadığını kontrol eder, `plain_listen` ise düz metin dinleme adresini yapılandırır.
- `valkey.inline_value_max_byte`: Değerleri satır içi olarak dahil etmek için izin verilen maksimum boyut; bu sınırı aşan değerler parçalı yola aktarılır.

## Önceden Derlenmiş Sürümler ve Platformlar Arası Derlemeler

Her `pg-v*` etiketi gönderildiğinde, iş akışı Linux, macOS ve Windows (MSVC) platformlarındaki altı hedef için sürüm paketlerini bir Linux konteynerinde eş zamanlı olarak derler (`anydb.pg-<os>-<arch>.tar.zst` ve `SHA256SUMS.txt`) ve bunları GitHub Sürümleri'ne yayınlar.

Yerel deneme sürümü derlemesi, doğrulama ve tek tıkla sürüm oluşturma süreci:

```bash
# Tüm hedefleri Docker ile yerel olarak çapraz derleyin ve doğrulayın (varsayılan olarak ci/env/local.env ayna kaynağını kullanır)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Tek tıkla sürümü önizleyin veya çalıştırın (VERSION'ı güncelleyin, commit yapın, etiketleyin ve SSH aracılığıyla GitHub'a gönderin)
./dist.js --dry-run
./dist.js
```

Katmanlı ortam değişkenleri (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), planlanmış görüntü güncellemeleri ve iş akışı betiği dokümantasyonu için [Platformlar Arası Sürüm ve Sürekli Entegrasyon](https://atomgit.com/anydb/anydb/blob/main/ci/README.md) bölümüne bakın.

Performans stres testi ve karşılaştırma sonuçları için [bench](https://atomgit.com/anydb/bench) bölümüne bakın.

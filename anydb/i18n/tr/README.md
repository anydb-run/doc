# AnyDB

AnyDB, tamamen Rust ile yazılmış dağıtık, çok protokollü bir veritabanıdır. [TiKV](https://github.com/tikv/tikv) anahtar-değer deposu ve kilitsız çekirdek başına zamanlama altyapısı üzerine kurulu olup şu anda ana hat olarak PostgreSQL (PG) ve Valkey (Redis) sunarken, ortak org, katalog, işlem, indeks ve çöp toplama altyapısını sürekli olarak güçlendirmektedir. MariaDB (MySQL) ve Oracle (IvorySQL) uygulamaları ve testleri korunmakta olup varsayılan olarak devre dışı bırakılmış ve yol haritasına alınmıştır.

Çok sayıda protokolü tek bir dağıtık depolama, çok kiracılılık ve ölçümleme altyapısı üzerinde bir araya getirerek farklı motorlar için ayrı kümeler yönetme ihtiyacını ortadan kaldırır. Ayrıca on milyonlar mertebesinde sorunsuz yatay ölçekleme destekler ve milyonlarca atıl bağlantıya ev sahipliği yapabilir.

Bağımsız bir birincil veritabanı olarak çalışmanın yanı sıra AnyDB, yer dışı yedekleme, salt okunur analitik iş yükü aktarımı ve kademeli geçiş amacıyla mevcut bir PostgreSQL (PG) veya Valkey (Redis) birincil veritabanının bir kopyası olarak doğrudan eklenebilir. MariaDB ve Oracle için aynı yetenekler yol haritasında kalmaktadır.

## Protokol Desteği

PostgreSQL ve Valkey sunucuda varsayılan olarak etkinleştirilmiştir ve Cargo özellik bayrakları kullanılarak seçili olarak devre dışı bırakılabilir. MariaDB ve Oracle varsayılan özellik setinin bir parçası değildir ve açık bir tercih gerektirir. Her protokol ayrı bir bağlantı noktasında dinler ve yapılandırılabilir bir önek kullanarak kendi Keyspace'ini yalıtır; bu da tek bir TiKV kümesinin çok sayıda AnyDB örneğini müdahale olmadan barındırmasına olanak tanır.

| Protokol | Varsayılan Bağlantı Noktası | Özellik Bayrağı | Varsayılan Durum | Uyumluluk ve Kopyalama Kapsamı |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Etkin | `pgoutput` aracılığıyla PostgreSQL 19 protokolü ve çift yönlü mantıksal kopyalama |
| Valkey(Redis) | `6379` | `valkey` | Etkin | Valkey 9.2 protokolü (varsayılan olarak RESP2, `HELLO 3` ile RESP3 yükseltmesi), Lua 5.1/Fonksiyon (varsayılan olarak RESP2, `setresp(3)` ile RESP3 etkinleştirilir) ve `PSYNC2`/AOF kopyalama |
| MariaDB(MySQL) | `3306` | `mariadb` | Devre dışı, yol haritası | MariaDB 11.8 protokolü ve çift yönlü Binlog kopyalama |
| Oracle(IvorySQL) | `1521` | `oracle` | Devre dışı, yol haritası | [IvorySQL](https://github.com/IvorySQL/IvorySQL) tabanlı anlam bilgisi, TNS protokolü ve mantıksal değişiklik akışları |

Açık kaynak uygulamalar ve yönetim araçlarıyla çekirdek iş akışı uyumluluğunu kapsayan uçtan uca regresyon testleri [compat](https://atomgit.com/anydb/compat) adresinde mevcuttur.

## Kopyalar ve Yer Dışı Yedekleme

Her protokolün yerel replikasyon akışını alarak AnyDB, mevcut birincil veritabanlarını veya uygulama kodunu değiştirmeden bir replika olarak verileri senkronize edebilir:

- Uzak konumda felaket kurtarma yedeklemesi: Veri merkezleri arasında üst akış birincilinden gelen değişikliklere abone olarak bunları aynı TiKV kümesinde merkezi biçimde kalıcı hale getirin.
- Sadece okuma ve raporlama yükünün azaltılması: Kaynak birincil üzerindeki yükü azaltmak için sadece okuma işlemlerini, istatistiksel dışa aktarmaları ve yedekleme çekme işlemlerini yönetin.
- İki yönlü döngü önleme ve aşamalı geçiş: Replikasyon döngülerini önlemek için işlem köken tanımlayıcılarını kullanın; geçiş sırasında çift yazma karşılaştırmaları ve geçiş denemeleri için destek sağlayın.

## Çoklu Kiracılık ve Yönetim

- Organizasyon ve veritabanı izolasyonu: `u64` organizasyon tanımlayıcılarını ve `u64` veritabanı tanımlayıcılarını destekler. Boşta olan bir organizasyon yalnızca yaklaşık 1 KB meta veri tüketir ve kendine özel iş parçacıkları veya boş Bölgeler tahsis edilmez.
- Bağlantı zamanlaması ve susuzlaştırma: [hio](https://crates.io/crates/hio) kullanarak çekirdek başına sabitleme ve kilitsiz ağ olay döngüleri uygular. Boşta olan bağlantı durumu, bellek tabanını kontrol altında tutmak için susuzlaştırılıp bekleme moduna alınabilir.
- Dört seviyeli zaman aşımı yönetimi: Organizasyon, veritabanı, kullanıcı ve oturum seviyeleri arasındaki en küçük sıfır olmayan değer zaman aşımı sınırı olarak kullanılır; bu da yavaş sorgular ve uzun süren işlemler üzerinde tekdüze kısıtlamalar sağlar.
- Kullanım ölçümü ve maliyet dağıtımı: Organizasyon, veritabanı ve kullanıcı bazında okuma/yazma, işlem ve depolama kullanımına ilişkin gerçek zamanlı istatistikler sunarak çoklu organizasyonlu bir faturalandırma sistemi oluşturmayı kolaylaştırır.

## Büyük Ölçekli Konteynerler ve Çince Kelime Ayırma

- Yüz milyonlarca konteyner için depolama: Valkey'deki (Redis) Hash, Set, ZSet, List, Stream ve Bitmap konteynerleri, sürüm bazlı alt anahtarlara bölünerek TiKV'de saklanır. Büyük konteynerler, sürüm geçişi ile birlikte asenkron arka plan temizleme yoluyla silinirken, bloklayan kuyruklar için uyandırma işlemleri değişiklik akışları ve çekirdekler arası bildirimler tarafından yönlendirilir.
- Çince kelime ayırma ve tam metin arama: SQL tam metin araması ve Valkey Search, ters indeksler oluşturmak için Çince kelime ayırma işleminde [mcut](https://crates.io/crates/mcut) ve kelime biçimi normalleştirmede [lexf](https://crates.io/crates/lexf) kullanır.

## Yol Haritası: MariaDB ve Oracle

Bu aşamada kullanıcıya görünen teslimat kapsamı PostgreSQL, Valkey ve paylaşılan temel katmandır. MariaDB ve Oracle protokol, dilbilgisi, sistem-görünümü, replikasyon ve uyumluluk paketleri depoda ve regresyon denetiminde kalmaya devam eder; ancak varsayılan dağıtımın parçası değildir:

- `app/srv` ve `app/embed` modüllerinin varsayılan Cargo özellikleri yalnızca `pg`, `valkey`, `builtin_all` ve `pg_abi` içerir; MariaDB veya Oracle derlemesi için açıkça `mariadb` veya `oracle` özelliği gereklidir.
- Konteyner ve yerel geliştirme yapılandırmalarında `mariadb.enabled` ve `oracle.enabled` varsayılan olarak `false`'tır; özel entegrasyon yapılandırmaları bu ayarları yeniden etkinleştirebilir.
- Görev kartları `issue/next/` altında, uyumluluk paketi, yönetim, replikasyon, ekosistem uygulamaları ve performans kategorilerine göre gruplanmıştır. Mevcut ana dal bu görevler için eş zamanlı iş akışları yönlendirmez.
- `./test.sh` ve `./sh/clippy.sh` betikleri `--all-features` kullanmaya devam eder; bu nedenle her iki motor için mevcut testler güncel bir kabul hedefi olmaktan ziyade bir no-regresyon denetim aracı olarak kalır.

Bunları yeniden etkinleştirmek için PostgreSQL, Valkey ve paylaşılan temel katmanın P0/P1 birikmiş işlerinin tasfiye edilmesi, en az bir tekrarlanabilir gerçek uygulama kabul yolunun sağlanması ve paylaşılan yürütücü veya protokol yollarını tekrar ele geçirmediklerinin doğrulanması gerekir.

## Modül Yapısı

| Dizin | Sorumluluklar |
| --- | --- |
| `core/` | Protokolden bağımsız türler, aritmetik kodlama, demet serileştirme ve vektörlü ifade değerlendirme |
| `codec/` | İkili kodlama ve kod üretme araçları |
| `kv/` | TiKV gRPC aktarım katmanı, akış kontrolü, Keyspace yöneticileri ve işlem koordinasyonu |
| `engine/` | Katalog meta verileri, AutoID, dizinler, işlemsel depolama, çevrimiçi DDL, bölümlendirme ve tam metin arama |
| `pg/` | PostgreSQL ağ protokolü, ağ girişi, SPI, mantıksal replikasyon ve sunucu |
| `sql/` | SQL ayrıştırma, optimize edici, yürütme planı oluşturma, sistem görünümleri, prosedürel diller ve tetikleyiciler |
| `plugin/` | Yerleşik uzantı eklentileri ve PG C ABI uyumluluk adaptörleri |
| `app/` | Gömülü çalışma zamanı, hizmet arka plan işlemi ve komut satırı araçları |
| `tests/` | Temel uyumluluk değerlendirmeleri ve uçtan uca doğrulama test durumları |

## Konteynerlerle Hızlı Başlangıç

Tek tıkla bir demo kümesi ya da dahili konsollu bir yerel geliştirme ortamı kurmak için bağımsız [AnyDB konteyner dağıtım deposunu](https://github.com/anydb-run/docker) klonlayın:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal çekirdek kümesi (veri kalıcılığı ./data/pd ve ./data/tikv konumlarına bağlanmıştır)
./up.js

# Veya şifresiz pgAdmin 4 ve phpMyAdmin konsolu ile tek tıkla yerel geliştirme ortamını başlatın
./dev.js
```

Çin anakarasındaki ağlar için bunun yerine AtomGit URL'si `https://atomgit.com/anydb/docker.git` kullanılabilir; yapılandırma seçenekleri ve parametreleri hakkında daha fazla bilgi için [docker](https://atomgit.com/anydb/docker) adresine bakın.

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

Yapılandırma dosyaları [NestedText](https://nestedtext.org/) formatını kullanır ve [serde_nt](https://crates.io/crates/serde_nt) tarafından ayrıştırılır:

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: API v2 Keyspace adı.
- `auto_create_keyspace`: Keyspace mevcut değilse PD aracılığıyla otomatik olarak oluşturulup oluşturulmayacağı.
- `worker_core_cnt`: işçi çekirdek sayısı. CDC ve GC için otomatik olarak ek bir altyapı çekirdeği ayrılır.
- `plain_listen`: düz metin hizmetleri için dinleme adresi.
- `admin_listen`: yönetim arayüzü ve izleme metrikleri için dinleme adresi.
- `default_org_timeout`: yeni oluşturulan organizasyonlar için varsayılan zaman aşımı şablonu, milisaniye cinsinden (`0` sınırsız anlamına gelir).
- `tls_mode`: aktarım güvenlik modu; `disabled`, `allow` ve `require` değerlerini destekler.
- `tikv.pd_endpoint_li`: virgülle ayrılmış PD düğüm adresleri listesi.

Performans stres testleri ve karşılaştırmalı sonuçlar için [bench](https://atomgit.com/anydb/bench) adresine bakın.

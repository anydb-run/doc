# Yapılandırma Dosyası Referansı

AnyDB, [NestedText](https://nestedtext.org/) (`.nt`) dizin tabanlı yapılandırmayı kullanır; tüm alanlar başlangıçta sıkı modda doğrulanır, yazım hataları veya bilinmeyen alanlar başlatmayı doğrudan reddeder.

Yapılandırma dizini çözümleme önceliği: komut satırı `--conf-dir` > ortam değişkeni `ANYDB_CONF_DIR` > varsayılan yol `/etc/anydb`.

Dizin içindeki `node.nt` zorunlu bir dosyadır; diğer `.nt` dosyaları ilgili rolleri etkinleştirmek için ihtiyaca göre yerleştirilebilir, ayrıca dosya içinde açıkça `enabled: false` yazılarak devre dışı bırakılabilir.

## Zorunlu: node.nt

`node.nt`, düğüm kimliğini, dinleme adresini, çekir

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 127.0.0.1:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

Üst düzey yaygın alanlar:

- `node_id`: küme içinde benzersiz node tanımlayıcısı; `anydbd` negatif olmayan bir tamsayır, `anydb-compactd` da boş olmayan metni destekler.
- `worker_core_cnt`: işçi çekirdek sayısı.
- `pin_cpu_li`: isteğe bağlı, virgülle ayrılmış CPU çekirdeği bağlama listesi (örn. `"1,2,3,4"`).
- `data_dir`: yerel veri ve meta verilerin diske yazılacağı dizin.
- `keyspace_prefix`: tüm motorların paylaştığı mantıksal anahtar alanı yalıtım öneki.
- `admin_listen`: HTTP yönetim ve prob dinleme adresi; `/livez`, `/healthz`, `/metrics` ve yönetim arayüzlerini sunar; üretim ortamında dahili ağa veya yerel adrese bağlanması önerilir.
- `admin_uds`: yerel yönetim Unix soketi yolu (başlatma ve kurtarma komutları için).
- `node_key`: node HMAC imza anahtar dosyası yolu.
- `uds_dir`: yerel protokol Unix soketleri dizini.
- `peer_listen`: node'lar arası QUIC ana dinleme adresi.
- `peer_listen_li`: isteğe bağlı, ek node'lar arası dinleme adresi listesi (boş veya tekrarlı olamaz).
- `advertise_endpoint_li`: Bu düğümün dışa ilan edilen çok katmanlı uç nokta listesi (her öğe `addr`, isteğe bağlı `net_class` (`private` veya `public`), isteğe bağlı `planes` (`control` / `data` / `bulk` / `all`), isteğe bağlı `nic_group`, isteğe bağlı `weight` (varsayılan `100`) destekler); `endpoint_li` eski sürüm takma adıdır, ikisi çakışamaz.
- `peer_endpoint_li`: Virgülle ayrılmış küme karşı taraf adres dizesi.
- `shutdown_grace_ms`: Zarif kapatmada tahliye bekleme penceresi (ms).
- `kv_enabled`: `--roles` verilmediğinde KV rolünün etkinleştirilip etkinleştirilmeyeceğini açıkça belirler.
- `consensus_enabled`: `--roles` verilmediğinde konsensüs rolünün etkinleştirilip etkinleştirilmeyeceğini açıkça belirler.
- `kv_peer_li`: Düğümler arası yönlendirmede kullanılan KV karşıt uç adres listesi.
- `obj_peer_li`: Düğümler arası yönlendirmede kullanılan nesne depolama karşıt uç adres listesi.

Aktarım güvenliği alanı `tls` (her protokol modülü tarafından devralınabilir ve gerektiğinde geçersiz kılınabilir):

- `tls.mode`: TLS seviyesi; `disabled`, `allow` veya `require` değerlerinden biri. Üst düzey `tls_mode` bir takma adıdır ve ikisi çelişkili olamaz.
- `tls.cert`: PEM sertifika zinciri dosya yolu; üst düzey `tls_cert` bir takma adıdır.
- `tls.key`: PEM özel anahtar dosya yolu; üst düzey `tls_key` bir takma adıdır.
- `tls.peer_ca_cert`: Sertfika zincirini doğrulayan CA dosya yolu; düğümler arası QUIC çift yönlü TLS için kullanılır.
- `tls.peer_cert`: Bu düğüm arasındaki iletişimde kullanılan sertifika zinciri dosya yolu.
- `tls.peer_key`: Bu düğüm arasındaki iletişimde kullanılan özel anahtar dosya yolu.
- Yukarıdaki üç `peer_*` alanı ya birlikte yapılandırılmalı ya da birlikte atlanmalıdır; yalnızca kısmi alan doldurma veya boş bırakma yasaktır. Halka açık erişilebilir bir duyuru ucu mevcut ve doğrulama etkinleştirilmişse üç alan da zorunludur.

Konsensüs ve parçacık alt alanı `consensus`:

- `cluster_id`: Küresel olarak benzersiz, sıfırdan farklı küme kimliği.
- `seed_li`: Kümenin başlatılması veya bir kümeye katılımında kullanılan tohum düğüm adres listesi.
- `witness_li`: Tanık düğüm adres listesi (`node_id@ip:port` veya `ip:port`).
- `consensus_peer_li`: Konsensüs üye listesi (`node_id@ip:port`).
- `learner`: Oy vermeyen öğrenici kimliğiyle başlatılacak mı.
- `lease_ttl_ms`: Birincil düğüm lease geçerlilik süresi (ms).
- `heartbeat_ms`: Konsensüs kalp atışı aralığı (ms).
- `election_timeout_ms`: Seçim zaman aşımı (ms).
- `shard_count`: Yönlendirme başlangıcındaki parçacık sayısı.
- `init_shard_li`: Başlatma sırasında açıkça üstlenilen parçacık kimlik listesi.

Diğer isteğe bağlı çalışma zamanı alt bölümleri:

- `storage`: `data_dir` ve virgülle ayrılmış `peer_endpoint_li` içerir.
- `autoid`: Artan kimlik önbellek ayarları; `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms` içerir.
- `usage`: Ölçüm yazma ve saklama politikası; `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month` içerir.

## Nesne depolama: obj.nt

Yerel fiziksel NVMe yollarını, başlangıç hata düzeltme kodu depolama havuzunu ve uzak nesne düğümü adreslerini tanımlar.

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
    weight: 100
    tier: standard
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

Alan açıklamaları:

- `enabled`: Nesne depolama rolünün etkinleştirilip etkinleştirilmeyeceğini belirtir; dosya mevcut olduğunda varsayılan olarak `true` değerini alır.
- `nvme_li`: Yerel fiziksel NVMe dizinleri veya ham blok cihazları listesidir; her öğe zorunlu `path` ile isteğe bağlı `io_budget_cost`, `ec_k`, `ec_m` içerir (`ec_k` ile `ec_m` birlikte doldurulmalı veya birlikte atlanmalıdır; atlandığında ilk depolama havuzunun geometri parametreleri devralınır).
- `pool_li`: Başlangıç depolama havuzu listesidir; havuz adı boş veya mükerrer olamaz, her öğe şunları içerir:
  - `name`: Depolama havuzu adı.
  - `ec`: Hata düzeltme kodu oranı `K+M` (`K >= 1`, tek düğüm doğrudan yazma için `1+0`); varsayılan olarak `K + M <= 32` gereklidir.
  - `allow_wide_ec`: 32 parçayı aşan geniş oranlı hata düzeltme kodunun (maksimum `K + M <= 255`) etkinleştirilmesine izin verilip verilmediğini belirtir.
  - `stripe_byte`: Şerit birimi bayt sayısı, `0`'
  - `weight`: Yazma planlama ağırlığı, `0`'dan büyük olmalıdır, varsayılan `100`.
  - `tier`: Depolama katman etiketi, boş olamaz, varsayılan `standard`.
- `obj_peer_li`: Ek uzak nesne depolama düğüm adresi listesi.

## PostgreSQL protokolü: pg.nt

PostgreSQL çizgi protokolü dinlemesini etkinleştirir.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Alan açıklamaları:

- `enabled`: PostgreSQL ağ geçidinin etkinleştirilip etkinleştirilmeyeceğini belirtir; dosya mevcutsa varsayılan olarak `true` olur.
- `plain_listen`: Düz metin TCP dinleme adresi.
- `tls_listen`: Bağımsız TLS dinleme adresi; yapılandırıldıktan sonra geçerli TLS modunun `allow` veya `require` olması ve `cert` ile `key` mevcut olması gerekir.
- `uds_dir`: `node.nt`'deki Unix soket dizinini geçersiz kılar.
- `tls`: Bağımsız TLS geçersiz kılma bölümü; `node.nt`'daki `tls` varsayılan yapılandırmasını devralır.
- `default_org_timeout`: Varsayılan ifade zaman aşımı sınırı (milisaniye).

## S3 nesne depolama geçidi: s3.nt

S3 uyumlu nesne depolama HTTP geçidini etkinleştirir.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Alan açıklaması:

- `enabled`: S3 geçidi etkin olacak mı; dosya mevcutken varsayılan `true`'dur.
- `listen`: S3 HTTP dinleme adresi (`plain_listen` ile karşılıklı takma ad; her ikisi birden yapılandırıldığında çakışmamalıdır).
- `plain_listen`: Açıkça belirtilen düz metin dinleme adresi.
- `virtual_host_domain_li`: Sanal barındırma modu için alan adları listesi; mevcut yerleşik geçit en fazla 1 boş olmayan alan adını destekler.

Aşağıdaki alanlar yapılandırma şeması tanımına yazılmıştır, ancak mevcut yerleşik S3 geçidi henüz bunları desteklememektedir; başlatma sırasında boş olmayan bir değer girilirse reddedilir: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (alt öğeler: `name`, `pool`, `ec`, `allow_wide_ec`).

## Arka plan sıkıştırma: compact.nt

Durumsuz arka plan LSM birleştirme ve yetim dosya geri kazanım rolünü etkinleştirir.

```nt
enabled: true
work_dir: /var/lib/anydb/compact
poll_ms: 1000
heartbeat_ms: 2000
lease_timeout_ms: 10000
gc_grace_ms: 60000
max_job_cnt: 4
bottommost_level: 6
```

Alan açıklaması:

- `enabled`: Sıkıştırma rolü etkin olacak mı; dosya mevcutken varsayılan `true`'dur.
- `work_dir`: İsteğe bağlı, yerel alt-sıkıştırma sıralama geçici dizini (doldurulduğunda boş bırakılamaz).
- `poll_ms`: Görev anlama aralığı (milisaniye), `0`'dan büyük olmalıdır, varsayılan `1000`.
- `heartbeat_ms`: Kiralama kalp atış aralığı (milisaniye), `0`'dan büyük olmalıdır, varsayılan `2000`.
- `lease_timeout_ms`: Kiralama son kullanma süresi (milisaniye), `heartbeat_ms`'ten kesinlikle büyük olmalıdır, varsayılan `10000`.
- `gc_grace_ms`: Süresi dolmuş SST güvenli geri kazanım bekleme süresi (milisaniye), `0`'dan büyük olmalıdır, varsayılan `60000`.
- `max_job_cnt`: Tek turda en fazla eşzamanlı sıkıştırma görevi sayısı, `0`'dan büyük olmalıdır, varsayılan `4`.
- `bottommost_level`: Sıkıştırma hedefi en alt LSM katmanı, `0`'dan büyük olmalıdır, varsayılan `6`.

## Sunucusuz işlev çalışma zamanı: worker.nt

Sunucusuz işlev yalıtılmış örneklerinin kaynak sınırlarını yapılandırır.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Alan açıklaması:

- `enabled`: İşlev çalışma zamanı etkin olacak mı; dosya mevcutken varsayılan `true`'dur.
- `max_workers`: Çekirdek başına en fazla eşzamanlı örnek sayısı, `0`'dan büyük olmalıdır, varsayılan `8`.
- `mem_limit_mb`: Tek örnek bellek sınırı (MiB), `0`'dan büyük olmalıdır, varsayılan `64`.
- `timeout_ms`: Tek yürütme zaman aşımı sınırı (milisaniye), `0`'dan büyük olmalıdır, varsayılan `30000`.

## Zamanlanmış görevler: cron.nt

Dağıtık zamanlanmış görev zamanlama döngüsü parametrelerini yapılandırır.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Alan açıklaması:

- `enabled`: Zamanlanmış zamanlayıcı etkin olacak mı; dosya mevcutken varsayılan `true`'dur.
- `tick_ms`: Zamanlama döngüsü kontrol adımları (milisaniye), `0`'dan büyük olmalıdır, varsayılan `1000`.
- `max_concurrent`: Tek örnekte en fazla eşzamanlı tetiklenen görev sayısı, `0`'dan büyük olmalıdır, varsayılan `16`.

## Yetkili alan adı çözümleme: dns.nt

Yerleşik UDP/TCP yetkili alan adı çözümleme hizmetini etkinleştirir.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Alan açıklaması:

- `enabled`: Alan adı çözümleme hizmeti etkin olacak mı; dosya mevcutken varsayılan `true`'dur.
- `listen_addr`: Dinleme IP adresi.
- `listen_port`: Dinleme portu.
- `max_udp_payload`: En büyük UDP yanıt yükü bayt sayısı.
- `rrl_per_sec`: Yanıt hız sınırı (saniye başına).
- `cache_max_byte`: Önbellek bellek sınırı (bayt).
- `soa_mname`: SOA birincil alan adı sunucusu adı.
- `soa_rname`: SOA yönetici e-posta alan adı.
- `soa_serial`: SOA sıralı numarası.
- `soa_refresh`: SOA yenileme aralığı (saniye).
- `soa_retry`: SOA yeniden deneme aralığı (saniye).
- `soa_expire`: SOA son kullanma süresi (saniye).
- `soa_minimum`: SOA olumsuz önbellek en az yaşam süresi (saniye).
- `root_base`: Kök alan referans öneki.

## E-posta hizmeti: mail.nt

Gelen alımını, giden gönderimini ve iletim HTTP arayüzünü etkinleştirir.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Alan açıklaması:

- `enabled`: E-posta hizmeti etkin olacak mı; dosya mevcutken varsayılan `true`'dur.
- `hostname`: Dışa ilan edilen e-posta ana makine adı.
- `port_li`: Dinleme portları; tek dize veya dize listesi desteklenir (takma adı `ports`), her öğe geçerli bir port numarası olmalıdır.
- `max_msg_byte`: Tek e-posta başına en büyük bayt sayısı.
- `auth_cache_ttl_ms`: Kimlik doğrulama önbellek geçerlilik süresi (milisaniye).
- `auth_cache_max_byte`: Kimlik doğrulama önbellek sınırı (bayt).
- `outbound_concurrency`: Giden teslimat en büyük eşzamanlılık sayısı.
- `tls_cert_path`: E-posta hizmeti TLS sertifika yolu.
- `tls_key_path`: E-posta hizmeti TLS özel anahtar yolu.
- `tls_enabled`: TLS etkin olacak mı (boole dizesi).
- `mem_budget_byte`: Bellek bütçe sınırı (bayt).
- `max_received_hops`: En büyük `Received` zıplama sayısı sınırı.
- `strict_dmarc_temp_err`: DMARC geçici hatalarının katı modda işlenip işlenmediğini belirtir (Boolean dize).
- `fbl_local_parts`: Geri bildirim döngüsü yerel adres listesi (tek dize veya dize listesi desteklenir).
- `trusted_fbl_domains`: Güvenilen geri bildirim döngüsü alan adları listesi (tek dize veya dize listesi desteklenir).
- `bucket_resource_id`: İlişkili depolama kovası kaynak kimliği.
- `forward_http_listen`: HTTP yönlendirme hizmeti dinleme adresi (geçerli bir soket adresi olmalıdır).
- `forward_http_trust_proxy`: HTTP yönlendirmede ters proxy başlıklarına güvenilip güvenilmeyeceğini belirtir (Boolean dize).
- `public_base_url`: Dış erişim kök URL'si (`http://` veya `https://` ile başlamalıdır).

## Sık kullanılan ortam değişkenleri

- `ANYDB_CONF_DIR`: Yapılandırma dizin yolunu belirtir; komut satırında `--conf-dir` verilmemişse etkilidir, ayarlanmamışsa varsayılan olarak `/etc/anydb` okunur.
- `ANYDB_POSTGRESQL_PASSWORD`: Varsayılan PostgreSQL süper kullanıcı şifresini ayarlar.
- Yönetim HTTP arayüzü artık statik belirteç ortam değişkenini okumaz; `anydb init` veya `anydb recover-root` tarafından imzalanan `adb1` belirtecini kullanın ve `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>` biçiminde iletin.

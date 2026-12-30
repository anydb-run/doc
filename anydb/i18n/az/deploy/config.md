# Konfiqurasiya faylı arayışı

AnyDB [NestedText](https://nestedtext.org/) (`.nt`) kataloq üslubunda konfiqurasiyadan istifadə edir; bütün sahələr başlatma zamanı sərt rejimdə yoxlanılır, yazı səhvləri və ya naməlum sahələr başlatmanı birbaşa rədd edir.

Konfiqurasiya kataloqunun həll prioriteti: əmr sətri `--conf-dir` > mühit dəyişəni `ANYDB_CONF_DIR` > standart yol `/etc/anydb`.

Kataloqda `node.nt` məcburi fayldır; qalan `.nt` faylları ehtiyaca görə yerləşdirilərək müvafiq rolu aktivləşdirir, həmçinin faylda açıq şəkildə `enabled: false` yazılaraq söndürülə bilər.

## Məcburi: node.nt

`node.nt` node kimliyini, dinləmə ünvanını, nüvə sayını, nəqliyyat təhlükəsizliyini, konsensus topologiyasını və paylaşılan icra parametrlərini təyin edir.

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

Yuxarı səviyyəli ümumi sahələr:

- `node_id`: klasterdə unikal node identifikatoru; `anydbd` mənfi olmayan tam ədəd tələb edir, `anydb-compactd` isə boş olmayan mətni də dəstəkləyir.
- `worker_core_cnt`: işçi nüvələrin sayı.
- `pin_cpu_li`: istəyə bağlı, vergüllə ayrılmış CPU nüvə bağlama siyahısı (məsələn, `"1,2,3,4"`).
- `data_dir`: lokal məlumat və metadata disk kataloqu.
- `keyspace_prefix`: mühərriklərin paylaşdığı məntiqi açar məkanı izolyasiya prefiksi.
- `admin_listen`: HTTP idarəetmə və prob dinləmə ünvanı; `/livez`, `/healthz`, `/metrics` və idarəetmə interfeyslərini təqdim edir; istehsal mühitində daxili şəbəkə və ya yerli ünvana bağlamaq tövsiyə olunur.
- `admin_uds`: lokal idarəetmə Unix soket yolu (initsializasiya və bərpa əmrləri üçün).
- `node_key`: node HMAC imzalama açarı faylının yolu.
- `uds_dir`: lokal protokol Unix soket kataloqu.
- `peer_listen`: nodelar arası QUIC əsas dinləmə ünvanı.
- `peer_listen_li`: istəyə bağlı, əlavə nodelar arası dinləmə ünvanları siyahısı (boş və ya təkrar ola bilməz).
- `advertise_endpoint_li`: bu nodun xaricə elan etdiyi çoxplanlı endpoint siyahısı (hər biri `addr`, istəyə bağlı `net_class` üçün `private` və ya `public`, istəyə bağlı `planes` üçün `control` / `data` / `bulk` / `all`, istəyə bağlı `nic_group`, istəyə bağlı `weight` və standart `100` dəstəkləyir); `endpoint_li` köhnə ad alternatividir, ikisi ziddiyyət təşkil edə bilməz.
- `peer_endpoint_li`: vergüllə ayrılmış klaster peer ünvanı sətri.
- `shutdown_grace_ms`: hamar dayandırmada boşaltma üçün gözləmə pəncərəsi (millisaniyə).
- `kv_enabled`: `--roles` ötürülmədikdə KV rolunun aktivləşdirilib-aktivləşdirilmədiyini açıq şəkildə idarə edir.
- `consensus_enabled`: `--roles` ötürülmədikdə konsensus rolunun aktivləşdirilib-aktivləşdirilmədiyini açıq şəkildə idarə edir.
- `kv_peer_li`: nodelar arası marşrutlaşdırma üçün istifadə olunan KV peer ünvanları siyahısı.
- `obj_peer_li`: nodelar arası marşrutlaşdırma üçün istifadə olunan obyekt anbarı peer ünvanları siyahısı.

`tls` nəqliyyat təhlükəsizliyi sahəsi (protokol modulları tərəfindən miras alına və ehtiyaca uyğun olaraq üzərinə yazıla bilər):

- `tls.mode`: TLS səviyyəsi, dəyərlər `disabled`, `allow` və ya `require`; yuxarı səviyyəli `tls_mode` ad alternatividir, ikisi ziddiyyət təşkil edə bilməz.
- `tls.cert`: PEM sertifikat zənciri faylının yolu; yuxarı səviyyəli `tls_cert` ad alternatividir.
- `tls.key`: PEM şəxsi açar faylının yolu; yuxarı səviyyədə `tls_key` bu sahənin alternativ adıdır.
- `tls.peer_ca_cert`: sertifikat zəncirini yoxlamaq üçün CA faylının yolu, düyünlərarası QUIC ikili TLS üçün nəzərdə tutulub.
- `tls.peer_cert`: bu düyünün düyünlərarası əlaqəsində istifadə olunan sertifikat zənciri faylının yolu.
- `tls.peer_key`: bu düyünün düyünlərarası əlaqəsində istifadə olunan şəxsi açar faylının yolu.
- Yuxarıdakı üç `peer_*` sahəsi eyni vaxtda təyin edilməli və ya hamısı birdə buraxılmalıdır; yalnız bəzi sahələri doldurmaq və ya boş qoymaq qadağandır; ictimai şəbəkədən çatıla bilən elan nöqtəsi mövcud olduqda və yoxlama aktiv olduqda, üçü də mütləq doldurulmalıdır.

Konsensus və şard alt bölməsi `consensus`:

- `cluster_id`: qlobal səviyyədə unikal, sıfırdan fərqli kümlə kimliyi.
- `seed_li`: kümlənin başladığı və ya ona qoşulduğu zaman istifadə olunan toxum düyün ünvanları siyahısı.
- `witness_li`: şahid düyün ünvanları siyahısı (`node_id@ip:port` və ya `ip:port`).
- `consensus_peer_li`: konsensus üzvləri siyahısı (`node_id@ip:port`).
- `learner`: səs vermə hüququ olmayan tələbə statusu ilə başladılıb-başlanmadığını göstərir.
- `lease_ttl_ms`: baş düyün icarə müddəti (millisekund).
- `heartbeat_ms`: konsensus ürək döyüntüsü intervalı (millisekund).
- `election_timeout_ms`: seçki zamanlama müddəti (millisekund).
- `shard_count`: başlanğıc təşkilatlaşdırma zamanı şard sayı.
- `init_shard_li`: başlanğıcda aydın surət saxlanılan şard nömrələri siyahısı.

Digər seçili iş zamanı alt bölmələr:

- `storage`: `data_dir` və vergüllə ayrılmış `peer_endpoint_li` sahələrini əhatə edir.
- `autoid`: avtomatik artırma nömrələri keşinin tənzimlənməsi, daxili `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage`: ölçü-miqyasın diska yazılması və saxlama siyasəti, daxili `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Obekt saxlama: obj.nt

Lokal fiziki NVMe yollarını, başlanğıc silmə kodlaşdırma saxlama hovuzlarını və uzaq obekt düyün ünvanlarını təyin edir.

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

Sahə təsvirləri:

- `enabled`: obekt saxlama rolunun aktiv edilib-edilməməsini göstərir, fayl mövcud olduqda defolt `true` qəbul edilir.
- `nvme_li`: lokal fiziki NVMe qovuzları və ya çıplaq blok cihazları siyahısı, hər element mütləq `path` və seçili `io_budget_cost`, `ec_k`, `ec_m` daxildir (`ec_k` və `ec_m` cüt halında doldurmalı və ya ikisi birdə buraxılmalı; buraxıldıqda ilk saxlama hovuzunun həndəsi parametrləri irsi qəbul edilir).
- `pool_li`: başlanğıc saxlama hovuzları siyahısı, hovuz adı boş və ya təkrar ola bilməz, hər element daxildir:
  - `name`: saxlama hovuzunun adı.
  - `ec`: silmə kodlaşdırma nisbəti `K+M` (`K >= 1`, tək düyün birbaşa yazma `1+0`); defolt tələb `K + M <= 32`.
  - `allow_wide_ec`: 32 şarddan üstə nisbəti olan geniş miqyaslı silmə kodlaşdırmasına icazə verilib-verilməyəcəyini təyin edir (maksimum `K + M <= 255`).
  - `stripe_byte`: Şerit vahidi bayt sayı, `0`-dan böyük olmalıdır, defolt `65536`.
  - `weight`: Yazma təxsisat çəkisi, `0`-dan böyük olmalıdır, defolt `100`.
  - `tier`: Saxlama qatı etiketi, boş ola bilməz, defolt `standard`.
- `obj_peer_li`: Əlavə uzaq obyektlə saxlama düyün ünvanı siyahısı.

## PostgreSQL protokolü: pg.nt

PostgreSQL xətt protokolunu dinləməni fəallaşdırır.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Sahə izahatı:

- `enabled`: PostgreSQL qapısının fəallaşdırılıb-fəallaşdırılmadığı, fayl mövcuddursa defolt `true`.
- `plain_listen`: Açıq mətn TCP dinləmə ünvanı.
- `tls_listen`: Müstəqil TLS dinləmə ünvanı; konfiqurasiya edildikdə etibarlı TLS rejiminin `allow` və ya `require` olması və `cert` ilə `key`-in mövcud olması tələb olunur.
- `uds_dir`: `node.nt`-dəki Unix soket qovuğunu əvəz edir.
- `tls`: Müstəqil TLS əvəz edən bölmə, `node.nt`-dəki `tls` defolt konfiqurasiyasından irsiyyət alır.
- `default_org_timeout`: Defolt ifadə zaman aşırması limiti (milisaniyə).

## S3 obyektlə saxlama qapısı: s3.nt

S3 ilə uyğun obyektlə saxlama HTTP qapısını fəallaşdırır.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Sahə izahatı:

- `enabled`: S3 qapısının fəallaşdırılıb-fəallaşdırılmadığı, fayl mövcuddursa defolt `true`.
- `listen`: S3 HTTP dinləmə ünvanı (`plain_listen` ilə bir-birinə aliasdır, eyni vaxtda konfiqurasiya edildikdə ziddiyyətli olmamalıdır).
- `plain_listen`: Açıq mətn dinləmə ünvanı (açıq şəkildə).
- `virtual_host_domain_li`: Virtual host rejimində domen siyahısı, cari daxili qapı maksimum 1 qeyri-boş domeni dəstəkləyir.

Aşağıdakı sahələr konfiqurasiya şablon tərifinə yazılıb, lakin cari daxili S3 qapısı hələ dəstəkləmir; işlənərkən qeyri-boş dəyər daxil edildikdə rədd olunur: `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (alt sahələr: `name`, `pool`, `ec`, `allow_wide_ec`).

## Fon kompaiksiyası: compact.nt

Hal-əhəmsiz fon LSM birləşdirmə və tənha fayl bərpa rolunu fəallaşdırır.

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

Sahə izahatı:

- `enabled`: Kompaiksiya rolunun fəallaşdırılıb-fəallaşdırılmadığı, fayl mövcuddursa defolt `true`.
- `work_dir`: İxtiyari, yerli alt kompaiksiya sıralandırma keçici qovluğu (doldurularkən boş ola bilməz).
- `poll_ms`: Tapşırıq sorğu aralığı (milisaniyə), `0`-dan böyük olmalıdır, defolt `1000`.
- `heartbeat_ms`: İcarə ürək döyüntüsü aralığı (milisaniyə), `0`-dan böyük olmalıdır, defolt `2000`.
- `lease_timeout_ms`: İcarə sona çatma müddəti (milisaniyə), `heartbeat_ms`-dən qatı böyük olmalıdır, defolt `10000`.
- `gc_grace_ms`: Keçib qalan SST üçün təhlükəsiz geri qaytarma genişləndirmə müddəti (milisaniyə), `0`-dan böyük olmalıdır, defolt `60000`.
- `max_job_cnt`: Tək dövrə üçün maksimum paralel kompaiksiya tapşırığı sayı, `0`-dan böyük olmalıdır, defolt `4`.
- `bottommost_level`: Kompaiksiya məqsədində ən aşağı LSM səviyyəsi, `0`-dan böyük olmalıdır, defolt `6`.

## Sunarsız funksion işləmə mühiti: worker.nt

Sunarsız funksion izolyasiya olunmuş instansın resurs qoruyucu parametrlərini konfiqurasiya edir.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Sahə izahatı:

- `enabled`: Funksion işləmə mühitinin fəallaşdırılıb-fəallaşdırılmadığı, fayl mövcuddursa defolt `true`.
- `max_workers`: Hər nüvə üçün maksimum paralel instans sayı, `0`-dan böyük olmalıdır, defolt `8`.
- `mem_limit_mb`: Tək instans üçün yaddaş limiti (MiB), `0`-dan böyük olmalıdır, defolt `64`.
- `timeout_ms`: Tək icra zaman aşırması limiti (milisaniyə), `0`-dan böyük olmalıdır, defolt `30000`.

## Dövri tapşırıqlar: cron.nt

Paylaşımlı dövri tapşırıq proqramlandırma dövrü parametrlərini konfiqurasiya edir.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Sahə izahatı:

- `enabled`: Dövri proqramlandırıcının fəallaşdırılıb-fəallaşdırılmadığı, fayl mövcuddursa defolt `true`.
- `tick_ms`: Proqram dövrü yoxlama addımı (milisaniyə), `0`-dan böyük olmalıdır, defolt `1000`.
- `max_concurrent`: Tək instans üçün maksimum paralel başqa tapşırıq sayı, `0`-dan böyük olmalıdır, defolt `16`.

## Əsas domen ad həlli: dns.nt

Daxili UDP/TCP əsas domen ad həlli xidmətini fəallaşdırır.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Sahə izahatı:

- `enabled`: Domen ad həlli xidmətinin fəallaşdırılıb-fəallaşdırılmadığı, fayl mövcuddursa defolt `true`.
- `listen_addr`: Dinləmə IP ünvanı.
- `listen_port`: Dinləmə portu.
- `max_udp_payload`: Maksimum UDP cavab yükü bayt sayı.
- `rrl_per_sec`: Cavab sürət limiti (saniyədə).
- `cache_max_byte`: Keş yaddaş limiti (bayt).
- `soa_mname`: SOA əsas domen serverinin adı.
- `soa_rname`: SOA administrator e-poçt domeni.
- `soa_serial`: SOA serial nömrəsi.
- `soa_refresh`: SOA yeniləmə aralığı (saniyə).
- `soa_retry`: SOA təkrar aralığı (saniyə).
- `soa_expire`: SOA sona çatma müddəti (saniyə).
- `soa_minimum`: SOA mənfi keş minimum yaşam müddəti (saniyə).
- `root_base`: Kök domen əsas prefiksi.

## Poçt xidməti: mail.nt

Gələn məktub qəbulu, gedən məktub göndərişi və yönləndirmə HTTP interfeysini fəallaşdırır.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Sahə izahatı:

- `enabled`: Poçt xidmətinin fəallaşdırılıb-fəallaşdırılmadığı, fayl mövcuddursa defolt `true`.
- `hostname`: Xaricə elan olunan poçt ev adı.
- `port_li`: Dinləmə portu; tək simvol sətiri və ya simvol sətiri siyahısını dəstəkləyir (alias: `ports`), hər element qanuni port nömrəsi olmalıdır.
- `max_msg_byte`: Tək məktub üçün maksimum bayt sayı.
- `auth_cache_ttl_ms`: Təsdiqləmə keşi etibarlılıq müddəti (milisaniyə).
- `auth_cache_max_byte`: Təsdiqləmə keş limiti (bayt).
- `outbound_concurrency`: Gedən çatdırılma maksimum paralellik sayı.
- `tls_cert_path`: Poçt xidməti TLS sertifikatı yolu.
- `tls_key_path`: Poçt xidməti TLS gizli açar yolu.
- `tls_enabled`: TLS-ə fəallaşdırılıb-fəallaşdırılmadığı (bool simvol sətiri).
- `mem_budget_byte`: Yaddaş büdcə limiti (bayt).
- `max_received_hops`: Maksimum `Received` sıçrayış limiti.
- `strict_dmarc_temp_err`: DMARC müvəqqəti xəta sərt rejimdə işlənməsi (boolean qəlpə).
- `fbl_local_parts`: Geri əlaqə halqası lokal ünvan siyahısı (tək qəlpə və ya qəlpə siyahısını dəstəkləyir).
- `trusted_fbl_domains`: Etibarlı geri əlaqə halqası domen siyahısı (tək qəlpə və ya qəlpə siyahısını dəstəkləyir).
- `bucket_resource_id`: Bağlı saxlama qabının resurs nömrəsi.
- `forward_http_listen`: HTTP yönləndirmə xidmətinin dinləmə ünvanı (qanuni soket ünvanı olmalıdır).
- `forward_http_trust_proxy`: HTTP yönləndirmə tərs proxy başlıqlarına etibar edirmi (boolean qəlpə).
- `public_base_url`: Xaricə açıq kök URL (`http://` və ya `https://` ilə başlamalıdır).

## Ümumi mühit dəyişənləri

- `ANYDB_CONF_DIR`: Konfiqurasiya qovsağı yolunu göstərir; əmrlər sətirində `--conf-dir` verilmədikdə tətbiq olunur, təyin edilmədikdə açıq növbədə `/etc/anydb` oxunur.
- `ANYDB_POSTGRESQL_PASSWORD`: Açıq növbə PostgreSQL süperistifadəçi şifrəsini təyin edir.
- İdarəetmə HTTP interfeysi statik token mühit dəyişənini daha çox oxumir; `anydb init` və ya `anydb recover-root` tərəfindən imzalanmış `adb1` tokenini `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>` vasitəsilə ötürün.

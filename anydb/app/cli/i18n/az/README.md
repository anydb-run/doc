# anydb_cli

`anydb` anydb üçün vahid komanda sətiri girişidir: həm sırf Rust-da həyata keçirilmiş PostgreSQL v3 interaktiv müştərisi, həm də tenant, verilənlər bazası, rol, replikasiya və ödəniş üçün bütöv əməliyyat alətidir. İcra oluna bilən faylın adı `anydb`, crate ad isə `anydb_cli`-dir. Qəsdən `app/embed`-dən asılı saxlanmadığından inteqrasiya olunmuş mühərriklə paralel qurula bilər.

Protokol qatı birbaşa [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) modulunun çərçivələmə və TLS ötürülməsini, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) modulunun başlanğıc paketlərini, SCRAM-SHA-256, `RowDescription` və `DataRow` kodlaşdırma/çözülməsini təkrar istifadə edir. keyspace və yoxlama əmrləri PD HTTP API v2 vasitəsilə əldə edilir; TiKV müştərisi çalışma zamanının işə salınması tələb olunmur.

## Xüsusiyyətlər

- Bir nüvəli `hio` çalışma zamanında bağlantılar, TLS və PD HTTP sorğularının hamısı cari nüvədə yerinə yetirilir; nüvələr arası ortaq vəziyyət paylaşımı yoxdur.
- `clap_args` komanda sətiri analizini həyata keçirir və avtomatik `--version` / `--help` dəstəyini təmin edir; hər bir alt əmrin ayrıca kömək səhifəsi var.
- `serde_nt` NestedText konfiqurasiyasını oxuyur; prioritet ardıcıllığı sabitdir: komanda sətiri > mühit dəyişənləri > `.nt` > standart dəyərlər.
- İdentifikasiya cleartext, MD5 və SCRAM-SHA-256-ni (RFC 5802 / 7677) dəstəkləyir.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` və `--no-tls` ötürülmə təhlükəsizliyini idarə edir; `--no-tls` ən yüksək prioritetə malikdir.
- Nəticələr vahid şəkildə uyğunlaşdırılmış cədvəl, CSV və ya JSON formatında çıxarılır; JSON-da tam ədədlər, onluq kəndlər və boolean dəyərlər ilkin tiplərini qoruyur, qalanı isə sətir kimi çıxarılır.
- `42501` server tərəfindən qaytarıldıqda proses sıfırdan fərqli çıxış kodu ilə başa çatır və icra oluna bilən HINT mesajını çap edir.

## Qurulma və işə salma

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Həmçinin birbaşa belə işlədə bilərsiniz:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Ümumi seçimlər

| Seçim | Açıklama |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ünvanı, standart `127.0.0.1` |
| `--port <PORT>` | Port, standart `5432` |
| `--user <USER>` | Giriş rolu; `role@tenant` şəklində yazıla bilər |
| `--password <PASSWORD>` | Şifrə; göstərilmədikdə `PGPASSWORD` dəyişənindən oxunur |
| `--database <DATABASE>` | Hədəf verilənlər bazası |
| `--tenant <TENANT>` | Sessiya tenantı; `role@tenant` daxilindəki tenantdan üstündür |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace prefiksi, standart `anydb` |
| `--pd <PD>` | PD HTTP ünvanı, standart `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Məcburi açıq mətn; `sslmode` gözardı edilir |
| `--format <FORMAT>` | `table`, `json`, `csv`; standart `table` |
| `--config <PATH>` | `.nt` konfiqurasiya faylını oxuyur |

Açıq şəkildə verilən `--keyspace-prefix` başlanğıc parametri kimi `keyspace` adı ilə anydbd-yə göndərilir və eyni zamanda `keyspace` / `doctor` alt əmrlərinin PD API v2-yə çıxış etməsi üçün istifadə olunur.

Giriş yönləndirməsi `pg/server` ilə uyğunlaşdırılıb:

1. `--tenant` başlanğıc parametri `tenant` və `options=-c tenant=...` vasitəsilə ötürülür.
2. `--user role@tenant` birləşdirilmiş rol adını birbaşa serverə təhlil üçün təqdim edir.
3. TLS SNI üçün `--host` istifadə olunur; sertifikat `<tenant>.domain` qaydasına uyğun üst-üstə düşdükdə server tenantı ən soldakı etiketdən müəyyən edir.

## Konfiqurasiya faylları

NestedText konfiqurasiyası nümunəsi:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` yalnız `tenant create` / `tenant set-timeout` zamanı heç bir zaman aşımı parametri açıq şəkildə verilmədikdə `statement_timeout` üçün ehtiyat dəyər kimi işləyir. CLI heç bir ümumi sərt yuxarı hədd tətbiq etmir; yekun məhdudiyyət tenant, verilənlər bazası, rol və sessiya olmaqla dörd səviyyədən sıfırdan fərqli ən kiçik dəyər götürülərək müəyyən edilir.

## Alt əmrlər

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` təkrar istifadə oluna bilər. İnteraktiv rejimdə ifadələr `;` ilə başa çatır; `\q`, `quit`, `exit` ilə çıxış edilir. `RowDescription` və `DataRow` birbaşa protokol qatı tərəfindən təhlil olunur; cədvəl rejimi sütun enlərini hesablamaq üçün sətirləri toplayır, CSV / JSON da eyni şəkildə dəstəklənir.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` standart olaraq yalnız yükləyir; mövcud olmadıqda `--auto-create` əlavə edilərək `POST /pd/api/v2/keyspaces` sorğusu göndərilir. `state` vəziyyət `ENABLED` olmadıqda sıfırdan fərqli çıxış kodu qaytarır.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` cari sessiyada `SET anydb.tenant` əmrini icra edir; proses başa çatdıqdan sonra dəyişiklik qalmır; sonrakı əmrlər üçün `--tenant acme`-ni açıq şəkildə ötürməlisiniz.

Zaman aşımı parametrləri `ms`, `s`, `m`, `h`, `d` son şəkillərini dəstəkləyir və `CREATE TENANT ... WITH (...)` və ya `ALTER TENANT ... SET (...)` ifadələri yaradır.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` cari tenantın yuxarı həddini aşdıqda və ya tenant daxilindəki yuxarı həddi `0`-a qurduqda server `42501` qaytarır; CLI bunu olduğu kimi göstərir və qiyməti azaltmağı və ya `TenantAdmin` ilə əlaqə saxlamağı tövsiyə edir. `RESET` alt səviyyələrin tenant yuxarı həddini yenidən miras almasını təmin edir.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rollar `SYS_META_ROLE` fiziki cədvəlində (14-cü cədvəl) saxlanılır və tenant üzrə təcrid olunur; eyni adda olan rollar digər tenantlarda görünmür. `--conn-limit` və zaman aşımı yuxarı hədləri də tenant səviyyəsindəki tavan məhdudiyyətinə tabedir.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` əsasında keyset səhifələndirməsi həyata keçirir (`WHERE (pk...) > (last_pk...)`), hər sətir üzrə axın rejimində 256 bit deterministik XOF həşqi (`ihash`) hesablayır və O(1) yaddaş tutumundan istifadə edir. Hər blokda sətir sayı və həşqlər müqayisə olunur; ilk uyğunsuzluq zamanı yoxlanılmış sətirlərin sayı çıxarılır və sıfırdan fərqli çıxış kodu qaytarılır. `--sslmode` / `--no-tls` hər iki uca eyni vaxtda tətbiq olunur.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Yalnız oxu rejimində `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` və `pg_billing_usage_daily` sorğuları icra olunur. `export` ümumi format `table` olduqda avtomatik olaraq CSV-yə keçir; JSON ixracı üçün `--format json` istifadə edilə bilər.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Ardıcıl olaraq PD versiyası, API v2 keyspace vəziyyəti, Region sayı, Store siyahısı (PD təmin edirsə, `slow_score` daxil olmaqla), eləcə də PostgreSQL portunun açıq mətnli əlaqə qabiliyyəti və `SSLRequest` cavabı yoxlanılır. PD, TiKV (Region sayı və ya Store vəziyyəti) və ya PostgreSQL yoxlaması uğursuz olarsa, həmçinin keyspace mövcud deyilsə, aktivləşdirilməyibsə, Store oflayndırsa, tombstone vəziyyətindədirsə və ya `slow_score` 1-dən yüksəkdirsə, sıfırdan fərqli çıxış kodu qaytarılır; diaqnoz nəticələri yenə də tam şəkildə çıxarılır.

## TLS izahı

- `disable`: Yalnız açıq mətnli `StartupMessage` göndərilir.
- `allow`: Əvvəlcə açıq mətnli `StartupMessage` göndərilir; server tərəfindən rədd edildikdə (məsələn, `28000` ilə) yenidən qoşulur və `SSLRequest` vasitəsilə TLS-ə yüksəldilir. libpq ilə eynidir.
- `prefer`: Əvvəlcə `SSLRequest` göndərilir; server qəbul edərsə, TLS-ə yüksəldilir, rədd edərsə və ya əl sıxışma uğursuz olarsa, açıq mətnə qayıdılır.
- `require`: TLS-ə yüksəldilmə mütləqdir, lakin sertifikatlar yoxlanılmır (libpq semantikasına uyğundur).
- `verify-ca`: Sertifikat zənciri yoxlanılır, lakin host adı yoxlanılmır; `verify-full`: Həm sertifikat zənciri, həm də host adı yoxlanılır. Kök sertifikat üçün əvvəlcə `SSL_CERT_FILE` oxunur; əks halda ardıcıl olaraq yayğın sistem bundle-ları (Debian, RHEL, Alpine və s. yollar) yoxlanılır və son çarə olaraq `SSL_CERT_DIR` kataloqundan istifadə olunur.

## Məlum sərhədlər

- `repl slot-status` çıxışı `pg_replication_slots` üçün xam LSN-i göstərir; `pgoutput` üzrə ucdan uca gecikmə və TiKV `ResolvedTs` üçün TiKV/CDC işləmə mühitinə birbaşa qoşulma tələb olunur, bu CLI isə belə əlaqə qurmur.
- `doctor` PD, keyspace, Regionların ümumi sayı, Store sağlamlığı (PD tərəfindən təqdim olunan `slow_score` daxil olmaqla) və PG portunun əlçatanlığı barədə məlumat verir; cədvəl üzrə Region paylanması və hotspot-lar üçün əlavə PD statistik interfeysləri tələb olunur.

## Testlər

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Test əhatəsi:

- `clap_args` təhlili, `serde_nt` konfiqurasiya prioritetləri, `--sslmode` / `--no-tls` və `role@tenant` hədəf formatlaşdırılması.
- SQL generasiyası, müddət təhlili, JSON/CSV formatlaşdırılması və həşq bloklaşdırma məntiqi.
- `pg/net` dinləyicisi ilə qurulmuş yüngül mock PG Wire cavabvericisi: cleartext və SCRAM-SHA-256 autentifikasiyası, `shell -c`, `billing current`, `tenant create` DDL-in olduğu kimi yoxlanılması və `42501`-in ötürülməsi.
- `sslmode=allow` açıq mətn `28000` ilə rədd edildikdən sonra yenidən qoşulub TLS-ə yüksəldilir; `hash_page` xətasından sonra əlaqə yenə də təkrar istifadə oluna bilər.
- PD və PG ucları simulyasiya edilir; oflayn və ya yüksək yüklü Store, çatışmayan Region sayı və ya tələb olunan TLS-in rədd edilməsi zamanı `doctor`-un sıfırdan fərqli çıxış kodu qaytardığı yoxlanılır.

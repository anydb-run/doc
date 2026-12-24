# anydb_cli

`anydb` anydb üçün vahid komanda sətiri giriş nöqtəsidir: o, həm PostgreSQL v3 üçün xalis Rust interaktiv müştərisi, həm də təşkilatlar, verilənlər bazaları, rollar, replikasiya və ödənişlə bağlı hərtərəfli əməliyyat alətidir. Bu ikili fayl `anydb`, crate isə `anydb_cli` adlandırılıb və qəsdən `app/embed` asılılığından uzaq tutulub ki, gömülü mühərriklə paralel quraşdırma mümkün olsun.

Protokol qatı [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) paketindəki çərçivə formatından və TLS ötürülməsindən, eləcə də [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) paketindəki başlanğıc paketinin, SCRAM-SHA-256-nın, `RowDescription` və `DataRow` kodlaşdırma/şifrənin açılmasından birbaşa istifadə edir. Açar fəzası və sağlamlıq yoxlaması əmrləri TiKV müştəri zamanlama mühərriki işə salınmadan PD HTTP API v2 vasitəsilə əlçatan olur.

## Funksional xüsusiyyətlər

- Bir nüvəli `hio` zamanlama mühərriki altında bağlantılar, TLS və PD HTTP sorğularının hamısı cari nüvədə emal olunur; iplər arasında vəziyyət paylaşılmır.
- `clap_args` komanda sətrinin təhlilini həyata keçirir və `--version` / `--help` seçimlərinin avtomatik təmin edilməsini dəstəkləyir; hər bir alt əmrin ayrıca kömək səhifəsi var.
- `serde_nt` NestedText konfiqurasiyalarını oxumaq üçün istifadə olunur; prioritet ardıcıllığı sabitdir: komanda sətri > mühit dəyişənləri > `.nt` faylı > standart dəyərlər.
- İdentifikasiya açıq mətn, MD5 və SCRAM-SHA-256-nı (RFC 5802 / 7677) dəstəkləyir.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` və `--no-tls` ötürülmə təhlükəsizliyini idarə edir; bunlardan `--no-tls` ən yüksək prioritetə malikdir.
- Nəticələr vahid şəkildə cədvəl, CSV və ya JSON formatında çıxış edir; JSON-da tam saylar, onluq saylar və boolean dəyərlər ilkin tiplərini qoruyur, qalan bütün dəyərlər isə sətir formatında çıxış edir.
- Server `42501` qaytardıqda proses sıfırdan fərqli çıxış kodu ilə başa çatır və icra oluna bilən HINT göstərişi çap edir.

## Qurulma və işə salma

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Həmçinin birbaşa aşağıdakıları işlədə bilərsiniz:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Ümumi seçimlər

| Seçim | Açıqlama |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ünvanı, standart `127.0.0.1` |
| `--port <PORT>` | Port, standart `5432` |
| `--user <USER>` | Giriş roludur; `role@org` formatında yazıla bilər |
| `--password <PASSWORD>` | Şifrədir; təmin edilmədikdə `PGPASSWORD` oxunur |
| `--database <DATABASE>` | Hədəf verilənlər bazası |
| `--org <ORG>` | Sessiya təşkilatıdır; `role@org` daxilindəki təşkilatdan daha yüksək prioritetə malikdir |
| `--keyspace-prefix <PREFIX>` | API v2 üçün açar fəzası prefiksidir, standart `anydb`-dir |
| `--pd <PD>` | PD HTTP ünvanı, standart `127.0.0.1:2379` |
| `--sslmode <MODE>` | `dayandırmaq`, `icazə vermək`, `üstünlük vermək`, `tələb etmək`, `verify-ca`, `verify-full` |
| `--no-tls` | Açıq mətn ötürülməsini məcbur edir və `sslmode` seçimini nəzərə almır |
| `--format <FORMAT>` | `table`, `json` və ya `csv`; standart `table`-dir |
| `--config <PATH>` | `.nt` konfiqurasiya faylını oxuyur |

Açıq şəkildə təmin edilmiş `--keyspace-prefix` anydbd-yə `keyspace` başlanğıc parametri kimi ötürülür, həmçinin `keyspace` / `doctor` alt əmrləri tərəfindən PD API v2-yə daxilolma üçün istifadə olunur.

Daxilolma marşrutlaşdırması `pg/server` ilə eynidir:

1. `--org` `org` başlanğıc parametri və `options=-c org=...` vasitəsilə ötürülür.
2. `--user role@org` birləşdirilmiş rol adını birbaşa serverə təhlil üçün ötürür.
3. TLS SNI üçün `--host` istifadə olunur; sertifikat `<org>.domain` qaydasını əhatə etdikdə server org-u ən soldakı etiketdən təhlil edir.

## Konfiqurasiya Faylları

NestedText konfiqurasiya nümunəsi:

```nt
host: db.internal
port: 5432
istifadəçi: postgres
şifrə: secret
verilənlər bazası: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` yalnız `org create` / `org set-timeout` zamanı zaman aşımı parametri açıq şəkildə göstərilmədikdə `statement_timeout` üçün ehtiyat dəyər kimi istifadə olunur. CLI ümumi bərkidilmiş yuxarı hədd təyin etmir; faktiki tətbiq olunan məhdudiyyət təşkilat, verilənlər bazası, rol və sessiya səviyyələrindəki ən kiçik sıfırdan fərqli dəyərdir.

## Alt Əmrlər

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --istifadəçi alice@acme --format json shell -c "SELECT 1"
```

`-c` təkrar istifadə oluna bilər. İnteraktiv rejimdə ifadələr `;` ilə başa çatır, `\q`, `quit` və ya `exit` isə sessiyanı bitirir. `RowDescription` və `DataRow` protokol qatı tərəfindən birbaşa təhlil olunur; cədvəl rejimi sütun enlərini hesablamaq üçün sətirləri toplayır; CSV / JSON formatları da dəstəklənir.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` standart olaraq yalnız yükləmə əməliyyatını yerinə yetirir; keyspace mövcud deyilsə, `POST /pd/api/v2/keyspaces` sorğusu göndərmək üçün `--auto-create` əlavə edilə bilər. Vəziyyət `ENABLED` olmadıqda `state` sıfırdan fərqli çıxış kodu qaytarır.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` cari sessiyada `SET anydb.org` əmrini icra edir, lakin bu təyin proses bağlandıqdan sonra saxlanılmır; sonrakı əmrlər `--org acme` seçimini açıq şəkildə təmin etməlidir.

Zaman aşımı parametrləri `ms`, `s`, `m`, `h` və `d` sonluqlarını dəstəkləyir və `CREATE ORG ... WITH (...)` və ya `ALTER ORG ... SET (...)` ifadələri yaradır.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` cari təşkilat yuxarı həddini aşdıqda və ya təşkilat daxilindəki yuxarı hədd `0` olaraq təyin edildikdə server `42501` qaytarır; CLI bu xətanı olduğu kimi göstərir və qiymətin azaldılmasını və ya `OrgAdmin` ilə əlaqə saxlamağı tövsiyə edir. `RESET` alt səviyyələrin təşkilat yuxarı həddini yenidən miras almasını təmin edir.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rollar `SYS_META_ROLE` fiziki cədvəlində (14 nömrəli cədvəl) saxlanılır və təşkilat üzrə təcrid olunur; eyni adda rollar digər təşkilatlarda görünmür. `--conn-limit` və zaman aşımı yuxarı həddləri də təşkilat yuxarı hədləri ilə məhdudlaşır.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` (yəni `WHERE (pk...) > (last_pk...)`) vasitəsilə açar dəstəsinin səhifələnməsini həyata keçirərək O(1) yaddaşla sətir-sətir 256 bit deterministik XOF həşini (`ihash`) hesablayır. Hər blokda sətir sayı və həş müqayisə olunur; ilk uyğunsuzluq aşkar edildikdə yoxlanmış sətir sayı çıxış edir və sıfırdan fərqli çıxış kodu qaytarılır. `--sslmode` / `--no-tls` hər iki uca tətbiq olunur.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` və `pg_billing_usage_daily` üçün yalnız oxu sorğuları. Ümumi format `table` olduqda, `export` avtomatik olaraq CSV-yə keçir; JSON formatında ixrac etmək üçün `--format json` istifadə edin.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Ardıcıl olaraq PD versiyasını, API v2 açar fəzasının vəziyyətini, Region sayını, Store siyahısını (əgər PD `slow_score` təmin edirsə, onu da yoxlayın), eləcə də PostgreSQL portu üzrə açıq mətnli bağlantını və `SSLRequest` cavabını yoxlayın. PD, TiKV (Region sayı və ya Store vəziyyəti) və ya PostgreSQL yoxlaması uğursuz olduqda, açar fəzası çatışmadıqda/aktivləşdirilmədikdə, Store oflayn və ya tombstone vəziyyətinə düşdükdə, yaxud `slow_score` 1-dən çox olduqda proqram sıfırdan fərqli çıxış kodu qaytaracaq; lakin tam diaqnostik çıxış yenə də yaradılacaq.

## TLS ilə bağlı qeydlər

- `disable`: yalnız açıq mətnli `StartupMessage` göndərir.
- `allow`: əvvəlcə açıq mətnli `StartupMessage` göndərir; server bunu rədd edərsə (məsələn, `28000` qaytararsa), yenidən qoşulur və `SSLRequest` vasitəsilə TLS-ə keçir. libpq davranışı ilə eynidir.
- `prefer`: əvvəlcə `SSLRequest` göndərir; server bunu qəbul edərsə TLS-ə keçir, rədd edərsə və ya əl sıxışması uğursuz olarsa, açıq mətnli bağlantıya qayıdır.
- `require`: TLS-ə keçid mütləqdir, lakin sertifikatlar yoxlanılmır (libpq semantikasına uyğundur).
- `verify-ca`: sertifikat zəncirini yoxlayır, lakin host adını yoxlamır; `verify-full`: həm sertifikat zəncirini, həm də host adını yoxlayır. Əvvəlcə kök sertifikatı `SSL_CERT_FILE`-dən oxuyur; tapılmadıqda ardıcıl olaraq yaygın sistem sertifikat paketlərini (Debian, RHEL, Alpine və digər yolları) sınayır, sonda isə `SSL_CERT_DIR` kataloquna keçir.

## Məlum məhdudiyyətlər

- `repl slot-status` çıxışı `pg_replication_slots` daxilindəki ilkin LSN-dir; `pgoutput` və TiKV `ResolvedTs` üçün ucdan uca gecikməni müəyyənləşdirmək TiKV/CDC işçilərinə birbaşa bağlantı tələb edir, bu CLI isə belə bağlantı qurmur
- `doctor` PD, açar fəzası, Regionların ümumi sayı, Store-un sağlamlıq vəziyyəti (PD tərəfindən təqdim olunan `slow_score` daxil olmaqla) və PG portlarının əlçatanlığı barədə məlumat verir; cədvəl səviyyəli Region paylanması və qızmar nöqtələrin aşkarlanması üçün əlavə PD statistik interfeysləri tələb olunur.

## Testlər

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Sınaq əhatə dairəsi:

- `clap_args`-ın emalı, `serde_nt` konfiqurasiyasının prioriteti, `--sslmode` / `--no-tls` və `role@org` hədəf formatı.
- SQL-in yaradılması, müddətin emalı, JSON/CSV formatlaşdırılması və həş bloklanması məntiqi.
- `pg/net` dinləyicisi əsasında qurulmuş yüngül PG Wire simulyasiya cavabvericisi: açıq mətn və SCRAM-SHA-256 autentifikasiyasını, `shell -c`, `billing current`, `org create` DDL-lərinin birbaşa ötürülmə yoxlamasını və `42501` xətasının birbaşa ötürülməsini dəstəkləyir.
- `sslmode=allow` açıq mətn bağlantısı `28000` səbəbindən rədd edildikdən sonra yenidən qoşulur və TLS-ə yüksəldilir; `hash_page` xətası baş versə belə, bağlantıdan yenidən istifadə oluna bilər.
- PD və PG uclarını simulyasiya edərək, Store oflayn və ya həddindən artıq yüklənmiş olduqda, Region sayı çatmadıqda və ya tələb olunan TLS rədd edildikdə `doctor`-un sıfırdan fərqli çıxış kodu qaytarıb-qaytarmadığını yoxlayır.

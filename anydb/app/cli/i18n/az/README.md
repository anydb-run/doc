# anydb_cli

`anydb` — anydb üçün birləşdirilmiş komanda xətti giriş nöqtəsidir: o, həm PostgreSQL v3 üçün təmiz Rust dilində yazılmış interaktiv müştəri, həm də təşkilatlar, verilənlər bazaları, rollar, replikasiya və ödənişlər üçün bir nöqtəli əməliyyat alətidir. Binari faylın adı `anydb`, kretanın adı `anydb_cli`-dir və o, daxil edilmiş mühərriklə paralel qurulmasını təmin etmək üçün qəsdən `app/embed`-dən asılılıqdan qaçınır.

Protokol qatı [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) modulundakı çərçivələmə və TLS nəqliyyatını, həmçinin [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) modulundakı başlanğıc paketlərini, SCRAM-SHA-256-nı, `RowDescription` və `DataRow` kodlaşdırma/şifrələməsini birbaşa təkrar istifadə edir. Açıq sahə və sağlamlıq yoxlama əmrləri PD HTTP API v2 vasitəsilə əldə edilir və TiKV müştəri işləmə mühitini başlatmağı tələb etmir.

## Xüsusiyyətlər

- Bir nüvəli `hio` işləmə mühitində əlaqələr, TLS və PD HTTP sorğuları hamısı cari nüvədə idarə olunur və ipliklər arasında paylaşılan vəziyyət yoxdur.
- `clap_args` komanda xəttinin analizini idarə edir və avtomatik `--version` / `--help` dəstəkləyir; hər bir alt əmrin özünəməxsus kömək səhifəsi var.
- `serde_nt` NestedText konfiqurasiyasını oxuyur; prioritet sırası bəliənib: komanda xətti > mühit dəyişənləri > `.nt` > standart dəyərlər.
- Kimlik təsdiqi açıq mətn, MD5 və SCRAM-SHA-256 (RFC 5802 / 7677) üsullarını dəstəkləyir.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` və `--no-tls` nəqliyyat təhlükəsizliyini idarə edir; `--no-tls` ən yüksək prioritetə malikdir.
- Nəticələr bərk cədvəllər, CSV və ya JSON formatında çıxarılır; JSON-da tam ədədlər, onluq kəsrli ədədlər və boolean dəyərlər öz yerli növlərini saxlayır, digər bütün dəyərlər isə sətir kimi çıxarılır.
- Server tərəfindən `42501` qaytarıldıqda proses sıfırdan fərqli kodla sona çatır və icra oluna bilən HINT çap edir.

## Qurulma və işə salma

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Onu birbaşa da işlədə bilərsiniz:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Ümumi seçimlər

| Seçim | Açıqlama |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ünvanı, standart `127.0.0.1` |
| `--port <PORT>` | Port, standart `5432` |
| `--user <USER>` | Giriş rolu; `role@org` şəklində yazıla bilər |
| `--password <PASSWORD>` | Şifrə; verilmədikdə `PGPASSWORD` dəyişənindən oxunur |
| `--database <DATABASE>` | Hədəf verilənlər bazası |
| `--org <ORG>` | Sessiya təşkilatı; `role@org` daxilindəki təşkilatdan daha yüksək prioritetə malikdir |
| `--keyspace-prefix <PREFIX>` | API v2 açıq sahə prefiksi, standart `anydb` |
| `--pd <PD>` | PD HTTP ünvanı, standart `127.0.0.1:2379` |
| `--sslmode <MODE>` | `dayandırmaq`, `icazə vermək`, `üstünlük vermək`, `tələb etmək`, `verify-ca`, `verify-full` |
| `--no-tls` | Açıq mətni məcbur et, `sslmode` parametrinə baxmadan |
| `--format <FORMAT>` | `cədvəl`, `json`, `csv`; standart `cədvəl` |
| `--config <PATH>` | `.nt` konfiqurasiya faylını oxuyur |

Açıq şəkildə təmin edilmiş `--keyspace-prefix` anydbd-ə `keyspace` başlanğıc parametri kimi göndərilir və eyni zamanda `keyspace` / `doctor` alt əmrləri tərəfindən PD API v2-yə daxil olmaq üçün istifadə olunur.

Giriş marşrutlaşdırması `pg/server` ilə uyğunlaşdırılıb:

1. `--org` `org` başlanğıc parametri və `options=-c org=...` vasitəsilə ötürülür.
2. `--user role@org` birləşdirilmiş rol adını birbaşa serverə ötürərək həll etdirir.
3. TLS SNI `--host` istifadə edir; sertifikat `<org>.domain` konvensiyasını əvəz etdikdə, server org-nu ən soldakı etiketdən həll edir.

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
standart_org_zamanlama: 5s
```

`default_org_timeout` yalnız `org create` / `org set-timeout` əmrlərində açıq şəkildə heç bir zamanlama parametri göstərilmədikdə `statement_timeout` üçün ehtiyat variant kimi istifadə olunur. CLI heç bir ümumi sərt limit tətbiq etmir; effektiv limit org, verilənlər bazası, rol və sessiya səviyyələrindəki ən kiçik sıfırdan fərqli qiymətdir.

## Alt Əmrlər

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --istifadəçi alice@acme --format json shell -c "SELECT 1"
```

`-c` təkrarlanabiləndir. Qarşılıqlı rejimdə ifadələr `;` ilə başa çatır, `\q`, `quit` və ya `exit` isə sessiyaya son qoyur. `RowDescription` və `DataRow` protokolu tərəfindən birbaşa emal olunur; cədvəl rejimi sütun enlərini hesablamaq üçün sətirləri toplayır; CSV / JSON da dəstəklənir.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` standart olaraq yalnız yükləməni həyata keçirir; keyspace mövcud deyilsə, `POST /pd/api/v2/keyspaces` sorğusu göndərmək üçün `--auto-create` əlavə edin. `state` vəziyyət `ENABLED` olmadıqda sıfırdan fərqli çıxış kodu qaytarır.

### `org`

```bash
anydb org yaratmaq acme --statement-timeout 5s --max-conn 100
anydb org siyahı
anydb org zamanlama təyin et acme --lock-timeout 1s
anydb org tls təyin et acme require
anydb org istifadə et acme
anydb org sil acme --cascade
```

`org use` cari sessiyada `SET anydb.org` əmrini icra edir və proses bitdikdən sonra qalmır; sonrakı əmrlər `--org acme` parametrinə açıq şəkildə keçid etməlidir.

Zaman aşımı parametrləri `ms`, `s`, `m`, `h` və `d` soneklərini dəstəkləyir və `CREATE ORG ... WITH (...)` və ya `ALTER ORG ... SET (...)` ifadələrini yaradır.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` cari org limitini aşdıqda və ya org daxili limiti `0`-a təyin etdikdə, server `42501` qaytarır; CLI bunu olduğu kimi göstərir və dəyəri azaltmağı və ya `OrgAdmin` ilə əlaqə saxlamağı təklif edir. `RESET` alt qatın org limitini yenidən miras almasına səbəb olur.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Rollar `SYS_META_ROLE`-də (fiziki cədvəl 14) saxlanılır və org üzrə təcrid olunur; eyni adlı rol digər orglarda görünmür. `--conn-limit` və zaman aşımı limitləri də org tavanı ilə məhdudlaşdırılır.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` vasitəsilə açar dəstəsi səhifələnməsini aparır (`WHERE (pk...) > (last_pk...)`), 256 bitlik deterministik XOF həşini (`ihash`) sətir-sətir axınla hesablayır və O(1) yaddaşdan istifadə edir. Hər blok sətir sayını və həşi müqayisə edir; ilk uyğunsuzluqda yoxlanmış sətir sayı çıxarılır və sıfırdan fərqli çıxış kodu qaytarılır. `--sslmode` / `--no-tls` hər iki uca eyni zamanda tətbiq olunur.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Oxumağa yalnız icazə verilən sorğular `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` və `pg_billing_usage_daily` cədvəllərinə yönəlir. `export` global format `table` olduqda avtomatik olaraq CSV-yə keçir; JSON kimi ixrac etmək üçün `--format json` istifadə edin.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD versiyasını, API v2 keyspace vəziyyətini, Region sayını, Store siyahısını (PD tərəfindən təmin edilərsə `slow_score` daxil olmaqla), açıq mətn əlaqəsini və PostgreSQL portunda `SSLRequest` cavabını ardıcıl yoxlayır. PD, TiKV (Region sayı və ya Store vəziyyəti) və ya PostgreSQL yoxlamaları uğursuz olduqda, keyspace yoxdursa və ya deaktivləşdirilibsə, Store oflayndaysa və ya tombstoned vəziyyətindədirsə, yaxud `slow_score` 1-dən çox olarsa, sıfırdan fərqli çıxış kodu qaytarılır; tam diaqnoz çıxışı yenə də istehsal olunur.

## TLS qeydləri

- `disable`: Yalnız açıq mətnli `StartupMessage` göndərir.
- `allow`: Əvvəlcə açıq mətnli `StartupMessage` göndərir; server onu rədd edərsə (məsələn, `28000`), yenidən qoşulur və `SSLRequest` vasitəsilə TLS-ə keçir. libpq ilə uyğun.
- `prefer`: Əvvəlcə `SSLRequest` göndərir; server qəbul edərsə TLS-ə keçir, rədd edilərsə və ya əlaqə quruluşu uğursuz olarsa açıq mətnə qayıdır.
- `require`: TLS-ə keçid məcburidir, lakin sertifikat yoxlanılmır (libpq semantikasına uyğun).
- `verify-ca`: Sertifikat zəncirini yoxlayır, lakin host adını yoxlamır; `verify-full`: həm zənciri, həm də host adını yoxlayır. Kök sertifikatı əvvəlcə `SSL_CERT_FILE`-dən oxunur; əks halda, ümumi sistem paketləri (Debian, RHEL, Alpine və digər yollar) ardıcıl yoxlanılır, son olaraq `SSL_CERT_DIR` qovluğuna keçir.

## Məlul məhdudiyyətlər

- `repl slot-status` `pg_replication_slots`-dan hamı LSN çıxarır; `pgoutput` və TiKV `ResolvedTs` üçün sondan sona gecikmə TiKV/CDC runtime-ına birbaşa əlaqə tələb edir, bu CLI isə belə əlaqə qurmur.
- `doctor` PD, keyspace, ümumi Region sayını, Store sağlamlığını (PD tərəfindən təqdim olunan `slow_score` daxil olmaqla) və PG portunun əlçatanlığını bildirir; cədvəllər üzrə Region paylanması və qızıl nöqtələrin aşkarlanması əlavə PD statistik interfeysləri tələb edir.

## Testlər

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Test əhatəsi:

- `clap_args` ayrışdırılması, `serde_nt` konfiqurasiya prioriteti, `--sslmode` / `--no-tls` və `role@org` hədəf formatlaşdırması.
- SQL yaradılması, müddətin ayrışdırılması, JSON/CSV formatlaşdırma və hash parçalanma məntiqi.
- `pg/net` dinləyicisi üzərində qurulmuş yüngül mock PG Wire cavabvericisi: açıq mətn və SCRAM-SHA-256 autentifikasiyası, `shell -c`, `billing current`, `org create` DDL keçid yoxlaması və `42501` keçidi.
- `sslmode=allow` açıq mətn `28000` ilə rədd edildikdən sonra yenidən qoşulur və TLS-ə keçir; `hash_page` xətasından sonra əlaqə yenidən istifadə oluna bilər.
- Simulyasiya edir ki, `doctor` Store oflayn və ya həddindən artıq yüklənmiş olduqda, Region sayı çatışmadıqda və ya tələb olunan TLS rədd edildikdə sıfırdan fərqli çıxış kodu qaytarır.

# anydbd

`anydbd` anydb üçün xidmət daemonıdır: `N` iş nüvəsində PostgreSQL dinləyicisini bağlayır, müstəqil Infra nüvəsi isə catalog CDC, GC və qiymətləndirməni daşıyır, eyni vaxtda Prometheus idarəetmə interfeysini təmin edir.

Bu, tək maşında və ya konteyner daxilində çoxtəşkilatlı PostgreSQL uyğun xidmət qaldırmağı tələb edən ssenarilərə yönəlir. Hər iş nüvəsi öz `SO_REUSEPORT` dinləyicisinə bağlanır, mərkəzləşdirilmiş idarəetmə yoxdur; hər sessiya yalnız bir nüvəyə aiddir.

Real klasterin başladılması `server::run_topology` vasitəsilə həyata keçirilir: `anydb::run_topology` `N + 1` bağlanma topologiyasını (Infra nüvəsi + iş nüvələri) qurur, hər iş nüvəsi öz dinləyicisinə bağlanır, ilk iş nüvəsi isə eyni zamanda idarəetmə tərəfini də daşıyır.

Bir neçə mühərrik xüsusiyyəti eyni vaxtda aktivləşdirildikdə, həmin iş nüvəsi PostgreSQL dinləyicisinə bağlanmaqla yanaşı, `EngineModuleSpi` təsvirçisinə əsasən digər mühərriklər üçün də standart portları bağlayır (MariaDB `3306`, Oracle `1521`, Valkey `6379`); bütün protokollar eyni `hio` hadisə dövrünü paylaşır. PostgreSQL olmayan mühərriklərin protokol emalı sonradan müvafiq xidmət crate-ləri tərəfindən qoşulacaq; hazırkı quruluş dinləməni, iş nüvələrinin sayını və səlis söndürməni idarə edir.

`pg` xüsusiyyəti Wire xidməti ilə idarəetmə interfeysini eyni vaxtda aktivləşdirir; yalnız `mariadb`, `oracle` və ya `valkey` aktivləşdirildikdə `serve` müvafiq mühərrikin standart portuna bağlanır və idarəetmə interfeysi mövcud olmaz. Hər tək xüsusiyyət müstəqil kompilyasiya olunur və qeyri-münasibətli protokol yığınlarını çəkmir.

## Təşkilat idarəetməsi və hesablama qrupları

Xüsusi quraşdırmada təşkilat kataloqunu açmaq üçün `ANYDB_VALKEY_PLANE=sys` və ya bu təşkilatın istifadə məlumatlarını açmaq üçün `usage` təyin edilə bilər. Bu iki variant ayrı quraşdırılır və müstəqil açar fəzaları ilə etimadnamələrdən istifadə olunur. Başlatma zamanı `ANYDB_VALKEY_PASSWORD` mütləq təmin edilməlidir. İstifadə məqsədi təyin edilmədikdə adi dinləyicilər bu əmrləri təmin etmir. `SELECT` ilə istifadə məqsədini dəyişmək mümkün deyil. Ətraflı məlumat üçün [idarəetmə interfeysi](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) bölməsinə baxın.

Təşkilatın dayandırılmış vəziyyəti sistem açar fəzasında saxlanılır. PostgreSQL kataloqu ilə sistem kataloqu ayrı olduqda iş düyünləri təşkilat meta məlumatlarına əlavə abunə olur və hər biri öz gedişatına uyğun abunəni bərpa edir. Valkey sistemdəki dəyişiklik axınlarından yenidən istifadə edir. Dayandırma təsdiqləndikdən sonra düyünlər yalnız bildiriş aldıqda köhnə bağlantıları bağlayır. Ayrı quraşdırılmış idarəetmə hesabı və istifadə məlumatlarını oxuma hesabının icazələri ayrıca ləğv edilməlidir.

Prototip yeni təşkilat və verilənlər bazası qeyd formatlarından istifadə edir. Versiya dəyişdirilərkən boş açar fəzasından istifadə olunur, hesablama qrupları və hesab icazələri yenidən ilkinləşdirilir. Xidmət köhnə məlumatları avtomatik köçürmür.

`ANYDB_POLICY_SOCKET` və `ANYDB_POLICY_PASSWORD` parametrlərini eyni anda təyin edərək PostgreSQL və Valkey iş nüvələrinin idarəetmə kitabxanasına yerli soket vasitəsilə daxil olmasını təmin edin. Əvvəlcə `anydb_admin::AdminExt::set_policy_password` vasitəsilə xidmətin yalnız-oxu hesabını aktivləşdirin. Parametrlərdən biri çatışmadıqda və ya boş olduqda xəta yaranır. Hər ikisi təyin edilmədikdə yerli standart qrupdan istifadə olunur və hər bir sorğunun CPU müddəti 1 saniyədir.

Hər iş nüvəsi təşkilata və bağlanmış istifadəçilərə uyğun müddətləri önbellekləyir. Bağlanmamış istifadəçilər üçün yalnız-oxu qrupu 1-dir. Platforma `group` haşını rəqəmsal qrup nömrələri ilə konfiqurasiya edir və təşkilat hesabları yalnız-oxu rejimindədir. İlk oxuma zamanı paralel sorğular birləşdirilir; önbellek uyğun gəldikdə idarəetmə kitabxanasını gözləməyə ehtiyac qalmır. Aktiv istifadəçilər önbellek 2,5 saniyə dolduqdan sonra fon yeniləməsini tetikləyir, 5 saniyə dolduqda isə yeni dəyər mütləq əldə edilməlidir. Passiv istifadəçilər dövrü yoxlamaya səbəb olmur.

Qrupdan oxuma zamanı növbədə ən çox 2 saniyə gözlənilir və bu gözləmə müddəti biznes CPU hesablamasına daxil edilmir. Etibarlı siyasət olmadıqda icra rədd edilir və PostgreSQL açıq olan əməliyyatları geri alır. Artıq başlayan sorğular əvvəlki büdcədən istifadə etməyə davam edir. Qrup konfiqurasiyası kitabxana icazələrini və ya tarixi istifadə məlumatlarını dəyişdirmir.

## Fərdi plaginlər

`ServerApp` standart olaraq cari xüsusiyyətlə aktivləşdirilmiş bütün daxili genişləndirmələri yükləyir və onların üzərinə fərdi genişləndirmələr əlavə edilə bilər. Vəziyyətsiz plaginlər `with_auto_plugin` vasitəsilə işə salıma zamanı avtomatik quraşdırılır, `with_plugin` isə yalnız genişləndirməni qeydə alır və `CREATE EXTENSION` əmrini gözləyir:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Fərdi genişləndirmə nümunəsi")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc`, `Cell` və s. kimi nüvədaxili vəziyyət saxlayan plaginlər üçün `with_plugin_factory` və ya `with_auto_plugin_factory` istifadə olunur; fabrika bağlananı nüvələr arasında ötürülür, plagin nümunəsinin özü `Send` tələb etmir və hər iş nüvəsi tərəfindən yenidən yaradılır:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Tam nümunəni `examples/custom_plugin.rs` faylında tapa bilərsiniz.

Zəruri olmayan daxili genişləndirmələr `Cargo.toml` faylından kəsilə bilər, eyni vaxtda tələb olunan mühərrik xüsusiyyətləri saxlanılır:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` və `hstore` arasından hansıları aktivləşdirilibsə, yalnız həminlər kompilyasiyaya daxildir; aktivləşdirilməmiş genişləndirmələr və onların asılılıqları ikili fayla daxil edilmir.

## Quraşdırma və işlətmə

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Əvvəlcə PD və TiKV-ni başladın. PD ünvanını `--pd-endpoint-li` vasitəsilə və ya konfiqurasiya faylı ilə təyin edin. Xidmət PD vasitəsilə açar fəzasını ayırır və TiKV-yə qoşulur; açar fəzası ilk dəfə yaradılarkən `--auto-create-keyspace` aktivləşdirilməlidir.

Prosesi dayandırmaq üçün `SIGTERM` və ya `SIGINT` istifadə edin: xidmət yeni qoşulmaları qəbul etməyi dayandırır, boş qoşulmalar `FATAL 57P01` aldıqdan sonra bağlanır; hələ aktiv olan sessiyalar ən çox `--shutdown-grace-ms` müddətində gözləyir, müddət bitdikdə ləğv nişanı vasitəsilə əməliyyatlar geri alınıb resurslar azad edilir.

`/metrics` üzərindəki `anydb_conn{state="active"|"idle"}` göstəriciləri müvafiq `ServerStat`-dan götürülür və ifadələrin icra sayını deyil, cari sessiyaların və gözləmədə olan qoşulmaların sayını əks etdirir.

### Səhv axtarışı quruluşu

İş sahəsində `anydb_srv` üçün inkişaf və sınaq quruluşlarında birinci səviyyə optimallaşdırma aktivləşdirilir, lakin səhv axtarışı assertləri və istisna genişləndirilməsi saxlanılır. Bu, bütün protokolların quruluşu üçün yığın genişləndirmə cədvəlinin ölçüsünü azaldır və macOS-un kompakt genişləndirmə formatının ofset aralığını aşmasının qarşısını alır.

Xidmət tərəfini qurmaq üçün `cargo build -p anydb_srv --all-features --bin anydbd` əmrindən istifadə edilə, sonra isə `__eh_frame` ölçüsünü görmək üçün `size -m target/debug/anydbd` icra edilə bilər.

## Əmr xətti

- `--config <PATH>`: `.nt` konfiqurasiya faylını oxuyur.
- `--keyspace <NAME>`: API v2 keyspace adı, standart `anydb`.
- `--keyspace-id <24-BIT>`: keyspace-in aşkar identifikatoru.
- `--auto-create-keyspace <true|false>`: keyspace mövcud olmadıqda PD API v2 vasitəsilə yaradılır, standart olaraq aktivdir; aşkar `false` dəyəri standartı əvəz edir.
- `--worker-core-cnt <N>`: SQL iş nüvələrinin sayı; əlavə olaraq 1 Infra nüvəsi də var.
- `--pin-cpu-li <0,2,4>`: CPU bağlama siyahısını aşkar şəkildə təyin edir.
- `--default-org-timeout <MS>`: `CREATE ORG` zamanı yaradılma dövrü şablonu; default `0` limitsiz deməkdir.
- `--tls-mode <disabled|allow|require>`: ötürmə təhlükəsizliyi rejimi; aşkar `disabled` sertifikat cütlüyü tərəfindən `allow`-a dəyişdirilmir.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: server sertifikatı və özəl açar.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: açıq mətn və ayrıca TLS dinləmə ünvanları; hər ikisi eyni vaxtda işə düşür.
- `--admin-listen <ADDR>`: idarəetmə interfeysinin ünvanı, standart `127.0.0.1:9187`.
- `--pg-port <PORT>`: lokal socket fayl adındakı port.
- `--uds-dir <DIR>`: lokal socket kataloqu; təyin edildikdə əlavə olaraq `.s.PGSQL.<port>` dinləyir.
- `--shutdown-grace-ms <MS>`: söndürmə üçün güzəşt müddəti, standart `30000`.
- `--grpc-compression <none|gzip>` və `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC sıxışdırması.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID keşi.
- `--pd-endpoint-li <A,B>`: vergüllə ayrılmış PD ünvanları.

Önceliyin sabit sırası: komanda sətiri > `.nt` faylı > daxili standart.

## Konfiqurasiya faylı

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` və `autoid.max_entry` hər ikisi istifadə oluna bilər, ikisi ekvivalentdir.

`default_org_timeout` yalnız `CREATE ORG` zamanı limit açıq şəkildə göstərilmədikdə tətbiq olunan yaradılma dövrü şablonuna təsir edir, icra zamanı sərt yuxarı limit deyil.

## İstifadə məlumatlarının toplu yazılması

`usage.flush_interval_ms` fon rejimində istifadə məlumatlarının TiKV-yə yazılma intervalını idarə edir və default 60 saniyədir. Sorğular hesablama qrupu üzrə CPU müddətini real vaxt rejimində yoxlayır. Bu iki konfiqurasiya bir-birindən müstəqildir.

Biznes kitabxanası sabit istifadəçi nömrələri üzrə yığınların CPU nanosekundlarını ümumiləşdirir, tanınmayan istifadəçilər ayrıca sütunda göstərilir. Yaddaş hər prosesin yerli xalis dəyişməsi əsasında hesablanır; hər dəqiqə artım və ya azalma 128 MB-a çatıb-çatmadığı yoxlanılır, qalan hissə isə UTC-nin tam saatında təqdim edilir. Təşkilat kataloqu və istifadə məlumatları sorğuları üçün xüsusi kitabxanalar ödəniş növbəsinə qoşulmur. İdarəetmə tərəfindən rollara uyğun göstərilən diaqnostik statistikalar artıq ödəniş kitabxanasına yazılmır.

Eyni toplayıcı müxtəlif təşkilatların artımlarını birləşdirir və ilk məlumatı aldıqdan sonra vaxt saymağa başlayır. Davamlı sorğular təqdimetməni gecikdirmir. Passiv vaxtda verilənlər bazasına istifadə məlumatları yazılmır; hər mühərrikin hər düyünü yalnız tam saatlarda təqdimetmə gedişatını yeniləyir. Yazılacaq qeydlər tutumun yarısına çatdıqda, açıq şəkildə yeniləmə edildikdə və ya normal söndürmə baş verdikdə erkən təqdimetmə cəhdi edilir. Bir yeniləmə hədəf açar fəzası üzrə bloklara bölünür; uğursuz olduqda eyni partiya nömrəsindən istifadə edilərək təkrar cəhd edilir.

Bir hadisə dövrünə malik PostgreSQL xidməti hər 10 saniyədə bir "heartbeat" ilə artımları toplayır və müddətin bitib-bitmədiyini yoxlayır. Default konfiqurasiyada "heartbeat"ı təzəcə qaçırmış artımın yazılmağa başlanması təxminən 70 saniyə gecikə bilər. Çoxnüvəli xidmət artım alındığı anda toplayıcıyı oyadır.

Çoxnüvəli PostgreSQL söndürülərkən iş nüvələrinin işini başa çatdırmasını və qalan artımları qəbul etməsini gözləyir. Valkey biznes dinləyicisi başlamazdan əvvəl yazma tərəfinin qeydiyyatdan keçməsini gözləyir; normal söndürmə zamanı növbəni boşaltmaq üçün ən çox 1 saniyə gözləyir. Müddət bitdikdə belə artıq alınmış məlumatları təqdim etməyə çalışır və çatışmazlıq statusunu saxlayır. Prosesin qeyri-adi şəkildə bağlanması təqdim edilməmiş artımların itirilməsinə səbəb ola bilər. Intervalı qısaltmaq normal iş zamanı risk pəncərəsini azalda, lakin yazılma sayını artıra bilər.

## Hər kitabxana üzrə istifadə məlumatlarının dərc edilməsi

Etibarlı fon prosesi `server::ledger::publish_database` funksiyasını çağırır və biznes açar fəzasının istifadə yaddaşını, ödəniş kitabxanası bağlantısını, kataloq tərəfindən yoxlanmış kitabxana açma təsdiqini və `end_hour` parametrlərini ötürür. Hər kitabxana bir dərc tapşırığı tərəfindən zaman sırasına uyğun emal olunur. Adi sorğular ödəniş kitabxanasına qoşulmur.

- `end_hour` statistikaya daxil edilməyən son saatdır. Hesablama UTC təqvim ayı üzrə aparılır və növbəti ayın birinci günü saat 00:00 əvvəlki ayın hesabını bağlamaq üçün istifadə olunur.
- Düyünlərin gedişatı biznes mühərrikinin TiKV anından avtomatik oxunur. Qeydiyyatda olan, aktiv və çatışmazlıq statusunda olan düyünlərin hamısı yoxlamada iştirak edir. Sorğunun son müddəti ən yavaş düyünün təsdiq vaxtını keçdikdə dərc rədd edilir. Problemi müəyyənləşdirmək üçün `TiKvUsageStore::source_progress` funksiyasından istifadə edin. Fon avtomatik planlaşdırması və çatışmazlıqların düzəldilməsi hələ inteqrasiya edilməyib.
- Default istifadəçilər passiv olduqları halda belə sıfır dəyərini saxlayır. Mənsubiyyəti olmayan istifadə məlumatları istifadəçi nömrəsi sıfır olan ayrıca sütunda göstərilir. Bütöv kitabxana ümumiləşdirməsi və təfərrüatlar eyni oxumadan əldə edilir, buna görə də təkrar hesablanmır. Dərc uğursuz olduqda əvvəlcə eyni partiya yenidən sınanır.

Anbarın kök kataloqunda `./app/admin/test.sh --ledger` əmrini işlədin. Docker test imici, `valkey-server` və `valkey-cli` tələb olunur. Proqramın yolunu `VALKEY_SERVER` dəyişəni ilə göstərmək olar. Skript müvəqqəti TiKV və Valkey başladır, iki düyünlü yenidən oynatmanı, aylar arası tutumu, hesabat çatışmazlığında rəddetməni və yalnız-oxu sorğularını yoxlayır, çıxış zamanı təmizlik aparır. `ANYDB_TEST_PD` göstərildikdə xarici test klasteri yenidən istifadə olunur və oradakı test məlumatları saxlanılır.

## Valkey-in arxa plandakı təmizləməsini yoxlamaq

`cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` əmrini işlədərək, yenidən başladıldıqdan sonra yığılmış tapşırıqların tamamilə silinib-silinmədiyini, hər raundda limitə çatdıqdan dərhal sonra davam edilə bilib-bilmədiyini və boş vaxtlarda skanetmənin dayandırıla bilib-bilmədiyini yoxlayın. Kiçik həcmdəki məlumatlar açar-açar silinir, geniş həcmdəki məlumatlar isə birləşdirilərək təmizlənə bilər. Test zamanı təmizləmə gözləmə növbəsini yoxlayın; silinmiş bütöv seqmentlərin sayına əsasən emal olunmuş tapşırıqların sayını və ya saxlama sahəsinin həcmini hesablamaq olmaz.

## İdarəetmə interfeysi

- `GET /healthz`: hazırlıq yoxlaması, `ok` qaytarır.
- `GET /livez`: sağlamlıq yoxlaması, `ok` qaytarır.
- `GET /metrics`: Prometheus formatında mətn; əlaqə sayı, TSO gecikməsi, TiKV `slow_score`, CDC gecikməsi, ödənişlərin yazılması, paging/bucket geri çəkilmələri, kilid təhlili, Region yenidən cəhd və replikasiya gecikmələrini əhatə edir. Əlaqə sayı və sorğu sayı iş nüvələrinin real vaxt sayğacından gəlir, sorğudan dərhal sonra dəyişir.

Hər bir idarəetmə interfeysi əlaqəsi ayrıca tapşırıqda emal olunur; başlıq oxuma zaman aşımı mövcuddur, paralellik sayı yuxarı limitlə məhdudlaşır və yavaş müştərilər `/metrics`, `/healthz` və ya `/livez` əlaqələrini bloklamır.

## Şəbəkə və nüvə

Qulaqaslanma prosesi `SO_REUSEPORT` və `TCP_DEFER_ACCEPT` funksiyalarını aktivləşdirir, əlaqələr üçün keep-alive və mümkün qədər `TCP_USER_TIMEOUT` təyin edir. Yalnız `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl avtomatik optimallaşdırmasına arxalanır, `SO_RCVBUF`-u məhdudlaşdırmır və qəbuletmə pəncərəsinin avtomatik optimallaşdırılmasının söndürülməsindən yayınır.

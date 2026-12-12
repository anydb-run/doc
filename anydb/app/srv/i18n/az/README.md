# anydbd

`anydbd` anydb üçün xidmət daemonıdır: `N` iş nüvəsində PostgreSQL dinləyicisini bağlayır, müstəqil Infra nüvəsi isə catalog CDC, GC və qiymətləndirməni daşıyır, eyni vaxtda Prometheus idarəetmə interfeysini təmin edir.

O, tək maşında və ya konteynerdə çoxtenantlı PostgreSQL uyğun xidmət işlətmək lazım olan ssenarilərə yönəlmişdir. Hər iş nüvəsi öz `SO_REUSEPORT` dinləyicisinə bağlanır və mərkəzi dispatcher yoxdur; hər sessiya yalnız bir nüvəyə aiddir.

Real klaster `server::run_topology` vasitəsilə işə salınır: `anydb::run_topology` `N + 1` bağlama topologiyası (Infra nüvəsi + iş nüvələri) yaradır, hər iş nüvəsi öz dinləyicisinə bağlanır, birinci iş nüvəsi isə eyni vaxtda idarəetmə interfeysini daşıyır. `--mock` konfiqurasiyası yenə də təkreqrəli `serve`-dən istifadə edir və deterministik testləri birbaşa idarəetmək üçün nəzərdə tutulub.

Bir neçə mühərrik xüsusiyyəti eyni vaxtda aktivləşdirildikdə, həmin iş nüvəsi PostgreSQL dinləyicisinə bağlanmaqla yanaşı, `EngineModuleSpi` təsvirçisinə əsasən digər mühərriklər üçün də standart portları bağlayır (MariaDB `3306`, Oracle `1521`, Valkey `6379`); bütün protokollar eyni `hio` hadisə dövrünü paylaşır. PostgreSQL olmayan mühərriklərin protokol emalı sonradan müvafiq xidmət crate-ləri tərəfindən qoşulacaq; hazırkı quruluş dinləməni, iş nüvələrinin sayını və səlis söndürməni idarə edir.

`pg` xüsusiyyəti Wire xidməti ilə idarəetmə interfeysini eyni vaxtda aktivləşdirir; yalnız `mariadb`, `oracle` və ya `valkey` aktivləşdirildikdə `serve` müvafiq mühərrikin standart portuna bağlanır və idarəetmə interfeysi mövcud olmaz. Hər tək xüsusiyyət müstəqil kompilyasiya olunur və qeyri-münasibətli protokol yığınlarını çəkmir.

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
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` prosesdaxili deterministik klasterdən istifadə edir, inkişaf və inteqrasiya testləri üçün uyğundur. Bu parametr veriləndikdə `--pd-endpoint-li` oxunur, PD vasitəsilə keyspace təhlil edilir, store-lar aşkarlanır və real TiKV müştərisi qurulur.

Prosesi dayandırmaq üçün `SIGTERM` və ya `SIGINT` istifadə edin: xidmət yeni qoşulmaları qəbul etməyi dayandırır, boş qoşulmalar `FATAL 57P01` aldıqdan sonra bağlanır; hələ aktiv olan sessiyalar ən çox `--shutdown-grace-ms` müddətində gözləyir, müddət bitdikdə ləğv nişanı vasitəsilə əməliyyatlar geri alınıb resurslar azad edilir.

`/metrics` üzərindəki `anydb_conn{state="active"|"idle"}` göstəriciləri müvafiq `ServerStat`-dan götürülür və ifadələrin icra sayını deyil, cari sessiyaların və gözləmədə olan qoşulmaların sayını əks etdirir.

## Əmr xətti

- `--config <PATH>`: `.nt` konfiqurasiya faylını oxuyur.
- `--keyspace <NAME>`: API v2 keyspace adı, standart `anydb`.
- `--keyspace-id <24-BIT>`: keyspace-in aşkar identifikatoru.
- `--auto-create-keyspace <true|false>`: keyspace mövcud olmadıqda PD API v2 vasitəsilə yaradılır, standart olaraq aktivdir; aşkar `false` dəyəri standartı əvəz edir.
- `--worker-core-cnt <N>`: SQL iş nüvələrinin sayı; əlavə olaraq 1 Infra nüvəsi də var.
- `--pin-cpu-li <0,2,4>`: CPU bağlama siyahısını aşkar şəkildə təyin edir.
- `--default-tenant-timeout <MS>`: `CREATE TENANT` zamanı yaradılma müddəti şablonu, standart `0` məhdudiyyət olmadığını bildirir.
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
- `--mock`: prosesdaxili deterministik klasterdən istifadə edir.

Önceliyin sabit sırası: komanda sətiri > `.nt` faylı > daxili standart.

## Konfiqurasiya faylı

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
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
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` və `autoid.max_entry` hər ikisi istifadə oluna bilər, ikisi ekvivalentdir.

`default_tenant_timeout` yalnız `CREATE TENANT` zamanı limit açıq şəkildə göstərilmədikdə yaradılan şablonu təsirə məruz qoyur, işləmə zamanı sərt yuxarı limit deyil.

## İdarəetmə interfeysi

- `GET /healthz`: hazırlıq yoxlaması, `ok` qaytarır.
- `GET /livez`: sağlamlıq yoxlaması, `ok` qaytarır.
- `GET /metrics`: Prometheus formatında mətn; əlaqə sayı, TSO gecikməsi, TiKV `slow_score`, CDC gecikməsi, ödənişlərin yazılması, paging/bucket geri çəkilmələri, kilid təhlili, Region yenidən cəhd və replikasiya gecikmələrini əhatə edir. Əlaqə sayı və sorğu sayı iş nüvələrinin real vaxt sayğacından gəlir, sorğudan dərhal sonra dəyişir.

Hər bir idarəetmə interfeysi əlaqəsi ayrıca tapşırıqda emal olunur; başlıq oxuma zaman aşımı mövcuddur, paralellik sayı yuxarı limitlə məhdudlaşır və yavaş müştərilər `/metrics`, `/healthz` və ya `/livez` əlaqələrini bloklamır.

## Şəbəkə və nüvə

Qulaqaslanma prosesi `SO_REUSEPORT` və `TCP_DEFER_ACCEPT` funksiyalarını aktivləşdirir, əlaqələr üçün keep-alive və mümkün qədər `TCP_USER_TIMEOUT` təyin edir. Yalnız `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl avtomatik optimallaşdırmasına arxalanır, `SO_RCVBUF`-u məhdudlaşdırmır və qəbuletmə pəncərəsinin avtomatik optimallaşdırılmasının söndürülməsindən yayınır.

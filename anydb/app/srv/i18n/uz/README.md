# anydbd

`anydbd` — anydb xizmatining demon-protsessi: `N` ta ish yadrosi ustida PostgreSQL tinglovchisini bog‘laydi, alohida Infra yadrosi catalog CDC, GC va hisob-kitobni bajaradi, shu bilan birga Prometheus boshqaruv interfeysini ham taqdim etadi.

U bir mashina yoki konteyner ichida ko‘p tenantli PostgreSQL-mos keluvchi xizmatni ishga tushirishni talab qiladigan holatlar uchun mo‘ljallangan. Har bir ish yadrosi o‘zining `SO_REUSEPORT` tinglovchisiga bog‘lanadi, markaziy boshqaruv yo‘q; har bir sessiya faqat bitta yadroga tegishli.

Haqiqiy klaster `server::run_topology` orqali ishga tushiriladi: `anydb::run_topology` `N + 1` ta bog‘lanish topologiyasini (Infra yadrosi + ish yadrolari) shakllantiradi. Har bir ish yadrosi o‘z tinglovchisiga bog‘lanadi, birinchi ish yadrosi esa boshqaruv interfeysini ham bajaradi. `--mock` konfiguratsiyasi baribir yagona o‘zakli `serve` rejimida ishlaydi va deterministik testlarni bevosita boshqarish uchun xizmat qiladi.

Bir vaqtda bir nechta dvigatel xususiyatlari yoqilganda, bir xil ish yadrosi PostgreSQL tinglovchisidan tashqari, `EngineModuleSpi` deskriptori asosida qolgan dvigatellar uchun ham standart portlarni bog‘laydi (MariaDB `3306`, Oracle `1521`, Valkey `6379`). Barcha protokollar bitta `hio` voqealar siklidan foydalanadi. PostgreSQL bo‘lmagan dvigatellarning protokolni qayta ishlashini keyinchalik tegishli xizmat crate’lari ta’minlaydi; joriy yig‘ilma tinglash, ish yadrolari soni va xizmatni tartibli to‘xtatishni boshqaradi.

`pg` xususiyati Wire xizmati va boshqaruv interfeysini birgalikda yoqadi; faqat `mariadb`, `oracle` yoki `valkey` yoqilganda esa `serve` faqat tegishli dvigatelning standart portini bog‘laydi, boshqaruv interfeysi esa mavjud bo‘lmaydi. Har bir alohida xususiyatni mustaqil kompilyatsiya qilish mumkin, ular bir-birining protokollar dastasini talab qilmaydi.

## Maxsus plaginlar

`ServerApp` standart ravishda joriy xususiyatlar uchun yoqilgan barcha ichki kengaytmalarni yuklaydi va ularga maxsus kengaytmalarni qo‘shish mumkin. Holat saqlamaydigan plaginlar `with_auto_plugin` orqali ishga tushirish paytida avtomatik o‘rnatiladi, `with_plugin` esa faqat kengaytmani ro‘yxatdan o‘tkazadi va `CREATE EXTENSION` buyrug‘ini kutadi:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Maxsus kengaytma misoli")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc`, `Cell` kabi yadro ichidagi holatga ega plaginlar uchun `with_plugin_factory` yoki `with_auto_plugin_factory` ishlatiladi. Fabrika yopiq funksiyasi yadrolar o‘rtasida uzatiladi, plagin instansining o‘zi `Send` talabiga javob berishi shart emas; har bir ish yadrosi uni qayta yaratadi:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

To‘liq misol `examples/custom_plugin.rs` faylida ko‘rsatilgan.

Kerak bo‘lmagan ichki kengaytmalarni `Cargo.toml` orqali olib tashlash mumkin, ayni paytda zarur dvigatel xususiyatlari saqlanib qoladi:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` va `hstore` ichidan qaysilari yoqilgan bo‘lsa, faqat shular kompilyatsiya qilinadi; yoqilmagan kengaytmalar va ularning bog‘liqliklari ikkilik faylga kiritilmaydi.

## Qurish va ishga tushirish

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` jarayon ichidagi deterministik klasterdan foydalanadi va ishlab chiqish hamda integratsion testlar uchun mos keladi. Bu parametr ko‘rsatilmaganda `--pd-endpoint-li` o‘qiladi, PD orqali keyspace tahlil qilinadi, store’lar aniqlanadi va haqiqiy TiKV mijozi yaratiladi.

Jarayonni to‘xtatish uchun `SIGTERM` yoki `SIGINT` ishlatiladi: xizmat yangi ulanishlarni qabul qilishni to‘xtatadi, befaol ulanishlar `FATAL 57P01` xabarini olgach yopiladi; hali faol bo‘lgan sessiyalar esa eng ko‘pi bilan `--shutdown-grace-ms` muddatini kutadi. Muddat tugagach, ular bekor qilish belgisi orqali rollback qilinadi va resurslari qaytarib olinadi.

`/metrics` dagi `anydb_conn{state="active"|"idle"}` ko‘rsatkichlari har bir `ServerStat` dan olinadi va joriy sessiyalar hamda to‘xtatilgan ulanishlar sonini aks ettiradi, buyruqlar bajarilish sonini emas.

## Qatorli buyruqlar

- `--config <PATH>`: `.nt` konfiguratsiya faylini o‘qiydi.
- `--keyspace <NAME>`: API v2 keyspace nomi, standart qiymat — `anydb`.
- `--keyspace-id <24-BIT>`: keyspace’ning aniq identifikatori.
- `--auto-create-keyspace <true|false>`: keyspace mavjud bo‘lmasa, PD API v2 orqali yaratiladi; standart ravishda yoqilgan, aniq `false` qiymati standartni o‘zgartiradi.
- `--worker-core-cnt <N>`: SQL ish yadrolari soni; bundan tashqari 1 ta Infra yadrosi ham mavjud.
- `--pin-cpu-li <0,2,4>`: CPU’ga aniq bog‘lanish ro‘yxati.
- `--default-tenant-timeout <MS>`: `CREATE TENANT` yaratish davri uchun standart shablon, standart qiymat `0` cheklov yo‘qligini bildiradi.
- `--tls-mode <disabled|allow|require>`: uzatish xavfsizligi rejimi; aniq `disabled` sertifikatlar ta’sirida `allow` ga o‘zgartirilmaydi.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: server sertifikati va yashirin kaliti.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: shifrlanmagan va alohida TLS tinglash manzillari; ikkalasi bir vaqtda ishlaydi.
- `--admin-listen <ADDR>`: boshqaruv interfeysi manzili, standart qiymat — `127.0.0.1:9187`.
- `--pg-port <PORT>`: lokal socket fayl nomidagi port.
- `--uds-dir <DIR>`: lokal socket katalogi; belgilanganda qo‘shimcha ravishda `.s.PGSQL.<port>` uchun tinglanadi.
- `--shutdown-grace-ms <MS>`: to‘xtatish uchun imtiyozli muddat, standart qiymat — `30000`.
- `--grpc-compression <none|gzip>` hamda `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC siqilishi.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID keshi.
- `--pd-endpoint-li <A,B>`: vergul bilan ajratilgan PD manzillari.
- `--mock`: jarayon ichidagi deterministik klasterdan foydalanadi.

Ustuvorlik doim quyidagicha belgilanadi: komanda qatori > `.nt` fayli > ichki standart.

## Konfiguratsiya fayli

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

`autoid.max_entries` va `autoid.max_entry` ikkalasi ham ishlatilishi mumkin, ular bir-biriga teng.

`default_tenant_timeout` faqat `CREATE TENANT` da chegarasi aniq ko'rsatilmaganda yaratiladigan shablon ta'sir qiladi, ish vaqtidagi qat'iy yuqori chegarani belgilemaydi.

## Boshqaruv interfeysi

- `GET /healthz`: tayyorlik tekshiruvi, `ok` qaytaradi.
- `GET /livez`: yashovchanlik tekshiruvi, `ok` qaytaradi.
- `GET /metrics`: Prometheus matni, ulanishlar soni, TSO kechikishi, TiKV `slow_score`, CDC kechikishi, hisob-kitob ma'lumotlarini yozish, paging/bucket qaytarib yuborish, qulflarni tahlil qilish, Region qayta urinishlari va ko'chirish kechikishlarini o'z ichiga oladi. Ulanishlar soni va so'rovlar soni ish yadrovlari real vaqt hisoblagichlaridan olinadi, so'rovdan keyin darhol o'zgaradi.

Har bir boshqaruv interfeysi ulanishi alohida vazifada qayta ishlanadi; so'rov boshini o'qishda vaqt cheklovi mavjud, bir vaqtning o'zida qayta ishlana oladigan ulanishlar soni ham cheklangan. Sekin ishlaydigan mijozlar `/metrics`, `/healthz` yoki `/livez` ni to'sib qo'ymaydi.

## Tarmoq va yadro

Tinglovchi `SO_REUSEPORT` va `TCP_DEFER_ACCEPT` funksiyalarini yoqadi, shuningdek, ulanishlar uchun keep-alive hamda imkon qadar `TCP_USER_TIMEOUT` ni sozlaydi. Faqat `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl orqali avtomatik sozlanishiga tayanadi, `SO_RCVBUF` ni cheklamaydi va qabul oynasining avtomatik sozlanishini o'chirib qo'ymaslikka harakat qiladi.

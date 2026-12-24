# anydbd

`anydbd` — anydb xizmatining demon-protsessi: `N` ta ish yadrosi ustida PostgreSQL tinglovchisini bog‘laydi, alohida Infra yadrosi catalog CDC, GC va hisob-kitobni bajaradi, shu bilan birga Prometheus boshqaruv interfeysini ham taqdim etadi.

Ushbu yechim birgina mashina yoki konteyner ichida bir nechta tashkilot uchun PostgreSQL bilan mos xizmatlarni ishga tushirishni talab qiladigan holatlar uchun moʻljallangan. Har bir ish yadrosi oʻzining `SO_REUSEPORT` tinglovchisiga bogʻlanadi, markaziy boshqaruv yoʻq; har bir sessiya faqat bitta yadroga tegishli.

Haqiqiy klaster ishga tushirilganda `server::run_topology` orqali `anydb::run_topology` yordamida `N + 1` ta bogʻlanish topologiyasi (Infra yadrosi + ish yadroslari) yaratiladi. Har bir ish yadrosi oʻz tinglovchisiga bogʻlanadi, birinchi ish yadrosi esa boshqaruv qismini ham qabul qiladi.

Bir vaqtda bir nechta dvigatel xususiyatlari yoqilganda, bir xil ish yadrosi PostgreSQL tinglovchisidan tashqari, `EngineModuleSpi` deskriptori asosida qolgan dvigatellar uchun ham standart portlarni bog‘laydi (MariaDB `3306`, Oracle `1521`, Valkey `6379`). Barcha protokollar bitta `hio` voqealar siklidan foydalanadi. PostgreSQL bo‘lmagan dvigatellarning protokolni qayta ishlashini keyinchalik tegishli xizmat crate’lari ta’minlaydi; joriy yig‘ilma tinglash, ish yadrolari soni va xizmatni tartibli to‘xtatishni boshqaradi.

`pg` xususiyati Wire xizmati va boshqaruv interfeysini birgalikda yoqadi; faqat `mariadb`, `oracle` yoki `valkey` yoqilganda esa `serve` faqat tegishli dvigatelning standart portini bog‘laydi, boshqaruv interfeysi esa mavjud bo‘lmaydi. Har bir alohida xususiyatni mustaqil kompilyatsiya qilish mumkin, ular bir-birining protokollar dastasini talab qilmaydi.

## Tashkilotlarni boshqarish va hisoblash guruhlari

Maxsus joylashtirishda tashkilotlar katalogini ochish uchun `ANYDB_VALKEY_PLANE=sys` yoki ushbu tashkilot isteʻmol maʼlumotlarini koʻrishni ochish uchun `usage` sozlanishi mumkin. Ular alohida joylashtiriladi va mustaqil kalitlar makoni hamda eʼtirofnomalardan foydalanadi. Ishga tushirishda `ANYDB_VALKEY_PASSWORD` majburiy koʻrsatilishi kerak. Maqsad sozlanmagan boʻlsa, oddiy tinglovchilar bu buyruqlarni taqdim etmaydi. `SELECT` orqali maqsadni almashtirib boʻlmaydi. Batafsil maʼlumotni [boshqaruv interfeysi](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) sahifasidan oling.

Tashkilot faoliyatining toʻxtatilgan holati tizim kalitlar makonida saqlanadi. PostgreSQL katalogi tizim katalogidan ajratilgan boʻlsa, ish tugunlari tashkilot metamaʼlumotlariga qoʻshimcha ravishda obuna boʻladi va har biri oʻz jarayoniga muvofiq obunani tiklaydi. Valkey tizim oʻzgarishlari oqimidan qayta foydalanadi. Faoliyat toʻxtatilgani tasdiqlangach, har bir tugun xabarnoma olgandan keyingina eski ulanishlarni yopadi. Alohida joylashtirilgan boshqaruv hisobi va isteʻmol maʼlumotlarini oʻqish hisobining huquqlarini esa alohida bekor qilish kerak.

Prototipda tashkilotlar va maʼlumotlar bazalari uchun yangi yozuv formatlaridan foydalaniladi. Versiya almashtirilganda boʻsh kalitlar makoni ishlatilib, hisoblash guruhlari va hisob huquqlari qayta ishga tushiriladi. Xizmat eski maʼlumotlarni avtomatik koʻchirmaydi.

`ANYDB_POLICY_SOCKET` va `ANYDB_POLICY_PASSWORD` ni bir vaqtning oʻzida sozlab, PostgreSQL hamda Valkey ish yadroslarining boshqaruv kutubxonasini mahalliy soket orqali oʻqishini taʼminlang. Avval `anydb_admin::AdminExt::set_policy_password` orqali xizmatning faqat oʻqish huquqi mavjud hisobini faollashtiring. Oʻzgaruvchilardan biri yetishmasa yoki boʻsh boʻlsa, xato chiqadi. Ikkalasi ham sozlanmagan boʻlsa, mahalliy standart guruhdan foydalaniladi va bitta soʻrov uchun CPU limiti 1 soniya boʻladi.

Har bir ish yadrosi tashkilotga va bogʻlangan foydalanuvchilarga qarab kesh muddatini saqlaydi. Bogʻlanmagan foydalanuvchilar uchun faqat oʻqish guruhi 1 boʻladi. Platforma raqamli guruh kodlari orqali `group` xashini sozlaydi, tashkilot hisoblari esa faqat oʻqish huquqiga ega. Birinchi oʻqishda bir vaqtning oʻzida kelgan soʻrovlar birlashtiriladi; keshga mos kelish holatida boshqaruv kutubxonasini kutish shart emas. Faol foydalanuvchilar uchun kesh 2,5 soniya toʻlgach fon rejimida yangilash boshlanadi, 5 soniya toʻlgach esa yangi qiymat albatta olinishi kerak. Be faol foydalanuvchilar muntazam tekshiruvni boshlamaydi.

Guruhdan oʻqishda navbatda eng koʻp 2 soniya kutiladi, bu kutilish vaqti biznes CPU hisobiga kiritilmaydi. Yaroqli siyosat mavjud boʻlmasa, bajarish rad etiladi va PostgreSQL ochilgan tranzaksiyalarni qaytarib oladi. Boshlangan soʻrovlar avvalgi resurs budjetidan foydalanishda davom etadi. Guruh sozlamalari kutubxona huquqlari yoki avvalgi isteʻmol maʼlumotlarini oʻzgartirmaydi.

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
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Avval PD va TiKV ishga tushiriladi. PD manzili `--pd-endpoint-li` orqali yoki konfiguratsiya fayli orqali belgilanadi. Xizmat PD yordamida kalitlar makonini tahlil qiladi va TiKV ga ulanadi; kalitlar makoni ilk bor yaratilganda `--auto-create-keyspace` ni yoqish kerak.

Jarayonni to‘xtatish uchun `SIGTERM` yoki `SIGINT` ishlatiladi: xizmat yangi ulanishlarni qabul qilishni to‘xtatadi, befaol ulanishlar `FATAL 57P01` xabarini olgach yopiladi; hali faol bo‘lgan sessiyalar esa eng ko‘pi bilan `--shutdown-grace-ms` muddatini kutadi. Muddat tugagach, ular bekor qilish belgisi orqali rollback qilinadi va resurslari qaytarib olinadi.

`/metrics` dagi `anydb_conn{state="active"|"idle"}` ko‘rsatkichlari har bir `ServerStat` dan olinadi va joriy sessiyalar hamda to‘xtatilgan ulanishlar sonini aks ettiradi, buyruqlar bajarilish sonini emas.

### Debug versiyasini yigʻish

Ish maydonida `anydb_srv` ning ishlab chiqish va sinov versiyalari birinchi darajali optimallashtirish bilan yigʻiladi, ammo debug assertlari va istisno tafsilotlari saqlanib qoladi. Bu butun protokol yigʻilishidagi yulduzcha tashlanish jadvalini kichraytirib, uni macOS ning ixcham tashlanish formati ogʻish chegarasidan oshirib yuborishning oldini oladi.

Server qismini `cargo build -p anydb_srv --all-features --bin anydbd` buyrugʻi bilan yigʻib, keyin `size -m target/debug/anydbd` orqali `__eh_frame` hajmini koʻrish mumkin.

## Qatorli buyruqlar

- `--config <PATH>`: `.nt` konfiguratsiya faylini o‘qiydi.
- `--keyspace <NAME>`: API v2 keyspace nomi, standart qiymat — `anydb`.
- `--keyspace-id <24-BIT>`: keyspace’ning aniq identifikatori.
- `--auto-create-keyspace <true|false>`: keyspace mavjud bo‘lmasa, PD API v2 orqali yaratiladi; standart ravishda yoqilgan, aniq `false` qiymati standartni o‘zgartiradi.
- `--worker-core-cnt <N>`: SQL ish yadrolari soni; bundan tashqari 1 ta Infra yadrosi ham mavjud.
- `--pin-cpu-li <0,2,4>`: CPU’ga aniq bog‘lanish ro‘yxati.
- `--default-org-timeout <MS>`: `CREATE ORG` yaratish bosqichi uchun shablon; standart qiymat `0` cheklov yoʻqligini bildiradi.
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

Ustuvorlik doim quyidagicha belgilanadi: komanda qatori > `.nt` fayli > ichki standart.

## Konfiguratsiya fayli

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

`autoid.max_entries` va `autoid.max_entry` ikkalasi ham ishlatilishi mumkin, ular bir-biriga teng.

`default_org_timeout` faqat `CREATE ORG` da chegarasi aniq koʻrsatilmaganda qoʻllanadigan yaratish bosqichi shabloniga taʼsir qiladi, ish vaqtidagi qatʼiy yuqori chegarani belgilmaydi.

## Isteʼmol maʼlumotlarini ommaviy yozish

`usage.flush_interval_ms` fon rejimida isteʼmol maʼlumotlarini TiKV ga yozish oraligʻini boshqaradi va standart qiymati 60 soniya. Soʻrovlar hisoblash guruhi boʻyicha CPU limitini real vaqt rejimida tekshiradi. Ushbu ikki sozlama bir-biridan mustaqil.

Biznes kutubxonasi barqaror foydalanuvchi kodlari boʻyicha tugunlarning CPU nanosekundlarini jamlaydi, tanib boʻlmaydigan foydalanuvchilar esa alohida ustun koʻrsatiladi. Saqlash hajmi har bir jarayonning mahalliy sof oʻzgarishiga koʻra hisoblanadi; har daqiqada ortish yoki kamayish 128 MB ga yetgan-yetmagani tekshiriladi, qolgan qismi UTC vaqti bilan soat boshida yuboriladi. Tashkilotlar katalogi va isteʼmol maʼlumotlari uchun maxsus kutubxonalar hisob-kitob navbatiga ulanmaydi. Boshqaruv qismida rollarga qarab koʻrsatiladigan diagnostik statistikalar endi hisob-kitob kutubxonasiga yozilmaydi.

Bir xil yigʻuvchi turli tashkilotlarning ortiqcha maʼlumotlarini birlashtiradi va birinchi maʼlumot kelgandan keyin vaqtni hisoblay boshlaydi. Uzluksiz soʻrovlar yuborishni kechiktirmaydi. Be faol paytda maʼlumotlar bazasiga isteʼmol maʼlumotlari yozilmaydi; har bir mexanizmdagi har bir tugun faqat soat boshida yuborish jarayonini yangilaydi. Yoziladigan yozuvlar sigʻimning yarmiga yetganda, qoʻl bilan yangilash bajarilganda yoki xizmat odatdagidek oʻchirilganda ularni oldindan yuborishga urinish amalga oshiriladi. Har bir yangilash maqsadli kalitlar makoni boʻyicha boʻlaklarga ajratiladi; muvaffaqiyatsizlikdan keyin partiya raqami qayta ishlatilib, takroriy urinish amalga oshiriladi.

Bitta voqealar siklida ishlaydigan PostgreSQL xizmati har 10 soniyada yurak urishi bilan ortiqcha maʼlumotlarni yigʻadi va muddati tugagan-tugamaganini tekshiradi. Standart sozlamada yurak urishini endigina oʻtkazib yuborilgan ortiqcha maʼlumotlarning yozila boshlashi taxminan 70 soniya kechikishi mumkin. Koʻp yadroli xizmat ortiqcha maʼlumot kelishi bilan yigʻuvchini uygʻotadi.

Koʻp yadroli PostgreSQL oʻchirilganda ish yadroslari ishini tugatishini va qolgan ortiqcha maʼlumotlarni qabul qilishini kutadi. Valkey biznes tinglovchisi ishga tushishidan oldin yozuvchi tomon roʻyxatdan oʻtishni kutadi; odatdagidek oʻchirilganda navbatni boʻshatish uchun koʻpi bilan 1 soniya kutadi. Muddat oshsa ham, kelgan maʼlumotlarni yuborishga urinishadi va yetib kelmagan holatni saqlab qoladi. Jarayonning favqulodda tugashi yuborilmagan ortiqcha maʼlumotlarni yoʻqotishiga olib kelishi mumkin. Oraligʻni qisqartirish odatiy ish paytidagi xavf oynasini kamaytiradi, biroq yozish sonini ham oshiradi.

## Har bir maʼlumotlar bazasi boʻyicha isteʼmol maʼlumotlarini eʼlon qilish

Ishonchli fon tizimi `server::ledger::publish_database` funksiyasini chaqirib, biznes kalitlar makonining isteʼmol saqlash joyi, hisob-kitob kutubxonasiga ulanish, katalog orqali tekshirilgan maʼlumotlar bazasini ochish toʻgʻrisidagi tasdiq va `end_hour` ni uzatadi. Har bir maʼlumotlar bazasi bitta eʼlon qilish vazifasi tomonidan vaqt tartibida qayta ishlanadi. Oddiy soʻrovlar hisob-kitob kutubxonasiga ulanmaydi.

- `end_hour` statistikaga kiritilmaydigan yakuniy soatdir. Hisob UTC boʻyicha taqvim oyiga koʻra yigʻiladi, keyingi oyning birinchi kuni soat 00:00 da avvalgi oy hisobi yopiladi.
- Tugunlarning jarayon holati biznes mexanizmidagi TiKV snimkidan avtomatik oʻqiladi. Roʻyxatdan oʻtish, faol va maʼlumot yetib kelmagan tugunlarning barchasi tekshiruvda ishtirok etadi. Soʻrovning yakuniy muddati eng sekin tugunning tasdiqlash vaqtidan oshsa, eʼlon qilish rad etiladi. Muammoni `TiKvUsageStore::source_progress` yordamida aniqlang. Fon rejimidagi avtomatik rejalashtirish va yetib kelmagan maʼlumotlarni tiklash funksiyalari hali ulanmagan.
- Standart foydalanuvchilar be faol boʻlsa ham nol qiymatni saqlab qoladi. Tegishli foydalanuvchiga taqsimlanmagan isteʼmol maʼlumotlari foydalanuvchi kodi nol boʻlgan alohida ustunda koʻrsatiladi. Butun maʼlumotlar bazasining umumlashtirilgan va tafsilotli maʼlumotlari bir xil oʻqishdan olinadi, shu sababli ularni takroran hisoblab boʻlmaydi. Eʼlon qilish muvaffaqiyatsiz boʻlsa, avval ayni partiya qayta ishlanadi.

Repo ildiz katalogida `./app/admin/test.sh --ledger` komandasini ishga tushiring. Docker test timsoli, `valkey-server` va `valkey-cli` talab etiladi. Dastur yo‘lini `VALKEY_SERVER` orqali belgilash mumkin. Skript vaqtinchalik TiKV va Valkey’ni ishga tushirib, ikki tugunli qayta ijro etishni, oy oralig‘idagi sig‘umni, yetishmaslik holatlarini rad etishni va faqat o‘qish so‘rovlarini tekshiradi; chiqqach esa ularni tozalaydi. `ANYDB_TEST_PD` belgilanganda tashqi test klasteridan qayta foydalaniladi va undagi test ma’lumotlari saqlanib qoladi.

## Valkey fon rejimidagi tashalumni yig‘ishni tekshirish

`cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` komandasini ishga tushiring. Qayta ishga tushirgach to‘planib qolgan vazifalar tozalanishini, har bir davr chegarasiga yetgach darhol davom etilishini hamda befaol bo‘lganda skanerlash to‘xtatilishini tekshiring. Kichik hajmdagi ma’lumotlar kalitma-kalit o‘chiriladi, katta hajmdagi ma’lumotlarni esa guruhlab tashalumni yig‘ish mumkin. Test yig‘ilishi kutilayotgan navbatni tekshiradi: butun kesimlardan o‘chirilganlar soni asosida bajarilgan vazifalar soni yoki saqlash hajmini hisoblab chiqib bo‘lmaydi.

## Boshqaruv interfeysi

- `GET /healthz`: tayyorlik tekshiruvi, `ok` qaytaradi.
- `GET /livez`: yashovchanlik tekshiruvi, `ok` qaytaradi.
- `GET /metrics`: Prometheus matni, ulanishlar soni, TSO kechikishi, TiKV `slow_score`, CDC kechikishi, hisob-kitob ma'lumotlarini yozish, paging/bucket qaytarib yuborish, qulflarni tahlil qilish, Region qayta urinishlari va ko'chirish kechikishlarini o'z ichiga oladi. Ulanishlar soni va so'rovlar soni ish yadrovlari real vaqt hisoblagichlaridan olinadi, so'rovdan keyin darhol o'zgaradi.

Har bir boshqaruv interfeysi ulanishi alohida vazifada qayta ishlanadi; so'rov boshini o'qishda vaqt cheklovi mavjud, bir vaqtning o'zida qayta ishlana oladigan ulanishlar soni ham cheklangan. Sekin ishlaydigan mijozlar `/metrics`, `/healthz` yoki `/livez` ni to'sib qo'ymaydi.

## Tarmoq va yadro

Tinglovchi `SO_REUSEPORT` va `TCP_DEFER_ACCEPT` funksiyalarini yoqadi, shuningdek, ulanishlar uchun keep-alive hamda imkon qadar `TCP_USER_TIMEOUT` ni sozlaydi. Faqat `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl orqali avtomatik sozlanishiga tayanadi, `SO_RCVBUF` ni cheklamaydi va qabul oynasining avtomatik sozlanishini o'chirib qo'ymaslikka harakat qiladi.

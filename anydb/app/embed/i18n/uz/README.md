# anydb

`anydb` — anydb-ning joylashtirilgan dvigatel crate'i: u jarayon ichida "bitta Infra/CDC/GC yadrosi + N ta SQL ish yadrosi" tuzilishini yig'adi, katalog, ijrochi va TiKV mijoziga bevosita murojaat qilib, PostgreSQL Wire kodlash/ochish bosqichlarini chetlab o'tadi.

U ikki toifadagi muammolarni hal qiladi:

- Ilova yoki test bitta jarayon ichida real ko'p ijarachili SQL dvigatelini ishga tushirishi kerak bo'lib, tarmoq yoki protokol xarajatlarini ko'tarish shart emas;
- `anydbd` daemoni qayta ishlatiladigan ish muhiti bazasiga muhtoj: yadro tanlash, bog'lash, yadro o'rtasidagi nosozliklarni tarqatish, hisob-kitobni jamlash va tartibli o'chirish jarayonlari shu bazada markazlashtirilgan.

## Tez boshlash

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // 1 ta Infra yadrosi qo'shib, jami 3 ta yadro
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` har bir oqim uchun faqat bitta instans uyasi mavjud. Takroran yaratish `Error::DuplicateInstance` xatosini qaytaradi; yangi instansni faqat avvalgisi ozod etilgandan keyin yaratish mumkin.

## Asosiy turlar

- `AnyDbInstance`: Infra yadrosi va `worker_core_cnt` ta ish yadrosiga ega; yadro tanlash, tartibli CDC nosozliklarini tarqatish, hisob-kitob va boshqaruv navbatlarini yuritish uchun javobgar.
- `SessionHandle`: joriy Reactor'ga bog'langan `!Send` turidagi joylashtirilgan SQL tutqichi. Buyruqlar `anydb_parser -> anydb_plan -> anydb_exec` ketma-ketligi orqali bajariladi; virtual jadvallar `anydb_sysview` tomonidan sintez qilinadi, `EXPLAIN` esa `anydb_gen` tomonidan renderlanadi. Ko'p jadvalli JOIN, `WHERE`, agregatsiya, oynali funksiyalar, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, ochiq tranzaksiyalar va kengaytirilgan protokol parametrlari qo'llab-quvvatlanadi.
- `PgOrgAuth`: `OrgPlane` asosidagi kirish ma'lumotlarini tahlil qilish va ulanishga ruxsat berish mexanizmi. U TLS SNI, `org` parametri, `user@org` va standart ijarachi tartibida yo'naltirishni amalga oshiradi hamda `SYS_CONN_LEASE` orqali ijarachi/ma'lumotlar bazasi/rol darajasida ulanish cheklovlarini majburiy bajaradi.
- `EmbedSqlSession`: `SqlSessionSpi` interfeysini amalga oshirib, `pg/server`'ning PG Wire orqali bevosita dvigatelga ulanishini ta'minlaydi.
- `EmbedReplBackend`: `pg/repl` tarkibidagi `ReplBackend` interfeysini amalga oshiradi; slotlar va snaphot darajalari optimistik Percolator tranzaksiyalari yordamida atomar taqqoslab almashtirish (CAS) orqali boshqariladi, o'zgarishlar oqimi esa bir xil kalitlar fazosidagi CDC'dan kelib chiqadi.
- `UsageFlushMsg`: ish yadrolari tomonidan `hio::chan` orqali Infra yadrosiga yuboriladigan `Copy` hisob-kitob bo'laklari.

## Funktsional kalitlar

`pg` funksiyasi to'liq SQL bajarish zanjiri, Tier-2, to'liq matnli qidiruv va bo'lish funksiyalarini yoqadi, shuningdek, `sql/*`, `anydb_fts` va `anydb_partition` kabi bog'liqliklarni jalb qiladi; `mariadb`, `oracle` va `valkey` esa hozircha faqat o'z `EngineModuleSpi` deskriptorlarini ro'yxatdan o'tkazadi va SQL dastasi kiritilmaydi.

Faqat PostgreSQL bo'lmagan dvigatel kerak bo'lsa, `--no-default-features --features valkey` (yoki `mariadb`, `oracle`) parametridan foydalaning: bunday holatda joylashtirilgan qatlam faqat konfiguratsiya, modul deskriptorlari, ish muhiti ko'rsatkichlari va hisob-kitob bo'laklarini taqdim etadi, `AnyDbInstance` hamda `EmbedSqlSession` kabi SQL tiplari esa kompilyatsiya qilinmaydi.

## Sozlamalar

`AnyDbConfig` kalitlar fazosi, yadro tanlash, ish xotirasi, TiKV 9 optimallashtirishlari, gRPC siqilishi, AutoID keshi, TLS, hisob-kitobni yozish va sovuq saqlash uchun joy ajratishni qamrab oladi. `pd_endpoint_li` bo'sh bo'lsa, jarayon ichidagi deterministik simulyatsiya klasteri ishlatiladi; bo'sh bo'lmasa, PD'ga ulanadi, kalitlar fazosini tahlil qiladi yoki yaratadi, saqlash tugunlarini aniqlaydi va haqiqiy TiKV mijozini tuzadi.

`tls_mode_explicit` ushbu rejim operator tomonidan ochiq belgilanganini qayd etish uchun ishlatiladi: sertifikatlar mavjud bo'lsa, faqat avtomatik aniqlangan rejim `allow` darajasiga ko'tariladi, ochiq belgilangan `disabled` esa o'zgarishsiz qoladi. `auto_create_keyspace` kalitlar fazosi mavjud bo'lmasa, uni avtomatik yaratishni boshqaradi.

Kalit cheklovlari:

- `default_org_timeout` faqat `CREATE ORG` bilan yaratishda shablon sifatida ishlatiladi; standart `0` cheklov yo'qligini bildiradi. Ish vaqtida global qat'iylashtirilgan o'ta muddat mavjud emas.
- Seansning o'ta muddati tashkilot, ma'lumotlar bazasi, rol va seans darajalaridagi nolga teng bo'lmagan qiymatlarning eng kichigiga qarab belgilanadi; `SET ... = 0` yoki haddan tashqari katta qiymat nolga teng bo'lmagan yuqori daraja cheklovlarini bekor qila olmaydi.
- `autoid` standart qiymatlari: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` standart holda `None`.

## Bayonotlarni ijro etish semantikasi

- `SimpleQuery` bir nechta buyruqni o'z ichiga olishi mumkin: `execute_simple` ularni parser belgilagan chegaralar bo'yicha birma-bir bajaradi, har bir buyruqning natijasini qaytaradi va birinchi xatoga duch kelganda to'xtaydi. Ochiq tranzaksiya ichidagi xato joriy tranzaksiyani qaytarib, `Failed` holatiga o'tkazadi. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` joriy tranzaksiya ichida saqlash nuqtalari chuqurligini saqlaydi; ular tranzaksiyadan tashqarida ishlatilsa, `25P01` qaytariladi. `BEGIN ISOLATION LEVEL ...` so'ralgan izolyatsiya darajasi bilan tranzaksiyani boshlaydi; serializatsiyalanadigan tranzaksiyalardagi yozuv og'ishlari tasdiqlash paytida predikat tekshiruvi orqali rad etilib, `40001` qaytariladi.
- Kutilayotgan Portal birinchi `Execute` paytida barcha qatorlarni modellashtirib, keshlaydi; keyingi `Execute` chaqiruvlari natijani faqat ofset bo'yicha kesib chiqadi va DML'ni qayta ijro etmaydi. O'ta muddat bog'lashdan oldin tekshiriladi.
- Ma'lumotlarni o'zgartiruvchi CTE avval `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ni bajaradi, qaytarilgan qatorlarni `VALUES` munosabati sifatida modellashtiradi, so'ngra asosiy buyruqni ijro etadi; `RETURNING` bo'lmagan o'zgartiruvchi CTE'lar qo'llab-quvvatlanmaydi. Yashirin tranzaksiyada butun buyruq bir xil tranzaksiya ichida tasdiqlanadi.
- SQL kursori `DECLARE ... CURSOR FOR` orqali tranzaksiya ichida materializatsiya qilinadi. `FETCH`/`MOVE` `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` va `BACKWARD` amallarini qo'llab-quvvatlaydi. `CLOSE` bir yoki barcha kursorlarni yopadi. Tutilmagan kursorlar commit yoki rollback vaqtida yopiladi. `WITH HOLD` `0A000` qaytaradi.
- Buyruq vaqt tamg'lari (masalan, `now()` va `current_timestamp`) bir xil buyruq ichidagi barcha qatorlar va ifodalar oralig'ida bir xil bo'lib qoladi.
- `RETURNING` bo'lmagan DML ham amalda ta'sir ko'rsatgan qatorlar soniga qarab `INSERT 0 N`, `UPDATE N` va `DELETE N` natijalarini hosil qiladi.
- `ON CONFLICT DO UPDATE` `SET` qismidagi ustunlarni faqat to'qnashgan qator qiymatlari bilan yangilaydi. `EXCLUDED` va maqsad jadval ustunlari ifoda hisob-kitoblarida ishtirok etishi mumkin. `anydb.on_conflict_defer_autoid` yoqilganda, avval asosiy kalit va noyob indeks to'qnashuvlari tekshiriladi, keyin AutoID ajratiladi. Yozish muvaffaqiyatsiz bo'lsa, so'nggi AutoID ajratish rollback qilinadi. Bir xil buyruq ichida bir xil to'qnashuv nishoniga ikkinchi marta tegish `21000` qaytaradi. `DO UPDATE`, `DO SELECT` va `MERGE` har biri PostgreSQL'ning asl xato xabarlarini o'ziga oladi.

## Ikkinchi darajadagi imkoniyatlar

`SessionHandle` rejalashtiruvchidan oldin bir guruh kengaytirilgan buyruqlarni qayta ishlaydi:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` hamda parametrli bo'lmagan `SELECT func()` buyruqlari `anydb_plpgsql` tomonidan kompilyatsiya qilinib, ijro etiladi. Joriy xost faqat boshqaruv oqimi, qiymat tayinlash, `RAISE` va ifoda ijrosini amalga oshiradi. Funksiya tanasiga joylashtirilgan SQL `0A000` qaytaradi.
- `CREATE TRIGGER`/`DROP TRIGGER` `anydb_trigger` uchun deskriptorlarni ro'yxatga oladi. `INSERT`/`UPDATE`/`DELETE` dan oldin va keyin, buyruq darajasidagi `BEFORE`/`AFTER` triggерlari har bir hodisa uchun bir marta ishga tushadi. Oddiy so'rov protokoli va kengaytirilgan so'rov protokoli bir xil trigger yo'lidan foydalanadi. Qator darajasidagi triggерlar va o'tish jadvali triggерlari hali ham ijrochining qatorli konveyerini qo'llab-quvvatlashini talab qiladi.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` `anydb_partition` katalogini yaratadi. `partition_for(table, key)` mos keladigan jismoniy bo'linmani qaytaradi.
- `to_tsvector(...) @@ to_tsquery(...)` bevosita `anydb_fts` tomonidan baholanadi. Parametrlar yuqori darajadagi vergullar bo'yicha ajratiladi, bayon ichidagi vergullar esa ajratilmaydi. `LISTEN`/`UNLISTEN`/`NOTIFY` dvigatel sessiya kuzatuv jadvali orqali tarqatadi. `take_notification_li()` xabarlarni olib, yetkazib beradi. `NOTIFY` faqat tranzaksiya commit qilinganda yetkaziladi. Rollback yoki buyruq muvaffaqiyatsiz bo'lganda, kutuvdagi elementlar tashlab yuboriladi. `rls_visible(table, cmd, ...)` `RlsPolicy`/`RlsPlan` yordamida qator ko'rinib turishini aniqlaydi.

## Topologiya va yopish

`new()` `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` orqali yadro tanlaydi. `pin_cpu_li` bo'sh bo'lmasa, `Placement::PinList` ishlantiriladi. Cheklangan konteynerda CPU bog'lash rad etilsa, tanlangan yadro saqlab qolinadi va aniq ogohlantirish log yoziladi.

`run_topology()` `hio::run_each` yordamida amaldagi `N + 1` ta bog'langan treadni ishga tushiradi. Har bir tread ichida `pin_verify` chaqiriladi. Infra yadrosi barcha ishchi yadrolardan `CoreState` ma'lumotlarini to'playdi, `ChangeWatcher` ajratgan qabul qilish nuqtalarini mos ishchi yadrolarga topshiradi, hisob-lavozim qismlarini yakunlaydi va haqiqiy klasterda GC xavfsizlik nuqtalarini oldinga suradi. Har bir ishchi yadro o'z dvigatelini quradi va chaqiruvchi tomonidan taqdim etilgan ish siklini ijro etadi.

Infra yadrosi tartibga solingan katalog CDC quvurini, GC muvofiqlashtiruvini va hisob-kitob yakunlashini o'ziga xos egallaydi. Ishchi yadrolar o'rtasida yozish mumkin bo'lgan biznes holati ulashilmaydi. `CdcPipeline` commit qilingan o'zgarishlarni ixcham `InvalidationKey` elementlariga proeksiya qiladi. `ChangeWatcher` elementlarni commit tartibida ishchi yadrolarning katalog, tashkilot, AutoID va bo'linmalarni bekor qilish processorlariga taqsimlaydi. Biror ishchi yadro halqasimon navbati to'lsa, yangilanishlar bir martalik to'liq bekor qilish xabariga birlashtiriladi va tiklangandan keyin yetkaziladi, jim yo'qolmaydi. Kiritilgan yadroli yekki treadli assambleya `run_topology` bilan bir xil `ChangeWatcher` nuqtasidan foydalanadi.

Yagona nusxa uyasi jarayon darajasidagi atomar belgidir. Bir jarayon ichida ikkinchi instans yaratilsa, `Error::DuplicateInstance` qaytariladi. Birinchi instans ozod qilinganda, bu belgi ham bekor qilinadi. `shutdown()` vazifalarni qabul qilishni to'xtatadi va belgini ozod qiladi, hech qanday qoldiq ilmalarni qoldirmaydi.

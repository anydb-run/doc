# anydb

`anydb` — anydb uchun ichki dastur paketi: u jarayon ichida "bitta Infra/CDC/GC yadrosi + N ta SQL ishchi yadrosi"ni birlashtiradi, katalog, ijrochi va TiKV mijozini bevosita chaqirib, PostgreSQL Wire kodlash/dekodlash jarayonidan o'tmaydi.

U ikki toifadagi muammolarni hal qiladi:

- Ilovalar yoki testlar bir xil jarayonda haqiqiy ko'p-organizatsiyali SQL mexanizmini tarmoq yoki protokol yuki yuzaga keltirmasdan ishga tushirishi kerak;
- `anydbd` daemoni qayta ishlatiladigan ish vaqti asosiga muhtoj: yadro tanlash, bog'lash, yadro o'rtasida bekor qilishni tarqatish, hisob-kitobni jamlash va tinchliq bilan yopish — barchasi shu yerda markazlashtirilgan.

## Tezkor boshlash

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // 1 ta Infra yadrosi qo'shiladi, jami 3 ta yadro
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` har bir oqim uchun bitta instance yuvasiga ega. Takroriy yaratish `Error::DuplicateInstance` xatosini qaytaradi; birinchi tashlab yuborilgandan so'ng instance qayta yaratilishi mumkin.

## Asosiy turlar

- `AnyDbInstance`: Infra yadrosi va `worker_core_cnt` ta ishchi yadroga ega; yadro tanlash, tartibli CDC bekor qilishni tarqatish, hisob-kitob va boshqaruv navbatlaridan mas'ul.
- `SessionHandle`: joriy reaktorga bog'langan `!Send` ichki SQL qo'lli. Buyruqlar `anydb_parser -> anydb_plan -> anydb_exec` orqali bajariladi; virtual jadvallar `anydb_sysview` tomonidan sintezlanadi, `EXPLAIN` esa `anydb_gen` tomonidan chiqariladi. Ko'p jadvalli JOIN, `WHERE`, jamlash, oynali funksiyalar, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, aniq tranzaksiyalar va kengaytirilgan protokol parametrlarini qo'llab-quvvatlaydi.
- `PgOrgAuth`: `OrgPlane` asosida kirishni aniqlash va ulanishlarni qabul qilish, TLS SNI, `org` parametri, `user@org` va standart org tartibida yo‘nalishni belgilash, `SYS_CONN_LEASE` orqali org/maʼlumotlar bazasi/rol darajasida ulanish limitlarini qo‘llab-quvvatlash.
- `EmbedSqlSession`: `SqlSessionSpi` ni amalga oshiradi, `pg/server` ga uni to‘g‘ridan-to‘g‘ri PG Wire ulanishlari orqali boshqarish imkonini beradi.
- `EmbedReplBackend`: `pg/repl` dan `ReplBackend` ni amalga oshiradi; slotlar va snapshot suv belgilari atomik taqqoslash-qo‘yish uchun optimistik Percolator tranzaksiyalaridan foydalanadi, o‘zgarishlar oqimi esa shu kalit sohasining CDC dan olinadi.
- `UsageFlushMsg`: `hio::chan` orqali ishchi yadrovlardan Infra yadrosiga yuboriladigan `Copy` hisob-kitob bo‘lagi.

## Xususiyatlar darvozalari

`pg` xususiyati to'liq SQL ijro zanjiri, 2-tarifli qatlam, to'liq matnli qidiruv va bo'limlash imkoniyatlarini yoqadi hamda `sql/*`, `anydb_fts` va `anydb_partition` kabi bog'liqliklarni jalb qiladi; `mariadb`, `oracle` va `valkey` hozircha faqat o'zlariga xos `EngineModuleSpi` tavsiflarini ro'yxatdan o'tkazadi, biroq SQL yig'indisini jalb qilmaydi.

Faqat PostgreSQL bo'lmagan mexanizm kerak bo'lsa, `--no-default-features --features valkey` (yoki `mariadb`, `oracle`) parametrlaridan foydalaning: bunday holatda integratsiyalashgan qatlam faqat sozlamalar, modul tavsiflari, ish vaqti metrikalari va hisob-kitob bo'linmalarini taqdim etadi, `AnyDbInstance` va `EmbedSqlSession` kabi SQL turlari esa kompilyatsiyadan chiqarib tashlanadi.

## Sozlamalar

`AnyDbConfig` kalitlar makonini, yadro tanlovini, work_mem, TiKV 9 sozlamalarini, gRPC siqishini, AutoID keshini, TLS, hisob-kitobni yozib olishni va sovuq qatlam uchun o'rinbosarlarni qamrab oladi. `pd_endpoint_li` bo'sh bo'lsa, jarayon ichidagi deterministik mock klasterdan foydalaniladi; bo'sh bo'lmaganda esa PDga ulanadi, kalitlar makonini aniqlaydi yoki yaratadi, saqlash joylarini topadi va haqiqiy TiKV mijozini tashkil etadi.

`tls_mode_explicit` operator tomonidan rejim aniq belgilanganini qayd etadi: sertifikatlar mavjud bo'lganda faqat avtomatik aniqlangan rejim `allow` darajasiga ko'tariladi, aniq belgilangan `disabled` esa o'zgarishsiz qoladi. `auto_create_keyspace` kalitlar makoni mavjud bo'lmasa, uni yaratishni boshqaradi.

Asosiy cheklovlar:

- `default_org_timeout` faqat `CREATE ORG` paytidagi yaratish shablon hisoblanadi; standart `0` qiymati hech qanday cheklov yo'qligini anglatadi. Ish vaqtida global qattiq o'zlashtirilgan timeout chegarasi mavjud emas.
- Sessiya timeouti tashkilot, ma'lumotlar bazasi, rol va sessiya darajalaridagi noldan farqli qiymatlar orasidan eng kichigini tanlash orqali belgilanadi; `SET ... = 0` yoki haddan tashqari katta qiymat yuqori darajadagi noldan farqli cheklovni bekor qila olmaydi.
- `autoid` standartlari: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` standart ravishda `None` ga teng.

## Bayonotlarni ijro etish semantikasi

- `SimpleQuery` bir nechta bayonotni o‘z ichiga olishi mumkin: `execute_simple` ularni parser taqdim etgan chegaralarda birma-bir ijro etadi, har bir bayonotning chiqishini qaytaradi va birinchi xatolikda to‘xtaydi. Ochiq tranzaksiya ichidagi xatolik joriy tranzaksiyani rollback qiladi va `Failed` holatiga o‘tadi. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` joriy tranzaksiya ichida savepoint chuqurligini saqlaydi; ularni tranzaksiya tashqarisida ishlatish `25P01`ni qaytaradi. `BEGIN ISOLATION LEVEL ...` so‘ralgan izolatsiya darajasida tranzaksiyani boshlaydi; serializable tranzaksiyalardagi write-skew commit paytida predikat validatsiyasi orqali rad etiladi va `40001`ni qaytaradi.
- Kutilayotgan Portal birinchi `Execute` paytida barcha satrlarni materializatsiya qilib, keshda saqlaydi; keyingi `Execute` chaqiruvlari faqat offset bo‘yicha kesadi va DMLni qayta ijro etmaydi. Vaqt tashriflari bog‘lanishdan oldin tekshiriladi.
- Ma'lumotlarni o'zgartiruvchi CTElar avval `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`ni ijro etadi, qaytarilgan satrlarni `VALUES` aloqasiga materializatsiya qiladi, so'ng asosiy bayonotni ijro etadi; `RETURNING`siz o'zgartiruvchi CTElar qo'llab-quvvatlanmaydi. Yashirin tranzaksiyalar ostida butun bayonot bir xil tranzaksiya ichida kommit qilinadi.
- SQL kursorlari tranzaksiya ichida `DECLARE ... CURSOR FOR` orqali materializatsiya qilinadi. `FETCH`/`MOVE` `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` va `BACKWARD`ni qo'llab-quvvatlaydi. `CLOSE` bitta kursorni yoki barcha kursorlarni yopadi. Saqlanmagan kursorlar kommit yoki rollback paytida yopiladi. `WITH HOLD` `0A000`ni qaytaradi.
- `now()` va `current_timestamp` kabi bayonot vaqti belgilari bir xil bayonot ichidagi barcha satrlar va ifodalar bo'ylab doimiy bo'lib qoladi.
- `RETURNING`siz DML ham haqiqiy ta'sirlangan satrlar soniga qarab `INSERT 0 N`, `UPDATE N` va `DELETE N`ni yaratadi.
- `ON CONFLICT DO UPDATE` ziddiyatli satrdan faqat `SET` ustunlarini yozib yuvadi. `EXCLUDED` va maqsad jadvali ustunlari ham ifodalarda ishtirok etishi mumkin. `anydb.on_conflict_defer_autoid` yoqilganda, birinchi kalit va unikal indeks ziddiyatlari AutoID tayinlanishidan oldin aniqlanadi. Yozish xatosi so'nggi AutoID tayinlanishini rollback qiladi. Bir xil buyruq ichida bir xil ziddiyat nishoniga ikkinchi tushish `21000`ni qaytaradi. `DO UPDATE`, `DO SELECT` va `MERGE` har biri PostgreSQL'ning o'z xuddiy xatolik xabarini beradi.

## 2-darajali imkoniyatlar

`SessionHandle` planner'dan oldin kengaytirish bayonotlari to'plamini qayta ishlaydi:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` va parametrsiz `SELECT func()` `anydb_plpgsql` tomonidan kompilyatsiya qilinadi va bajariladi. Joriy host nazorat oqimi, tayinlashlar, `RAISE` va ifodalarni faqat bajaradi. Funktsiya tanasiga kiritilgan SQL `0A000` qaytaradi.
- `CREATE TRIGGER`/`DROP TRIGGER` `anydb_trigger` uchun deskriptorlarni ro'yxatga oladi. `INSERT`/`UPDATE`/`DELETE` dan oldin va keyin, bayonot darajasidagi `BEFORE`/`AFTER` trigger'lari har bir voqea uchun bir marta ishga tushadi. Oddiy va kengaytirilgan so'rov protokollari bir xil trigger yo'lidan foydalanadi. Qator darajasidagi va o'tish jadvali trigger'lari hali ham ijrochining qator oqimini talab qiladi.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` `anydb_partition` katalogini yaratadi. `partition_for(table, key)` mos keladigan jismoniy bo'limni qaytaradi.
- `to_tsvector(...) @@ to_tsquery(...)` `anydb_fts` tomonidan bevosita baholanadi. Parametrlar yuqori darajadagi vergullar bo'yicha bo'linadi. String'lar ichidagi vergullar bo'linmaydi. `LISTEN`/`UNLISTEN`/`NOTIFY` mexanizmning sessiya tinglash jadvali orqali yuboriladi. `take_notification_li()` bildirishnomalarni olib, yetkazib beradi. `NOTIFY` faqat tranzaksiya yakunlanganda yetkaziladi. Kechiktirilgan elementlar rollback yoki bayonot xatosida tashlanadi. `rls_visible(table, cmd, ...)` `RlsPolicy`/`RlsPlan` yordamida qator ko'rinishini aniqlaydi.

## Topologiya va yopilish

`new()` `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` orqali yadro tanlaydi. `pin_cpu_li` bo'sh bo'lmasa, `Placement::PinList` ishlatiladi. Agar CPU bog'lash cheklangan konteynerda rad etilsa, tanlangan yadro saqlanib qoladi va bitta aniq ogohlantirish yoziladi.

`run_topology()` `hio::run_each` yordamida haqiqiy `N + 1` bog'langan treadlarni ishga tushiradi. Har bir tread ichida `pin_verify` chaqiriladi. Infra yadrosi barcha ishchi yadrolardan `CoreState`ni to'playdi, `ChangeWatcher`dan ajratilgan qabul qilish nuqtalarini tegishli ishchi yadrolarga topshiradi, hisob-kitob bo'limlarini yakunlaydi va haqiqiy klasterdagi GC xavfsiz nuqtalarini ilgari suradi. Har bir ishchi yadrosi o'z mexanizmini yaratadi va chaqiruvchi tomonidan taqdim etilgan ish siklini bajaradi.

Infra core buyurtma berilgan katalog CDC pipeline'i, GC muvofiqlashtiruvi va hisob-kitobni yakunlashni faqat o'ziga tegishli qiladi. Ishchi core'lar yoziladigan biznes holatini umuman birga ulashmaydi. `CdcPipeline` tasdiqlangan o'zgarishlarni ixcham `InvalidationKey` yozuvlariga o'tkazadi. `ChangeWatcher` ularni commit tartibida har bir ishchi core'ning katalog, tashkilot, AutoID va bo'lim bekor qilish qo'llovchilariga yetkazadi. Ishchi core'ning halqa navbati to'lib qolsa, yangilanishlar bitta to'liq bekor qilish amriga birlashtiriladi va tiklanishdan keyin yuboriladi, sessiz yo'qolishsiz. Ichki yagona oqimli yig'ish va `run_topology` bir xil `ChangeWatcher` nuqtalaridan foydalanadi.

Singleton slot jarayon darajasidagi atomar bayroqdir. Bir xil jarayonda ikkinchi instans yaratilsa, `Error::DuplicateInstance` qaytariladi. Bayroq birinchi instans yo'q qilingach chiqariladi. `shutdown()` ish qabul qilishni to'xtatadi va bayroqni chiqaradi. Qoldiq handle'lar hosil bo'lmaydi.

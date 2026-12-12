# anydb

`anydb` — anydb'ning joylashtirilgan dvigatel crate'i: jarayon ichida «bitta Infra/CDC/GC yadrosi + N ta SQL ish yadrosi»ni yig'adi, katalog, ijrochi va TiKV klientini bevosita chaqiradi, PostgreSQL Wire kodlash–dekodlash bosqichidan o'tib ketadi.

U ikki turdagi muammoni hal qiladi:

- ilova yoki test tizimida bitta jarayon ichida haqiqiy ko'p ijarachili SQL dvigatelini ishlatish kerak bo'lib, tarmoq va protokol xarajatlari kiritilmaydi;
- `anydbd` daemon'iga qayta ishlatiladigan ish vaqti poydevori kerak: yadro tanlash, bog'lash, yadrolar orasidagi nosozlikni tarqatish, hisob-kitoblarni jamlash va tartibli to'xtatish — barchasi shu yerda markazlashtirilgan.

## Tez boshlash

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // yana 1 ta Infra yadrosi qo'shiladi, jami 3 ta yadro
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` joriy tredda faqat bitta instans joyiga ega. Takroran yaratish `Error::DuplicateInstance` xatosini qaytaradi; birinchi instans destruktsiyadan keyin qayta yaratilishi mumkin.

## Asosiy turlar

- `AnyDbInstance`: Infra yadrosi va `worker_core_cnt` ta ish yadrosiga ega; yadro tanlash, tartibli CDC nosozlik tarqatish, hisob-kitob va boshqaruv navbatlari uchun javob beradi.
- `SessionHandle`: `!Send` xususiyatli joylashtirilgan SQL tutqichi, joriy reaktor'ga bog'langan. Buyruqlar `anydb_parser -> anydb_plan -> anydb_exec` zanjiri orqali bajariladi; virtual jadvallar `anydb_sysview` tomonidan sintez qilinadi, `EXPLAIN` esa `anydb_gen` tomonidan renderlanadi; ko'p jadvalli JOIN, `WHERE`, agregatsiya, oynali funksiyalar, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, ochiq tranzaksiyalar va kengaytirilgan protokol parametrlarini qo'llab-quvvatlaydi.
- `PgTenantAuth`: `TenantPlane` asosidagi kirish tahlili va ulanishga ruxsat berish tizimi; TLS SNI, `tenant` parametri, `user@tenant` va standart ijarachi tartibida yo'nalish beradi hamda `SYS_CONN_LEASE` orqali ijarachi/ma'lumotlar bazasi/rol uch bosqichda ulanishlar soni chegarasini qo'llaydi.
- `EmbedSqlSession`: `SqlSessionSpi`'ni amalga oshiradi va `pg/server`'ga PG Wire ulanishida bevosita boshqarish imkonini beradi.
- `EmbedReplBackend`: `pg/repl`'dagi `ReplBackend`'ni amalga oshiradi; slotlar va snaphot suv sathi optimistik Percolator tranzaksiyasi orqali atomar compare-and-put bilan boshqariladi, o'zgarishlar oqimi esa bir xil keyspace'dagi CDC'dan keladi.
- `UsageFlushMsg`: `Copy` hisob-kitobi uchun bo'lak; `hio::chan` orqali ish yadrosidan Infra yadrosiga yuboriladi.

## Xususiyatlar nazorati

`pg` xususiyati to'liq SQL ijro zanjiri, Tier-2, matnni to'liq qidirish va bo'limlash imkoniyatlarini yoqadi hamda `sql/*`, `anydb_fts`, `anydb_partition` kabi bog'liqliklarni tortib oladi; `mariadb`, `oracle` va `valkey` hozircha faqat o'z `EngineModuleSpi` deskriptorlarini ro'yxatdan o'tkazadi, SQL stegini kiritmaydi.

Agar faqat PostgreSQL bo'lmagan dvigatel kerak bo'lsa, `--no-default-features --features valkey` (yoki `mariadb`, `oracle`) dan foydalanish mumkin: joylashtirish qatlamida faqat konfiguratsiya, modul deskriptorlari, ish vaqti metrikalari va hisob-kitob bo'laklari oshkor qilinadi, `AnyDbInstance`, `EmbedSqlSession` kabi SQL turlari esa kompilyatsiyaga kiritilmaydi.

## Konfiguratsiya

`AnyDbConfig` keyspace, yadro tanlash, work_mem, TiKV 9 optimallashtirishlari, gRPC siqish, AutoID keshi, TLS, hisob-kitobni yozish va sovuq qatlam uchun joy ajratishni qamrab oladi. `pd_endpoint_li` bo'sh bo'lsa, jarayon ichidagi deterministik mock klaster ishlatiladi; bo'sh bo'lmasa, PD'ga ulanadi, keyspace'ni tahlil qiladi yoki yaratadi, store'larni topadi va haqiqiy TiKV klientini tuzadi.

`tls_mode_explicit` rejim operator tomonidan ochiq belgilanganini qayd etadi: faqat avtomatik aniqlangan rejim sertifikatlar to'liq bo'lganda `allow` darajasiga ko'tariladi, ochiq belgilangan `disabled` esa o'zgarmay qoladi. `auto_create_keyspace` keyspace mavjud bo'lmaganda uni yaratish yoki yaratmaslikni boshqaradi.

Muhim cheklovlar:

- `default_tenant_timeout` faqat `CREATE TENANT` yaratish bosqichi uchun shablon hisoblanadi, standart `0` cheklov yo'qligini anglatadi; ish vaqtida hech qanday umumiy qat'iy vaqt cheklovi mavjud emas.
- Sessiya vaqt cheklovi ijarachi, ma'lumotlar bazasi, rol va sessiya to'rt bosqichidan nolga teng bo'lmagan eng kichik qiymatni oladi; `SET ... = 0` yoki juda katta qiymat ham yuqori darajadagi nolga teng bo'lmagan cheklovdan oshib keta olmaydi.
- `autoid` standart qiymatlari: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` standartda `None`.

## Buyruqlarni bajarish semantikasi

- Bir `SimpleQuery` ko'plab buyruqlarni o'z ichiga olishi mumkin: `execute_simple` parser belgilagan buyruq chegaralari bo'yicha ularni ketma-ket bajaradi, har bir buyruq natijasini qaytaradi va birinchi muvaffaqiyatsiz buyruqda to'xtaydi. Ochiq tranzaksiyadagi muvaffaqiyatsizlik joriy tranzaksiyani rollback qiladi va `Failed` holatiga o'tkazadi. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` joriy tranzaksiya ichida saqlash nuqtalari chuqurligini saqlaydi, tranzaksiya tashqarisida esa `25P01` xatosini qaytaradi; `BEGIN ISOLATION LEVEL ...` so'ralgan izolyatsiya darajasi asosida tranzaksiyani boshlaydi, serializatsiyalangan tranzaksiyalarning yozuv og'ishi commit paytida predikat tekshiruvi orqali rad etilib `40001` xatosi qaytariladi.
- Osilib qolgan Portal birinchi `Execute` paytida barcha satrlarni materiallashtirib keshlaydi; keyingi `Execute` faqat ofset bo'yicha bo'laklaydi va DML'ni qayta ijro etmaydi. Vaqt cheklovi bog'lashdan oldin tekshiriladi.
- Ma'lumotlarni o'zgartiruvchi CTE avval `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` ni bajaradi, qaytarilgan satrlarni `VALUES` munosabatiga materiallashtiradi, so'ng asosiy buyruqni ijro etadi; `RETURNING` bo'lmagan o'zgartiruvchi CTE'lar qo'llab-quvvatlanmaydi. Yashirin tranzaksiyada butun buyruq bir xil tranzaksiya ichida commit qilinadi.
- SQL kursorlari tranzaksiya ichida `DECLARE ... CURSOR FOR` orqali moddiylashtiriladi, `FETCH`/`MOVE` `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` va `BACKWARD` ni qo'llab-quvvatlaydi, `CLOSE` bitta yoki barcha kursorlarni yopadi; commit yoki rollback vaqtida hold qilinmagan kursorlar yopiladi, `WITH HOLD` `0A000` qaytaradi.
- `now()`, `current_timestamp` kabi statement vaqtlari bir statement ichidagi barcha qatorlar va ifodalar orasida bir xil bo'ladi.
- `RETURNING` bo'lmagan DML hali ham haqiqiy ta'sirlangan qatorlar soniga ko'ra `INSERT 0 N`, `UPDATE N`, `DELETE N` hosil qiladi.
- `ON CONFLICT DO UPDATE` konflikt qatoridan kelib chiqib faqat `SET` ustunlarini qoplaydi, `EXCLUDED` va maqsad jadval ustunlari bir vaqtning o'zida ifodalarda qatnashishi mumkin; `anydb.on_conflict_defer_autoid` yoqilganda avval asosiy kalit va unikal indeks konfliktlarini tekshiradi, so'ng AutoID taqsimlaydi, yozish muvaffaqiyatsiz bo'lsa oxirgi taqsimlashni orqaga qaytaradi. Bitta buyruq ichida xuddi shu konflikt maqsadiga ikkinchi marta urilganda `21000` qaytariladi, `DO UPDATE`, `DO SELECT` va `MERGE` har biri PostgreSQL asl matnidagi hintni olib yuradi.

## Tier-2 imkoniyatlari

`SessionHandle` planner oldidan bir guruh kengaytirilgan statementlarni qayta ishlaydi:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` va parametrsiz `SELECT func()` `anydb_plpgsql` tomonidan kompilyatsiya qilinib bajariladi. Hozirgi host faqat boshqaruv oqimi, tayinlash, `RAISE` va ifodalarni bajaradi, funksiya tanasiga joylashtirilgan SQL `0A000` qaytaradi.
- `CREATE TRIGGER` / `DROP TRIGGER` `anydb_trigger` deskriptorlarini ro'yxatdan o'tkazadi, `INSERT`/`UPDATE`/`DELETE` dan oldin/keyin hodisaga ko'ra bir martadan statement darajasidagi `BEFORE`/`AFTER` triggerlarini ishga tushiradi; oddiy so'rovlar va kengaytirilgan so'rov protokoli bir xil trigger yo'lidan o'tadi, qator darajasidagi va transition table triggerlari hali ham bajaruvchi qator oqimini talab qiladi.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` `anydb_partition` katalogini yaratadi, `partition_for(table, key)` mos kelgan fizik bo'limni qaytaradi.
- `to_tsvector(...) @@ to_tsquery(...)` bevosita `anydb_fts` tomonidan baholanadi, parametrlar yuqori darajadagi vergul bo'yicha bo'linadi, satr ichidagi vergullar ajratilmaydi; `LISTEN`/`UNLISTEN`/`NOTIFY` dvigatel ichidagi sessiya tinglash jadvali orqali taqsimlanadi, `take_notification_li()` yetkazib berishni oladi. `NOTIFY` faqat tranzaksiya commit bo'lganda yetkaziladi, rollback yoki statement muvaffaqiyatsiz bo'lsa vaqtincha saqlangan elementlar tashlab yuboriladi. `rls_visible(table, cmd, ...)` qator ko'rinishini `RlsPolicy`/`RlsPlan` yordamida aniqlaydi.

## Topologiya va to'xtatish

`new()` `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` orqali yadro tanlaydi; `pin_cpu_li` bo'sh bo'lmaganda `Placement::PinList` ishlatiladi. Cheklangan konteyner CPU bog'lashni rad etganda tanlangan yadro saqlanadi va bir marta aniq ogohlantirish qayd etiladi.

`run_topology()` haqiqiy `N + 1` ta bog'langan oqimni ishga tushirish uchun `hio::run_each` dan foydalanadi: har bir oqim ichida `pin_verify` chaqiriladi, Infra yadro har bir ishchi yadroning `CoreState` holatini to'playdi, `ChangeWatcher` ajratib chiqargan qabul qilish endpointlarini tegishli ishchi yadroga beradi, hisob-kitob bo'laklarini siqadi va haqiqiy klasterda GC xavfsizlik nuqtalarini ilgari suradi. Ishchi yadrolar alohida dvigatel yaratadi va chaqiruvchi taqdim etgan ish tsiklini ishga tushiradi.

Infra yadro tartiblangan catalog CDC quvuri, GC muvofiqlashtirish va hisob-kitob siqishni eksklyuziv boshqaradi; ishchi yadrolar o'rtasida yoziladigan biznes holati bo'linmaydi. `CdcPipeline` commit qilingan o'zgarishlarni ixcham `InvalidationKey`ga proyeksiya qiladi, `ChangeWatcher` commit tartibida har bir ishchi yadroning catalog, tenant, AutoID va partition invalidation ishlov beruvchilariga yetkazadi; ishchi yadro halqasimon navbati to'lganda bitta to'liq invalidatsiyaga birlashtiriladi, tiklangandan keyin yana yetkaziladi, paketlar jimgina yo'qolmaydi. Embedded bir oqimli yig'ish va `run_topology` bir xil `ChangeWatcher` endpointlaridan foydalanadi.

Yagona nusxa sloti jarayon darajasidagi atomik belgidir: xuddi shu jarayondagi ikkinchi nusxa `Error::DuplicateInstance` qaytaradi, birinchi nusxa yo'q qilingandan keyin bo'shatiladi. `shutdown()` ish qabul qilishni to'xtatadi va ushbu belgini bo'shatadi; qoldiq handle qolmaydi.

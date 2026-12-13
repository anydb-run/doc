# anydb_pg_server

anydb'ning PostgreSQL 19 sessiya holat mashinasi: autentifikatsiya orqali kirish, SQL va replikatsiya protokollarini taqsimlash, beshta turdagi vaqt tugashi, befaol ulanishlarni to'xtatib turish.

## Qanday muammoni hal qiladi

`pg/net` faqat baytlarni yuborish-qabul qilish va TLS qo'l siqishini ta'minlaydi, dvigatel esa faqat SQL hamda replikatsiya interfeyslarini taqdim etadi; ular orasida hali protokoldagi holat mashinasi yetishmaydi. Ushbu crate aynan shu qatlamni to'ldiradi: u `StartupMessage`'ni kirish so'roviga tahlil qiladi, tenant orqali yo'nalish orqali SCRAM-SHA-256 autentifikatsiyasini yakunlaydi, keyingi xabarlarni esa sintaksisiga ko'ra `SqlSessionSpi` yoki `ReplHandlerSpi`'ga taqsimlaydi.

Sessiya doimo ulanishni qabul qilgan `hio` yadrosida qoladi. Ishlash vaqtida yadro o'rtasidagi qulf, atomik hisob yoki umumiy sessiya holati mavjud emas; befaol ulanishlar hatto vazifa va taymerlarni ham saqlab qolmaydi.

## Arxitektura

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> tenant, ma'lumotlar bazasi va rollar metama'lumotlari
      |
      +-- SqlSessionSpi      oddiy so'rovlar, kengaytirilgan so'rovlar, bajarish va rollback
      +-- ReplHandlerSpi     replication=database buyruqlari va CopyBoth oqimi
```

`Server<S, R, A>` uchta SPI umumlashtirishini qabul qiladi: `S` SQL'ni bajaradi, `R` replikatsiyani qayta ishlaydi, `A` esa kirish metama'lumotlarini tahlil qilib, ulanish kvotasini tekshiradi. Bundan tashqari, `SessionOpenSpi` muvaffaqiyatli autentifikatsiyadan keyin `S` va `R` instanslarini yaratadi.

`Server::stat()` ushbu yadroga oid `ServerStat`'ni qaytaradi; unda `active()` ro'yxatga olingan sessiyalar sonini, `idle()` esa to'xtatib turilgan ulanishlar sonini bildiradi. Ikkalasi ham `Cell` hisoblagichlari bo'lib, bitta reaktor'dagi boshqaruv tomoni ularni bevosita o'qiy oladi.

## Muhtaram o'chirish

`stop` belgisi qabul qilinsa, qabul qiluvchi vazifa chiqib ketadi, `Server::run` esa quyidagilarni ketma-ket bajaradi:

1. befaol ulanishlar jadvalidan har bir ulanishni olib, `FATAL 57P01` (`terminating connection due to administrator command`) xabarini yuboradi, keyin ulanishni yopib, slot'ni ozod qiladi;
2. `ServerCfg::shutdown_grace` (standart 30 soniya) davomida faol sessiyalar ishini tugatishini kutadi;
3. vaqt tugagach, hali ham ro'yxatda qolgan sessiyalar uchun `CancelRegistry::abort_all`'ni chaqirib, bajaruvchilarga rollback qilishni buyuradi;
4. sessiyalar ikki frame orasida kutayotganda ham bekor qilish signallarini kuzatadi, shu sababli o'chirish yoki bekor qilish o'qishni uyg'otib, avval rollback qilishni ta'minlaydi; hali ham to'sib qolgan sessiyalar esa vazifa handler' orqali bekor qilinadi, bu o'chirishning cheksiz kutib qolishiga yo'l qo'ymaydi.

## Ishlatish

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Har bir yadroda bir marta tuziladi; CancelCfg ixtiyoriy bo'lib, yadro o'rtasidagi CancelRequest'lar uchun ishlatiladi.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_tenant: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // listener'ni chaqiruvchi tomon net orqali konfigurasiya qilib bog'laydi; examples va integratsion testlarga qarang.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` `Disabled` holatini "sertifikat siz, `SSLRequest`'ga `N` javobi" holatiga aylantiradi, `Require` holatida esa rad etishni boshlang'ich paket bosqichigacha kechiktiradi; shu tariqa mijozga bevosita uzilish o'rniga `28000` xatosi qaytarilishi mumkin.

## Ishga tushirish va kirish

`StartupMessage` `user`, `database`, `options`, `tenant` va `replication=database` parametrlarini qo'llab-quvvatlaydi.

Asosiy versiya 3 bo'lishi shart; ikkilamchi versiya 3.2'dan yuqori bo'lsa, 3.2'ga qaytariladi va avval `NegotiateProtocolVersion` yuboriladi. `_pq_.` bilan boshlanadigan noma'lum boshlang'ich parametrlar ham shu xabar orqali qaytariladi, mijoz esa shu asosda qaysi protokol kengaytmalari qabul qilinmaganini aniqlaydi.

Tenant manbasi ustunlik tartibida tahlil qilinadi:

1. TLS SNI'dagi `<tenant>.domain`;
2. `options -c tenant=...` yoki `-c anydb.tenant=...`;
3. kompozit rol nomi `<role>@<tenant>`;
4. bitta tenant'li yoki ichiga joylashtirilgan deployment konfigurasiyasidagi standart tenant.

`EngineAuthSpi` `(tenant_id, name)` asosida tenant izolyatsiyasiga ega rol, ma'lumotlar bazasi va vaqt tugashi chegaralarini qaytaradi; keyin `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` tekshiriladi, me'yordan oshsa `53300` qaytariladi.

Autentifikatsiya doimo SCRAM-SHA-256'dan foydalanadi, tekshirish subyekti esa rolning `TenantRole.credential`'idan olinadi. Rolning `rolvaliduntil` (`TenantRole.valid_until_us`) muddati tugagan bo'lsa, u ham `28P01` bilan rad etiladi; mijoz bu holatdan parol xatosi bilan ma'lumotnomaning muddati tugaganini ajrata olmaydi. Muvaffaqiyatli tugagach, PG 19 tartibida `server_version=19.0`, `server_version_num=190000`, kodlash, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` va `is_superuser` yuboriladi, keyin `BackendKeyData` va birinchi `ReadyForQuery` yuboriladi.

`SessionIdentity` autentifikatsiya paytida bir marta yoziladi va faol hamda to'xtatib turilgan sessiyalar o'rtasida `Rc<SessionIdentity>` sifatida ulashiladi; undagi ma'lumotlar bazasi nomi oddiy nom bo'lib, katalogdagi `pg_database.datname`'ga mos keladi.

## So'rov protokoli

Oddiy so'rovlar yuqori darajadagi nuqta vergul bo'yicha ajratiladi; ajratishda `anydb_parser` leksik analizatori ishlatiladi, shu sababli tirnoqlar, dollarli havolalar, izohlar va qochirilgan satrlardagi nuqta vergullar noto'g'ri ajratilmaydi. Bitta buyruqda xato yuz bersa, keyingi buyruqlar bajarilmaydi.

Kengaytirilgan so'rovlar `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` va `Sync`'ni qo'llab-quvvatlaydi. Xatodan keyin `Sync` gacha bo'lgan xabarlarga e'tibor berilmaydi; `Execute` `max_row` chegarasiga yetganda `PortalSuspended` qaytariladi.

`SET TRANSACTION SNAPSHOT '<id>'` tranzaksiya bloki tashqarisida `25001` qaytaradi, tranzaksiya ichida esa butun klaster snapshot'ini bog'lashni bajaruvchiga topshiradi.

## Replikatsiyani taqsimlash

`replication=database` ulanish butunlay nusxalash qatlamiga topshirilmaydi. Har bir oddiy so'rov fragmenti avval nusxalash buyrug'i ekanligi tekshiriladi: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` kabi buyruqlar `ReplHandlerSpi` ga o'tadi, qolganlari esa SQL bo'lib qoladi. Bitta ulanish ketma-ket `BEGIN`, `COPY ... TO STDOUT` va `START_REPLICATION` ni bajarishi mumkin; bu PG 19 ning `CreateSubscription` va tablesync moslashuvi uchun xizmat qiladi.

`START_REPLICATION` qaytaradigan oqim `CopyBothResponse`, `CopyData`, `CopyDone` va `CommandComplete` formatlarida kodlanadi, bir vaqtda obunachidan keladigan `StandbyStatusUpdate` ham o'qiladi.

## Muddat o'tishi

Besh GUC ham `EffectiveTimeout::resolve(session, tenant, database, role)` orqali hisoblanadi; har bir qatlam nol bo'lmagan eng kichik qiymatni oladi. `0` faqat shu qatlamda sozlamamaganini bildiradi va yuqori qatlamdagi yuqori chegarani o'chira olmaydi; global ish vaqti bo'yicha qat'iy yuqori chek mavjud emas.

| GUC | SQLSTATE | Daraja |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, faqat amaliy qulf kutish davomida vaqt o'lchaydi; statement bilan bir vaqtda muddati tugasa, ustuvor bo'ladi |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Muddat o'tishi, bekor qilish va uzilishlar avval `AbortToken` ni ishga tushiradi, so'ng `abort_and_rollback()` chaqiriladi va pessimistik qulflar hamda commit qilinmagan tranzaksiyalar ozod qilinadi.

Tenant, ma'lumotlar bazasi va rol uchun yuqori chegaralar tizimga kirishda o'zgartirilmaydigan `SessionIdentity` ga yoziladi; har bir `SET` dan keyin bu chegaralar asosida qiymatlar qayta hisoblanadi. Tasdiqlangan ulanish keyinchalik pasaytirilgan metama'lumot chegaralarini sezishi uchun qayta tizimga kirishi kerak.

Seans shuningdek `anydb.on_conflict_defer_autoid` ni (standartda `on`) namoyish etadi; unga `SET`, `SHOW`, `RESET` orqali to'g'ridan-to'g'ri javob beriladi.

## Bo'sh ulanishlar

Seans `ReadyForQuery('I')` holatida bo'lib, o'qish-yozish buferlari bo'sh bo'lsa, degidratatsiyaga o'tadi:

- socket va ixcham `PgIdleSession` `anydb_net::IdleConnPool` ga joylashtiriladi; bu tuzilma 112 baytdan oshmaydi, tasdiqlash ma'lumotlari `Rc<SessionIdentity>` orqali ulashiladi, identifikatsiya nusxalanmaydi;
- Joylashtirilgan ulanish bajaruvchi vazifalari, taymerlar yoki faol bekor qilish ro'yxatlarini saqlab qolmaydi; faqat `IdleCancel` da bekor qilish manbai va doimiy uzunlikdagi kalit saqlanadi;
- `GucDelta` va `PrepTable` `Box` orqali zarurat bo'lganda ushlab turiladi; chuqur uyqu holatida ular `DehydratedOverlay` ga serializatsiya qilinadi, tiklanishda qayta dekodlanadi;
- Har soniyada bir marta `idle_session_timeout` bo'yicha yengil skanerlash bajariladi; mos kelsa ulanish qayta olinadi va `FATAL 57P05` yuboriladi;
- Ulanish yana o'qishga tayyor bo'lganda bo'sh ulanishlar to'plamidan qayta olinadi, bajaruvchi qayta ochiladi, GUC lar va nomlangan tayyorlangan statementlar tiklanadi, so'ng xabarlarni qayta ishlash davom ettiriladi. Qayta olish va yopish yo'llari tinglovchining `StreamCfg` dan foydalanadi va standart sozlamalarga qaytmaydi.

Mahalliy socket uchun joylashtirish yo'li mavjud emas, shu sababli `ServerCfg.idle_park` unga nisbatan avtomatik o'chiriladi va seans faol holatda qoladi.

## Bekor qilish

Faol ulanish `CancelRegistry` da kalitning doimiy uzunlikdagi MAC qiymatini saqlaydi. 3.0 protocolida 4 baytli kalit, 3.2 protocolida undan hosil qilingan 16 baytli kalit ishlatiladi; tekshiruvlarning barchasi doimiy vaqtda bajariladi.

Bo'sh ulanish `CancelRegistry` elementini saqlab qolmaydi, faqat bekor qilish manbai va doimiy uzunlikdagi kalitni o'z ichiga olgan joylashtirilgan elementni saqlaydi: `CancelRequest` kelganda `pid`, `conn_epoch` va protokol versiyasi asosida kalit qayta hosil qilinib taqqoslanadi. Bekor qilish `CancelHub` orqali ulanish tegishli yadrosiga yetkaziladi va kutayotgan statement uyg'otiladi; joylashtirilgan ulanish keyingi skanerlashda `57014` ni qabul qiladi va yopiladi.

## Uzatish xavfsizligi

- `Disabled`: sertifikat yo'q, `SSLRequest` ga `N` javobi qaytariladi va shifrlanmagan ma'lumotlar qabul qilinadi.
- `Allow`: bir xil tinglovchi shifrlanmagan ma'lumotlar va TLS'ni bir vaqtda qabul qiladi; PG 17 ning to'g'ridan-to'g'ri TLS'da `0x16` bilan boshlanishini hamda yadro TLS offloading'ini qo'llab-quvvatlaydi.
- `Require`: shifrlanmagan ulanish `28000` qaytaradi; tenant uchun `require_tls` ham `28000` qaytaradi.

SNI uzatish integratsiyasi tomonidan `serve_conn` paytida o'tkaziladi. `pg/net` ning joriy tinglovchisi SNI'ni namoyish etmaydi; ishlab chiqarish kirish nuqtaalari yo'nalishni belgilash uchun standart tenant yoki `options`/murakkab rol nomidan foydalanadi; testlarda esa SNI to'g'ridan-to'g'ri o'tkazilib, ustuvorlikni qoplaydi.

## Testlar

Integratsion testlarda haqiqiy loopback TCP va TLS ulanishlari ishlatiladi hamda uchta SPI uchun taqlidiy bajaruvchilar amalga oshiriladi:

- ishga tushirish, parametrlar to'qini, `user@tenant`, `options`, SNI, SCRAM va `28P01`;
- ko'p statements xatoga duch kelganda to'xtashi, `ErrorResponse` maydonlarining to'liq yuborilishi, kengaytirilgan so'rovning `'E'` holati va `Sync` orqali tiklanishi, `PortalSuspended`;
- `replication=database` holatida bir ulanishda SQL va nusxalash buyruqlarini aralashtirish;
- besh muddat o'tishi, tenant yuqori chegaralari va nol qiymatdan o'tkazib yuborish, FATAL orqali yopish;
- `CancelRequest` uchun faol va joylashtirilgan ikkita yo'l, noto'g'ri kalit, 3.0 va 3.2;
- `IdleTcpSet` da joylashtirish/qayta olish, GUC va tayyorlangan statementlar tiklash, chuqur uyqu sahifasini serializatsiya qilish;
- TLS'ga o'tish, to'g'ridan-to'g'ri TLS va `Disabled` holatida `N` javobi.

Ishga tushirish:

```text
cargo nextest run -p anydb_pg_server
```

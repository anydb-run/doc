# anydb_pg_net

anydb tarmogʻa kirish qatlami: har bir hio ishchi yadrosi mustaqil ravishda TCP va Unix domen soketlarini kuzatadi, PostgreSQL ishga tushirish muzokarasini va TLS yangilashini yakunlaydi, qayta ishlatiladigan kadrlangan oqimlarni, yadroaro bekor qilish yoʻnaltirishini va yumshoq oʻchirishni taʻminlaydi.

[hio](https://atomgit.com/net3/hio) asosida qurilgan yadro runtimeʻi; issiq yoʻllarda potoklar orasida holat almashinmaydi. Oʻchirish signal kuzatuvlari va nolgʻichirish bekor qilingan broadcast orqali boshqariladi—davrli polling mavjud emas.

## Imkoniyatlar

- Har bir yadro `bind_reused` orqali bir xil TCP manzilini kuzatadi; kernel ulanishlarni yadro uchun alohida navbatlarga taqsimlaydi. Ushbu interfeys shuningdek, `/tmp/.s.PGSQL.<port>` shaklidagi mahalliy soketlarni ham qoʻllab-quvvatlaydi.
- Ishga tushirish paketi katta versiyasi 3 boʻlgan istalgan kichik versiyani qabul qiladi; 3.2 dan yuqori kichik versiyalar fallback uchun serverga havola etiladi va u `NegotiateProtocolVersion` yuboradi. Transport qatlami oldin rad etishni amalga oshirmaydi.
- `SSLRequest` joyida [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) ga oʻtkaziladi; ulanishlar yadro uchun `NetCore::shared_pool()` buffer jamoasidan foydalanadi.
- Birinchi bayt `0x16` boʻlsa, toʻgʻridan-toʻgʻri TLS (`sslnegotiation=direct`) amalga oshiriladi: avval koʻrish orqali baytlar kernel qabul navbatida saqlanadi; TLS qatlami ClientHello ni oldinga qoʻshish yoki `SSLRequest` ni kutishsiz toʻgʻridan-toʻgʻri oʻqiydi.
- `hio` ning `tls` xususiyati yoqilgan boʻlsa, trafik kTLS orqali oʻtadi: qoʻl mushtalash tugaganidan soʻng, trafik kalitlari kernelga havola etiladi va foydalanuvchi fazodagi TLS holati nolga oʻtkaziladi; kernel record chegaralarida (hamkor `close_notify`) hisobot beradigan `-EIO` toza EOF ga normallashtiriladi.
- `NetCfg::tls_mode` `Disabled`, `Allow` va `Require` variantlarini taklif etadi: sertifikat sozlanmagan boʻlsa, `Allow` `Disabled` ga pasayadi, bu nolsertifikatli ishga tushirishni imkoniyat beradi; `Require` esa matn `StartupMessage` uchun SQLSTATE `28000` qaytaradi.
- TLS sertifikatlari `TlsAcceptorSlot` orqali yadro har biri uchun issiq almashtiriladi; SIGHUP faylni qayta oʻqishni ishga tushiradi, jarayondagi qoʻl mushtalashlar esa eski sertifikat bilan davom etadi.
- `PgStream` buffer jamoasidan faqat birinchi oʻqishda 4 KiB blokni qarzga oladi; oddiy kadrlar nusxalanmaydi. Faol emaspasida oʻqish/yozish bufferlari ushlamab qolmaydi; faol emaspasini kutilish faqat `AsyncReadable::readable()` ni oʻrab oladi, timeout esa jarayondagi `io.read` ni bekor qilmaydi.
- Matn ham, kTLS ulanishlari ham `into_idle` orqali `IdleState` ga quritib `hio::idle::IdleTcpSet` da park qilinadi; `from_idle` keyingi oʻqishlarni qayta boshlaydi va bufferlangan baytlar qolgan boʻlsa `WouldBlock` qaytaradi. Birinchi matn oʻqish `recv_managed()` orqali amalga oshiriladi.
- `CancelHub` `CancelReq` soʻrovlarini `pid % core_cnt` orqali sessiya yadrosiga yoʻnaltiradi; `CancelRegistry` faqat 16 baytli kalitlangan MAC saqlaydi, `derive_cancel_secret` esa `pid`, ulanish avlodi va protokol versiyasidan holatsiz kalitlarni keltirib chiqaradi.
- `Shutdown` `watch_shutdown_with` va `hio::chan` yopish xabarnomasi orqali oʻygʻiziladi; `wait()` hech qanday soʻrov intervalidan foydalanmaydi.
- Mijoz `connect_tcp` (Happy Eyeballs v2) va `connect_uds` qoʻngʻiroqlarini birlashtiradi; `PgReplClient` tashqi mantiqiy replikatsiya ulanishlarini taʼminlaydi.

## Ishlatish

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Startup paketidan keyin har bir protokol kadrini qaytaradi.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Oʻqilishlar kutilayotgan boʻlmasa, kechikishli ACK dan qochish uchun darhol qayta yozib yuboradi.
    if conn.stream.buffered_in() == 0 {
      conn.flush().await?;
    }
  }
  conn.flush().await
}

#[hio::main]
async fn main() -> io::Result<()> {
  let listener = Listener::bind_tcp(
    current_net_core(),
    (Ipv4Addr::LOCALHOST, 5432),
    NetCfg::default(),
  )?;
  let stop = Shutdown::new();
  let _ = stop.arm();
  listener.serve(stop, async |conn| echo(conn).await).await?;
  Ok(())
}
```

Koʻp yadroli runtime uchun `#[hio::main(core_cnt = 2, mode = "each")]` dan foydalaning; har bir yadro manzilni ulashish uchun bir xil bind logikasini bajaradi. Toʻliq misol uchun `examples/echo.rs` ga qarang.

## API

### Tinglash

- `Listener::bind_tcp`: TCP ni `bind_reused` orqali bogʻlaydi; bir nechta yadro bir xil manzilni bogʻlay oladi.
- `Listener::bind_uds`: Unix domen soketini bogʻlaydi; `uds_path(port)` PostgreSQL standart yoʻlini qaytaradi.
- `Listener::accept`: ulanishni qabul qiladi va kerak boʻlsa `SSLRequest`/TLS muzokaralari toʻliq amalga oshiriladi, `Incoming::Conn` yoki `Incoming::Cancel` qaytariladi.
- `Listener::serve`: har bir sessiyani toʻgʻridan-toʻgʻri boshqaradi; bir vaqtdagi sessiyalar `anydb_net::CoreServer` ga bir xil tarzda taqsimlanadi.
- `NetCfg`: kadr kanallarini, TLS, `TlsMode`, bekor qilish yoʻnalishini, startup vaqt cheklashini va `TCP_NODELAY` ni sozlaydi (standart holida yoqilgan); `tcp_defer_accept`, `keep_alive` va `tcp_user_timeout` mos ravishda `TCP_DEFER_ACCEPT`, `TCP_KEEP*` va `TCP_USER_TIMEOUT` ga mos keladi, barchasi standart holida oʻchirilgan—backend biror imkoniyatni qoʻllab-quvvatlamasa, accept jarayonini toʻshtirmay debug jurnali yoziladi; `effective_tls_mode` amaldagi ijro siyosatini hisobot qiladi.
- Listenler `SO_RCVBUF`/`SO_SNDBUF` ni oʻrnatmaydi; qabul qilish va yuborish buferlari yadroning avtomatik sozlashiga qoldiriladi.

### Sessiyalar

- `Conn::read_startup`: boshlangʻich paketni oʻqiydi.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: turlangan kadr I/O.
- `PgStream::buffered_in`: buferlangan, lekin hali isteʻmol qilinmagan soʻrov baytlari soni.
- `PgStream::pending_out`: chiqarishni kutayotgan javob baytlari soni.
- `Conn::into_idle` / `Conn::from_idle`: bemol ulanishlarning holatini ajratib olish va tiklash; `PgStream::into_idle` yuborish yoki qabul qilish buferlari hali mavjud boʻlsa `Error::IdleWouldBlock` qaytaradi.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: ochiq, aralash va majburiy TLS; `Require` ochiq boshlangʻich soʻrovni rad etadi va `28000` ga xaritalanadi.
- `TlsSource::pem` / `der`: sertifikat manbasi; PEM fayllarini yoki ish vaqtida generatsiya qilingan DER ni qoʻllab-quvvatlaydi.
- `TlsAcceptorSlot::new` / `with_pool`: ushbu yadro uchun acceptor yaratish va bufer pulini umumiy ishlash.
- `TlsAcceptorSlot::reload` / `install`: sertifikatchi yangilash yoki almashtirish.
- `TlsAcceptorSlot::arm_reload`: SIGHUP da avtomatik issiq almashtirish.

### Bekor qilish va toʻxtatish

- `CancelReq`: pid, kalit uzunligi va 256 baytlik kalit buferini oʻz ichida tashiydigan oʻlchami oʻzgarmas POD; `new` 4 dan 256 gacha baytlarni tekshiradi, `secret_slice` toʻgʻri prefixni qaytaradi.
- `CancelHub::new`: har bir yadro uchun qulfisiz axborot qutisini yaratadi.
- `CancelHub::pid_for` / `owner_of` / `route`: pid boʻyicha toʻliq `CancelReq` ni ajratib olish, topish va yoʻnaltirish; `route_u32` eski nol-kalit chaqiruvlari bilan mos keladi.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: ushbu yadroda sessiyani doimiy vaqtli tekshirish orqali roʻyxatga olish; yozuvlar faqat 16 baytlik MAC saqlaydi; `register_u32` eski chaqiruvlar bilan mos keladi.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: `pid`, `conn_epoch` va protokol versiyasidan holisiz `CancelKey` hosil qilish; bemol sessiyalar kalitlarni saqlashni talab qilmaydi.
- `is_ktls_close_notify`: kTLS rekord chegalarida `EIO` ni aniqlash.
- `serve_cancel`: sessiya joylashgan yadroda bekor qilish soʻrovlari isteʻmol qilish; tekshirish xatolari `AbortToken` ni faollantirmaydi.
- `Shutdown`: umumiy SIGINT/SIGTERM latch va toʻxtatish keng tarqatmasining nusxasini olish; `wait` hodisaga asoslanib bloklaydi, `trigger` qoʻlda boshlaydi.

### Mijoz

- `connect_tcp`: Happy Eyeballs v2; avval dual-stack uchun nomni hal qiladi, soʻng ulanishlarni almashinib ulaydi.
- `connect_uds`: lokal soketga ulanish.
- `dial`: `Endpoint` asosida bir xil tanlov qilish.
- `ReplCfg`, `PgReplClient`: `replication=database` bilan boshlanadi, SCRAM-SHA-256 autentifikatsiyasi, ixtiyoriy foydalanuvchi makonidagi TLS (kalitni ajratib olishsiz); `start_replication` `START_REPLICATION` buyrug'ini yuboradi va `CopyBothResponse` gacha iste'mol qiladi, so'ngra `XLogData`, `PrimaryKeepalive` va `StandbyStatusUpdate` almashinuvini amalga oshiradi; `stream_mut` boshqa replikatsiya buyruqlariga xuddi shu ramka kanalidan qayta foydalanish imkonini beradi.

## Dizaynning asosiy jihatlari

O'qish buferlari `BufPool` dan ijaraga olinadi: birinchi blok 4 KiB hajmida doimiy bo'lib, ramka bir yoki ikki o'qish ichida kelib tushganda, u har bir ramka uchun nusxalashsiz bevosita olinadi. 64 KiB buferlar jamg'armasi chegarasidan oshadigan ramkalar dastlabki buferga o'tadi, uning sig'imi joriy hajmga qarab ikki baravar oshadi va o'qishlar amortizatsiyalangan O(n) vaqtni oladi; to'liq iste'moldan keyin 4 ta o'qish blokidan oshadigan buferlar qaytariladi. Yozish buferlari yozib tashlanganidan keyin darhol qaytariladi, befaol ulanishlar esa foydalanuvchi makonidagi buferlarni saqlamaydi.

Yozishlar ramka bo'yicha to'plamlanadi. To'plam birinchi segmentning sig'imidan oshganda, birinchi segmentni butunlay kattaroq buferga nusxalash o'rniga ikkinchi segment ochiladi; yozib tashlash jarayoni `hio_buf::IoPair` orqali har ikkala segmentni bitta `writev` ga topshiradi, shu sababli pipelined javoblar odatda bitta tizim chaqiruvi bilan yakunlanadi.

TLS sozlamalari rustls tomonidan `Arc` orqasida saqlanadi — bu paketdagi yagona umumiy chegaradir; ulanish o'rnatilgach, har bir yadro faqat `Rc<TlsAcceptor>` va `Rc<BufPool>` ni saqlab qoladi.

Bekor qilish so'rovlari istalgan yadroga tushishi mumkin; `CancelHub` faqat pid asosida qabulxonalardan birini tanlaydi, hech qanday qulf kiritmaydi. Maqsadli yadro 16 baytli MAC yoki kelib chiqqan kalitni doimiy vaqtda taqqoslash orqali tekshiradi, faqat tekshiruvdan keyin shu yadroning `AbortSource` sessiyani xabardor qiladi.

Bevosita TLS `MSG_PEEK` dan foydalanib, qabul qilish navbatini iste'mol qilmasdan bitta baytni tekshiradi; almashtirishlar, autentifikatsiya va replikatsiya ramkalari barchasi xuddi shu `PgStream` va yadroga xos buferlar jamg'armasidan qayta foydalanadi.

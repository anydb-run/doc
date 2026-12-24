# anydb_pg_net

anydb tarmoqga ulanish qatlami: har bir hio ish yadrosi TCP va Unix soha soketlarini mustaqil ravishda kuzatadi, PostgreSQL qoʻshni kelishuvi va TLS yangilanishini amalga oshiradi, shuningdek qayta ishlatiladigan freymlangan oqimlar, yadrolararo bekor qilish marshrutlashi va nozik yopish imkoniyatlarini taqdim etadi.

[hio](https://atomgit.com/net3/hio) asosidagi yagona yadro runtime; issiq yoʻlda threadlar orasida hech qanday holat ulashilmaydi. Yopish signal kuzatish va nol buffer yopish broadcast orqali boshqariladi — davriy polling talab qilinmaydi.

## Imkoniyatlar

- Har bir yadro `bind_reused` orqali bir xil TCP manzilni kuzatadi; yadro (kernel) ulanishlarni har bir yadro navbatiga yuboradi. Bir xil interfeys `/tmp/.s.PGSQL.<port>` koʻrinishidagi mahalliy soketlarni ham qoʻllaydi.
- Qoʻshni paketi asosiy versiya 3 ning istalgan qoʻshimcha versiyasini qabul qiladi; 3.2 dan yuqori qoʻshimcha versiyalar server tashabbusiga qoldiriladi, server `NegotiateProtocolVersion` yuboradi. Transport qatlami oldindan rad etmaydi.
- `SSLRequest` joyida [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) ga yangilanadi; ulanishlar har bir yadro `NetCore::shared_pool()` buffer havuzini ulashadi.
- Birinchi bayt `0x16` boʻlsa, bu toʻgʻridan-toʻgʻri TLS (`sslnegotiation=direct`): avval koʻrish (peek) qilinadi, shu baytlar yadro qabul navbatida qoldiriladi; TLS qatlami ClientHello ni old qismini yigʻmasdan va `SSLRequest` ni kutmasdan toʻgʻridan-toʻgʻri oʻqiydi.
- `hio` ning `tls` xususiyati yoqilgach, trafik kTLS orqali oʻtadi: qoʻllashmaslik (handshake) yakunlanganda trafik kalitlari yadroga topshiriladi va foydalanuvchi makoni TLS holati nolga qaytariladi; yadro yozuv chegaralarida (qarama-qarshi tomon `close_notify`) hisobot bergan `-EIO` toza EOF ga normallashtiriladi.
- `NetCfg::tls_mode` `Disabled`, `Allow` va `Require` ni taqdim etadi: sertifikat sozlanmagan holda `Allow` `Disabled` ga pasayadi, shu orqali nol sertifikati bilan ishga tushirish qoʻllaydi; oddiy matn `StartupMessage` uchun `Require` SQLSTATE `28000` qaytaradi.
- TLS sertifikatlari `TlsAcceptorSlot` orqali yadro boʻyicha issiq almashtiriladi; SIGHUP faylni qayta oʻqishni faollashtiradi, jarayondagi TLS qoʻllashmalari esa eski sertifikatdan foydalanishni davom ettiradi.
- `PgStream` faqat birinchi oʻqishda buffer havuzidan 4 KiB blok ijaraga oladi; oddiy freymlar nusxalanmaydi. Boʻsh holatda hech qanday oʻqish-yozish bufferi ushlab turilmaydi; boʻsh kutish faqat `AsyncReadable::readable()` ni oʻrab oladi, muddat oʻtishi jarayondagi `io.read` ni bekor qilmaydi.
- Oddiy matn va kTLS ulanishlari ikkalasi ham `into_idle` orqali `IdleState` ga qisqartiriladi va `hio::idle::IdleTcpSet` da turib qoladi; `from_idle` keyingi oʻqishlarni tiklaydi va bufferni baytlar hali qolgan boʻlsa `WouldBlock` qaytaradi. Birinchi oddiy matn oʻqishi `recv_managed()` orqali oʻtadi.
- `CancelHub` `CancelReq` ni `pid % core_cnt` orqali sessiya yadrosiga marshrutlaydi; `CancelRegistry` faqat 16 bayt kalitli MAC saqlaydi, `derive_cancel_secret` esa `pid`, ulanish avlodi va protokol versiyasidan holatsiz ravishda kalitni hosil qiladi.
- `Shutdown` `watch_shutdown_with` va `hio::chan` yopish broadcast orqali uygʻotiladi; `wait()` polling oraliqlaridan foydalanmaydi.
- Mijozlar `connect_tcp` (Happy Eyeballs v2) va `connect_uds` qoʻngʻiroq logikasini birlashtiradi; `PgReplClient` chiqish maʼnosiy replikatsiya ulanishlarini taqdim etadi.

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
    // Oʻqishni kutayotgan maʼlumot boʻlmaganda darhol javob yozish, kechikishli tasdiqlardan saqlanish.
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

Koʻp yadroli runtime uchun `#[hio::main(core_cnt = 2, mode = "each")]` dan foydalaning; har bir yadro manzilni ulashish uchun bir xil bogʻlash logikasini bajaradi. Toʻliq misol uchun `examples/echo.rs` ni koʻring.

## API

### Tinglash

- `Listener::bind_tcp`: `bind_reused` orqali TCP ni bogʻlash; bir nechta yadro bir xil manzilni bogʻlashi mumkin.
- `Listener::bind_uds`: Unix soha soketini bogʻlash; `uds_path(port)` PostgreSQL standart yoʻlini hosil qiladi.
- `Listener::accept`: ulanishni qabul qiladi va kerak boʻlsa `SSLRequest`/TLS muzokaralari toʻliq amalga oshiriladi, `Incoming::Conn` yoki `Incoming::Cancel` qaytariladi.
- `Listener::serve`: sessiyalarni ketma-ket boshqaradi; parallel sessiyalar birlashtirilgan holda `anydb_net::CoreServer` ga yoʻnantiriladi.
- `NetCfg`: freym kanali, TLS, `TlsMode`, bekor qilish marshrutlashi, qoʻshni timeout va `TCP_NODELAY` (standart holida yoqilgan) sozlash; `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout` mos ravishda `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT` ga toʻgʻri keladi, hamma standart holida oʻchiq — backend biror opsiyani qoʻllamasa, faqat debug jurnali yoziladi va ulanish qabul qilish toʻxtatilmaydi; `effective_tls_mode` amalda qoʻllanilayotgan siyosatni hisobot qiladi.
- Kuzatuvchilar `SO_RCVBUF`/`SO_SNDBUF` ni sozlamaydi; qabul va yuborish bufferlari yadro avtomatik sozlashiga qoldiriladi.

### Sessiyalar

- `Conn::read_startup`: qoʻshni maʼlumot paketini oʻqish.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tipga ega freym I/O.
- `PgStream::buffered_in`: bufferlangan, ammo hali boshqarilmagan soʻrov baytlari soni.
- `PgStream::pending_out`: flush kutilayotgan javob baytlari soni.
- `Conn::into_idle` / `Conn::from_idle`: boʻsh ulanish holatini ajratib olish va tiklash; yuborish yoki qabul qilish bufferni qoldiq maʼlumot hali qolgan boʻlsa, `PgStream::into_idle` `Error::IdleWouldBlock` qaytaradi.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: oddiy matn, aralash va majburiy TLS; `Require` oddiy matn qoʻshni kelishuvini rad etadi va `28000` ga xaritalaydi.
- `TlsSource::pem` / `der`: sertifikat manbasi; PEM fayllarini yoki ish vaqtida generatsiya qilingan DER ni qoʻllab-quvvatlaydi.
- `TlsAcceptorSlot::new` / `with_pool`：ushbu yadro uchun TLS kabullovchini yaratadi, umumiy buffer havuzini saqlaydi。
- `TlsAcceptorSlot::reload` / `install`：sertifikatlarni qayta yuklash yoki almashtirish。
- `TlsAcceptorSlot::arm_reload`：SIGHUP qabul qilinishida avtomatik issiq almashtirishni faollashtiradi。

### Bekor qilish va yopish

- `CancelReq`：o'zgarmas o'lchamdagi POD, ichida pid, kalit uzunligi va 256 baytlik kalit buferi；`new` 4 dan 256 baytgacha tekshiradi, `secret_slice` valid old qismni qaytaradi。
- `CancelHub::new`：har bir yadro uchun qulfsiz qabul qutisini yaratadi。
- `CancelHub::pid_for` / `owner_of` / `route`：pid asosida to'liq `CancelReq` ni taqsimlash, aniqlash va yo'llash；`route_u32` eski noldan kalitsiz chaqiruvlar bilan mos。
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：ushbu yadroda sessiyani ro'yxatga olish, doimiy vaqtda tekshirish；yozuv faqat 16 baytlik MAC ni saqlaydi；`register_u32` eski chaqiruvlar bilan mos。
- `CancelRegistry::register_derived` / `derive_cancel_secret`：holatsiz ravishda `pid`, `conn_epoch` va protokol versiyasidan `CancelKey` ni keltirib chiqarish；bo'sh sessiyada kalit saqlash shart emas。
- `is_ktls_close_notify`：kTLS yozuv chegarasida `EIO` ni aniqlaydi。
- `serve_cancel`：sessiya joylashgan yadroda bekor qilish so'rovini qayta ishlaydi；tekshiruv muvaffaqiyatsiz bo'lsa `AbortToken` ishga tushmaydi。
- `Shutdown`：umumiy SIGINT/SIGTERM lantsini va yopish kengaytmasini ko'paytiradi；`wait` hodisa asosida bloklaydi, `trigger` qo'lda ishga tushiradi。

### Mijoz

- `connect_tcp`：Happy Eyeballs v2, birinchi navbatda ikki to'rmasli yechim uchun xost nomini tahlil qiladi, keyin almashinuvda ulanishlarni yaratadi。
- `connect_uds`：lokal soketga ulanadi。
- `dial`：`Endpoint` asosida teng taqsimot。
- `ReplCfg`, `PgReplClient`：`replication=database` bilan ishga tushiriladi, SCRAM-SHA-256 autentifikatsiyadan foydalanadi, ixtiyoriy foydalanuvchi fazosidagi TLS（kalit chiqarishisiz）；`start_replication` `START_REPLICATION` ni yuboradi va `CopyBothResponse` gacha iste'mol qiladi, so'ngra `XLogData`, `PrimaryKeepalive` va `StandbyStatusUpdate` almashinuvini amalga oshiradi；`stream_mut` boshqa replikatsiya buyruqlarining bir xil kadr kanalidan foydalanishiga imkon beradi。

## Dizayn ustunliklari

O'qish buferlari `BufPool` dan ijaraga olinadi：birinchi blok 4 KiB ga qat'iy belgilangan, agar kadr bitta-ikki o'qishda kelsa to'g'ridan-to'g'ri qarzga olinadi, kadrma-kadr nusxalash talab qilinmaydi. 64 KiB havuz chegarasidan oshgan kadrler to'rtlik buferiga o'tadi, sig'imi joriy hajmga asoslanib ikki baravar o'sadi, o'qishning tartiblang'an murakkabligi O(n)；to'liq iste'mol qilingandan keyin 4 ta o'qish blokidan oshgan buferlar chiqariladi. Yozish buferlari yangilashdan keyin darhol qaytariladi, bo'sh ulanishlar hech qanday foydalanuvchi fazosidagi buferlarni saqlab qolmaydi。

Yozish kadr birligi bilan to'plamlarda bajariladi. To'plam birinchi bo'lim sig'imidan oshganda ikkinchi bo'lim ochiladi, birinchi bo'limni butunlay katta buferga nusxalash o'rniga；yangilash operatsiyasi ikkala bo'limni `hio_buf::IoPair` orqali bitta `writev` ga birga topshiradi, shuning uchun konveyer javoblari odatda bitta tizim chaqiruvi bilan kifoyalanadi。

TLS sozlamalari rustls tomonidan `Arc` orqali saqlanadi — bu crate dagi yagona umumiy chegara；ulanish o'rnatilgandan so'ng har bir yadro faqat `Rc<TlsAcceptor>` va `Rc<BufPool>` ni saqlab qoladi。

Bekor qilish so'rovi istalgan yadroga tushishi mumkin；`CancelHub` faqat pid asosida qabul qutisini tanlaydi, hech qanday qulf kiritmaydi. Maqsad yadrosi 16 baytlik MAC ni yoki keltirib chiqarilgan kalitni doimiy vaqtda taqqoslash orqali tasdiqlaydi, faqat tasdiqlangach ushbu yadro `AbortSource` orqali sessiyani xabardor qiladi。

To'g'ridan-to'g'ri TLS `MSG_PEEK` yordamida qabul navbatini sarflamasdan bitta baytni aniqlaydi；qo'l berilish, autentifikatsiya va replikatsiya kadrari barcha bir xil `PgStream` va yadro uchun bufer havuzidan foydalanadi。

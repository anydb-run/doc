# anydb_pg_net

anydb tarmoq kirish qatlami: har bir hio ish yadrosi TCP va Unix domenli soketlarni mustaqil kuzatadi, PostgreSQL ishga tushirish muzokaralari hamda TLS yangilanishini yakunlaydi, shuningdek qayta ishlatiladigan kadrlangan oqimlar, yadrolararo bekor qilish yo‘llanmalari va nozik o‘chirish imkoniyatlarini taqdim etadi.

[hio](https://atomgit.com/net3/hio) asosidagi bir yadroli ish vaqtida issiq yo‘laklarda o‘zaro yadro holatlari almashilmaydi. O‘chirish signallarni kuzatish va nol buferli yopish bildirishnomalari orqali boshqariladi, vaqtli so‘rovlar yo‘q.

## Xususiyatlar

- Har bir yadro `bind_reused` yordamida bir xil TCP manzilini kuzatadi, yadro esa ulanishlarni yadro navbatlariga taqsimlaydi; ayni interfeys `/tmp/.s.PGSQL.<port>` ko‘rinishidagi mahalliy soketlarni ham qo‘llab-quvvatlaydi.
- Ishga tushirish paketi asosiy 3-versiyaning istalgan minor versiyasini qabul qiladi; 3.2’dan yuqori minor versiyalar server tomoniga qaytariladi va `NegotiateProtocolVersion` yuboriladi, transport qatlami ularni oldindan rad etmaydi.
- `SSLRequest` joyida [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) ga yangilanadi, ulanish ushbu yadroning `NetCore::shared_pool()` buferlar to‘plamidan foydalanadi.
- Birinchi bayt `0x16` bo‘lsa, bevosita TLS (`sslnegotiation=direct`) tarzida ishlov beriladi: avval peek orqali tekshiruv o‘tkaziladi, baytlar yadroning qabul qilish navbatida qoladi, TLS qatlami esa ClientHello’ni bevosita o‘qiydi; prefiks yig‘ish yoki `SSLRequest` ni kutish talab etilmaydi.
- `hio`ning `tls` xususiyati yoqilganda kTLS ishlatiladi: muzokara tugashi bilan trafik kaliti yadroga topshiriladi, foydalanuvchi holatidagi TLS holati nolga tushiriladi; yadro yozuv chegaralarida bildiradigan `-EIO` (qarshi tomonning `close_notify`) xatosi odatiy EOF sifatida bir xillashtiriladi.
- `NetCfg::tls_mode` `Disabled`, `Allow` va `Require` rejimlarini taqdim etadi: sertifikat sozlanmaganida `Allow` rejimi `Disabled` ga tushadi, shu sababli sertifikatsiz ishga tushirish mumkin; `Require` rejimi oddiy matndagi `StartupMessage` uchun SQLSTATE `28000` ni qaytaradi.
- TLS sertifikatlari `TlsAcceptorSlot` orqali bir yadro ichida issiq almashtiriladi; SIGHUP fayllarni qayta o‘qishni boshlaydi, biroq davom etayotgan muzokaralar eski sertifikatdan foydalanishda davom etadi.
- `PgStream` faqat birinchi o‘qishda buferlar to‘plamidan 4 KiB hajmdagi blokni ijaraga oladi, odatiy kadrlar nusxalanmaydi; bo‘sh vaqtda u o‘qish yoki yozish buferlarini ushlab turmaydi, bo‘sh turish kutuvi faqat `AsyncReadable::readable()` ni qamrab oladi, vaqt tugashi davom etayotgan `io.read` ni bekor qilmaydi.
- Oddiy matnli va kTLS ulanishlari `into_idle` yordamida `IdleState` holatiga o‘tkazilib, `hio::idle::IdleTcpSet` ichiga park qilinadi; `from_idle` keyingi o‘qishni tiklaydi, agar hali buferlangan baytlar bo‘lsa, `WouldBlock` qaytariladi. Oddiy matnli ulanishda birinchi o‘qish `recv_managed()` orqali amalga oshiriladi.
- `CancelHub` `pid % core_cnt` asosida `CancelReq`'larni sessiya joylashgan yadroga yo‘naltiradi; `CancelRegistry` faqat 16 baytli kalitli MAC'ni saqlaydi, `derive_cancel_secret` esa `pid`, ulanish avlodi va protokol versiyasiga qarab kalitni holatsiz hosil qilishi mumkin.
- `Shutdown` `watch_shutdown_with` va `hio::chan` yopish bildirishnomalari orqali uyg‘onadi, `wait()` esa so‘rov oralig‘ini belgilamaydi.
- Mijozlar uchun `connect_tcp` (Happy Eyeballs v2) va `connect_uds` yordamida yagona ulanish amalga oshiriladi; `PgReplClient` tashqariga yo‘nalgan mantiqiy replikatsiya ulanishini taqdim etadi.

## Foydalanish

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Ishga tushirish paketidan keyingi har bir protokol kadrini aks ettirish.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // O‘qish uchun so‘rov bo‘lmaganda darhol yozib qaytarish, ACK kechikishining oldini olish.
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

Ko‘p yadroli ish vaqtida `#[hio::main(core_cnt = 2, mode = "each")]` ishlatiladi; har bir yadro bir xil bog‘lanish mantiqini bajarishi manzilni qayta ishlash imkonini beradi. To‘liq misol `examples/echo.rs` da ko‘rsatilgan.

## Interfeyslar

### Kuzatish

- `Listener::bind_tcp`: `bind_reused` yordamida TCP'ga bog‘lanadi, bir nechta yadro bir xil manzilga bog‘lanishi mumkin.
- `Listener::bind_uds`: Unix domenli soketga bog‘lanadi; `uds_path(port)` PostgreSQL'ning standart yo‘lini qaytaradi.
- `Listener::accept`: ulanishni qabul qiladi va zarur bo‘lsa `SSLRequest`/TLS muzokarasini yakunlaydi, `Incoming::Conn` yoki `Incoming::Cancel` ni qaytaradi.
- `Listener::serve`: har bir sessiyani ichkarida ishlov beradi; bir vaqtning o‘zidagi sessiyalar `anydb_net::CoreServer` tomonidan birlashtirilib, rejalashtiriladi.
- `NetCfg`: kadr kanallari, TLS, `TlsMode`, bekor qilish yo‘llanmalari, ishga tushirish vaqti cheklovi va `TCP_NODELAY` (standartda yoqilgan) sozlamalarini ta'minlaydi; `tcp_defer_accept`, `keep_alive` va `tcp_user_timeout` mos ravishda `TCP_DEFER_ACCEPT`, `TCP_KEEP*` va `TCP_USER_TIMEOUT` ga aks ettiriladi, standartda o‘chirilgan bo‘lib, variant backend tomonidan qo‘llab-quvvatlanmasa, faqat debug loglari yoziladi, qabul qilish to‘xtatilmaydi; `effective_tls_mode` amalda bajariladigan strategiyani ko‘rsatadi.
- Kuzatish `SO_RCVBUF`/`SO_SNDBUF` sozlamalarini belgilamaydi, qabul qilish va yozish buferlarini yadroning avtomatik optimallashtirishiga topshiradi.

### Sessiyalar

- `Conn::read_startup`: ishga tushirish paketini o‘qiydi.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: turli turlardagi kadrlarni o‘qish va yozish.
- `PgStream::buffered_in`: buferlangan, ammo iste’mol qilinmagan so‘rov baytlari soni.
- `PgStream::pending_out`: flush qilinishini kutayotgan javob baytlari soni.
- `Conn::into_idle` / `Conn::from_idle`: bo‘sh ulanishni o‘chirish va tiklash; `PgStream::into_idle` hali qabul qilish yoki yozish buferlari mavjud bo‘lsa, `Error::IdleWouldBlock` ni qaytaradi.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: oddiy matn, aralash va majburiy TLS; `Require` oddiy matndagi ishga tushirishni rad etadi va `28000` ga aks ettiriladi.
- `TlsSource::pem` / `der`: sertifikat manbai; PEM fayl yoki ish vaqtida yaratilgan DER qo'llab-quvvatlanadi.
- `TlsAcceptorSlot::new` / `with_pool`: ushbu yadro uchun akseptor yaratish va umumiy bufer havuzidan foydalanish.
- `TlsAcceptorSlot::reload` / `install`: sertifikatni qayta o'qish yoki almashtirish.
- `TlsAcceptorSlot::arm_reload`: SIGHUP orqali avtomatik issiq almashtirish.

### Bekor qilish va to'xtatish

- `CancelReq`: o'zgaruvchan uzunlikli POD; pid, kalit uzunligi va 256 baytlik kalit buferini o'z ichiga oladi; `new` 4 dan 256 baytga bo'lgan qiymatlarni tekshiradi, `secret_slice` esa amaldagi oldingi qismani oladi.
- `CancelHub::new`: har bir yadro uchun qulflisiz qabul qilish qutisini yaratish.
- `CancelHub::pid_for` / `owner_of` / `route`: pid asosida taqsimlash, joylashish va to'liq `CancelReq`ni yo'naltirish; `route_u32` eski nol kalitli chaqiruvlarga mos keladi.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: ushbu yadro sessiyasini ro'yxatdan o'tkazish va doimiy vaqtli tekshiruv; yozuvda faqat 16 baytli MAC saqlanadi; `register_u32` eski chaqiruvlarga mos keladi.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: `pid`, `conn_epoch` va protokol versiyasi asosida holatsiz `CancelKey`ni hosil qilish; bo'sh sessiyalarda kalitni saqlash shart emas.
- `is_ktls_close_notify`: kTLS yozuvlari chegarasidagi `EIO`ni aniqlash.
- `serve_cancel`: sessiya joylashgan yadroda bekor qilish so'rovlarini ishlash; tekshiruv muvaffaqiyatsiz bo'lsa, `AbortToken` ishga tushmaydi.
- `Shutdown`: umumiy SIGINT/SIGTERM qulflari va yopish translatsiyasini klonlash; `wait` voqealar asosida kutadi, `trigger` esa qo'lda ishga tushiradi.

### Klient

- `connect_tcp`: Happy Eyeballs v2; nomi avval ikki stek bo'yicha yechiladi, so'ng navbatma-navbat tezkorlik bo'yicha raqobat qilinadi.
- `connect_uds`: lokal soket orqali ulanish.
- `dial`: `Endpoint` asosida bitta tanlovni amalga oshirish.
- `ReplCfg`, `PgReplClient`: `replication=database` bilan ishga tushiriladi va SCRAM-SHA-256 avtentifikatsiyasidan o'tadi; foydalanuvchi holatidagi TLSni tanlash mumkin (kalitlarni chiqarish ishga tushirilmaydi); `start_replication` `START_REPLICATION`ni yuboradi va `CopyBothResponse`gacha ma'lumotni oladi, so'ng `XLogData`, `PrimaryKeepalive` va `StandbyStatusUpdate`ni o'zaro almashtradi; `stream_mut` boshqa replikatsiya buyruqlari bir xil kadral kanalidan foydalanish imkonini beradi.

## Loyihani asosiy jihatlari

O'qish buferlari `BufPool`dan ijaraga olinadi: birinchi blok doimiy 4 KiB bo'ladi; kadrlar bir yoki ikki o'qish ichida kelsa, u bevosita ijaraga olinadi va kadrma-kopirish yuz berMaydi. 64 KiB havuz chegarasidan oshgan kadrler to'plov buferiga o'tkaziladi, uning sig'imi joriy o'lchamning ikki baravariga ko'paytiriladi, o'qish esa amortizatsiya qilingan O(n) vaqtni egallaydi; to'liq ishlatilgandan keyin 4 tadan ortiq o'qish bloklarini egallagan buferlar ozod qilinadi, yozish buferlari flush dan darrov qaytariladi, bo'sh ulanmalar esa foydalanuvchi holatidagi buferlarni egallamaydi.

Yozish tomoni kadrlar bo'yicha to'plab boriladi. Paker birinchi segment sig'imidan oshsa, ikkinchi segment ajratiladi va birinchi segment endi kattaroq buferga to'liq ko'chirilmaydi; flush paytida `hio_buf::IoPair` orqali ikkala segment bir martalik `writev`ga topshiriladi, bu esa konveyerlashgan javob odatda faqat bitta tizim chaqiruvini yuzaga keltiradi.

TLS konfiguratsiyasi rustls tomonidan `Arc` orqali saqlanadi; bu ushbu crate'dagi yagona umumiy chegara. Ulanish yaratilgandan keyin har bir yadro faqat `Rc<TlsAcceptor>` va `Rc<BufPool>`ni saqlaydi.

Bekor qilish so'rovlari istalgan yadroda paydo bo'lishi mumkin; `CancelHub` faqat pid bo'yicha qabul qilish qutisini tanlaydi va qulf kiritmaydi. Maqsad yadro 16 baytli MAC yoki hosil qilingan kalitni doimiy vaqtli taqqoslash orqali tekshiradi; tekshiruvdan o'tgandan keyingina ushbu yadro'dagi `AbortSource` sessiyaga xabar beradi.

To'g'ridan-to'g'ri TLS `MSG_PEEK` yordamida faqat bitta baytni tekshiradi va qabul qilish navbatidan iste'mol qilmaydi; qo'l siqish, avtentifikatsiya va replikatsiya kadrlari bir xil `PgStream` hamda yadro har birining buferlar havuzidan foydalanadi.

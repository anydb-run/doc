# anydb_pg_net

anydb'nin ağ erişim katmanı: Her hio çalışma çekirdeği, TCP ve Unix alan soketlerini bağımsız olarak dinler; PostgreSQL başlatma müzakeresini ve TLS yükseltmesini tamamlar. Yeniden kullanılabilir çerçevelendirilmiş akışlar, çekirdekler arası iptal yönlendirmesi ve zarif kapatma yetenekleri sağlar.

[hio](https://atomgit.com/net3/hio) tabanlı tek çekirdekli çalışma zamanı; sıcak yolda iş parçacıkları arasında hiçbir durum paylaşılmaz. Kapatma, sinyal dinleme ve sıfır arabellekli kapatma yayınıyla sürülür — periyodik sorgulama gerekmez.

## Özellikler

- Her çekirdek, `bind_reused` üzerinden aynı TCP adresini dinler; çekirdek, bağlantıları çekirdeklerin kuyruklarına dağıtır. Aynı arayüz, `/tmp/.s.PGSQL.<port>` biçimindeki yerel soketleri de destekler.
- Başlatma paketi, ana sürüm 3'ün herhangi bir alt sürümünü kabul eder; 3.2'den yüksek alt sürümler sunucuya devredilir ve sunucu `NegotiateProtocolVersion` gönderir. Aktarım katmanı önceden reddetme yapmaz.
- `SSLRequest`, [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) olarak yerinde yükseltilir; bağlantılar, çekirdeklerin `NetCore::shared_pool()` arabellek havuzunu paylaşır.
- İlk bayt `0x16` olduğunda doğrudan TLS (`sslnegotiation=direct`) modundadır: Önce `peek` yapılır ve bu baytlar çekirdek alım kuyruğunda tutulur; TLS katmanı, önek birleştirmeye veya `SSLRequest` beklemeye gerek kalmadan doğrudan ClientHello'yu okur.
- `hio`'nun `tls` özelliği etkinleştirildiğinde trafik kTLS üzerinden akar: El sıkışma tamamlanınca trafik anahtarı çekirdeğe devredilir ve kullanıcı modu TLS durumu sıfırlanır; çekirdeğin kayıt sınırlarında (karşı tarafın `close_notify`'inde) bildirdiği `-EIO` temiz bir EOF olarak normalize edilir.
- `NetCfg::tls_mode`, `Disabled`, `Allow` ve `Require` değerlerini sunar; sertifika yapılandırılmadığında `Allow`, sıfır sertifikalı başlatmayı desteklemek için `Disabled` olarak düşürülür; düz metin `StartupMessage` için `Require`, SQLSTATE `28000` döndürür.
- TLS sertifikaları, `TlsAcceptorSlot` üzerinden çekirdek bazlı sıcak değiştirme ile güncellenir; SIGHUP, dosyaların yeniden okunmasını tetikler, devam eden el sıkışmalar ise eski sertifikayı kullanmaya devam eder.
- `PgStream`, yalnızca ilk okuma sırasında tampon havuzundan 4 KiB'lik bir blok ödünç alır; normal çerçeveler kopyalanmaz. Boşta iken okuma/yazma tamponu tutulmaz; boşta bekleme yalnızca `AsyncReadable::readable()` işlemini sarar ve zaman aşımı, devam eden `io.read` işlemini iptal etmez.
- Hem düz metin hem kTLS bağlantıları `into_idle` ile `IdleState` durumuna geçirilerek `hio::idle::IdleTcpSet` içinde bekleme durumuna alınabilir; `from_idle`, sonraki okumaları yeniden başlatır ve tamponda hâlâ bayt varsa `WouldBlock` döndürür. İlk düz metin okuması `recv_managed()` üzerinden gerçekleşir.
- `CancelHub`, `pid % core_cnt` ile `CancelReq`'ı oturum çekirdeklerine yönlendirir; `CancelRegistry` yalnızca 16 baytlık anahtarlı bir MAC saklarken, `derive_cancel_secret`, `pid`, bağlantı nesli ve protokol sürümünden anahtarı durumsuz olarak türetir.
- `Shutdown`, `watch_shutdown_with` ve `hio::chan` kapatma yayınıyla uyarılır; `wait()` yoklama aralığı kullanmaz.
- İstemci, `connect_tcp` (Happy Eyeballs v2) ile `connect_uds` ara bağlama mantığını birleştirmiştir; `PgReplClient`, giden yönde mantıksal kopyalama bağlantısı sağlar.

## Kullanım

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Başlangıç paketinden sonra her protokol çerçevesini yansıtır.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Okunacak veri yoksa gecikmeli onayı önlemek için hemen geri yazılır.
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

Çok çekirdekli çalışma zamanı için `#[hio::main(core_cnt = 2, mode = "each")]` kullanın; her çekirdek adresi paylaşmak için aynı bağlama mantığını yürütür. Tam bir örnek için `examples/echo.rs` dosyasına bakın.

## API

### Dinleme

- `Listener::bind_tcp`: `bind_reused` ile TCP'ye bağlanır; birden fazla çekirdek aynı adrese bağlanabilir.
- `Listener::bind_uds`: Unix alan soketine bağlanır; `uds_path(port)`, PostgreSQL varsayılan yolunu oluşturur.
- `Listener::accept`: bir bağlantıyı kabul eder ve gerektiğinde `SSLRequest`/TLS müzakeresini tamamlayarak `Incoming::Conn` veya `Incoming::Cancel` döndürür.
- `Listener::serve`: Oturumları sırayla işler; eşzamanlı oturumlar tek seferde `anydb_net::CoreServer`'a yönlendirilir.
- `NetCfg`: Çerçeve kanalı, TLS, `TlsMode`, iptal yönlendirme, başlatma zaman aşımı ve `TCP_NODELAY` (varsayılan olarak etkin) yapılandırmasını yönetir; `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout` sırasıyla `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT` seçeneklerine karşılık gelir ve varsayılan olarak hepsi kapalıdır — bir seçenek arka uç tarafından desteklenmiyorsa yalnızca bir hata günlüğü kaydedilir, bağlantı kabulü kesilmez; `effective_tls_mode`, fiilen etkin olan politikayı bildirir.
- Dinleyici `SO_RCVBUF`/`SO_SNDBUF` ayarlamaz; alım ve gönderim tamponları çekirdek tarafından otomatik olarak ayarlanır.

### Oturumlar

- `Conn::read_startup`: Başlatma veri paketini okur.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: Tür bilgili çerçeve G/Ç işlemleri.
- `PgStream::buffered_in`: Tamponlanmış ancak henüz işlenmemiş istek baytı sayısı.
- `PgStream::pending_out`: Dışarı atılmayı bekleyen yanıt baytı sayısı.
- `Conn::into_idle` / `Conn::from_idle`: Boşta bağlantı durumunu çıkarır ve geri yükler; gönderim veya alım tamponunda hâlâ kalan veri varsa `PgStream::into_idle`, `Error::IdleWouldBlock` döndürür.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: Düz metin, karma ve zorunlu TLS; `Require`, düz metin başlatmayı reddeder ve `28000`'e eşlenir.
- `TlsSource::pem` / `der`: sertifika kaynağı; PEM dosyalarını veya çalışma zamanında oluşturulan DER formatını destekler.
- `TlsAcceptorSlot::new` / `with_pool`: Bu çekirdek için TLS kabulcisini oluşturur, paylaşımlı tampon havuzunu kullanır.
- `TlsAcceptorSlot::reload` / `install`: Sertifikayı yeniden yükler veya değiştirir.
- `TlsAcceptorSlot::arm_reload`: SIGHUP alındığında otomatik sıcak değiştirme yapar.

### İptal ve Kapatma

- `CancelReq`: Sabit boyutlu POD; pid, anahtar uzunluğu ve 256 baytlık anahtar tamponu içerir; `new` 4 ile 256 bayt aralığını doğrular, `secret_slice` geçerli öneki döndürür.
- `CancelHub::new`: Her çekirdek için kilitsiz gelen kutusu oluşturur.
- `CancelHub::pid_for` / `owner_of` / `route`: pid'ye göre atar, konumlandırır ve eksiksiz `CancelReq`'yi yönlendirir; `route_u32` eski sürüm sıfır anahtar çağrılarını destekler.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Bu çekirdekte oturumu kaydeder, sabit süre doğrulama kullanır; giriş yalnızca 16 baytlık MAC saklar; `register_u32` eski sürüm çağrılarını destekler.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Durumsuz olarak `pid`, `conn_epoch` ve protokol sürümünden `CancelKey` türetir; boşta oturumlar için anahtar saklamaya gerek yoktur.
- `is_ktls_close_notify`: kTLS kayıt sınırında `EIO`'yu algılar.
- `serve_cancel`: İptal isteklerini oturumun bulunduğu çekirdekte işler; doğrulama başarısızlığı `AbortToken` tetiklemez.
- `Shutdown`: Paylaşımlı SIGINT/SIGTERM barkacını ve kapatma yayını klonlar; `wait` olay tabanlı olarak bloklanır, `trigger` elle tetiklenir.

### İstemci

- `connect_tcp`: Happy Eyeballs v2; çift yığın desteği için önce ana makine adını çözer, ardından bağlantıları dönüşümlü kurar.
- `connect_uds`: Yerel sokete bağlanır.
- `dial`: `Endpoint` üzerinden eşit dağılımlı seçim yapar.
- `ReplCfg`, `PgReplClient`: `replication=database` ile başlatılır, SCRAM-SHA-256 kimlik doğrulama kullanılır, isteğe bağlı kullanıcı alanı TLS (anahtar çıkarma içermez); `start_replication` `START_REPLICATION` gönderir ve `CopyBothResponse`'a kadar tüketir, ardından `XLogData`, `PrimaryKeepalive` ve `StandbyStatusUpdate` takası yapılır; `stream_mut` diğer replikasyon komutlarının aynı kare kanalını yeniden kullanmasına olanak tanır.

## Tasarım Öne Çıkanları

Okuma tamponları `BufPool`'dan tahsis edilir: İlk blok sabit 4 KiB'dir; kare bir veya iki okuma içinde ulaşırsa doğrudan ödünç alınır, kare başına kopyalama gerekmez. 64 KiB havuz sınırını aşan kareler yığın tamponuna geri döner, kapasite mevcut boyutun iki katı olacak biçimde artar, okumanın amortize karmaşıklığı O(n)'dir; tamamen tüketildikten sonra 4 okuma bloğunu aşan tamponlar serbest bırakılır. Yazma tamponu boşaltılınca derhâl iade edilir, boşta bağlantılar hiçbir kullanıcı alanı tamponu tutmaz.

Yazma, kare bazında toplu işlenir. Toplu işlem birinci bölüm kapasitesini aşarsa ikinci bölüm açılır; birinci bölümün tamamı daha büyük bir tampona kopyalanmaz. Boşaltma işlemi `hio_buf::IoPair` üzerinden her iki bölümü tek bir `writev`'ya birlikte verir; bu nedenle boru hattı yanıtlar genellikle tek bir sistem çağrısı gerektirir.

TLS yapılandırması rustls tarafından `Arc` ile tutulur — bu, söz konusu crate'teki tek paylaşılan sınırdır; bağlantı kurulduktan sonra her çekirdek yalnızca `Rc<TlsAcceptor>` ve `Rc<BufPool>` tutar.

İptal istekleri herhangi bir çekirdeğe düşebilir; `CancelHub` yalnızca pid üzerinden gelen kutusu seçer, hiçbir kilit kullanmaz. Hedef çekirdek 16 baytlık MAC'i veya türetilmiş anahtarı sabit süre karşılaştırmasıyla doğrular; yalnızca doğrulama başarılı olduktan sonra o çekirdeğin `AbortSource`'u oturuma bildirir.

Doğrudan TLS, `MSG_PEEK` ile tek baytı denetler ancak alım kuyruğunu tüketmez; el sıkışma, kimlik doğrulama ve replikasyon kareleri aynı `PgStream` ile çekirdek başına tampon havuzunu yeniden kullanır.

# anydb_pg_net

anydb'nin ağ erişim katmanı: Her hio çalışma çekirdeği TCP ve Unix alan soketlerini bağımsız olarak dinler, PostgreSQL başlatma müzakeresini ve TLS yükseltmesini tamamlar; yeniden kullanılabilir çerçeve akışları, çekirdekler arası iptal yönlendirmesi ve zarif kapatma sağlar.

[hio](https://atomgit.com/net3/hio) tabanlı tek çekirdekli çalışma zamanında sıcak yol, iş parçacıkları arasında durum paylaşımı yapmaz. Kapatma, sinyal watch ve sıfır arabellekli kapatma yayınıyla tetiklenir; zamanlayıcı sorgulaması yoktur.

## Özellikler

- Her çekirdek `bind_reused` ile aynı TCP adresini dinler; çekirdek bağlantıları çeşitli çekirdek kuyruklarına dağıtır. Aynı arayüz, `/tmp/.s.PGSQL.<port>` biçimindeki yerel soketleri de destekler.
- Başlatma paketi ana sürüm 3'ün herhangi bir alt sürümünü kabul eder; 3.2'den yüksek alt sürümler sunucuya devredilir ve `NegotiateProtocolVersion` gönderilir; aktarım katmanı önceden reddetmez.
- `SSLRequest` yerinde olarak [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) sürümüne yükseltilir; bağlantı bu çekirdeğin `NetCore::shared_pool()` arabellek havuzunu paylaşır.
- İlk bayt `0x16` olduğunda doğrudan TLS (`sslnegotiation=direct`) olarak işlenir: Önce peek ile keşif yapılır, baytlar çekirdek alım kuyruğunda kalır, TLS katmanı ClientHello'yu doğrudan okur; önek birleştirme veya `SSLRequest` bekleme gerekmez.
- `hio`'nun `tls` özelliği etkinleştirildiğinde kTLS kullanılır: El sıkışma tamamlandığında trafik anahtarı çekirdeğe devredilir ve kullanıcı modu TLS durumu sıfırlanır; çekirdeğin kayıt sınırlarında bildirdiği `-EIO` (karşı tarafın `close_notify`'i) normal EOF olarak normalize edilir.
- `NetCfg::tls_mode` seçenekleri `Disabled`, `Allow` ve `Require`'dır: Sertifika yapılandırılmad
- TLS sertifikaları `TlsAcceptorSlot` üzerinden tek çekirdekli sıcak değiştirme ile değiştirilir; SIGHUP dosyaların yeniden okunmasını tetikler, devam elindeki el sıkışma eski sertifikayı kullanmaya devam eder.
- `PgStream` yalnızca ilk okumada tampon havuzundan 4 KiB'lik blok kiralır; normal çerçeveler kopyalanmaz; boşta durulurken okuma/yazma tamponu tutulmaz, boşta bekleme yalnızca `AsyncReadable::readable()`'i kapsar, zaman aşımı devam elindeki `io.read`'i iptal etmez.
- Şifresiz metin ve kTLS bağlantıları `into_idle` ile `IdleState`'a kurutulur ve `hio::idle::IdleTcpSet` içine park edilir; `from_idle` sonraki okumaları yeniden başlatır, hâlâ tamponlanmış bayt varsa `WouldBlock` döndürür. Şifresiz metnin ilk okuması `recv_managed()` üzerinden yapılır.
- `CancelHub`, `CancelReq`'i `pid % core_cnt` yöntemine göre oturumun bulunduğu çekirdeğe yönlendirir; `CancelRegistry` yalnızca 16 baytlık anahtarlı MAC tutar, `derive_cancel_secret` anahtarı `pid`, bağlantı kuşağı ve protokol sürümüne göre durum bilgisiz türetebilir.
- `Shutdown`, `watch_shutdown_with` ile `hio::chan` kapatma yayını tarafından uyandırılır; `wait()` herhangi bir anket aralığı ayarlamaz.
- İstemci tarafında bağlantı `connect_tcp` (Happy Eyeballs v2) ve `connect_uds` üzerinden kurular; `PgReplClient` çıkış yönlü mantıksal kopyalama bağlantıları sağlar.

## Kullanım

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Başlatma paketini takiben gelen her protokol çerçevesini yankılar.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Okunacak istek yokken hemen geri yazar, gecikmeli ACK'den kaçınır.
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

Çok çekirdekli çalıştırmada `#[hio::main(core_cnt = 2, mode = "each")]` kullanılır; her çekirdek aynı bağlama mantığını çalıştırarak adresi yeniden kullanır. Tam örnek için `examples/echo.rs`'a bakın.

## Arayüz

### Dinleme

- `Listener::bind_tcp`: `bind_reused` ile TCP'ye bağlar; birden çok çekirdek aynı adrese bağlanabilir.
- `Listener::bind_uds`: Unix alan soketine bağlar; `uds_path(port)` PostgreSQL varsayılan yolunu verir.
- `Listener::accept`: Bağlantıyı kabul eder ve gerektiğinde `SSLRequest`/TLS müzakeresini tamamlar; `Incoming::Conn` veya `Incoming::Cancel` döndürür.
- `Listener::serve`: Her oturumu satır içi işler; eşzamanlı oturumlar `anydb_net::CoreServer` tarafından topluca zamanlanır.
- `NetCfg`: Çerçeve kanalı, TLS, `TlsMode`, iptal yönlendirmesi, başlatma zaman aşımı ve `TCP_NODELAY` (varsayılan olarak açık) yapılandırmasını sağlar; `tcp_defer_accept`, `keep_alive` ve `tcp_user_timeout` sırasıyla `TCP_DEFER_ACCEPT`, `TCP_KEEP*` ve `TCP_USER_TIMEOUT`'a eşlenir, varsayılan olarak kapalıdır; arka uç tarafından desteklenmeyen seçenekler yalnızca hata ayıklama günlüğüne yazılır, kabul işlemini kesmez; `effective_tls_mode` fiilen uygulanacak politikayı belirtir.
- Dinleyici `SO_RCVBUF`/`SO_SNDBUF` ayarlamaz; alım/iletim tamponlarının çekirdek tarafından otomatik ayarlanmasına bırakır.

### Oturum

- `Conn::read_startup`: Başlatma paketini okur.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: Tipli çerçeve okuma/yazma.
- `PgStream::buffered_in`: Tamponlanmış ancak henüz tüketilmemiş istek bayt sayısı.
- `PgStream::pending_out`: Flush bekleyen yanıt bayt sayısı.
- `Conn::into_idle` / `Conn::from_idle`: Boşta bağlantının kurutulması ve yeniden canlandırılması; `PgStream::into_idle` hâlâ alım/iletim tamponu varsa `Error::IdleWouldBlock` döndürür.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: Şifresiz metin, hibrit ve zorunlu TLS; `Require` şifresiz metin ile başlatmayı reddeder ve `28000`'e eşler.
- `TlsSource::pem` / `der`：Sertifika kaynağı; PEM dosyalarını veya çalışma zamanında oluşturulan DER formatını destekler.
- `TlsAcceptorSlot::new` / `with_pool`：Bu çekirdeğin acceptor'ını oluşturur ve tampon havuzunu paylaşır.
- `TlsAcceptorSlot::reload` / `install`：Sertifikayı yeniden okur veya değiştirir.
- `TlsAcceptorSlot::arm_reload`：SIGHUP ile otomatik sıcak geçiş yapar.

### İptal ve kapatma

- `CancelReq`：Sabit uzunluklu POD; pid, anahtar uzunluğu ve 256 baytlık anahtar tamponu taşır; `new` 4 ila 256 bayt aralığını doğrular, `secret_slice` geçerli ön eki alır.
- `CancelHub::new`：Her çekirdek için kilitsiz bir gelen kutusu oluşturur.
- `CancelHub::pid_for` / `owner_of` / `route`：pid'ye göre tam `CancelReq`'i tahsis eder, konumlandırır ve yönlendirir; `route_u32` eski sıfır anahtarlı çağrılarla uyumludur.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：Bu çekirdekteki oturum kaydını ve sabit zamandaki doğrulamayı yönetir; girdiler yalnızca 16 baytlık MAC olarak saklanır; `register_u32` eski çağrılarla uyumludur.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：`pid`'ye, `conn_epoch`'a ve protokol sürümüne göre `CancelKey`'i durumdan bağımsız olarak türetir; boşta olan oturumların anahtar saklamasına gerek kalmaz.
- `is_ktls_close_notify`：kTLS kayıt sınırlarındaki `EIO`'yu tanır.
- `serve_cancel`：Oturumun bulunduğu çekirdekte iptal isteklerini tüketir; doğrulama başarısızlığı `AbortToken` tetiklemez.
- `Shutdown`：Paylaşılan SIGINT/SIGTERM mandalını ve kapatma yayılımını klonlar; `wait` olay güdümlü bekleme yapar, `trigger` manuel tetikleme gerçekleştirir.

### İstemci

- `connect_tcp`：Happy Eyeballs v2; ad önce çift yığın çözünürlükle işlenir, ardından eşzamanlı yarışma yapılır.
- `connect_uds`：Yerel soket üzerinden bağlanır.
- `dial`：`Endpoint`'e göre birleşik seçim yapar.
- `ReplCfg`, `PgReplClient`：`replication=database` ile başlar, SCRAM-SHA-256 kimlik doğrulaması kullanır ve isteğe bağlı kullanıcı modu TLS destekler (anahtar çıkarma etkinleştirilmez); `start_replication` `START_REPLICATION` gönderir ve `CopyBothResponse`'e kadar veri tüketir; ardından `XLogData`, `PrimaryKeepalive` ve `StandbyStatusUpdate` gönderilip alınır; `stream_mut` diğer replikasyon komutlarının aynı çerçeve kanalını yeniden kullanmasını sağlar.

## Tasarımın temel noktaları

Okuma tamponları `BufPool`'dan kiralanır: ilk blok sabit 4 KiB'tir; bir çerçeve bir veya iki okuma içinden geldiğinde doğrudan kiralanır ve çerçeve bazlı kopyalama yapılmaz. 64 KiB havuz sınırını aşan çerçeveler yığın tamponuna geri düşer, kapasite mevcut boyuta göre iki katına çıkarılır ve okuma amortize O(n)'dir; tamamen tüketildikten sonra 4'ten fazla okuma bloğunu aşan tamponlar serbest bırakılır, yazma tamponları flush'ten hemen sonra iade edilir ve boş bağlantılar kullanıcı modu tamponu işgal etmez.

Yazma tarafı çerçeve bazında toplu birikim yapar. Bir grup ilk bölümün kapasitesini aştığında ikinci bir bölüm açılır ve ilk bölümün tamamı daha büyük bir tampona kopyalanmaz; flush `hio_buf::IoPair` aracılığıyla iki bölümü tek bir `writev` çağrısına teslim eder, bu nedenle hat içi yanıt genellikle yalnızca bir sistem çağrısı üretir.

TLS yapılandırması rustls tarafından `Arc` ile tutulur; bu, bu crate'ın tek paylaşılan sınır noktasıdır. Bağlantı kurulduktan sonra her çekirdek yalnızca `Rc<TlsAcceptor>` ve `Rc<BufPool>` tutar.

İptal istekleri herhangi bir çekirdeğe düşebilir; `CancelHub` yalnızca pid'ye göre gelen kutusunu seçer ve kilit kullanmaz. Hedef çekirdek, 16 baytlık MAC'i veya türetilmiş anahtarı sabit zamandaki karşılaştırma ile doğrular; yalnızca başarılı olursa bu çekirdeğin `AbortSource`'u oturuma bildirim gönderir.

Doğrudan TLS, `MSG_PEEK` ile yalnızca bir baytı keşfeder ve alım kuyruğunu tüketmez; el sıkışma, kimlik doğrulama ve replikasyon çerçeveleri aynı `PgStream` ve çekirdek bazlı tampon havuzunu paylaşır.

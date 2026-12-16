# anydb_pg_net

anydb'nin ağ erişim katmanı: her hio işçi çekirdeği, TCP ve Unix alan soketlerinde bağımsız olarak dinler, PostgreSQL başlatma müzakeresini ve TLS yükseltmesini tamamlar; ayrıca yeniden kullanılabilir çerçevelenmiş akışlar, çekirdekler arası iptal yönlendirmesi ve zarif kapatma işlevleri sunar.

[hio](https://atomgit.com/net3/hio) tabanlı tek çekirdekli bir çalışma zamanı; sıcak yollar, iş parçacıkları arasında hiçbir durum paylaşmaz. Kapatma işlemi, sinyal izleyicileri ve sıfır arabellekli kapatma yayını tarafından yönetilir—periyodik sorgulama yapılmaz.

## Özellikler

- Her çekirdek, `bind_reused` aracılığıyla aynı TCP adresinde dinler; çekirdek, bağlantıları çekirdek başına kuyruklara dağıtır. Aynı arayüz, `/tmp/.s.PGSQL.<port>` biçimindeki yerel soketleri de destekler.
- Başlatma paketi, 3. ana sürümünün herhangi bir alt sürümünü kabul eder; 3.2'nin üzerindeki alt sürümler, yedekleme amacıyla sunucuya iletilir ve sunucu `NegotiateProtocolVersion` gönderir. Taşıma katmanı erken aşamada reddetme yapmaz.
- `SSLRequest`, yerinde olarak [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) sürümüne yükseltilir; bağlantılar, çekirdek başına `NetCore::shared_pool()` arabellek havuzunu paylaşır.
- İlk bayt `0x16` olduğunda, doğrudan TLS (`sslnegotiation=direct`) etkin durumdadır: baytların çekirdek alım kuyruğunda kalması için önce bir önizleme yapılır; TLS katmanı, önek birleştirme veya `SSLRequest` bekleme olmaksızın ClientHello'yu doğrudan okur.
- `hio`'nun `tls` özelliği etkinleştirildiğinde, trafik kTLS üzerinden geçer: el sıkışma tamamlandığında, trafik anahtarları çekirdeğe devredilir ve kullanıcı alanındaki TLS durumu sıfırlanır; çekirdek tarafından kayıt sınırlarında (karşı tarafın `close_notify` mesajı) bildirilen `-EIO` hatası, temiz bir EOF olarak normalize edilir.
- `NetCfg::tls_mode` modları `Disabled`, `Allow` ve `Require` şeklindedir: sertifika yapılandırılmadığında, `Allow` modu `Disabled` moduna düşerek sıfır sertifikalı başlatmayı mümkün kılar; `Require` modu ise düz metinli bir `StartupMessage` için SQLSTATE `28000` hatasını döndürür.
- TLS sertifikaları, `TlsAcceptorSlot` aracılığıyla çekirdek başına sıcak bir şekilde değiştirilebilir; SIGHUP sinyali dosyanın yeniden okunmasını tetiklerken, devam eden el sıkışmalar eski sertifika ile sürer.
- `PgStream`, arabellek havuzundan yalnızca ilk okumada 4 KiB'lik bir blok ödünç alır; normal çerçeveler kopyalanmaz. Boşta olunduğunda hiçbir okuma/yazma arabelleği tutulmaz; boşta bekleme yalnızca `AsyncReadable::readable()` işlevini sarmalar ve bir zaman aşımı, devam eden bir `io.read` işlemini iptal etmez.
- Hem düz metin hem de kTLS bağlantıları, `into_idle` aracılığıyla `IdleState` durumuna geçirilebilir ve `hio::idle::IdleTcpSet` içinde bekletilebilir; `from_idle` sonraki okumaları yeniden başlatır ve arabelleklenmiş baytlar kaldığında `WouldBlock` hatasını döndürür. İlk düz metin okuması `recv_managed()` işlevinden geçer.
- `CancelHub`, `CancelReq`'yi `pid % core_cnt` üzerinden oturumun çekirdeğine yönlendirir; `CancelRegistry` yalnızca 16 baytlık anahtarlı bir MAC depolar ve `derive_cancel_secret`, anahtarları `pid`, bağlantı nesli ve protokol sürümünden durum bağımsız olarak türetir.
- `Shutdown`, `watch_shutdown_with` ve `hio::chan` kapatma yayını tarafından uyandırılır; `wait()` herhangi bir anket aralığı kullanmaz.
- İstemci, `connect_tcp` (Happy Eyeballs v2) ve `connect_uds` arama işlemlerini birleştirir; `PgReplClient` dışa yönelik mantıksal replikasyon bağlantıları sağlar.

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
    // Bekleyen okuma olmadığı durumda hemen geri yazarak gecikmeli ACK'den kaçınır.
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

Çok çekirdekli çalışma zamanları için `#[hio::main(core_cnt = 2, mode = "each")]` kullanın; her çekirdek, adresi paylaşmak için aynı bağlama mantığını çalıştırır. Tam bir örnek için `examples/echo.rs` dosyasına bakın.

## API

### Dinleme

- `Listener::bind_tcp`: `bind_reused` üzerinden TCP'ye bağlanır; birden fazla çekirdek aynı adrese bağlanabilir.
- `Listener::bind_uds`: bir Unix alan soketini bağlar; `uds_path(port)`, PostgreSQL varsayılan yolunu verir.
- `Listener::accept`: bir bağlantıyı kabul eder ve gerektiğinde `SSLRequest`/TLS müzakeresini tamamlayarak `Incoming::Conn` veya `Incoming::Cancel` döndürür.
- `Listener::serve`: her oturumu doğrudan işler; eş zamanlı oturumlar `anydb_net::CoreServer`'a eşit biçimde dağıtılır.
- `NetCfg`: çerçeve kanallarını, TLS'yi, `TlsMode`'ü, iptal yönlendirmesini, başlangıç zaman aşımını ve `TCP_NODELAY`'i (varsayılan olarak etkin) yapılandırır; `tcp_defer_accept`, `keep_alive` ve `tcp_user_timeout` sırasıyla `TCP_DEFER_ACCEPT`, `TCP_KEEP*` ve `TCP_USER_TIMEOUT`'a eşlenir, tümü varsayılan olarak kapalıdır—arka uç bir seçeneği desteklemiyorsa, bağlantı kabulünü kesmeden bir hata ayıklama günlüğü kaydedilir; `effective_tls_mode` fiili uygulama politikasını bildirir.
- Dinleyiciler `SO_RCVBUF`/`SO_SNDBUF` ayarlarını yapmaz; alım ve gönderim arabellekleri çekirdeğin otomatik ayarlamasına bırakılır.

### Oturumlar

- `Conn::read_startup`: başlangıç paketini okur.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: türü belirlenmiş çerçeve G/Ç işlemleri.
- `PgStream::buffered_in`: arabelleğe alınmış ancak henüz tüketilmemiş istek baytı sayısı.
- `PgStream::pending_out`: boşaltılmayı bekleyen yanıt baytı sayısı.
- `Conn::into_idle` / `Conn::from_idle`: boşta bağlantıları dehidrate eder ve geri yükler; `PgStream::into_idle`, gönderim veya alım arabellekleri hâlâ mevcutsa `Error::IdleWouldBlock` döndürür.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: düz metin, karışık ve zorunlu TLS; `Require`, düz metinli başlangıcı reddeder ve `28000` hata koduna eşlenir.
- `TlsSource::pem` / `der`: sertifika kaynağı; PEM dosyalarını veya çalışma zamanında oluşturulan DER formatını destekler.
- `TlsAcceptorSlot::new` / `with_pool`: bu çekirdek için bir kabul edici oluşturur, arabellek havuzunu paylaşır.
- `TlsAcceptorSlot::reload` / `install`: sertifikayı yeniden yükler veya değiştirir.
- `TlsAcceptorSlot::arm_reload`: SIGHUP alındığında otomatik sıcak değiştirme.

### İptal ve kapatma

- `CancelReq`: bir pid, anahtar uzunluğu ve 256 baytlık bir anahtar arabelleği taşıyan sabit boyutlu bir POD; `new` 4 ila 256 bayt aralığını doğrular, `secret_slice` geçerli ön eki döndürür.
- `CancelHub::new`: her çekirdek için kilit gerektirmeyen bir gelen kutusu oluşturur.
- `CancelHub::pid_for` / `owner_of` / `route`: bir `CancelReq`'i pid'ye göre tahsis eder, bulur ve yönlendirir; `route_u32`, eski sıfır anahtarlı çağrılarla uyumludur.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: bir oturumu bu çekirdekte sabit süreli doğrulama ile kaydeder; girdiler yalnızca 16 baytlık bir MAC saklar; `register_u32`, eski çağrılarla uyumludur.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: `pid`, `conn_epoch` ve protokol sürümünden bir `CancelKey`'i durumsuz olarak türetir; boşta oturumların anahtar saklaması gerekmez.
- `is_ktls_close_notify`: kTLS kayıt sınırlarında `EIO` algılar.
- `serve_cancel`: oturumun bulunduğu çekirdek üzerindeki iptal isteklerini tüketir; doğrulama hataları `AbortToken` tetiklemez.
- `Shutdown`: paylaşılan SIGINT/SIGTERM mandalını ve kapatma yayınlamasını klonlar; `wait` olay tabanlı olarak bloklar, `trigger` manuel olarak başlatır.

### İstemci

- `connect_tcp`: Happy Eyeballs v2; önce çift yığınlı ağ için ana bilgisayar adını çözer, ardından bağlantıları aralıklı olarak gerçekleştirir.
- `connect_uds`: yerel bir sokete bağlanır.
- `dial`: `Endpoint`'e göre tekdüze bir seçim yapar.
- `ReplCfg`, `PgReplClient`: `replication=database` ile başlar, SCRAM-SHA-256 kimlik doğrulaması, isteğe bağlı kullanıcı alanı TLS (anahtar çıkarma olmadan); `start_replication`, `START_REPLICATION` gönderir ve `CopyBothResponse`'ye kadar tüketir, ardından `XLogData`, `PrimaryKeepalive` ve `StandbyStatusUpdate` arasında veri alışverişi yapar; `stream_mut`, diğer replikasyon komutlarının aynı çerçeve kanalını yeniden kullanmasına olanak tanır.

## Tasarımın öne çıkan özellikleri

Okuma arabellekleri `BufPool`'dan kiralanır: ilk blok 4 KiB olarak sabitlenmiştir ve bir çerçeve bir veya iki okuma işlemi içinde ulaştığında, çerçeve başına kopyalama yapılmaksızın doğrudan ödünç alınır. 64 KiB havuz sınırını aşan çerçeveler yığın arabelleğine geçer; kapasite mevcut boyuta göre iki katına çıkar ve okumalar amortize O(n) zaman alır. Tamamen tüketildikten sonra 4 okuma bloğunu aşan arabellekler serbest bırakılır. Yazma arabellekleri, boşaltma işleminden hemen sonra geri verilir ve boşta bağlantılar kullanıcı alanı arabelleği tutmaz.

Yazma işlemleri çerçeve başına gruplandırılır. Bir grup, ilk segmentin kapasitesini aştığında, tüm ilk segmenti daha büyük bir arabelleğe kopyalamak yerine ikinci bir segment açılır; boşaltma işlemi, `hio_buf::IoPair` aracılığıyla her iki segmenti tek bir `writev` çağrısına iletir, bu nedenle sıralı yanıtlar genellikle tek bir sistem çağrısıyla sonuçlanır.

TLS yapılandırmaları, bu kütüphanedeki tek paylaşılan sınır olan bir `Arc` arkasında rustls tarafından tutulur; bağlantı kurulduktan sonra her çekirdek yalnızca `Rc<TlsAcceptor>` ve `Rc<BufPool>` referanslarını saklar.

İptal istekleri herhangi bir çekirdeğe ulaşabilir; `CancelHub`, yalnızca pid'ye göre bir gelen kutusu seçerek kilit kullanmaz. Hedef çekirdek, 16 baytlık bir MAC'i veya türetilmiş bir anahtarı sabit süreli karşılaştırma yoluyla doğrular ve yalnızca doğrulama başarılı olduktan sonra bu çekirdeğin `AbortSource`'u oturuma bildirim gönderir.

Doğrudan TLS, alım kuyruğunu tüketmeden tek bir baytı incelemek için `MSG_PEEK` kullanır; el sıkışma, kimlik doğrulama ve replikasyon çerçevelerinin tümü aynı `PgStream`'i ve çekirdek başına arabellek havuzunu yeniden kullanır.

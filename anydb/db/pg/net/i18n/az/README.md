# anydb şəbəkəyə çıxış qatı: hər hio işçi nüvəsi bağımsız şəkildə TCP və Unix domen soketlərində dinləyir, PostgreSQL başlanğıc müqaviləsalmasını və TLS yüksəldilməsini tamamlayır, yenidən istifadə oluna bilən çərçivəli axınları, nüvələr arası ləğv yönləndirməsini və əlverişli bağlanmanı təmin edir.

anydb şəbəkəyə çıxış qatı: hər hio işçi nüvəsi bağımsız şəkildə TCP və Unix domen soketlərində dinləyir, PostgreSQL başlanğıc müqaviləsalmasını və TLS yüksəldilməsini tamamlayır, yenidən istifadə oluna bilən çərçivəli axınları, nüvələr arası ləğv yönləndirməsini və əlverişli bağlanmanı təmin edir.

[hio](https://atomgit.com/net3/hio) əsaslı tək nüvəli icra mühiti; isti yollar arasında üşəklər halını paylaşmır. Bağlanma siqnal izləmələri və sıfır buferli bağlanma yayımı ilə idarə olunur—periodik sorğu yoxdur.

## Xüsusiyyətlər

- Hər nüvə `bind_reused` vasitəsilə eyni TCP ünvanında dinləyir; nüvə bağlantıları hər nüvə üçün növbələrə yönləndirilir. Eyni interfeys həmçinin `/tmp/.s.PGSQL.<port>` formasında yerli soketləri də dəstəkləyir.
- Başlanğıc paketi 3 əsas versiyasının istənilən kiçik versiyasını qəbul edir; 3.2-dən yüksək kiçik versiyalar serverə təhvil verilir, server isə `NegotiateProtocolVersion` göndərərək geri dönüş edir. Çatışdırma qatı əvvəlcədən rədd etmir.
- `SSLRequest` yerində [hio_tls](https://atomgit.com/net3/hio/tree/main/tls)-ə yüksəldilir; bağlantılar hər nüvə üçün `NetCore::shared_pool()` bufer havuzunu bölüşür.
- İlk bayt `0x16` olduqda birbaşa TLS (`sslnegotiation=direct`) qüvvədədir: əvvəlcə peep edin ki, baytlar nüvə qəbul növbəsində qalsın; TLS qatı ClientHello-nu birbaşa oxuyur, əvvəlki hissə birləşdirməsi və `SSLRequest` gözləməsi olmadan.
- `hio`-nun `tls` funksiyası əsaslandığında trafik kTLS-dən keçir: əl sıyqanması tamamlandıqda trafik açarları nüvəyə təhvil verilir və istifadəçi fəzasında TLS hali sıfırlanır; qeyd sərhədlərində nüvə tərəfindən xəbər verilən `-EIO` (dahaşının `close_notify`) təmiz EOF-a normallaşdırılır.
- `NetCfg::tls_mode` `Disabled`, `Allow` və `Require` təklif edir: sertifikat konfiqurasiya edilmədikdə `Allow` `Disabled`-ə zəifləyir, sıfır sertifikatlı başlanğığa imkan verir; `Require` düz mətn `StartupMessage` üçün SQLSTATE `28000` qaytarır.
- TLS sertifikatları hər nüvə üçün `TlsAcceptorSlot` vasitəsilə isti əvəzlənir; SIGHUP faylın yenidən oxunmasını tətrix edir, hərəkət halında olan əl sıyqanmalar isə köhnə sertifikatla davam edir.
- `PgStream` bufer havuzundan 4 KiB blok yalnız birinci oxunuşda ödüncləyir; normal çərçivələr kopyalanmır. Boşda oxuma/yazma buferləri saxlanmır; gözləmə yalnız `AsyncReadable::readable()`-ı qopuzur və timeout hərəkət halında olan `io.read`-i ləğv etmir.
- Düz mətn və kTLS bağlantıları `into_idle` vasitəsilə `IdleState`-ə qovulur və `hio::idle::IdleTcpSet`-də saxlanıla bilər; `from_idle` sonrakı oxumaları davam etdirir və buferlənmiş baytlar qaldıqda `WouldBlock` qaytarır. Birinci düz mətn oxunma `recv_managed()` vasitəsilə gedir.
- `CancelHub` `CancelReq`-i `pid % core_cnt` vasitəsilə sessiyanın əsasına yönləndirir; `CancelRegistry` yalnız 16 baytlıq açarlı MAC saxlayır, `derive_cancel_secret` isə açarları `pid`, əlaqə növləri və protokol versiyasından vəziyyətsiz şəkildə çıxarır.
- `Shutdown` `watch_shutdown_with` və `hio::chan` qapama yayımı tərəfindən oyanadırılır; `wait()` soruşma intervalından istifadə etmir.
- Müştəri `connect_tcp` (Happy Eyeballs v2) və `connect_uds` dialinqini birləşdirir; `PgReplClient` çıxış məntiqi replikasiya əlaqələri təmin edir.

## İstifadə

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Hər bir protokol çərçivəsini başlanğıc paketindən sonra əks etdirir.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Oxuma gözləmədə olmadıqda dərhal geri yazır, gecikmiş ACK-dan qaçır.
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

Çoxnüvəli runtime-lar üçün `#[hio::main(core_cnt = 2, mode = "each")]` istifadə edin; hər nüvə ünvanı paylaşmaq üçün eyni bağlama məntiqini icra edir. Tam nümunə üçün `examples/echo.rs` faylına baxın.

## API

### Dinləmə

- `Listener::bind_tcp`: `bind_reused` vasitəsilə TCP bağlayır; bir neçə nüvə eyni ünvanı bağlaya bilər.
- `Listener::bind_uds`: Unix domen soketini bağlayır; `uds_path(port)` PostgreSQL standart yolunu verir.
- `Listener::accept`: əlaqəni qəbul edir və lazımi olduqda `SSLRequest`/TLS danışıqlarını tamamlayaraq `Incoming::Conn` və ya `Incoming::Cancel` qaytarır.
- `Listener::serve`: hər sessiyanı yerindəcə işlədir; eyni vaxtda olan sessiyalar `anydb_net::CoreServer`-ə bərabər şəkildə yönləndirilir.
- `NetCfg`: çərçivə kanallarını, TLS, `TlsMode`, ləğv yönləndirməsini, başlanğıc zaman aşımını və `TCP_NODELAY`-i (açıq rejimdə) konfiqurasiya edir; `tcp_defer_accept`, `keep_alive` və `tcp_user_timeout` müvafiq olaraq `TCP_DEFER_ACCEPT`, `TCP_KEEP*` və `TCP_USER_TIMEOUT`-a uyğun gəlir, hamısı varsayılma olaraq söndürülmüşdür—backend seçimi dəstəkləməsə, qəbulləri pozmadan debug qeydi yazılır; `effective_tls_mode` həqiqi tətbiq siyasətini bildirir.
- Qulaqlayıcılar `SO_RCVBUF`/`SO_SNDBUF` parametrlərini təyin etmirlər; qəbul və göndərmə buferləri nüvənin avtomatik tənzimləməsinə buraxılır.

### Sessiyalar

- `Conn::read_startup`: başlanğıc paketini oxuyur.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tiplənmiş çərçivə giriş-çıxış əməliyyatları.
- `PgStream::buffered_in`: buferlənmiş, lakin hələ emal edilməmiş sorğu baytlarının sayı.
- `PgStream::pending_out`: boşaldılmağı gözləyən cavab baytlarının sayı.
- `Conn::into_idle` / `Conn::from_idle`: passiv bağlantıları dehidrasiya edir və bərpa edir; `PgStream::into_idle` göndərmə və ya qəbul buferləri hələ mövcud olduqda `Error::IdleWouldBlock` qaytarır.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: açıq mətn, qarışıq və məcburi TLS; `Require` açıq mətnli başlanğıcı rədd edir və `28000`-ə uyğunlaşdırılır.
- `TlsSource::pem` / `der`: sertifikat mənbəyi; PEM fayllarını və ya iş zamanı yaradılan DER formatını dəstəkləyir.
- `TlsAcceptorSlot::new` / `with_pool`: bu nüvə üçün bufer hovuzunu paylaşan qəbul edici yaradır.
- `TlsAcceptorSlot::reload` / `install`: sertifikatı yenidən yükləyir və ya əvəz edir.
- `TlsAcceptorSlot::arm_reload`: SIGHUP zamanı avtomatik isti əvəzetmə.

### Ləğv və bağlanma

- `CancelReq`: pid, açar uzunluğu və 256 baytlıq açar buferi daşıyan sabit ölçülü POD; `new` 4 ilə 256 bayt arasını yoxlayır, `secret_slice` isə etibarlı prefiksi qaytarır.
- `CancelHub::new`: hər nüvə üçün kilidsiz qəbul qutusu yaradır.
- `CancelHub::pid_for` / `owner_of` / `route`: tam `CancelReq` paketini pid əsasında ayırır, tapır və yönləndirir; `route_u32` köhnə, sıfır açarlı çağırışlarla uyğundur.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: bu nüvədə sessiyanı sabit vaxtlı yoxlama ilə qeydiyyatdan keçirir; qeydlər yalnız 16 baytlıq MAC saxlayır; `register_u32` köhnə çağırışlarla uyğundur.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: `pid`, `conn_epoch` və protokol versiyasından vəziyyətsiz şəkildə `CancelKey` çıxarır; passiv sessiyaların açar saxlamasına ehtiyac yoxdur.
- `is_ktls_close_notify`: kTLS qeyd sərhədlərində `EIO`-nu aşkar edir.
- `serve_cancel`: sessiyanın yerləşdiyi nüvədə ləğv sorğularını emal edir; yoxlama uğursuzluqları `AbortToken`-ı tetikləmir.
- `Shutdown`: ortaq SIGINT/SIGTERM kilidini və bağlanma yayımını klonlayır; `wait` hadisə əsaslı bloklanma aparır, `trigger` isə əl ilə başlanğıc verir.

### Müştəri

- `connect_tcp`: Happy Eyeballs v2; əvvəlcə ev sahibinin adını ikili yığın üçün həll edir, sonra bağlantıları növbələşdirir.
- `connect_uds`: yerli soketə qoşulur.
- `dial`: `Endpoint` əsasında bərabər ehtimalla seçim edir.
- `ReplCfg`, `PgReplClient`: `replication=database` ilə başlayır, SCRAM-SHA-256 autentifikasiyası və (açar çıxarışı olmayan) isteğe bağlı istifadəçi məkanında TLS; `start_replication` `START_REPLICATION` göndərir və `CopyBothResponse`-ə qədər istehlak edir, sonra `XLogData`, `PrimaryKeepalive` və `StandbyStatusUpdate` mübadiləsi aparır; `stream_mut` digər replikasiya əmrlərinin eyni çərçivə kanalını yenidən istifadə etməsinə imkan verir.

## Dizaynın əsas cəhətləri

Oxuma tamponları `BufPool`-dan icarəyə götürülür: ilk blok 4 KiB ölçüsündə sabitdir və bir və ya iki oxuma ərzində çərçivə gəldikdə, hər çərçivə üçün ayrıca köçürmə aparılmadan birbaşa götürülür. 64 KiB ehtiyat limitini aşan çərçivələr yığılmış tampona keçir; tutum mövcud ölçüyə əsasən ikiqat artır və oxumalar amortizasiya olunmuş O(n) vaxt alır. Tam istehlakdan sonra 4 oxuma blokunu aşan tamponlar sərbəst buraxılır. Yazma tamponları yandırıldıqdan dərhal sonra qaytarılır, fəal olmayan əlaqələr isə istifadəçi məkanında heç bir tampon saxlamır.

Yazmalar hər çərçivə üzrə partiyalaşdırılır. Bir partiya ilk seqmentin tutumunu aşdıqda, bütün ilk seqmenti daha böyük tampona köçürmək əvəzinə ikinci seqment açılır; yandırma əməliyyatı hər iki seqmenti `hio_buf::IoPair` vasitəsilə tək bir `writev` çağırışına ötürür, buna görə də boru xətti üzrə cavablar adətən yalnız bir sistem çağırışı ilə nəticələnir.

TLS konfiqurasiyaları rustls tərəfindən `Arc` arxasında saxlanılır — bu, həmin kret daxilində yeganə ortaq sərhəddir; əlaqə yaradıldıqdan sonra hər nüvə yalnız `Rc<TlsAcceptor>` və `Rc<BufPool>` saxlayır.

Ləğv xahişləri istənilən nüvəyə daxil ola bilər; `CancelHub` yalnız pid əsasında bir qəbuletmə qutusu seçir və heç bir kilidləmə tətbiq etmir. Hədəf nüvə 16 baytlıq MAC-ı və ya törəmə açarı sabit vaxtlı müqayisə vasitəsilə yoxlayır və yalnız yoxlama uğurlu olduqdan sonra həmin nüvənin `AbortSource`-u sessiyaya bildiriş göndərir.

Birbaşa TLS `MSG_PEEK` istifadə edərək qəbul növbəsini istehlak etmədən yalnız bir baytı yoxlayır; əl sıxma, autentifikasiya və replikasiya çərçivələri eyni `PgStream`-dən və nüvəyə xas tampon ehtiyatından istifadə edir.

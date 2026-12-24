# anydb şəbəkəyə çıxış qatı: hər hio işçi nüvəsi bağımsız şəkildə TCP və Unix domen soketlərində dinləyir, PostgreSQL başlanğıc müqaviləsalmasını və TLS yüksəldilməsini tamamlayır, yenidən istifadə oluna bilən çərçivəli axınları, nüvələr arası ləğv yönləndirməsini və əlverişli bağlanmanı təmin edir.

anydb-nin şəbəkə girişi qatı: hər hio iş nüvəsi TCP və Unix domenli soketləri müstəqil şəkildə dinləyir, PostgreSQL başlanğıc danışıqlarını və TLS yenilənməsini tamamlayır, həmçinin təkrar istifadə oluna bilən çərçivəli axınları, nüvələr arası ləğv marşrutlaşdırmasını və səlis söndürmə imkanlarını təqdim edir.

[hio](https://atomgit.com/net3/hio) əsaslı tək nüvəli işləmə mühiti; isti yollarda axınlar arasında heç bir vəziyyət paylaşılmır. Söndürmə siqnal dinləməsi və sıfır buferli bağlanma yayımı ilə idarə olunur — dövri sorğu tələb olunmur.

## Xüsusiyyətlər

- Hər nüvə `bind_reused` vasitəsilə eyni TCP ünvanını dinləyir; kernel bağlantıları müxtəlif nüvələrin növbələrinə paylayır. Eyni interfeys `/tmp/.s.PGSQL.<port>` kimi lokal soketləri də dəstəkləyir.
- Başlanğıc paketi əsas versiya 3-ün istənilən alt versiyasını qəbul edir; 3.2-dən yuxarı alt versiyalar serverin geri dönüş mexanizminə ötürülür, server isə `NegotiateProtocolVersion` göndərir. Nəqliyyat qatı bunu əvvəlcədən rədd etmir.
- `SSLRequest` yerində [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) versiyasına keçir; bağlantılar bütün nüvələrin `NetCore::shared_pool()` bufer hovuzunu paylaşır.
- İlk bayt `0x16` olduqda bu birbaşa TLS-dir (`sslnegotiation=direct`): əvvəlcə `peek` edilir ki, bu baytlar kernel qəbul növbəsində qalsın; TLS qatı `ClientHello`-nun birbaşa oxuyur, prefiks birləşdirməyə və `SSLRequest` gözləməyə ehtiyac qalmır.
- `hio`-nun `tls` xüsusiyyəti aktivləşdirildikdə trafik kTLS vasitəsilə keçir: əl sıxışma tamamlandıqda trafik açarı kernelə təhvil verilir və istifadəçi səviyyəsi TLS vəziyyəti sıfırlanır; kernelin qeyd sərhədlərində (qarşı tərəfin `close_notify`-si zamanı) bildirdiyi `-EIO` səhvi təmiz EOF-a standartlaşdırılır.
- `NetCfg::tls_mode` `Disabled`, `Allow` və `Require` rejimlərini təqdim edir: sertifikat konfiqurasiya edilmədikdə `Allow` `Disabled`-ə endirilir və bu sıfır sertifikatlı başlanğıca imkan verir; açıq mətnli `StartupMessage` üçün `Require` SQLSTATE `28000` qaytarır.
- TLS sertifikatları `TlsAcceptorSlot` vasitəsilə nüvə üzrə isti əvəzlənir; SIGHUP faylların yenidən oxunmasını tetikləyir, lakin davam edən əl sıxışmalar köhnə sertifikatdan istifadə etməyə davam edir.
- `PgStream` yalnız ilk oxuma zamanı bufer hovuzundan 4 KiB blok götürür; adi çərçivələr kopyalanmır. Boş vəziyyətdə heç bir oxuma/yazma buferi saxlanmır; boş gözləmə yalnız `AsyncReadable::readable()`-i əhatə edir, vaxt bitməsi davam edən `io.read` əməliyyatını ləğv etmir.
- Açıq mətnli və kTLS bağlantıları `into_idle` vasitəsilə `IdleState`-ə salınaraq `hio::idle::IdleTcpSet`-də saxlanıla bilər; `from_idle` sonrakı oxumaları bərpa edir və buferdə hələ bayt qaldıqda `WouldBlock` qaytarır. İlk açıq mətnli oxuma `recv_managed()`-dən keçir.
- `CancelHub` `pid % core_cnt` vasitəsilə `CancelReq`-i sessiyanın nüvəsinə yönləndirir; `CancelRegistry` yalnız 16 baytlıq açarlı MAC saxlayır, `derive_cancel_secret` isə açarı `pid`, bağlantı nəsli və protokol versiyasından vəziyyətsiz şəkildə törədir.
- `Shutdown` `watch_shutdown_with` və `hio::chan` bağlanma yayımı ilə oyanır; `wait()` dövri sorğu intervalından istifadə etmir.
- Müştəri tərəfi `connect_tcp` (Happy Eyeballs v2) və `connect_uds` bağlantı məntiqini vahidləşdirir; `PgReplClient` çıxış istiqamətli məntiqi surətləmə bağlantısı təqdim edir.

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
    // Oxunmağa hazır məlumat olmadıqda dərhal geri yazaraq gecikmiş təsdiqlənmənin qarşısını alın.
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

Çoxnüvəli işləmə mühiti üçün `#[hio::main(core_cnt = 2, mode = "each")]` istifadə edin; hər nüvə ünvanı paylaşmaq üçün eyni bağlama məntiqini icra edir. Tam nümunə üçün `examples/echo.rs` faylına baxın.

## API

### Dinləmə

- `Listener::bind_tcp`: `bind_reused` vasitəsilə TCP bağlanır; bir neçə nüvə eyni ünvanı bağlaya bilər.
- `Listener::bind_uds`: Unix domenli soket bağlanır; `uds_path(port)` PostgreSQL-in standart yolunu yaradır.
- `Listener::accept`: əlaqəni qəbul edir və lazımi olduqda `SSLRequest`/TLS danışıqlarını tamamlayaraq `Incoming::Conn` və ya `Incoming::Cancel` qaytarır.
- `Listener::serve`: sessiyaları ardıcıllıqla emal edir; paralel sessiyalar vahid şəkildə `anydb_net::CoreServer`-ə yönləndirilir.
- `NetCfg`: çərçivə kanalını, TLS-i, `TlsMode`-u, ləğv marşrutlaşdırmasını, başlanğıc gecikməsini və `TCP_NODELAY`-i (default olaraq aktiv) konfiqurasiya edir; `tcp_defer_accept`, `keep_alive` və `tcp_user_timeout` müvafiq olaraq `TCP_DEFER_ACCEPT`, `TCP_KEEP*` və `TCP_USER_TIMEOUT` parametrlərinə uyğundur və default olaraq hamısı söndürülmüşdür — arxa sistem müəyyən bir seçimi dəstəkləmədikdə yalnız debug loqu yazılır, bağlantı qəbulu dayandırılmır; `effective_tls_mode` faktiki tətbiq olunan siyasəti bildirir.
- Dinləyici `SO_RCVBUF`/`SO_SNDBUF` parametrlərini təyin etmir; qəbul və göndərmə buferləri kernelin avtomatik optimallaşdırmasına buraxılır.

### Sessiyalar

- `Conn::read_startup`: başlanğıc paketini oxuyur.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tipli çərçivələr üçün I/O əməliyyatları.
- `PgStream::buffered_in`: buferlənmiş, lakin hələ emal edilməmiş sorğu baytlarının sayı.
- `PgStream::pending_out`: yazılmağı gözləyən cavab baytlarının sayı.
- `Conn::into_idle` / `Conn::from_idle`: boş vəziyyətdəki bağlantı vəziyyətini çıxarır və bərpa edir; göndərmə və ya qəbul buferlərində hələ qalıq məlumat qaldıqda `PgStream::into_idle` `Error::IdleWouldBlock` qaytarır.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: açıq mətn, qarışıq və məcburi TLS; `Require` açıq mətnli başlanğıcı rədd edir və `28000`-ə əsaslanır.
- `TlsSource::pem` / `der`: sertifikat mənbəyi; PEM fayllarını və ya iş zamanı yaradılan DER formatını dəstəkləyir.
- `TlsAcceptorSlot::new` / `with_pool`: Bu nüvə üçün TLS qəbulçusu yaradır və bufer havuzunu paylaşır.
- `TlsAcceptorSlot::reload` / `install`: Sertifikatı yenidən yükləyir və ya əvəz edir.
- `TlsAcceptorSlot::arm_reload`: SIGHUP siqnalı alındıqda avtomatik isti əvəzləmə aparır.

### Ləğv və bağlama

- `CancelReq`: Sabit ölçülü POD; pid, açar uzunluğu və 256 baytlıq açar buferini ehtiva edir; `new` 4-dən 256-yədək baytı yoxlayır, `secret_slice` etibarlı prefiksi qaytarır.
- `CancelHub::new`: Hər nüvə üçün kilidsiz qəbul qutusu yaradır.
- `CancelHub::pid_for` / `owner_of` / `route`: pid əsasında tam `CancelReq`-u təyin edir, yerləşdirir və yönləndirir; `route_u32` köhnə sıfır açarlı çağırışlarla uyğundur.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Bu nüvədə sessiyanı qeydiyyata alır və sabit vaxt yoxlamasından istifadə edir; qeydlər yalnız 16 bayt MAC saxlayır; `register_u32` köhnə çağırışlarla uyğundur.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: `pid`, `conn_epoch` və protokol versiyasından vəziyyətsiz şəkildə `CancelKey` törədir; işləməyən sessiyaların açar saxlamasına ehtiyac yoxdur.
- `is_ktls_close_notify`: kTLS qeyd sərhədində `EIO`-nu aşkar edir.
- `serve_cancel`: Sessiyanın yerləşdiyi nüvədə ləğv sorğusunu emal edir; yoxlama uğursuz olduqda `AbortToken` tetiklənmir.
- `Shutdown`: Paylaşılan SIGINT/SIGTERM qəkilini və bağlama yayımını klonlayır; `wait` hadisə yönümlü şəkildə bloklayır, `trigger` isə əl ilə tetikləyir.

### Müştəri

- `connect_tcp`: Happy Eyeballs v2; əvvəlcə ikili yığın dəstəyi üçün host adını həll edir, sonra bağlantıları növbələşdirərək qurur.
- `connect_uds`: Lokal soketə qoşulur.
- `dial`: `Endpoint` əsasında bərabər paylanmayla seçir.
- `ReplCfg`, `PgReplClient`: `replication=database` ilə işə salınır, SCRAM-SHA-256 autentifikasiyasından istifadə edir və seçiləbilən istifadəçi məkanında TLS (açar çıxarılması daxil deyil) dəstəkləyir; `start_replication` `START_REPLICATION` mesajını göndərir və `CopyBothResponse`-ə qədər məlumatı istehlak edir, bundan sonra `XLogData`, `PrimaryKeepalive` və `StandbyStatusUpdate` mübadiləsi aparılır; `stream_mut` digər replikasiya əmrlərinin eyni çərçivə kanalından istifadə etməsinə imkan verir.

## Dizayn xüsusiyyətləri

Oxuma buferləri `BufPool`-dan icarəyə götürülür: ilk blok sabit şəkildə 4 KiB-dir; çərçivə bir-iki oxuma əməliyyatı daxilində gəlsə, birbaşa icarəyə götürülür və çərçivə-çərçivə kopyalama tələb olunmur. 64 KiB-lik havuz limitini aşan çərçivələr yığılma buferinə keçir və tutum cari ölçüyə görə ikiqat artır; oxumanın amortizasiya olunmuş mürəkkəbliyi O(n)-dir. Tam istehlakdan sonra 4-dən çox oxuma blokunu ehtiva edən buferlər sərbəst buraxılır. Yazma buferləri yeniləndikdən dərhal sonra qaytarılır; aktiv olmayan bağlantılar istifadəçi məkanında heç bir bufer saxlamır.

Yazmalar çərçivələr üzrə partiyalarla emal olunur. Partiya ilk bölmənin tutumunu aşdıqda, ilk bölməni bütövlükdə daha böyük buferə kopyalamaq əvəzinə ikinci bölmə açılır; yeniləmə əməliyyatı `hio_buf::IoPair` vasitəsilə hər iki bölməni tək `writev` çağırışına birgə təhvil verir, buna görə də boru xətti üzrə cavablar adətən yalnız bir sistem çağırışı tələb edir.

TLS konfiqurasiyası rustls tərəfindən `Arc` ilə saxlanılır — bu, həmin crate-də yeganə paylaşılan sərhəddir; bağlantı qurulduqdan sonra hər nüvə yalnız `Rc<TlsAcceptor>` və `Rc<BufPool>` saxlayır.

Ləğv sorğuları istənilən nüvəyə düşə bilər; `CancelHub` yalnız pid əsasında qəbul qutusunu seçir və heç bir kilid tətbiq etmir. Hədəf nüvə 16 bayt MAC-ı və ya törəmə açarı sabit vaxt müqayisəsi ilə yoxlayır və yalnız yoxlama uğurlu olduqda həmin nüvədəki `AbortSource` sessiyaya bildiriş göndərir.

Direkt TLS `MSG_PEEK`-dən istifadə edərək qəbul növbəsindən heç nə istehlak etmədən tək baytı aşkar edir; əl sıxma, autentifikasiya və replikasiya çərçivələri eyni `PgStream`-dən və hər nüvə üçün bufer havuzundan istifadə edir.

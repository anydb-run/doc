# anydb_pg_net

anydb-nin şəbəkə giriş qatı: hər hio iş nüvəsi TCP və Unix domen soketlərini müstəqil dinləyir, PostgreSQL başlanğıc danışıqlarını və TLS yeniləməsini tamamlayır, həmçinin təkrar istifadə oluna bilən çərçivə axınları, nüvələr arası ləğv marşrutlaşdırması və səlis söndürmə imkanı təmin edir.

[hio](https://atomgit.com/net3/hio) əsaslı bir nüvəli işlətmə mühitində isti yollar ipliklər arasında vəziyyət paylaşmır. Söndürmə siqnal watch-u və sıfır buferli bağlanma yayımı ilə idarə olunur, zaman sorğusu yoxdur.

## Xüsusiyyətlər

- Hər nüvə eyni TCP ünvanını `bind_reused` vasitəsilə dinləyir, nüvə bağlantıları müvafiq nüvə növbələrinə yönləndirilir; eyni interfeys `/tmp/.s.PGSQL.<port>` formatlı lokal soketləri də dəstəkləyir.
- Başlanğıc paketi əsas versiya 3-ün istənilən alt versiyasını qəbul edir; 3.2-dən yuxarı alt versiyalar serverin geri düşməsinə və `NegotiateProtocolVersion` göndərməsinə ötürülür, ötürmə qatı əvvəlcədən rədd etmir.
- `SSLRequest` yerində [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) versiyasına yenilənir, bağlantı həmin nüvənin `NetCore::shared_pool()` bufer hovuzunu paylaşır.
- İlk bayt `0x16` olduqda birbaşa TLS (`sslnegotiation=direct`) kimi emal edilir: əvvəlcə peek ilə yoxlama aparılır, baytlar nüvənin qəbul növbəsində qalır, TLS qatı birbaşa ClientHello oxuyur, prefiks birləşdirməyə və `SSLRequest` gözləməyə ehtiyac yoxdur.
- `hio`-nun `tls` xüsusiyyəti aktivləşdirildikdə kTLS istifadə olunur: danışıqlar tamamlandıqdan sonra trafik açarı nüvəyə ötürülür, istifadəçi vəziyyətindəki TLS vəziyyəti sıfırlanır; nüvənin qeyd sərhədlərində bildirdiyi `-EIO` (qarşı tərəfin `close_notify`-i) normal EOF kimi standartlaşdırılır.
- `NetCfg::tls_mode` `Disabled`, `Allow` və `Require` variantlarını təqdim edir: sertifikat konfiqurasiya edilmədikdə `Allow` avtomatik `Disabled` rejiminə keçir və sertifikatız işəsalma mümkündür; `Require` açıq mətnli `StartupMessage` üçün SQLSTATE `28000` qaytarır.
- TLS sertifikatları `TlsAcceptorSlot` vasitəsilə bir nüvəli rejimdə isti dəyişdirilir, SIGHUP faylların yenidən oxunmasını tetikləyir, davam edən danışıqlar köhnə sertifikatdan istifadə etməyə davam edir.
- `PgStream` yalnız ilk oxuma zamanı bufer hovuzundan 4 KiB blok kirayələyir, adi çərçivələr köçürülmür; boş vaxtda oxu və yazma buferləri saxlanılmır, boş gözləmə yalnız `AsyncReadable::readable()` əhatə edir və zaman aşımı davam edən `io.read` əməliyyatını ləğv etmir.
- Açıq mətnli və kTLS bağlantıları `into_idle` vasitəsilə `IdleState` rejiminə salınaraq `hio::idle::IdleTcpSet` daxilində park edilə bilər; `from_idle` sonrakı oxumaları bərpa edir, hələ buferlənmiş baytlar varsa `WouldBlock` qaytarır. Açıq mətnli bağlantılarda ilk oxuma `recv_managed()` vasitəsilə həyata keçirilir.
- `CancelHub` `pid % core_cnt` hesabına `CancelReq` paketlərini sessiyanın yerləşdiyi nüvəyə yönləndirir; `CancelRegistry` yalnız 16 baytlıq açarlı MAC saxlayır, `derive_cancel_secret` isə `pid`, bağlantı nəsli və protokol versiyasına əsasən açarı vəziyyətsiz şəkildə yarada bilir.
- `Shutdown` əməliyyatı `watch_shutdown_with` və `hio::chan` bağlanma yayımı ilə işə salınır, `wait()` isə sorğu intervalı təyin etmir.
- Müştərilər `connect_tcp` (Happy Eyeballs v2) və `connect_uds` vasitəsilə vahid şəkildə qoşulur; `PgReplClient` çıxış istiqamətli məntiqi replikasiya bağlantısı təqdim edir.

## İstifadə

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Başlanğıc paketindən sonra gələn hər bir protokol çərçivəsini əks etdirir.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Oxunacaq sorğu olmadıqda dərhal geri yazılır ki, gecikmiş ACK yaranmasın.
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

Çoxnüvəli işlətmədə `#[hio::main(core_cnt = 2, mode = "each")]` istifadə olunur; hər nüvə eyni bağlanma məntiqini icra edərək ünvanı təkrar istifadə edə bilər. Tam nümunə `examples/echo.rs` faylında yerləşir.

## İnterfeyslər

### Dinləmə

- `Listener::bind_tcp`: `bind_reused` ilə TCP bağlanır, bir neçə nüvə eyni ünvanı bağlaya bilər.
- `Listener::bind_uds`: Unix domen soket bağlanır; `uds_path(port)` PostgreSQL-in standart yolunu verir.
- `Listener::accept`: bağlantını qəbul edir və zərurətə görə `SSLRequest`/TLS danışıqlarını tamamlayaraq `Incoming::Conn` və ya `Incoming::Cancel` qaytarır.
- `Listener::serve`: hər bir sessiyanı yerində emal edir; paralel sessiyalar vahid şəkildə `anydb_net::CoreServer` tərəfindən idarə olunur.
- `NetCfg`: çərçivə kanallarını, TLS-i, `TlsMode`-u, ləğv marşrutlaşdırmasını, başlanğıc gecikməsini və `TCP_NODELAY`-ı (default olaraq aktiv) konfiqurasiya edir; `tcp_defer_accept`, `keep_alive` və `tcp_user_timeout` müvafiq olaraq `TCP_DEFER_ACCEPT`, `TCP_KEEP*` və `TCP_USER_TIMEOUT` seçimlərinə uyğunlaşır, default olaraq söndürülür və seçim arxa ucu tərəfindən dəstəklənmirsə, yalnız debug loqu qeyd edilir, qəbul dayandırılmır; `effective_tls_mode` həqiqətən tətbiq olunan siyasəti göstərir.
- Dinləmə `SO_RCVBUF`/`SO_SNDBUF` təyin etmir və qəbul-yazma buferlərinin nüvə tərəfindən avtomatik optimallaşdırılmasına imkan verir.

### Sessiya

- `Conn::read_startup`: başlanğıc paketini oxuyur.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tipləşdirilmiş çərçivə oxuma və yazma əməliyyatları.
- `PgStream::buffered_in`: buferlənmiş, lakin hələ istehlak edilməmiş sorğu baytlarının sayı.
- `PgStream::pending_out`: flush gözləyən cavab baytlarının sayı.
- `Conn::into_idle` / `Conn::from_idle`: boş bağlantının söndürülməsi və bərpası; `PgStream::into_idle` hələ qəbul və ya yazma buferi qaldıqda `Error::IdleWouldBlock` qaytarır.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: açıq mətn, qarışıq və məcburi TLS rejimləri; `Require` açıq mətnli başlanğıcı rədd edir və `28000` SQLSTATE-ına uyğunlaşdırılır.
- `TlsSource::pem` / `der`：Sertifikat mənbəyi; PEM fayllarını və işləmə vaxtı yaradılan DER formatını dəstəkləyir.
- `TlsAcceptorSlot::new` / `with_pool`：Bu nüvə üçün acceptor yaradır və bufer hovuzunu paylaşır.
- `TlsAcceptorSlot::reload` / `install`：Sertifikatı yenidən oxuyur və ya əvəz edir.
- `TlsAcceptorSlot::arm_reload`：SIGHUP zamanı avtomatik isti dəyişdirmə.

### Ləğv və söndürmə

- Sabit uzunluqlu POD; pid, açar uzunluğu və 256 baytlıq açar buferini daşıyır; `new` 4–256 bayt aralığını yoxlayır, `secret_slice` isə etibarlı prefiksi götürür.
- `CancelHub::new`：Hər nüvə üçün kilidsiz qəbul qutusu yaradır.
- `CancelHub::pid_for` / `owner_of` / `route`：pid əsasında tam `CancelReq` paketini ayırır, tapır və yönləndirir; `route_u32` köhnə, sıfır açarlı çağırışlarla uyğundur.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：Bu nüvə sessiyasının qeydiyyatı və sabit müddətli yoxlama; qeydlər yalnız 16 bayt MAC saxlayır; `register_u32` köhnə çağırışlarla uyğundur.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：`pid`, `conn_epoch` və protokol versiyası əsasında vəziyyətsiz şəkildə `CancelKey` törədir; boş sessiyaların açar saxlamasına ehtiyac yoxdur.
- `is_ktls_close_notify`：kTLS qeydlərinin sərhədindəki `EIO`-nu tanıyır.
- `serve_cancel`：Sessiyanın yerləşdiyi nüvədə ləğv sorğularını emal edir; yoxlama uğursuz olduqda `AbortToken` tetiklənmir.
- Paylaşılan SIGINT/SIGTERM kilidlərini və bağlanma yayımını klonlayır; `wait` hadisə əsaslı gözləyir, `trigger` isə əl ilə tetikləyir.

### Müştəri

- `connect_tcp`：Happy Eyeballs v2; ad əvvəlcə hər iki protokol üzrə həll edilir, sonra isə növbələşdirilmiş yarış aparılır.
- `connect_uds`：Yerli soketə qoşulma.
- `Endpoint` əsasında vahid seçim.
- `replication=database` ilə işə salınır, SCRAM-SHA-256 autentifikasiyasından keçir və istəğe bağlı istifadəçi rejimi TLS-dən istifadə edə bilər (açar çıxarılması aktivləşdirilmir); `start_replication` `START_REPLICATION` göndərir və `CopyBothResponse`-ə qədər məlumatları emal edir, bundan sonra `XLogData`, `PrimaryKeepalive` və `StandbyStatusUpdate` göndərir və qəbul edir; `stream_mut` digər replikasiya əmrlərinin eyni çərçivə kanalından istifadə etməsinə imkan verir.

## Dizaynın əsas cəhətləri

Oxuma buferi `BufPool`-dan icarəyə götürülür: ilk blok sabit 4 KiB ölçüsündədir; bir çərçivə bir və ya iki oxuma əməliyyatında çatdıqda birbaşa icarəyə götürülür və çərçivədən-çərçivəyə köçürmə baş vermir. 64 KiB hovuz limitini aşan çərçivələr yığılma buferinə keçir, tutumu isə cari ölçünün ikiqatına qədər artırılır; oxuma amortizasiya olunmuş O(n) zaman tələb edir. Tamamilə emal edildikdən sonra 4-dən çox oxuma blokunu ehtiva edən buferlər sərbəst buraxılır; yazma buferi flush edildikdən dərhal sonra qaytarılır və boş bağlantılar istifadəçi rejimi buferlərini tutmur.

Yazma tərəfi çərçivələri partiyalar şəklində yığır. Partiyanın həcmi ilk seqmentin tutumunu aşdıqda ikinci seqment açılır və ilk seqment artıq daha böyük buferə bütövlükdə köçürülmür; flush zamanı `hio_buf::IoPair` vasitəsilə hər iki seqment bir dəfə `writev`-ə təhvil verilir, buna görə də pipeline cavabı adətən yalnız bir sistem çağırışı yaradır.

TLS konfiqurasiyası rustls tərəfindən `Arc` vasitəsilə saxlanılır; bu, həmin crate-də yeganə paylaşım sərhədidir. Bağlantı yaradıldıqdan sonra hər nüvə yalnız `Rc<TlsAcceptor>` və `Rc<BufPool>` saxlayır.

Ləğv sorğuları istənilən nüvəyə düşə bilər; `CancelHub` yalnız pid əsasında qəbul qutusu seçir və kilid tətbiq etmir. Hədəf nüvə 16 bayt MAC-ı və ya törədilmiş açarı sabit müddətli müqayisə ilə yoxlayır; yoxlama uğurlu olduqdan sonra yalnız həmin nüvədəki `AbortSource` sessiyaya bildiriş göndərir.

Birbaşa TLS yalnız `MSG_PEEK` vasitəsilə bir baytı nəzərdən keçirir və qəbul növbəsindən heç nə istehlak etmir; əl sıxma, autentifikasiya və replikasiya çərçivələri eyni `PgStream` və nüvə əsaslı bufer hovuzundan istifadə edir.

# anydb_pg_net

anydb-ийн сүлжээний нэвтлэх давхарга: hio ажиллагчийн kernel бүр TCP болон Unix domain socket-ийг тус тус мэдэх, PostgreSQL-ийн эхлүүлэх зөвшөөрөл болон TLS нэмэгдлийг гүйцэтгэж, дахин ашиглах frame flow, kernel хооронд цуулах зам болон амартай хаях чадварыг саналаа.

[hio](https://atomgit.com/net3/hio) дээр суурилсан нэг kernel runtime; халуун зам thread-ийн хооронд аль ч төлөв хуваалцдаггүй. Хаялтын үйл ажиллалтад signal мэдэх болон тэг buffer-тай хаях broadcast түлхүүрлэнэ — тоолох шаардлагагүй.

## Онцлогууд

- kernel бүр `bind_reused`-ээр ижил TCP хаягийг мэднэ; kernel холболтыг тус бүрийн mөр рүү хуваах. Ижил interface мөн `/tmp/.s.PGSQL.<port>` хэлбэртэй орон нутгийн socket-ийг дэмждэг.
- Эхлүүлэх package гол version 3-ын аль ч дараах version-ийг хүлээн зөвшөөрнө; 3.2-ээс дээш дараах version-ийг server буцаах байдлаар зохигоно, server нь `NegotiateProtocolVersion` илгээх. Дамжуулалтын давхарга урьдчилан таслахгүй.
- `SSLRequest` дунд [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) болгон нэмэгдэнэ; холболт kernel бүрийн `NetCore::shared_pool()` buffer pool-ыг хуваалцдаг.
- Эхний byte нь `0x16` байхад шууд TLS (`sslnegotiation=direct`) гэж тодорхойлно: эхлээд peek хийж, эдгээр byte-үүдийг kernel-ийн хүлээх mөр дэх хадгалах; TLS давхарга ClientHello-ийг шууд уншина, prefix нийлүүлэх эсвэл `SSLRequest`-ийг хүлээх шаардлагагүй.
- `hio`-ийн `tls` feature-ийг нээсний дараа урсгал kTLS-ээр дамжина: handshake бүтэхэд урсалын түлхүүрийг kernel-д орлогоо, хэрэглэгчийн төлөвийн TLS status-ийг тэглэнэ; kernel бичлэгийн хилт (эсрэг талын `close_notify`) илэрхийлэх `-EIO`-ийг цэвэр EOF болгон нэгдүүлнэ.
- `NetCfg::tls_mode` нь `Disabled`, `Allow`, `Require`-ийг саналаа: certificate тогтоосонгүй үед `Allow` нь `Disabled` болж буурна, certificate-гүй эхлүүлэлтийг дэмжинэ; толь `StartupMessage`-ийн хувьд `Require` нь SQLSTATE `28000`-ийг буцаана.
- TLS certificate-ийг `TlsAcceptorSlot`-ээр kernel-ээр нь халуун сольц хийнэ; SIGHUP файлаа дахин уншихыг үүсгэнэ, харин явж буй handshake хуучин certificate-ийг хэрэглэж үргэлжилнэ.
- `PgStream` анхны уншилт үед л buffer pool-оос 4 KiB блок зээлнэ; ердийн frame-үүдийг хуулахгүй. Амар үед унших бичих buffer-г хадгалдаггүй; амар үеийн хүлээлт зөвхөн `AsyncReadable::readable()`-ийг бүглэнэ, хугацаа дуусах явж буй `io.read`-ийг цуулахгүй.
- Толь холболт болон kTLS холболт хоёулаа `into_idle`-ээр `IdleState` болгон хуурч, `hio::idle::IdleTcpSet`-д байрлуулаа; `from_idle` дараах уншлалтыг сэргээж, buffer-д byte үлдсэн үед `WouldBlock`-ийг буцаана. Анхны толь уншилт `recv_managed()`-ээр дамжина.
- `CancelHub` нь `pid % core_cnt`-ээр `CancelReq`-ийг сессийн kernel рүү замлуулна; `CancelRegistry` зөвхөн 16 byte-тай түлхүүртэй MAC-ийг хадгална, `derive_cancel_secret` нь `pid`, холболтын үед, protocol version-ээс төлөвгүйгээр түлхүүр үүсгэнэ.
- `Shutdown` нь `watch_shutdown_with` болон `hio::chan` хаях broadcast-ээр сэргээнэ; `wait()` нь polling хугацаа ашиглахгүй.
- Клиент нь `connect_tcp` (Happy Eyeballs v2) болон `connect_uds`-ийн залгаа логикоо нэгтгэнэ; `PgReplClient` гадагшаа logical replication холболтыг саналаа.

## Хэрэглээ

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Эхлэлийн багцаас хойш ирсэн протоколын бүх фреймыг дуурайна.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Унших data байхгүй үед шууд буцаах бичих, хоцролттай баталгаажуулалтаас зайлсхийх.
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

Олон kernel runtime-ийн хувьд `#[hio::main(core_cnt = 2, mode = "each")]`-ийг хэрэглэнэ; kernel бүр ижил bind логикоо гүйцэтгэн хаягийг хуваалцна. Бүтэн жишээ нь `examples/echo.rs`-д харна.

## API

### Сонсох

- `Listener::bind_tcp`: `bind_reused`-ээр TCP bind хийнэ; олон kernel ижил хаягийг bind хийж чадна.
- `Listener::bind_uds`: Unix domain socket-ийг bind хийнэ; `uds_path(port)` PostgreSQL-ийн анхны замыг үүсгэнэ.
- `Listener::accept`: холболтыг хүлээн авч, шаардлагатай бол `SSLRequest`/TLS хэлэлцээрийг дуусгаж, `Incoming::Conn` эсвэл `Incoming::Cancel` буцаана.
- `Listener::serve`: сессийг дарааллаар боловсруулна; параллель сессийг `anydb_net::CoreServer`-д нэгтгэн замлуулна.
- `NetCfg`: frame channel, TLS, `TlsMode`, цуулах зам, эхлүүлэх хугацаа дуусах болон `TCP_NODELAY`-ийг тогтоох (анхны байдлаар идэвхтэй); `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout` нь тус тус `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT`-д харгалзан, бүгд анхны байдлаар унтаж — арын тал аль нэг сонголыг дэмжээгүй үед зөвхөн debug лог бичих, холболт хүлээхийг зогсоохгүй; `effective_tls_mode` нь үнэ бүтэн үйлчилж буй strategy-ийг тайлбарлана.
- Listener `SO_RCVBUF`/`SO_SNDBUF`-ийг тогтоохгүй; хүлээх болон илгээх buffer-ыг kernel-ийн автоматаар тохируулахдаа оргоно.

### Сеансууд

- `Conn::read_startup`: эхлүүлэх data packet-ийг уншина.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: төрлөөтэй frame-ийн I/O.
- `PgStream::buffered_in`: buffer-д хадгалагдаж боловсруулагдаагүй хүсэлтийн byte-ийн тоо.
- `PgStream::pending_out`: flush болох хүлээгдэж буй хариугийн byte-ийн тоо.
- `Conn::into_idle` / `Conn::from_idle`: амар холболтын төлөвийг гаргаж сэргээх; илгээх эсвэл хүлээх buffer-д үлдэгдэл data үлдсэн үед `PgStream::into_idle` нь `Error::IdleWouldBlock`-ийг буцаана.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: толь, хольц, хүчтэй TLS; `Require` нь толь эхлүүлэлтийг таслан `28000` руу харгалзуулна.
- `TlsSource::pem` / `der`: гэрчилгээний эх; PEM файл эсвэл ажиллах үед үүсгэсэн DER-ийг дэмждэг.
- `TlsAcceptorSlot::new` / `with_pool`: Энэ цөмийн хувьд TLS хүлээн авагчийг үүсгэнэ, буферийн пулыг хуваалцана.
- `TlsAcceptorSlot::reload` / `install`: Гэрчилгээг дахин ачаалж эсвэл солино.
- `TlsAcceptorSlot::arm_reload`: SIGHUP ирэхэд автоматаар халуун солилт хийнэ.

### Цуцлалт ба хаалт

- `CancelReq`: Тогтмол хэмжээтэй POD; pid, нууц үгийн урт болон 256 байтын нууц буфер агуулна; `new` 4-256 байтыг шалгана, `secret_slice` хүчинтэй урд хэсгийг буцаана.
- `CancelHub::new`: Цөм бүрийн хувьд түгжээгүй хүлээн авах сандар үүсгэнэ.
- `CancelHub::pid_for` / `owner_of` / `route`: PID-ээр бүрэн `CancelReq`-ийг хуваарилаж, байрлалыг тогтоон, чиглүүлнэ; `route_u32` нь нууц үггүй хуучин дуудлагатай нийцнэ.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Тогтмол хугацааны шалгалтаар энэ цөм дээр суутгалыг бүртгэнэ; бичлэг зөвхөн 16 байтын MAC хадгална; `register_u32` нь хуучин дуудлагатай нийцнэ.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: `pid`, `conn_epoch` болон протоколын хувилбараас төлөвгүйгээр `CancelKey`-ийг гарган авна; идэвхгүй суутгалын нууц үгийг хадгалах шаардлагагүй.
- `is_ktls_close_notify`: kTLS-ийн бүртгэлийн зааг дээр `EIO`-г илрүүлнэ.
- `serve_cancel`: Суутгал байрлаж буй цөм дээр цуцлалтын хүсэлтийг боловсруулна; шалгалт бүтэлгүйтсэн тохиолдолд `AbortToken` идэвхжихгүй.
- `Shutdown`: Хуваалцсан SIGINT/SIGTERM түгжээ болон хаалтын мэдэгдлийг хуулна; `wait` нь үйл явдлаар удирдагдсан блоклолд, `trigger` нь гараар идэвхжүүлнэ.

### Захиалагч

- `connect_tcp`: Happy Eyeballs v2; эхлээд хостын нэрийг тайлбарлан хоёр стекийг дэмжиж, дараа нь холболтуудыг ээлжлэн байгуулна.
- `connect_uds`: Локаль сокеттой холбогдоно.
- `dial`: `Endpoint`-д тулгуурлан жигд сонгоно.
- `ReplCfg`, `PgReplClient`: `replication=database`-аар эхлүүлж, SCRAM-SHA-256 баталгаажуулалтыг ашиглана; хэрэглэгчийн орон зайн TLS-ийг (нууц гаргахгүйгээр) сонголтоор ашиглаж болно; `start_replication` нь `START_REPLICATION`-ийг илгээж, `CopyBothResponse` хүртэл уншина, дараа нь `XLogData`, `PrimaryKeepalive` болон `StandbyStatusUpdate`-ыг солилцоно; `stream_mut` нь бусад репликацийн командыг ижил фреймийн сувгийг хуваалцуулж ашиглах боломжийг олгоно.

## Зохиомжийн онцлогууд

Уншилтын буферыг `BufPool`-оос түрээслэнэ: эхний блокийг 4 KiB гэж тогтооно; фрейм нэгээс хоёр уншилтын дотор ирвэл шууд зээлж, фрейм бүрээр хуулах шаардлагагүй. 64 KiB пулын хязгаарыг давсан фреймүүд хайрцагны буфер рүү шилжинэ; багтаамж нь одоогийн хэмжээнээс хоёр дахин нэмэгдэнэ, уншилтын тархсан нарийвчлал O(n) байна; бүрэн хэрэглэсний дараа 4-өөс илүү уншилтын блок агуулсан буферыг суллах болно. Бичилтийн буферыг шинэчлэсний дараа шууд буцааж, идэвхгүй холболт хэрэглэгчийн орон зайн ямар ч буфер хадгалдаггүй.

Бичилтийг фреймээр багцлан боловсруулна. Багц эхний сегментийн багтаамжаас хэтэрсэн тохиолдолд эхний сегментийг бүхэлд нь том буфер рүү хуулахын оронд хоёрдугаар сегмент нээнэ; шинэчлэлтийн үйлдэл `hio_buf::IoPair` ашиглан хоёр сегментийг нэг `writev`-д дамжуулдаг тул конвейерчилсэн хариу үйлдэл ихэвчлэн ганц системийн дуудлагаар дуусна.

TLS тохиргоог rustls `Arc`-аар барина — энэ бол уг crate-д байгаа цорын ганц хуваалцах зааг; холболт байгуулагдсаны дараа цөм бүр зөвхөн `Rc<TlsAcceptor>` болон `Rc<BufPool>`-ыг хадгална.

Цуцлалтын хүсэлт дурын цөмд ирж болно; `CancelHub` зөвхөн pid-ээр хүлээн авах сандарыг сонгож, ямар ч түгжээ оруулахгүй. Зорилтын цөм нь 16 байтын MAC эсвэл гарган авсан нууц үгийг тогтмол хугацааны харьцуулалтаар баталгаажуулна; баталгаажалт амжилттай болсноос хойш л тухайн цөмийн `AbortSource` суутгалд мэдэгдэл илгээнэ.

Шууд TLS `MSG_PEEK` ашиглан нэг байтыг хүлээн авах дарааллаас хэрэглэлгүйгээр илрүүлнэ; гарын үсэг зурах, баталгаажуулах болон репликацийн фреймүүд ижил `PgStream` болон цөм бүрийн буферийн пулыг хуваалцан ашиглана.

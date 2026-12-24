# anydb_pg_net

Lapisan akses jaringan anydb: setiap inti kerja hio akan secara independen memantau soket TCP dan domain Unix, menyelesaikan negosiasi startup PostgreSQL dan peningkatan TLS, serta menyediakan aliran terframing yang dapat digunakan kembali, perutean pembatalan lintas-inti, dan kemampuan penutupan yang elegan.

Runtime inti tunggal berbasis [hio](https://atomgit.com/net3/hio); jalur panas tidak berbagi status apa pun di antara thread. Penutupan didorong oleh pemantauan sinyal dan siaran penutupan buffer nol—tanpa perlu polling berkala.

## Fitur

- Setiap inti memantau alamat TCP yang sama melalui `bind_reused`; kernel mendistribusikan koneksi ke antrean masing-masing inti. Antarmuka yang sama juga mendukung soket lokal seperti `/tmp/.s.PGSQL.<port>`.
- Paket startup menerima versi minor apa pun dari versi utama 3; versi minor di atas 3.2 akan diserahkan kepada server untuk penanganan fallback, dan server akan mengirimkan `NegotiateProtocolVersion`. Lapisan transmisi tidak akan menolaknya lebih awal.
- `SSLRequest` akan ditingkatkan secara in-place ke [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); koneksi berbagi pool buffer `NetCore::shared_pool()` dari masing-masing inti.
- Ketika byte pertama adalah `0x16`, ini adalah TLS langsung (`sslnegotiation=direct`): lakukan peek terlebih dahulu agar byte-byte ini tetap berada di antrean penerimaan kernel; lapisan TLS langsung membaca ClientHello, tanpa perlu menggabungkan awalan atau menunggu `SSLRequest`.
- Setelah fitur `tls` pada `hio` diaktifkan, lalu lintas menggunakan kTLS: setelah handshake selesai, kunci lalu lintas diserahkan ke kernel dan status TLS di user-space dinolkan; `-EIO` yang dilaporkan kernel pada batas rekaman (`close_notify` dari pihak lawan) akan dinormalisasi menjadi EOF yang bersih.
- `NetCfg::tls_mode` menyediakan `Disabled`, `Allow`, dan `Require`: saat sertifikat tidak dikonfigurasi, `Allow` akan diturunkan menjadi `Disabled`, sehingga mendukung startup tanpa sertifikat; untuk `StartupMessage` teks biasa, `Require` akan mengembalikan SQLSTATE `28000`.
- Sertifikat TLS dapat diganti secara panas per inti melalui `TlsAcceptorSlot`; SIGHUP memicu pembacaan ulang file, sementara handshake yang sedang berlangsung terus menggunakan sertifikat lama.
- `PgStream` hanya meminjam satu blok 4 KiB dari pool buffer saat pembacaan pertama; frame biasa tidak akan disalin. Saat idle, tidak memegang buffer baca atau tulis apa pun; penantian idle hanya membungkus `AsyncReadable::readable()`, dan timeout tidak akan membatalkan `io.read` yang sedang berlangsung.
- Baik koneksi teks biasa maupun koneksi kTLS dapat didehidrasi menjadi `IdleState` melalui `into_idle`, dan diparkir di `hio::idle::IdleTcpSet`; `from_idle` akan melanjutkan pembacaan berikutnya, dan mengembalikan `WouldBlock` jika masih ada byte di buffer. Pembacaan teks biasa pertama akan melewati `recv_managed()`.
- `CancelHub` merutekan `CancelReq` ke inti sesi melalui `pid % core_cnt`; `CancelRegistry` hanya menyimpan MAC 16 byte ber-kunci, sedangkan `derive_cancel_secret` menurunkan kunci secara stateless dari `pid`, generasi koneksi, dan versi protokol.
- `Shutdown` dibangkitkan oleh `watch_shutdown_with` dan siaran penutupan `hio::chan`; `wait()` tidak menggunakan interval polling.
- Klien menyatukan logika dial-up `connect_tcp` (Happy Eyeballs v2) dan `connect_uds`; `PgReplClient` menyediakan koneksi replikasi logis keluar.

## Penggunaan

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Mengecho setiap frame protokol setelah paket startup.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Saat tidak ada data yang menunggu untuk dibaca, segera tulis kembali untuk menghindari penundaan konfirmasi.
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

Untuk runtime multi-inti, gunakan `#[hio::main(core_cnt = 2, mode = "each")]`; setiap inti menjalankan logika binding yang sama untuk berbagi alamat. Lihat `examples/echo.rs` untuk contoh lengkap.

## API

### Mendengarkan

- `Listener::bind_tcp`: mengikat TCP melalui `bind_reused`; beberapa inti dapat mengikat alamat yang sama.
- `Listener::bind_uds`: mengikat soket domain Unix; `uds_path(port)` menghasilkan jalur default PostgreSQL.
- `Listener::accept`: menerima koneksi dan menyelesaikan negosiasi `SSLRequest`/TLS sesuai kebutuhan, mengembalikan `Incoming::Conn` atau `Incoming::Cancel`.
- `Listener::serve`: memproses setiap sesi secara berurutan; sesi konkuren semuanya didistribusikan ke `anydb_net::CoreServer`.
- `NetCfg`: mengonfigurasi saluran framing, TLS, `TlsMode`, perutean pembatalan, timeout startup, dan `TCP_NODELAY` (aktif secara default); `tcp_defer_accept`, `keep_alive`, dan `tcp_user_timeout` masing-masing sesuai dengan `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, dan `TCP_USER_TIMEOUT`, semuanya dinonaktifkan secara default—jika backend tidak mendukung suatu opsi, hanya log debug yang dicatat tanpa menghentikan penerimaan koneksi; `effective_tls_mode` melaporkan kebijakan yang benar-benar berlaku.
- Listener tidak mengatur `SO_RCVBUF`/`SO_SNDBUF`; buffer penerimaan dan pengiriman diserahkan ke kernel untuk penyesuaian otomatis.

### Sesi

- `Conn::read_startup`: membaca paket data startup.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O frame bertipe.
- `PgStream::buffered_in`: jumlah byte permintaan yang telah di-buffer tetapi belum diproses.
- `PgStream::pending_out`: jumlah byte respons yang menunggu untuk di-flush.
- `Conn::into_idle` / `Conn::from_idle`: mengekstrak dan memulihkan status koneksi idle; jika masih ada data sisa di buffer pengiriman atau penerimaan, `PgStream::into_idle` mengembalikan `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: teks biasa, campuran, dan TLS wajib; `Require` menolak startup teks biasa dan memetakannya ke `28000`.
- `TlsSource::pem` / `der`: sumber sertifikat, mendukung file PEM atau DER yang dibuat saat runtime.
- `TlsAcceptorSlot::new` / `with_pool`: membuat TLS akseptor untuk inti ini, memakai pool buffer bersama.
- `TlsAcceptorSlot::reload` / `install`: memuat ulang atau mengganti sertifikat.
- `TlsAcceptorSlot::arm_reload`: penggantian panas otomatis saat menerima SIGHUP.

### Pembatalan dan Penutupan

- `CancelReq`: POD berukuran tetap, berisi pid, panjang kunci, dan buffer kunci 256 byte; `new` memvalidasi 4 hingga 256 byte, `secret_slice` mengembalikan prefix valid.
- `CancelHub::new`: membuat inbox tanpa lock untuk setiap inti.
- `CancelHub::pid_for` / `owner_of` / `route`: mengalokasikan, melokalisasi, dan merutekan `CancelReq` lengkap berdasarkan pid; `route_u32` kompatibel dengan panggilan kunci-nol versi lama.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: mendaftarkan sesi di inti ini dengan verifikasi waktu konstan; entri hanya menyimpan MAC 16 byte; `register_u32` kompatibel dengan panggilan versi lama.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: menurunkan `CancelKey` secara stateless dari `pid`, `conn_epoch`, dan versi protokol; sesi idle tidak perlu menyimpan kunci.
- `is_ktls_close_notify`: mendeteksi `EIO` di batas record kTLS.
- `serve_cancel`: memproses permintaan pembatalan di inti tempat sesi berada; kegagalan verifikasi tidak memicu `AbortToken`.
- `Shutdown`: menyalin latch SIGINT/SIGTERM bersama dan broadcast penutupan; `wait` memblok secara event-driven, `trigger` memicu secara manual.

### Klien

- `connect_tcp`: Happy Eyeballs v2, terlebih dahulu memarsing nama host untuk mendukung dual-stack, lalu membangun koneksi secara bergantian.
- `connect_uds`: menghubungkan ke socket lokal.
- `dial`: pemilihan merata berdasarkan `Endpoint`.
- `ReplCfg`, `PgReplClient`: memulai dengan `replication=database`, menggunakan autentikasi SCRAM-SHA-256, TLS userspace opsional (tanpa key extraction); `start_replication` mengirim `START_REPLICATION` dan mengonsumsi hingga `CopyBothResponse`, kemudian bertukar `XLogData`, `PrimaryKeepalive`, dan `StandbyStatusUpdate`; `stream_mut` memungkinkan perintah replikasi lain mereuse jalur frame yang sama.

## Sorotan Desain

Buffer baca disewa dari `BufPool`: blok pertama tetap 4 KiB; jika frame tiba dalam satu-dua kali baca, langsung dipinjam tanpa perlu salin per frame. Frame yang melebihi batas pool 64 KiB jatuh ke buffer heap, kapasitasnya tumbuh dua kali lipat berdasarkan ukuran saat ini, kompleksitas amortized baca O(n); setelah konsumsi penuh, buffer dengan lebih dari 4 blok baca akan dilepaskan. Buffer tulis dikembalikan segera setelah flush, koneksi idle tidak menahan buffer userspace apa pun.

Penulisan diproses per batch per frame. Jika batch melebihi kapasitas segmen pertama, segmen kedua dibuka, tanpa menyalin segmen pertama secara utuh ke buffer yang lebih besar; operasi flush menyerahkan kedua segmen sekaligus ke satu `writev` melalui `hio_buf::IoPair`, sehingga respons pipeline umumnya hanya memerlukan satu system call.

Konfigurasi TLS dipegang oleh rustls dengan `Arc`—ini adalah batas berbagi satu-satunya di crate ini; setelah koneksi terjalin, setiap inti hanya menahan `Rc<TlsAcceptor>` dan `Rc<BufPool>`.

Permintaan pembatalan dapat jatuh di inti mana pun; `CancelHub` memilih inbox hanya berdasarkan pid, tanpa lock apa pun. Inti tujuan memverifikasi MAC 16 byte atau kunci turunan melalui perbandingan waktu konstan, dan hanya setelah verifikasi lolos, `AbortSource` di inti tersebut memberi tahu sesi.

TLS langsung menggunakan `MSG_PEEK` untuk mengintip satu byte tanpa mengonsumsi antrean terima; handshake, autentikasi, dan frame replikasi semuanya mereuse `PgStream` yang sama serta pool buffer per inti.

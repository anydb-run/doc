# anydb_pg_net

Lapisan akses jaringan anydb: setiap core kerja hio secara independen mendengarkan socket TCP dan Unix domain, menyelesaikan negosiasi startup PostgreSQL dan upgrade TLS, serta menyediakan aliran ber-frame yang dapat digunakan kembali, routing pembatalan lintas-core, dan shutdown yang elegan.

Runtime satu-core berbasis [hio](https://atomgit.com/net3/hio), jalur panas tidak berbagi state lintas-thread. Shutdown didorong oleh signal watch dan siaran penutupan zero-buffer, tanpa polling berkala.

## Fitur

- Setiap core menggunakan `bind_reused` untuk mendengarkan alamat TCP yang sama; kernel mendistribusikan koneksi ke antrean masing-masing core. Antarmuka yang sama juga mendukung socket lokal dalam format `/tmp/.s.PGSQL.<port>`.
- Paket startup menerima versi minor apa pun dari versi mayor 3; versi minor di atas 3.2 diserahkan ke sisi server untuk fallback dan mengirimkan `NegotiateProtocolVersion`, lapisan transmisi tidak menolaknya lebih awal.
- `SSLRequest` di-upgrade in-place menjadi [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), koneksi berbagi pool buffer `NetCore::shared_pool()` milik core tersebut.
- Ketika byte pertama adalah `0x16`, diproses sebagai TLS langsung (`sslnegotiation=direct`): terlebih dahulu dilakukan peek, byte tetap di antrean penerimaan kernel, lapisan TLS langsung membaca ClientHello tanpa perlu menyisipkan prefix atau menunggu `SSLRequest`.
- Setelah fitur `tls` pada `hio` diaktifkan, menggunakan kTLS: setelah handshake selesai, kunci lalu lintas diserahkan ke kernel, state TLS user-space di-reset; `-EIO` (dari `close_notify` pihak lawan) yang dilaporkan kernel di batas record dinormalisasi menjadi EOF normal.
- `NetCfg::tls_mode` menyediakan `Disabled`, `Allow`, `Require`: jika sertifikat tidak dikonfigurasi, `Allow` turun menjadi `Disabled`, dapat startup tanpa sertifikat; `Require` mengembalikan SQLSTATE `28000` untuk `StartupMessage` plaintext.
- Sertifikat TLS dapat diganti panas di satu core melalui `TlsAcceptorSlot`; SIGHUP memicu pembacaan ulang file, handshake yang sedang berlangsung tetap menggunakan sertifikat lama.
- `PgStream` baru meminjam blok 4 KiB dari pool buffer saat pembacaan pertama; frame normal tidak disalin. Saat idle, tidak memegang buffer baca-tulis; penantian idle hanya membungkus `AsyncReadable::readable()`, timeout tidak membatalkan `io.read` yang sedang berlangsung.
- Koneksi plaintext dan kTLS dapat didehidrasi menjadi `IdleState` dengan `into_idle`, lalu diparkir ke `hio::idle::IdleTcpSet`; `from_idle` melanjutkan pembacaan berikutnya, jika masih ada byte di buffer akan mengembalikan `WouldBlock`. Pembacaan pertama plaintext menggunakan `recv_managed()`.
- `CancelHub` merutekan `CancelReq` ke core tempat sesi berada berdasarkan `pid % core_cnt`; `CancelRegistry` hanya menyimpan keyed MAC 16 byte, `derive_cancel_secret` dapat menurunkan kunci secara stateless berdasarkan `pid`, generasi koneksi, dan versi protokol.
- `Shutdown` diaktifkan oleh `watch_shutdown_with` dan `hio::chan` untuk menghentikan broadcast, sedangkan `wait()` tidak mengatur interval polling.
- Klien secara terpadu melakukan koneksi menggunakan `connect_tcp` (Happy Eyeballs v2) dan `connect_uds`; `PgReplClient` menyediakan replikasi logika koneksi keluar.

## Penggunaan

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Setiap frame protokol setelah paket startup yang di-echo.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Jika tidak ada permintaan yang menunggu untuk dibaca, langsung tulis balasan untuk menghindari penundaan ACK.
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

Saat dijalankan di multi-core, gunakan `#[hio::main(core_cnt = 2, mode = "each")]`; setiap core dapat menjalankan logika binding yang sama sehingga alamat dapat digunakan kembali. Contoh lengkapnya ada di `examples/echo.rs`.

## Antarmuka

### Mendengarkan

- `Listener::bind_tcp`: `bind_reused` mengikat TCP, dan beberapa core dapat mengikat alamat yang sama.
- `Listener::bind_uds`: Mengikat Unix domain socket; `uds_path(port)` memberikan jalur default PostgreSQL.
- `Listener::accept`: Menerima koneksi dan menyelesaikan negosiasi `SSLRequest`/TLS sesuai kebutuhan, lalu mengembalikan `Incoming::Conn` atau `Incoming::Cancel`.
- `Listener::serve`: Memproses setiap sesi secara inline; sesi konkuren semuanya diserahkan kepada `anydb_net::CoreServer` untuk penjadwalan.
- `NetCfg`: Mengonfigurasi channel frame, TLS, `TlsMode`, pembatalan rute, timeout startup, dan `TCP_NODELAY` (aktif secara default); `tcp_defer_accept`, `keep_alive`, dan `tcp_user_timeout` masing-masing memetakan `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, dan `TCP_USER_TIMEOUT`, dengan status nonaktif secara default. Jika backend tidak mendukung opsi tersebut, hanya log debug yang dicatat tanpa menghentikan penerimaan; `effective_tls_mode` menunjukkan kebijakan yang benar-benar diterapkan.
- Listener tidak mengatur `SO_RCVBUF`/`SO_SNDBUF`, sehingga buffer penerimaan dan pengiriman diserahkan kepada kernel untuk penyesuaian otomatis.

### Sesi

- `Conn::read_startup`: Membaca paket startup.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: Pembacaan dan penulisan frame bertipe.
- `PgStream::buffered_in`: Jumlah byte permintaan yang sudah di-buffer tetapi belum dikonsumsi.
- `PgStream::pending_out`: Jumlah byte respons yang menunggu untuk di-flush.
- `Conn::into_idle` / `Conn::from_idle`: Menonaktifkan dan mengaktifkan kembali koneksi idle; `PgStream::into_idle` mengembalikan `Error::IdleWouldBlock` jika masih ada buffer pengiriman atau penerimaan.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: Teks biasa, campuran, dan TLS wajib; `Require` menolak startup teks biasa dan memetakan `28000`.
- `TlsSource::pem` / `der`：Sumber sertifikat, mendukung berkas PEM atau DER yang dihasilkan saat runtime.
- `TlsAcceptorSlot::new` / `with_pool`：Membangun acceptor untuk core ini dan berbagi buffer pool.
- `TlsAcceptorSlot::reload` / `install`：Memuat ulang atau mengganti sertifikat.
- `TlsAcceptorSlot::arm_reload`：Penggantian panas otomatis saat menerima SIGHUP.

### Pembatalan dan penutupan

- `CancelReq`：POD berukuran tetap, membawa pid, panjang kunci, dan buffer kunci 256 byte; `new` memvalidasi 4 hingga 256 byte, `secret_slice` mengambil awalan yang valid.
- `CancelHub::new`：Membangun inbox tanpa kunci untuk setiap core.
- `CancelHub::pid_for` / `owner_of` / `route`：Mengalokasikan, melokalisir, dan merutekan `CancelReq` lengkap berdasarkan pid; `route_u32` kompatibel dengan panggilan lama tanpa kunci.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：Pendaftaran sesi di core ini dan validasi waktu konstan, entri hanya menyimpan MAC 16 byte; `register_u32` kompatibel dengan panggilan lama.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：Menurunkan `CancelKey` secara stateless berdasarkan `pid`, `conn_epoch`, dan versi protokol; sesi yang tidak aktif tidak perlu menyimpan kunci.
- `is_ktls_close_notify`：Mengidentifikasi `EIO` yang menandai batas rekaman kTLS.
- `serve_cancel`：Mengonsumsi permintaan pembatalan di core tempat sesi berada; kegagalan validasi tidak memicu `AbortToken`.
- `Shutdown`：Mengkloning latch SIGINT/SIGTERM dan siaran penutupan yang dibagikan; `wait` menunggu secara berbasis peristiwa, `trigger` memicu secara manual.

### Klien

- `connect_tcp`：Happy Eyeballs v2, nama terlebih dahulu diresolusi dual-stack lalu dipertandingkan secara berselang.
- `connect_uds`：Menghubungkan soket lokal.
- `dial`：Memilih secara terpadu berdasarkan `Endpoint`.
- `ReplCfg`, `PgReplClient`：Dimulai dengan `replication=database`, otentikasi SCRAM-SHA-256, TLS di ruang pengguna opsional (ekstraksi kunci tidak diaktifkan); `start_replication` mengirim `START_REPLICATION` dan mengonsumsi hingga `CopyBothResponse`, kemudian mengirim/menerima `XLogData`, `PrimaryKeepalive`, dan `StandbyStatusUpdate`; `stream_mut` memungkinkan perintah replikasi lain mengulang gunakan saluran frame yang sama.

## Poin desain

Buffer baca disewa dari `BufPool`: blok pertama berukuran tetap 4 KiB; jika satu frame tiba dalam satu hingga dua kali baca, buffer langsung dipinjam tanpa penyalinan per frame. Frame yang melebihi batas pool 64 KiB beralih ke buffer heap, kapasitas digandakan sesuai ukuran saat ini, pembacaan menjadi O(n) secara amortisasi; setelah sepenuhnya dikonsumsi, buffer yang melebihi 4 blok baca akan dilepaskan; buffer tulis dikembalikan segera setelah di-flush, dan koneksi yang tidak aktif tidak menggunakan buffer di ruang pengguna.

Sisi tulis mengakumulasi data secara batch per frame. Jika batch melebihi kapasitas segmen pertama, segmen kedua dibuka terpisah; segmen pertama tidak lagi disalin seluruhnya ke buffer yang lebih besar. Flush menggunakan `hio_buf::IoPair` untuk menyerahkan kedua segmen ke satu `writev`, sehingga respons beruntun biasanya hanya menghasilkan satu panggilan sistem.

Konfigurasi TLS dipegang oleh rustls menggunakan `Arc`, yang merupakan satu-satunya batas berbagi dalam crate ini; setelah koneksi dibangun, setiap core hanya menyimpan `Rc<TlsAcceptor>` dan `Rc<BufPool>`.

Permintaan pembatalan dapat jatuh ke core mana pun; `CancelHub` hanya memilih inbox berdasarkan pid tanpa menggunakan kunci; core tujuan memvalidasi MAC 16 byte atau kunci yang diturunkan melalui perbandingan waktu konstan, dan hanya setelah lolos, sesi akan diberitahu oleh `AbortSource` di core tersebut.

TLS langsung menggunakan `MSG_PEEK` untuk hanya mendeteksi satu byte tanpa menghabiskan antrean terima; negosiasi, otentikasi, dan frame replikasi semuanya menggunakan `PgStream` yang sama serta buffer pool per core.

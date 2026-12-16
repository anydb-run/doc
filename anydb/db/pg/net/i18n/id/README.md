# anydb_pg_net

Lapisan akses jaringan anydb: setiap inti pekerja hio secara independen mendengarkan pada soket TCP dan domain Unix, menyelesaikan negosiasi startup PostgreSQL dan peningkatan TLS, serta menyediakan aliran berbingkai yang dapat digunakan kembali, perutean pembatalan lintas-inti, dan penutupan yang tertib.

Runtime inti tunggal berbasis [hio](https://atomgit.com/net3/hio); jalur panas tidak berbagi status antaruang kerja. Penutupan didorong oleh pemantauan sinyal dan siaran penutupan tanpa buffer—tanpa polling berkala.

## Fitur

- Setiap inti mendengarkan pada alamat TCP yang sama melalui `bind_reused`; kernel mendistribusikan koneksi ke antrean per-inti. Antarmuka yang sama juga mendukung soket lokal dalam format `/tmp/.s.PGSQL.<port>`.
- Paket startup menerima versi minor apa pun dari versi mayor 3; versi minor di atas 3,2 diteruskan ke server untuk fallback, yang mengirimkan `NegotiateProtocolVersion`. Lapisan transportasi tidak menolak lebih awal.
- `SSLRequest` ditingkatkan di tempat menjadi [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); koneksi berbagi kumpulan buffer `NetCore::shared_pool()` per-inti.
- Saat byte pertama adalah `0x16`, TLS langsung (`sslnegotiation=direct`) sedang aktif: intip terlebih dahulu agar byte tetap berada di antrean penerimaan kernel; lapisan TLS membaca ClientHello secara langsung tanpa penyambungan awalan atau menunggu `SSLRequest`.
- Dengan fitur `tls` dari `hio` yang diaktifkan, lalu lintas melewati kTLS: setelah jabat tangan selesai, kunci lalu lintas diserahkan ke kernel dan status TLS ruang pengguna di-nol-kan; `-EIO` yang dilaporkan kernel pada batas rekaman (`close_notify` dari peer) dinormalisasi menjadi EOF bersih.
- `NetCfg::tls_mode` menawarkan `Disabled`, `Allow`, dan `Require`: saat tidak ada sertifikat yang dikonfigurasi, `Allow` turun menjadi `Disabled`, memungkinkan startup tanpa sertifikat; `Require` mengembalikan SQLSTATE `28000` untuk `StartupMessage` teks biasa.
- Sertifikat TLS dapat diganti secara panas per-inti melalui `TlsAcceptorSlot`; SIGHUP memicu pembacaan ulang file sementara jabat tangan yang sedang berlangsung terus menggunakan sertifikat lama.
- `PgStream` meminjam blok 4 KiB dari kumpulan buffer hanya pada pembacaan pertama; bingkai normal tidak disalin. Tidak ada buffer baca/tulis yang ditahan saat menganggur; penantian menganggur hanya membungkus `AsyncReadable::readable()`, dan timeout tidak membatalkan `io.read` yang sedang berlangsung.
- Kedua koneksi teks biasa dan kTLS dapat didehidrasi menjadi `IdleState` melalui `into_idle` dan diparkir di `hio::idle::IdleTcpSet`; `from_idle` melanjutkan pembacaan berikutnya dan mengembalikan `WouldBlock` saat byte terbuffer masih tersisa. Pembacaan teks biasa pertama melewati `recv_managed()`.
- `CancelHub` merutekan `CancelReq` ke core sesi melalui `pid % core_cnt`; `CancelRegistry` hanya menyimpan MAC berbasis kunci berukuran 16 byte, dan `derive_cancel_secret` menurunkan kunci secara stateless dari `pid`, generasi koneksi, dan versi protokol.
- `Shutdown` dibangunkan oleh `watch_shutdown_with` dan siaran penutupan `hio::chan`; `wait()` tidak menggunakan interval polling.
- Klien menyatukan dialing `connect_tcp` (Happy Eyeballs v2) dan `connect_uds`; `PgReplClient` menyediakan koneksi replikasi logika outbound.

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
    // Menulis balik segera ketika tidak ada pembacaan yang tertunda, menghindari ACK tertunda.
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

Untuk runtime multi-core, gunakan `#[hio::main(core_cnt = 2, mode = "each")]`; setiap core menjalankan logika bind yang sama untuk berbagi alamat. Lihat `examples/echo.rs` untuk contoh lengkap.

## API

### Mendengarkan

- `Listener::bind_tcp`: mengikat TCP melalui `bind_reused`; beberapa core dapat mengikat alamat yang sama.
- `Listener::bind_uds`: mengikat socket domain Unix; `uds_path(port)` menghasilkan jalur default PostgreSQL.
- `Listener::accept`: menerima koneksi dan menyelesaikan negosiasi `SSLRequest`/TLS sesuai kebutuhan, mengembalikan `Incoming::Conn` atau `Incoming::Cancel`.
- `Listener::serve`: menangani setiap sesi secara inline; sesi konkuren di-dispatch secara seragam ke `anydb_net::CoreServer`.
- `NetCfg`: mengonfigurasi channel frame, TLS, `TlsMode`, routing cancel, timeout startup, dan `TCP_NODELAY` (diaktifkan secara default); `tcp_defer_accept`, `keep_alive`, dan `tcp_user_timeout` dipetakan ke `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, dan `TCP_USER_TIMEOUT` masing-masing, semuanya nonaktif secara default—jika backend tidak mendukung suatu opsi, log debug dicatat tanpa mengganggu proses penerimaan; `effective_tls_mode` melaporkan kebijakan penegakan aktual.
- Listener tidak mengatur `SO_RCVBUF`/`SO_SNDBUF`; buffer penerimaan dan pengiriman diserahkan kepada penyesuaian otomatis kernel.

### Sesi

- `Conn::read_startup`: membaca paket startup.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O frame bertipe.
- `PgStream::buffered_in`: jumlah byte permintaan yang di-buffer tetapi belum dikonsumsi.
- `PgStream::pending_out`: jumlah byte respons yang menunggu flush.
- `Conn::into_idle` / `Conn::from_idle`: menonaktifkan dan memulihkan koneksi idle; `PgStream::into_idle` mengembalikan `Error::IdleWouldBlock` ketika buffer pengiriman atau penerimaan masih ada.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: plaintext, campuran, dan TLS yang diwajibkan; `Require` menolak startup plaintext dan dipetakan ke `28000`.
- `TlsSource::pem` / `der`: sumber sertifikat, mendukung file PEM atau DER yang dibuat saat runtime.
- `TlsAcceptorSlot::new` / `with_pool`: membuat acceptor untuk core ini, dengan berbagi buffer pool.
- `TlsAcceptorSlot::reload` / `install`: memuat ulang atau mengganti sertifikat.
- `TlsAcceptorSlot::arm_reload`: penggantian panas otomatis saat menerima SIGHUP.

### Pembatalan dan penutupan

- `CancelReq`: POD berukuran tetap yang membawa pid, panjang kunci, dan buffer kunci 256 byte; `new` memvalidasi 4 hingga 256 byte, `secret_slice` mengembalikan awalan yang valid.
- `CancelHub::new`: membuat kotak masuk bebas kunci untuk setiap core.
- `CancelHub::pid_for` / `owner_of` / `route`: mengalokasikan, menemukan, dan merutekan `CancelReq` lengkap berdasarkan pid; `route_u32` kompatibel dengan panggilan lama tanpa kunci.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: mendaftarkan sesi di core ini dengan validasi waktu konstan; entri hanya menyimpan MAC 16 byte; `register_u32` kompatibel dengan panggilan lama.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: menurunkan `CancelKey` dari `pid`, `conn_epoch`, dan versi protokol secara stateless; sesi idle tidak perlu menyimpan kunci.
- `is_ktls_close_notify`: mendeteksi `EIO` pada batas rekaman kTLS.
- `serve_cancel`: mengonsumsi permintaan pembatalan di core tempat sesi berada; kegagalan validasi tidak memicu `AbortToken`.
- `Shutdown`: menyalin latch SIGINT/SIGTERM bersama dan siaran penutupan; `wait` memblokir secara berbasis peristiwa, `trigger` memulai secara manual.

### Klien

- `connect_tcp`: Happy Eyeballs v2, menyelesaikan hostname untuk dual-stack terlebih dahulu, lalu menyelingi koneksi.
- `connect_uds`: terhubung ke socket lokal.
- `dial`: memilih secara seragam berdasarkan `Endpoint`.
- `ReplCfg`, `PgReplClient`: dimulai dengan `replication=database`, autentikasi SCRAM-SHA-256, TLS ruang pengguna opsional (tanpa ekstraksi kunci); `start_replication` mengirimkan `START_REPLICATION` dan mengonsumsi hingga `CopyBothResponse`, lalu bertukar `XLogData`, `PrimaryKeepalive`, dan `StandbyStatusUpdate`; `stream_mut` memungkinkan perintah replikasi lainnya menggunakan kembali saluran frame yang sama.

## Sorotan desain

Buffer baca disewa dari `BufPool`: blok pertama ditetapkan sebesar 4 KiB, dan ketika sebuah frame tiba dalam satu atau dua kali baca, frame tersebut langsung dipinjam tanpa penyalinan per frame. Frame yang melebihi batas pool 64 KiB beralih ke buffer heap, dengan kapasitas berlipat ganda berdasarkan ukuran saat ini dan pembacaan memakan waktu O(n) secara amortisasi; setelah seluruhnya dikonsumsi, buffer yang melebihi 4 blok baca akan dilepaskan. Buffer tulis dikembalikan segera setelah flush, dan koneksi yang tidak aktif tidak menyimpan buffer ruang pengguna.

Penulisan dikelompokkan per frame. Ketika sebuah batch melebihi kapasitas segmen pertama, segmen kedua dibuka alih-alih menyalin seluruh segmen pertama ke buffer yang lebih besar; flush menyerahkan kedua segmen ke satu `writev` melalui `hio_buf::IoPair`, sehingga respons yang dipipelining biasanya menghasilkan satu panggilan sistem.

Konfigurasi TLS disimpan oleh rustls di balik `Arc`—satu-satunya batas yang dibagikan dalam crate ini; setelah koneksi terbentuk, setiap core hanya menyimpan `Rc<TlsAcceptor>` dan `Rc<BufPool>`.

Permintaan pembatalan dapat masuk ke core mana pun; `CancelHub` memilih kotak masuk hanya berdasarkan pid, tanpa memperkenalkan lock. Core target memvalidasi MAC 16 byte atau kunci turunan melalui perbandingan waktu-konstan, dan hanya setelah validasi `AbortSource` di core ini akan memberitahukan sesi.

TLS langsung menggunakan `MSG_PEEK` untuk memeriksa satu byte tanpa mengonsumsi antrean terima; handshake, autentikasi, dan frame replikasi semuanya menggunakan kembali `PgStream` dan pool buffer per core yang sama.

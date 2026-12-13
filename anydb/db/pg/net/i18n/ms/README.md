# anydb_pg_net

Lapisan akses rangkaian anydb: setiap teras kerja hio memantau soket TCP dan domain Unix secara bebas, melengkapkan rundingan permulaan PostgreSQL dan penaiktarafan TLS, serta menyediakan aliran berbingkai yang boleh diguna semula, penghalaan pembatalan rentas teras, dan penutupan terkawal.

Masa jalan satu teras berasaskan [hio](https://atomgit.com/net3/hio) tidak berkongsi keadaan rentas bebenang dalam laluan panas. Penutupan didorong oleh pemerhatian isyarat dan siaran penutupan tanpa penimbal, tanpa pertanyaan berjadual.

## Ciri-ciri

- Setiap teras menggunakan `bind_reused` untuk memantau alamat TCP yang sama, dan kernel mengagihkan sambungan ke baris gilir setiap teras; set antara muka yang sama juga menyokong soket tempatan dalam bentuk `/tmp/.s.PGSQL.<port>`.
- Pek permulaan menerima mana-mana versi sub bagi versi utama 3; versi sub melebihi 3.2 diserahkan kepada pelayan untuk turun taraf dan menghantar `NegotiateProtocolVersion`, manakala lapisan penghantaran tidak menolaknya lebih awal.
- `SSLRequest` dinaik taraf di tempat kepada [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), dan sambungan berkongsi kolam penimbal `NetCore::shared_pool()` teras ini.
- Apabila bait pertama ialah `0x16`, ia diproses sebagai TLS langsung (`sslnegotiation=direct`): `peek` dilakukan dahulu untuk mengesan, dan bait tersebut kekal dalam baris gilir penerimaan kernel; lapisan TLS membaca `ClientHello` secara langsung tanpa perlu menggabungkan awalan atau menunggu `SSLRequest`.
- Selepas ciri `tls` bagi `hio` diaktifkan, kTLS digunakan: sebaik sahaja jabat tangan selesai, kunci trafik diserahkan kepada kernel dan keadaan TLS mod pengguna disifar; kernel melaporkan `-EIO` (iaitu `close_notify` daripada pihak jauh) pada sempadan rekod, yang diseragamkan sebagai EOF biasa.
- `NetCfg::tls_mode` menyediakan `Disabled`, `Allow`, dan `Require`: apabila sijil tidak dikonfigurasikan, `Allow` turun taraf kepada `Disabled`, membolehkan permulaan tanpa sijil; `Require` mengembalikan SQLSTATE `28000` untuk `StartupMessage` teks biasa.
- Sijil TLS boleh diganti secara panas pada satu teras melalui `TlsAcceptorSlot`; SIGHUP mencetuskan pembacaan semula fail, manakala jabat tangan yang sedang berjalan terus menggunakan sijil lama.
- `PgStream` hanya meminjam blok 4 KiB daripada kolam penimbal semasa bacaan pertama; bingkai biasa tidak disalin. Apabila lengang, ia tidak memegang penimbal bacaan atau penulisan, dan penantian lengang hanya meliputi `AsyncReadable::readable()`; tamat tempoh tidak membatalkan `io.read` yang sedang berjalan.
- Sambungan teks biasa dan kTLS boleh dinyahhidrat kepada `IdleState` melalui `into_idle`, lalu diparkir ke dalam `hio::idle::IdleTcpSet`; `from_idle` menyambung semula bacaan berikutnya, dan jika masih terdapat bait dalam penimbal, ia mengembalikan `WouldBlock`. Bacaan pertama bagi teks biasa menggunakan `recv_managed()`.
- `CancelHub` menghalakan `CancelReq` ke teras tempat sesi berada berdasarkan `pid % core_cnt`; `CancelRegistry` hanya menyimpan MAC berkunci 16 bait, dan `derive_cancel_secret` boleh menjana kunci tanpa keadaan berdasarkan `pid`, generasi sambungan, dan versi protokol.
- `Shutdown` diaktifkan oleh `watch_shutdown_with` dan siaran penutupan `hio::chan`; `wait()` tidak menetapkan selang pertanyaan.
- Klien menggunakan `connect_tcp` (Happy Eyeballs v2) dan `connect_uds` secara seragam untuk membuat panggilan; `PgReplClient` menyediakan sambungan replikasi logik keluar.

## Penggunaan

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Pantulkan semula setiap bingkai protokol selepas pek permulaan.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Jika tiada permintaan untuk dibaca, data ditulis balik serta-merta bagi mengelakkan kelewatan ACK.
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

Dalam masa jalan berbilang teras, gunakan `#[hio::main(core_cnt = 2, mode = "each")]`; setiap teras boleh melaksanakan logik pengikatan yang sama untuk mengguna semula alamat. Contoh lengkap terdapat dalam `examples/echo.rs`.

## Antara muka

### Pemantauan

- `Listener::bind_tcp`: mengikat TCP dengan `bind_reused`, membolehkan beberapa teras mengikat alamat yang sama.
- `Listener::bind_uds`: mengikat soket domain Unix; `uds_path(port)` memberikan laluan lalai PostgreSQL.
- `Listener::accept`: menerima sambungan dan, jika perlu, melengkapkan rundingan `SSLRequest`/TLS, lalu mengembalikan `Incoming::Conn` atau `Incoming::Cancel`.
- `Listener::serve`: memproses setiap sesi secara dalam talian; sesi serentak semuanya diserahkan kepada `anydb_net::CoreServer` untuk penjadualan.
- `NetCfg`: mengkonfigurasikan saluran bingkai, TLS, `TlsMode`, penghalaan pembatalan, tamat tempoh permulaan, dan `TCP_NODELAY` (diaktifkan secara lalai); `tcp_defer_accept`, `keep_alive`, dan `tcp_user_timeout` masing-masing dipetakan kepada `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, dan `TCP_USER_TIMEOUT`, dan dilumpuhkan secara lalai. Jika bahagian belakang tidak menyokong pilihan tersebut, ia hanya mencatat log nyahpepijat tanpa mengganggu penerimaan; `effective_tls_mode` menunjukkan polisi sebenar yang dilaksanakan.
- Pemantauan tidak menetapkan `SO_RCVBUF`/`SO_SNDBUF`, sebaliknya menyerahkan penimbalan penerimaan dan penghantaran kepada penalaan automatik kernel.

### Sesi

- `Conn::read_startup`: membaca pek permulaan.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: bacaan dan penulisan bingkai bertipe.
- `PgStream::buffered_in`: bilangan bait permintaan yang telah ditimbal tetapi belum digunakan.
- `PgStream::pending_out`: bilangan bait respons yang menunggu untuk di-flush.
- `Conn::into_idle` / `Conn::from_idle`: menyahhidrat dan memulihkan sambungan lengang; `PgStream::into_idle` mengembalikan `Error::IdleWouldBlock` jika masih terdapat penimbalan penghantaran atau penerimaan.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: teks biasa, hibrid, dan TLS wajib; `Require` menolak permulaan teks biasa dan memetakan kepada `28000`.
- `TlsSource::pem` / `der`：Sumber sijil, menyokong fail PEM atau DER yang dijana pada masa jalan.
- `TlsAcceptorSlot::new` / `with_pool`：Mewujudkan penerima pada teras ini dan berkongsi kumpulan penimbal.
- `TlsAcceptorSlot::reload` / `install`：Baca semula atau gantikan sijil.
- `TlsAcceptorSlot::arm_reload`：Ganti panas secara automatik apabila menerima SIGHUP.

### Pembatalan dan Penutupan

- `CancelReq`：POD panjang tetap yang membawa pid, panjang kunci dan penimbal kunci 256 bait; `new` mengesahkan antara 4 hingga 256 bait, manakala `secret_slice` mengambil awalan yang sah.
- `CancelHub::new`：Mewujudkan peti masuk tanpa kunci untuk setiap teras.
- `CancelHub::pid_for` / `owner_of` / `route`：Menetapkan, mencari lokasi dan menghalakan `CancelReq` lengkap berdasarkan pid; `route_u32` serasi dengan panggilan lama yang tiada kunci.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：Pendaftaran sesi teras ini dan pengesahan masa tetap; entri hanya menyimpan MAC 16 bait; `register_u32` serasi dengan panggilan lama.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：Menjana `CancelKey` tanpa keadaan berdasarkan `pid`, `conn_epoch` dan versi protokol; sesi lengang tidak perlu menyimpan kunci.
- `is_ktls_close_notify`：Mengenal pasti `EIO` pada sempadan rekod kTLS.
- `serve_cancel`：Mengendalikan permintaan pembatalan pada teras tempat sesi berada; pengesahan yang gagal tidak akan mencetuskan `AbortToken`.
- `Shutdown`：Menyalin selak SIGINT/SIGTERM dan siaran penutupan yang dikongsi; `wait` menunggu secara dipacu peristiwa, manakala `trigger` mencetuskannya secara manual.

### Klien

- `connect_tcp`：Happy Eyeballs v2, nama diselesaikan terlebih dahulu menggunakan kedua-dua timbunan protokol sebelum perlumbaan berselang-seli.
- `connect_uds`：Menyambung ke soket tempatan.
- `dial`：Memilih berdasarkan `Endpoint` secara seragam.
- `ReplCfg`、`PgReplClient`：Dimulakan dengan `replication=database` dan pengesahan SCRAM-SHA-256; TLS mod pengguna boleh dipilih (pengekstrakan kunci tidak diaktifkan). `start_replication` menghantar `START_REPLICATION` dan mengendalikan sehingga `CopyBothResponse`, kemudian menghantar dan menerima `XLogData`, `PrimaryKeepalive` serta `StandbyStatusUpdate`; `stream_mut` membolehkan arahan replikasi lain menggunakan saluran bingkai yang sama.

## Aspek Reka Bentuk Utama

Penimbal bacaan dipinjam daripada `BufPool`: blok pertama ditetapkan pada 4 KiB; apabila satu bingkai tiba dalam satu hingga dua bacaan, ia dipinjam terus tanpa salinan bingkai demi bingkai. Bingkai yang melebihi had kumpulan 64 KiB akan beralih kepada penimbal longgokan, dengan kapasiti digandakan mengikut saiz semasa, dan bacaan menjadi O(n) secara teragih; selepas penimbal digunakan sepenuhnya, penimbal yang melebihi 4 blok bacaan akan dibebaskan. Penimbal tulis dipulangkan serta-merta selepas `flush`, dan sambungan lengang tidak menggunakan penimbal mod pengguna.

Penulisan dikumpul secara berkelompok mengikut bingkai. Apabila saiz kelompok melebihi kapasiti segmen pertama, segmen kedua dibuka dan segmen pertama tidak lagi disalin sepenuhnya ke dalam penimbal yang lebih besar; `flush` menyerahkan kedua-dua segmen kepada satu `writev` menggunakan `hio_buf::IoPair`, jadi respons berperingkat biasanya hanya menghasilkan satu panggilan sistem.

Konfigurasi TLS dipegang oleh rustls menggunakan `Arc`, yang merupakan satu-satunya sempadan perkongsian dalam crate ini; selepas sambungan diwujudkan, setiap teras hanya menyimpan `Rc<TlsAcceptor>` dan `Rc<BufPool>`.

Permintaan pembatalan mungkin sampai ke mana-mana teras. `CancelHub` hanya memilih peti masuk berdasarkan pid tanpa memperkenalkan kunci; teras sasaran mengesahkan MAC 16 bait atau kunci terbitan melalui perbandingan masa tetap, dan hanya selepas itu `AbortSource` teras ini akan memaklumkan sesi.

TLS langsung menggunakan `MSG_PEEK` untuk mengesan hanya satu bait tanpa menggunakan barisan penerimaan; jabat tangan, pengesahan dan bingkai replikasi semuanya menggunakan `PgStream` yang sama serta kumpulan penimbal mengikut teras.

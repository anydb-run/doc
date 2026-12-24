# anydb_pg_net

Lapisan capaian rangkaian anydb: setiap teras kerja hio memantau soket TCP dan domain Unix secara berasingan, melengkapkan rundingan permulaan PostgreSQL dan penaiktarafan TLS, serta menyediakan aliran berbingkai yang boleh diguna semula, penghalaan pembatalan merentas teras, dan keupayaan penutupan yang teratur.

Masa jalan satu teras berasaskan [hio](https://atomgit.com/net3/hio); laluan panas tidak berkongsi sebarang keadaan antara bebenang. Penutupan didorong oleh pemantauan isyarat dan siaran penutupan tanpa penimbal—tanpa memerlukan pertanyaan berkala.

## Ciri-ciri

- Setiap teras memantau alamat TCP yang sama melalui `bind_reused`; kernel mengagihkan sambungan ke baris gilir setiap teras. Antara muka yang sama juga menyokong soket setempat seperti `/tmp/.s.PGSQL.<port>`.
- Pakej permulaan menerima sebarang versi sub bagi versi utama 3; versi sub yang lebih tinggi daripada 3.2 akan diserahkan kepada pelayan untuk dikendalikan melalui penurunan taraf, dan pelayan akan menghantar `NegotiateProtocolVersion`. Lapisan penghantaran tidak akan menolaknya lebih awal.
- `SSLRequest` akan dinaik taraf di tempat kepada [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); sambungan berkongsi kumpulan penimbal `NetCore::shared_pool()` bagi setiap teras.
- Apabila bait pertama ialah `0x16`, ia merupakan TLS langsung（`sslnegotiation=direct`）: lakukan intipan（peek）terlebih dahulu supaya bait-bait ini kekal dalam baris gilir penerimaan kernel; lapisan TLS membaca ClientHello secara langsung, tanpa perlu menyambung awalan atau menunggu `SSLRequest`.
- Selepas ciri `tls` bagi `hio` diaktifkan, trafik melalui kTLS: sebaik sahaja jabat tangan selesai, kunci trafik diserahkan kepada kernel dan keadaan TLS mod pengguna dikosongkan; `-EIO` yang dilaporkan oleh kernel pada sempadan rekod（`close_notify` pihak lawan）akan diseragamkan menjadi EOF yang bersih.
- `NetCfg::tls_mode` menyediakan `Disabled`, `Allow`, dan `Require`: apabila sijil tidak dikonfigurasikan, `Allow` diturunkan kepada `Disabled` untuk menyokong permulaan tanpa sijil; bagi `StartupMessage` teks biasa, `Require` akan mengembalikan SQLSTATE `28000`.
- Sijil TLS boleh diganti secara panas mengikut teras melalui `TlsAcceptorSlot`; SIGHUP mencetuskan pembacaan semula fail, manakala jabat tangan yang sedang berjalan terus menggunakan sijil lama.
- `PgStream` hanya meminjam satu blok 4 KiB daripada kumpulan penimbal semasa pembacaan pertama; bingkai biasa tidak disalin. Apabila tidak aktif, ia tidak memegang sebarang penimbal bacaan atau penulisan; penantian tidak aktif hanya menyelubungi `AsyncReadable::readable()`, dan tamat masa tidak akan membatalkan `io.read` yang sedang berjalan.
- Kedua-dua sambungan teks biasa dan kTLS boleh dinyahlembap kepada `IdleState` melalui `into_idle`, dan diletakkan dalam `hio::idle::IdleTcpSet`; `from_idle` akan menyambung semula pembacaan seterusnya, dan mengembalikan `WouldBlock` jika masih terdapat bait dalam penimbal. Pembacaan teks biasa yang pertama akan melalui `recv_managed()`.
- `CancelHub` menghala `CancelReq` ke teras sesi melalui `pid % core_cnt`; `CancelRegistry` hanya menyimpan MAC berkunci 16 bait, manakala `derive_cancel_secret` menerbitkan kunci tanpa keadaan daripada `pid`, generasi sambungan, dan versi protokol.
- `Shutdown` diaktifkan oleh `watch_shutdown_with` dan siaran penutupan `hio::chan`; `wait()` tidak menggunakan selang pertanyaan.
- Klien menyatukan logik dailan `connect_tcp`（Happy Eyeballs v2）dan `connect_uds`; `PgReplClient` menyediakan sambungan replikasi logik keluar.

## Penggunaan

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Mencerminkan setiap bingkai protokol selepas paket permulaan.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Tulis balik serta-merta apabila tiada data yang perlu dibaca, untuk mengelakkan pengesahan tertangguh.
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

Untuk masa jalan berbilang teras, gunakan `#[hio::main(core_cnt = 2, mode = "each")]`; setiap teras melaksanakan logik pengikatan yang sama untuk berkongsi alamat. Rujuk `examples/echo.rs` untuk contoh lengkap.

## API

### Mendengar

- `Listener::bind_tcp`: mengikat TCP melalui `bind_reused`; beberapa teras boleh mengikat alamat yang sama.
- `Listener::bind_uds`: mengikat soket domain Unix; `uds_path(port)` menjana laluan lalai PostgreSQL.
- `Listener::accept`: menerima sambungan dan melengkapkan rundingan `SSLRequest`/TLS mengikut keperluan, mengembalikan `Incoming::Conn` or `Incoming::Cancel`.
- `Listener::serve`: memproses setiap sesi secara berurutan; sesi serentak semuanya diagihkan kepada `anydb_net::CoreServer`.
- `NetCfg`: mengkonfigurasi saluran bingkai, TLS, `TlsMode`, penghalaan pembatalan, tamat masa permulaan, dan `TCP_NODELAY`（diaktifkan secara lalai）; `tcp_defer_accept`, `keep_alive`, dan `tcp_user_timeout` masing-masing sepadan dengan `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, dan `TCP_USER_TIMEOUT`, semuanya dimatikan secara lalai—jika bahagian belakang tidak menyokong sesuatu pilihan, hanya log nyahpepijat akan direkodkan tanpa mengganggu penerimaan sambungan; `effective_tls_mode` melaporkan polisi yang benar-benar berkuat kuasa.
- Pendengar tidak menetapkan `SO_RCVBUF`/`SO_SNDBUF`; penimbal penerimaan dan penghantaran diserahkan kepada kernel untuk dilaraskan secara automatik.

### Sesi

- `Conn::read_startup`: membaca pakej data permulaan.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O bingkai bertipe.
- `PgStream::buffered_in`: bilangan bait permintaan yang telah ditimbal tetapi belum diproses.
- `PgStream::pending_out`: bilangan bait respons yang menunggu untuk ditulis keluar.
- `Conn::into_idle` / `Conn::from_idle`: mengekstrak dan memulihkan keadaan sambungan tidak aktif; apabila masih terdapat data sisa dalam penimbal penghantaran atau penerimaan, `PgStream::into_idle` mengembalikan `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: teks biasa, campuran, dan TLS wajib; `Require` menolak permulaan teks biasa dan memetakannya kepada `28000`.
- `TlsSource::pem` / `der`: sumber sijil, menyokong fail PEM atau DER yang dijana semasa masa jalan.
- `TlsAcceptorSlot::new` / `with_pool`: Mencipta penerima TLS bagi teras ini, berkongsi kumpulan penimbal.
- `TlsAcceptorSlot::reload` / `install`: Memuat semula atau menggantikan sijil.
- `TlsAcceptorSlot::arm_reload`: Mengganti sijil secara panas secara automatik apabila menerima SIGHUP.

### Pembatalan dan penutupan

- `CancelReq`: POD bersaiz tetap yang mengandungi pid, panjang kunci, dan penimbal kunci 256 bait; `new` mengesahkan 4 hingga 256 bait, `secret_slice` mengembalikan awalan yang sah.
- `CancelHub::new`: Mencipta peti masuk tanpa kunci untuk setiap teras.
- `CancelHub::pid_for` / `owner_of` / `route`: Menugaskan, mengenal pasti lokasi, dan menghalakan `CancelReq` lengkap berdasarkan pid; `route_u32` serasi dengan panggilan lama tanpa kunci.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Mendaftarkan sesi pada teras ini dengan pengesahan masa malar; entri hanya menyimpan MAC 16 bait; `register_u32` serasi dengan panggilan lama.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Menjana `CancelKey` secara stateless daripada `pid`, `conn_epoch`, dan versi protokol; sesi lengang tidak perlu menyimpan kunci.
- `is_ktls_close_notify`: Mengesan `EIO` pada sempadan rekod kTLS.
- `serve_cancel`: Memproses permintaan pembatalan pada teras tempat sesi berada; kegagalan pengesahan tidak mencetuskan `AbortToken`.
- `Shutdown`: Mengklon selak SIGINT/SIGTERM dan siaran penutupan yang dikongsi; `wait` menyekat secara dipacu peristiwa, `trigger` mencetuskannya secara manual.

### Klien

- `connect_tcp`: Happy Eyeballs v2, menghuraikan nama hos terlebih dahulu untuk menyokong dwi-tindanan, kemudian menubuhkan sambungan secara berselang-seli.
- `connect_uds`: Menyambung ke soket tempatan.
- `dial`: Memilih secara seimbang berdasarkan `Endpoint`.
- `ReplCfg`, `PgReplClient`: Bermula dengan `replication=database`, menggunakan pengesahan SCRAM-SHA-256, dan TLS ruang pengguna pilihan (tanpa pengekstrakan kunci); `start_replication` menghantar `START_REPLICATION` dan memproses sehingga `CopyBothResponse`, kemudian bertukar `XLogData`, `PrimaryKeepalive`, dan `StandbyStatusUpdate`; `stream_mut` membolehkan arahan replikasi lain menggunakan saluran bingkai yang sama.

## Sorotan reka bentuk

Penimbal bacaan disewa daripada `BufPool`: blok pertama ditetapkan pada 4 KiB; jika bingkai tiba dalam satu atau dua bacaan, ia dipinjam terus tanpa perlu menyalin bingkai demi bingkai. Bingkai yang melebihi had kumpulan 64 KiB akan beralih kepada penimbal longgokan, dengan kapasiti digandakan berdasarkan saiz semasa; kerumitan teragih bagi bacaan ialah O(n). Selepas digunakan sepenuhnya, penimbal yang melebihi 4 blok bacaan akan dibebaskan. Penimbal tulisan dipulangkan serta-merta selepas dibersihkan; sambungan lengang tidak menyimpan sebarang penimbal ruang pengguna.

Penulisan diproses secara berkelompok mengikut bingkai. Apabila saiz kelompok melebihi kapasiti segmen pertama, segmen kedua dibuka, bukannya menyalin keseluruhan segmen pertama ke penimbal yang lebih besar; operasi penyegaran menyerahkan kedua-dua segmen kepada satu `writev` tunggal melalui `hio_buf::IoPair`, justeru respons paip biasanya hanya memerlukan satu panggilan sistem.

Konfigurasi TLS dipegang oleh rustls melalui `Arc` — ini satu-satunya sempadan perkongsian dalam crate ini; selepas sambungan diwujudkan, setiap teras hanya menyimpan `Rc<TlsAcceptor>` dan `Rc<BufPool>`.

Permintaan pembatalan mungkin tiba pada mana-mana teras; `CancelHub` hanya memilih peti masuk berdasarkan pid, tanpa memperkenalkan sebarang kunci. Teras sasaran mengesahkan MAC 16 bait atau kunci terbitan melalui perbandingan masa malar, dan hanya selepas pengesahan berjaya, `AbortSource` pada teras tersebut akan memaklumkan sesi.

TLS langsung menggunakan `MSG_PEEK` untuk mengesan satu bait tanpa mengosongkan baris terima; jabat tangan, pengesahan dan penyalinan bingkai semuanya menggunakan semula `PgStream` yang sama serta kumpulan penimbal bagi setiap teras.

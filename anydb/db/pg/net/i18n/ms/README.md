# anydb_pg_net

Lapisan akses rangkaian anydb: setiap teras pekerja hio mendengar secara bebas pada soket TCP dan soket domain Unix, melengkapkan rundingan permulaan PostgreSQL dan penaiktarafan TLS, serta menyediakan strim berbingkai yang boleh diguna semula, penghalaan pembatalan merentas teras, dan penutupan yang teratur.

Persekitaran masa jalan satu teras berasaskan [hio](https://atomgit.com/net3/hio); laluan panas tidak berkongsi sebarang keadaan antara bebenang. Penutupan didorong oleh pemantauan isyarat dan siaran penutupan tanpa penimbal—tiada pertanyaan berkala.

## Ciri-ciri

- Setiap teras mendengar pada alamat TCP yang sama melalui `bind_reused`; kernel mengagihkan sambungan ke baris gilir setiap teras. Antara muka yang sama juga menyokong soket tempatan dalam bentuk `/tmp/.s.PGSQL.<port>`.
- Pakej permulaan menerima sebarang versi minor bagi versi utama 3; versi minor melebihi 3.2 diserahkan kepada pelayan untuk tindakan sandaran, yang menghantar `NegotiateProtocolVersion`. Lapisan pengangkutan tidak menolaknya pada peringkat awal.
- `SSLRequest` dinaik taraf secara setempat kepada [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); sambungan berkongsi kumpulan penimbal `NetCore::shared_pool()` bagi setiap teras.
- Apabila bait pertama ialah `0x16`, TLS langsung (`sslnegotiation=direct`) sedang aktif: pratonton dahulu supaya bait-bait tersebut kekal dalam baris gilir terima kernel; lapisan TLS membaca ClientHello secara langsung tanpa menyambung awalan atau menunggu `SSLRequest`.
- Apabila ciri `tls` `hio` diaktifkan, trafik melalui kTLS: sebaik sahaja jabat tangan selesai, kunci trafik diserahkan kepada kernel dan keadaan TLS ruang pengguna disifarkan; `-EIO` yang dilaporkan oleh kernel pada sempadan rekod (peer `close_notify`) dinormalkan kepada EOF yang bersih.
- `NetCfg::tls_mode` menawarkan `Disabled`, `Allow`, dan `Require`: apabila tiada sijil dikonfigurasikan, `Allow` diturunkan kepada `Disabled`, membolehkan permulaan tanpa sijil; `Require` mengembalikan SQLSTATE `28000` untuk `StartupMessage` teks biasa.
- Sijil TLS ditukar panas mengikut teras melalui `TlsAcceptorSlot`; SIGHUP mencetuskan pembacaan semula fail manakala jabat tangan yang sedang berjalan diteruskan dengan sijil lama.
- `PgStream` meminjam blok 4 KiB daripada kumpulan penimbal hanya pada bacaan pertama; bingkai biasa tidak disalin. Tiada penimbal baca/tulis dipegang semasa lengang; penantian lengang hanya menyelubungi `AsyncReadable::readable()`, dan masa tamat tidak membatalkan `io.read` yang sedang berjalan.
- Kedua-dua sambungan teks biasa dan kTLS boleh dinyahhidrat kepada `IdleState` melalui `into_idle` dan diparkir dalam `hio::idle::IdleTcpSet`; `from_idle` menyambung semula bacaan seterusnya dan mengembalikan `WouldBlock` apabila bait yang ditimbal masih ada. Bacaan teks biasa pertama melalui `recv_managed()`.
- `CancelHub` menghala `CancelReq` ke teras sesi melalui `pid % core_cnt`; `CancelRegistry` menyimpan hanya MAC berkey 16 bait, dan `derive_cancel_secret` memperoleh kunci secara tanpa keadaan daripada `pid`, penjanaan sambungan, dan versi protokol.
- `Shutdown` dibangkitkan oleh `watch_shutdown_with` dan siaran penutupan `hio::chan`; `wait()` tidak menggunakan selang masa pemeriksaan.
- Klien menyatukan penyambungan `connect_tcp` (Happy Eyeballs v2) dan `connect_uds`; `PgReplClient` menyediakan sambungan replikasi logik keluar.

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
    // Menulis semula serta-merta apabila tiada bacaan tertunda, mengelakkan ACK yang tertangguh.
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

Untuk masa jalan berbilang teras, gunakan `#[hio::main(core_cnt = 2, mode = "each")]`; setiap teras menjalankan logik ikatan yang sama untuk berkongsi alamat. Lihat `examples/echo.rs` untuk contoh lengkap.

## API

### Mendengar

- `Listener::bind_tcp`: mengikat TCP melalui `bind_reused`; beberapa teras boleh mengikat alamat yang sama.
- `Listener::bind_uds`: mengikat soket domain Unix; `uds_path(port)` menghasilkan laluan lalai PostgreSQL.
- `Listener::accept`: menerima sambungan dan melengkapkan rundingan `SSLRequest`/TLS mengikut keperluan, mengembalikan `Incoming::Conn` or `Incoming::Cancel`.
- `Listener::serve`: mengendalikan setiap sesi secara dalam talian; sesi serentak dihantar secara seragam ke `anydb_net::CoreServer`.
- `NetCfg`: mengkonfigurasi saluran bingkai, TLS, `TlsMode`, penghalaan pembatalan, masa tamat permulaan, dan `TCP_NODELAY` (diaktifkan secara lalai); `tcp_defer_accept`, `keep_alive`, dan `tcp_user_timeout` masing-masing dipetakan kepada `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, dan `TCP_USER_TIMEOUT`, semuanya dimatikan secara lalai—jika backend tidak menyokong pilihan tersebut, log nyahpepijat direkodkan tanpa mengganggu penerimaan; `effective_tls_mode` melaporkan polisi penguatkuasaan sebenar.
- Pendengar tidak menetapkan `SO_RCVBUF`/`SO_SNDBUF`; penimbal terima dan hantar dibiarkan kepada penalaan automatik kernel.

### Sesi

- `Conn::read_startup`: membaca paket permulaan.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O bingkai bertipe.
- `PgStream::buffered_in`: bilangan bait permintaan yang ditimbal tetapi belum digunakan.
- `PgStream::pending_out`: bilangan bait respons yang menunggu untuk dibersihkan.
- `Conn::into_idle` / `Conn::from_idle`: menyahhidrat dan memulihkan sambungan terbiar; `PgStream::into_idle` mengembalikan `Error::IdleWouldBlock` apabila penimbal hantar atau terima masih ada.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: teks biasa, campuran, dan TLS yang dikuatkuasakan; `Require` menolak permulaan teks biasa dan dipetakan kepada `28000`.
- `TlsSource::pem` / `der`: sumber sijil, menyokong fail PEM atau DER yang dijana semasa masa jalan.
- `TlsAcceptorSlot::new` / `with_pool`: mencipta penerima untuk teras ini, berkongsi kumpulan penimbal.
- `TlsAcceptorSlot::reload` / `install`: memuat semula atau menggantikan sijil.
- `TlsAcceptorSlot::arm_reload`: penggantian panas automatik apabila menerima SIGHUP.

### Pembatalan dan penutupan

- `CancelReq`: POD bersaiz tetap yang membawa pid, panjang kunci, dan penimbal kunci 256 bait; `new` mengesahkan 4 hingga 256 bait, `secret_slice` mengembalikan awalan yang sah.
- `CancelHub::new`: mencipta peti masuk bebas kunci untuk setiap teras.
- `CancelHub::pid_for` / `owner_of` / `route`: memperuntukkan, mencari, dan menghalakan `CancelReq` yang lengkap mengikut pid; `route_u32` serasi dengan panggilan kunci sifar yang lebih lama.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: mendaftar sesi pada teras ini dengan pengesahan masa malar; entri hanya menyimpan MAC 16 bait; `register_u32` serasi dengan panggilan yang lebih lama.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: menerbitkan `CancelKey` tanpa keadaan daripada `pid`, `conn_epoch`, dan versi protokol; sesi terbiar tidak perlu menyimpan kunci.
- `is_ktls_close_notify`: mengesan `EIO` pada sempadan rekod kTLS.
- `serve_cancel`: menggunakan permintaan pembatalan pada teras tempat sesi berada; kegagalan pengesahan tidak mencetuskan `AbortToken`.
- `Shutdown`: meniru selak SIGINT/SIGTERM yang dikongsi dan siaran penutupan; `wait` menyekat secara dipacu peristiwa, `trigger` memulakannya secara manual.

### Klien

- `connect_tcp`: Happy Eyeballs v2, menyelesaikan nama hos untuk dwi-tindan terlebih dahulu, kemudian menyelang-nyelikan sambungan.
- `connect_uds`: menyambung ke soket setempat.
- `dial`: memilih secara seragam berdasarkan `Endpoint`.
- `ReplCfg`, `PgReplClient`: dimulakan dengan `replication=database`, pengesahan SCRAM-SHA-256, TLS ruang pengguna pilihan (tanpa pengekstrakan kunci); `start_replication` menghantar `START_REPLICATION` dan memproses sehingga `CopyBothResponse`, kemudian bertukar `XLogData`, `PrimaryKeepalive`, dan `StandbyStatusUpdate`; `stream_mut` membolehkan arahan replikasi lain mengguna pakai saluran bingkai yang sama.

## Ciri-ciri reka bentuk

Penapis bacaan disewa dari `BufPool`: blok pertama ditetapkan pada 4 KiB, dan apabila bingkai tiba dalam satu atau dua bacaan, ia dipinjam terus tanpa salinan per-bingkai. Bingkai yang melebihi had kolam 64 KiB jatuh kembali ke penapis tumpukan, dengan keupayaan menggandakan berdasarkan saiz semasa dan bacaan mengambil masa O(n) terkumpul; setelah penggunaan penuh, penapis yang melebihi 4 blok bacaan dibebaskan. Penapis tulis dikembalikan serta-merta selepas pelacuran, dan sambungan yang menganggur tidak memegang penapis ruang pengguna.

Tulis dikumpulkan mengikut bingkai. Apabila kumpulan melebihi keupayaan segmen pertama, segmen kedua dibuka sebagai ganti kepada menyalin keseluruhan segmen pertama ke dalam penapis yang lebih besar; pelacuran menghantar kedua-dua segmen ke satu `writev` melalui `hio_buf::IoPair`, oleh itu respons tersalur biasanya hanya menghasilkan satu panggilan sistem.

Konfigurasi TLS dipegang oleh rustls di sebalik `Arc`—satu-satunya sempaian berkongsi dalam crate ini; setelah sambungan ditetapkan, setiap teras hanya menyimpan `Rc<TlsAcceptor>` dan `Rc<BufPool>`.

Permintaan pembatalan boleh mendarat di teras mana pun; `CancelHub` memilih peti masuk berdasarkan pid sahaja, tanpa memperkenalkan kunci. Teras sasaran mengesahkan MAC 16-bait atau kunci terbit melalui perbandingan masa tetap, dan hanya selepas pengesahan, `AbortSource` teras ini memberi amaran kepada sesi.

TLS terus menggunakan `MSG_PEEK` untuk mengesan satu bait tanpa menggunakan barisan penerimaan; jabat tangan, pengesahan, dan bingkai replikasi semua mengguna pakai `PgStream` dan kolam penapis per-teras yang sama.

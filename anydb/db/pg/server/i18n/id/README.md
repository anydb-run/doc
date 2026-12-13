# anydb_pg_server

Mesin status sesi PostgreSQL 19 anydb: autentikasi login, pemisahan protokol SQL dan replikasi, lima jenis timeout, serta penempatan koneksi idle.

## Masalah yang diatasi

`pg/net` hanya bertanggung jawab untuk mengirim/menerima byte dan melakukan TLS handshake; engine hanya mengekspos antarmuka SQL dan replikasi. Di antara keduanya masih terdapat satu lapisan mesin status protokol yang hilang. Crate ini melengkapi lapisan tersebut: ia mengurai `StartupMessage` menjadi permintaan login, menyelesaikan autentikasi SCRAM-SHA-256 melalui perutean tenant, lalu mendistribusikan paket berikutnya ke `SqlSessionSpi` atau `ReplHandlerSpi` berdasarkan sintaksnya.

Sesi selalu tetap berada pada inti `hio` yang menerima koneksi. Selama runtime, tidak ada kunci lintas-inti, variabel atomik, atau status sesi yang dibagikan; koneksi idle bahkan tidak mempertahankan task maupun timer.

## Arsitektur

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadata tenant, database, dan peran
      |
      +-- SqlSessionSpi      kueri sederhana, kueri ekstensi, eksekusi, dan rollback
      +-- ReplHandlerSpi     perintah replication=database dan aliran CopyBoth
```

`Server<S, R, A>` memiliki tiga generik SPI: `S` untuk mengeksekusi SQL, `R` untuk menangani replikasi, dan `A` untuk mengurai metadata login serta memverifikasi kuota koneksi. Selain itu, `SessionOpenSpi` membuat instans `S` dan `R` setelah autentikasi berhasil.

`Server::stat()` mengembalikan `ServerStat` untuk inti ini, di mana `active()` adalah jumlah sesi terdaftar dan `idle()` adalah jumlah koneksi yang ditempatkan; keduanya merupakan penghitung `Cell` yang dapat dibaca langsung oleh komponen manajemen pada reactor yang sama.

## Penutupan yang elegan

Setelah `stop` terpicu, task penerima akan keluar. `Server::run` melakukan langkah berikut secara berurutan:

1. mengambil setiap koneksi dari tabel idle, mengirimkan `FATAL 57P01` (`terminating connection due to administrator command`), lalu menutup dan melepaskan slot;
2. menunggu sesi aktif selesai selama `ServerCfg::shutdown_grace` (default 30 detik);
3. setelah timeout, memanggil `CancelRegistry::abort_all` pada sesi yang masih terdaftar agar eksekutor melakukan rollback;
4. saat sesi menunggu di antara dua frame, sesi tersebut juga memantau token pembatalan, sehingga penutupan atau pembatalan dapat membangunkan proses pembacaan dan melakukan rollback terlebih dahulu; sesi yang masih terblokir kemudian dibatalkan melalui handle task, memastikan penutupan tidak menunggu tanpa batas.

## Penggunaan

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Dibuat sekali per inti; CancelCfg bersifat opsional, digunakan untuk CancelRequest lintas-inti.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_tenant: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // listener dikonfigurasi dan diikat oleh pemanggil menggunakan net; lihat examples dan tes integrasi.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` mengubah `Disabled` menjadi "tanpa sertifikat, `SSLRequest` dibalas dengan `N`", dan menunda penolakan untuk `Require` hingga fase paket startup, sehingga klien dapat menerima kode `28000` alih-alih koneksi langsung diputus.

## Startup dan login

`StartupMessage` mendukung `user`, `database`, `options`, `tenant`, dan `replication=database`.

Versi utama harus 3; jika versi minor lebih tinggi dari 3.2, akan diturunkan ke 3.2 dan `NegotiateProtocolVersion` dikirim terlebih dahulu. Parameter startup tak dikenal yang diawali dengan `_pq_.` juga dilaporkan melalui pesan ini, sehingga klien dapat menentukan ekstensi protokol mana yang tidak diterima.

Sumber tenant diurai berdasarkan prioritas:

1. `<tenant>.domain` dari TLS SNI;
2. `options -c tenant=...` atau `-c anydb.tenant=...`;
3. nama peran gabungan `<role>@<tenant>`;
4. tenant default dari konfigurasi tenant tunggal atau deployment embedded.

`EngineAuthSpi` mengembalikan peran, database, dan batas timeout yang terisolasi per tenant berdasarkan `(tenant_id, name)`; selanjutnya, ia memverifikasi `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)`. Jika melebihi batas, ia mengembalikan `53300`.

Autentikasi selalu menggunakan SCRAM-SHA-256, dengan verifier yang berasal dari `TenantRole.credential` milik peran. Jika `rolvaliduntil` (`TenantRole.valid_until_us`) peran telah kedaluwarsa, permintaan juga ditolak dengan `28P01`; klien tidak dapat membedakan antara kata sandi salah dan kredensial kedaluwarsa dari kode ini. Setelah berhasil, PG 19 mengirimkan `server_version=19.0`, `server_version_num=190000`, encoding, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings`, dan `is_superuser` secara berurutan, lalu `BackendKeyData` dan `ReadyForQuery` pertama.

`SessionIdentity` ditulis sekali saat autentikasi, dan dibagikan antar sesi aktif maupun idle dalam bentuk `Rc<SessionIdentity>`; nama database di dalamnya adalah nama polos, yang sesuai dengan `pg_database.datname` di direktori.

## Protokol kueri

Kueri sederhana dipecah berdasarkan titik koma tingkat atas. Pemecahan ini menggunakan tokenizer dari `anydb_parser`, sehingga titik koma di dalam tanda kutip, referensi dolar, komentar, dan string escape tidak akan salah dipecah. Jika satu pernyataan mengalami kesalahan, pernyataan berikutnya akan dihentikan.

Kueri ekstensi mendukung `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush`, dan `Sync`. Jika terjadi kesalahan, paket diabaikan hingga `Sync` ditemukan; jika `Execute` mencapai `max_row`, ia mengembalikan `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` mengembalikan `25001` di luar blok transaksi, dan di dalam blok transaksi diserahkan kepada eksekutor untuk mengaitkannya dengan snapshot seluruh klaster.

## Pemisahan replikasi

Koneksi `replication=database` tidak seluruhnya diserahkan ke lapisan replikasi. Setiap fragmen kueri sederhana terlebih dahulu diperiksa apakah merupakan perintah replikasi: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` dan sejenisnya masuk ke `ReplHandlerSpi`, sisanya tetap SQL. Koneksi yang sama dapat mengeksekusi `BEGIN`, `COPY ... TO STDOUT`, dan `START_REPLICATION` secara berurutan, mendukung `CreateSubscription` dan tablesync di PG 19.

Aliran yang dikembalikan oleh `START_REPLICATION` dikodekan sebagai `CopyBothResponse`, `CopyData`, `CopyDone`, dan `CommandComplete`, sekaligus membaca `StandbyStatusUpdate` dari sisi langganan.

## Waktu habis

Kelima GUC dihitung oleh `EffectiveTimeout::resolve(session, tenant, database, role)`, setiap lapisan mengambil nilai non-nol terkecil. `0` hanya menandakan lapisan tersebut tidak diatur dan tidak dapat menonaktifkan batas atas lapisan di atasnya; tidak ada batas mutlak global pada runtime.

| GUC | SQLSTATE | Tingkat |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, hanya menghitung waktu selama menunggu kunci secara aktual, jika jatuh tempo bersamaan dengan statement, prioritas diberikan padanya |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Waktu habis, pembatalan, dan pemutusan semuanya memicu `AbortToken` terlebih dahulu, lalu memanggil `abort_and_rollback()` untuk melepaskan kunci pesimistis dan transaksi yang belum di-commit.

Batas atas untuk tenant, database, dan peran ditulis ke `SessionIdentity` yang tidak dapat diubah saat login; setiap kali `SET` dieksekusi, batas-batas ini dihitung ulang. Koneksi yang sudah terautentikasi perlu login ulang untuk merasakan penyesuaian batas metadata ke bawah yang dilakukan setelahnya.

Sesi juga mengekspos `anydb.on_conflict_defer_autoid` (default `on`), yang dijawab langsung oleh `SET`, `SHOW`, dan `RESET`.

## Koneksi menganggur

Sesi mengalami dehidrasi saat berada dalam status `ReadyForQuery('I')` dan buffer baca-tulis kosong:

- Socket dan `PgIdleSession` yang ringkas disimpan ke dalam `anydb_net::IdleConnPool`; struktur ini memiliki batas atas 112 byte, informasi autentikasi dibagikan menggunakan `Rc<SessionIdentity>` tanpa menyalin identitas;
- Koneksi yang disimpan tidak mempertahankan tugas executor, timer, atau registrasi pembatalan aktif, hanya menyimpan sumber pembatalan dan kunci berukuran tetap di dalam `IdleCancel`;
- `GucDelta` dan `PrepTable` dipegang sesuai kebutuhan menggunakan `Box`; saat deep sleep, diserialisasi menjadi `DehydratedOverlay` dan didekodekan kembali saat pemulihan;
- Pemindaian kasar setiap detik menjalankan `idle_session_timeout`; jika cocok, koneksi diambil kembali dan mengirimkan `FATAL 57P05`;
- Saat koneksi dapat dibaca lagi, diambil dari kumpulan menganggur, executor dibuka kembali, GUC dan pernyataan yang telah disiapkan dengan nama dipulihkan, lalu pemrosesan pesan dilanjutkan. Jalur pengambilan dan penutupan tetap menggunakan `StreamCfg` dari listener, tanpa kembali ke konfigurasi default.

Socket lokal tidak memiliki jalur penyimpanan, sehingga `ServerCfg.idle_park` otomatis dinonaktifkan untuknya, sesi tetap aktif.

## Pembatalan

Koneksi aktif menyimpan MAC berukuran tetap dari kunci di dalam `CancelRegistry`. Protokol 3.0 menggunakan kunci 4 byte, protokol 3.2 menggunakan kunci 16 byte yang diturunkan, verifikasi seluruhnya dalam waktu konstan.

Koneksi menganggur tidak menyimpan entri `CancelRegistry`, hanya menyimpan satu entri penyimpanan yang berisi sumber pembatalan dan kunci berukuran tetap: saat `CancelRequest` tiba, kunci diturunkan ulang dan dibandingkan berdasarkan `pid`, `conn_epoch`, dan versi protokol. Pembatalan dikirim ke core tempat koneksi berada melalui `CancelHub`, membangunkan pernyataan yang sedang menunggu; koneksi yang disimpan menerima `57014` dan ditutup pada pemindaian berikutnya.

## Keamanan transmisi

- `Disabled`: Tanpa sertifikat, `SSLRequest` merespons `N`, menerima teks biasa.
- `Allow`: Listener yang sama menerima teks biasa dan TLS secara bersamaan, mendukung inisiasi `0x16` untuk TLS langsung di PG 17 serta offloading TLS oleh kernel.
- `Require`: Permulaan dengan teks biasa mengembalikan `28000`; `require_tls` pada tenant juga mengembalikan `28000`.

SNI diteruskan oleh integrator transmisi saat `serve_conn`. Listener `pg/net` saat ini tidak mengekspos SNI; pintu masuk produksi menggunakan tenant default atau `options`/nama peran gabungan untuk perutean; pengujian meneruskan SNI secara langsung untuk menimpa prioritas.

## Pengujian

Pengujian integrasi menggunakan koneksi TCP dan TLS loopback yang nyata, serta mengimplementasikan executor simulasi untuk tiga SPI:

- Pemulaan, lonjakan parameter, `user@tenant`, `options`, SNI, SCRAM, dan `28P01`;
- Penghentian multi-pernyataan saat kesalahan, bidang `ErrorResponse` lengkap, status kueri ekstensi `'E'` dan pemulihan `Sync`, `PortalSuspended`;
- `replication=database` mencampurkan SQL dan perintah replikasi dalam koneksi yang sama;
- Kelima waktu habis, batas atas tenant dan penanganan nilai nol, penutupan FATAL;
- Dua jalur `CancelRequest` untuk koneksi aktif dan yang disimpan, kunci yang salah, 3.0 dan 3.2;
- Penyimpanan/pengambilan `IdleTcpSet`, pemulihan GUC dan pernyataan yang telah disiapkan, serialisasi halaman deep sleep;
- Peningkatan TLS, TLS langsung, dan `Disabled` merespons `N`.

Menjalankan:

```text
cargo nextest run -p anydb_pg_server
```

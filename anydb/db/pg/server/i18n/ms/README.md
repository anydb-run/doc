# anydb_pg_server

Mesin keadaan sesi PostgreSQL 19 anydb: log masuk pengesahan, pemisahan protokol SQL dan replikasi, lima jenis tamat masa, dan penempatan sambungan terbiar.

## Masalah yang diselesaikan

`pg/net` hanya bertanggungjawab untuk menghantar dan menerima bait serta jabat tangan TLS, enjin hanya mendedahkan antara muka SQL dan replikasi, dan masih terdapat satu lapisan mesin keadaan protokol di antara kedua-duanya. Crate ini melengkapkan lapisan tersebut: ia menghurai `StartupMessage` menjadi permintaan log masuk, melengkapkan pengesahan SCRAM-SHA-256 melalui penghalaan organisasi, kemudian mengagihkan mesej selanjutnya kepada `SqlSessionSpi` atau `ReplHandlerSpi` mengikut sintaks.

Sesi sentiasa kekal pada teras `hio` yang menerima sambungan. Semasa waktu jalan, tiada kunci rentas teras, pemboleh ubah atomik atau keadaan sesi yang dikongsi; sambungan terbiar tidak mengekalkan tugasan atau pemasa sekalipun.

## Seni bina

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadata organisasi, pangkalan data dan peranan
      |
      +-- SqlSessionSpi      pertanyaan mudah, pertanyaan lanjutan, pelaksanaan dan pembatalan
      +-- ReplHandlerSpi     arahan replication=database dan aliran CopyBoth
```

`Server<S, R, A>` mempunyai tiga generik SPI: `S` melaksanakan SQL, `R` mengendalikan replikasi, dan `A` menghurai metadata log masuk serta mengesahkan kuota sambungan. `SessionOpenSpi` pula mencipta instans `S` dan `R` selepas pengesahan berjaya.

`Server::stat()` mengembalikan `ServerStat` bagi teras ini, di mana `active()` ialah bilangan sesi yang berdaftar dan `idle()` ialah bilangan sambungan terbiar; kedua-duanya ialah kiraan `Cell` yang boleh dibaca terus oleh komponen pengurusan pada reactor yang sama.

## Penutupan terkawal

Selepas `stop` dipadankan, tugasan penerimaan akan keluar. `Server::run` melakukan langkah berikut secara berturutan:

1. Mengambil setiap sambungan daripada jadual terbiar, menghantar `FATAL 57P01` (`terminating connection due to administrator command`), kemudian menutup dan membebaskan slot;
2. Menunggu sehingga sesi aktif selesai dalam tempoh `ServerCfg::shutdown_grace` (lalai 30 saat);
3. Selepas tamat masa, memanggil `CancelRegistry::abort_all` pada sesi yang masih berdaftar supaya pelaksana melakukan pembatalan;
4. Sesi yang sedang menunggu di antara dua bingkai juga memantau token pembatalan, jadi penutupan atau pembatalan dapat membangunkan pembacaan dan melakukan pembatalan terlebih dahulu; sesi yang masih terhalang kemudiannya dibatalkan melalui pemegang tugasan, bagi memastikan penutupan tidak menunggu tanpa had.

## Penggunaan

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Dibina sekali bagi setiap teras; CancelCfg adalah pilihan, digunakan untuk CancelRequest rentas teras.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_org: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // `listener` dikonfigurasikan dan diikat oleh pemanggil menggunakan net, lihat examples dan ujian integrasi.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` menukar `Disabled` kepada "tiada sijil, `SSLRequest` membalas `N`", dan menangguhkan penolakan bagi `Require` sehingga peringkat pakej permulaan, supaya klien boleh menerima `28000` dan bukannya sambungan diputuskan terus.

## Permulaan dan log masuk

`StartupMessage` menyokong `user`, `database`, `options`, `org` dan `replication=database`.

Versi utama mestilah 3; jika versi sekunder melebihi 3.2, ia akan turun taraf kepada 3.2 dan terlebih dahulu menghantar `NegotiateProtocolVersion`. Parameter permulaan tidak dikenali yang bermula dengan `_pq_.` juga dilaporkan melalui mesej ini, supaya klien dapat menentukan sambungan protokol mana yang tidak diterima.

Sumber organisasi dihurai mengikut keutamaan:

1. `<org>.domain` daripada TLS SNI;
2. `options -c org=...` atau `-c anydb.org=...`;
3. Nama peranan berbilang komponen `<role>@<org>`;
4. Organisasi lalai bagi konfigurasi organisasi tunggal atau penggunaan terbenam.

`EngineAuthSpi` mengembalikan peranan, pangkalan data dan had masa tamat tempoh yang diasingkan mengikut organisasi berdasarkan `(org_id, name)`; kemudian menyemak `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)`, dan mengembalikan `53300` jika melebihi had.

Pengesahan sentiasa menggunakan SCRAM-SHA-256, dengan semakan berasal daripada `OrgRole.credential` peranan. Apabila `rolvaliduntil` peranan (`OrgRole.valid_until_us`) telah tamat tempoh, ia juga ditolak dengan `28P01`; klien tidak dapat membezakan antara kata laluan yang salah dan kredensial yang tamat tempoh berdasarkan maklum balas ini. Selepas berjaya, ia menghantar `server_version=19.0`, `server_version_num=190000`, pengekodan, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` dan `is_superuser` mengikut urutan PG 19, kemudian menghantar `BackendKeyData` dan `ReadyForQuery` pertama.

`SessionIdentity` ditulis sekali semasa pengesahan, dan dikongsi antara sesi aktif dan sesi terbiar sebagai `Rc<SessionIdentity>`; nama pangkalan data di dalamnya ialah nama mentah, selaras dengan `pg_database.datname` dalam direktori.

## Protokol pertanyaan

Pertanyaan mudah dipecahkan mengikut titik koma peringkat teratas menggunakan leksik `anydb_parser`, jadi titik koma dalam tanda petik, rujukan dolar, komen dan rentetan terlindung tidak akan dipecahkan secara tersilap. Sebarang ralat dalam satu pernyataan akan menghentikan pernyataan berikutnya.

Pertanyaan lanjutan menyokong `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` dan `Sync`. Selepas ralat, mesej akan diabaikan sehingga `Sync`; apabila `Execute` mencapai `max_row`, ia membalas `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` mengembalikan `25001` di luar blok transaksi, dan di dalam blok transaksi, ia diserahkan kepada pelaksana untuk mengaitkan dengan snapshot seluruh kluster.

## Pemisahan aliran replikasi

Sambungan `replication=database` tidak dipindahkan sepenuhnya ke lapisan replikasi. Setiap fragmen pertanyaan ringkas disemak terlebih dahulu sama ada ia merupakan arahan replikasi: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` dan seumpamanya akan masuk ke `ReplHandlerSpi`, manakala yang lain kekal sebagai SQL. Sambungan yang sama boleh melaksanakan `BEGIN`, `COPY ... TO STDOUT` dan `START_REPLICATION` secara berturut-turut, bagi menyesuaikan `CreateSubscription` dan tablesync dalam PG 19.

Aliran yang dikembalikan oleh `START_REPLICATION` dikodkan mengikut `CopyBothResponse`, `CopyData`, `CopyDone` dan `CommandComplete`, sambil membaca `StandbyStatusUpdate` yang dihantar dari pihak langganan.

## Tamat masa

Lima GUC semuanya dikira oleh `EffectiveTimeout::resolve(session, org, database, role)`, dengan nilai bukan sifar terkecil diambil pada setiap lapisan. `0` hanya menandakan lapisan tersebut tidak ditetapkan dan tidak boleh mematikan had lapisan atas; tiada had mutlak peringkat global semasa masa jalankan.

| GUC | SQLSTATE | Tahap |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, pemasa hanya berjalan semasa penantian kunci sebenar; apabila serentak dengan tamat pernyataan, ia lebih diutamakan |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Tamat masa, pembatalan dan pemutusan semua akan mencetuskan `AbortToken` terlebih dahulu, kemudian memanggil `abort_and_rollback()` untuk melepaskan kunci pesimistik dan transaksi yang belum dihantar.

Had organisasi, pangkalan data dan peranan ditulis ke dalam `SessionIdentity` yang tidak boleh diubah semasa log masuk; setiap kali `SET` dilaksanakan, ia dikira semula berdasarkan had ini. Sambungan yang telah disahkan perlu log masuk semula untuk mengesan penurunan had metadata selepas itu.

Sesi juga mendedahkan `anydb.on_conflict_defer_autoid` (lalai `on`), yang dijawab secara langsung oleh `SET`, `SHOW` dan `RESET`.

## Sambungan terbiar

Sesi dinyahhidrat apabila berada dalam keadaan `ReadyForQuery('I')` dan penimbal baca-tulis kosong:

- Soket bersama `PgIdleSession` yang padat dihentikan ke dalam `anydb_net::IdleConnPool`; struktur ini dihadkan kepada 112 bait, dan maklumat pengesahan dikongsi menggunakan `Rc<SessionIdentity>` tanpa menyalin identiti;
- Sambungan yang diparkir tidak mengekalkan tugasan pelaksana, pemasa atau pendaftaran pembatalan aktif, sebaliknya hanya mengekalkan sumber pembatalan dan kunci panjang tetap dalam `IdleCancel`;
- `GucDelta` dan `PrepTable` dipegang mengikut keperluan menggunakan `Box`; semasa tidur dalam, ia diserialkan kepada `DehydratedOverlay` dan dinyahkod semula semasa pemulihan;
- Imbasan kasar dilaksanakan sekali setiap saat untuk menjalankan `idle_session_timeout`. Apabila padanan ditemui, sambungan diambil semula dan `FATAL 57P05` dihantar;
- Apabila sambungan boleh dibaca semula, ia diambil dari koleksi terbiar, pelaksana dibuka semula, GUC dan pernyataan pra-siap bernama dipulihkan, kemudian pemprosesan pakej diteruskan. Laluan pengambilan dan penutupan menggunakan `StreamCfg` pendengar sedia ada, dan tidak kembali kepada konfigurasi lalai.

Soket tempatan tidak mempunyai laluan pemarkiran, oleh itu `ServerCfg.idle_park` dimatikan secara automatik untuknya dan sesi kekal aktif.

## Pembatalan

Sambungan aktif menyimpan MAC panjang tetap bagi kunci dalam `CancelRegistry`. Protokol 3.0 menggunakan kunci 4 bait, manakala protokol 3.2 menggunakan kunci 16 bait yang diterbitkan; pengesahan untuk kedua-duanya menggunakan masa malar.

Sambungan terbiar tidak mengekalkan entri `CancelRegistry`, sebaliknya hanya mengekalkan satu entri parkir yang mengandungi sumber pembatalan dan kunci panjang tetap: apabila `CancelRequest` tiba, kunci diterbitkan semula dan dibandingkan berdasarkan `pid`, `conn_epoch` dan versi protokol. Pembatalan dihantar melalui `CancelHub` ke teras milik sambungan tersebut, lalu membangkitkan pernyataan yang sedang menunggu; sambungan yang diparkir menerima `57014` semasa imbasan seterusnya dan ditutup.

## Keselamatan penghantaran

- `Disabled`: tiada sijil, `SSLRequest` membalas `N` dan menerima teks biasa.
- `Allow`: pendengar yang sama menerima teks biasa dan TLS secara serentak, menyokong permulaan `0x16` untuk TLS langsung PG 17 serta penyahbebanan TLS teras.
- `Require`: Permulaan tanpa penyulitan mengembalikan `28000`; `require_tls` organisasi juga mengembalikan `28000`.

SNI dihantar oleh komponen integrasi pengangkutan semasa `serve_conn`. Pendengar `pg/net` semasa tidak mendedahkan SNI; pintu masuk pengeluaran menggunakan organisasi lalai atau `options`/nama peranan berbilang komponen untuk melengkapkan penghalaan; ujian menghantar SNI secara langsung untuk mengatasi keutamaan.

## Ujian

Ujian integrasi menggunakan sambungan TCP dan TLS gelung balik sebenar, serta melaksanakan pelaksana simulasi bagi tiga SPI:

- Permulaan, lonjakan parameter, `user@org`, `options`, SNI, SCRAM dan `28P01`;
- Berhenti apabila ralat berlaku dalam pelbagai pernyataan, medan `ErrorResponse` yang lengkap, status pertanyaan lanjutan `'E'` dan pemulihan `Sync`, `PortalSuspended`;
- `replication=database` mencampurkan SQL dan arahan replikasi dalam sambungan yang sama;
- Lima had masa tamat tempoh, had organisasi dan pengelakan nilai sifar, penutupan FATAL;
- Dua laluan `CancelRequest` iaitu aktif dan parkir, kunci yang salah, serta versi 3.0 dan 3.2;
- Pemarkiran/pengambilan `IdleTcpSet`, pemulihan GUC dan pernyataan pra-siap, serta penseriaan halaman tidur dalam;
- Peningkatan TLS, TLS langsung dan balasan `N` untuk `Disabled`.

Jalankan:

```text
cargo nextest run -p anydb_pg_server
```

# anydb_pg_repl

Replikasi logis dua arah antara PostgreSQL 19 standar dan TiKV.

Arah keluar mengubah TiKV CDC menjadi `pgoutput` v1–v4; standby PostgreSQL 19 yang tidak dimodifikasi dapat langsung menjalankan `CREATE SUBSCRIPTION` pada `anydb`.

Arah masuk mengonsumsi primary standar, mempertahankan kolom TOAST yang tidak berubah, dan menandai setiap penulisan agar CDC keluar tidak membalikkan penulisan kembali ke primary.

## Keluar

`LsnTsoCodec` memetakan satu timestamp commit TiKV ke tiga posisi PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Pemetaan ini membentuk urutan total pada 59 bit terendah TSO. Saat startup, `assert_commit_ts` menolak timestamp yang berada di luar jendela.

`PrimaryKeepalive.wal_end` tidak melebihi `(min_unflushed_commit_ts - 1) << 1`; heartbeat tidak akan mengonfirmasi transaksi yang belum sampai ke standby.

`ReplHandlerSpi` menangani `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT`, dan `START_REPLICATION ... LOGICAL`. `systemid` mengambil `hash64(pd_cluster_id, keyspace_id)` dan tidak mengekspos identitas PD.

Opsi `streaming`, `two_phase`, dan `messages` pada `START_REPLICATION` diteruskan apa adanya ke `StreamSetup` dan aliran publikasi. `streaming` memerlukan `proto_version` minimal 2; `two_phase` memerlukan minimal 3 dan `two_phase` harus diaktifkan saat slot dibuat; jika tidak, error protokol akan dikembalikan.

Status slot ditulis ke `SYS_REPL_SLOT`, dengan epoch sewa yang meningkat secara monoton. Pengambilan, konfirmasi, dan pelepasan semuanya merupakan penulisan compare-and-put pada baris yang sudah dibaca; dua worker tidak mungkin memenangkan epoch yang sama secara bersamaan. Worker lama akan menerima `LeaseFenced` dan tidak akan menimpa posisi yang sudah dikonfirmasi. Setiap `StandbyStatusUpdate` memanggil `SetGCBarrier` PD dengan `confirmed_commit_ts - 1` untuk memasang GC Barrier, yang ditandai sebagai `anydb_ks{id}_slot_{id}` dengan awalan keyspace.

`SYS_REPL_SNAPSHOT` menyimpan catatan `SNAPSHOT 'export' | 'use' | 'nothing'` di tingkat klaster; worker `tablesync` di core mana pun dapat membaca `snapshot_ts` yang sama. Saat mengekspor snapshot, titik aman layanan PD juga didaftarkan agar tidak di-GC sebelum `COPY` awal selesai.

## Frame

`ResolvedHeap` menggabungkan aliran data dan peristiwa `SYS_META_OBJ` / `SYS_DDL_JOB` menjadi satu urutan berdasarkan `(commit_ts, start_ts)`.

- `TRUNCATE` pada mode A mengirimkan `Truncate ('T')` pada timestamp commit-nya sendiri, menyertakan bit opsi `CASCADE` dan `RESTART IDENTITY` dari pernyataan tersebut, mendaftarkan scope lama yang akan dinonaktifkan, serta memblokir kunci penghapusan tertunda milik `old_scope_id`.
- Tipe ekstensi (`i8..u128`, `vector`) mengirimkan `Type ('Y')` sebelum `Relation ('R')` pertama yang merujuk padanya.
- `Relation` hanya mengatur flag kunci primer `0x01`; `NOT NULL` dan nilai default disediakan oleh direktori standby.
- `OldValue` yang hilang saat cold start dicari ulang pada `commit_ts - 1`; jika masih hilang, error akan dilempar, dan pembaruan tidak akan pernah dianggap sebagai penyisipan.
- Catatan pembatalan v4 membawa `abort_lsn` / `abort_time` berukuran 24 byte.
- Transaksi dihasilkan per baris; antrean pengiriman dikosongkan di antara setiap baris, dan satu aliran dapat menampung buffer maksimal 64 MiB (`ReplConfig::max_buffer_len`).

## Masuk

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` menerima `disable`, `allow`, `prefer`, `require`, `verify-ca`, dan `verify-full`.

`PgReplSubscriber` secara berurutan menjalankan `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `COPY` awal, dan `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` memberikan titik commit terakhir yang sudah ditulis ke disk; pemanggil dapat menyimpannya secara persisten dan meneruskannya ke `resume_from` setelah terhubung ulang.

`InboundState` menerapkan pesan yang diterima ke `InboundSink`. `Origin` mencatat dan mengonsumsi titik sumber upstream terbaru; `Message` dikonsumsi tanpa mengubah status; `BeginPrepare` memulai transaksi dua fase, lalu `Prepare` meneruskannya ke `InboundSink::prepare`. Saat menemui kolom `'u'`, baris TiKV saat ini dibaca terlebih dahulu, lalu nilai aslinya ditulis kembali; nilai `NULL` tidak akan pernah ditulis.

Kaitan penulisan ke disk juga menerima `session_replication_role = replica`; mesin menandai setiap transaksi dengan `REPL_INBOUND_SOURCE = 1`, yang bersama `filter_loop` keluar membentuk lingkaran balik nol dua arah.

## Batas backend

`ReplBackend` adalah satu-satunya kontrak penyimpanan. Lapisan deployment mengimplementasikannya menggunakan klien keyspace, cache direktori, dan klien PD; `pg/repl` berada di bawah `pg/server` dan hanya bergantung pada `pg/spi`.

`PgReplService` mengimplementasikan `ReplHandlerSpi`; koneksi tetap dipegang oleh server, yang mencampur dan merutekan SQL serta instruksi replikasi sesuai persyaratan `tablesync` PostgreSQL 19.

## Batasan

- Menolak instruksi replikasi fisik (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` pada tabel dengan `REPLICA IDENTITY NOTHING` akan ditolak: `pgoutput` tidak dapat memberikan tuple kunci.
- `prefer` terlebih dahulu menggunakan TLS, hanya beralih ke teks biasa jika server menolak peningkatan; `allow` terlebih dahulu menggunakan teks biasa, jika server menolak teks biasa maka beralih ke TLS untuk mencoba lagi. Kegagalan autentikasi tidak akan dicoba ulang.
- Mesin dan backend dipisahkan; pengujian end-to-end adaptor TiKV dan kontainer PostgreSQL 19 termasuk dalam lapisan penerapan dan integrasi.

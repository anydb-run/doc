# anydb_pg_repl

Replikasi logis bidireksional antara PostgreSQL 19 standar dan TiKV.

Arah keluar mengonversi TiKV CDC menjadi `pgoutput` v1–v4; replika PostgreSQL 19 yang tidak dimodifikasi dapat menjalankan `CREATE SUBSCRIPTION` langsung terhadap `anydb`.

Arah masuk mengonsumsi primary standar, mempertahankan kolom TOAST yang tidak berubah, dan memberi tag setiap write untuk mencegah CDC keluar memantulkan write kembali ke primary.

## Outbound

`LsnTsoCodec` memetakan timestamp commit TiKV ke tiga posisi PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Pemetaan tersebut membentuk urutan total atas 59 bit rendah dari TSO. Saat startup, `assert_commit_ts` menolak timestamp di luar jendela tersebut.

`PrimaryKeepalive.wal_end` tidak melampaui `(min_unflushed_commit_ts - 1) << 1`; heartbeat tidak pernah mengonfirmasi transaksi yang belum disampaikan ke replika.

`ReplHandlerSpi` menangani `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT`, dan `START_REPLICATION ... LOGICAL`. `systemid` diatur ke `hash64(pd_cluster_id, keyspace_id)`, tanpa mengungkap identitas PD.

Opsi `streaming`, `two_phase`, dan `messages` pada `START_REPLICATION` diteruskan apa adanya ke `StreamSetup` dan aliran publikasi. `streaming` memerlukan `proto_version` ≥ 2; `two_phase` memerlukan ≥ 3 dan bahwa `two_phase` telah diaktifkan saat pembuatan slot, selain itu kesalahan protokol akan dikembalikan.

Status slot ditulis ke `SYS_REPL_SLOT`; epoch sewa meningkat secara monoton. Akuisisi, pengakuan, dan pelepasan semuanya berupa penulisan compare-and-put terhadap baris yang dibaca sebelumnya, sehingga dua worker tidak akan pernah memenangkan epoch yang sama secara bersamaan; worker yang kedaluwarsa menerima `LeaseFenced` dan tidak akan menimpa posisi yang sudah diakui. Setiap `StandbyStatusUpdate` memanggil `SetGCBarrier` PD dengan `confirmed_commit_ts - 1` untuk memasang penghalang GC, yang diidentifikasi oleh `anydb_ks{id}_slot_{id}` dengan awalan keyspace.

`SYS_REPL_SNAPSHOT` menyimpan rekam jejak tingkat klaster dari `SNAPSHOT 'export' | 'use' | 'nothing'`, sehingga worker `tablesync` di core mana pun dapat membaca `snapshot_ts` yang sama. Saat mengekspor snapshot, safe point layanan PD juga didaftarkan untuk mencegah `COPY` awal direklamasi GC sebelum selesai.

## Frame

`ResolvedHeap` menggabungkan aliran data dengan peristiwa `SYS_META_OBJ` / `SYS_DDL_JOB` menjadi satu urutan yang diurutkan berdasarkan `(commit_ts, start_ts)`.

- `TRUNCATE` Mode A mengeluarkan `Truncate ('T')` pada timestamp commit-nya sendiri, membawa bit opsi `CASCADE` dan `RESTART IDENTITY` dari pernyataan tersebut, mendaftarkan skope lama yang telah pensiun, dan menekan kunci penghapuran tertunda untuk `old_scope_id`.
- Jenis ekstensi (`i8..u128`, `vector`) mengirim `Type ('Y')` sebelum `Relation ('R')` pertama yang merujuknya.
- `Relation` hanya menyetel flag primary-key `0x01`; nilai `NOT NULL` dan nilai default disediakan oleh katalog replika.
- Cold-miss `OldValue` dicari pada `commit_ts - 1`; jika masih tidak ditemukan, error akan dilempar—pembaruan tidak pernah diperlakukan sebagai penyisipan.
- Record abort v4 membawa 24 byte `abort_lsn` / `abort_time`.
- Transaksi dikeluarkan per baris; antrean pengiriman dibersihkan antar baris, dan satu stream menyangga paling banyak 64 MiB (`ReplConfig::max_buffer_len`).

## Pemasukan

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

`PgReplSubscriber` menjalankan `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `COPY` awal, dan `START_REPLICATION ... (origin 'none', proto_version '4')` secara berurutan. `applied_lsn` memberikan posisi commit terakhir yang dipersistenkan, yang dapat dipersistenkan oleh pemanggil dan diteruskan ke `resume_from` setelah menyambung ulang.

`InboundState` menerapkan pesan yang diterima ke `InboundSink`. `Origin` merekam posisi sumber upstream terbaru dan dikonsumsi; `Message` dikonsumsi tanpa mengubah state; `BeginPrepare` membuka transaksi dua-fase, dan `Prepare` mendelegasikan ke `InboundSink::prepare`. Ketika kolom `'u'` ditemui, baris saat ini terlebih dahulu dibaca dari TiKV dan nilai aslinya dituliskan kembali—tidak pernah dituliskan sebagai `NULL`.

Hook persistensi juga menerima `session_replication_role = replica`; mesin menandai setiap transaksi dengan `REPL_INBOUND_SOURCE = 1`, yang, dikombinasikan dengan `filter_loop` keluaran, membentuk zero-loop dua arah.

## Batas backend

`ReplBackend` adalah kontrak penyimpanan tunggal. Lapisan deployment mengimplementasikannya dengan klien keyspace, cache katalog, dan klien PD; `pg/repl` berada di bawah `pg/server` dan hanya bergantung pada `pg/spi`.

`PgReplService` mengimplementasikan `ReplHandlerSpi`. Koneksi tetap dipegang oleh sisi server, yang mencampur dan mengarahkan perintah SQL dan replikasi sesuai persyaratan `tablesync` PostgreSQL 19.

## Batasan

- Tolak perintah replikasi fisik (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` pada tabel dengan `REPLICA IDENTITY NOTHING` ditolak: `pgoutput` tidak dapat menyediakan tuple kunci.
- `prefer` mencoba TLS terlebih dahulu dan hanya beralih ke plaintext ketika server menolak upgrade; `allow` mencoba plaintext terlebih dahulu dan mencoba ulang dengan TLS ketika server menolak plaintext. Kegagalan autentikasi tidak diulang.
- Mesin terpisahkan dari backend; uji end-to-end adapter TiKV dengan container PostgreSQL 19 merupakan bagian dari lapisan peluncuran dan integrasi.

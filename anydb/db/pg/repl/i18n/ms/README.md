# anydb_pg_repl

Penyalinan logik dua hala antara PostgreSQL 19 standard dan TiKV.

Arah keluar menukar TiKV CDC kepada `pgoutput` v1–v4; salinan PostgreSQL 19 yang tidak diubahsuai boleh terus melaksanakan `CREATE SUBSCRIPTION` pada `anydb`.

Arah masuk menggunakan salinan induk standard, mengekalkan lajur TOAST yang tidak berubah, dan menanda setiap operasi tulis untuk mengelakkan CDC arah keluar menghantar semula tulisan tersebut ke salinan induk.

## Arah keluar

`LsnTsoCodec` memetakan satu cap masa penyerahan TiKV kepada tiga kedudukan PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Pemetaan ini membentuk susunan total pada 59 bit rendah TSO. Semasa permulaan, `assert_commit_ts` menolak cap masa yang melebihi tetingkap.

`PrimaryKeepalive.wal_end` tidak melebihi `(min_unflushed_commit_ts - 1) << 1`; isyarat jantung tidak akan mengesahkan transaksi yang belum sampai ke salinan.

`ReplHandlerSpi` mengendalikan `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` dan `START_REPLICATION ... LOGICAL`. `systemid` diambil daripada `hash64(pd_cluster_id, keyspace_id)` dan tidak mendedahkan pengecam PD.

Pilihan `streaming`, `two_phase` dan `messages` dalam `START_REPLICATION` diteruskan secara asal ke `StreamSetup` dan aliran siaran. `streaming` memerlukan `proto_version` sekurang-kurangnya 2, manakala `two_phase` sekurang-kurangnya 3 dan slot mesti dicipta dengan `two_phase` diaktifkan; jika tidak, ralat protokol dikembalikan.

Keadaan slot ditulis ke `SYS_REPL_SLOT`, dan epoch pajakan meningkat secara monotonik. Pengambilan, pengesahan dan pelepasan semuanya merupakan operasi tulis compare-and-put pada baris yang telah dibaca; dua worker tidak mungkin memenangi epoch yang sama pada masa yang sama. Worker lama akan menerima `LeaseFenced` dan tidak akan menindih kedudukan yang telah disahkan. Setiap `StandbyStatusUpdate` memanggil `SetGCBarrier` PD dengan `confirmed_commit_ts - 1` untuk memasang penghalang GC, dengan pengecam `anydb_ks{id}_slot_{id}` yang berawalan keyspace.

`SYS_REPL_SNAPSHOT` menyimpan rekod `SNAPSHOT 'export' | 'use' | 'nothing'` pada peringkat kluster; mana-mana worker `tablesync` pada teras yang berbeza boleh membaca `snapshot_ts` yang sama. Semasa mengeksport snapshot, titik selamat perkhidmatan PD juga didaftarkan untuk mengelakkan data dipulihkan oleh GC sebelum `COPY` awal selesai.

## Bingkai

`ResolvedHeap` menggabungkan aliran data dengan peristiwa `SYS_META_OBJ` / `SYS_DDL_JOB` menjadi satu urutan mengikut `(commit_ts, start_ts)`.

- `TRUNCATE` dalam mod A mengeluarkan `Truncate ('T')` pada cap masa penyerahannya sendiri, bersama bit pilihan `CASCADE` dan `RESTART IDENTITY` bagi pernyataan tersebut, mendaftar skop lama yang telah dinyahaktifkan, dan menyekat kunci pemadaman tertunda bagi `old_scope_id`.
- Jenis lanjutan (`i8..u128`, `vector`) menghantar `Type ('Y')` sebelum `Relation ('R')` pertama yang merujuk kepadanya.
- `Relation` hanya menetapkan tanda kunci utama `0x01`; `NOT NULL` dan nilai lalai disediakan oleh direktori salinan.
- `OldValue` yang hilang semasa muatan sejuk disemak semula pada `commit_ts - 1`; jika masih hilang, ralat dilaporkan, dan kemas kini tidak akan sekali-kali dianggap sebagai sisipan.
- Rekod pembatalan v4 membawa `abort_lsn` / `abort_time` sepanjang 24 bait.
- Transaksi dijana baris demi baris; antara setiap baris, barisan hantar dikosongkan. Satu aliran boleh menyimpan sehingga 64 MiB dalam penimbal (`ReplConfig::max_buffer_len`).

## Arah masuk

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

`SslMode` menerima `disable`, `allow`, `prefer`, `require`, `verify-ca` dan `verify-full`.

`PgReplSubscriber` melaksanakan `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `COPY` awal dan `START_REPLICATION ... (origin 'none', proto_version '4')` secara berturutan. `applied_lsn` memberikan kedudukan penyerahan terakhir yang telah ditulis ke cakera; pemanggil boleh menyimpannya secara berterusan dan menghantarnya kepada `resume_from` selepas menyambung semula.

`InboundState` menerapkan mesej yang diterima ke `InboundSink`. `Origin` merekodkan dan menggunakan kedudukan sumber huluan terkini; `Message` digunakan tetapi tidak mengubah keadaan; `BeginPrepare` memulakan transaksi dua fasa, manakala `Prepare` kemudiannya diserahkan kepada `InboundSink::prepare`. Apabila lajur `'u'` ditemui, baris semasa TiKV dibaca dahulu sebelum nilai asalnya ditulis semula; `NULL` tidak akan sekali-kali ditulis.

Kaitan penulisan ke cakera turut menerima `session_replication_role = replica`; enjin menanda setiap transaksi dengan `REPL_INBOUND_SOURCE = 1`, yang bekerjasama dengan `filter_loop` arah keluar untuk membentuk gelung sifar dua hala.

## Sempadan bahagian belakang

`ReplBackend` ialah satu-satunya kontrak storan. Lapisan penggunaan melaksanakannya menggunakan klien keyspace, cache direktori dan klien PD; `pg/repl` terletak di bawah `pg/server` dan hanya bergantung pada `pg/spi`.

`PgReplService` melaksanakan `ReplHandlerSpi`. Sambungan tetap dipegang oleh pelayan, yang mengagihkan SQL dan arahan replikasi secara bercampur mengikut keperluan `tablesync` PostgreSQL 19.

## Had

- Arahan replikasi fizikal (`BASE_BACKUP`, `UPLOAD_MANIFEST`) akan ditolak.
- `DELETE` pada jadual yang mempunyai `REPLICA IDENTITY NOTHING` akan ditolak: `pgoutput` tidak dapat memberikan tupel kunci.
- `prefer` akan cuba TLS dahulu, dan hanya kembali kepada sambungan tanpa TLS apabila pelayan menolak peningkatan TLS; `allow` akan cuba sambungan tanpa TLS dahulu, dan apabila pelayan menolak sambungan tanpa TLS, ia akan cuba semula dengan TLS. Kegagalan pengesahan tidak akan dicuba semula.
- Enjin terasing daripada backend; penyesuai TiKV dan pengujian hujung-ke-hujung bagi bekas PostgreSQL 19 termasuk dalam lapisan pengedaran dan integrasi.

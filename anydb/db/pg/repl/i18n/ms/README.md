# anydb_pg_repl

Replikasi logik dua hala antara PostgreSQL 19 standard dan TiKV.

Arah keluar menukarkan CDC TiKV kepada `pgoutput` v1–v4; replika PostgreSQL 19 yang tidak diubah suai boleh melaksanakan `CREATE SUBSCRIPTION` secara langsung terhadap `anydb`.

Arah masuk memproses primary standard, mengekalkan lajur TOAST yang tidak berubah, dan menanda setiap operasi tulis untuk mengelakkan CDC keluar daripada menghantar semula tulis kepada primary.

## Arah Keluar

`LsnTsoCodec` memetakan cap masa commit TiKV kepada tiga kedudukan PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Pemetaan ini membentuk susunan lengkap ke atas 59 bit bawah TSO. Semasa permulaan, `assert_commit_ts` menolak cap masa di luar tetingkap tersebut.

`PrimaryKeepalive.wal_end` tidak melebihi `(min_unflushed_commit_ts - 1) << 1`; denyut nadi tidak pernah mengesahkan urus tadbir yang belum dihantar kepada replika.

`ReplHandlerSpi` mengendalikan `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT`, dan `START_REPLICATION ... LOGICAL`. `systemid` ditetapkan kepada `hash64(pd_cluster_id, keyspace_id)`, tanpa mendedahkan identiti PD.

Pilihan `streaming`, `two_phase`, dan `messages` pada `START_REPLICATION` diluluskan tanpa diubah ke `StreamSetup` dan aliran terbitan. `streaming` memerlukan `proto_version` ≥ 2; `two_phase` memerlukan ≥ 3 dan bahawa `two_phase` telah diaktifkan semasa penciptaan slot, jika tidak, ralat protokol dikembalikan.

Keadaan slot ditulis ke `SYS_REPL_SLOT`; epok sewa meningkat secara monoton. Pemerolehan, pengesahan dan pelepasan kesemuanya merupakan penulisan banding-dan-letak berdasarkan baris yang dibaca sebelum ini, justeru dua pekerja tidak mungkin memperoleh epok yang sama pada masa yang sama; pekerja lapuk menerima `LeaseFenced` dan tidak akan menulis ganti kedudukan yang telah disahkan. Setiap `StandbyStatusUpdate` memanggil `SetGCBarrier` PD dengan `confirmed_commit_ts - 1` untuk memasang penghalang GC, yang dikenal pasti melalui `anydb_ks{id}_slot_{id}` berawalan keyspace.

`SYS_REPL_SNAPSHOT` menyimpan rekod peringkat kluster bagi `SNAPSHOT 'export' | 'use' | 'nothing'`, supaya pekerja `tablesync` pada mana-mana teras boleh membaca `snapshot_ts` yang sama. Semasa mengeksport snapshot, titik selamat perkhidmatan PD juga didaftarkan untuk mengelakkan `COPY` awal daripada dituntut balik oleh GC sebelum selesai.

## Bingkai

`ResolvedHeap` menggabungkan aliran data dengan peristiwa `SYS_META_OBJ` / `SYS_DDL_JOB` kepada satu jujukan tersusun mengikut `(commit_ts, start_ts)`.

- Mod A `TRUNCATE` mengeluarkan `Truncate ('T')` pada pecah masa komitmen sendiri, membawa bit pilihan `CASCADE` dan `RESTART IDENTITY` penyataan, mendaftarkan skop lama yang telah ditarik balik, dan menyekat kekunci pembuangan berundur untuk `old_scope_id`.
- Jenis sambungan (`i8..u128`, `vector`) menghantar `Type ('Y')` sebelum `Relation ('R')` pertama yang merujuk kepadanya.
- `Relation` menetapkan hanya bendera kunci utama `0x01`; nilai `NOT NULL` dan lalai dibekalkan oleh katalog replika.
- `OldValue` yang gagal hit sejuk dicari pada `commit_ts - 1`; jika masih tiada, ralat dibangkitkan—kemas kini tidak sekali pun ditangani sebagai sisipan.
- Rekod gangguan v4 membawa 24 bait `abort_lsn` / `abort_time`.
- Tranzaksi dikeluarkan baris demi baris; antre hantar dibuang di antara baris, dan satu aliran menimpanya sehingga 64 MiB (`ReplConfig::max_buffer_len`).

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

`PgReplSubscriber` melaksanakan secara berurutan `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `COPY` awal, dan `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` memberikan kedudukan komitmen yang disimpan terakhir, yang boleh disimpan oleh pemanggil dan disalurkan kepada `resume_from` selepas menyambung semula.

`InboundState` menggunakan mesej yang diterima ke `InboundSink`. `Origin` merekodkan kedudukan sumber hulu paling terkini dan dimakan; `Message` dimakan tanpa mengubah keadaan; `BeginPrepare` membuka tranzaksi dua fasa, dan `Prepare` menyerahkan kepada `InboundSink::prepare`. Apabila lajur `'u'` ditemui, baris semasa dibaca terlebih dahulu dari TiKV dan nilai asal ditulis semula—ia tidak sekali pun ditulis sebagai `NULL`.

Hook kekekalan juga menerima `session_replication_role = replica`; enjin mencap setiap tranzaksi dengan `REPL_INBOUND_SOURCE = 1`, yang apabila digabungkan dengan `filter_loop` keluar, membentuk gelung sifar dua hala.

## Sempadan backend

`ReplBackend` ialah kontrak storan satu-satunya. Lapisan pelaksanaan melaksanakannya dengan klien ruang kekunci, kasi katalog, dan klien PD; `pg/repl` berada di bawah `pg/server` dan bergantung hanya kepada `pg/spi`.

`PgReplService` mengimplementasikan `ReplHandlerSpi`. Sambungan kekal dipegang oleh pihak pelayan, yang mencampurkan dan menghalakan arahan SQL dan replikasi mengikut keperluan `tablesync` PostgreSQL 19.

## Kekangan

- Tolak arahan replikasi fizikal (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` pada jadual dengan `REPLICA IDENTITY NOTHING` ditolak: `pgoutput` tidak dapat membekalkan tupel kunci.
- `prefer` mencuba TLS dahulu dan beralih kepada teks biasa hanya apabila pelayan menolak peningkatan; `allow` mencuba teks biasa dahulu dan mencuba semula dengan TLS apabila pelayan menolak teks biasa. Kegagalan pengesahan tidak dicuba semula.
- Enjin dinyahgandingkan daripada backend; ujian hujung ke hujung bagi penyesuai TiKV dengan kontena PostgreSQL 19 tergolong dalam lapisan penyebaran dan integrasi.

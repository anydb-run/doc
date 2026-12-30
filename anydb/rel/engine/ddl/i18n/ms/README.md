# anydb_ddl

Lapisan DDL dalam talian dan penyegaran pandangan termaterialisasi anydb.

`DdlJob` diagihkan mengikut `hash64(org_id)` kepada beberapa serpihan dalam `SYS_DDL_JOB`; `CREATE`, `ALTER`, dan `DROP` bagi organisasi berbeza masing-masing menggunakan kunci tersendiri, tanpa kunci global atau baris tumpuan.

`TRUNCATE` dan `DROP TABLE` hanya menukar nombor jadual fizikal atau skop dalam satu transaksi direktori, menyingkirkan deskripsi jadual, dan menulis julat baris lama serta semua julat indeks ke barisan GC. Pemusnahan julat dipacu oleh `GcCoordinator` bagi setiap Keyspace: `unsafe_destroy_range` hanya dipanggil setelah titik selamat GC dan titik selamat perkhidmatan PD API v2 kedua-duanya melepasi `drop_ts`, oleh itu masa yang diambil di bahagian hadapan tidak bergantung pada saiz jadual.

`CREATE INDEX` maju melalui empat peringkat: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; `WriteOnly` memulakan penyelenggaraan indeks bagi penulisan baharu; semasa `WriteReorg`, baris sedia ada diisi semula mengikut transaksi bersempadan; hanya `Public` yang kelihatan kepada pengoptimum; kemajuan setiap peringkat ditulis ke dalam `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <pemalar>` hanya mengemas kini `ColumnMeta::default_val` dan menambah `table_version`; bahagian pembaca menambah lajur mengikut nilai lalai tanpa perlu mengimbas. Nilai lalai yang mudah berubah seperti `random()` dan jujukan diubah kepada pengisian semula berkelompok bersempadan.

`ALTER TABLE` hanya menulis semula deskripsi direktori dan pemetaan OID, serta melarang perubahan nombor jadual fizikal atau skop; perubahan identiti fizikal mesti menggunakan `TRUNCATE`.

Jadual Mode A yang berkongsi Region menggunakan `StaleRead(target_ts)` bersama penulisan semula perbezaan transaksi, tanpa membekukan Region; hanya jadual fizikal eksklusif yang memanggil flashback peringkat Region apabila pentadbir memberi kebenaran dan `target_ts >= gc_safe_point`.

Paparan termaterialisasi menyokong penyegaran semula penuh dengan penukaran jadual secara atomik, serta penyegaran serentak berdasarkan sambungan luar kunci unik. Penyegaran serentak membaca imbasan kedua-dua belah mengikut halaman kunci unik, menyerahkan perbezaan minimum mengikut transaksi bersempadan, dan tidak memuatkan keseluruhan imbasan ke dalam memori. Penyelenggaraan tambahan CDC hanya menerima pertanyaan yang boleh diselenggara secara algebra, dan menggunakan pagar pajakan penulis tunggal `SYS_IVM_LEASE` untuk penyegaran berbilang nod.

Semua penulisan direktori diserahkan dalam transaksi yang sama dengan `commit_ts`-nya; perubahan struktur dan DML yang diperhatikan oleh CDC disusun mengikut urutan penyerahan yang ketat.

## Penggunaan

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // DDL dalam organisasi yang sama dijalankan secara bersiri; serpihan lain tidak terjejas.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Antara muka

### Giliran serpihan

- `DdlQueue::new`, `shard_of`: mengagihkan ke serpihan tetap mengikut cincangan organisasi.
- `DdlQueue::submit`, `next`, `pending`, `complete`: menulis, membaca dan membuang tugas dalam serpihan.
- `DdlQueue::try_lease`: menyewa satu serpihan; serpihan yang berbeza boleh disewa secara serentak.

### Pembinaan semula dan pemulihan jadual

- `DdlExecutor::truncate_table`: Mode B memperuntukkan nombor jadual fizikal baharu, Mode A memajukan skop, dan mengembalikan tugas GC yang sepadan dengan julat lama.
- `DdlExecutor::drop_table`: menyingkirkan deskripsi jadual dan pemetaan OID, serta mendaftar semua julat.
- `DdlExecutor::alter_table`: menambah versi jadual dan menulis semula deskripsi serta pemetaan OID secara atomik; perubahan identiti fizikal akan ditolak.
- `DdlExecutor::create_index`: membina indeks secara dalam talian, mengembalikan deskripsi akhir, bilangan baris yang diisi semula, `job_id` dan serpihan; jika gagal, tugas ditandakan sebagai `Failed`, dan peringkat yang telah diserahkan boleh disambung semula berdasarkan penanda ini.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: semasa `DROP` dan `TRUNCATE` diserahkan, kiraan bait logik jadual yang sepadan ditetapkan kepada sifar; bahagian pengebilan tidak perlu menunggu penyesuaian hanyutan.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: hanya memadamkan julat selepas titik selamat melepasi `drop_ts`.
- `GcQueue::acquire_lease`: memperoleh atau melanjutkan pajakan melalui perbandingan dan penulisan baris direktori; apabila berlaku persaingan serentak, hanya satu teras yang berjaya, manakala pajakan yang tamat tempoh menggunakan `lease_epoch` yang lebih tinggi sebagai pagar.
- `prefix_next`, `table_range`: had atas julat tanpa limpahan; apabila mencapai `i64::MAX`, ia berakhir pada `b'u'`.

### Lajur dan pemulihan

- `DdlExecutor::add_column`: nilai lalai malar ditulis terus ke direktori; nilai lalai yang mudah berubah mengembalikan `BackfillJob`.
- `DdlExecutor::run_backfill`: mengagihkan tugas imbasan mengikut cache Region tempatan, dan menulis semula baris sedia ada secara berkelompok; permintaan membawa sumber `not_fill_cache` dan `internal_ddl`. Apabila berlaku konflik penulisan, saiz kelompok dikurangkan dan dicuba semula; antara gelung, tugas bekerjasama melepaskan penjadualan, dan keseluruhan proses tertakluk kepada `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: imbasan `StaleRead` bersama penulisan semula perbezaan; baris dan semua indeks sekunder dipulihkan dalam transaksi yang sama, tanpa membekukan Region.
- `DdlExecutor::flashback_isolated`: mengesahkan kebenaran pentadbir dan titik selamat, kemudian memanggil `RegionFlashbackHook`.
- `load_table`: membaca deskripsi jadual terkini mengikut kunci objek direktori.

### Paparan termaterialisasi dan penyelenggaraan tambahan

- `MatView`: identiti paparan, nama, jadual fizikal yang kelihatan, algebra penyegaran monotonik, status sama ada telah diisi atau belum, dan senarai indeks unik calon; `MatView::new` mencipta paparan yang telah diisi, manakala `MatView::new_without_data` mencipta paparan yang belum diisi.
- `UniqueIndex`, `UniqueIndexSpec`: deskripsi indeks unik yang diperlukan untuk penyegaran serentak; hanya indeks unik lajur ringkas yang sah, tidak separa, tidak tertangguh, dan bukan ungkapan boleh digunakan untuk pemadanan perbezaan.
- `validate_concurrent`: menolak penyegaran serentak bagi paparan yang belum diisi atau yang kekurangan indeks unik yang sesuai, dan mengembalikan `55000`.
- `refresh_full`: menukar `phys_table_id` secara atomik, menyerahkan julat jadual lama kepada `DestroyHost` untuk pemulihan tertangguh, dan memajukan algebra penyegaran.
- `refresh_concurrently`: Membaca petikan baharu dan lama secara berperingkat mengikut kunci unik, kemudian menyerahkan perbezaan minimum dalam transaksi berhad; `begin_refresh` terlebih dahulu menempah pagar penyegaran mengikut paparan, manakala penyegaran serentak kedua terus menerima `RefreshEpochChanged`. Jika kegagalan berlaku di pertengahan, pagar akan dilepaskan dan paparan ditandakan memerlukan pemuatan semula penuh, bagi mengelakkan jadual yang kelihatan terperangkap dalam keadaan separuh segar tanpa penanda.
- `MatViewHost`: Peranan hos yang menguruskan penukaran jadual, perkongsian cap masa bacaan, imbasan petikan berperingkat, aplikasi perbezaan dalam satu transaksi, serta penempahan dan pelepasan pagar penyegaran semasa kegagalan. Aplikasi perbezaan mesti mengesahkan `expected_phys_table_id` dan `expected_refresh_epoch`.
- `ViewShape`, `action_for`: Menentukan sama ada pertanyaan boleh diselenggara secara tambahan; penapisan dan unjuran jadual tunggal, sambungan dalaman kunci primer dan asing yang berhad, serta `COUNT`/`SUM`/`AVG` akan menghasilkan `Delta`. Untuk kes-kes lain, ia akan kembali kepada penyegaran penuh.
- `ivm_lease_key`: Pajakan penyelenggaraan tambahan terletak pada `SYS_IVM_LEASE`, dengan kunci terdiri daripada organisasi, pangkalan data, dan paparan.
- `acquire`, `renew`, `mark_applied`, `release`: Mengekalkan pajakan melalui perbandingan dan penulisan; `acquire` menolak sentinel pemilik sifar (mengembalikan `22023`), manakala pajakan yang tamat tempoh akan diambil alih oleh epoch yang lebih tinggi. Penulis lama akan dihadkan oleh pagar pada penulisan seterusnya.

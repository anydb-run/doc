# anydb_ddl

Lapisan DDL daring dan penyegaran materialisasi view anydb.

`DdlJob` disebar ke beberapa shard di `SYS_DDL_JOB` berdasarkan `hash64(org_id)`; `CREATE`, `ALTER`, dan `DROP` dari organisasi yang berbeda masing-masing menggunakan kuncinya sendiri, tanpa kunci global maupun baris yang menjadi titik panas.

`TRUNCATE` dan `DROP TABLE` hanya menukar nomor tabel fisik atau skop dalam satu transaksi direktori, melepas deskripsi tabel, lalu menulis rentang baris lama beserta semua rentang indeks ke antrean GC. Penghancuran rentang digerakkan oleh `GcCoordinator` di setiap Keyspace: `unsafe_destroy_range` hanya dipanggil setelah titik aman GC PD API v2 dan titik aman layanan sama-sama melewati `drop_ts`, sehingga waktu eksekusi di latar depan tidak bergantung pada ukuran tabel.

`CREATE INDEX` berjalan melalui empat tahap: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`: mulai dari `WriteOnly`, penulisan baru mulai memelihara indeks; selama `WriteReorg`, baris yang ada diisi ulang menggunakan transaksi terbatas; hanya tahap `Public` yang terlihat oleh pengoptimal. Kemajuan setiap tahap ditulis ke `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <konstanta>` hanya memperbarui `ColumnMeta::default_val` dan menaikkan `table_version`; sisi pembaca melengkapi kolom dengan nilai default tanpa perlu pemindaian. Nilai default yang berubah-ubah seperti `random()` dan urutan diubah menjadi pengisian ulang bertahap dengan batas.

`ALTER TABLE` hanya menulis ulang deskripsi direktori dan pemetaan OID, serta tidak diizinkan mengubah nomor tabel fisik atau skop; perubahan identitas fisik harus menggunakan `TRUNCATE`.

Tabel Mode A yang berbagi Region menggunakan `StaleRead(target_ts)` ditambah penulisan ulang selisih transaksi, tanpa membekukan Region; flashback tingkat Region hanya dipanggil untuk tabel fisik eksklusif jika administrator memberikan otorisasi dan `target_ts >= gc_safe_point`.

View termaterialisasi mendukung penyegaran penuh dengan penggantian tabel secara atomik, serta penyegaran konkuren berdasarkan join luar dengan kunci unik. Penyegaran konkuren membaca snapshot kedua sisi secara terbagi berdasarkan kunci unik, lalu mengirimkan selisih minimum menggunakan transaksi terbatas, tanpa memuat seluruh snapshot ke memori. Pemeliharaan inkremental CDC hanya menerima kueri yang dapat dipelihara secara aljabar, dan menggunakan batas sewa penulis tunggal `SYS_IVM_LEASE` untuk menyegarkan beberapa node.

Semua penulisan direktori dikirimkan dalam transaksi yang sama dengan `commit_ts`-nya; perubahan struktur dan DML yang diamati oleh CDC tersusun secara ketat sesuai urutan pengiriman.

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
  // DDL dalam organisasi yang sama dieksekusi secara berurutan; shard lain tidak terpengaruh.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Antarmuka

### Antrean shard

- `DdlQueue::new`, `shard_of`: melakukan hashing berdasarkan organisasi ke shard yang tetap.
- `DdlQueue::submit`, `next`, `pending`, `complete`: menulis, membaca, dan menghapus tugas di dalam shard.
- `DdlQueue::try_lease`: menyewa satu shard; shard yang berbeda dapat disewa secara bersamaan.

### Pembangunan ulang dan pemulihan tabel

- `DdlExecutor::truncate_table`: Mode B mengalokasikan nomor tabel fisik baru, Mode A memajukan skop, lalu mengembalikan tugas GC yang sesuai dengan rentang lama.
- `DdlExecutor::drop_table`: melepas deskripsi tabel dan pemetaan OID, lalu mendaftarkan semua rentang.
- `DdlExecutor::alter_table`: menaikkan versi tabel dan menulis ulang deskripsi serta pemetaan OID secara atomik; perubahan identitas fisik akan ditolak.
- `DdlExecutor::create_index`: membuat indeks secara online, lalu mengembalikan deskripsi akhir, jumlah baris yang diisi ulang, `job_id`, dan shard; jika gagal, tugas ditandai sebagai `Failed`, dan tahap yang telah dikirimkan dapat dilanjutkan berdasarkan penandaan tersebut.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: saat `DROP` atau `TRUNCATE` dikirimkan, hitungan byte logis tabel terkait diatur ke nol, sehingga sisi penagihan tidak perlu menunggu rekonsiliasi drift.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: hanya menghapus rentang setelah titik aman melewati `drop_ts`.
- `GcQueue::acquire_lease`: memperoleh atau memperpanjang sewa melalui perbandingan dan penulisan baris direktori; saat terjadi persaingan konkuren, hanya satu inti yang berhasil, sedangkan sewa yang kedaluwarsa dibatasi oleh `lease_epoch` yang lebih tinggi.
- `prefix_next`, `table_range`: batas atas rentang tanpa overflow; jika nilainya `i64::MAX`, rentang berakhir pada `b'u'`.

### Kolom dan pemulihan

- `DdlExecutor::add_column`: nilai default konstan langsung ditulis ke direktori; nilai default yang berubah-ubah mengembalikan `BackfillJob`.
- `DdlExecutor::run_backfill`: membagi tugas pemindaian berdasarkan cache Region lokal, lalu menulis ulang baris yang ada secara bertahap; permintaan menyertakan sumber `not_fill_cache` dan `internal_ddl`. Jika terjadi konflik penulisan, ukuran batch diperkecil dan dicoba ulang; antar siklus, tugas berkolaborasi untuk melepaskan penjadwalan, dan seluruh proses dibatasi oleh `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: melakukan pemindaian `StaleRead` ditambah penulisan ulang selisih; baris beserta semua indeks sekunder dipulihkan dalam transaksi yang sama, tanpa membekukan Region.
- `DdlExecutor::flashback_isolated`: memverifikasi otorisasi administrator dan titik aman, lalu memanggil `RegionFlashbackHook`.
- `load_table`: membaca deskripsi tabel terbaru berdasarkan kunci objek direktori.

### View termaterialisasi dan pemeliharaan inkremental

- `MatView`: berisi identifikasi view, nama, tabel fisik yang terlihat, aljabar penyegaran monoton, status sudah terisi, serta daftar indeks unik kandidat; `MatView::new` membuat view yang sudah terisi, sedangkan `MatView::new_without_data` membuat view yang belum terisi.
- `UniqueIndex`, `UniqueIndexSpec`: deskripsi indeks unik yang diperlukan untuk penyegaran konkuren; hanya indeks unik kolom sederhana yang valid, tidak parsial, tidak tertunda, dan tidak berbasis ekspresi yang dapat digunakan untuk pencocokan diferensial.
- `validate_concurrent`: menolak penyegaran konkuren pada tampilan yang belum terisi atau yang tidak memiliki indeks unik yang sesuai, dan mengembalikan `55000`.
- `refresh_full`: melakukan pertukaran atomik `phys_table_id`, menyerahkan rentang tabel lama kepada `DestroyHost` untuk penghapusan tertunda, dan meningkatkan generasi penyegaran.
- `refresh_concurrently`: Membaca snapshot lama dan baru secara berhalaman berdasarkan kunci unik, lalu mengirimkan perbedaan minimal dalam transaksi terbatas; `begin_refresh` terlebih dahulu menempati pagar pembaruan per tampilan, pembaruan konkuren kedua langsung menerima `RefreshEpochChanged`, kegagalan di tengah proses akan melepaskan pagar dan menandai tampilan perlu dimuat ulang secara penuh, sehingga tabel yang terlihat tidak tertahan dalam kondisi setengah diperbarui tanpa penanda.
- `MatViewHost`: Peran host untuk penggantian tabel, timestamp baca bersama, pemindaian snapshot berhalaman, penerapan perbedaan dalam satu transaksi, serta penguasaan dan pelepasan pagar pembaruan saat kegagalan; penerapan perbedaan wajib memverifikasi `expected_phys_table_id` dan `expected_refresh_epoch`.
- `ViewShape`, `action_for`: Menentukan apakah kueri dapat dipelihara secara inkremental; pemfilteran dan proyeksi tabel tunggal, inner join kunci primer-asing terbatas, serta `COUNT`/`SUM`/`AVG` menghasilkan `Delta`, kasus lainnya beralih ke pembaruan penuh.
- `ivm_lease_key`: Sewa pemeliharaan inkremental berada di `SYS_IVM_LEASE`, dengan kunci yang terdiri dari organisasi, database, dan tampilan.
- `acquire`, `renew`, `mark_applied`, `release`: Memelihara sewa melalui perbandingan dan penulisan; `acquire` menolak sentinel pemilik nol (mengembalikan `22023`), sewa yang kedaluwarsa diambil alih dengan epoch yang lebih tinggi, penulis lama akan dihadang oleh pagar pada penulisan berikutnya.

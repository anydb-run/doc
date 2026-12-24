# anydb_store

Penyimpanan baris dan perutean transaksi anydb.

Data baris dikodekan menggunakan TiKV Row Format v2 dan dilengkapi checksum CRC32; `values` berisi muatan v2 tanpa label (bilangan bulat memakai little-endian lebar minimum, floating-point memakai pengodean 8 byte yang dapat dibandingkan, teks dan vektor berupa byte mentah), selaras dengan `write_v2_as_datum` TiKV. Byte checksum dihitung menurut spesifikasi `encode_for_checksum` yaitu `i64_le`, `u64_le`, `u32_le(len) || raw`. Checksum dihitung ulang langsung atas potongan muatan mentah; proyeksi sebagian kolom tidak akan mendekode atau menyalin kolom yang tidak diminta. Saat membaca, proyeksi dilakukan menurut mask kolom, dan kolom yang hilang otomatis mengambil `ColumnMeta::default_val`. Oleh karena itu, `ADD COLUMN DEFAULT <konstanta>` tidak perlu menulis ulang baris yang sudah ada.

Setiap kunci baca-tulis pada tabel bersama Mode A menyertakan `_scope_id`; rentang pemindaian dibatasi dalam `[0x04 || scope, 0x04 || (scope + 1))`, sehingga antarorganisasi tidak saling membaca data.

Lapisan transaksi menggerakkan tiga bentuk secara terpadu: pesimistis, optimistis, dan pipeline. Penguncian titik kunci tunggal memakai `WakeUpModeForceLock`, sedangkan penguncian batch multi-kunci memakai `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` dipetakan ke kunci bersama TiKV 9, sedangkan `FOR UPDATE` / `FOR NO KEY UPDATE` dipetakan ke kunci eksklusif, keduanya mendukung `NOWAIT` dan `SKIP LOCKED`.

`READ COMMITTED` secara default mengaktifkan `RcCheckTs`: konflik dicoba ulang secara terbatas dalam `TimeoutBudget`; pemindaian berhalaman memulai ulang seluruh pemindaian saat memperbarui stempel waktu, agar pernyataan yang sama tidak melihat snapshot berbeda antarhalaman.

`SAVEPOINT` menyimpan penulisan, `NOTIFY`, serta intensitas kunci tiap kunci berdasarkan kedalaman di lapisan tumpukan lokal; pembatalan transaksi anak hanya melepaskan kunci baris yang baru ditambahkan di lapisan ini. Jika lapisan ini meningkatkan kunci bersama dari lapisan luar menjadi kunci eksklusif, pembatalan akan menurunkannya kembali menjadi kunci bersama, sementara kunci di lapisan luar tetap tidak berubah. Kunci yang akan dilepaskan dideduplikasi menggunakan himpunan hash, sehingga biaya pembatalan sebanding dengan jumlah kunci di lapisan ini.

`SERIALIZABLE` memverifikasi melalui `Mutation::Lock` pada kunci baca-titik dan baris versi `SYS_SSI_EPOCH` tingkat tabel, lalu menolak write skew konkuren saat commit dan mengembalikan `40001`. Baik penguncian set baca maupun pra-tulis baris era menyertakan `DoConstraintCheck` untuk mencegah TiKV 9 melewatkan pemeriksaan konflik versi. Saat memanggil `SqlTxn::scan*` langsung, era didaftarkan menurut awalan rentang: kunci primer tanpa label atau handle publik tidak dapat dibedakan secara byte dari scope Mode A, karena itu era tanpa scope dan era scope kandidat didaftarkan bersamaan untuk mencegah pemindaian Mode B melewatkan phantom read tingkat tabel. Era untuk tabel atau scope yang sama hanya dibaca sekali.

## Penggunaan

Contoh berikut mengaktifkan fitur `mock` untuk langsung menggerakkan klaster simulasi dalam proses:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Penulisan tetap berada di lapisan tumpukan lokal dan baru masuk ke TiKV saat commit.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Antarmuka

### Penyimpanan baris

- `TableStore::new`: mengikat deskripsi tabel dan kolom kunci primer, serta memverifikasi nomor tabel fisik dan scope Mode A.
- `TableStore::row_key`, `row_range`: kunci baris dan rentang yang menyertakan scope.
- `TableStore::get`, `batch_get`, `scan`: membaca menurut mask kolom, dan kolom yang hilang diisi nilai default direktori; `batch_get` terlebih dahulu memeriksa lapisan tumpukan transaksi, lalu menggabungkan kunci lainnya menjadi satu pembacaan batch snapshot, untuk dipakai oleh `BatchPointGet` dan `IndexLookUp` saat kembali ke tabel.
- `TableStore::scan_index`: memindai indeks sekunder; dalam mode `SERIALIZABLE`, sekaligus mencatat versi predikat tingkat tabel. Rentang kunci mengubah endpoint `Included` / `Excluded` menjadi batas pemindaian semi-terbuka.
- `TableStore::put_row`, `insert`, `update`, `delete`: penulisan dan pemeliharaan indeks sekunder; `put_row` tidak memelihara indeks; `tier_policy` mengembalikan `Error::ReadOnlyTier` (`25006`) saat menolak penulisan. `insert` menambahkan `Assertion::NotExist` pada kunci baris utama dan kunci indeks unik `NULL` yang tidak terdegradasi; penyisipan duplikat ditolak oleh pra-tulis. Penghapusan dan pembaruan menggunakan kembali panjang baris asli yang telah dibaca; penghapusan hanya mendekode kunci dan kolom yang diperlukan predikat; penghapusan indeks penutup hanya menggunakan `IndexSpec::key_of` untuk membentuk kunci, sehingga kolom `INCLUDE` tidak perlu masuk ke proyeksi penghapusan.
- `TableStore::prepare_backfill`: menghasilkan spesifikasi indeks yang dapat digunakan kembali untuk pembuatan indeks online, agar dapat dipakai berulang baris demi baris oleh pengisian ulang DDL.
- `encode_row`, `decode_row`: pengodean dan dekode Row v2; muatan dilepas labelnya, dan `decode_row` menghitung ulang CRC32 atas muatan mentah menurut spesifikasi TiKV.

### Transaksi

- `SqlTxn::begin_mock`, `begin_tikv`: membuat transaksi; `SqlTxnCfg` menentukan level isolasi, mode konkurensi, `txn_source`, dan anggaran timeout. `begin_mock` hanya dikompilasi saat fitur `mock` diaktifkan; build produksi secara default tidak menyertakan klaster simulasi dalam proses.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: baca-titik terlebih dahulu memeriksa lapisan tumpukan, lalu membaca snapshot TiKV; `batch_get` hanya mengirimkan kunci yang tidak ditemukan di lapisan tumpukan ke satu pembacaan snapshot batch; pemindaian membaca secara berhalaman dan menggabungkan penulisan lokal, sehingga penghapusan lokal tidak membuat hasil kurang dari `limit`; pemindaian rentang setelah flush pipeline mengembalikan tidak didukung.
- `SqlTxn::lock_key_li`, `get_for_update`: mengunci menurut `LockStrength` dan `LockWait`; `NoWait` mengembalikan `55P03`, sedangkan `SkipLocked` melewati kunci yang berkonflik.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: penulisan dan penyangga notifikasi transaksi anak; kedalaman dasar tidak mencatat log pembatalan lapisan atas yang ditumpuk, dan `RELEASE` serta `ROLLBACK TO` langsung mengeluarkan log transaksi anak lalu menggabungkannya ke lapisan induk, tanpa mengkloning setiap kunci.
- `SqlTxn::flush_chunk`: Hanya mengaktifkan penulisan pipeline saat tidak ada kunci pesimistis dan tidak ada savepoint; setelah flush, `ROLLBACK TO SAVEPOINT` ditolak.
- `SqlTxn::commit`, `rollback`: Eksekusi validasi SSI sebelum commit; rollback langsung melepaskan semua kunci. TiKV nyata menggunakan titik baca `RcCheckTs` pada `start_ts` untuk mendeteksi commit konkuren sekaligus dalam satu operasi, tanpa perlu meminta stempel waktu PD tambahan; simulator menelusuri tabel versi lokal.
- `SqlTxn::attach_schema_validator`: Menempelkan bukti lease lokal pada node; saat lease masih berlaku dan versinya cocok, commit melewati pembacaan direktori. Jika lease kedaluwarsa atau versinya tidak sesuai, beralih ke pemeriksaan pagar direktori yang otoritatif.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: Mencatat `UsageDelta` (byte baris, byte indeks, jumlah baris tertulis) berdasarkan kedalaman savepoint; `RELEASE` menggabungkan, `ROLLBACK TO` membuang, dan hanya dilipat ke dalam `TxnOutcome.usage` pada `COMMIT`.

### Status dan Kesalahan

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; setelah gagal hanya rollback yang diizinkan, kode kesalahan `25P02`.
- `Error::sqlstate`: `40001` kegagalan serialisasi, `55P03` kunci tidak tersedia, `57014` pernyataan melebihi batas waktu, `25P04` transaksi melebihi batas waktu, `25P03` idle dalam transaksi melebihi batas waktu, `25006` lapisan hanya baca, `0A000` tidak didukung; kesalahan direktori dan indeks yang dibungkus tetap menggunakan SQLSTATE-nya sendiri, dan konsisten dengan `to_pg_diag().sqlstate`.

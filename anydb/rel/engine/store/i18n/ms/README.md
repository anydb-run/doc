# anydb_store

Penyimpanan baris dan laluan transaksi anydb.

Data baris dikodkan mengikut TiKV Row Format v2 dengan pengesahan CRC32; `values` mengandungi muatan v2 tanpa label (integer menggunakan lebar minimum little-endian, titik apung menggunakan kod boleh banding 8 pita, teks dan vektor sebagai bait asal), selaras dengan TiKV `write_v2_as_datum`; bait pengesahan dikira mengikut spesifikasi `i64_le`, `u64_le`, `u32_le(len) || raw` dalam `encode_for_checksum`. Pengesahan dikira semula secara langsung atas gubahan muatan asal; projeksi sebahagian lajur tidak menyahkod atau menyalin lajur yang tidak diminta. Semasa pembacaan, projeksi mengikut topeng lajur; lajur hilang secara automatik mengambil `ColumnMeta::default_val`, oleh itu `ADD COLUMN DEFAULT <pemalar>` tidak perlu menulis semula baris sedia ada.

Setiap kunci baca/tulis dalam jadual bersama Mode A membawa `_scope_id`; julat imbasan dikekang dalam `[0x04 || scope, 0x04 || (scope + 1))`; tiada pembacaan silang antara organisasi.

Lapisan transaksi memacu secara seragam tiga bentuk — pesimis, optimis dan paipline: kunci titik berkunci tunggal menggunakan `WakeUpModeForceLock`, kunci pukal berkunci pelbagai menggunakan `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` dipetakan ke kunci bersama TiKV 9, `FOR UPDATE` / `FOR NO KEY UPDATE` dipetakan ke kunci eksklusif; kedua-duanya menyokong `NOWAIT`, `SKIP LOCKED`.

`READ COMMITTED` secara lalai mengaktifkan `RcCheckTs`: pertembungan dicuba semula dalam had `TimeoutBudget`; imbasan berhalaman membuka semula seluruh imbasan semasa pembaharuan petanda masa, mengelakkan penyataan yang sama melihat peti berbeza merentas halaman.

`SAVEPOINT` menyimpan penulisan, `NOTIFY` dan kekuatan kunci setiap kunci mengikut kedalaman dalam lapisan timbunan tempatan; gelung belakang subtransaksi hanya membebaskan kunci baris yang ditambah baharu di lapisan ini; apabila lapisan ini mempromosikan kunci bersama luaran menjadi kunci eksklusif, gelung belakang menurunkan semula ke kunci bersama, kunci luaran kekal tidak berubah. Kunci yang menunggu pembebasan dipintas duplikat menggunakan set hash; kos gelung belakang berkadar terus dengan bilangan kunci di lapisan ini.

`SERIALIZABLE` melalui `Mutation::Lock` pada kunci baca titik dan pengesahan baris versi `SYS_SSI_EPOCH` peringkat jadual, menolak kecondongan tulis serentak semasa penghantaran dan mengembalikan `40001`. Kunci set baca dan pra-tulisan baris era kedua-duanya membawa `DoConstraintCheck`, mengelakkan TiKV 9 melewati pemeriksaan pertembungan versi. Panggilan terus `SqlTxn::scan*` mendaftarkan era mengikut prefiks julat: kunci utama tanpa simbol atau penyongsang awam dan skop Mode A tidak dapat dibezakan secara bait, oleh itu dua era — tanpa skop dan calon skop — didaftarkan serentak, mengelakkan imbasan Mode B terlepas baca hantu peringkat jadual. Era untuk jadual atau skop yang sama hanya dibaca sekali.

## Penggunaan

Contoh di bawah mengaktifkan ciri `mock` dan memacu kluster simulasi dalaman proses secara langsung:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Penulisan kekal dalam lapisan timbunan tempatan; hanya memasuki TiKV semasa penghantaran.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Antara Muka

### Penyimpanan Baris

- `TableStore::new`: mengikat penerangan jadual dan lajur kunci utama, memvalidasi nombor jadual fizikal dan skop Mode A.
- `TableStore::row_key`, `row_range`: kunci baris dan julat dengan skop.
- `TableStore::get`, `batch_get`, `scan`: baca mengikut topeng lajur, lajur hilang diisi dengan nilai lalai katalog; `batch_get` semasa lapisan timbunan transaksi dahulu, kunci lain digabungkan menjadi satu baca peti pukal, untuk digunakan oleh `BatchPointGet` dan `IndexLookUp` kembali ke jadual.
- `TableStore::scan_index`: mengimbas indeks sekunder; di bawah `SERIALIZABLE`, turut mendaftarkan versi predikat peringkat jadual. Julat kunci menukar hujung `Included` / `Excluded` kepada sempadan imbasan separa terbuka.
- `TableStore::put_row`, `insert`, `update`, `delete`: penulisan dan penyelenggaraan indeks sekunder; `put_row` tidak menyelenggara indeks; apabila `tier_policy` menolak penulisan, mengembalikan `Error::ReadOnlyTier` (`25006`). `insert` melampirkan `Assertion::NotExist` pada kunci baris utama dan kunci indeks unik bukan `NULL` yang tidak diturunkan; penyisipan berduplikat ditolak oleh pra-tulisan. Pemadaman dan kemasini mengguna semula panjang baris asal yang telah dibaca; pemadaman hanya menyahkod kunci dan lajur yang diperlukan oleh predikat; pemadaman indeks liputan hanya menggunakan `IndexSpec::key_of` untuk membina kunci, oleh itu lajur `INCLUDE` tidak perlu masuk ke dalam projeksi pemadaman.
- `TableStore::prepare_backfill`: menjana spesifikasi indeks boleh guna semula untuk pembinaan indeks dalam talian, untuk digunakan semula baris demi baris dalam pengisian semula DDL.
- `encode_row`, `decode_row`: kod/penyahkod Row v2; muatan tanpa label, `decode_row` mengira semula CRC32 atas muatan asal mengikut spesifikasi TiKV.

### Transaksi

- `SqlTxn::begin_mock`, `begin_tikv`: mencipta transaksi, `SqlTxnCfg` menentukan peringkat pengasingan, mod serentak, `txn_source` dan bajet tamat masa. `begin_mock` hanya dikompilasi apabila ciri `mock` diaktifkan; binaan produksi secara lalai tidak memasukkan kluster simulasi dalaman proses.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: baca titik semasa lapisan timbunan dahulu, kemudian baca peti TiKV; `batch_get` hanya menghantar kunci yang tidak mengenai lapisan timbunan ke dalam satu baca peti pukal; imbasan berhalaman membaca dan menggabungkan penulisan tempatan, pemadaman tempatan tidak menjadikan hasil kurang daripada `limit`; imbasan julat selepas penyegaran paipline mengembalikan tidak disokong.
- `SqlTxn::lock_key_li`, `get_for_update`: mengunci mengikut `LockStrength` dan `LockWait`; `NoWait` mengembalikan `55P03`, `SkipLocked` melangkau kunci pertembungan.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: penulisan dan penimbalan pemberitahuan subtransaksi; kedalaman asas tidak merekodkan log nyahbatal lapisan timbunan atasan, `RELEASE` dan `ROLLBACK TO` terus mengeluarkan log subtransaksi dan menggabungkannya ke lapisan ibu, tidak mengklon untuk setiap kunci.
- `SqlTxn::flush_chunk`: Hanya aktifkan penulisan paip apabila tiada kunci pesimistik dan tiada titik simpanan; selepas penulisan, tolak `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: Laksanakan semakan SSI sebelum komit; pembalikan melepaskan semua kunci serta-merta. TiKV sebenar menggunakan set baca titik `RcCheckTs` pada `start_ts` untuk mengesan komit serentak sekali gus, tanpa lagi memohon cap masa PD secara tambahan; emulator menyemak jadual versi tempatan.
- `SqlTxn::attach_schema_validator`: Pasangkan bukti pajakan tempatan nod; apabila pajakan masih sah dan versinya sepadan, komit akan melangkau bacaan direktori; apabila tamat tempoh atau versinya tidak sepadan, kembali kepada pemeriksaan pagar direktori yang berwibawa.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: Rekod `UsageDelta` (bait baris, bait indeks, bilangan baris yang ditulis) mengikut kedalaman titik simpanan; `RELEASE` digabungkan, `ROLLBACK TO` dibuang, dan hanya dilipat dalam `TxnOutcome.usage` bagi `COMMIT`.

### Status dan ralat

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; selepas gagal, hanya pembalikan dibenarkan, kod ralat `25P02`.
- `Error::sqlstate`: `40001` kegagalan penserialan, `55P03` kunci tidak tersedia, `57014` tamat tempoh pernyataan, `25P04` tamat tempoh transaksi, `25P03` tamat tempoh lengang dalam transaksi, `25006` lapisan baca-sahaja, `0A000` tidak disokong; ralat direktori dan indeks yang dibalut menggunakan SQLSTATE masing-masing, dan selaras dengan `to_pg_diag().sqlstate`.

# anydb_index

Indeks sekunder, nilai terklaster, indeks vektor, dan pengisian ulang daring di anydb.

Pengkodean kunci-nilai secara ketat selaras dengan TiKV 9 `IndexScanExecutor`: indeks terklaster unik menulis ke `IndexValueForClusteredIndexVersion1`, indeks biasa menambahkan handle ke akhir kunci, dan `NULLS DISTINCT` serta `NULLS NOT DISTINCT` pada PostgreSQL keduanya memiliki semantik yang pasti. Indeks parsial dan indeks ekspresi dievaluasi secara lokal sebelum ditulis; kolom cakupan `INCLUDE` disimpan sebagai nilai lokal dan didekodekan oleh `KvScan` tanpa diteruskan ke TiKV.

Indeks vektor menyediakan tabel adjensensi KV dan tata letak biner `VectorFloat32`, dipartisi menurut `[0x04, scope]` Mode A, dan mendukung pencarian L2, kosinus, serta hasil kali dalam. Pembuatan indeks daring menggunakan mesin keadaan `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; hanya `Public` yang terlihat oleh optimizer.

## Penggunaan

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // Mendekodekan kembali ke kolom kunci, kolom INCLUDE, dan handle, tanpa perlu kembali ke tabel.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Antarmuka

### Kunci dan Nilai

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` tetap delapan byte; `Common` (termasuk semua tabel Mode A) menggunakan header terversi `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: berdasarkan `UNIQUE NULLS [NOT] DISTINCT` memutuskan apakah handle ditambahkan beserta penanda nilai; `IndexSpec::key_of` hanya mengkodekan kunci, untuk digunakan kembali oleh penghapusan dan indeks cakupan.
- `IndexSpec` meng-cache prefiks kunci bersama saat pertama kali digunakan; entri dan dekoding selanjutnya tidak memvalidasi tata letak secara berulang.
- `IndexSpec::decode`: memulihkan kolom kunci, kolom `INCLUDE`, dan handle.
- `supports_tikv_index_pushdown`: mengembalikan `false` ketika ada kolom `INCLUDE`.

### Indeks Parsial dan Indeks Ekspresi

- `ExprPlan`: dikompilasi oleh `compile_expr` dari byte di katalog, dengan menggunakan kembali evaluasi IR datar `anydb_expr`.
- `Maintainer::on_update`: ketika predikat berubah antara `false/NULL <-> true`, hanya entri yang sesuai yang ditambahkan atau dihapus.

### Indeks Vektor

- `KvHnsw`: rentang kunci untuk baris adjensensi, baris vektor, baris tombstone, dan antrean penggabungan; cakupan Mode A secara alami terisolasi.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: penulisan, penggabungan, tombstone, dan pencarian; pencarian pada graf jarang menggunakan pelengkapan tetangga terbatas, tidak akan terdegradasi menjadi pemindaian vektor penuh.
- `KvHnswIndex::with_logical_prefix`: menggantikan prefiks tabel fisik SQL dengan prefiks logis pemanggil, sehingga mesin non-SQL seperti Valkey Search dapat berbagi implementasi yang sama dalam domain organisasi dan pemulihan yang independen.
- `KvHnswIndex::with_hnsw_params`: menentukan `M` dan `EF_CONSTRUCTION` yang digunakan saat penulisan baris konfigurasi pertama.
- `UpperLayerCache`: cache hanya-baca baris adjensensi berbasis `BoundedLru`; saat cache hit, baris tombstone tidak dibaca tambahan, dan penggabungan hanya membatalkan kunci yang ditulis ulang.

### Pengisian Ulang Daring

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: berdasarkan keadaan, memutuskan apakah perawatan penulisan dan penghapusan dilakukan.
- `write_reorg_batch`: menulis sejumlah terbatas entri historis dalam satu transaksi TiKV; ketika commit satu fase mengembalikan `one_pc_commit_ts`, langsung berakhir tanpa mengirim ulang `Commit`. Commit dua fase mengambil nilai yang lebih besar antara `min_commit_ts` dan `tso`, dan kegagalan commit akan berusaha membatalkan kunci. Entri degradasi `NULLS DISTINCT` tidak lagi melampirkan `Assertion::NotExist`, sehingga pengisian ulang yang berulang tidak akan salah mendeteksi konflik keunikan.

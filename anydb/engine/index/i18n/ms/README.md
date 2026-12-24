# anydb_index

Indeks sekunder, nilai berkelompok, indeks vektor dan pengisian semula dalam talian bagi anydb.

Pengekodan kunci-nilai diselaraskan ketat dengan `IndexScanExecutor` TiKV 9: indeks berkelompok unik ditulis ke `IndexValueForClusteredIndexVersion1`, indeks biasa menambah pemegang pada hujung kunci, dan `NULLS DISTINCT` serta `NULLS NOT DISTINCT` PostgreSQL kedua-duanya mempunyai semantik yang pasti. Indeks separa dan indeks ungkapan dinilai setempat sebelum ditulis; lajur liputan `INCLUDE` disimpan sebagai nilai setempat, dinyahkod oleh `KvScan` tanpa ditolak ke TiKV.

Indeks vektor menyediakan jadual kejiranan KV dan susun atur binari `VectorFloat32`, dipartisi mengikut `[0x04, scope]` Mod A, serta menyokong carian L2, kosinus dan hasil darab terkedalam. Pembinaan indeks dalam talian menggunakan mesin keadaan `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; hanya `Public` yang kelihatan kepada pengoptimum.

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

  // Nyahkod semula lajur kunci, lajur INCLUDE dan pemegang, tanpa perlu kembali ke jadual.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Antara muka

### Kunci dan nilai

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` tetap lapan bait; `Common` (termasuk semua jadual Mod A) menggunakan pengepala versi `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: menentukan sama ada untuk menambah pemegang dan penanda nilai berdasarkan `UNIQUE NULLS [NOT] DISTINCT`; `IndexSpec::key_of` hanya mengekod kunci, untuk digunakan semula oleh operasi padam dan indeks tindih.
- `IndexSpec` menyimpan awalan kunci yang dikongsi dalam cache semasa penggunaan pertama, supaya penyemakan susun atur tidak diulang untuk entri dan nyahkodan berikutnya.
- `IndexSpec::decode`: memulihkan lajur kunci, lajur `INCLUDE` dan pemegang.
- `supports_tikv_index_pushdown`: mengembalikan `false` jika terdapat lajur `INCLUDE`.

### Indeks separa dan indeks ungkapan

- `ExprPlan`: dikompil daripada bait dalam direktori oleh `compile_expr`, dan menggunakan semula penilaian IR rata `anydb_expr`.
- `Maintainer::on_update`: apabila predikat berubah antara `false/NULL <-> true`, hanya entri yang sepadan ditambah atau dipadam.

### Indeks vektor

- `KvHnsw`: julat kunci untuk baris kejiranan, baris vektor, baris batu nisan dan baris dalam gilir penggabungan; skop Mod A mengasingkannya secara semula jadi.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: penulisan, penggabungan, penandaan batu nisan dan carian; carian melengkapkan kejiranan terbatas pada graf jarang dan tidak akan merosot menjadi imbasan vektor penuh.
- `KvHnswIndex::with_logical_prefix`: menggantikan awalan jadual fizikal SQL dengan awalan logik pihak pemanggil, supaya enjin bukan SQL seperti Valkey Search boleh berkongsi pelaksanaan yang sama dalam domain organisasi dan pemulihan yang berasingan.
- `KvHnswIndex::with_hnsw_params`: menentukan `M` dan `EF_CONSTRUCTION` yang digunakan semasa menulis baris konfigurasi kali pertama.
- `UpperLayerCache`: cache baca-sahaja untuk baris kejiranan berasaskan `BoundedLru`; apabila terdapat padanan, baris batu nisan tidak dibaca tambahan, dan penggabungan hanya menjejaskan kunci yang telah ditulis semula.

### Pengisian semula dalam talian

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: menentukan sama ada untuk mengekalkan operasi tulis dan padam berdasarkan keadaan.
- `write_reorg_batch`: menulis sejumlah terhad entri sejarah dalam satu transaksi TiKV; jika penyerahan fasa pertama mengembalikan `one_pc_commit_ts`, ia berakhir terus tanpa menghantar `Commit` tambahan. Untuk penyerahan dua fasa, nilai yang lebih besar antara `min_commit_ts` dan `tso` diambil; jika penyerahan gagal, kunci akan digulung balik seboleh mungkin. Entri yang diturunkan taraf daripada `NULLS DISTINCT` tidak lagi disertakan dengan `Assertion::NotExist`, dan pengisian semula berulang tidak akan tersilap mengesan konflik keunikan.

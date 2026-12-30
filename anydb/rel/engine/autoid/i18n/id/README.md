# anydb_autoid

Alokasi ID auto-increment adaptif anydb dengan jendela memori berbatas.

Setiap urutan menyimpan segmen ID yang telah diambil di memori, sehingga penyisipan biasa tidak lagi mengakses TiKV; hanya saat jendela habis, satu kali pembaruan bersyarat digunakan untuk mengambil segmen berikutnya. Langkah dimulai dari 8; jika habis dalam 1 menit, langkah digandakan; setelah timeout inaktif, langkah menyusut sesuai penggunaan aktual, sehingga penyisipan massal tetap menggunakan sedikit RPC dan lubang setelah restart atau pengusiran diminimalkan.

Jendela disimpan dalam LRU berkapasitas tetap; satu inti dapat menampung maksimal `65536` entri urutan secara permanen, sehingga peningkatan jumlah organisasi tidak akan menaikkan penggunaan memori heap.

## Penggunaan

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Saat percobaan ulang konflik, ID terakhir yang belum dikonsumsi direklamasi di tempat semula tanpa meninggalkan lubang.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // INSERT multi-baris mengambil rentang berurutan dalam satu kali.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` diteruskan oleh pemanggil; dalam pengujian, batas TTL dapat dikontrol secara presisi; di lingkungan produksi digunakan jam milidetik monoton.

## Antarmuka

### Jendela dan langkah

- `AutoIdKey`: dibangun melalui `AutoIdKey::system(kind, org_id, db_id)` atau `AutoIdKey::column(org_id, db_id, table_id, col_id)`; urutan kolom menyandikan nomor tabel 31 bit dan nomor kolom 32 bit ke dalam `seq_id`, sedangkan bidang penanda sistem ditandai dengan bit tertinggi. `from_raw(org_id, db_id, seq_id)` merekonstruksi kunci yang sama dari triplet yang diekstrak dari `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` sesuai urutan SQL; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` sesuai bidang penanda global klaster.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Saat startup dingin, `step = 8`; jika jendela habis dalam TTL, `step = (step * 2).min(max_step)`.
- Jika TTL kedaluwarsa tetapi jendela belum habis, ID yang tersisa dibuang: jika belum dikonsumsi atau inaktif lebih dari dua TTL, diatur ulang ke 8; jika lebih dari separuh telah dikonsumsi, langkah awal dipertahankan untuk menghindari fluktuasi di sekitar ambang batas; jika tidak, langkah menyusut satu tingkat sesuai `used.next_power_of_two()`.
- Setiap pengambilan dibatasi oleh `type_max - current` dan tidak pernah melebihi batas atas tipe kolom; jika benar-benar habis, mengembalikan `AutoIdErr::Overflow` dengan SQLSTATE `22003`.

### Cache berbatas

- `BoundedAutoIdCache`: slot `hio_slab::Slab`, linked list dua arah invasif `u32`, dan indeks `ihash::HashMap`; hit, penyisipan, dan penghapusan semuanya O(1).
- Mendaftarkan `hio::try_register_reclaim` untuk mengurangi hingga setengah kapasitas saat tekanan memori; `reclaim(target_cnt)` dapat melakukan pemangkasan secara aktif.
- `sweep_expired(now_ms)` membersihkan jendela yang tidak aktif; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` digunakan untuk menonaktifkan entri akibat DROP dan DDL jarak jauh, sedangkan `clear()` mengosongkan seluruh cache.
- Alokasi konkuren untuk kunci panas yang sama digabungkan menjadi satu RPC penyimpanan melalui `SingleFlight` lokal, dan penunggu berbagi jendela baru.

### Massal dan siklus hidup

- `alloc_batch(key, kind, count, now_ms)`: jika sisa cache mencukupi, langsung dibagi; jika tidak, diambil dalam satu kali sesuai `step.max(count.next_power_of_two()).max(count)`, menjamin rentang berurutan dan meningkat ketat yang dikembalikan; jika sisa tipe tidak mencukupi, mengembalikan `Overflow` dan mempertahankan ID yang tersisa di cache untuk alokasi baris tunggal.
- `try_rollback_last(key, allocated_id)`: hanya jika ID tersebut masih menjadi nilai terakhir yang telah diserahkan di jendela lokal, `next` ditarik kembali; digunakan untuk percobaan ulang `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: menaikkan level air penyimpanan secara monoton dan menyinkronkan jendela lokal dengan level air yang dikembalikan; setelah `INSERT`, `setval`, atau `RESTART` eksplisit, tidak akan terjadi bentrokan. Ujung jendela lokal dinaikkan hingga menyamai level air, dan setelah mencapai batas atas tipe, permintaan penyimpanan yang tidak perlu tidak lagi diajukan.

### Penyimpanan

- Kuncinya adalah `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: pada `SYS_AUTOID`, melakukan baca-dahulu-tulis dengan `start_ts` yang sama; untuk baris yang tidak ada menggunakan `Assertion::NotExist`, dan untuk baris yang ada menggunakan `Assertion::Exist`; setelah konflik, mencoba kembali dengan jitter terbatas 1–16 milidetik, maksimal 16 putaran; jika habis, mengembalikan `40001`.
- `AutoIdStore::fetch_add_budget`: meneruskan `TimeoutBudget` pernyataan pemanggil ke baca, pra-tulis, dan commit; memeriksa batas waktu sebelum setiap putaran, dan mengembalikan `57014` jika waktu habis.
- `MemAutoIdStore`: implementasi memori single-thread untuk pengujian dan menjalankan di mesin tunggal; `pause_next_fetch()` adalah hook pengujian deterministik yang diekspos hanya oleh implementasi memori.
- `SysIdAllocator`: menyediakan alokasi nomor tabel, skema, view, urutan, OID, nomor baris, nomor dokumen GIN, nomor tugas GC, dan nomor pekerjaan DDL di atas cache jendela adaptif yang sama; semua node stateless berbagi baris level air yang sama.

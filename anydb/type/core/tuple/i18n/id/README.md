# anydb_tuple

Lapisan pengodean/pendekodean antara nilai PostgreSQL dan format penyimpanan TiKV 9 (format baris v2, Comparable Datum, `VectorFloat32`, serta kunci logis relatif).

Mesin eksekusi lokal, penyimpanan baris TiKV, dan Coprocessor DAG sama-sama berbagi lapisan ini, sehingga memastikan konsistensi tingkat bait pada penulisan dan pembacaan. Kunci selalu berupa kunci logis relatif; awalan `x{keyspace}` hanya disuntikkan atau dilepas oleh `kv/tikv`.

## Penggunaan

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Nilai baris menggunakan muatan v2 yang ringkas; kolom NULL hanya mencatat ID kolom.
  let id = 7_i64.to_le_bytes();
  let text = b"hello";
  let row = encode_row(&[
    RowColumn::new(1, Some(&id)),
    RowColumn::new(2, Some(text)),
    RowColumn::new(3, None),
  ])?;
  let parsed = RowV2::parse(&row)?;
  assert_eq!(parsed.get(2)?, Some(text.as_slice()));
  assert_eq!(parsed.get(3)?, None);
  assert!(parsed.is_null(3));
  assert!(!parsed.is_null(4));

  // Inti jarak diakumulasikan dengan f32, sesuai dengan TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: bit tanda dibalik; NaN floating-point dinormalisasi agar diurutkan di atas tak hingga positif.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Antarmuka

### Row Format v2

- `RowColumn`: ID kolom dan muatan ringkas; `None` menandakan NULL.
- `encode_row`: Baris kecil menggunakan `u8`/`u16_le`; ketika ID kolom melebihi 255 atau muatan melebihi 65535 bait, secara otomatis beralih ke format baris besar `u32_le`.
- `encode_row_with_checksum_stream`: Menulis nilai kolom yang telah dinormalisasi ke CRC32 berbasis aliran sesuai urutan menaik ID kolom, lalu menambahkan ekor berukuran 5 atau 9 bait, tanpa mengalokasikan buffer perantara sama sekali.
- `RowV2`: Setelah diurai, melakukan pencarian biner berdasarkan ID kolom; `get` dan `is_null` tidak mendekode kolom lain. `verify_checksum_stream` menghitung ulang checksum secara berbasis aliran, lalu membandingkannya dengan checksum di ekor.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: Masing-masing menghasilkan pengodean kunci yang dapat dibandingkan dan pengodean nilai yang ringkas; `encode_key_li` dapat mengodekan beberapa nilai secara berurutan.
- Pengodean kunci yang dapat dibandingkan pertama-tama menormalisasi `-0.0` menjadi `+0.0`, lalu menormalisasi semua `NaN` (termasuk NaN negatif) menjadi NaN positif yang standar, dan akhirnya membalik bit tanda; akibatnya, `NaN` lebih besar dari tak hingga positif dan sama dengan dirinya sendiri. Pengodean nilai mempertahankan tanda `-0.0` dan muatan NaN asli, sehingga konsisten bait demi bait dengan TiKV.
- Panjang dalam `COMPACT_BYTES` menggunakan integer variabel bertanda zig-zag milik TiKV, bukan integer variabel tak bertanda.

### Vektor

- `VectorFloat32` / `VectorFloat32Ref`: Terdiri dari dimensi `u32_le` yang diikuti oleh nilai-nilai `f32_le` secara berurutan; vektor kosong adalah `[0, 0, 0, 0]`.
- `NaN` serta tak hingga positif/negatif secara tegas ditolak saat konstruksi dan dekode.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: Sesuai dengan TiKV, menggunakan akumulator `f32`.
- `l2_norm`: Sesuai dengan pgvector, menggunakan akumulator `f64`.
- `cosine_distance`: Mengembalikan `NaN` untuk vektor nol.

### Kunci Logis

- `encode_i64` / `decode_i64`: Integer big-endian, dengan bit tanda paling signifikan dibalik.
- Kunci baris: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Kunci indeks: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, dikodekan sebagai `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; ketika panjangnya 9 bait atau lebih pendek, TiKV mungkin salah membacanya sebagai pengodean versi lama, sehingga handle yang terlalu pendek akan ditolak.
- `encode_memcmp` / `decode_memcmp`: String yang dapat dibandingkan di memori TiKV, dibagi menjadi blok 8 bait, bagian yang kurang diisi dengan nol, lalu diikuti penanda `0xFF - pad_bytes`.

# anydb_tuple

Lapisan pengodean/penguraian antara nilai PostgreSQL dan format penyimpanan TiKV 9: Row Format v2, Datum yang dapat dibandingkan, `VectorFloat32`, dan kunci logis relatif.

Mesin eksekusi lokal, penyimpanan baris TiKV, dan Coprocessor DAG semuanya berbagi lapisan ini, sehingga menjamin konsistensi bit-demi-bit antara penulisan dan pembacaan. Kunci selalu berupa kunci logis relatif; awalan `x{keyspace}` hanya dimasukkan atau dihapus oleh `kv/tikv`.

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

  // Kernel jarak diakumulasikan dalam f32, seperti pada TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum yang dapat dibandingkan: bit tanda dibalik; NaN titik mengambang dinormalisasi agar terurut di atas tak hingga positif.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Antarmuka

### Row Format v2

- `RowColumn`: ID kolom dan muatan ringkas; `None` menandakan NULL.
- `encode_row`: baris kecil menggunakan `u8`/`u16_le`; ketika ID kolom melebihi 255 atau muatan melebihi 65535 byte, secara otomatis beralih ke `u32_le` untuk baris besar.
- `encode_row_with_checksum_stream`: menulis nilai kolom yang dinormalisasi dalam urutan ID kolom menaik ke dalam CRC32 streaming, menambahkan penutup 5 byte atau 9 byte, dan tidak mengalokasikan buffer perantara sama sekali.
- `RowV2`: setelah diurai, melakukan pencarian biner berdasarkan ID kolom; `get` dan `is_null` tidak mendekode kolom lain. `verify_checksum_stream` menghitung ulang checksum secara streaming dan membandingkannya dengan penutup.

### Datum yang Dapat Dibandingkan

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: masing-masing menghasilkan pengodean kunci yang dapat dibandingkan dan pengodean nilai yang ringkas; `encode_key_li` mengodekan beberapa nilai secara berurutan.
- Enkripsi kunci yang dapat dibandingkan pertama-tama menormalkan `-0.0` menjadi `+0.0`, lalu menormalkan semua `NaN` (termasuk NaN negatif) menjadi `NaN` positif kanonis, dan akhirnya membalik bit tanda; sehingga `NaN` dibandingkan lebih besar dari tak hingga positif dan sama dengan dirinya sendiri. Enkripsi nilai mempertahankan tanda `-0.0` dan muatan NaN asli, memastikan konsistensi byte-demi-byte dengan TiKV.
- Panjang dalam `COMPACT_BYTES` menggunakan varint zig-zag bertanda milik TiKV, bukan varint tak bertanda.

### Vektor

- `VectorFloat32` / `VectorFloat32Ref`: dimensi `u32_le` diikuti oleh nilai `f32_le` yang berurutan; vektor kosong adalah `[0, 0, 0, 0]`.
- Pembangunan dan dekoding secara ketat menolak `NaN` serta tak hingga positif/negatif.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: diakumulasikan dalam `f32`, seperti pada TiKV.
- `l2_norm`: diakumulasikan dalam `f64`, seperti pada pgvector.
- `cosine_distance`: mengembalikan `NaN` untuk vektor nol.

### Kunci Logis

- `encode_i64` / `decode_i64`: bilangan bulat big-endian dengan bit tanda paling signifikan dibalik.
- Kunci baris: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Kunci indeks: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, dienkripsi sebagai `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; ketika panjangnya 9 byte atau kurang, TiKV mungkin salah membacanya sebagai enkripsi lama, sehingga handle yang terlalu pendek ditolak.
- `encode_scope_datum`: dalam Mode A, `_scope_id` dienkripsi sebagai `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` menghasilkan interval setengah terbuka untuk skop tersebut, dengan batas atas `u64::MAX` yang dienkripsi sebagai `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: string yang dapat dibandingkan dalam memori TiKV, dikelompokkan dalam blok 8 byte, diisi nol, dan diikuti oleh penanda `0xFF - pad_bytes`.

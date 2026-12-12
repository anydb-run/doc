# anydb_tuple

Lapisan pengodean-penyahkodan antara nilai PostgreSQL dan format penyimpanan TiKV 9: Row Format v2, Datum yang dapat dibandingkan, `VectorFloat32`, dan kunci logis relatif.

Mesin eksekusi lokal, penyimpanan baris TiKV, dan Coprocessor DAG berbagi lapisan ini untuk memastikan penulisan dan pembacaan identik bit demi bit. Semua kunci adalah kunci logis relatif; awalan `x{keyspace}` hanya disuntikkan atau dilepas oleh `kv/tikv`.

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

  // Jarak inti diakumulasikan menggunakan f32 sesuai TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum yang dapat dibandingkan: bit tanda dibalik; setelah NaN titik mengambang dinormalisasi, nilai tersebut berada di atas tak hingga positif.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Antarmuka

### Format baris v2

- `RowColumn`: ID kolom dan muatan ringkas untuk satu kolom; `None` menandakan NULL.
- `encode_row`: Baris kecil menggunakan `u8`/`u16_le`; jika ID kolom melebihi 255 atau muatan melebihi 65535 byte, secara otomatis beralih ke baris besar `u32_le`.
- `encode_row_with_checksum_stream`: Menulis nilai kolom yang telah dinormalisasi ke CRC32 berbasis aliran sesuai urutan ID kolom menaik, lalu menambahkan ekor 5 atau 9 byte; seluruh proses tidak mengalokasikan buffer sementara.
- `RowV2`: Setelah diurai, melakukan pencarian biner berdasarkan ID kolom; `get` dan `is_null` tidak mendekode kolom lain; `verify_checksum_stream` menghitung ulang dan membandingkan ekor secara berbasis aliran.

### Datum yang dapat dibandingkan

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: Masing-masing menghasilkan pengodean kunci yang dapat dibandingkan dan pengodean nilai yang ringkas; `encode_key_li` mengodekan beberapa nilai secara berurutan.
- Pengodean kunci yang dapat dibandingkan pertama-tama menormalisasi `-0.0` menjadi `+0.0`, lalu menormalisasi semua `NaN` (termasuk NaN negatif) menjadi NaN standar positif, dan akhirnya membalik bit tanda; akibatnya, `NaN` lebih besar dari tak hingga positif dan sama dengan dirinya sendiri. Pengodean nilai mempertahankan tanda `-0.0` dan muatan NaN asli, sehingga identik bit demi bit dengan TiKV.
- Panjang `COMPACT_BYTES` menggunakan zig-zag varint bertanda milik TiKV, bukan varint tak bertanda.

### Vektor

- `VectorFloat32` / `VectorFloat32Ref`: Dimensi `u32_le` diikuti `f32_le` berurutan; vektor kosong adalah `[0, 0, 0, 0]`.
- Konstruksi dan dekoding secara tegas menolak `NaN` serta tak
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: Diakumulasi menggunakan `f32` sesuai TiKV.
- `l2_norm`: Diakumulasi menggunakan `f64` sesuai pgvector.
- `cosine_distance`: Vektor nol mengembalikan `NaN`.

### Kunci logis

- `encode_i64` / `decode_i64`: Integer big-endian dengan bit tanda tertinggi dibalik.
- Kunci baris: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Kunci indeks: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || nilai_kolom || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(panjang) | handle`; jika panjang tidak melebihi 9 byte, TiKV akan salah membacanya sebagai pengkodean lama, sehingga handle yang terlalu pendek ditolak.
- `encode_scope_datum`: `_scope_id` pada Mode A dikodekan sebagai `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` memberikan rentang setengah terbuka untuk scope tersebut, dengan batas atas `u64::MAX` yaitu `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: String yang dapat dibandingkan dalam memori TiKV, dikelompokkan per 8 byte, diisi nol, dan diberi penanda `0xFF - jumlah_byte_pengisi`.

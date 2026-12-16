# anydb_tuple

Lapisan pengekodan/penyahkodan antara nilai PostgreSQL dan format storan TiKV 9: Format Baris v2, Datum boleh banding, `VectorFloat32`, dan kunci logikal relatif.

Enjin pelaksanaan setempat, storan baris TiKV, dan DAG Coprocessor semua berkongsi lapisan ini, menjamin ketekalan bait demi bait antara penulisan dan pembacaan. Kunci sentiasa merupakan kunci logikal relatif; awalan `x{keyspace}` hanya disuntik atau dibuang oleh `kv/tikv`.

## Penggunaan

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Nilai baris menggunakan muatan padat v2; lajur NULL hanya merekodkan ID lajur.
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

  // Kernel jarak diakumulasi dalam f32, seperti dalam TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum boleh banding: bit tanda diterbalikkan; NaN titik apung dinormalkan untuk diisih di atas ketakterhinggaan positif.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Antara muka

### Format Baris v2

- `RowColumn`: ID lajur dan muatan padat; `None` menandakan NULL.
- `encode_row`: baris kecil menggunakan `u8`/`u16_le`; apabila ID lajur melebihi 255 atau muatan melebihi 65535 bait, ia secara automatik beralih kepada `u32_le` baris besar.
- `encode_row_with_checksum_stream`: menulis nilai lajur yang dinormalkan mengikut susunan ID lajur menaik ke dalam CRC32 penstriman, menambah treler 5 bait atau 9 bait, dan tidak memperuntukkan sebarang penimbal perantaraan sepanjang proses.
- `RowV2`: selepas penghuraian, melakukan carian binari mengikut ID lajur; `get` dan `is_null` tidak menyahkod lajur lain. `verify_checksum_stream` mengira semula checksum secara penstriman dan membandingkannya dengan treler.

### Datum Boleh Banding

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: masing-masing menghasilkan pengkodan kunci yang boleh dibandingkan dan pengkodan nilai yang padat; `encode_key_li` mengkodkan pelbagai nilai secara berturutan.
- Pengekodan kunci boleh banding terlebih dahulu menormalkan `-0.0` kepada `+0.0`, kemudian menormalkan semua `NaN` (termasuk NaN negatif) kepada `NaN` positif kanonikal, dan akhirnya membalikkan bit tanda; oleh itu, `NaN` dibandingkan lebih besar daripada ketakterhinggaan positif dan sama dengan dirinya sendiri. Pengekodan nilai mengekalkan tanda `-0.0` dan muatan NaN asal, memastikan ketekalan bait demi bait dengan TiKV.
- Panjang dalam `COMPACT_BYTES` menggunakan varint zig-zag bertanda TiKV, bukan varint tidak bertanda.

### Vektor

- `VectorFloat32` / `VectorFloat32Ref`: dimensi `u32_le` diikuti oleh nilai `f32_le` yang berterusan; vektor kosong ialah `[0, 0, 0, 0]`.
- Pembinaan dan penyahkodan menolak `NaN` serta ketakterhinggaan positif/negatif secara tegas.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: diakumulasikan dalam `f32`, seperti dalam TiKV.
- `l2_norm`: diakumulasikan dalam `f64`, seperti dalam pgvector.
- `cosine_distance`: mengembalikan `NaN` untuk vektor sifar.

### Kunci Logik

- `encode_i64` / `decode_i64`: integer big-endian dengan bit tanda paling signifikan yang dibalikkan.
- Kunci baris: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Kunci indeks: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, diekodkan sebagai `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; apabila panjangnya 9 bait atau kurang, TiKV mungkin tersalah baca sebagai pengekodan lama, jadi pemegang yang terlalu pendek ditolak.
- `encode_scope_datum`: dalam Mod A, `_scope_id` diekodkan sebagai `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` menghasilkan selang separuh terbuka untuk skop tersebut, dengan had atas `u64::MAX` diekodkan sebagai `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: rentetan boleh banding dalam memori TiKV, dikumpulkan dalam blok 8 bait, diisi dengan sifar, dan diikuti oleh penanda `0xFF - pad_bytes`.

# anydb_tuple

Lapisan pengekodan/nyahkodan antara nilai PostgreSQL dan format storan TiKV 9 (format baris v2, Comparable Datum, `VectorFloat32` serta kunci logik relatif).

Enjin pelaksanaan tempatan, storan baris TiKV dan Coprocessor DAG semuanya berkongsi lapisan ini, sekali gus memastikan ketekalan peringkat bait bagi operasi tulis dan baca. Kunci sentiasa merupakan kunci logik relatif; awalan `x{keyspace}` hanya disuntik atau dialih keluar oleh `kv/tikv`.

## Penggunaan

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Nilai baris menggunakan muatan v2 yang padat; lajur NULL hanya merekodkan ID lajur.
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

  // Jarak dijumlahkan menggunakan f32, selaras dengan TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: bit tanda diterbalikkan; NaN titik apung dinormalkan supaya tersusun selepas ketakterhinggaan positif.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Antara muka

### Format Baris v2

- `RowColumn`: ID lajur dan muatan padat; `None` menandakan NULL.
- `encode_row`: Baris kecil menggunakan `u8`/`u16_le`; apabila ID lajur melebihi 255 atau muatan melebihi 65535 bait, ia beralih secara automatik kepada format baris besar `u32_le`.
- `encode_row_with_checksum_stream`: Menulis nilai lajur yang telah dinormalkan mengikut urutan menaik ID lajur ke dalam CRC32 penstriman, kemudian menambah ekor 5 atau 9 bait, tanpa memperuntukkan sebarang penimbal sementara sepanjang proses.
- `RowV2`: Selepas dihurai, carian dwicari dilakukan mengikut ID lajur; `get` dan `is_null` tidak menyahsir lajur lain. `verify_checksum_stream` mengira semula jumlah semak secara penstriman dan membandingkannya dengan jumlah semak pada ekor.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: Masing-masing menjana pengekodan kunci yang boleh dibandingkan dan pengekodan nilai yang padat; `encode_key_li` boleh mengekod beberapa nilai secara berterusan.
- Pengekodan kunci yang boleh dibandingkan terlebih dahulu menormalkan `-0.0` kepada `+0.0`, kemudian menormalkan semua `NaN` (termasuk NaN negatif) kepada `NaN` positif yang standard, dan akhirnya menerbalikkan bit tanda; oleh itu, `NaN` lebih besar daripada ketakterhinggaan positif dan sama dengan dirinya sendiri. Pengekodan nilai pula mengekalkan tanda `-0.0` dan muatan NaN asal, bagi memastikan ketekalan bait demi bait dengan TiKV.
- Panjang dalam `COMPACT_BYTES` menggunakan integer panjang berubah bertanda zig-zag TiKV, bukannya integer panjang berubah tanpa tanda.

### Vektor

- `VectorFloat32` / `VectorFloat32Ref`: Terdiri daripada dimensi `u32_le` yang diikuti oleh nilai `f32_le` yang berterusan; vektor kosong ialah `[0, 0, 0, 0]`.
- `NaN` serta ketakterhinggaan positif/negatif ditolak secara tegas semasa pembinaan dan penyahkodan.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: Selaras dengan TiKV, menggunakan pengumpulan `f32`.
- `l2_norm`: Selaras dengan pgvector, menggunakan pengumpulan `f64`.
- `cosine_distance`: Mengembalikan `NaN` untuk vektor sifar.

### Kunci Logik

- `encode_i64` / `decode_i64`: Integer big-endian, dengan bit tanda paling signifikan diterbalikkan.
- Kunci baris: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Kunci indeks: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, diekodkan sebagai `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; apabila panjangnya 9 bait atau kurang, TiKV mungkin tersalah baca sebagai pengekodan versi lama, jadi pemegang yang terlalu pendek akan ditolak.
- `encode_memcmp` / `decode_memcmp`: Rentetan boleh dibandingkan dalam memori TiKV, dibahagikan kepada blok 8 bait; bahagian yang tidak penuh diisi dengan sifar, diikuti penanda `0xFF - pad_bytes`.

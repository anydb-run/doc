# anydb_tuple

Lapisan pengekodan dan penyahkodan antara nilai PostgreSQL dan format storan TiKV 9: Format Baris v2, Datum boleh banding, `VectorFloat32` dan kunci logik relatif.

Enjin pelaksanaan setempat, storan baris TiKV dan Coprocessor DAG berkongsi lapisan ini untuk memastikan penulisan dan pembacaan konsisten bait demi bait. Semua kunci ialah kunci logik relatif; awalan `x{keyspace}` hanya disuntik atau dibuang oleh `kv/tikv`.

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

  // Jarak teras dijumlahkan menggunakan f32 mengikut TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum boleh banding: bit tanda diterbalikkan, dan NaN titik apung dinormalkan supaya tersusun selepas tak terhingga positif.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Antara muka

### Format baris v2

- `RowColumn`: ID lajur dan muatan padat bagi satu lajur; `None` menandakan NULL.
- `encode_row`: Baris kecil menggunakan `u8`/`u16_le`; apabila ID lajur melebihi 255 atau muatan melebihi 65535 bait, ia beralih secara automatik kepada baris besar `u32_le`.
- `encode_row_with_checksum_stream`: Menulis nilai lajur yang telah dinormalkan mengikut urutan menaik ID lajur ke dalam CRC32 penstriman, kemudian menambah pengekor 5 atau 9 bait, tanpa memperuntukkan penimbal sementara sepanjang proses.
- `RowV2`: Selepas dihurai, ia menggunakan carian dwipart mengikut ID lajur; `get` dan `is_null` tidak menyahsirial lajur lain; `verify_checksum_stream` mengira semula dan membandingkan pengekor secara penstriman.

### Datum boleh banding

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: Menjana pengekodan kunci boleh banding dan pengekodan nilai padat secara berasingan; `encode_key_li` pula mengekod beberapa nilai secara berterusan.
- Pengekodan kunci boleh banding terlebih dahulu menormalkan `-0.0` kepada `+0.0`, kemudian menormalkan semua `NaN` (termasuk NaN negatif) kepada `NaN` standard positif, dan akhirnya membalikkan bit tanda; oleh itu, `NaN` lebih besar daripada ketakterhinggaan positif dan sama dengan dirinya sendiri. Pengekodan nilai mengekalkan tanda `-0.0` serta muatan NaN asal, selaras dengan TiKV pada peringkat bait demi bait.
- Panjang `COMPACT_BYTES` menggunakan varint zig-zag bertanda TiKV, bukannya varint tanpa tanda.

### Vektor

- `VectorFloat32` / `VectorFloat32Ref`: Dimensi `u32_le` diikuti `f32_le` yang berterusan; vektor kosong ialah `[0, 0, 0, 0]`.
- Pembinaan dan penyahkodan menolak secara tegas `NaN` serta ketakterhinggaan positif dan negatif.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: Dijumlahkan menggunakan `f32` mengikut TiKV.
- `l2_norm`: Dijumlahkan menggunakan `f64` mengikut pgvector.
- `cosine_distance`: Mengembalikan `NaN` untuk vektor sifar.

### Kunci logik

- `encode_i64` / `decode_i64`: Integer big-endian dengan bit tanda tertinggi dibalikkan.
- Kunci baris: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Kunci indeks: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || nilai lajur || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(panjang) | handle`; apabila panjang tidak melebihi 9 bait, ia akan disalah tafsir oleh TiKV sebagai pengekodan lama, oleh itu handle yang terlalu pendek ditolak.
- `encode_scope_datum`: Dalam Mod A, `_scope_id` diekodkan sebagai `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` memberikan julat separa terbuka bagi scope tersebut, dengan had atas `u64::MAX` diwakili oleh `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: Rentetan boleh banding dalam memori TiKV, dikumpulkan setiap 8 bait, ditambah sifar, dan ditandai dengan `0xFF - bilangan bait padding`.

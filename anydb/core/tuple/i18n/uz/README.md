# anydb_tuple

PostgreSQL qiymatlari bilan TiKV saqlash formati oʻrtasidagi kodlash/dekodlash qatlami: Row Format v2, taqqoslanadigan Datum, `VectorFloat32` va nisbiy mantiqiy kalitlar.

Mahallij amalga oshirish dvigateli, TiKV qator saqlash va Coprocessor DAG barchasi ushbu qatlamdan foydalanadi, yozish va oʻqish oʻrtasida bayt-bayt moslikni taʼminlaydi. Kalitlar har doim nisbiy mantiqiy kalitlar boʻladi; `x{keyspace}` prefiksi faqat `kv/tikv` tomonidan kiritiladi yoki olib tashlanadi.

## Ishlatish

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Qator qiymatlari zich v2 yuklamalardan foydalanadi; NULL ustunlari faqat ustun ID`sini yozib oladi.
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

  // Masofa yadroli f32 da yigʻiladi, TiKV dagidek.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Taqqoslanadigan Datum: belgi biti teskari oʻgiriladi; suzuvchi nuqtali NaN musbat cheksizlikdan yuqoriroq saralash uchun normalizatsiya qilinadi.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfeyslar

### Qator Formati v2

- `RowColumn`: ustun IDsi va zich yuklama; `None` NULL ni bildiradi.
- `encode_row`: kichik qatorlar `u8`/`u16_le` dan foydalanadi; ustun IDsi 255 dan oshsa yoki yuklama 65535 baytni oshsa, avtomaton katta-qator `u32_le` ga oʻtadi.
- `encode_row_with_checksum_stream`: normallashtirilgan ustun qiymatlarini oshuvchi ustun ID tartibida oqimli CRC32 ga yozadi, 5 bayt yoki 9 baytli treyler qoʻshadi va butun jarayonda oʻrta bufer ajratmaydi.
- `RowV2`: tahlildan soʻng ustun ID boʻyicha ikkinari qidiruvni bajaraди; `get` va `is_null` boshqa ustunlarni deserializatsiya qilmaydi. `verify_checksum_stream` tekshiruv kodi ni oqimli usulda qayta hisoblaydi va uni treyler bilan solishtiradi.

### Taqqoslanadigan Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: mos ravishda taqqoslanadigan kalit kodlashi va zich qiymat kodlashini generatsiya qiladi; `encode_key_li` bir nechta qiymatni ketma-ket kodlaydi.
- Taqqoslanadigan kalit kodlashi avval `-0.0` ni `+0.0` ga normalizatsiya qiladi, keyin barcha `NaN` qiymatlarini (menfiy NaN hamda) kanonik musbat `NaN` ga normalizatsiya qiladi va oxirida belgi bitini ag‘diradi; shu sababli `NaN` musbat cheksizlikdan katta, o‘ziga esa teng deb hisoblanadi. Qiymat kodlashi `-0.0` ning ishorasi va asl NaN ma’lumotlarini saqlab qoladi, bu esa TiKV bilan baytma-bayt moslikni ta’minlaydi.
- `COMPACT_BYTES` dagi uzunlik TiKV ning ishora zig-zag varintidan foydalanadi, ishorasiz varintdan emas.

### Vektorlar

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` o‘lchami, so‘ngra uzluksiz `f32_le` qiymatlari; bo‘sh vektor — `[0, 0, 0, 0]`.
- Qurish va dekodlash `NaN` hamda musbat/menfiy cheksizlikni qat’iy rad etadi.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV dagidek `f32` da yig‘iladi.
- `l2_norm`: pgvector dagidek `f64` da yig‘iladi.
- `cosine_distance`: nol vektorlar uchun `NaN` qaytaradi.

### Mantiqiy kalitlar

- `encode_i64` / `decode_i64`: eng yuqori ahamiyatli belgi biti ag‘darilgan big-endian butun sonlar.
- Qator kaliti: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeks kaliti: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(length) | handle` sifatida kodlanadi; uzunlik 9 bayt yoki undan kam bo‘lsa, TiKV uni eski kodlash deb noto‘g‘ri o‘qishi mumkin, shuning uchun haddan tashqari qisqa handle’lar rad etiladi.
- `encode_scope_datum`: A rejimida `_scope_id` `[0x04, u64_be(scope_id)]` sifatida kodlanadi; `scope_range` / `scope_index_range` ushbu skop uchun yarim ochiq intervalni beradi, yuqori chegarasi `u64::MAX` esa `[0x05]` sifatida kodlanadi.
- `encode_memcmp` / `decode_memcmp`: TiKV xotirasidagi taqqoslanadigan satrlar, 8 baytli bloklarga guruhlangan, nol bilan to‘ldirilgan va oxirida `0xFF - pad_bytes` belgisi qo‘yilgan.

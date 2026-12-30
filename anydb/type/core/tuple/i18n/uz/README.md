# anydb_tuple

PostgreSQL qiymatlari bilan TiKV 9 saqlash formatlari (satir formati v2, Comparable Datum, `VectorFloat32` va nisbiy mantiqiy kalitlar) o'rtasidagi kodlash/dekodlash qatlami.

Mahalliy bajarish mexanizmi, TiKV satir saqlash tizimi va Coprocessor DAG barchasi ushbu qatlamni umumiy qilib ishlatadi, bu esa yozish va o'qishda bayt darajasidagi muvofiqlikni ta'minlaydi. Kalitlar doimo nisbiy mantiqiy kalitlar bo'lib qoladi; `x{keyspace}` prefiksi faqat `kv/tikv` tomonidan kiritiladi yoki olib tashlanadi.

## Foydalanish

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Satir qiymatlarida ixcham v2 yuklamasi ishlatiladi; NULL ustunlari faqat ustun ID'sini saqlaydi.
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

  // Masofa yadrosi f32 orqali yig'iladi va TiKV bilan muvofiq keladi.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: ishorat biti teskarisiga o'zgartiriladi; suzuvchi nuqtali NaN qiymatlari musbat cheksizlikdan yuqorida joylashadigan qilib normalizatsiya qilinadi.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfeyslar

### Qator Formati v2

- `RowColumn`: ustun ID'si va ixcham yuklama; `None` NULLni bildiradi.
- `encode_row`: kichik satirlar uchun `u8`/`u16_le` ishlatiladi; ustun ID 255 dan yuqori yoki yuklama 65535 baytdan ortiq bo'lsa, avtomatik ravishda katta satir formati `u32_le` ga o'tiladi.
- `encode_row_with_checksum_stream`: normalizatsiya qilingan ustun qiymatlari ustun ID bo'yicha o'sish tartibida oqimli CRC32 ga yoziladi, so'ng 5 yoki 9 baytli oxirgi qo'shimcha qo'shiladi; butun jarayon davomida oraliq bufer ajratilmaydi.
- `RowV2`: tahlildan so'ng ustun ID bo'yicha ikkilik qidiruv amalga oshiriladi; `get` va `is_null` boshqa ustunlarni deserializatsiya qilmaydi. `verify_checksum_stream` tekshiruv yig'indisini oqimli tarzda qayta hisoblab, uni oxirgi qo'shimchadagi tekshiruv yig'indisi bilan taqqoslaydi.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: mos ravishda taqqoslanadigan kalit kodlashi va ixcham qiymat kodlashini hosil qiladi; `encode_key_li` bir nechta qiymatni ketma-ket kodlashi mumkin.
- Taqqoslanadigan kalit kodlashi avval `-0.0` ni `+0.0` ga normalizatsiya qiladi, so'ng barcha `NaN` larni (jumladan manfiy NaNlarni) standart musbat `NaN` ga normalizatsiya qiladi va oxirida ishorat bitini teskarisiga o'zgartiradi; shu sababli `NaN` musbat cheksizlikdan katta va o'ziga teng bo'ladi. Qiymat kodlashi esa `-0.0` ishoratini va dastlabki NaN yuklamasini saqlab qoladi, bu TiKV bilan baytma-bayt muvofiqlikni ta'minlaydi.
- `COMPACT_BYTES` dagi uzunlik ishorasiz o'zgaruvchan butun son emas, balki TiKVning ishorali zig-zag usulidagi o'zgaruvchan butun soni bilan ifodalanadi.

### Vektorlar

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` o'lchamidan keyin ketma-ket `f32_le` qiymatlari keltiriladi; bo'sh vektor `[0, 0, 0, 0]` ko'rinishida bo'ladi.
- Qurish va dekodlash paytida `NaN` hamda musbat/manfiy cheksizliklar qat'iyan rad etiladi.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV bilan muvofiq ravishda `f32` orqali yig'iladi.
- `l2_norm`: pgvector bilan muvofiq ravishda `f64` orqali yig'iladi.
- `cosine_distance`: nol vektor uchun `NaN` qaytaradi.

### Mantiqiy kalitlar

- `encode_i64` / `decode_i64`: katta-endli butun sonlar bo'lib, eng yuqori tartibli ishorat biti teskarisiga o'zgartiriladi.
- Qator kaliti: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeks kaliti: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1` bo'lib, `tail_len | 125 | 1 | 127 | u16_be(length) | handle` ko'rinishida kodlanadi; uzunlik 9 bayt yoki undan qisqa bo'lsa, TiKV uni eski versiya kodlashi deb noto'g'ri talqin qilishi mumkin, shu sababli haddan tashqari qisqa handle'lar rad etiladi.
- `encode_memcmp` / `decode_memcmp`: TiKVning xotirada taqqoslanadigan satrlari 8 baytlik bloklarga bo'linadi; yetishmayotgan qismlar nol bilan to'ldiriladi, so'ng `0xFF - pad_bytes` belgisi qo'shiladi.

# anydb_tuple

PostgreSQL qiymatlari bilan TiKV 9 saqlash formati o‘rtasidagi kodlash-dekodlash qatlami: Row Format v2, taqqoslanadigan Datum, `VectorFloat32` va nisbiy mantiqiy kalitlar.

Mahalliy bajarish mexanizmi, TiKV satr saqlash tizimi va Coprocessor DAG bu qatlamdan birgalikda foydalanadi, yozuv va o‘qishlarning baytma-bayt mosligini ta’minlaydi. Barcha kalitlar nisbiy mantiqiy kalitlar bo‘lib, `x{keyspace}` prefiksi faqat `kv/tikv` tomonidan qo‘shiladi yoki olib tashlanadi.

## Foydalanish

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Satr qiymatlari ixcham v2 yuklamasidan foydalanadi, NULL ustunlar faqat ustun IDsi bilan qayd etiladi.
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

  // Masofa yadrolari TiKV usuliga ko‘ra f32 orqali yig‘iladi.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Taqqoslanadigan Datum: ishorat biti teskarisiga o‘zgartiriladi, suzuvchi nuqtali NaN qiymatlari bir tekislangach musbat cheksizlikdan yuqorida joylashadi.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfeyslar

### Satr formati v2

- `RowColumn`: bitta ustunning ustun IDsi va ixcham yuklamasi; `None` NULLni bildiradi.
- `encode_row`: kichik satrlar uchun `u8`/`u16_le` ishlatiladi; ustun IDsi 255 dan yuqori yoki yuklama 65535 baytdan oshsa, avtomatik ravishda katta satrlar uchun `u32_le`ga o‘tiladi.
- `encode_row_with_checksum_stream`: standartlashtirilgan ustun qiymatlari ustun IDsi bo‘yicha o‘sish tartibida oqimli CRC32ga yoziladi, so‘ng 5 yoki 9 baytli oxirgi qo‘shimcha qo‘shiladi; butun jarayonda oraliq bufer ajratilmaydi.
- `RowV2`: dekodlangach, ustun IDlari bo‘yicha ikkilik qidiruv amalga oshiriladi; `get` va `is_null` boshqa ustunlarni deserializatsiya qilmaydi; `verify_checksum_stream` oqimli tarzda checksumni qayta hisoblab, oxirgi qo‘shimcha bilan taqqoslaydi.

### Taqqoslanadigan Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: mos ravishda taqqoslanadigan kalit kodini va ixcham qiymat kodini hosil qiladi; `encode_key_li` bir nechta qiymatni ketma-ket kodlaydi.
- Taqqoslanadigan kalit kodida avval `-0.0` qiymati `+0.0`ga bir tekislanadi, keyin barcha `NaN`lar (jumladan manfiy NaNlar) musbat standart `NaN`ga bir tekislanadi va oxirida ishorat biti teskarisiga o‘zgartiriladi; shu sababli `NaN` musbat cheksizlikdan katta bo‘ladi va o‘ziga teng hisoblanadi. Qiymat kodida `-0.0` ishorati va dastlabki NaN yuklamasi saqlanib qoladi, bu esa TiKV bilan baytma-bayt mos keladi.
- `COMPACT_BYTES` uzunligi uchun ishorasiz varint emas, balki TiKVning ishorali zig-zag varinti ishlatiladi.

### Vektorlar

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` o‘lchami va ketma-ket `f32_le` qiymatlari; bo‘sh vektor `[0, 0, 0, 0]` ko‘rinishida bo‘ladi.
- Tuzish va dekodlash jarayonida `NaN` hamda musbat yoki manfiy cheksizliklar qat’iyan taqiqlanadi.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV usuliga ko‘ra `f32` orqali yig‘iladi.
- `l2_norm`: pgvector usuliga ko‘ra `f64` orqali yig‘iladi.
- `cosine_distance`: nol vektor uchun `NaN` qaytaradi.

### Mantiqiy kalitlar

- `encode_i64` / `decode_i64`: eng yuqori ishorat biti teskarisiga o‘zgartirilgan katta-endli butun son.
- Satr kaliti: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeks kaliti: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || ustun_qiymatlari || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(uzunlik) | handle`; uzunlik 9 baytdan oshmasa, TiKV uni eski kodlash sifatida noto‘g‘ri o‘qishi mumkin, shu sababli juda qisqa handlelar taqiqlanadi.
- `encode_scope_datum`: A rejimidagi `_scope_id` `[0x04, u64_be(scope_id)]` ko‘rinishida kodlanadi; `scope_range` / `scope_index_range` ushbu scope yarmochiq intervalini beradi, `u64::MAX` yuqori chegarasi esa `[0x05]` ko‘rinishida bo‘ladi.
- `encode_memcmp` / `decode_memcmp`: TiKV xotirasida taqqoslanadigan belgilar ketma-ketligi; har 8 bayt bir guruh bo‘lib, yetishmayotgan joylar nol bilan to‘ldiriladi va `0xFF - to‘ldirilgan_baytlar_soni` belgisi yoziladi.

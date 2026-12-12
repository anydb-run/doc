# anydb_tuple

PostgreSQL qiymətləri ilə TiKV 9 saxlama formatı arasındakı kodlaşdırma/sifrləmə qatı: Row Format v2, müqayisə olunan Datum, `VectorFloat32` və nisbi məntiqi açar.

Yerli icra mexanizmi, TiKV sətir saxlama və Coprocessor DAG bu qatı ortaq istifadə edir, yazma və oxuma əməliyyatlarının bayt-bayt uyğunluğunu təmin edir. Açarlar həmişə nisbi məntiqi açardır, `x{keyspace}` prefiksi yalnız `kv/tikv` tərəfindən qoşulur və ya qoparılır.

## İstifadə

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Sətir qiymətləri sıxlaşdırılmış v2 yükləmədən istifadə edir, NULL sütunları yalnız sütun ID-ni qeydə alır.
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

  // Məsəfə nüvəsi TiKV-də f32 ilə toplanır.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Müqayisə olunan Datum: işarə biti əksinə çevrilir, sürüşən nöqtəli NaN normaalaşdırdıqdan sonra müsbət sonsuzluğun üstündə düzülür.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## İnterfeys

### Sətir formatı v2

- `RowColumn`: bir sütunun sütun ID-si və sıxlaşdırılmış yükləməsi, `None` NULL-lu ifadə edir.
- `encode_row`: kiçik sətirlər üçün `u8`/`u16_le` istifadə olunur, sütun ID 255-dən və ya yükləmə 65535 baytdan böyük olduqda avtomatik olaraq böyük sətir `u32_le`-yə keçir.
- `encode_row_with_checksum_stream`: normallaşdırılmış sütun qiymətlərini sütun ID-nin artan ordeninə görə axın CRC32-yə yazır, 5 və ya 9 bayt sonu əlavə edir, bütün prosesdə ara bufer ayırmır.
- `RowV2`: təhlildən sonra sütun ID-sinə görə qatar axtarışı aparılır, `get` və `is_null` başqa sütunları deserializasiya etmir; `verify_checksum_stream` axınla yenidən hesablayıb sonu müqayisə edir.

### Müqayisə olunan Datum

- KeyDatum: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value` müqayisə oluna bilən açar kodlaşdırması və yığcama dəyər kodlaşdırması yaradır; `encode_key_li` isə bir neçə dəyəri ardıcıl kodlaşdırır.
- Müqayisə oluna bilən açar kodlaşdırması əvvəlcə `-0.0`-ı `+0.0`-a standartlaşdırır, sonra bütün `NaN`-ları (mənfi NaN-lar daxil) müsbət standart `NaN`-a çevirir və sonda işarə bitini tərsinə çevirir; buna görə də `NaN` müsbət sonsuzluqdan böyük və özünə bərabər olur. Dəyər kodlaşdırması `-0.0`-ın işarəsini və ilkin NaN yükünü qoruyub saxlayır, bu da TiKV ilə bayt səviyyəsində uyğundur.
- `COMPACT_BYTES` uzunluğu işarəsiz varint əvəzinə TiKV-nin işarəli zig-zag varintindən istifadə edir.

### Vektorlar

- `VectorFloat32` / `VectorFloat32Ref` `u32_le` ölçüsü və ardıcıl `f32_le` dəyərlərindən ibarətdir; boş vektor `[0, 0, 0, 0]`-dır.
- Qurulma və dekodlama zamanı `NaN` və müsbət/mənfi sonsuzluqlar qəti şəkildə rədd edilir.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product` TiKV-də olduğu kimi `f32` ilə toplanır.
- `l2_norm` pgvector-də olduğu kimi `f64` ilə toplanır.
- `cosine_distance` sıfır vektoru `NaN` qaytarır.

### Məntiqi açarlar

- `encode_i64` / `decode_i64` ən yüksək işarə biti tərsinə çevrilmiş böyük-uc sayıdır.
- Sətir açarı: `b't' || encode_i64(table_id) || b"_r" || handle`.
- İndeks açarı: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || sütun dəyəri || [handle]`.
- `encode_common_handle_index_value` `IndexValueForClusteredIndexVersion1` formatında: `tail_len | 125 | 1 | 127 | u16_be(uzunluq) | handle`；uzunluq 9 baytdan çox olmadıqda TiKV tərəfindən köhnə kodlaşdırma kimi səhv oxuna bilər, buna görə də həddən artıq qısa handle-lər rədd edilir.
- `encode_scope_datum` A rejimində `_scope_id` `[0x04, u64_be(scope_id)]` kimi kodlaşdırılır；`scope_range` / `scope_index_range` həmin scope-un yarımaçıq intervalını göstərir, `u64::MAX` yuxarı həddi isə `[0x05]`-dir.
- `encode_memcmp` / `decode_memcmp` TiKV-nin yaddaşda müqayisə oluna bilən simvol zəncirləri üçün hər 8 bayt bir qrupa bölünür, sıfırla tamamlanır və `0xFF - tamamlama baytlarının sayı` işarəsi yazılır.

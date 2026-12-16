# anydb_tuple

PostgreSQL dəyərləri ilə TiKV 9 saxlama formatı arasında kodlaşdırma/sifakodlaşdırma qatı: Sətir Formatı v2, müqayisəli Datum, `VectorFloat32` və nisbi məntiqi açarlar.

Yerli icra mühərriki, TiKV sətir saxlama sistemi və Coprocessor DAG bu qatı ortaq şəkildə istifadə edir və yazma ilə oxuma arasında bayt-bayt uyğunluğu təmin edir. Açarlar həmişə nisbi məntiqi açarlardır; `x{keyspace}` prefiksi yalnız `kv/tikv` tərəfindən əlavə edilir və ya çıxarılır.

## İstifadə

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Sətir dəyərləri kompakt v2 yükündən istifadə edir; NULL sütunlar yalnız sütun ID-sini qeyd edir.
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

  // Məsafə nüvələri TiKV-də olduğu kimi f32-də toplanır.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Müqayisəli Datum: işarə biti çevrilir; nöqtəli nömrə NaN müsbət sonsuzluqdan yuxarıda sıralanmaq üçün normalizasiya olunur.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Arayüzlər

### Sətir Formatı v2

- `RowColumn`: sütunun ID-si və kompakt yük; `None` NULL-u ifadə edir.
- `encode_row`: kiçik sətrlər `u8`/`u16_le` istifadə edir; sütun ID-si 255-dən çox olduqda və ya yük 65535 baytdan çox olduqda avtomatik olaraq böyük sətir `u32_le`-yə keçir.
- `encode_row_with_checksum_stream`: normalizə olunmuş sütun dəyərlərini artan sütun ID-si sırası ilə axın CRC32-yə yazır, 5 və ya 9 baytlıq sonluq əlavə edir və bütün prosesdə heç bir ara bufer ayırmır.
- `RowV2`: parçalandıqdan sonra sütun ID-sinə görə ikili axtarış aparır; `get` və `is_null` digər sütunları deserializasiya etmir. `verify_checksum_stream` yoxlama summasını axın rejimində yenidən hesablayır və sonluqla müqayisə edir.

### Müqayisəli Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: müvafiq olaraq müqayisəli açar kodlaması və kompakt dəyər kodlaması yaradır; `encode_key_li` bir neçə dəyəri ardıcıl kodlayır.
- Müqayisə oluna bilən açar kodlaşdırması əvvəlcə `-0.0`-ı `+0.0`-a normallaşdırır, sonra bütün `NaN`-ları (mənfi NaN daxil olmaqla) kanonik müsbət `NaN`-a normallaşdırır və sonda işarə bitini tərsinə çevirir; beləliklə, `NaN` müsbət sonsuzluqdan böyük və özünə bərabər hesab olunur. Qiymət kodlaşdırması `-0.0`-ın işarəsini və ilkin NaN yükləməsini saxlayaraq TiKV ilə bayt-bayt uyğunluğunu təmin edir.
- `COMPACT_BYTES`-dəki uzunluq işarəsiz varint deyil, TiKV-nin işarəli zig-zag varintindən istifadə edir.

### Vektorlar

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` ölçüsündən sonra ardıcıl `f32_le` qiymətləri; boş vektor `[0, 0, 0, 0]`-dir.
- Qurulma və dekodlama zamanı `NaN` və müsbət/mənfi sonsuzluq qəti şəkildə rədd edilir.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV-də olduğu kimi, `f32`-də yığılır.
- `l2_norm`: pgvector-də olduğu kimi, `f64`-də yığılır.
- `cosine_distance`: sıfır vektorlar üçün `NaN` qaytarır.

### Məntiqi açarlar

- `encode_i64` / `decode_i64`: ən böyük əhəmiyyətli işarə biti tərsinə çevrilmiş böyük-uclu tam ədədlər.
- Sətir açarı: `b't' || encode_i64(table_id) || b"_r" || handle`.
- İndeks açarı: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(length) | handle` şəklində kodlaşdırılır; uzunluq 9 bayt və ya daha az olduqda TiKV onu köhnə kodlaşdırma kimi səhv oxuya bilər, buna görə həddindən artıq qısa tutacaqlar rədd edilir.
- `encode_scope_datum`: A rejimində `_scope_id` `[0x04, u64_be(scope_id)]` şəklində kodlaşdırılır; `scope_range` / `scope_index_range` həmin scope üçün yarımaçıq intervalı verir, `u64::MAX` yuxarı həddi isə `[0x05]` şəklində kodlaşdırılır.
- `encode_memcmp` / `decode_memcmp`: TiKV-nin yaddaşda müqayisə oluna bilən simvol sətirləri, 8 baytlıq bloklar halında qruplaşdırılır, sıfırla doldurulur və ardınca `0xFF - pad_bytes` işarəsi gəlir.

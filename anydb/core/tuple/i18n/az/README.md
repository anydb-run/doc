# anydb_tuple

PostgreSQL dəyərləri ilə TiKV 9 yaddaş formatı (sətir formatı v2, Comparable Datum, `VectorFloat32` və nisbi məntiqi açarlar) arasındakı kodlama/dekodlaşdırma qatı.

Yerli icra mühərriki, TiKV sətir yaddaşı və Coprocessor DAG hamısı bu qatdan istifadə edir; beləliklə, yazma və oxuma zamanı bayt səviyyəsində uyğunluq təmin olunur. Açarlar həmişə nisbi məntiqi açarlardır; `x{keyspace}` prefiksini yalnız `kv/tikv` daxil edir və ya çıxarır.

## İstifadə qaydası

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Sətir dəyərlərindən kompakt v2 yükü istifadə olunur; NULL sütunlar yalnız sütun ID-sini qeyd edir.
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

  // Nüvəyə qədər məsafə f32 ilə toplanır, TiKV ilə eynidir.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: işarə biti tərsinə çevrilir; nöqtəli float NaN-lar sıralamada müsbət sonsuzdan yuxarı gələcək şəkildə normallaşdırılır.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Arayüzlər

### Sətir Formatı v2

- `RowColumn`: sütunun ID-si və kompakt yükü; `None` NULL-u bildirir.
- `encode_row`: kiçik sətrlər üçün `u8`/`u16_le` istifadə olunur; sütun ID-si 255-dən və ya yük 65535 baytdan çox olduqda avtomatik olaraq `u32_le` ilə böyük sətir formatına keçilir.
- `encode_row_with_checksum_stream`: normallaşdırılmış sütun dəyərlərini sütun ID-lərinin artan sırası ilə axın CRC32-yə yazır, 5 və ya 9 baytlıq sonluq əlavə edir və bütün proses ərzində ara bufer ayırmır.
- `RowV2`: parçalandıqdan sonra sütun ID-ləri üzrə ikili axtarış aparır; `get` və `is_null` digər sütunları serializasiya etmir. `verify_checksum_stream` yoxlama cəmini axın rejimində yenidən hesablayır və sonluqdakı yoxlama cəmi ilə müqayisə edir.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: müvafiq olaraq müqayisə oluna bilən açar kodu və kompakt dəyər kodu yaradır; `encode_key_li` isə ardıcıl olaraq bir neçə dəyəri kodlaya bilər.
- Müqayisə oluna bilən açar kodu əvvəlcə `-0.0`-ı `+0.0`-a normallaşdırır, sonra bütün `NaN`-ları (mənfi `NaN`-lar daxil olmaqla) müsbət standart `NaN`-a normallaşdırır və sonda işarə bitini tərsinə çevirir; buna görə də `NaN` müsbət sonsuzdan böyük və özünə bərabər sayılır. Dəyər kodu isə `-0.0`-ın işarəsini və ilkin NaN yükünü qoruyaraq TiKV ilə bayt-bayt uyğunluğu təmin edir.
- `COMPACT_BYTES` daxilində uzunluqlar işarəsiz dəyişən uzunluqlu ədədlər əvəzinə TiKV-nin işarəli zig-zag dəyişən uzunluqlu ədədlərindən istifadə olunur.

### Vektorlar

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` ölçüsündən sonra ardıcıl `f32_le` dəyərlərindən ibarətdir; boş vektor `[0, 0, 0, 0]` şəklindədir.
- Qurma və dekodlaşdırma zamanı `NaN`-lar, həmçinin müsbət və mənfi sonsuzluqlar qəti şəkildə rədd edilir.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV ilə eyni şəkildə `f32` ilə toplanır.
- `l2_norm`: pgvector ilə eyni şəkildə `f64` ilə toplanır.
- `cosine_distance`: sıfır vektoru üçün `NaN` qaytarır.

### Məntiqi açarlar

- `encode_i64` / `decode_i64`: böyük-uc say sistemi ilə tam ədədlərdir və ən yüksək tərtibli işarə biti tərsinə çevrilir.
- Sətir açarı: `b't' || encode_i64(table_id) || b"_r" || handle`.
- İndeks açarı: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodlaşdırma formatı `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; uzunluq 9 bayt və ya daha qısa olduqda TiKV bunu köhnə versiya kodlaşdırması kimi səhvən şərh edə bilər, ona görə də həddindən artıq qısa handle-lər rədd edilir.
- `encode_memcmp` / `decode_memcmp`: TiKV-in yaddaşda müqayisə oluna bilən string-ləri 8 baytlıq bloklara bölünür, çatışmayan hissə sıfırlarla doldurulur və ardınca `0xFF - pad_bytes` işarəsi əlavə olunur.

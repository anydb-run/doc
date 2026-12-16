# anydb_tuple

PostgreSQL değerleri ile TiKV 9 depolama formatı arasındaki kodlama/kod çözme katmanı: Satır Formatı v2, karşılaştırılabilir Datum, `VectorFloat32` ve göreceli mantıksal anahtarlar.

Yerel yürütme motoru, TiKV satır depolama birimi ve Coprocessor DAG, bu katmanı ortak kullanır; bu da yazma ve okumalar arasında bayt-bayt tutarlılığı garanti eder. Anahtarlar her zaman göreceli mantıksal anahtarlardır; `x{keyspace}` ön eki yalnızca `kv/tikv` tarafından eklenir veya kaldırılır.

## Kullanım

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Satır değerleri, kompakt v2 yükleri kullanır; NULL sütunlar yalnızca sütun kimliğini kaydeder.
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

  // Mesafe çekirdekleri, TiKV'de olduğu gibi f32 cinsinden biriktirilir.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Karşılaştırılabilir Datum: işaret biti tersine çevrilir; kayan noktalı NaN, pozitif sonsuzdan daha büyük sıralanacak şekilde normalize edilir.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Arayüzler

### Satır Formatı v2

- `RowColumn`: bir sütunun kimliği ve kompakt yükü; `None` NULL değerini belirtir.
- `encode_row`: küçük satırlar `u8`/`u16_le` kullanır; bir sütun kimliği 255'i veya bir yük 65535 baytı aştığında, otomatik olarak büyük satır `u32_le` formatına geçer.
- `encode_row_with_checksum_stream`: normalize edilmiş sütun değerlerini artan sütun kimliği sırasına göre bir akış CRC32'sine yazar, 5 bayt veya 9 baytlık bir son ekler ve işlem boyunca hiçbir ara tampon ayırmaz.
- `RowV2`: ayrıştırma sonrası sütun kimliğine göre ikili arama yapar; `get` ve `is_null` diğer sütunları deserializlemez. `verify_checksum_stream`, sağlama toplamını akış şeklinde yeniden hesaplar ve son ekle karşılaştırır.

### Karşılaştırılabilir Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: sırasıyla karşılaştırılabilir anahtar kodlaması ve kompakt değer kodlaması oluşturur; `encode_key_li` birden çok değeri art arda kodlar.
- Karşılaştırılabilir anahtar kodlaması önce `-0.0` değerini `+0.0` olarak normalize eder, ardından tüm `NaN` değerlerini (negatif NaN dahil) kanonik pozitif `NaN` olarak normalize eder ve son olarak işaret bitini tersine çevirir; bu nedenle `NaN`, pozitif sonsuzdan büyük ve kendine eşit olarak karşılaştırılır. Değer kodlaması `-0.0`'ın işaretini ve orijinal NaN yükünü koruyarak TiKV ile bayt-bayt tutarlılık sağlar.
- `COMPACT_BYTES` içindeki uzunluk, işaretsiz bir varint değil, TiKV'nin işaretli zig-zag varint'ini kullanır.

### Vektörler

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` boyutu, ardından ardışık `f32_le` değerleri; boş bir vektör `[0, 0, 0, 0]` şeklindedir.
- Oluşturma ve kod çözme işlemleri `NaN` ile pozitif/negatif sonsuz değerleri kesinlikle reddeder.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV'de olduğu gibi `f32` içinde biriktirilir.
- `l2_norm`: pgvector'de olduğu gibi `f64` içinde biriktirilir.
- `cosine_distance`: sıfır vektörler için `NaN` döndürür.

### Mantıksal Anahtarlar

- `encode_i64` / `decode_i64`: en anlamlı işaret biti tersine çevrilmiş big-endian tamsayılar.
- Satır anahtarı: `b't' || encode_i64(table_id) || b"_r" || handle`.
- İndeks anahtarı: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(length) | handle` olarak kodlanır; uzunluk 9 bayt veya daha az olduğunda TiKV bunu eski kodlama olarak yanlış okuyabilir, bu nedenle aşırı kısa handle'lar reddedilir.
- `encode_scope_datum`: Mod A'da `_scope_id`, `[0x04, u64_be(scope_id)]` olarak kodlanır; `scope_range` / `scope_index_range` bu kapsam için yarı açık aralığı üretir ve üst sınır `u64::MAX` olarak `[0x05]` ile kodlanır.
- `encode_memcmp` / `decode_memcmp`: TiKV bellek içi karşılaştırılabilir dizgileri, 8 baytlık bloklar halinde gruplandırılır, sıfırla doldurulur ve ardından bir `0xFF - pad_bytes` işaretçisi eklenir.

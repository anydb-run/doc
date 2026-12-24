# anydb_tuple

PostgreSQL değerleri ile TiKV 9 depolama formatı (satır formatı v2, Comparable Datum, `VectorFloat32` ve göreceli mantıksal anahtarlar) arasındaki kodlama/kod çözme katmanı.

Yerel yürütme motoru, TiKV satır depolaması ve Coprocessor DAG bu katmanı paylaşır; böylece yazma ve okuma işlemlerinde bayt düzeyinde tutarlılık sağlanır. Anahtarlar her zaman göreceli mantıksal anahtarlardır; `x{keyspace}` öneki yalnızca `kv/tikv` tarafından eklenir veya kaldırılır.

## Kullanım

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Satır değerleri, kompakt v2 yükü kullanır; NULL sütunlar yalnızca sütun kimliğini kaydeder.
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

  // Mesafeler, TiKV ile uyumlu olarak f32 ile toplanır.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: İşaret biti tersine çevrilir; kayan noktalı NaN değerleri, pozitif sonsuzun üzerinde sıralanacak şekilde normalize edilir.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Arayüzler

### Satır Formatı v2

- `RowColumn`: Sütunun kimliği ve kompakt yükü; `None` NULL anlamına gelir.
- `encode_row`: Küçük satırlar `u8`/`u16_le` kullanır; sütun kimliği 255'i veya yük 65535 baytı aştığında otomatik olarak büyük satır formatı olan `u32_le`'ye geçilir.
- `encode_row_with_checksum_stream`: Normalize edilmiş sütun değerleri, sütun kimliğine göre artan sırada akış tabanlı CRC32'ye yazılır; 5 veya 9 baytlık bir son eklenir ve bu işlem sırasında hiçbir ara tampon ayrılmaz.
- `RowV2`: Çözümlendikten sonra sütun kimliğine göre ikili arama yapılır; `get` ve `is_null` diğer sütunları serileştirmez. `verify_checksum_stream`, sağlama toplamını akış tabanlı olarak yeniden hesaplar ve son ekteki sağlama toplamıyla karşılaştırır.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: Sırasıyla karşılaştırılabilir anahtar kodlaması ve kompakt değer kodlaması oluşturur; `encode_key_li` birden fazla değeri ardışık olarak kodlayabilir.
- Karşılaştırılabilir anahtar kodlaması önce `-0.0` değerini `+0.0` olarak normalize eder, ardından tüm NaN'leri (negatif NaN'ler dahil) standart pozitif NaN olarak normalize eder ve son olarak işaret bitini tersine çevirir; bu nedenle NaN'ler pozitif sonsuzdan büyüktür ve kendilerine eşittir. Değer kodlaması ise `-0.0` işaretini ve orijinal NaN yükünü koruyarak TiKV ile bayt bayt uyumluluğu sağlar.
- `COMPACT_BYTES` içindeki uzunluklar, işaretsiz değişken uzunluklu tamsayılar yerine TiKV'nin işaretli zig-zag değişken uzunluklu tamsayı formatını kullanır.

### Vektörler

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` boyutunu takiben ardışık `f32_le` değerlerinden oluşur; boş vektör `[0, 0, 0, 0]` şeklindedir.
- Oluşturma ve kod çözme işlemlerinde NaN'ler ile pozitif/negatif sonsuz değerler kesinlikle reddedilir.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV ile uyumlu olarak `f32` ile toplanır.
- `l2_norm`：pgvector ile uyumlu olarak `f64` ile toplama yapar.
- `cosine_distance`：Sıfır vektörler için `NaN` döndürür.

### Mantıksal Anahtarlar

- `encode_i64` / `decode_i64`：Büyük-endian tamsayıdır ve en anlamlı işaret biti tersine çevrilmiştir.
- Satır anahtarı: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Dizin anahtarı：`b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`。
- `encode_common_handle_index_value`：`IndexValueForClusteredIndexVersion1`，`tail_len | 125 | 1 | 127 | u16_be(length) | handle` olarak kodlanır；uzunluk 9 bayt veya daha kısa olduğunda TiKV bunu eski sürüm kodlaması olarak yanlış okuyabileceğinden, çok kısa handle'lar reddedilir.
- `encode_memcmp` / `decode_memcmp`：TiKV bellek karşılaştırılabilir dizgilerini 8 baytlık bloklar halinde işler; eksik kısımlar sıfırlarla doldurulur ve ardından `0xFF - pad_bytes` işareti eklenir.

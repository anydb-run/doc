# anydb_tuple

PostgreSQL değerleri ile TiKV 9 depolama formatı arasındaki kodlama/çözümleme katmanı: Satır Formatı v2, karşılaştırılabilir Datum, `VectorFloat32` ve göreceli mantıksal anahtarlar.

Yerel yürütme motoru, TiKV satır depolaması ve Coprocessor DAG bu katmanı ortak kullanır; böylece yazma ve okuma işlemlerinin bayt bayt tutarlı olması sağlanır. Tüm anahtarlar göreceli mantıksal anahtardır; `x{keyspace}` ön eki yalnızca `kv/tikv` tarafından eklenir veya kaldırılır.

## Kullanım

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Satır değerleri sıkıştırılmış v2 yükü kullanır; NULL sütunlar yalnızca sütun kimliğini kaydeder.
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

  // Çekirdek mesafesi, TiKV'de olduğu gibi f32 ile toplanır.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Karşılaştırılabilir Datum: İşaret biti tersine çevrilir, kayan noktalı NaN'ler normalleştirildikten sonra pozitif sonsuzun üzerine yerleştirilir.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Arayüzler

### Satır formatı v2

- `RowColumn`: Bir sütunun sütun kimliği ve sıkıştırılmış yükü; `None` NULL anlamına gelir.
- `encode_row`: Küçük satırlar için `u8`/`u16_le` kullanılır; sütun kimliği 255'i veya yük 65535 baytı aştığında otomatik olarak büyük satır formatı olan `u32_le`'ye geçilir.
- `encode_row_with_checksum_stream`: Normalleştirilmiş sütun değerleri, sütun kimliklerinin artan sırasına göre akış tabanlı CRC32'ye yazılır; 5 veya 9 baytlık bir kuyruk eklenir ve bu işlem sırasında hiçbir ara tampon ayrılmaz.
- `RowV2`: Çözümlemeden sonra sütun kimlikleri üzerinden ikili arama yapılır; `get` ve `is_null` diğer sütunları serileştirmekten kaçınır. `verify_checksum_stream` ise kuyruğu akış tabanlı olarak yeniden hesaplayıp karşılaştırır.

### Karşılaştırılabilir Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: Sırasıyla karşılaştırılabilir anahtar kodlaması ve sıkıştırılmış değer kodlaması oluşturur; `encode_key_li` ise birden fazla değeri ardışık olarak kodlar.
- Karşılaştırılabilir anahtar kodlaması önce `-0.0` değerini `+0.0` olarak normalleştirir, ardından tüm NaN'leri (negatif NaN'ler dahil) pozitif standart NaN'e dönüştürür ve son olarak işaret bitini tersine çevirir; bu nedenle NaN'ler pozitif sonsuzdan büyüktür ve kendilerine eşittir. Değer kodlaması ise `-0.0` işaretini ve orijinal NaN yükünü koruyarak TiKV ile bayt bayt tutarlılık sağlar.
- `COMPACT_BYTES` uzunluğu, işaretsiz varint yerine TiKV'nin işaretli zig-zag varint formatını kullanır.

### Vektörler

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` boyutu ve ardışık `f32_le` değerlerinden oluşur; boş vektör `[0, 0, 0, 0]` şeklindedir.
- Oluşturma ve çözümleme işlemleri `NaN` ile pozitif/negatif sonsuz değerleri kesinlikle reddeder.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV'de olduğu gibi `f32` ile toplanır.
- `l2_norm`: pgvector'de olduğu gibi `f64` ile toplanır.
- `cosine_distance`: Sıfır vektörleri için `NaN` döndürür.

### Mantıksal anahtarlar

- `encode_i64` / `decode_i64`: En anlamlı işaret biti tersine çevrilmiş big-endian tamsayı.
- Satır anahtarı: `b't' || encode_i64(table_id) || b"_r" || handle`.
- İndeks anahtarı: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || sütun_değerleri || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1` formatı; `tail_len | 125 | 1 | 127 | u16_be(uzunluk) | handle`. Uzunluğu 9 baytı geçmeyen handle değerleri TiKV tarafından yanlışlıkla eski kodlama olarak algılanabileceğinden, çok kısa handle'lar reddedilir.
- `encode_scope_datum`: Mod A'daki `_scope_id`, `[0x04, u64_be(scope_id)]` olarak kodlanır; `scope_range` / `scope_index_range` ise bu scope'un açık-aralığını belirtir ve `u64::MAX` üst sınırı `[0x05]` olarak kodlanır.
- `encode_memcmp` / `decode_memcmp`: TiKV belleğinde karşılaştırılabilir dize formatı; her 8 baytlık grup sıfırla doldurulur ve `0xFF - doldurma bayt sayısı` işareti eklenir.

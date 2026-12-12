# anydb_tuple

PostgreSQL кыйммәтләре белән TiKV 9 саклау форматы арасындагы кодлау-декодлау катламы: Row Format v2, чагыштырыла торган Datum, `VectorFloat32` һәм чагыштырма логик ачкычлар.

Җирле башкару движогы, TiKV юлларын саклау һәм Coprocessor DAG бу катламны уртак куллана, бу яздыру белән укуның байт саен бердәй булуын тәэмин итә. Ачкычлар һәвәгез чагыштырма логик ачкычлар, `x{keyspace}` префиксын `kv/tikv` генә өсти яки алып ташлый.

## Куллану

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Юл кыйммәтләрендә компакт v2 йөкләмәсе кулланыла, NULL баганаларында бары тик багана ID-сы теркәлә.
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

  // Ераклык ядросы TiKV кебек f32 ярдәмендә суммалана.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Чагыштырыла торган Datum: тамга биткәре әйләндерелә, флотацион NaN-нар стандартлаштырылганнан соң уң чиксезлектән югарырак урнаша.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Интерфейслар

### Юл форматы v2

- `RowColumn`: бер багананың ID-сы һәм компакт йөкләмәсе, `None` NULL-ны белдерә.
- `encode_row`: кечкенә юллар өчен `u8`/`u16_le` кулланыла, багана ID-сы 255-тән яки йөкләмә 65535 байттан артса, зур юл форматындагы `u32_le`-га автоматик күчә.
- `encode_row_with_checksum_stream`: стандартлаштырылган багана кыйммәтләре багана ID-лары буенча үсү тәртибендә агымлы CRC32-гә языла, аннары 5 яки 9 байтлык ахыргы өлеш өстәлә; барлык процесс вакытында арадаш буфер бүленми.
- `RowV2`: парсланганнан соң багана ID-лары буенча ике тапкыр эзләү башкарыла, `get` һәм `is_null` башка баганаларны десериаллаштырмый; `verify_checksum_stream` агымлы рәвештә контрол сумманы яңадан исәпли һәм ахыргы өлеш белән чагыштыра.

### Чагыштырыла торган Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: тиешенчә чагыштырыла торган ачкыч кодлаштыруын һәм компакт кыйммәт кодлаштыруын булдыра; `encode_key_li` берничә кыйммәтне эзлекле рәвештә кодлаштыра.
- Чагыштырыла торган ачкыч кодлаштыруы башта `-0.0`-ны `+0.0`-га стандартлаштыра, аннары барлык `NaN`-нарны (минус NaN-нарны да) уң стандарт `NaN`-га бердәйләштерә һәм ахырда тамга биткәрен әйләндерә; шуңа күрә `NaN` уң чиксезлектән зуррак һәм үзенә тигез була. Кыйммәт кодлаштыруы `-0.0`-ның тамгасын һәм оригиналь NaN йөкләмәсен саклый, бу TiKV белән байт саен туры килә.
- `COMPACT_BYTES` озынлыгы өчен билгесез varint түгел, ә TiKV-ның тамгалы zig-zag varint-ы кулланыла.

### Векторлар

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` үлчәме һәм эзлекле `f32_le` мәгълүматлары; буш вектор `[0, 0, 0, 0]` була.
- Конструкторлар һәм декодлау `NaN`-нарны, шулай ук уң һәм минус чиксезлекләрне катгый рәвештә кабул итми.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV кебек `f32` ярдәмендә суммалана.
- `l2_norm`: pgvector кагыйдәсе буенча `f64` ярдәмендә суммалана.
- `cosine_distance`: нуль вектор өчен `NaN` кайтара.

### Логик ачкычлар

- `encode_i64` / `decode_i64`: иң югары тамга биткәре әйләндерелгән big-endian бөтен сан.
- Юл ачкычы: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Индекс ачкычы: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || багана кыйммәтләре || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(озынлык) | handle`; озынлыгы 9 байттан артмаган очракта TiKV аны иске кодлаштыру дип ялгыш укуы мөмкин, шуңа күрә бик кыска handle-лар кабул ителми.
- `encode_scope_datum`: Mode A өчен `_scope_id` `[0x04, u64_be(scope_id)]` рәвешендә кодлаштырыла; `scope_range` / `scope_index_range` бу scope өчен ярымачык интервалны бирә, ә `u64::MAX` өстенге чиге `[0x05]` була.
- `encode_memcmp` / `decode_memcmp`: TiKV хәтерендә чагыштырыла торган юллар; һәр 8 байт бер төркем итеп алына, җитмәгән урыннар нульләр белән тутырыла һәм `0xFF - тулыландыру байтлары саны` тамгасы языла.

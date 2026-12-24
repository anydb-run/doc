# anydb_tuple

PostgreSQL кыйммәтләре белән TiKV 9 саклау форматы (юл форматы v2, Comparable Datum, `VectorFloat32` һәм чагыштырмача логик ачкычлар) арасындагы кодлау/декодлау катламы.

Җирле башкару движогы, TiKV юлларын саклау һәм Coprocessor DAG — барысы да шушы катламны уртак куллана, шуңа күрә язу һәм уку өчен байт дәрәҗәсендәге ярашлылык тәэмин ителә. Ачкычлар һәрвакыт чагыштырмача логик ачкычлар була; `x{keyspace}` префиксын `kv/tikv` генә өсти яки алып ташлый.

## Кулланылыш

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Юл кыйммәтләрендә компакт v2 йөкләмә кулланыла; NULL баганалары өчен барыс багана ID-сы гына теркәлә.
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

  // Ераклык керлегене f32 ярдәмендә җыелып, TiKV белән ярашлы.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: тамга биткәре кирелә; флотацион NaN кыйммәтләре уң чиксезлектән югарырак урынга килтерелә.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Интерфейслар

### Row Format v2

- `RowColumn`: багана ID-сы һәм компакт йөкләмә; `None` NULLны белдерә.
- `encode_row`: кечкенә юллар өчен `u8`/`u16_le` кулланыла; багана ID-сы 255тән яки йөкләмә 65535 байттан артса, автомат рәвештә зур юл форматы `u32_le`га күчә.
- `encode_row_with_checksum_stream`: нормальләштерелгән багана кыйммәтләре багана ID-лары буенча үсү тәртибендә агымлы CRC32гә языла, аннары 5 яки 9 байтлык ахыргы өлеш өстәлә; барышында арадаш буфер бүленми.
- `RowV2`: парсланганнан соң багана ID-лары буенча икегә бүлү эзләве башкарыла; `get` һәм `is_null` башка баганаларны десериализацияләми. `verify_checksum_stream` контрол суммасын агымлы рәвештә яңадан исәпли һәм аны ахыргы өлештәге контрол суммасы белән чагыштыра.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: тиешенчә чагыштырыла торган ачкыч кодлавын һәм компакт кыйммәт кодлавын булдыра; `encode_key_li` берничә кыйммәтне эзлекле рәвештә кодлый ала.
- Чагыштырыла торган ачкыч кодлавы башта `-0.0`ны `+0.0`га килтерә, аннары барлык `NaN` кыйммәтләрен (минус NaNларны да) стандарт уң `NaN`га килтерә һәм ахырда тамга биткәрен кирелә; шуңа күрә `NaN` уң чиксезлектән зуррак һәм үзенә тигез була. Кыйммәт кодлавы исә `-0.0` тамгасын һәм башлангыч NaN йөкләмәсен саклый, TiKV белән байт саен ярашлылыкны тәэмин итә.
- `COMPACT_BYTES` эчендәге озынлык өчен TiKVның билгеле zig-zag форматындагы үзгәрүче озынлыклы бөтен саны кулланыла, билгесез үзгәрүче озынлыклы бөтен сан түгел.

### Векторлар

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` үлчәменнән соң эзлекле `f32_le` кыйммәтләре килә; буш вектор — `[0, 0, 0, 0]`.
- Конструкцияләү һәм декодлау вакытында `NaN`, шулай ук уң һәм минус чиксезлекләр катгый рәвештә кабул ителми.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV белән ярашлы рәвештә, `f32` ярдәмендә җыела.
- `l2_norm`: pgvector белән ярашлы рәвештә, `f64` ярдәмендә җыела.
- `cosine_distance`: нуль вектор өчен `NaN` кайтара.

### Логик ачкычлар

- `encode_i64` / `decode_i64`: өлкән байттан башланган бөтен сан; иң өлкән тамга биткәре кирелә.
- Юл ачкычы: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Индекс ачкычы: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(length) | handle` рәвешендә кодлана; озынлык 9 байт яки кимрәк булганда, TiKV аны иске версия кодлавы дип ялгыш аңлавы мөмкин, шуңа күрә артык кыска дескрипторлар кабул ителми.
- `encode_memcmp` / `decode_memcmp`: TiKVның хәтердә чагыштырыла торган юллары 8 байтлы блокларга бүленә; җитмәгән өлеш нульләр белән тутырыла, аннары `0xFF - pad_bytes` тамгасы кушыла.

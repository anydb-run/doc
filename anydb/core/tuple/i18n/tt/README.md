# anydb_tuple

PostgreSQL кыйммәтләре белән TiKV 9 саклау форматы арасындагы кодлау/декодлау катламы: Row Format v2, чагыштырыла торган Datum, `VectorFloat32` һәм чагыштырма логик ачкычлар.

Җирле башкару двигателе, TiKV юл саклавы һәм Coprocessor DAG — боларның барысы да шушы катламны уртак куллана, язулар белән укулар арасында байттан-байтка туры килүне гарантияли. Ачкычлар һәрвакыт чагыштырма логик ачкычлар; `x{keyspace}` префиксы бары тик `kv/tikv` аша гына өстәлә яки алына.

## Куллану

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Юл кыйммәтләре компакт v2 йөкләнешләрен куллана; NULL баганаларында бары тик багана идентификаторы гына теркәлә.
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

  // Ераклык төшләре TiKV-тагы кебек f32 форматында туплана.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Чагыштырыла торган Datum: тамга биткәсе кирелә; йөзүче нокталы NaN уңай чиксезлектән югарырак урнаштырыла торган рәвешкә китерелә.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Интерфейслар

### Row Format v2

- `RowColumn`: багана идентификаторы һәм кыскача йөкләнеш; `None` NULL-ны белдерә.
- `encode_row`: кечкенә юллар `u8`/`u16_le` куллана; багана идентификаторы 255тән яки йөкләнеш 65535 байттан артса, ул автоматик рәвештә зур юл өчен `u32_le`-га күчә.
- `encode_row_with_checksum_stream`: нормальләштерелгән багана кыйммәтләрен багана идентификаторлары буенча үсү тәртибендә агымлы CRC32гә яза, 5 яки 9 байтлык соңгы өлеш өсти һәм бөтен процесс дәвамында бернинди арадаш буфер да бүлеп бирми.
- `RowV2`: парсингтан соң багана идентификаторы буенча бинар эзләү башкара; `get` һәм `is_null` башка баганаларны десериализацияләми. `verify_checksum_stream` контроль сумманы агымлы рәвештә яңадан исәпли һәм аны соңгы өлеш белән чагыштыра.

### Чагыштырыла торган Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: тиешенчә чагыштырыла торган ачкыч кодлавын һәм кыскача кыйммәт кодлавын булдыра; `encode_key_li` берничә кыйммәтне бер-бер артлы кодлый.
- Чагыштырыла торган ачкычларны кодлау башта `-0.0` кыйммәтен `+0.0` итеп нормальләштерә, аннары барлык `NaN` кыйммәтләрен (минус NaNны да кертеп) каноник уңай `NaN` итеп нормальләштерә һәм ахырда тамга битын кире әйләндерә; шуңа күрә `NaN` уңай чиксезлектән зуррак һәм үз-үзенә тигез дип чагыштырыла. Кыйммәтләрне кодлау `-0.0`ның тамгасын һәм башлангыч NaN мәгълүматын саклап кала, бу TiKV белән байт-байт туры килүне тәэмин итә.
- `COMPACT_BYTES` эчендәге озынлык тамгалы varint түгел, ә TiKVның тамгалы zig-zag varintын куллана.

### Векторлар

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` үлчәннән соң өзлексез `f32_le` кыйммәтләре; буш вектор — `[0, 0, 0, 0]`.
- Конструкцияләү һәм декодлау `NaN`ны, шулай ук уңай/минус чиксезлекләрне катгый рәвештә кабул итми.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKVтагы кебек, `f32` эчендә җыела.
- `l2_norm`: pgvectorтагы кебек, `f64` эчендә җыела.
- `cosine_distance`: нуль векторлар өчен `NaN` кайтара.

### Логик ачкычлар

- `encode_i64` / `decode_i64`: иң әһәмиятле тамга биты кире әйләндерелгән big-endian бөтен саннар.
- Юл ачкычы: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Индекс ачкычы: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, түбәндәгечә кодлана: `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; озынлык 9 байтка кадәр (9 байт кертеп) булганда, TiKV аны иске кодлау дип ялгыш укырга мөмкин, шуңа күрә артык кыска handleлар кабул ителми.
- `encode_scope_datum`: A режимында `_scope_id` `[0x04, u64_be(scope_id)]` итеп кодлана; `scope_range` / `scope_index_range` шул scope өчен ярымачык интервалны бирә, ә `u64::MAX` өске чиге `[0x05]` итеп кодлана.
- `encode_memcmp` / `decode_memcmp`: TiKVның хәтердәге чагыштырыла торган юллары, 8 байтлык блокларга төркемләнгән, нульләр белән тутырылган һәм алардан соң `0xFF - pad_bytes` тамгасы куела.

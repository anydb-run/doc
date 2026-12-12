# anydb_tuple

Қабати рамзгузорӣ ва рамзкушоӣ байни қиматҳои PostgreSQL ва формати захиракунии TiKV 9: Row Format v2, Datum-и муқоисашаванда, `VectorFloat32` ва калимаҳои мантиқии нисбӣ.

Муҳаррики иҷрои маҳаллӣ, захиракунии сатри TiKV ва Coprocessor DAG аз ин қабат иштирок мекунанд, то навиштан ва хондан байт ба байт мутобиқ бошад. Калимаҳо ҳамеша калимаҳои мантиқии нисбӣ мебошанд; префикси `x{keyspace}`-ро танҳо `kv/tikv` ворид ё хориҷ мекунад.

## Истифода

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Қиматҳои сатр борҳои мухтасари v2-ро истифода мебаранд; барои сутунҳои NULL танҳо ID-и сутун сабт мешавад.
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

  // Ядроҳои масофа мувофиқи TiKV бо f32 ҷамъ карда мешаванд.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum-и муқоисашаванда: бити аломат баръакс карда мешавад; NaN-ҳои шиновар пас аз яксонсозӣ аз бепоёнии мусбат боло ҷой мегиранд.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Интерфейсҳо

### Формати сатр v2

- `RowColumn`: ID-и сутун ва бори мухтасари он барои як сутун; `None` NULL-ро ифода мекунад.
- `encode_row`: барои сатрҳои хурд `u8`/`u16_le` истифода мешавад; вақте ID-и сутун аз 255 ё бори он аз 65535 байт зиёд шавад, ба таври худкор ба режими сатри калон бо `u32_le` мегузарад.
- `encode_row_with_checksum_stream`: қиматҳои стандартиксозии сутунҳоро мувофиқи тартиби афзоиши ID-и сутун ба CRC32-и ҷараёнӣ менависад, 5 ё 9 байти охириро илова мекунад ва дар тамоми раванд буфери миёна ҷудо намекунад.
- `RowV2`: пас аз таҳлил мувофиқи ID-и сутун ҷустуҷӯи дутоӣ анҷом дода мешавад; `get` ва `is_null` сутунҳои дигарро десериализатсия намекунанд; `verify_checksum_stream` дар шакли ҷараёнӣ checksum-ро аз нав ҳисоб карда, натиҷаро бо қисми охирӣ муқоиса мекунад.

### Datum-и муқоисашаванда

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: мутаносибан рамзгузории калиди муқоисашаванда ва рамзгузории мухтасари қиматро ибдо мекунад; `encode_key_li` якчанд қиматро пайдарпай рамзгузорӣ мекунад.
- Рамзгузории калиди муқоисашаванда аввал `-0.0`-ро ба `+0.0` яксон мекунад, баъд ҳамаи `NaN`-ҳоро (аз ҷумла NaN-и манфӣ) ба `NaN`-и меъёрии мусбат табдил медиҳад, дар охир бити аломатро баръакс мекунад; бинобар ин `NaN` аз беохирии мусбат калонтар аст ва ба худ баробар аст. Рамзгузории қимат аломати `-0.0` ва маълумоти аслии NaN-ро нигоҳ медорад ва байт ба байт бо TiKV мувофиқат мекунад.
- Дарозии `COMPACT_BYTES` аз zig-zag varint-и аломатдори TiKV истифода мебарад, на аз varint-и беаломат.

### Вектор

- `VectorFloat32` / `VectorFloat32Ref`: андоза бо `u32_le` ва пас аз он `f32_le`-ҳои пайдарпай; вектори холӣ ба `[0, 0, 0, 0]` баробар аст.
- Сохтан ва кушодан `NaN` ва беохирии мусбат/манфиро қатъиян рад мекунанд.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: мувофиқи TiKV бо `f32` ҷамъ карда мешаванд.
- `l2_norm`: мувофиқи pgvector бо `f64` ҷамъ карда мешавад.
- `cosine_distance`: барои вектори сифрӣ `NaN`-ро бармегардонад.

### Калиди мантиқӣ

- `encode_i64` / `decode_i64`: адади бутуни big-endian бо бити олии аломат баръаксшуда.
- Калиди сатр: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Калиди индекс: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || қимати сутун || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(дарозӣ) | handle`; агар дарозӣ аз 9 байт зиёд набошад, TiKV онро ба таври нодуруст ҳамчун рамзгузории кӯҳна мехонад, бинобар ин handle-ҳои хеле кӯтоҳ рад карда мешаванд.
- `encode_scope_datum`: `_scope_id`-и Mode A ҳамчун `[0x04, u64_be(scope_id)]` рамзгузорӣ мешавад; `scope_range` / `scope_index_range` фосилаи нимкушодаи ин scope-ро муайян мекунанд, ҳадди болоии `u64::MAX` ҳамчун `[0x05]` нишон дода мешавад.
- `encode_memcmp` / `decode_memcmp`: занглаи муқоисашаванда дар хотираи TiKV; ҳар 8 байт як гурӯҳро ташкил медиҳад, бо сифр пур карда мешавад ва нишонаи `0xFF - шумораи байтҳои пуркунанда` навишта мешавад.

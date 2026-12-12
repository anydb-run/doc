# anydb_tuple

PostgreSQL маанилери менен TiKV 9 сактоо форматынын ортосундагы коддоо-чечүү катмары: Row Format v2, салыштырууга боло турган Datum, `VectorFloat32` жана салыштырмалуу логикалык ачкычтар.

Жергиликтүү аткаруу кыймылдаткычы, TiKV саптык сактагычы жана Coprocessor DAG бул катмарды бирге колдонушат, бул жазуулар менен окуулардын байт сайын шайкештигин камсыздайт. Бардык ачкычтар салыштырмалуу логикалык ачкычтар болуп саналат, ал эми `x{keyspace}` префиксин `kv/tikv` гана киргизет же алып салат.

## Колдонуу

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Сап маанилери тыгыз v2 жүгүн колдонот, NULL баганаларында болгону багана IDси жазылат.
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

  // Аралык ядросу TiKV колдонгондой f32 менен суммаланат.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Салыштырууга боло турган Datum: белги бити бурулат, сандык NaN нормалдаштырылгандан кийин оң чексиздиктен жогору жайгашат.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Интерфейстер

### Сап форматы v2

- `RowColumn`: бир баганадын IDси жана тыгыз жүгү, `None` NULLду билдирет.
- `encode_row`: кичине саптарда `u8`/`u16_le` колдонулат; багана IDси 255тен ашса же жүк 65535 байттан ашса, автоматтык түрдө чоң сап үчүн `u32_le`ге өтөт.
- `encode_row_with_checksum_stream`: нормалдаштырылган багана маанилерин багана IDси боюнча өсүү тартибинде агымдык CRC32ге жазат, андан соң 5 же 9 байттык соңку бөлүктү кошот; мунун баары орто буфер бөлүштүрбөстөн аткарылат.
- `RowV2`: чечилгенден кийин багана IDси боюнча экилик издөө жүргүзөт; `get` жана `is_null` башка баганаларды десериалдабайт; `verify_checksum_stream` контролдук сумманы агым түрүндө кайра эсептеп, соңку бөлүк менен салыштырат.

### Салыштырууга боло турган Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: тиешелүүлүгүнө жараша салыштырууга боло турган ачкыч кодун жана тыгыз маани кодун түзөт; `encode_key_li` бир нече маанини удаа коддойт.
- Салыштырууга боло турган ачкыч коддоодо адегенде `-0.0` мааниси `+0.0`га нормалдаштырылат, андан соң бардык `NaN`дер (терс NaNдерди кошкондо) оң стандарттык `NaN`га нормалдаштырылып, акырында белги бити бурулат; ошондуктан `NaN` оң чексиздиктен чоң жана өзүнө барабар болот. Маани коддоодо `-0.0`нун белгиси жана баштапкы NaN жүгү сакталат, бул TiKV менен байт сайын шайкеш келет.
- `COMPACT_BYTES` узундугу үчүн ишаратсыз varint эмес, TiKV колдонгон ишараттуу zig-zag varint колдонулат.

### Векторлор

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` өлчөмү жана удаа жайгашкан `f32_le` маанилери; бош вектор `[0, 0, 0, 0]` болот.
- Куруу жана чечүү `NaN`ди, ошондой эле оң жана терс чексиздиктерди катуу четтетет.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV колдонгондой `f32` менен суммаланат.
- `l2_norm`: pgvector колдонгондой `f64` менен суммаланат.
- `cosine_distance`: нөл вектор үчүн `NaN` кайтарат.

### Логикалык ачкычтар

- `encode_i64` / `decode_i64`: эң жогорку белги бити бурулган чоң-аяктуу бүтүн сан.
- Сап ачкычы: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Индекс ачкычы: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || багана маанилери || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(узундугу) | handle`; узундугу 9 байттан ашпаса, TiKV муну эски коддоо катары жаңылыш окуп калышы мүмкүн, ошондуктан өтө кыска handleдер четтетилет.
- `encode_scope_datum`: Mode Aдагы `_scope_id` `[0x04, u64_be(scope_id)]` түрүндө коддолот; `scope_range` / `scope_index_range` бул scope үчүн ачык-жабык аралыкты берет, ал эми `u64::MAX` жогорку чеги `[0x05]` болот.
- `encode_memcmp` / `decode_memcmp`: TiKV эсинде салыштырууга боло турган саптар; ар бир 8 байттык топтом нөл менен толтурулуп, `0xFF - толтурулган байттардын саны` белгиси жазылат.

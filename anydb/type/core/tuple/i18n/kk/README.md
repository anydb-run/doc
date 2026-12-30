# anydb_tuple

PostgreSQL мәндері мен TiKV 9 сақтау форматы (жол форматы v2, Comparable Datum, `VectorFloat32` және салыстырмалы логикалық кілт) арасындағы кодтау/декодтау қабаты.

Жергілікті орындау қозғалтқышы, TiKV жол сақтау жүйесі және Coprocessor DAG бәрі осы қабатты ортақ пайдаланады, жазу мен оқудың байт деңгейіндегі үйлесімділігін қамтамасыз етеді. Кілт әрқашан салыстырмалы логикалық кілт болып қалады; `x{keyspace}` алдыңғы бөлігі тек `kv/tikv` арқылы қосылады немесе алынады.

## Пайдалану

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Жол мәндері тығыз v2 пайдалы жүктемесін қолданады; NULL бағана тек бағана ID-сын жазбаға алады.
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

  // Қашықтық ядросы f32 арқылы жинақтайды, TiKV-мен сәйкес.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: таңба биті теріске айналдырылады; плавлық NaN оң шексіздіктен жоғары реттеу үшін нормализацияланады.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Интерфейстер

### Жол форматы v2

- `RowColumn`: бағана ID-сі және тығыз пайдалы жүктеме; `None` NULL-ді білдіреді.
- `encode_row`: кіші жолдар `u8`/`u16_le` қолданады; бағана ID-сі 255-тен асса немесе пайдалы жүктеме 65535 байттан асса, үлкен жол форматына `u32_le` автоматты түрде ауысады.
- `encode_row_with_checksum_stream`: нормализацияланған бағана мәндерін бағана ID-сі бойынша өсіп келе жатқан ретпен ағындық CRC32-ге жазады, 5 немесе 9 байтты аяқ қосады, бүкіл процесте аралық буферді бөлмейді.
- `RowV2`: талдаудан кейін бағана ID-сі бойынша бинарлы іздеу жүргізіледі; `get` және `is_null` басқа бағаналарды десериализацияламайды. `verify_checksum_stream` ағындық түрде тексеру қосындысын қайта есептейді және оны аяқтағы тексеру қосындысымен салыстырады.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: сәйкесінше салыстыруға қабілетті кілт кодтау мен тығыз мән кодтауын түзеді; `encode_key_li` бірнеше мәнді үздіксіз кодтай алады.
- Салыстыруға қабілетті кілт кодтау алдымен `-0.0`-ді `+0.0`-ға нормализациялайды, содан кейін барлық `NaN`-дерді (теріс NaN қоса) стандартты оң `NaN`-ға нормализациялайды, соңында таңба битін теріске айналдырады; сондықтан `NaN` оң шексіздіктен үлкен және өзіне тең. Мән кодтау `-0.0` таңбасы мен бастапқы NaN пайдалы жүктемесін сақтайды, TiKV-мен байт деңгейіндегі сәйкестікті қамтамасыз етеді.
- `COMPACT_BYTES`-тегі ұзындық TiKV-дің таңбалы zig-zag өзгермелі ұзындықтағы бүтін санын қолданады, таңбасыз өзгермелі ұзындықтағы бүтін сан емес.

### Векторлар

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` өлшемсіздігінен кейін үздіксіз `f32_le` мәндерінен құралады; бос вектор `[0, 0, 0, 0]`.
- Құрастыру мен декодтау кезінде `NaN` және оң/теріс шексіздіктер қатаң түрде қабылданбайды.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV-мен сәйкес, `f32` арқылы жинақтайды.
- `l2_norm`: pgvector-мен сәйкес, `f64` арқылы жинақтайды.
- `cosine_distance`: нөлдік вектор үшін `NaN` қайтарады.

### Логикалық кілттер

- `encode_i64` / `decode_i64`: үлкен соқ бүтін сандар, ең қуатты таңба биті теріске айналдырылған.
- Жол кілті: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Индекс кілті: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, кодтау `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; ұзындығы 9 байт немесе одан қысқа болғанда, TiKV оны ескі кодтау дұрыс оқымас, сондықтан тым қысқа тізектер қабылданбайды.
- `encode_memcmp` / `decode_memcmp`: TiKV жадыда салыстыруға қабілетті жолдар, 8 байттық блоктарға бөлінеді, жетіспеген бөлігі нөлмен толтырылады, содан кейін `0xFF - pad_bytes` белгісі қосылады.

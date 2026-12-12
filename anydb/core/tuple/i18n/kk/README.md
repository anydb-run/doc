# anydb_tuple

PostgreSQL мәндері мен TiKV 9 сақтау форматы арасындағы кодтау-декодтау қабаты: Row Format v2, салыстыруға болатын Datum, `VectorFloat32` және салыстырмалы логикалық кілттер.

Жергілікті орындау қозғалтқышы, TiKV жол сақтау және Coprocessor DAG осы қабатын ортақ пайдаланады, жазу мен оқудың байт сайын дәл сәйкестігін қамтамасыз етеді. Кілттердің бәрі салыстырмалы логикалық кілт болып табылады, `x{keyspace}` префиксін тек `kv/tikv` енгізеді немесе алып тастайды.

## Пайдалану

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Жол мәндері ықшамдалған v2 жүктемесін пайдаланады, NULL бағаны тек баған ID-сін жазып алады.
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

  // Қашықтық ядросы TiKV сияқты f32 арқылы қосып есептейді.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Салыстыруға болатын Datum: таңба биті аударылады, жүздік-нүктелі NaN біртектіленгеннен кейін оң шексіздіктен жоғары орналасады.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Интерфейстер

### Жол форматы v2

- `RowColumn`: бір бағанның ID-і мен ықшамдалған жүктемесі, `None` NULL мәнін білдіреді.
- `encode_row`: кіші жолдарда `u8`/`u16_le` қолданылады, баған ID-і 255-тен немесе жүктеме 65535 байттан асса автоматты түрде үлкен жол форматындағы `u32_le`-ге ауысады.
- `encode_row_with_checksum_stream`: бағандарды ID-і бойынша өсу ретімен реттіленген баған мәндерін ағынды CRC32-ге жазады, соңына 5 немесе 9 байттық соңғы бөлікті қосады; барлық процессте уақытша буфер бөлінбейді.
- `RowV2`: жіктелгеннен кейін баған ID-і бойынша екілік іздеу жүргізеді, `get` пен `is_null` басқа бағандарды десериалдамайды; `verify_checksum_stream` ағынды түрде қайта есептеп, соңғы бөлікпен салыстырады.

### Салыстыруға болатын Datum

- `KeyDatum`:
- `encode_key` / `encode_value`：сәйкесінше салыстыруға болатын кілт кодтауы мен ықшам мән кодтауын жасайды; `encode_key_li` бірнеше мәнді бірізді кодтайды。
- Салыстыруға болатын кілт кодтауы алдымен `-0.0` мәнін `+0.0` мәніне бірізді етеді, содан кейін барлық `NaN` мәндерін (теріс NaN-ді қоса алғанда) оң стандартты `NaN` мәніне бірізді етіп, ақырында таңба битін аударып шығады; сондықтан `NaN` оң шексіздіктен үлкен әрі өзіне тең болады. Мән кодтауы `-0.0` таңбасын және бастапқы NaN пайдалы жүгін сақтайды, бұл TiKV-тің байт сайын сәйкестігімен дәлме-дәл келеді。
- `COMPACT_BYTES` ұзындығында TiKV-тің таңбалы zig-zag varint форматы қолданылады, таңбасыз varint емес。

### Векторлар

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` өлшеміне бірізді `f32_le` мәндері қосылады, бос вектор `[0, 0, 0, 0]` болады。
- Құру және декодтау кезінде `NaN` мен оң және теріс шексіздіктер қатаң түрде қабылданбайды。
- `l1_distance`、`l2_distance`、`inner_product`、`negative_inner_product`: TiKV тәртібімен `f32` арқылы қосылады。
- `l2_norm`: pgvector тәртібімен `f64` арқылы қосылады。
- `cosine_distance`: нөлдік вектор үшін `NaN` қайтарылады。

### Логикалық кілттер

- `encode_i64` / `decode_i64`: ең жоғарғы таңба биті аударылған big-endian бүтін сан。
- Жол кілті: `b't' || encode_i64(table_id) || b"_r" || handle`。
- Индекс кілті: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || бағана мәндері || [handle]`。
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(ұзындық) | handle`; ұзындығы 9 байттан аспаса, TiKV оны ескі кодтау деп қате оқиды, сондықтан тым қысқа handle қабылданбайды。
- `encode_scope_datum`: Mode A режиміндегі `_scope_id` `[0x04, u64_be(scope_id)]` түрінде кодталады; `scope_range` / `scope_index_range` осы scope үшін жартылай ашық аралықты көрсетеді, `u64::MAX` жоғарғы шегі `[0x05]` болады。
- `encode_memcmp` / `decode_memcmp`: TiKV жадыда салыстыруға болатын жолдар, әр 8 байт бір топқа бөлініп, нөлдермен толықтырылады және `0xFF - толықтыру байттарының саны` белгісі жазылады。

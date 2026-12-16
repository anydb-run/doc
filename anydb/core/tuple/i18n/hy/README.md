# anydb_tuple

PostgreSQL-ի արժեքների և TiKV 9-ի պահպանման ձևաչափի միջև կոդավորման/վերծանման շերտը՝ Row Format v2, համեմատելի Datum, `VectorFloat32` և հարաբերական տրամաբանական բանալիներ։

Տեղային կատարման շարժիչը, TiKV-ի տողային պահպանումը և Coprocessor DAG-ը բոլորն էլ կիսում են այս շերտը՝ երաշխավորելով գրումների և կարդումների միջև բայթ առ բայթ համահունչություն։ Բանալիները միշտ հարաբերական տրամաբանական բանալիներ են. `x{keyspace}` նախածանցը ներարկվում կամ հեռացվում է միայն `kv/tikv`-ի կողմից։

## Օգտագործում

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Տողերի արժեքներն օգտագործում են կոմպակտ v2 բեռնվածքներ. NULL սյունակներում գրանցվում է միայն սյունակի ID-ն։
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

  // Հեռավորության միջուկները կուտակվում են f32-ով, ինչպես TiKV-ում։
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Համեմատելի Datum. Նշանի բիթը շրջվում է. լողացող կետով NaN-ը նորմալացվում է այնպես, որ դասավորվի դրական անվերջության վերևում։
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Միջերեսներ

### Row Format v2

- `RowColumn`՝ սյունակի ID-ն և կոմպակտ բեռնվածքը. `None`-ը նշանակում է NULL։
- `encode_row`՝ փոքր տողերն օգտագործում են `u8`/`u16_le`. Երբ սյունակի ID-ն գերազանցում է 255-ը կամ բեռնվածքը՝ 65535 բայթը, այն ավտոմատ անցնում է մեծ տողերի `u32_le`-ին։
- `encode_row_with_checksum_stream`՝ նորմալացվ
- `RowV2`: վերլուծումից հետո կատարում է բինար որոնում՝ ըստ սյունակի ID-ի. `get`-ը և `is_null`-ը չեն դեզերիալացնում մյուս սյունակները։ `verify_checksum_stream`-ը հոսքային եղանակով կրկին հաշվարկում է ստուգային գումարը և համեմատում այն վերջամասի հետ։

### Համեմատելի արժեք

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`։
- `encode_key` / `encode_value`: համապատասխանաբար ստեղծում են համեմատելի բանալու և կոմպակտ արժեքի կոդավորումներ. `encode_key_li`-ն հաջորդաբար կոդավորում է մի քանի արժեք։
- Համեմատելի բանալիների կոդավորումը սկզբում `-0.0`-ն նորմալացնում է `+0.0`-ի, այնուհետև բոլոր `NaN`-երը (ներառյալ բացասական NaN-ը) նորմալացնում է կանոնական դրական `NaN`-ի և վերջում շրջում է նշանի բիթը. այսպիսով `NaN`-ը համեմատության մեջ մեծ է դրական անվերջությունից և հավասար է ինքն իրեն։ Արժեքների կոդավորումը պահպանում է `-0.0`-ի նշանը և NaN-ի սկզբնական բովանդակությունը՝ ապահովելով բայթ առ բայթ համապատասխանություն TiKV-ի հետ։
- `COMPACT_BYTES`-ում երկարությունը օգտագործում է TiKV-ի նշանավորված zig-zag varint-ը, ոչ թե չնշանավորված varint։

### Վեկտորներ

- `VectorFloat32` / `VectorFloat32Ref`․ `u32_le` չափս, որին հաջորդում են շարունակական `f32_le` արժեքներ. դատարկ վեկտորը `[0, 0, 0, 0]` է։
- Կառուցումը և ապակոդավորումը խստորեն մերժում են `NaN`-ը և դրական/բացասական անվերջությունը։
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`․ կուտակումը կատարվում է `f32`-ով, ինչպես TiKV-ում։
- `l2_norm`․ կուտակումը կատարվում է `f64`-ով, ինչպես pgvector-ում։
- `cosine_distance`․ զրոյական վեկտորների համար վերադարձնում է `NaN`։

### Տրամաբանական բանալիներ

- `encode_i64` / `decode_i64`․ մեծ կարգի ամբողջ թվեր՝ ամենաբարձր նշանի բիթը շրջված։
- Շարքի բանալի․ `b't' || encode_i64(table_id) || b"_r" || handle`։
- Ինդեքսի բանալի․ `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`։
- `encode_common_handle_index_value`․ `IndexValueForClusteredIndexVersion1`՝ կոդավորված որպես `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; երբ երկարությունը 9 բայթ կամ ավելի քիչ է, TiKV-ը կարող է սխալ կարդալ այն որպես ժառանգված կոդավորում, ուստի չափազանց կարճ handle-ները մերժվում են։
- `encode_scope_datum`․ A ռեժիմում `_scope_id`-ը կոդավորվում է որպես `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range`-ը վերադարձնում է այդ scope-ի կիսաբաց միջակայքը, որի վերին սահմանը՝ `u64::MAX`, կոդավորվում է որպես `[0x05]`։
- `encode_memcmp` / `decode_memcmp`․ TiKV-ի հիշողության մեջ համեմատելի տողերը՝ խմբավորված 8-բայթանոց բլոկներով, լրացված զրոներով և դրանցից հետո `0xFF - pad_bytes` նշիչով։

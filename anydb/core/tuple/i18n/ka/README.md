# anydb_tuple

PostgreSQL-ის მნიშვნელობებსა და TiKV 9-ის შენახვის ფორმატს შორის კოდირებისა და დეკოდირების ფენა: Row Format v2, შედარებადი Datum, `VectorFloat32` და რელატიური ლოგიკური გასაღები.

ადგილობრივი შესრულების ძრავა, TiKV-ის სტრიქონული შენახვა და Coprocessor DAG ერთი და იმავე ფენას იყენებენ, რათა უზრუნველყონ ჩაწერისა და წაკითხვის ბაიტი-ბაიტი თანხვედრა. ყველა გასაღები რელატიური ლოგიკური გასაღებია; `x{keyspace}` პრეფიქსს მხოლოდ `kv/tikv` ამატებს ან აშორებს.

## გამოყენება

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // სტრიქონის მნიშვნელობები იყენებს კომპაქტურ v2 ტვირთს; NULL სვეტებში მხოლოდ სვეტის ID იწერება.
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

  // დისტანციის ბირთვები TiKV-ის მსგავსად f32-ით იკრება.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // შედარებადი Datum: ნიშნის ბიტის შეცვლა; მცირე ნისბურთის NaN-ის ნორმალიზების შემდეგ იგი დადებით უსასრულობას აღემატება.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ინტერფეისი

### სტრიქონის ფორმატი v2

- `RowColumn`: სვეტის ID და კომპაქტური ტვირთი; `None` ნიშნავს NULL-ს.
- `encode_row`: პატარა სტრიქონებისთვის გამოიყენება `u8`/`u16_le`; როდესაც სვეტის ID 255-ს აღემატება ან ტვირთი 65535 ბაიტს, ავტომატურად გადადის დიდ სტრიქონებზე `u32_le`-ით.
- `encode_row_with_checksum_stream`: ნორმალიზებულ სვეტის მნიშვნელობებს სვეტის ID-ის ზრდადული თანმიმდევრობით წერს ნაკადურ CRC32-ში, შემდეგ კი ამატებს 5 ან 9 ბაიტიანი ბოლო ნაწილს; შუალედური ბუფერები საერთოდ არ გამოიყოფა.
- `RowV2`: დეკოდირების შემდეგ სვეტის ID-ის მიხედვით ატარებს ბინარულ ძიებას; `get` და `is_null` სხვა სვეტებს არ დეკოდირებს; `verify_checksum_stream` ნაკადურად ხელახლა გამოითვლის და ბოლო ნაწილს ადარებს.

### შედარებადი Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: შესაბამისად ქმნის შედარებადი გასაღების კოდსა და კომპაქტური მნიშვნელობის კოდს; `encode_key_li` რამდენიმე მნიშვნელობას ზედიზედ აკოდირებს.
- შედარებადი გასაღების კოდირება ჯერ `-0.0`-ს `+0.0`-ად ნორმალიზებს, შემდეგ ყველა `NaN`-ს (მინუს NaN-საც) დადებით სტანდარტულ `NaN`-ად აქცევს და ბოლოს ნიშნის ბიტს იცვლის; ამიტომ `NaN` დადებით უსასრულობაზე მეტია და საკუთარ თავს უტოლდება. მნიშვნელობის კოდირება ინარჩუნებს `-0.0`-ის ნიშანსა და NaN-ის საწყის ტვირთს, რაც TiKV-თან ბაიტი-ბაიტი თანხვედრას უზრუნველყოფს.
- `COMPACT_BYTES`-ის სიგრძე იყენებს TiKV-ის ნიშანგანიერებულ zig-zag varint-ს და არა უნიშნო varint-ს.

### ვექტორები

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` განზომილება და თანმიმდევრული `f32_le`-ები; ცარიელი ვექტორია `[0, 0, 0, 0]`.
- შექმნისა და დეკოდირებისას `NaN` და დადებითი/მინუსი უსასრულობა მკაცრად უარყოფილია.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV-ის მსგავსად `f32`-ით იკრება.
- `l2_norm`: pgvector-ის მსგავსად `f64`-ით იკრება.
- `cosine_distance`: ნულოვანი ვექტორისთვის უბრუნებს `NaN`-ს.

### ლოგიკური გასაღებები

- `encode_i64` / `decode_i64`: უმაღლესი ნიშნის ბიტით შეცვლილი big-endian მთელი რიცხვი.
- სტრიქონის გასაღები: `b't' || encode_i64(table_id) || b"_r" || handle`.
- ინდექსის გასაღები: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || სვეტის მნიშვნელობები || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(სიგრძე) | handle`; თუ სიგრძე 9 ბაიტს არ აღემატება, TiKV შეიძლება ძველ კოდირებად აიღოს, ამიტომ ზედმეტად მოკლე handle უარყოფილია.
- `encode_scope_datum`: Mode A-ის `_scope_id` კოდირდება როგორც `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` ანიჭებს ამ scope-ის ნახევრად ღია ინტერვალს, ხოლო `u64::MAX`-ის ზედა საზღვარია `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV-ის მეხსიერებაში შესადარებელი სტრიქონები; თითოეული 8-ბაიტიანი ჯგუფი ივსება ნულებით და ემატება მარკერი `0xFF - შევსების ბაიტების რაოდენობა`.

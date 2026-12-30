# anydb_tuple

Çîna kodkirin/veçirandinê di navbera nirxên PostgreSQL û forma depokirina TiKV 9 (forma rêzê v2, Comparable Datum, `VectorFloat32` û mifteyên mentiqî yên nisbî) de.

Motora cihî ya pêkanînê, depokirina rêzan a TiKV û Coprocessor DAG hemû vê çînê parve dikin, bi vî awayî yekgirtina asta baytî di nivîsandin û xwendinê de tê garantîkirin. Mifte her tim mifteyên mentiqî yên nisbî ne; pêşgirê `x{keyspace}` tenê ji aliyê `kv/tikv` ve tê zêdekirin an rakirin.

## Bikaranîn

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Nirxên rêzan barê kêşanê yê kompakt ê v2 bi kar tînin; ji bo stûnên NULL tenê ID-ya stûnê tê tomarkirin.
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

  // Dûrahî bi f32 tê komkirin, bi TiKV re yekgirtî ye.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: nîşana sînyalê tê berevajîkirin; NaN-ên flotîng-point bi awayekî standardkirî li jor bêdawîya erênî tên rêzkirin.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Navrûyî

### Forma Rêzê v2

- `RowColumn`: ID-ya stûnê û barê kêşanê yê kompakt; `None` NULL nîşan dide.
- `encode_row`: ji bo rêzên biçûk `u8`/`u16_le` bi kar tîne; dema ku ID-ya stûnê ji 255 zêdetir an jî barê kêşanê ji 65535 baytî mezintir be, bi xweber derbasî forma rêzên mezin a `u32_le` dibe.
- `encode_row_with_checksum_stream`: nirxên stûnan ên standardkirî li gorî rêza bilindbûna ID-ya stûnan dişîne CRC32-ya herikbar, paşê 5 an 9 baytên dawiyê lê zêde dike; di tevahiya pêvajoyê de bûfereke navîn nayê veqetandin.
- `RowV2`: piştî şîrovekirinê li gorî ID-ya stûnan lêgerîna du-parçeyî dike; `get` û `is_null` stûnên din venaxwînin. `verify_checksum_stream` kontrola kontrolê bi awayekî herikbar ji nû ve hesab dike û wê bi kontrola kontrolê ya dawiyê re berawird dike.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: bi rêzê kodên mifteyên berawirdbar û kodên nirxên kompakt çêdikin; `encode_key_li` dikare gelek nirxan bi berdewamî bike kod.
- Koda mifteyên berawirdbar pêşî `-0.0` li `+0.0` standard dike, paşê hemû `NaN`-an (tevî NaN-ên neyînî) li `NaN`-a erênî ya standard dike, û di dawiyê de nîşana sînyalê berevajî dike; ji ber vê yekê `NaN` ji bêdawîya erênî mezintir e û bi xwe re wekhev e. Koda nirxan nîşana `-0.0` û barê kêşanê yê orîjînal ê NaN diparêze, da ku bi TiKV re di asta baytî de yekgirtî bimîne.
- Dirêjahî di `COMPACT_BYTES` de hejmarên tam ên guhêrbar ên nîşandayî yên TiKV bi kar tînin, ne hejmarên tam ên guhêrbar ên bênîşan.

### Vektor

- `VectorFloat32` / `VectorFloat32Ref`: ji pîvana `u32_le` û paşê nirxên `f32_le` yên li pey hev pêk tê; vektora vala `[0, 0, 0, 0]` e.
- Di avakirin û veçirandînê de `NaN` û bêdawîyên erênî/neyînî bi tundî tên redkirin.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: bi TiKV re yekgirtî ne û bi `f32` tên komkirin.
- `l2_norm`: bi pgvector re yekgirtî ye û bi `f64` tê komkirin.
- `cosine_distance`: ji bo vektora sifirê `NaN` vedigere.

### Mifteyên Mantîkî

- `encode_i64` / `decode_i64`: hejmarên tam ên big-endian in û nîşana sînyalê ya herî bilind tê berevajîkirin.
- Mifteya rêzê: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Mifteyên indeksê: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1` e, ku wekî `tail_len | 125 | 1 | 127 | u16_be(length) | handle` tê kodkirin; dema ku dirêjahî 9 bayt an kêmtir be, TiKV dibe ku wê bi şaşî wekî koda kevn bixwîne, ji ber vê yekê handle-ên pir kurt tên redkirin.
- `encode_memcmp` / `decode_memcmp`: ji bo rêzikên berawirdbar ên bîra TiKV, bi blokkên 8 baytî tên parvekirin; beşên kurt bi sifiran tên tijekirin, paşê nîşana `0xFF - pad_bytes` tê zêdekirin.

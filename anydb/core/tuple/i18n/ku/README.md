# anydb_tuple

Çîna kodkirin û vekodkirinê di navbera nirxên PostgreSQL û forma depokirina TiKV 9 de: Row Format v2, Datumên berawirdkirinê, `VectorFloat32` û mifteyên menteqî yên nisbî.

Motora pêkanîna herêmî, depokirina rêzan a TiKV û DAG-a Coprocessor hemû vê çînê parve dikin, da ku nivîsandin û xwendin byte bi byte wekhev bin. Mifte her tim mifteyên menteqî yên nisbî ne; pêşgirê `x{keyspace}` tenê ji aliyê `kv/tikv` ve tê deştan an jêbirin.

## Bikaranîn

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Nirxên rêzan barê kompakt a v2 bi kar tînin; ji bo stûnên NULL tenê ID-ya stûnê tê tomarkirin.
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

  // Dûrahiya navendê li gorî TiKV bi f32 tê komkirin.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datumên berawirdkirinê: bitê nîşanê tê berevajîkirin; NaN-ên flotîngê piştî normalîzekirinê jorê bêdawîya erênî tên danîn.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Navendên ragihandinê

### Forma rêzê v2

- `RowColumn`: ID-ya stûnê û barê kompakt ji bo yek stûnê; `None` tê wateya NULL.
- `encode_row`: Ji bo rêzên biçûk `u8`/`u16_le` bi kar tîne; dema ID-ya stûnê ji 255 zêdetir be an bar ji 65535 bytean mezintir be, bi xweber derbasî forma mezin a `u32_le` dibe.
- `encode_row_with_checksum_stream`: Nirxên stûnan ên normalîzekirî li gorî rêza bilindbûna ID-ya stûnan di CRC32-ya herikbar de dinivîse; 5 an 9 byteyên dawiyê lê zêde dike; di tevahiya pêvajoyê de bûferên navîn nayên veqetandin.
- `RowV2`: Piştî vekodandinê li gorî ID-ya stûnan bi lêgerîna nîvparçeyî dixebite; `get` û `is_null` stûnên din desekod nakin; `verify_checksum_stream` checksumê ji nû ve bi awayê herikbar hesab dike û bi dawiyê re berawird dike.

### Datumên berawirdkirinê

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: Bi rêzê koda mifteyê ya berawirdkirinê û koda nirxê ya kompakt çêdikin; `encode_key_li` gelek nirxan bi awayê berdewam kod dike.
- Koda mifteyê ya berawirdkirinê pêşî `-0.0` dibe `+0.0`, paşê hemû `NaN` (tevî NaN-ên neyînî) dibe `NaN`-a standard a erênî û di dawiyê de bitê nîşanê berevajî dike; ji ber vê yekê `NaN` ji bêdawîya erênî mezintir e û bi xwe re wekhev e. Koda nirxê nîşana `-0.0` û barê NaN-ê yê orîjînal diparêze, bi TiKV re byte bi byte wekhev e.
- Dirêjahiya `COMPACT_BYTES` varint-a zig-zag a nîşandayî ya TiKV bi kar tîne, ne varint-a bênîşan.

### Vektor

- `VectorFloat32` / `VectorFloat32Ref`: Pîvana `u32_le` bi `f32_le`-yên berdewam; vektora vala `[0, 0, 0, 0]` e.
- Avakirin û vekodandin `NaN` û bêdawîyên erênî û neyînî bi tundî red dikin.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: Li gorî TiKV bi `f32` tên komkirin.
- `l2_norm`: Li gorî pgvector bi `f64` tê komkirin.
- `cosine_distance`: Ji bo vektora sifirê `NaN` vedigere.

### Mifteyên menteqî

- `encode_i64` / `decode_i64`: Hejmareke tam a big-endian ku bitê nîşanê yê herî bilind tê berevajîkirin.
- Mifteya rêzê: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Mifteya indeksê: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || nirxên stûnan || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(dirêjahî) | handle`; dema dirêjahî ji 9 bytean zêdetir nebe, TiKV wê bi xeletî wekî koda kevn bixwîne, ji ber vê yekê handle-ên pir kurt tên redkirin.
- `encode_scope_datum`: Di Mode A de `_scope_id` wekî `[0x04, u64_be(scope_id)]` tê kodkirin; `scope_range` / `scope_index_range` navbera nîv-vekirî ya wê scopeê diyar dikin, sînorê jorîn ê `u64::MAX` jî `[0x05]` e.
- `encode_memcmp` / `decode_memcmp`: Zincîreyên karakterên berawirdkirinê di bîra TiKV de; her komeke 8 byteyan bi sifiran tê temamkirin û nîşana `0xFF - hejmara byteyên temamker` tê nivîsîn.

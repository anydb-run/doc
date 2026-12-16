# anydb_tuple

Çîna kodkirin/vekodkirinê di navbera nirxên PostgreSQL û forma depokirina TiKV 9 de: Forma Rêzê v2, Datum-a berawirdbar, `VectorFloat32` û mifteyên mentiqî yên nisbî.

Motora cihî ya pêkanînê, depokirina rêzan a TiKV û Coprocessor DAG hemû vê çînê parve dikin; ev yek lihevhatina byte-bi-byte di navbera nivîsandin û xwendinan de garantî dike. Mifte her tim mifteyên mentiqî yên nisbî ne; pêşêka `x{keyspace}` tenê ji aliyê `kv/tikv` ve tê zêdekirin an jêbirin.

## Bikaranîn

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Nirxên rêzê barên v2 yên kompakt bi kar tînin; stûnên NULL tenê nasnameya stûnê tomar dikin.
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

  // Kernelên dûrahiyê di f32 de tên komkirin, wekî di TiKV de.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum-a berawirdbar: bitê nîşanê tê berevajîkirin; NaN-a hejmarên xwedî nokta-veqetandî tê normalîzekirin da ku ji bêdawîya erênî jorîn rêz bibe.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Navrûyî

### Forma Rêzê v2

- `RowColumn`: nasnameya stûnê û bara wê ya kompakt; `None` NULL nîşan dide.
- `encode_row`: rêzên biçûk `u8`/`u16_le` bi kar tînin; dema ku nasnameya stûnê ji 255an zêdetir an jî bar ji 65535 bytean mezintir be, bi awayekî xweber derbasî `u32_le` ya rêzên mezin dibe.
- `encode_row_with_checksum_stream`: nirxên stûnê yên normalîzekirî li gorî rêza bilindbûna nasnameyên stûnan dikeve nav CRC32-ya herikbar, trîleyeke 5-byte an 9-byte lê zêde dike û di tevahiya pêvajoyê de tu bafereke navîn veqetîne nake.
- `RowV2`: piştî şîrovekirinê, li gorî nasnameya stûnê lêgerîna binary pêk tîne; `get` û `is_null` stûnên din desekod nakin. `verify_checksum_stream` checksumê bi awayekî herikbar ji nû ve hesab dike û wê bi trîleyê re berawird dike.

### Datum-a Berawirdbar

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: bi rêzê kodkirina mifteya berawirdbar û kodkirina nirxê kompakt çêdikin; `encode_key_li` çend nirxan li pey hev kod dike.
- Kodkirina mifteya berawazkirî pêşî `-0.0` normalîze dike wek `+0.0`, paşê hemû `NaN`-an (tevî NaN-a neyînî) normalîze dike wek `NaN`-a erênî ya kanonîk, û di dawiyê de bîta nîşanê dipêçîne; ji ber vê yekê `NaN` ji bêdawîya erênî mezintir û bi xwe re wekhev tê berawazkirin. Kodkirina nirxan nîşana `-0.0` û barê orîjînal ê NaN diparêze, û lihevhatina byte-bi-byte bi TiKV re misoger dike.
- Dirêjahî di `COMPACT_BYTES` de varint-a zig-zag a nîşandayî ya TiKV bi kar tîne, ne varint-a bênîşan.

### Vektor

- `VectorFloat32` / `VectorFloat32Ref`: pîvana `u32_le` pêşî tê, paşê nirxên `f32_le` yên li pey hev tên; vektoreke vala `[0, 0, 0, 0]` e.
- Avakirin û dekodkirin `NaN` û bêdawîya erênî/neyînî bi tundî red dikin.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: di `f32` de kom dikin, wek di TiKV de.
- `l2_norm`: di `f64` de kom dike, wek di pgvector de.
- `cosine_distance`: ji bo vektorên sifirî `NaN` vedigerîne.

### Mifteyên Mantîkî

- `encode_i64` / `decode_i64`: hejmarên tam ên big-endian, bi bîta nîşanê ya herî bilind hatî pêçandin.
- Mifteya rêzê: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Mifteya indeksê: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, bi vî awayî tê kodkirin: `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; dema dirêjahî 9 byte an kêmtir be, TiKV dibe ku wê bi şaşî wek kodkirina kevn bixwîne, ji ber vê yekê handle-ên pir kurt tên redkirin.
- `encode_scope_datum`: di Mod A de, `_scope_id` wek `[0x04, u64_be(scope_id)]` tê kodkirin; `scope_range` / `scope_index_range` navbera nîv-vekirî ya wê scopeê dide, ku sînorê jorîn ê wê `u64::MAX` e û wek `[0x05]` tê kodkirin.
- `encode_memcmp` / `decode_memcmp`: rêzikên berawazkirî yên di bîra TiKV de, di blokkên 8-byte de hatine komkirin, bi sifirê hatine tijekirin, û pişt wan nîşaneyeke `0xFF - pad_bytes` tê.

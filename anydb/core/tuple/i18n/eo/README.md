# anydb_tuple

La tavolo de kodado/malkodado inter la valoroj de PostgreSQL kaj la stokformato de TiKV 9 (v2-linia formato, Komparebla Datumo, `VectorFloat32` kaj relativaj logikaj ŝlosiloj).

La loka plenuma motoro, la linistoko de TiKV kaj la Coprocessor DAG ĉiuj dividas ĉi tiun tavolon, garantante bajtan kongruecon inter skribo kaj legado. La ŝlosiloj ĉiam estas relativaj logikaj ŝlosiloj; la prefikso `x{keyspace}` estas enmetata aŭ forigata nur de `kv/tikv`.

## Uzo

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Liniaj valoroj uzas kompaktan v2-pezaĵon; por NULL-kolonoj oni registras nur la kolumnan ID-on.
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

  // La distanco estas sumigata per f32, same kiel en TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Komparebla Datumo: la signobito estas inversigita; nanaj nombroj estas normaligitaj por stari en la ordo super pozitiva senfineco.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfacoj

### Vicoformo v2

- `RowColumn`: la ID de la kolumno kaj ĝia kompakta pezaĵo; `None` signifas NULL.
- `encode_row`: por malgrandaj linioj oni uzas `u8`/`u16_le`; kiam la kolumna ID superas 255 aŭ la pezaĵo superas 65535 bajtojn, oni aŭtomate ŝanĝas al la granda linia formato `u32_le`.
- `encode_row_with_checksum_stream`: la normaligitajn kolumnajn valorojn oni skribas laŭ kreskanta kolumna ID en fluantan CRC32, poste aldonas 5 aŭ 9 bajtojn da fino, sen ajna intera bufero dum la tuta procezo.
- `RowV2`: post parsado oni faras duonan serĉon laŭ la kolumna ID; `get` kaj `is_null` ne malkodas aliajn kolumnojn. `verify_checksum_stream` rekalkulas la kontrolsumon laŭflue kaj komparas ĝin kun la kontrolsumo ĉe la fino.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: ili respektive generas kompareblan ŝlosilkodon kaj kompaktan valorokodon; `encode_key_li` povas sinsekve kodi plurajn valorojn.
- La komparebla ŝlosilkodo unue normaligas `-0.0` al `+0.0`, poste normaligas ĉiujn `NaN`-ojn (inkluzive de negativaj NaN) al la norma pozitiva `NaN`, kaj fine invertas la signobiton; tial `NaN` estas pli granda ol pozitiva senfineco kaj egala al si mem. La valorokodo konservas la signon de `-0.0` kaj la originan NaN utilŝarĝon, certigante baitan kongruecon kun TiKV.
- La longo en `COMPACT_BYTES` uzas la signitan zig-zagan vari-longan entieron de TiKV, ne la sensignan vari-longan entieron.

### Vektoroj

- `VectorFloat32` / `VectorFloat32Ref`: Konsistas el dimensio `u32_le` sekvata de sinsekvaj `f32_le`-valoroj; nula vektoro estas `[0, 0, 0, 0]`.
- Dum konstruado kaj malkodado, `NaN` kaj pozitiva aŭ negativa senfineco estas strikte rifuzataj.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: Kongruas kun TiKV kaj uzas `f32` por akumulado.
- `l2_norm`: Kongruas kun pgvector kaj uzas `f64` por akumulado.
- `cosine_distance`: Por nula vektoro, returnas `NaN`.

### Logikaj Ŝlosiloj

- `encode_i64` / `decode_i64`: Uzas grandfinan entieron, kies plej signifa signobito estas invertita.
- Vicŝlosilo: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksa ŝlosilo: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodita kiel `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; kiam la longo estas 9 baitoj aŭ malpli, TiKV povas erare interpreti ĝin kiel malnovan kodadon, do tro mallongaj teniloj estas rifuzataj.
- `encode_memcmp` / `decode_memcmp`: Por kompareblaj memoraĵaj ĉenoj de TiKV, la datumoj estas dividitaj en 8-baitajn blokojn, plenigitaj per nuloj se necesas, kaj poste sekvataj de la marko `0xFF - pad_bytes`.

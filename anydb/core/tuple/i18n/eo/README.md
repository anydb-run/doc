# anydb_tuple

Kodiga-malkodiga tavolo inter PostgreSQL-valoroj kaj la TiKV-9-stokada formato: Row Format v2, kompareblaj Datum-oj, `VectorFloat32` kaj relativaj logikaj ŝlosiloj.

La loka plenuma motoro, la TiKV-linia stokado kaj la Coprocessor DAG kune uzas ĉi tiun tavolon por garantii bajton-post-bajto kongruecon inter skribo kaj legado. Ĉiuj ŝlosiloj estas relativaj logikaj ŝlosiloj; la antaŭmetaĵon `x{keyspace}` enigas aŭ forigas nur `kv/tikv`.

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

  // La distancka kerno sumas per f32 laŭ TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Kompareblaj Datum-oj: la signobito estas invertita, kaj post normaligo flosnombraj NaN-oj estas metitaj super pozitiva senfineco.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfacoj

### Linia formato v2

- `RowColumn`: kolumna ID kaj kompakta pezaĵo de unu kolumno; `None` indikas NULL.
- `encode_row`: por malgrandaj linioj ĝi uzas `u8`/`u16_le`; kiam la kolumna ID superas 255 aŭ la pezaĵo superas 65535 bajtojn, ĝi aŭtomate ŝanĝas al granda linio per `u32_le`.
- `encode_row_with_checksum_stream`: laŭ kreskanta ordo de kolumnaj ID-oj ĝi skribas normaligitajn kolumnajn valorojn en fluantan CRC32, aldonas 5- aŭ 9-bajtan finon, kaj dum la tuta procezo ne asignas interan bufron.
- `RowV2`: post parsado ĝi faras duonan serĉon laŭ kolumnaj ID-oj; `get` kaj `is_null` ne malkodigas aliajn kolumnojn; `verify_checksum_stream` ree kalkulas la sumon laŭflue kaj komparas ĝin kun la fino.

### Kompareblaj Datum-oj

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: respektive generas kompareblan ŝlosilan kodon kaj kompaktan valoran kodon; `encode_key_li` sinsekve kodas plurajn valorojn.
- La komparebla ŝlosila kodo unue normaligas `-0.0` al `+0.0`, poste normaligas ĉiujn `NaN`-ojn (inkluzive de negativaj `NaN`-oj) al la pozitiva norma `NaN`, kaj fine invertas la signobiton; tial `NaN` estas pli granda ol pozitiva senfineco kaj egalas al si mem. La valora kodo konservas la signon de `-0.0` kaj la originan pezaĵon de NaN, kongrante bajton post bajto kun TiKV.
- La longo de `COMPACT_BYTES` uzas la signitan zig-zag-varint de TiKV, ne la sensignitan varint.

### Vektoroj

- `VectorFloat32` / `VectorFloat32Ref`: dimensio de `u32_le` sekvita de kontinua `f32_le`; malplena vektoro estas `[0, 0, 0, 0]`.
- Konstruo kaj malkodado strikte rifuzas `NaN` kaj pozitiva/negativa senfinecon.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: sumiĝas per `f32` laŭ TiKV.
- `l2_norm`: sumiĝas per `f64` laŭ pgvector.
- `cosine_distance`: nula vektoro redonas `NaN`.

### Logikaj ŝlosiloj

- `encode_i64` / `decode_i64`: grandendaj entjeroj kun inversigita plejalta signobito.
- Vica ŝlosilo: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksa ŝlosilo: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || kolumnvaloro || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(longo) | handle`; kiam la longo ne superas 9 bajtojn, TiKV erare interpretas ĝin kiel malnovan kodadon, do tro mallonga handle estas rifuzata.
- `encode_scope_datum`: en Reĝimo A, `_scope_id` estas kodita kiel `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` donas la duonmalferman intervalon de tiu scope; la supra limo de `u64::MAX` estas `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV memore kompareblaj ĉenoj, grupigitaj po 8 bajtoj, plenigitaj per nuloj kaj markitaj per `0xFF - nombro de plenigaj bajtoj`.

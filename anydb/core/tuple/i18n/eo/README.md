# anydb_tuple

La enkodiga/dekodiga tavolo inter PostgreSQL-valoroj kaj la TiKV-9-stokformaĵo: Vicoformo v2, komparebla Datumo, `VectorFloat32`, kaj relativaj logikaj ŝlosiloj.

La loka plenuma motoro, la TiKV-vicstoko, kaj la Coprocessor-DAG ĉiuj dividas ĉi tiun tavolon, garantante bajton-post-bajton kongruecon inter skriboj kaj legadoj. Ŝlosiloj ĉiam estas relativaj logikaj ŝlosiloj; la prefikso `x{keyspace}` estas enmetata aŭ forigata nur de `kv/tikv`.

## Uzo

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Vicvaloroj uzas kompaktajn v2-ŝarĝojn; NULL-kolonoj registras nur la kolontan identigilon.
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

  // Distanckernoj amasiĝas en f32, kiel en TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Komparebla Datumo: la signobito estas invertita; flosanta NaN estas normaligita por ordiĝi super pozitiva senfineco.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfacoj

### Vicoformo v2

- `RowColumn`: la identigilo de kolono kaj kompakta ŝarĝo; `None` indikas NULL.
- `encode_row`: malgrandaj vicoj uzas `u8`/`u16_le`; kiam kolona identigilo superas 255 aŭ ŝarĝo superas 65535 bajtojn, ĝi aŭtomate ŝanĝas al grandvicaj `u32_le`.
- `encode_row_with_checksum_stream`: skribas normaligitajn kolonvalorojn en kreskanta ordo de kolonidentigiloj en fluantan CRC32, aldonas 5-bajtan aŭ 9-bajtan postfiksilon, kaj ne asignas interan bufron tute.
- `RowV2`: post analizo, faras binaran serĉon laŭ kolona identigilo; `get` kaj `is_null` ne deserialigas aliajn kolonojn. `verify_checksum_stream` rekalkulas la kontrolsumon fluante kaj komparas ĝin kun la postfiksilo.

### Komparebla Datumo

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generas respektive kompareblan ŝlosilenkodon kaj kompaktan valorenkodon; `encode_key_li` enkodas plurajn valorojn sinsekve.
- Komparebla ŝlosila enkodado unue normaligas `-0.0` al `+0.0`, poste normaligas ĉiujn `NaN`-valorojn (inkluzive de negativa NaN) al la kanona pozitiva `NaN`, kaj fine invertas la signobiton; tiel `NaN` kompareblas kiel pli granda ol pozitiva senfineco kaj egala al si mem. Valora enkodado konservas la signon de `-0.0` kaj la originalan NaN-ŝarĝon, certigante baiton-post-baiton konsiston kun TiKV.
- La longo en `COMPACT_BYTES` uzas la signitan zig-zagan varinton de TiKV, ne sensignan varinton.

### Vektoroj

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le`-dimensio sekvata de sinsekvaj `f32_le`-valoroj; malplena vektoro estas `[0, 0, 0, 0]`.
- Konstruado kaj malkodado strikte rifuzas `NaN` kaj pozitivajn/negativajn senfinecojn.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: akumulas en `f32`, kiel en TiKV.
- `l2_norm`: akumulas en `f64`, kiel en pgvector.
- `cosine_distance`: redonas `NaN` por nulaj vektoroj.

### Logikaj Ŝlosiloj

- `encode_i64` / `decode_i64`: grand-finecaj entjeroj kun la plej signifa signobito invertita.
- Vicŝlosilo: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksa ŝlosilo: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodita kiel `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; kiam la longo estas 9 baitoj aŭ malpli, TiKV povas erare legi ĝin kiel la malnovan kodadon, do tro mallongaj teniloj estas rifuzataj.
- `encode_scope_datum`: en reĝimo A, `_scope_id` estas kodita kiel `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` donas la duonmalferman intervalon por tiu amplekso, kun supra limo de `u64::MAX` kodita kiel `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: enmemoraj kompareblaj ĉenoj de TiKV, grupigitaj en 8-baitajn blokojn, plenigitaj per nuloj, kaj sekvataj de markilo `0xFF - pad_bytes`.

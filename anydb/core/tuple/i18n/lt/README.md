# anydb_tuple

Kodavimo/dekodavimo sluoksnis tarp PostgreSQL reikšmių ir TiKV 9 saugojimo formato: eilučių formatas v2, palyginamosios Datum reikšmės, `VectorFloat32` ir santykiniai loginiai raktai.

Vietinis vykdymo variklis, TiKV eilučių saugojimo sistema ir Coprocessor DAG dalinasi šiuo sluoksniu, užtikrindami baitas po baito atitiktį tarp užrašymo ir skaitymo. Raktai visada yra santykiniai loginiai raktai; priešdėlis `x{keyspace}` įterpiamas ar pašalinamas tik `kv/tikv`.

## Naudojimas

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Eilutės reikšmėms naudojamos kompaktiškos v2 naudos apkrovos; NULL stulpeliuose įrašomas tik stulpelio ID.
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

  // Atstumo branduoliai kaupiami kaip f32, kaip ir TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Palyginamoji Datum reikšmė: ženklo bitas apverčiamas; slankiojančiosios kablelio NaN normalizuojama taip, kad būtų rizuojama aukščiau teigiamos begalybės.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Sąsajos

### Eilučių formatas v2

- `RowColumn`: stulpelio ID ir kompaktiška naudos apkrova; `None` reiškia NULL.
- `encode_row`: mažoms eilutėms naudojami `u8`/`u16_le`; kai stulpelio ID viršija 255 arba naudos apkrova – 65535 baitus, automatiškai perjungiami didelių eilučių `u32_le`.
- `encode_row_with_checksum_stream`: normalizuotas stulpelių reikšmes užrašo didėjančia stulpelių ID tvarka į srautinį CRC32, prideda 5 arba 9 baitų pabaigos žymą ir viso proceso metu neskiria jokio tarpinio buferio.
- `RowV2`: išskaidžius duomenis, atliekamas binarinis paieškos algoritmas pagal stulpelio ID; `get` ir `is_null` nedešifruoja kitų stulpelių. `verify_checksum_stream` iš naujo apskaičiuoja kontrolinę sumą srautiniu būdu ir palygina ją su pabaigos žyma.

### Palyginamoji Datum reikšmė

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: atitinkamai sugeneruoti palyginamą rakto kodavimą ir kompaktišką vertės kodavimą; `encode_key_li` koduoja kelias vertes iš eilės.
- Palyginamų raktų kodavimas pirmiausia normalizuoja `-0.0` į `+0.0`, tada visus `NaN` (įskaitant neigiamus NaN) normalizuoja į kanoninį teigiamą `NaN`, o galiausiai apverčia ženklo bitą; todėl `NaN` palyginamas kaip didesnis už teigiamą begalybę ir lygus pats sau. Reikšmių kodavimas išsaugo `-0.0` ženklą ir pradinę NaN naudingąją apkrovą, užtikrindamas baitų lygio atitikmeningumą su TiKV.
- `COMPACT_BYTES` ilgis naudoja TiKV žymėtąjį zig-zag kintamojo ilgio kodavimą, o ne nežymėtąjį kintamojo ilgio kodavimą.

### Vektoriai

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` matmuo, po kurio eina gretimos `f32_le` reikšmės; tuščias vektorius yra `[0, 0, 0, 0]`.
- Kurimas ir dekodavimas griežtai atmeta `NaN` bei teigiamą / neigiamą begalybę.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: kaupiama kaip `f32`, kaip ir TiKV.
- `l2_norm`: kaupiama kaip `f64`, kaip ir pgvector.
- `cosine_distance`: nuliniam vektoriui grąžina `NaN`.

### Loginiai raktai

- `encode_i64` / `decode_i64`: didžiojo galūnės formato sveikieji skaičiai, kurių labiausiai reikšmingas ženklo bitas yra apverstas.
- Eilutės raktas: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indekso raktas: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, koduojamas kaip `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; kai ilgis yra 9 baitai arba mažiau, TiKV gali klaidingai jį perskaityti kaip senąjį kodavimą, todėl per trumpi valdikliai atmetami.
- `encode_scope_datum`: A režime `_scope_id` koduojamas kaip `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` duoda puse atviro intervalą tam apimčiai, kurio viršutinė riba `u64::MAX` koduojama kaip `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV atmintyje esantys palyginami eilutiniai duomenys, grupuojami 8 baitų blokais, papildomi nuliais ir baigiami `0xFF - pad_bytes` žymeniu.

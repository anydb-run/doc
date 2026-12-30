# anydb_tuple

PostgreSQL reikšmių ir TiKV 9 saugojimo formato (eilučių formato v2, Comparable Datum, `VectorFloat32` bei santykinių loginių raktų) kodavimo ir dekodavimo sluoksnis.

Vietinis vykdymo variklis, TiKV eilučių saugojimas ir Coprocessor DAG dalijasi šiuo sluoksniu, taip užtikrindami baitų lygio suderinamumą rašant ir skaitant. Raktai visada yra santykiniai loginiai raktai; `x{keyspace}` priešdėlį įterpia arba pašalina tik `kv/tikv`.

## Naudojimas

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Eilutės reikšmėse naudojama kompaktiška v2 naudingoji apkrova; NULL stulpeliuose įrašomas tik stulpelio ID.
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

  // Atstumų branduolys suželiamas f32, kaip ir TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: ženkllo bitas apverčiamas; slankiojamojo kablelio NaN reikšmės normalizuojamos taip, kad būtų surūšiuotos virš teigiamos begalybės.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Sąsajos

### Eilučių formatas v2

- `RowColumn`: stulpelio ID ir kompaktiška naudingoji apkrova; `None` reiškia NULL.
- `encode_row`: mažoms eilutėms naudojami `u8`/`u16_le`; kai stulpelio ID viršija 255 arba naudingoji apkrova – 65535 baitus, automatiškai perjungiamas į didelių eilučių formatą `u32_le`.
- `encode_row_with_checksum_stream`: normalizuotos st
- `RowV2`: po skaidymo pagal stulpelių ID atliekama binarinė paieška; `get` ir `is_null` nedeserializuoja kitų stulpelių. `verify_checksum_stream` srautiniu būdu perskaičiuoja kontrolės sumą ir ją palygina su galine kontrolės suma.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: atitinkamai sukuria palyginimui tinkamą raktų kodavimą ir kompaktišką reikšmių kodavimą; `encode_key_li` leidžia nuosekliai koduoti kelias reikšmes.
- Palyginimui tinkamam raktų kodavimui pirmiausia `-0.0` normalizuojama į `+0.0`, tada visi `NaN` (įskaitant neigiamus `NaN`) normalizuojami į standartinį teigiamą `NaN`, galiausiai apverčiama ženklo bitą; todėl `NaN` didesnė už teigiamą begalumą ir lygi sau pačiai. Reikšmių kodavimas išlaiko `-0.0` ženklą ir pirminį `NaN` naudingąjį krūvį, užtikrindamas baito po baito atitikimą su TiKV.
- `COMPACT_BYTES` ilgis naudojamas TiKV ženklinis zig-zag kintamo ilgio sveikasis skaičius, o ne beženklinis kintamo ilgio sveikasis skaičius.

### Vektoriai

- `VectorFloat32` / `VectorFloat32Ref`: sudaryta iš `u32_le` matmenų, po kurių eina nuoseklios `f32_le` reikšmės; tuščias vektorius yra `[0, 0, 0, 0]`.
- Konstrukcijos ir skaidymo metu griežtai atmetamos `NaN` bei teigiamoji/neigiamoji begalybė.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: kaip TiKV, naudojamas `f32` kaupimas.
- `l2_norm`: kaip pgvector, naudojamas `f64` kaupimas.
- `cosine_distance`: nuliniam vektoriui grąžina `NaN`.

### Loginiai raktai

- `encode_i64` / `decode_i64`: big-endian sveikieji skaičiai, o aukščiausias reikšminis ženklo bitas apverstas.
- Eilutės raktas: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indekso raktas: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, koduojama kaip `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; kai ilgis 9 baitai ar mažiau, TiKV gali ją perskaityti kaip senesnį kodavimą, todėl per trumpi handle atmetami.
- `encode_memcmp` / `decode_memcmp`: TiKV atminties palyginimui tinkamas eilutė, skaidoma 8 baitų blokais, trūkstama dalis papildoma nuliais, pabaigoje pridedamas `0xFF - pad_bytes` žymuo.

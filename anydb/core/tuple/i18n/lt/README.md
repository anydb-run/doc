# anydb_tuple

PostgreSQL reikšmių ir TiKV 9 saugojimo formato kodavimo ir dekodavimo sluoksnis: Row Format v2, palyginami Datum, `VectorFloat32` ir santykinės loginės raktažodžiai.

Vietinis vykdymo variklis, TiKV eilučių saugojimas ir Coprocessor DAG dalijasi šiuo sluoksniu, užtikrindami, kad įrašymas ir skaitymas būtų baitas po baito identiški. Visi raktažodžiai yra santykiniai loginiai raktažodžiai, o `x{keyspace}` priešdėlius įterpia arba nuima tik `kv/tikv`.

## Naudojimas

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Eilučių reikšmėse naudojama kompaktiška v2 apkrova, o NULL stulpeliuose įrašomas tik stulpelio ID.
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

  // Atstumo skaičiavimas TiKV būdu kaupiamas per f32.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Palyginami Datum: ženklo bitas apverčiamas, o normalizuoti skaitmeniniai NaN patenka virš teigiamos begalybės.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Sąsajos

### Eilučių formatas v2

- `RowColumn`: stulpelio ID ir kompaktiška apkrova; `None` reiškia NULL.
- `encode_row`: mažoms eilutėms naudojami `u8`/`u16_le`, o kai stulpelio ID viršija 255 arba apkrova – 65535 baitus, automatiškai perjungiama į didelių eilučių formatą `u32_le`.
- `encode_row_with_checksum_stream`: normalizuotos stulpelių reikšmės didėjančiu stulpelio ID tvarka įrašomos į srautinį CRC32, tada pridedama 5 arba 9 baitų pabaigos dalis; tarpiniai buferiai nenaudojami.
- `RowV2`: po analizavimo stulpeliai ieškomi binarine paieška pagal stulpelio ID; `get` ir `is_null` nedešifruoja kitų stulpelių; `verify_checksum_stream` srautiniu būdu perskaičiuoja kontrolinę sumą ir palygina su pabaigos dalimi.

### Palyginami Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: atitinkamai generuoja palyginamą raktažodžio kodavimą ir kompaktišką reikšmės kodavimą; `encode_key_li` nuosekliai koduoja kelias reikšmes.
- Palyginamo raktažodžio kodavimas pirmiausia normalizuoja `-0.0` į `+0.0`, tada visus `NaN` (įskaitant neigiamus NaN) normalizuoja į teigiamą standartinį `NaN`, o galiausiai apverčia ženklą; todėl `NaN` yra didesnis už teigiamą begalybę ir lygus pats sau. Reikšmės kodavimas išsaugo `-0.0` ženklą ir pradinę NaN apkrovą, todėl yra baitas po baito identiškas TiKV.
- `COMPACT_BYTES` ilgis naudoja TiKV ženkluotąjį zig-zag varint, o ne neženkluotąjį varint.

### Vektoriai

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` matmuo ir tęsinys `f32_le`; tuščias vektorius yra `[0, 0, 0, 0]`.
- Konstrukcija ir dekodavimas griežtai atmeta `NaN` bei teigiamą ir neigiamą begalybę.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV būdu kaupiami per `f32`.
- `l2_norm`: pagal pgvector kaupiama per `f64`.
- `cosine_distance`: nuliniam vektoriui grąžinama `NaN`.

### Loginiai raktažodžiai

- `encode_i64` / `decode_i64`: didžiojo pabaigos formato sveikieji skaičiai, kurių vyriausiasis ženklo bitas apverstas.
- Eilutės raktažodis: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indekso raktažodis: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || stulpelio reikšmės || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(ilgis) | handle`; kai ilgis neviršija 9 baitų, TiKV gali klaidingai jį perskaityti kaip seną kodavimą, todėl per trumpi handle atmetami.
- `encode_scope_datum`: A režimo `_scope_id` koduojamas kaip `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` nurodo šios apimties pusiau atvirą intervalą, o `u64::MAX` viršutinė riba yra `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV atminties palyginami tekstai, suskirstyti į po 8 baitus grupes; papildomi nuliais ir įrašomas žymuo `0xFF - papildymo baitų skaičius`.

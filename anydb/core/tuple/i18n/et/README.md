# anydb_tuple

Kodeerimise/dekodeerimise kiht PostgreSQL-i väärtuste ja TiKV 9 salvestusvormingu vahel: rida vorming v2, võrreldav Datum, `VectorFloat32` ja suhtelised loogilised klahvid.

Kohalik täitmismootor, TiKV-i ridade salvestus ja koprotsessori DAG jagavad kõiki seda kihti, tagades baitide täpse järjepidevuse kirjutamise ja lugemise vahel. Klahvid on alati suhtelised loogilised klahvid; eesliide `x{keyspace}` lisatakse või eemaldatakse ainult moduuli `kv/tikv` poolt.

## Kasutamine

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Ridade väärtused kasutavad kompaktseid v2 koormaid; NULL veerud salvestavad ainult veeru ID-d.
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

  // Kauguse tuumad kogunevad f32 täpsusega, nagu TiKV-is.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Võrreldav Datum: märgibitt pööratakse; ujukomakohaga NaN normaliseeritakse nii, et see sorteerub positiivse lõpmatuse kohale.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Liidesed

### Rida vorming v2

- `RowColumn`: veeru ID ja kompaktne koorm; `None` tähistab NULL-i.
- `encode_row`: väikesed read kasutavad `u8`/`u16_le`; kui veeru ID ületab 255 või koorm ületab 65535 baiti, lülitub see automaatselt suurte ridade `u32_le`-le.
- `encode_row_with_checksum_stream`: kirjutab normal
- `RowV2`: pärast parsimist teostab veergude ID järgi binaarotsingu; `get` ja `is_null` ei deserialiseeri teisi veerge. `verify_checksum_stream` arvutab kontrollsumma voolavalt uuesti ja võrdleb seda jalusega.

### Võrreldav datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: genereerivad vastavalt võrreldava võtme kodeeringu ja kompaktse väärtuse kodeeringu; `encode_key_li` kodeerib mitu väärtust järjest.
- Võrreldava võtme kodeering normaliseerib esmalt `-0.0` väärtuseks `+0.0`, seejärel normaliseerib kõik `NaN`-id (sealhulgas negatiivse NaN-i) kanooniliseks positiivseks `NaN`-iks ning pöörab lõpuks märgibiti; seega on `NaN` positiivsest lõpmatusest suurem ja võrdne iseendaga. Väärtuse kodeering säilitab `-0.0` märgi ja algse NaN-i payload'i, tagades täpse baidipõhise vastavuse TiKV-ga.
- `COMPACT_BYTES`-i pikkus kasutab TiKV-i märgiga zig-zag-varinti, mitte märgita varinti.

### Vektorid

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` mõõde, millele järgnevad järjestikused `f32_le` väärtused; tühi vektor on `[0, 0, 0, 0]`.
- Konstrueerimine ja dekodeerimine lükkavad rangelt tagasi `NaN`-i ning positiivse ja negatiivse lõpmatuse.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: akumuleerivad `f32`-s, nagu TiKVis.
- `l2_norm`: akumuleerib `f64`-s, nagu pgvectoris.
- `cosine_distance`: tagastab nullvektorite korral `NaN`i.

### Loogilised võtmed

- `encode_i64` / `decode_i64`: big-endian täisarvud, mille kõige olulisem märgibit on pööratud.
- Rea võti: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksivõti: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodeeritud kujul `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; kui pikkus on 9 baiti või vähem, võib TiKV seda valesti lugeda vanema kodeeringuna, seega lülitatakse liiga lühikesed handled tagasi.
- `encode_scope_datum`: režiimis A kodeeritakse `_scope_id` kujul `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` annab selle scope'i poolavatu intervalli, kus ülemine piir `u64::MAX` on kodeeritud kujul `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV mälus võrreldavad tähemärgistused, rühmitatud 8-baidi plokidena, nullidega täidetud, mille järel on märk `0xFF - pad_bytes`.

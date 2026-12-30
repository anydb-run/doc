# anydb_tuple

PostgreSQLi väärtuste ja TiKV 9 salvestusvormingu (readeformaat v2, Comparable Datum, `VectorFloat32` ning suhtelised loogilised võtmed) vaheline kodeerimis-/dekodeerimiskiht.

Kohalik täitmismootor, TiKV-i readefaldisalvestus ja Coprocessor DAG jagavad kõiki seda kihti, tagades kirjutiste ja lugemiste baittaseme konsistentsuse. Võtmed on alati suhtelised loogilised võtmed; `x{keyspace}` eesliite lisab või eemaldab üksnes `kv/tikv`.

## Kasutamine

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Readefäärtused kasutavad kompaktset v2 kasulast; NULL-tulpade korral salvestatakse ainult tulpa ID.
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

  // Kauguse tuum liidetakse f32-ga, sarnaselt TiKV-iga.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: märgibitt pööratakse; ujukoma NaN-id normaliseeritakse nii, et need paiknevad positiivse lõpmatuse kohal.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Liidesed

### Rida vorming v2

- `RowColumn`: tulpa ID ja kompaktne kasulast; `None` tähendab NULL-i.
- `encode_row`: väikeste ridade puhul kasutatakse `u8`/`u16_le`; kui tulpa ID ületab 255 või kasulast ületab 65535 baiti, lülitatakse automaatselt sisse suurte ridade vorming `u32_le`.
- `encode_row_with_checksum_stream`: normaliseeritud tulpa väärtused kirjutatakse tulpa ID tõusvas järjekorras voogava CRC32-sse, millele lisatakse 5- või 9-baitne lõpuosa; kogu protsessi vältel ei eraldata vaheapoperit.
- `RowV2`: parsimise järel tehakse tulpa ID järgi binaarotsing; `get` ja `is_null` ei deserialiseeri teisi tulpasid. `verify_checksum_stream` arvutab kontrollsumma voogava meetodiga uuesti ja võrdleb selle lõpuosa kontrollsummaga.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: genereerivad vastavalt võrdelise võtme kodeeringu ja kompaktse väärtuse kodeeringu; `encode_key_li` suudab järjestikku kodeerida mitu väärtust.
- Võrdelise võtme kodeering normaliseerib esmalt `-0.0` väärtuse `+0.0`-ks, seejärel normaliseerib kõik `NaN`-id (ka negatiivsed `NaN`-id) standardseks positiivseks `NaN`-iks ning lõpuks pöörab märgibiti; seetõttu on `NaN` suurem kui positiivne lõpmatus ja võrdne iseendaga. Väärtuse kodeering säilitab aga `-0.0` märgi ja algse `NaN`-i kasulasti, tagades TiKV-iga bait-taseme konsistentsuse.
- `COMPACT_BYTES` pikkused kasutavad TiKV-i märgiga zig-zagi muutuvpikkuse täisarve, mitte märgita muutuvpikkuse täisarve.

### Vektorid

- `VectorFloat32` / `VectorFloat32Ref`: koosnevad `u32_le` mõõtmetest, millele järgnevad järjestikused `f32_le` väärtused; tühi vektor on `[0, 0, 0, 0]`.
- Konstrueerimisel ja dekodeerimisel lükatakse rangelt tagasi `NaN`-id ning positiivsed ja negatiivsed lõpmatud väärtused.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: sarnaselt TiKV-iga kasutatakse `f32`-ga summeerimist.
- `l2_norm`: sarnaselt pgvector-iga kasutatakse `f64`-ga summeerimist.
- `cosine_distance`: nullvektori korral tagastab `NaN`.

### Loogilised võtmed

- `encode_i64` / `decode_i64`: big-endian täisarv, mille kõige olulisem märgibitt on pööratud.
- Rea võti: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksivõti: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodeerituna kujul `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; kui pikkus on 9 baiti või lühem, võib TiKV selle ekslikult tõlgendada vanema vormingu kodeeringuna, mistõttu liiga lühikesed handle'id lükatakse tagasi.
- `encode_memcmp` / `decode_memcmp`: TiKV-i mälus võrreldavad stringid jagatakse 8-baidisteks tükkideks, puuduvad osad täidetakse nullidega ning järgneb märgis `0xFF - pad_bytes`.

# anydb_tuple

PostgreSQLi väärtuste ja TiKV 9 salvestusvormingu vaheline kodeerimis- ja dekodeerimiskiht: Row Format v2, võrreldavad Datumid, `VectorFloat32` ning suhtelised loogilised võtmed.

Kohalik täitmismootor, TiKV-i ridade salvestus ja Coprocessor DAG kasutavad ühist kihti, tagades kirjutiste ja lugemiste bait-tasemel järjepidevuse. Kõik võtmed on suhtelised loogilised võtmed ning `x{keyspace}` eesliite lisab või eemaldab üksnes `kv/tikv`.

## Kasutamine

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Ridade väärtused kasutavad kompaktset v2 koormust; NULL veergude puhul salvestatakse ainult veeru ID.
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

  // Kauguse tuum liidetakse TiKV-i reegli kohaselt f32-ga.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Võrreldav Datum: märgibitti pööratakse ning normaliseeritud ujukoma NaN-id asetatakse positiivse lõpmatuse kohale.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Liidesed

### Ridade vorming v2

- `RowColumn`: veeru ID ja kompaktne koormus; `None` tähistab NULL-i.
- `encode_row`: väikeste ridade puhul kasutatakse `u8`/`u16_le`, kuid kui veeru ID ületab 255 või koormus 65535 baiti, lülitatakse automaatselt üle suurte ridade `u32_le` peale.
- `encode_row_with_checksum_stream`: normaliseeritud veeruväärtused kirjutatakse veerude ID tõusvas järjekorras voog-CRC32-sse ning lisatakse 5 või 9 baiti pikkune lõpposa; vahepõhja ei eraldata kogu protsessi vältel.
- `RowV2`: pärast parsimist tehakse veerude ID-de järgi binaarotsing; `get` ja `is_null` ei deserialiseeri teisi veerge. `verify_checksum_stream` arvutab kontrollsumma voogmeetodil uuesti ja võrdleb seda lõpposaga.

### Võrreldavad Datumid

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: genereerivad vastavalt võrreldava võtme koodi ja kompaktse väärtuse koodi; `encode_key_li` kodeerib järjest mitu väärtust.
- Võrreldava võtme kodeerimisel normaliseeritakse esmalt `-0.0` väärtus `+0.0`-ks, seejärel normaliseeritakse kõik `NaN`-id (ka negatiivsed `NaN`-id) positiivseks standardseks `NaN`-iks ning lõpuks pööratakse märgibitt. Seetõttu on `NaN` suurem kui positiivne lõpmatus ja võrdne iseendaga. Väärtuse kodeerimisel säilitatakse `-0.0` märk ja algne `NaN`-koormus, tagades bait-tasemel järjepidevuse TiKV-iga.
- `COMPACT_BYTES` pikkus kasutab TiKV-i märgiga zig-zag varint-i, mitte märgita varint-i.

### Vektorid

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` mõõde koos järjestikuste `f32_le` väärtustega; tühi vektor on `[0, 0, 0, 0]`.
- Ehitamisel ja dekodeerimisel lükatakse rangelt tagasi `NaN`-id ning positiivne ja negatiivne lõpmatus.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: liidetakse TiKV-i reegli kohaselt `f32`-ga.
- `l2_norm`: liidetakse pgvector-i reegli kohaselt `f64`-ga.
- `cosine_distance`: nullvektori korral tagastatakse `NaN`.

### Loogilised võtmed

- `encode_i64` / `decode_i64`: suurima märgibiti pööratud big-endian täisarv.
- Rivivõti: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indeksivõti: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || veeruväärtused || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(pikkus) | handle`; kui pikkus on alla 9 baiti, võib TiKV seda ekslikult tõlgendada vanana kodeerituna, mistõttu lükatakse liiga lühikesed `handle`-id tagasi.
- `encode_scope_datum`: režiimi A `_scope_id` kodeeritakse kujul `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` määravad selle scope'i poolavatud intervalli ning `u64::MAX` ülemine piir on `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV-i mälus võrreldavad stringid, mis jagunevad 8-baidisteks rühmadeks; puuduvad baidid täiendatakse nullidega ja lisatakse märgis `0xFF - täiendatavate baitide arv`.

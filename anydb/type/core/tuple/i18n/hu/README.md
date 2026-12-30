# anydb_tuple

A PostgreSQL-értékek és a TiKV 9 tárolási formátuma (v2 sorformátum, Comparable Datum, `VectorFloat32` valamint relatív logikai kulcsok) közötti kódolási/dekódolási réteg.

A helyi végrehajtási motor, a TiKV sor-tárolása és a Coprocessor DAG mind ezt a réteget használja, így garantálva a beírás és olvasás közti bájtszintű konzisztenciát. A kulcsok mindig relatív logikai kulcsok; az `x{keyspace}` prefixet kizárólag a `kv/tikv` injektálja vagy távolítja el.

## Használat

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // A sorértékek tömör v2 hasznos terhelést használnak; a NULL oszlopoknál csak az oszlopazonosító kerül rögzítésre.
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

  // A távolságkernel f32-es halmozással dolgozik, a TiKV-nak megfelelően.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: a jelbit megfordítása; a lebegőpontos NaN-t normalizáljuk, hogy a pozitív végtelen fölé kerüljön a rendezésben.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Felületek

### Sorformátum v2

- `RowColumn`: az osz
- `encode_row`: kis sorokhoz `u8`/`u16_le` használatos; ha az oszlop-azonosító 255-t meghaladja, vagy a hasznos teher 65 535 bájtnál nagyobb, automatikusan átvált a nagy soros `u32_le` formátumra.
- `encode_row_with_checksum_stream`: az oszlop-azonosítók növekvő sorrendjében a normalizált oszlopértékeket a folyamatos CRC32-be írja, 5 vagy 9 bájtos farót fűz hozzá, és az egész folyamatban nem foglal el köztes puffert.
- `RowV2`: dekódolás után oszlop-azonosító szerint bináris keresést végez; a `get` és az `is_null` nem deszerializálja a többi oszlopot. A `verify_checksum_stream` folyamatosan újból kiszámítja az ellenőrzőösszeget, és összehasonlítja a faró ellenőrzőösszegével.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: sorrendben összehasonlítható kulcs-kódolást és tömör érték-kódolást állít elő; az `encode_key_li` több értéket is egymás után kódolhat.
- Az összehasonlítható kulcs-kódolás először a `-0.0`-t `+0.0`-ra normalizálja, majd minden `NaN`-t (a negatív NaN-t is) a szabványos pozitív `NaN`-ra alakítja, végül megfordítja az előjelbitet; emiatt a `NaN` nagyobb a pozitív végtelennél és egyenlő önmagával. Az érték-kódolás viszont megőrzi a `-0.0` előjelét és a NaN eredeti hasznos terhelését, biztosítva a TiKV-vel való bájtonkénti megegyezést.
- A `COMPACT_BYTES` hosszát a TiKV előjeles zig-zag változóhosszú egészszáma adja meg, nem pedig az előjel nélküli változóhosszú egész.

### Vektorok

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` dimenziót követően egymást követő `f32_le` értékekből áll; az üres vektor `[0, 0, 0, 0]`.
- Konstrukció és dekódolás során szigorúan elutasítja a `NaN`-t és a pozitív/negatív végtelent.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: a TiKV-vel megegyezően `f32`-tel végzi az összesítést.
- `l2_norm`: a pgvectorral megegyezően `f64`-tel végzi az összesítést.
- `cosine_distance`: nulla vektor esetén `NaN`-t ad vissza.

### Logikai kulcsok

- `encode_i64` / `decode_i64`: nagy végű egész, amelynek legmagasabb jelentőségű bitje (előjelbit) meg van fordítva.
- Sor-kulcs: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indexkulcs: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kódolva: `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; ha a hossz 9 vagy kevesebb bájtos, a TiKV régi verziós kódolásként értelmezheti, ezért a túl rövid handle-ot elutasítja.
- `encode_memcmp` / `decode_memcmp`: TiKV memóriában összehasonlítható karakterláncai, 8 bájtos blokkokra osztva; a hiányzó részeket nullával töltik, utána a `0xFF - pad_bytes` jelző következik.

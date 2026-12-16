# anydb_tuple

A PostgreSQL-értékek és a TiKV 9 tárolási formátuma közötti kódolási/dekódolási réteg: Sorformátum v2, összehasonlítható Datum, `VectorFloat32` és relatív logikai kulcsok.

A helyi végrehajtási motor, a TiKV sor-tárolója és a Coprocessor DAG egyaránt ezt a réteget használja, garantálva a be- és kiolvasások közötti bájt szintű konzisztenciát. A kulcsok mindig relatív logikai kulcsok; az `x{keyspace}` előtagot kizárólag a `kv/tikv` illeszti be vagy távolítja el.

## Használat

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // A sorértékek tömörített v2-tartalmakat használnak; a NULL oszlopok csak az oszlopazonosítót rögzítik.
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

  // A távolságkernel f32-ben halmozódik, ahogy a TiKV-ben.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Összehasonlítható adat: a jelbit megfordul; a lebegőpontos NaN-t normalizálva a pozitív végtelen fölé rendezik.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Felületek

### Sorformátum v2

- `RowColumn`: egy oszlop azonosítója és tömörített töltete; a `None` értéket a NULL jelöli.
- `encode_row`: kis méretű soroknál `u8`/`u16_le` használatos; ha egy oszlop azonosítója meghaladja a 255-öt, vagy a töltet meghaladja a 65535 bájtot, automatikusan átáll a nagy sorokhoz tartozó `u32_le` formátumra.
- `encode_row_with_checksum_stream`: a normalizált oszlopértékeket növekvő oszlopazonosító szerint egy folyamatos CRC32-be írja, majd 5 vagy 9 bájtos záróréteget fűz hozzá, miközben végig nem foglal le köztes tárolót.
- `RowV2`: a beolvasás után bináris keresést végez az oszlopazonosító alapján; a `get` és az `is_null` nem deserializál más oszlopokat. A `verify_checksum_stream` folyamatos módon újra kiszámítja az ellenőrzőösszeget, majd összehasonlítja a záróréteggel.

### Összehasonlítható adat

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: rendre összehasonlítható kulcskódolást és tömörített értékkódolást állít elő; az `encode_key_li` több értéket egymás után kódol.
- Az összehasonlítható kulcsok kódolása először a `-0.0` értéket `+0.0` értékre normalizálja, majd minden `NaN` értéket (beleértve a negatív NaN-t is) a kanonikus pozitív `NaN` értékre állít, végül pedig megfordítja az előjelbitet; így a `NaN` nagyobbként szerepel a pozitív végtelennel szemben, és egyenlő önmagával. Az érték-kódolás megőrzi a `-0.0` előjelét és az eredeti NaN-tartományt, biztosítva a TiKV-val való bájtonkénti konzisztenciát.
- A `COMPACT_BYTES` hosszánál a TiKV előjeles zig-zag varintját használják, nem pedig egy előjel nélküli varintot.

### Vektorok

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` dimenzió, amelyet összefüggő `f32_le` értékek követnek; egy üres vektor `[0, 0, 0, 0]`.
- Az elkészítés és a dekódolás szigorúan elutasítja a `NaN` értéket, valamint a pozitív/negatív végtelen értéket.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: a TiKV-hoz hasonlóan `f32`-ben halmozzák össze az eredményt.
- `l2_norm`: a pgvectorhoz hasonlóan `f64`-ban halmoz össze.
- `cosine_distance`: nulla vektorok esetén `NaN` értéket ad vissza.

### Logikai kulcsok

- `encode_i64` / `decode_i64`: nagy végű egész számok, amelyek legmagasabb rendű (előjel)bitjét megfordítják.
- Sor-kulcs: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Index-kulcs: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kódolva mint `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; ha a hossz 9 bájt vagy annál rövidebb, a TiKV tévesen a régi kódolásként értelmezheti, ezért a túlságosan rövid kezelőértékeket elutasítják.
- `encode_scope_datum`: az A módban a `_scope_id` értéke `[0x04, u64_be(scope_id)]` formában kerül kódolásra; a `scope_range` / `scope_index_range` az adott tartomány fél-nyitott intervallumát adja vissza, ahol a felső korlát, az `u64::MAX` értéke `[0x05]` formában kódolt.
- `encode_memcmp` / `decode_memcmp`: TiKV memóriabeli összehasonlítható karakterláncok, 8 bájtos blokkokba csoportosítva, nullával kitöltve, és amelyet egy `0xFF - pad_bytes` jelölő követ.

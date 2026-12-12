# anydb_tuple

PostgreSQL-értékek és a TiKV 9-tárolási formátum közötti kódolási-visszafordítási réteg: Row Format v2, összehasonlítható Datum, `VectorFloat32` és relatív logikai kulcsok.

A helyi végrehajtási motor, a TiKV sormegőrzés és a Coprocessor DAG egyaránt ezt a réteget használja, így az írt és olvasott adatok bájt szinten konzisztensek. Minden kulcs relatív logikai kulcs; az `x{keyspace}` előtagot kizárólag a `kv/tikv` teszi hozzá vagy távolítja el.

## Használat

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // A sorértékek tömör v2 terhelést használnak; a NULL oszlopoknál csak az oszlopazonosító kerül rögzítésre.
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

  // A távolságszámítást a TiKV-vel megegyező f32-akkal halmozva végezzük.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Összehasonlítható Datum: a jelbit megfordítása, a lebegőpontos NaN-ek normalizálása után a pozitív végtelen fölé kerülnek.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfészek

### Sorformátum v2

- `RowColumn`: egy oszlop oszlopazonosítója és tömör terhelése; a `None` NULL-t jelöl.
- `encode_row`: kis soroknál `u8`/`u16_le` használatos; ha az oszlopazonosító meghaladja a 255-öt, vagy a terhelés a 65535 bájtot, automatikusan nagy sorra vált és `u32_le`-t használ.
- `encode_row_with_checksum_stream`: a normalizált oszlopértékeket növekvő oszlopazonosító sorrendben írja a folyamatos CRC32-be, majd 5 vagy 9 bájt végadatot fűz hozzá; közben egyáltalán nem rendel ideiglenes pufferterületet.
- `RowV2`: a beolvasás után oszlopazonosító alapján bináris keresést végez; a `get` és az `is_null` sem deszerializál más oszlopokat. A `verify_checksum_stream` folyamatosan újraszámolja és összehasonlítja a végadatot.

### Összehasonlítható Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: rendre összehasonlítható kulcskódolást és tömör értékkódolást állít elő; az `encode_key_li` több értéket kódol sorban.
- Az összehasonlítható kulcskódolás először a `-0.0` értéket `+0.0`-ra normalizálja, majd minden `NaN`-t (a negatív NaN-eket is) a pozitív szabványos `NaN`-re, végül megfordítja a jelbitet. Így a `NaN` nagyobb a pozitív végtelennél, és egyenlő önmagával. Az értékkódolás megőrzi a `-0.0` jelét és az eredeti NaN-terhelést, így bájt szinten megegyezik a TiKV-vel.
- A `COMPACT_BYTES` hosszát a TiKV előjeles zig-zag varintja kódolja, nem pedig az előjel nélküli varint.

### Vektorok

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` dimenzió és folytonos `f32_le` értékek; az üres vektor `[0, 0, 0, 0]`.
- A konstrukció és a dekódolás szigorúan elutasít `NaN`-eket, valamint pozitív és negatív végteleneket.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: a TiKV-vel megegyező `f32`-akkal halmozva számítjuk.
- `l2_norm`: a pgvectorrel megegyező `f64`-ekkel halmozva számítjuk.
- `cosine_distance`: nullvektor esetén `NaN`-t ad vissza.

### Logikai kulcsok

- `encode_i64` / `decode_i64`: nagy végű egész szám, amelynek legfelső jelbitje megfordított.
- Sorkulcs: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indexkulcs: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || oszlopértékek || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(hossz) | handle`; ha a hossz nem haladja meg a 9 bájtot, a TiKV tévesen régi kódolásként értelmezné, ezért a túl rövid handle-eket elutasítjuk.
- `encode_scope_datum`: az A mód `_scope_id` értéke `[0x04, u64_be(scope_id)]` formában kerül kódolásra; a `scope_range` / `scope_index_range` megadja az adott scope balnyit-tal zárt intervallumát, míg az `u64::MAX` felső határa `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV-memóriában összehasonlítható karakterláncok; minden 8 bájt egy csoport, amelyet nullával egészítenek ki, majd a `0xFF - a pótlás bájtjainak száma` jelölést írják hozzá.

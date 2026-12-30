# burr_map

A statikus, csak olvasható kulcs-érték leképezésekhez készült Bumped Ribbon Retrieval (BuRR) megvalósítása, amely támogatja a tetszőleges bitméretű értékek (1–64 bit) tárolását, az információméleti alsó határhoz közeli tárfelhasználást, a kiigazítási követelmény nélküli nullakopásos nézeteket, valamint a `fearless_simd` alapú sávos GF(2) vektoros pontszerű szorzatlekérdezéseket

${ ./bench.md }

## Jellemzők

- Tiszta `no_std` + `alloc` megvalósítás, `unsafe` kód nélkül
- Többrétegű sávos lineáris rendszert és vödrözési túlcsordulási küszöböt (bump threshold) használ; az utolsó elemek a rendezett, pontos visszalépési zónába kerülnek, így biztosítva az egyedi kulcshalmaz sikeres létrehozását
- Az írt értékeket automatikusan a bitméret szerinti maszk alapján levágja, a nem szereplő kulcsok lekérdezése esetén pedig tetszőleges, azonos bitméretű értéket ad vissza
- Szigorúan verziószámozott sorozatbontási formátum; dekódoláskor teljes körűen ellenőrzi a mágikus számot, a verziót, a bitméretet, a kialakítást, a kitöltőbiteket és a végredundanciát, valamint támogatja a tetszőleges kijelölésű bájtszeletek nullakopásos kölcsönzését
- A gyakori bájtkijelölésű bitméretekhez (8, 16, 32, 64 bit) ág nélküli SIMD-pontszerű szorzatokat és négyutas, egymást keresztező tömeges lekérdezéseket kínál; `no_std` környezetben a fordítási idejű referenciavektoros szintre lép vissza

## Használati példa

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Statikus, csak olvasható leképezés létrehozása 8 bites értékmérettel
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // A sorozatbontás után közvetlenül nullakopásos nézetet kölcsönözve lekérdezhető
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Felületi ismertető

### BurrMap

- `from_pairs`: Előre hashelt `(hash, val)` párokból hozza létre a leképezést, elutasítva az ismétlődő hash-eket és a határon túli bitméreteket
- `from_key_vals`: Az `ihash::hash64` használatával hasheli a bájtkulcsokat, majd létrehozza a leképezést
- `get_hash` / `get_key`: Egyetlen kulcs lekérdezése
- `get_batch`: Tömeges hash-lekérdezés; a bemeneti és kimeneti szeletek közös előtagját írja
- `len` / `is_empty` / `bits`: Visszaadja a kulcsok számát, azt, hogy üres-e a leképezés, valamint az értékek bitméretét
- `bytes` / `overhead_ratio`: Visszaadja a teljes sorozatbontott bájtszámot és az ideális alsó határhoz viszonyított többlettér arányát
- `to_bytes` / `from_bytes`: Szigorú ellenőrzésű bináris formátum kódolása és dekódolása
- `as_ref`: Nullakopásos `BurrMapRef` nézetet kölcsönöz

### BurrMapRef

- `from_bytes`: Heap-allokáció nélkül ellenőrzi és kölcsönzi a bájtszeletet, kiigazítási követelmény nélkül
- `get_hash` / `get_key` / `get_batch`: A `BurrMap`-tal azonos lekérdezési felület
- `len` / `is_empty` / `bits`: Visszaadja a kulcsok számát, azt, hogy üres-e a leképezés, valamint az értékek bitméretét

### Error

- `DuplicateKey`: A bemenet ismétlődő kulcs-hash-t tartalmaz
- `InvalidBits`: Az értékek bitmérete nem tartozik a `1..=64` tartományba
- `InvalidFormat`: A mágikus szám, a verzió, a fenntartott jelzők, a kitöltőbitek vagy a végleges bájtok érvénytelenek
- `Truncated`: A bemeneti puffer korábban ér véget, mint a formátum megköveteli
- `InvalidLayout`: A fejléc, a rétegparaméterek vagy a visszalépési zóna korlátai sérültek

## Kapcsolódó függőségek

- [ihash](https://crates.io/crates/ihash): Determinisztikus, gyors, 64 bites, nem titkosított hash-függvény
- [fearless_simd](https://crates.io/crates/fearless_simd): `unsafe` kód nélküli, platformfüggetlen SIMD-abstrakció

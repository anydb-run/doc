# Folyamatos deduplikációs számlálás

A `sampled_ndv` egyenletes eloszlású 64 bites hash-eket fogad, és a kapacitáskorlát alapján mintákat őriz meg. Alkalmas a szegmensenkénti látogatószám-, indexkulcs- vagy eseménytípus-statisztikához.

## Használat

A két szegmensben néhány azonos kulcs található. Az egyesítés után minden hash csak egyszer kerül beszámításra.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Pontosság és egyesítés

Amíg a kapacitáskorlátot először nem érik el, az eredmény megegyezik a különböző hash-ek számával. A hash-ütközések különböző kulcsokat egyesítenek. A korlát túllépése után fokozatosan szigorítjuk az alacsony rendű, egymást követő nullákra vonatkozó feltételt, majd a megtartott minták számát megszorozzuk a mintavételi arány reciprokaival, hogy megbecsüljük az elemszámot. Kis kapacitás esetén a minta üres lehet, így az eredmény is nulla lehet. Ne adjon meg közvetlenül növekvő sorszámokat.

A szegensek közös kapacitást, kulcskódolást, hash-algoritmust és magot használnak. A `merge` szigorúbb mintavételi feltételeket alkalmaz, majd deduplikál. Ugyanazon minta ismételt egyesítése nem vezet dupla számláláshoz.

A `mask()` és a `sample()` segítségével menthető el az állapot; az iteráció sorrendje nem rögzített. A `Sketch::restore` elutasítja a nem folytonos alacsony rendű maszkokat, az ismétlődő hash-eket, a mintavételi feltételeket nem teljesítő hash-eket, valamint a kapacitást meghaladó pillanatképeket. A hívó fél felelőssége az algoritmus, a mag és a kapacitás nyilvántartása.

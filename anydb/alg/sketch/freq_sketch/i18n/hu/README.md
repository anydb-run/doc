# A gyakoriság folyamatos becslése

A `freq_sketch` rögzített tárhelyen becsli meg a bájtkulcsok előfordulási számát. Nem szükséges az eredeti kulcsokat menteni; egyszeri írással nyilvántarthatók az ismétlődések, és ugyanazzal a konfigurációval létrehozott különböző sávok is egyesíthetők.

## Használat

Például két sávban ugyanazon termék előfordulási számát számítjuk ki.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Paraméterek kiválasztása

- A `Sketch<W, D>` D sorból áll, amelyek mindegyike W előjel nélküli számlálóból épül fel, így 4 × W × D bájtra van szüksége a számláláshoz. A sorszélesség egynél nagyobb négyzetszám, a sorszám pedig pozitív egész szám. Az összes sorindex együttesen legfeljebb 64 bitet foglalhat el; a méreteket fordításkor ellenőrzi.
- A `add` és az `estimate` a kulcsot csak egyetlen hashelése alapján feldolgozza. Minden sor egymást nem fedő bitmezőket használ a rések kiválasztására; a lekérdezés az egyes sorok legkisebb számlálását veszi. Az ütközések miatt az eredmény túlzottan magas lehet. Rögzített sorszám esetén a sorszélesség növelése általában csökkenti az ütközések számát.
- A `add_hash` és az `estimate_hash` a már meglévő egyenletes hash-függvényt használja. A sorozatos számok közvetlenül nem használhatók hashértékként. Minden sávnak, lekérdezésnek és frissítésnek ugyanazt a kódolást, hash-algoritmust és magot kell alkalmaznia.
- A `merge` résként összegez; az azonos kulcs súlyai a sávokon belül összeadódnak. Az ismételt egyesítés duplán számolja az előfordulásokat. Ha egy rés eléri az `u32::MAX` értéket, a számlálás leáll, ezért az ezt meghaladó gyakoriság alulbecsült lehet. A `total` külön összegzi a teljes súlyt; ha eléri az `u64::MAX` értéket, a további növelés leáll.

A frissítés és a lekérdezés egyaránt D rést ér el, az egyesítés pedig a teljes számlálótáblát végigjárja.

## Mentés és visszaállítás

A `write` a bájtpufferhez hozzáadja a teljes súlyt, a számlálók szélességét és a csoportonkénti számlalást. Minden nyolc réshez egy bájtot használ a nem nulla pozíciók jelölésére; csak a nem nulla értékeket írja ki, a teljes táblát pedig a legnagyobb érték alapján, kis végű kódolással, egy–4 bájtban menti.

A `read` betölt egy teljes pillanatképet, majd ellenőrzi annak hosszát és az egyes sorok súlyait. Ha a számlálók telítődtek, a sorkülönbség-összeg kisebb lehet a teljes súlynál. A hívó fél felelőssége a pillanatképek határainak rögzítése, valamint a sorszám, sorszélesség, a kulcskódolás és a hash-algoritmus változatlanul tartása. A visszaállítás után továbbra is folytathatók a frissítések és az egyesítések.

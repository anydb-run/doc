# Egyenmélységű hisztogram

A `equi_depth` rendezett osztályokba tömöríti a numerikus mintákat, hogy megbecsülje az egyes pontok sűrűségét, az intervallumok arányát és a fúziós szeletek statisztikáit. Minden osztály rögzíti felső határát és darabszámát, a hisztogram pedig külön menti a minimumértéket.

## Fúziós szeletek

```rust
use core::num::NonZeroUsize;
use equi_depth::{Error, Histogram};

fn main() -> Result<(), Error> {
  let limit = NonZeroUsize::new(4).unwrap();
  let a = Histogram::from_sorted(&[1.0, 2.0, 3.0], limit);
  let b = Histogram::build(vec![4.0, 2.0, 2.0], limit);
  let hist = a.merge(&b, limit)?;
  assert_eq!(hist.total(), 6);
  assert_eq!(hist.lower(), Some(1.0));
  Ok(())
}
```

## Választott interfészek

- A `build` rendezetlen mintákat fogad el, majd a nem véges értékek eltávolítása után helyben rendez. A `from_sorted` már növekvő sorrendbe rendezett, véges mintákat használ fel. Az azonos felső határú osztályok egyesülnek, így a tényleges osztályszám kisebb lehet a maximális értéknél.
- A `merge` két kurzorral halad előre a felső határok szerint. Az osztályokon belül az egyenletes eloszlás alapján becsüli meg a kumulált darabszámot, majd kiszámítja a szomszédos értékek közti különbséget. A fúzió futásideje lineárisan növekszik a bemeneti osztályok számával, és csak a kimeneti területet foglalja le. A teljes darabszám változatlan marad; az újraszegmentálás pontosságot ronthat, az egyesítési sorrend pedig befolyásolhatja az eloszlást.
- A `selectivity_eq` bináris kereséssel meghatározza, melyik osztályba tartozik egy numerikus érték. Az egyetlen pontot tartalmazó osztály kizárólag arra a pontra illeszkedik; ha az érték kívül esik a tartományon, a szélső osztály sűrűségét használja. A `selectivity_range` egy zárt intervallum lefedési arányát becsüli meg; a hiányzó vég határtalan tartományt jelez.
- A `lower()` és a `bucket_li()` segítségével olvashatók le a minimumérték és az osztályok. Az üres hisztogramot `Histogram::default()` segítségével hozhatjuk létre. Nem üres hisztogram visszaállításkor a `restore` ellenőrzi, hogy a felső határok szigorúan növekednek, a darabszámok pozitívak, a teljes mennyiség pedig nem lép túl a tartományon.

# Odstranění duplicit a počítání v proudu

`sampled_ndv` přijímá rovnoměrně rozdělené 64bitové hashe a podle nastavené kapacity uchovává vzorek. Vhodné pro statistiky návštěvníků, klíčů indexu nebo typů událostí napříč shardy.

## Použití

Dva shardy obsahují část stejných klíčů. Po sloučení se každý hash započítá pouze jednou.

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

## Přesnost a sloučení

Než kapacita poprvé překročí svůj limit, výsledek odpovídá počtu různých hashů. Kolize hashů vedou ke sloučení různých klíčů. Po překročení limitu se postupně zpřísní požadavek na souvislé nuly v nižších bitech a základní počet se odhadne vynásobením počtu uchovaných vzorků inverzní hodnotou pravděpodobnosti výběru. Při malé kapacitě může být vzorek prázdný a výsledek může být nula. Neuvádějte přímo rostoucí číselné identifikátory.

Shardy sdílejí stejnou kapacitu, kódování klíčů, hashovací algoritmus a seed. `merge` použije přísnější podmínky výběru a poté provede odstranění duplicit. Opakované sloučení téhož vzorku nevede ke zdvojnásobení počtu.

Stav uložte pomocí `mask()` a `sample()`; pořadí iterace není pevně dáno. `Sketch::restore` odmítne neprůběžné masky nižších bitů, duplicitní hashe, hashe nesplňující podmínky výběru i snímky, které překračují kapacitu. Volající je zodpovědný za zaznamenání algoritmu, seedu a kapacity.

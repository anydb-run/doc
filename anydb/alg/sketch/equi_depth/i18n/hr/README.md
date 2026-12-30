# Histogram jednakih dubina

`equi_depth` komprimira numeričke uzorke u uređene kante za procjenu gustoće pojedinačne točke, udjela intervala i statistike spajanja dijelova. Svaka kanta bilježi gornju granicu i broj, a histogram zasebno pohranjuje minimalnu vrijednost.

## Spajanje dijelova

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

## Odabrana sučelja

- `build` prima neuređene uzorke, ukloni nekonačne vrijednosti i sortira ih na mjestu. `from_sorted` koristi već uzlazno poredane konačne uzorke. Kante s jednakim gornjim granicama spajaju se, pa stvarni broj kanti može biti manji od gornje granice.
- `merge` pomoću dva pokazivača postupno napreduje prema gornjim granicama. Unutar kante kumulativni broj procjenjuje se pretpostavkom ravnomjerne raspodjele, a zatim se izračunaju razlike između susjednih kanti. Vrijeme spajanja linearno raste s brojem ulaznih kanti i dodjeljuje se prostor samo za rezultat. Ukupan broj ostaje nepromijenjen; ponovno raspoređivanje u kante smanjuje preciznost, a redoslijed spajanja može utjecati na raspodjelu.
- `selectivity_eq` binarnom pretragom određuje u kojoj kanti se nalazi numerička vrijednost. Kanta s jednom točkom podudara se isključivo s tom točkom, a izvan raspona koristi se gustoća rubne kante. `selectivity_range` procjenjuje udio koji pokriva zatvoreni interval; nedostajući kraj označava neograničenost.
- Minimalna vrijednost i kante čitaju se pomoću `lower()` i `bucket_li()`. Prazan histogram stvara se s `Histogram::default()`. Pri obnovi nepražnog histograma `restore` provjerava rastuće gornje granice, pozitivne brojeve te da ukupna količina ne prekorači granicu.

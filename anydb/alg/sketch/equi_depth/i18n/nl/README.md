# Histogram met gelijke diepte

`equi_depth` comprimeert numerieke monsters tot geordende buckets, die dienen om de dichtheid van een enkel punt, het aandeel van intervallen en de statistieken voor het samenvoegen van shards te schatten. Elke bucket registreert een bovengrens en een telling; het histogram bewaart de minimumwaarde afzonderlijk.

## Samenvoegen van shards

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

## Gekozen interfaces

- `build` accepteert niet-gesorteerde monsters, verwijdert niet-eindige waarden en sorteert ter plekke. `from_sorted` maakt gebruik van reeds oplopend gesorteerde eindige monsters. Identieke bovengrenzen worden samengevoegd; het werkelijke aantal buckets kan lager zijn dan de bovengrens.
- `merge` laat twee cursoren opeenvolgend vorderen volgens de bovengrenzen. Binnen elke bucket wordt de cumulatieve telling geschat op basis van een uniforme verdeling, waarna de verschillen tussen aangrenzende buckets worden berekend. De uitvoeringstijd groeit lineair met het aantal invoerbuckets; er wordt alleen ruimte voor het resultaat toegewezen. De totale som blijft ongewijzigd. Het opnieuw indelen in buckets leidt tot precisieverlies en de volgorde van samenvoegen kan de verdeling beïnvloeden.
- `selectivity_eq` lokaliseert met een binaire zoekopdracht de bucket waarin de numerieke waarde valt. Een bucket voor een enkel punt komt alleen overeen met dat punt; bij waarden buiten het bereik wordt de dichtheid van de randbucket gehandhaafd. `selectivity_range` schat het dekkingsaandeel van een gesloten interval; een ontbrekende kant betekent onbegrensd.
- Gebruik `lower()` en `bucket_li()` om de minimumwaarde en de buckets te lezen. Een leeg histogram wordt aangemaakt met `Histogram::default()`. Bij het herstellen van een niet-leeg histogram controleert `restore` of de bovengrenzen strikt stijgen, de tellingen positief zijn en de totale som niet overloopt.

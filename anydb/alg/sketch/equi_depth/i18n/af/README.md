# Gelykdiepte-histogram

`equi_depth` komprimeer numeriese monsters tot geordende tenks, gebruik om enkelvoudige digtheid, intervalaandele en saamvoegingsstatistieke te skat. Elke tenk registreer die boonste grens en telling; die histogram stoor die minimum afsonderlik.

## Saamvoeging van skyfies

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

## Koppelvlakke om te gebruik

- `build` aanvaar ongesorteerde monsters en sorteer hulle ter plekke nadat nie-eindige waardes verwyder is. `from_sorted` gebruik reeds stygend gesorteerde eindige monsters. Gelyke boonste grense word saamgevoeg, sodat die werklike aantal tenks minder as die maksimum kan wees.
- `merge` beweeg twee kursorpunte stapsgewys volgens die boonste grense. Binne elke tenk word die kumulatiewe telling volgens 'n uniforme verdeling geskat, waarna die verskille tussen aangrensende tenks bereken word. Saamvoegingstyd neem lineêr toe met die aantal invoertenks; slegs ruimte vir die resultaat word toegewys. Die totaal bly onveranderd, maar herverdeling verloor akkuraatheid, en die saamvoegingsvolgorde kan die verdeling beïnvloed.
- `selectivity_eq` gebruik binêre soek om die tenk te bepaal waarin 'n waarde val. 'n Tenk met 'n enkele waarde pas slegs op daardie waarde; as die waarde buite die bereik val, word die digtheid van die randtenk gebruik. `selectivity_range` skat die aandeel van 'n geslote interval wat deur die histogram gedek word; 'n ontbrekende kant dui op 'n onbegrensde kant.
- Gebruik `lower()` en `bucket_li()` om die minimum en tenks te lees. 'n Leë histogram word met `Histogram::default()` geskep. Wanneer 'n nie-leë histogram herstel word, verifieer `restore` dat die boonste grense stygend toeneem, tellinge positief is en die totaal nie oorloop nie.

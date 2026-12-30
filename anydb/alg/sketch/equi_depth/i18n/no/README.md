# Histogram over like dyp

`equi_depth` komprimerer numeriske prøver til ordnede bøtter, brukt til å estimere tetthet for enkeltverdier, andeler i intervaller og statistikk ved sammenslåing av deler. Hver bøtte registrerer en øvre grense og et antall, og histogrammet lagrer minimumsverdien separat.

## Sammenslåing av deler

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

## Valg av grensesnitt

- `build` mottar usorterte prøver og sorterer dem på stedet etter å ha fjernet ikke-endelige verdier. `from_sorted` tar i mot allerede stigende sorterte endelige prøver. Bøtter med samme øvre grense slås sammen, så det faktiske antallet bøtter kan være lavere enn øvre grense for antall.
- `merge` bruker to markører som beveger seg fremover etter den øvre grensen. Innenfor hver bøtte estimeres det kumulative antallet ut fra en jevn fordeling, og differansen mellom tilstøtende verdier beregnes. Sammenslåingstiden øker lineært med antallet inndata-bøtter, og det allokeres bare plass til resultatet. Summen forblir uendret, men ny inndeling i bøtter reduserer presisjonen, og rekkefølgen på sammenslåingen kan påvirke fordelingen.
- `selectivity_eq` bruker binær søking til å finne hvilken bøtte en numerisk verdi tilhører. En bøtte med én verdi samsvarer bare med akkurat den verdien; utenfor området brukes tettheten til kantbøtta. `selectivity_range` estimerer andelen som dekkes av et lukket intervall; en manglende ende betyr at intervallet er ubegrenset.
- Les minimumsverdien og bøttene med `lower()` og `bucket_li()`. Et tomt histogram opprettes med `Histogram::default()`. Når et ikke-tomt histogram gjenopprettes, validerer `restore` at de øvre grensene er strengt økende, at antallene er positive, og at totalmengden ikke overstiger grensen.

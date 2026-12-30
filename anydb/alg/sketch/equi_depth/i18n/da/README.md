# Ligedybde-histogram

`equi_depth` komprimerer numeriske prøver til ordnede intervaller, der anvendes til at estimere punkt-tæthed, intervalandele og statistikker for sammenføjede fragmenter. Hvert interval registrerer sin øvre grænse og sin tælling, mens histogrammet gemmer minimumsværdien separat.

## Sammenføjning af fragmenter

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

## Valg af grænseflade

- `build` modtager usorterede prøver, fjerner ikke-endelige værdier og sorterer dem in situ. `from_sorted` benytter allerede stigende sorterede, endelige prøver. Intervaller med samme øvre grænse fusioneres, så det faktiske antal intervaller kan være mindre end grænsen.
- `merge` fremadvancerer to markører i rækkefølge efter den øvre grænse. Inden for hvert interval estimeres den kumulative tælling ud fra en jævn fordeling, hvorefter differensen mellem nabointervaller beregnes. Sammenføjningstiden vokser lineært med antallet af inputintervaller, og der allokeres kun plads til resultatet. Den samlede tælling forbliver uændret, geninddeling af intervaller medfører tab af præcision, og sammenføjningsrækkefølgen kan påvirke fordelingen.
- `selectivity_eq` lokaliserer binært det interval, som værdien hører til. Et punkt-interval matcher kun den pågældende værdi; ligger værdien uden for området, anvendes tætheden fra kantintervallet. `selectivity_range` estimerer andelen af et lukket interval, der dækkes; en manglende ende angiver en ubegrænset side.
- Brug `lower()` og `bucket_li()` til at læse minimumsværdien og intervallerne. Et tomt histogram oprettes med `Histogram::default()`. Ved gendannelse af et ikke-tomt histogram validerer `restore`, at de øvre grænser er strengt stigende, at tællingerne er positive, og at den samlede tælling ikke overstiger grænsen.

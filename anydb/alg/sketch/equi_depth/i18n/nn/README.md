# Jamndjupnshistogram

`equi_depth` komprimerer numeriske datapunkt til ordna intervall for å estimere tettleik for einskildpunkt, andel i intervall og samanslåingsstatistikk for delar. Kvart intervall lagrar øvre grense og tal, medan histogrammet separat lagrar minimumsverden.

## Samanslåing av delar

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

## Valde grensesnitt

- `build` tek imot usorterte datapunkt, fjernar ikkje-endelege verdiar og sorterer dei på staden. `from_sorted` nyttar endelege datapunkt som allereie er sorterte i stigande rekkjefølgje. Intervall med same øvre grense blir slått saman, og det faktiske talet på intervall kan vere lågare enn maksgrensa.
- `merge` går framover med to peikarar etter den øvre grensa. Innanfor kvart intervall blir det kumulative talet estimert frå ei jamn fordeling, og deretter rekner ein ut skilnaden mellom nabointervalla. Samanslåingstida aukar lineært med talet på inndataintervall, og det blir berre alloker plass til resultatet. Totaltalet er uendra; ny inndeling går ut over presisjonen, og rekkjefølgja for samanslåinga kan påverke fordelinga.
- `selectivity_eq` finn med binærsøking kva intervall ein numerisk verdi ligg i. Eit einskjeldpunktintervall samsvarar berre med det punktet; ligg verdien utanfor området, blir tettleiken i kantintervallet brukt. `selectivity_range` estimerer dekningsgraden for eit lukka intervall; manglande ende tyder at intervallet er ubegrensa.
- Bruk `lower()` og `bucket_li()` til å lese minimumsverdien og intervalla. Eit tomt histogram blir oppretta med `Histogram::default()`. Når eit ikkje-tomt histogram blir gjenoppretta, kontrollerer `restore` at dei øvre grensene aukar, at tala er positive og at totalen ikkje overstig grensa.

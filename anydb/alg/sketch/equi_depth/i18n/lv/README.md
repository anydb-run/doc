# Vienāda dziļuma histogramma

`equi_depth` samazina skaitliskos paraugus uz sakārtotiem spaiņiem, lai novērtētu viena punkta blīvumu, intervālu īpatsvaru un apvienoto fragmentu statistiku. Katrs spainis reģistrē augšējo robežu un skaitu, bet histogramma atsevišķi glabā minimālo vērtību.

## Fragmentu apvienošana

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

## Saskarnes izvēle

- `build` pieņem nesakārtotus paraugus, noņem nebeigtas vērtības un pēc tam tos sakārto vietas. `from_sorted` izmanto jau augošā secībā sakārtotus paraugus ar beigtām vērtībām. Vienādas augšējās robežas tiek apvienotas, tāpēc faktiskais spaiņu skaits var būt mazāks par maksimālo.
- `merge` ar diviem kursoriem secīgi virzās uz priekšu pēc augšējām robežām. Spaiņos kumulatīvo skaitu novērtē, pieņemot vienmērīgu sadalījumu, un pēc tam aprēķina starpības starp blakus spaiņiem. Apvienošanas laiks lineāri palielinās līdz ar ieejas spaiņu skaitu; tiek allokēta tikai rezultāta vieta. Kopējais skaits nemainās, taču atkārtota spaiņu sadalīšana samazina precizitāti, un apvienošanas secība var ietekmēt sadalījumu.
- `selectivity_eq` ar bināro meklēšanu nosaka spaini, kurā atrodas skaitliskā vērtība. Vienpunkta spainis atbilst tikai šim punktam; ja vērtība ir ārpus diapazona, tiek izmantots malas spaiņa blīvums. `selectivity_range` novērtē slēgtā intervāla aptveres īpatsvaru; trūkstošā gala gadījumā tas norāda uz neierobežotību.
- Minimālo vērtību un spaiņus nolasa ar `lower()` un `bucket_li()`. Tukšu histogrammu izveido ar `Histogram::default()`. Atjaunojot netukšu histogrammu, `restore` pārbauda, vai augšējās robežas aug, skaiti ir pozitīvi un kopējais apjoms nepārsniedz pārpildes robežu.

# Histogrami me thellësi të barabartë

`equi_depth` i ngjesh shembujt numerikë në kovë të renditura, për të vlerësuar dendësinë e pikave të vetme, përqindjet e intervaleve dhe statistikat e bashkimit të fragmenteve. Çdo kovë regjistron kufirin e sipërm dhe numrin, ndërsa histogrami e ruan veçmas vlerën minimale.

## Bashkimi i fragmenteve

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

## Ndërfaqet për zgjedhje

- `build` pranon shembuj të pa renditur, i heq vlerat jo të fundme dhe i rendit në vend. `from_sorted` përdor shembuj të fundme që janë renditur tashmë rritshëm. Kovët me të njëjtën kufi të sipërm bashkohen, ndaj numri real i kovëve mund të jetë më i vogël se kufiri maksimal.
- `merge` përdor dy tregues që përparojnë sipas kufijve të sipërm. Brenda çdo kove, numri i akumuluar vlerësohet duke supozuar shpërndarje të njëtrajtshme, pastaj llogariten diferencat ndërmjet kovëve fqinje. Koha e bashkimit rritet linearisht me numrin e kovëve hyrëse dhe alokohet vetëm hapësira për rezultatin. Numri i përgjithshëm mbetet i pandryshuar; rindarja në kovë humb saktësi, ndërsa rendi i bashkimit mund të ndikojë në shpërndarje.
- `selectivity_eq` përcakton me kërkim binar kovën ku ndodhet vlera. Një kovë me një pikë përputhet vetëm me atë pikë; kur vlera del jashtë intervalit, përdoret dendësia e kovës skajore. `selectivity_range` vlerëson përqindjen e mbuluar nga një interval i mbyllur; mungesa e njërit skaj tregon se ai është i pakufizuar.
- `lower()` dhe `bucket_li()` përdoren për të lexuar vlerën minimale dhe kovët. Një histogram i bosh krijohet me `Histogram::default()`. Gjatë rikthimit të një histogrami jo-bosh, `restore` kontrollon që kufijtë e sipërm të jenë rritshëm, numrat të jenë pozitivë dhe shumës të mos i tejkalojë kufiri.

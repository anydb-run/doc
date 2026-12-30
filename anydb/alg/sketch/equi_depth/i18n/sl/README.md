# Histogram enakih globin

`equi_depth` stisne numerične vzorce v urejene razrede, ki se uporabljajo za ocenjevanje gostote posameznih točk, deležev intervalov in statistike združevanja fragmentov. Vsak razred beleži zgornjo mejo in število, histogram pa ločeno shranjuje najmanjšo vrednost.

## Združevanje fragmentov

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

## Izbira vmesnika

- `build` sprejme neurejene vzorce, odstrani nekončne vrednosti in jih nato uredi na mestu. `from_sorted` posodbi vzorce končnih vrednosti, ki so že razvrščeni vzpenjajoče. Razredi z enako zgornjo mejo se združijo, zato je dejansko število razredov lahko manjše od zgornje meje.
- `merge` z dvema kazalnikoma postopoma napreduje po zgornjih mejah. Znotraj razreda se na podlagi enakomerne porazdelitve oceni kumulativno število, nato pa se izračuna razlika s sosednjim razredom. Čas združevanja linearno narašča s številom vhodnih razredov, dodeli pa se le prostor za rezultat. Skupna količina ostane nespremenjena; ponovno razvrščanje v razrede zmanjša natančnost, vrstni red združevanja pa lahko vpliva na porazdelitev.
- `selectivity_eq` z binarno poizvedbo določi razred, v katerem se nahaja numerična vrednost. Razred za posamezno točko se ujame le s to točko; zunaj območja se uporabi gostota robnega razreda. `selectivity_range` oceni delež pokritja zaprtega intervala; manjkajoči konec pomeni neomejenost.
- Z `lower()` in `bucket_li()` se berejo najmanjša vrednost in razredi. Prazen histogram se ustvari s `Histogram::default()`. Ob obnovitvi nepraznega histograma `restore` preveri, ali zgornje meje naraščajo, so števila pozitivna in skupna količina ne prekorači dovoljene meje.

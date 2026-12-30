# Histogramă cu adâncime egală

`equi_depth` comprimă eșantioanele numerice în intervale ordonate, pentru estimarea densității punctuale, a proporției intervalelor și a statisticilor de fuziune a fragmentelor. Fiecare interval înregistrează limita superioară și numărul de elemente, iar histograma stochează separat valoarea minimă.

## Fuziunea fragmentelor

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

## Interfețe utilizate

- `build` primește eșantioane nesortate, elimină valorile neterminate și le sortează pe loc. `from_sorted` utilizează eșantioane finite deja sortate în ordine crescătoare. Intervalele cu aceeași limită superioară sunt fuzionate, astfel încât numărul efectiv de intervale poate fi mai mic decât limita maximă.
- `merge` avansează secvențial prin limitele superioare, folosind doi indicatori. În interiorul fiecărui interval, se estimează numărul cumulativ pe baza unei distribuții uniforme, apoi se calculează diferențele dintre intervalele adiacente. Timpul de fuziune crește liniar cu numărul de intervale de intrare și se alocă spațiu doar pentru rezultat. Totalul rămâne neschimbat; reîmpărțirea intervalelor duce la pierderea preciziei, iar ordinea de fuziune poate influența distribuția.
- `selectivity_eq` localizează prin căutare binară intervalul în care se află valoarea numerică. Un interval unic corespunde doar acelui punct; dacă valoarea depășește intervalul, se utilizează densitatea intervalului de la margine. `selectivity_range` estimează proporția acoperită de un interval închis; capătul lipsă indică o limită nelimitată.
- Valoarea minimă și intervalele se citesc cu `lower()` și `bucket_li()`. O histogramă goală se creează cu `Histogram::default()`. La restaurarea unei histograme nevide, `restore` verifică dacă limitele superioare sunt în ordine crescătoare, dacă numerele de elemente sunt pozitive și dacă totalul nu produce depășire.

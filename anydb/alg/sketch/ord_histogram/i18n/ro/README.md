# Histogramă cu chei sortabile

`ord_histogram` procesează chei sortabile. O singură sortare obține frecvența, poziția originală și coeficientul de corelație al ordinii cheilor pentru fiecare cheie, iar permite construirea unei histograme cu un număr variabil de coșuri. Este potrivită pentru șiruri de octeți, numere întregi și chei compuse.

## Utilizare

Chei identice ajung întotdeauna în același coș. Chiar dacă un punct cald trece peste poziția țintă de delimitare a coșurilor, frecvența sa este păstrată integral.

```rust
use std::{
  num::NonZeroUsize,
  ops::Bound::{Included, Unbounded},
};

use ord_histogram::Ranked;

fn main() {
  let data = Ranked::new(vec![3, 1, 2, 2, 2]);
  let hist = data.histogram(NonZeroUsize::new(2).unwrap());
  assert_eq!(hist.selectivity_eq(&2), 0.6);
  assert_eq!(hist.selectivity_range(Included(&2), Unbounded), 0.8);
  assert_eq!(data.into_counts(), [(1, 1), (2, 3), (3, 1)]);
}
```

## Metode de estimare

- `Ranked::new` sortează cheile; pentru cheile egale se ia rangul mediu. Frecvențele sunt comprimate în același buffer, iar covarianța se acumulează pe grupuri. Coeficientul de corelație pentru un eșantion gol sau pentru valori constante este, prin convenție, unu.
- `histogram` ajustează ținta în funcție de numărul de rânduri rămase și de numărul de coșuri, fiecare coș păstrând cel puțin o cheie distinctă. Fiecare coș înregistrează cheile de la ambele capete și frecvențele acestora, numărul cumulativ de rânduri și numărul de valori distincte din coș.
- `selectivity_eq` localizează coșul prin căutare binară. Frecvențele de la capetele coșului sunt exacte, iar pentru golurile dintre coșuri se returnează zero. Pentru celelalte chei din coș se folosește frecvența medie după eliminarea celor două capete, ceea ce poate supraestima cheile inexistente.
- `selectivity_range` distinge intervalul deschis de cel închis prin intermediul `Bound`, iar problema se poate rezolva prin două căutări binare. Pentru coșuri complete și pentru capete cunoscute, calculul se face pe numărul real de rânduri. Când cheile furnizează doar o ordine, distanțele din interiorul coșului nu pot fi deduse; pentru o singură frontieră necunoscută se folosește rangul mediu din interior, iar pentru două frontiere diferite aflate în același coș se estimează întinderea așteptată pentru poziții uniforme. Pentru intervalele asimetrice sau înguste, numărul de coșuri ar trebui mărit sau trebuie păstrată numărarea exactă.

## Memorie și complexitate

Sortarea eșantionului are o complexitate de timp O(n log n), iar după sortare delimitarea în coșuri este liniară în funcție de numărul de chei distincte. Histograma copiază doar cheile de graniță, iar timpul de interogare este O(log b), unde b este numărul de coșuri. `into_counts` cedează bufferul de sortare. `retain_frequent` selectează mai întâi, apoi sortează, păstrând un prefix în ordinea descrescătoare a frecvențelor, iar pentru frecvențe egale în ordinea crescătoare a cheilor. Ambele păstrează capacitatea inițială; dacă rezultatele mici sunt păstrate pe termen lung, capacitatea poate fi redusă la nevoie.

## Frecvențe deja agregate

Când există deja frecvențe întregi pozitive, strict crescătoare după chei, histograma poate fi construită direct cu `Histogram::from_counts`. Timpul de execuție crește liniar cu numărul de chei distincte și nu se extinde în funcție de ponderi. O ordine incorectă, cheile duplicate, ponderile nule sau depășirea totalului duc la returnarea lui `None`.

`compact_counts` combină pe loc ponderile cheilor vecine în cheia maximă din grup, fiind potrivit pentru a limita spațiul de stocare pentru statistici cu domeniu limitat. Când capacitatea este mai mare decât unu, se păstrează cheia minimă și cheia maximă, iar ponderea totală rămâne neschimbată. Valoarea returnată este eroarea maximă cumulată a numărului de rânduri introdusă de această pasă de combinare. La mai multe compresări, limitele superioare ale erorilor trebuie acumulate. Ponderile obținute după compresie nu pot fi folosite ca frecvențe exacte pentru o cheie individuală.

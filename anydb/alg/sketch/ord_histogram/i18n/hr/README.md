# Histogram s uređenim ključevima

`ord_histogram` obrađuje ključeve koji se mogu poredati. Jednom sortiranjeom dobiva se učestalost svakog ključa, njegova izvorna pozicija i koeficijent korelacije s redoslijedom ključeva, a podržava se izgradnja histograma s različitim brojem sanduka. Pogodno je za bajtove nizove, cijele brojeve i složene ključeve.

## Uporaba

Isti ključevi uvijek ostaju u istom sanduku. Čak i kada vrući skup premosti ciljno mjesto podjela, njegova se učestalost u potpunosti zadržava.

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

## Metode procjene

- `Ranked::new` sortira ključeve, a ključevi istog ranga dobivaju prosječan red. Učestalosti se sažimaju u istom spremniku, a kovarijacija akumulira po grupama. Koeficijent korelacije za prazan uzorak i konstante po dogovoru iznosi jedan.
- `histogram` prilagođava cilj prema preostalom broju redaka i broju sanduka; svaki sanduk zadržava barem jedan jedinstveni ključ. Svaki sanduk bilježi ključ i učestalost na obje granice, kumulativni broj redaka i broj jedinstvenih vrijednosti u sanduku.
- `selectivity_eq` binarnim potraživanjem određuje sanduk. Učestalost na vrhovima sanduka točna je, a praznine između sanduka vraćaju nulu. Ostali ključevi u sanduku koriste prosječnu učestalost nakon uklonjenja oba vrha, što može precijeniti ključeve koji ne postoje.
- `selectivity_range` putem `Bound` razlikuje otvorene i zatvorene intervale; dva binarna potraživanja daju rješenje. Cijeli sanduci i poznate granice računaju se po stvarnom broju redaka. Kad ključevi imaju samo redoslijed, udaljenosti unutar sanduka ne mogu se izvesti; za jednu nepoznatu granicu uzima se srednji rang unutar sanduka, a kad se dvije različite granice nalaze u istom sanduku, procjenjuje se očekivana širina prema uniformnoj raspodjeli. Za kosene ili uske intervale treba povećati broj sanduka ili zadržati točne brojače.

## Memorija i složenost

Sortiranje uzorka traje O(n log n), a nakon sortiranja podjela u sanduke linearna je u broju jedinstvenih ključeva. Histogram kopira samo ključeve na granicama; upit traje O(log b), gdje je b broj sanduka. `into_counts` preuzima sortirani spremnik. `retain_frequent` prvo odabire, zatim sortira i zadržava prefiks po padajućoj učestalosti uz rastući redoslijed ključeva iste učestalosti. Oba zadržavaju izvorni kapacitet; kod dugotrajnog držanja malih rezultata kapacitet se po potrebi može smanjiti.

## Agregirane učestalosti

Kada su za strogo rastuće ključeve već poznate pozitivne cjelobrojne učestalosti, histogram se izravno gradi pomoću `Histogram::from_counts`. Trajanje raste linearno s brojem jedinstvenih ključeva, bez razvrštanja po težinama. Neredan redoslijed, ponovljeni ključevi, nulte težine ili prekomjerno zbrojno sumiranje vraćaju `None`.

`compact_counts` na mjestu spaja težine susjednih ključeva u najveći ključ u grupi, pogodno za ograničavanje prostora za statistiku u rasponu. Kada je kapacitet veći od jedan, zadržavaju se najmanji i najveći ključ, a ukupna težina ostaje nepromijenjena. Povratak predstavlja najveću kumulativnu grešku u broju redaka koju ova faza spajanja uvela. Kod višestruke kompresije treba akumulirati gornju granicu greške. Sažete težine ne mogu se koristiti kao točne učestalosti pojedinačnih ključeva.

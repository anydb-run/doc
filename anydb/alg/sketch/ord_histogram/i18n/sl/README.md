# Histograma uredljivih ključev

`ord_histogram` obravnava uredljive ključe. Z enim urejanjem določi frekvenco, prvotno pozicijo in korelacijski koeficient med ključem in njegovim vrstnim redom vsakega ključa ter omogoča izdelavo histograma z različnim številom razredov. Primeren je za nize bajtov, celoštevilske in sestavljene ključe.

## Uporaba

Isti ključi so vedno v istem razredu. Tudi če vroči ključi presegajo ciljno razdelitev na razrede, se njihova frekvenca ohrani v celoti.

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

## Metode ocenjevanja

- `Ranked::new` ključe uredi, pri enakih ključih pa uporabi povprečni rang. Frekvence stisne v istem pomnilniškem polju in po skupinah sešteva kovarianco. Korelacijski koeficient za prazne vzorce in konstante se po dogovoru določi na eno.
- `histogram` glede na preostalo število vrstic in število razredov prilagodi cilj tako, da vsak razred vsebuje vsaj en drugačen ključ. V vsakem razredu zabeleži ključe na obeh koncih in njuni frekvenci, kumulativno število vrstic ter število različnih vrednosti v razredu.
- `selectivity_eq` z binarno iskalno metodo določi razred. Frekvence na mejah razreda so natančne, v presledkih med razredi pa se vrne nič. Za druge ključe znotraj razreda se uporabi povprečna frekvenca po odstranitvi obeh mejnih ključev, zaradi česar se lahko frekvenca neobstoječih ključev preceni.
- `selectivity_range` z `Bound` loči odprte in zaprte intervale ter rešitev dobi z dvema binarnima iskanjema. Za celotne razrede in znane meje se izračun opravi na podlagi dejanskega števila vrstic. Če so ključi znani le po vrstnem redu, notranjih razdalj v razredu ni mogoče sklepati. Za eno neznano mejo se uporabi srednji rang znotraj razreda, če pa sta dve različni meji v istem razredu, se oceni pričakovana razpona pri enakomerni porazdelitvi. Pri nesorazmerjeni ali ozki porazdelitvi je treba povečati število razredov oziroma ohraniti natančno štetje.

## Pomnilnik in zahtevnost

Urejanje vzorca stane O(n log n), nato pa se razredi linearno določijo glede na število različnih ključev. Histogram kopira le mejne ključe, zato poizvedba stane O(log b), kjer je b število razredov. `into_counts` preda pomnilniško polje za urejanje. `retain_frequent` najprej izvaja izbiro in nato ureja ter po padajočem frekvenčnem redu in naraščajočem redu enakih ključev ohrani začetni del. Obe funkciji ohranjata prvotno prostornino; če se majhen rezultat dolgo obdrži, jo je mogoče po potrebi zmanjšati.

## Že združene frekvence

Če so frekvence ključev že podane kot strogo naraščajoče pozitivne celote, se histogram neposredno ustvari s `Histogram::from_counts`. Zahtevnost narašča linearno s številom različnih ključev in ne razširja podatkov glede na uteži. Neurejeni ali ponavljajoči se ključi, ničelne uteži ali preseganje skupnega števila povzročijo vrnitev `None`.

`compact_counts` na mestu združi uteži sosednjih ključev v največji ključ posamezne skupine, zato je primerno za shranjevanje statističnih podatkov z omejenim obsegom. Če je prostornina večja od ena, se ohranita najmanjši in največji ključ, skupna utež pa ostane nespremenjena. Vrnjena vrednost predstavlja največjo napako kumulativnega števila vrstic, ki jo je uvedla ta združitev. Pri večkratnem stiskanju je treba zgornjo mejo napak sešteti. Stisnjenih uteži ni mogoče uporabiti kot natančne frekvence posameznih ključev.

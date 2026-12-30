# Histogram usporiadaných kľúčov

`ord_histogram` spracúva usporiadateľné kľúče. Jedným usporiadaním získa frekvenciu každého kľúča, jeho pôvodnú pozíciu a korelačný koeficient poradia kľúčov; podporuje vytvorenie histogramu s rôznym počtom intervalov. Vhodný pre bytové reťazce, celé čísla a zložené kľúče.

## Použitie

Rovnaké kľúče sa vždy umiestnia do toho istého intervalu. Aj keď horúci bod prekračuje cieľovú hranicu intervalu, jeho frekvencia sa zachová v celom rozsahu.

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

## Metódy odhadu

- `Ranked::new` usporiada podľa kľúčov; rovnaké kľúče dostanú priemerné poradové pozície. Frekvencie sa komprimujú v rovnakom vyrovnávacom bloku a kovariancia sa sčítava podľa skupín. Korelačný koeficient pre prázdnu vzorku a konštantu sa podľa dohody nastaví na jednu.
- `histogram` upraví cieľ podľa počtu zostávajúcich riadkov a počtu intervalov; každý interval musí obsahovať aspoň jeden odlišný kľúč. Každý interval zaznamenáva kľúče a ich frekvencie na oboch koncoch, kumulatívny počet riadkov a počet odlišných hodnôt v intervale.
- `selectivity_eq` lokalizuje interval binárnym vyhľadávaním. Frekvencie na koncoch intervalu sú presné; v medzerách medzi intervalmi sa vráti nula. Pre ostatné kľúče v intervale sa použije priemerná frekvencia po odstránení oboch koncových kľúčov, čo môže viesť k nadhodnoteniu neexistujúcich kľúčov.
- `selectivity_range` pomocou `Bound` rozlišuje otvorené a uzavreté intervaly; dva binárne vyhľadávania stačia na vyriešenie. Celé intervaly a známe konce sa vypočítajú podľa skutočného počtu riadkov. Ak kľúče poskytujú iba poradie, vzdialenosť v intervale nemožno odvodiť; pri jednej neznámej hranici sa použije stredná poradová pozícia v intervale a pri dvoch odlišných hraniciach v tom istom intervale sa odhadne očakávaný rozsah podľa rovnomerného rozloženia. Pri šikmom alebo úzkom rozložení treba zvýšiť počet intervalov alebo zachovať presné počty.

## Pamäť a zložitosť

Usporiadanie vzorky stojí O(n log n), po usporiadaní sa intervaly vytvárajú lineárne podľa počtu odlišných kľúčov. Histogram kopíruje iba okrajové kľúče; dopyt stojí O(log b), kde b je počet intervalov. `into_counts` odovzdá vyrovnávací blok na usporiadanie. `retain_frequent` najprv vyberie a potom usporiada; zachová prefix podľa zostupujúcej frekvencie a vzostupného poradia pri rovnakej frekvencii. Obe metódy si zachovávajú pôvodnú kapacitu; pri dlhodobom uchovávaní malých výsledkov možno kapacitu podľa potreby zmenšiť.

## Agregované frekvencie

Ak už existujú frekvencie kľúčov tvoriace prísne rastúcu postupnosť kladných celých čísel, histogram sa dá priamo vytvoriť pomocou `Histogram::from_counts`. Čas spracovania rastie lineárne s počtom odlišných kľúčov; nevykonáva sa rozšírenie podľa váh. Nesprávne poradie, opakujúce sa kľúče, nulová váha alebo prekročenie celkového súčtu vedia k vráteniu `None`.

`compact_counts` na mieste zlúči váhy susediacich kľúčov s maximálnym kľúčom v skupine; je vhodné pri ukladaní štatistík s obmedzeným rozsahom. Ak je kapacita väčšia ako jedna, zachovajú sa minimálny a maximálny kľúč a celková váha zostane nezmenená. Návratová hodnota je maximálna chyba kumulatívneho počtu riadkov spôsobená touto fúziou. Pri opakovaných kompresiách treba sčítať horné hranice chýb. Váhy po kompresii nemožno použiť ako presné frekvencie jednotlivých kľúčov.

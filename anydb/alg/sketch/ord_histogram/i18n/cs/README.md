# Histogram uspořaděných klíčů

`ord_histogram` zpracovává řaditelné klíče. Jedním řazením získá frekvenci každého klíče, jeho původní pozice i korelační koeficient pořadí klíčů a umožňuje vytvořit histogram s různým počtem bucketů. Vhodné pro bytové řetězce, celá čísla a kompozitní klíče.

## Použití

Stejné klíče jsou vždy ve stejném bucketu. I když hotspot překročí cílové pozice dělení do bucketů, jeho frekvence zůstává plně zachycena.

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

## Odhadové metody

- `Ranked::new` seřadí podle klíčů; pro vyrovnané klíče se vezme průměrný rank. Frekvence se komprimují ve stejné bufferové oblasti, kovariance se akumuluje po skupinách. Korelační koeficient pro prázdný soubor i pro konstantu se podle úmluvy bere jako 1.
- `histogram` upravuje cíle podle zbývajícího počtu řádků a počtu bucketů; každý bucket si ponechá alespoň jeden odlišný klíč. Každý bucket zaznamenává klíče a frekvence na obou koncích, kumulativní počet řádků a počet odlišných hodnot v bucketu.
- `selectivity_eq` nachází bucket binárním vyhledáváním. Frekvence na koncích bucketu jsou přesné, mezery mezi buckety vrací 0. Pro ostatní klíče v bucketu se použije průměrná frekvence po odečtení obou konců, což může nadhodnotit klíče, které neexistují.
- `selectivity_range` rozlišuje otevřené a uzavřené intervaly pomocí `Bound`; k řešení stačí dvě binární vyhledávání. Celé buckety i známé konce se počítají podle skutečného počtu řádků. Pokud klíče mají pouze pořadovou informaci, vnitřní vzdálenosti bucketu nelze odvodit; jedna neznámá hranice vezme střední vnitřní rank, dvě různé hranice ve stejném bucketu se odhadují jako očekávaný rozsah při rovnoměrném rozložení. U šikmých nebo úzkých intervalů je vhodné zvýšit počet bucketů nebo zachovat přesné počty.

## Paměť a složitost

Řazení vzorku trvá O(n log n), po řazení se rozdělení do bucketů provádí lineárně podle počtu odlišných klíčů. Histogram kopíruje pouze klíče na hranicích, dotaz trvá O(log b), kde b je počet bucketů. `into_counts` předává vyrovnávací paměť pro řazení. `retain_frequent` nejprve provede výběr a poté řazení; zachovává předponu seřazenou sestupně podle četnosti, klíče se stejnou četností ve vzestupném pořadí. Obě metody zachovávají původní kapacitu; při dlouhodobém uchovávání malých výsledků lze kapacitu podle potřeby zmenšit.

## Agregované četnosti

Pokud jsou k dispozici kladné celočíselné četnosti pro klíče v přísně rostoucím pořadí, histogram se vytvoří přímo pomocí `Histogram::from_counts`. Časová náročnost roste lineárně s počtem odlišných klíčů a nedochází k rozbalení podle vah. Při neporaděných nebo duplicitních klíčích, nulové váze nebo překročení celkového součtu se vrátí `None`.

`compact_counts` na místě sloučí váhy sousedních klíčů do největšího klíče v dané skupině, což je vhodné pro omezení úložiště při statistice v rozsahu. Při kapacitě větší než jedna se zachovají minimální a maximální klíč, celková váha zůstává beze změny. Vratí se maximální chyba kumulativního počtu řádků způsobená tímto sloučením. Při opakovaném komprimování je třeba kumulovat horní mez chyby. Váhy po komprimaci nelze použít jako přesné četnosti jednotlivých klíčů.

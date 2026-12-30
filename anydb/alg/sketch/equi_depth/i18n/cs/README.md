# Histogram rovnoměrné hloubky

`equi_depth` komprimuje numerické vzorky do uspořádaných košů, které slouží k odhadu hustoty jednotlivých bodů, podílu intervalů a statistik sloučení fragmentů. Každý koš zaznamenává horní mez a počet prvků, histogram samostatně uchovává minimální hodnotu.

## Sloučení fragmentů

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

## Volba rozhraní

- `build` přijímá neuspořádané vzorky, odstraňuje nekonečné hodnoty a výsledky na místě seřadí. `from_sorted` využívá již vzestupně seřazené vzorky s konečnými hodnotami. Koše se stejnou horní mezí se sloučí, takže skutečný počet košů může být menší než stanovený strop.
- `merge` postupuje pomocí dvou ukazatelů podle horních mezí. Uvnitř košů odhaduje kumulativní počet za předpokladu rovnoměrného rozdělení a následně vypočítává rozdíly mezi sousedními koši. Čas potřebný ke sloučení roste lineárně s počtem vstupních košů a alokuje se pouze výstupní prostor. Celkový počet zůstává beze změny, přerozdělení do košů však snižuje přesnost a pořadí sloučení může ovlivnit rozdělení.
- `selectivity_eq` binárním vyhledáváním určí koš, do něhož daná numerická hodnota spadá. Koš obsahující jediný bod odpovídá pouze této hodnotě; pokud se hodnota nachází mimo rozsah, použije se hustota okrajového koše. `selectivity_range` odhaduje podíl pokrytí uzavřeného intervalu; chybějící konec označuje neomezený rozsah.
- Minimální hodnotu a koše lze načíst pomocí `lower()` a `bucket_li()`. Prázdný histogram se vytvoří voláním `Histogram::default()`. Při obnovování neprázdného histogramu funkce `restore` ověřuje, že horní meze rostou, počty jsou kladné a celkový součet nepřekračuje mez.

# Histogram rovnakej hĺbky

`equi_depth` komprimuje numerické vzorky do usporiadaných intervalov, ktoré slúžia na odhad hustoty jednotlivých bodov, podielu intervalov a štatistík zlúčených fragmentov. Každý interval zaznamenáva hornú hranicu a počet prvkov, pričom histogram samostatne uchováva minimálnu hodnotu.

## Zlúčenie fragmentov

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

## Výber rozhrania

- `build` prijíma neusporiadané vzorky, odstraňuje nekonečné a nedefinované hodnoty a následne ich triedi na mieste. `from_sorted` využíva už vzostupne usporiadané vzorky s konečnými hodnotami. Rovnaké horné hranice sa zlúčia, takže skutočný počet intervalov môže byť menší než stanovený strop.
- `merge` postupuje pomocou dvoch ukazovateľov podľa horných hraníc. V rámci jednotlivých intervalov odhaduje kumulatívny počet za predpokladu rovnomerného rozloženia a následne vypočítava rozdiely medzi susednými intervalmi. Čas potrebný na zlúčenie rastie lineárne s počtom vstupných intervalov a alokuje sa iba priestor pre výsledok. Celkový počet zostáva nezmenený, no opätovné rozdelenie do intervalov znižuje presnosť a poradie zlúčenia môže ovplyvniť rozloženie.
- `selectivity_eq` binárnym vyhľadávaním určuje interval, do ktorého patrí daná numerická hodnota. Interval obsahujúci jedinú hodnotu zodpovedá iba tomuto bodu; mimo rozsahu sa používa hustota okrajového intervalu. `selectivity_range` odhaduje podiel pokrytia uzavretého intervalu; chýbajúci koniec označuje neohraničenosť.
- Minimálnu hodnotu a jednotlivé intervaly načítate pomocou `lower()` a `bucket_li()`. Prázdny histogram vytvoríte pomocou `Histogram::default()`. Pri obnovení neprázdneho histogramu `restore` overí, či horné hranice rastú, počty sú kladné a celkový počet nepríde k prekročeniu kapacity.

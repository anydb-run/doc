# Võrdse sügavusega histogramm

`equi_depth` tihendab numbrilised näidised järjestatud koppidesse ühepunkti tiheduse, intervalli osakaalu ja ühendatud fragmentide statistika hindamiseks. Iga kott salvestab ülempiiri ja sageduse, histogramm aga eraldi miinimumväärtuse.

## Fragmentide ühendamine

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

## Liidese valik

- `build` võtab vastu järjestamata näidised, eemaldab mitte-lõplikud väärtused ja sorteerib kohapeal. `from_sorted` kasutab juba tõusvas järjekorras olevaid lõplikke näidiseid. Ühesugused ülempiirid ühendatakse, mistõttu võib tegelikuppide arv olla väiksem kui seadustatud maksimum.
- `merge` liigub kahe indikaatoriga ülempiiride järgi järjest edasi. Kapis hinnatakse ühtlase jaotuse eeldusel kumulatiivset sagedust ning arvutatakse naabruskopside vahed. Ühendamise aeg kasvab sisendkopside arvu järgi lineaarselt, eraldades ainult tulemuse jaoks ruumi. Üldarv jääb muutumatuks, uuesti koppidesse jaotamine kaotab täpsust ning ühendamise järjekord võib jaotust mõjutada.
- `selectivity_eq` lokaliseerib binaarotsinguga väärtuse koha kapis. Ühepunkti kott sobib ainult selle punktiga; vahemikust väljaspool kasutatakse servakapi tihedust. `selectivity_range` hindab suletud intervalli katvuse osakaalu; puuduv ots tähistab piiramatust.
- Miinimumväärtust ja kappe loetakse `lower()` ja `bucket_li()` abil. Tühja histogrammi loomiseks kasutatakse `Histogram::default()`. Mitte-tühja histogrammi taastamisel kontrollib `restore`, et ülempiirid on kasvavad, sagedused on positiivsed ning kogusumma ei ületa ülepiiri.

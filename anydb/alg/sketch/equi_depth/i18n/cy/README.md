# Histogram hydrefol

`equi_depth` yn cywasgu samplau rhifiadol yn sbwch trefnus, er mwyn amcangyfrif dwysedd un pwynt, cyfran ystod a ystadegau cyfuno ffragmennau. Mae pob sbwch yn cofio ei ffin uchaf a'i gyfrif, ac mae'r histogram yn cadw'r gwerth lleiaf ar wahân.

## Cyfuno ffragmennau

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

## Dewis rhyngwyneb

- `build` yn derbyn samplau heb eu trefnu, yn eu trefnu ar y safle ar ôl dileu gwerthoedd anfeidrol. `from_sorted` yn defnyddio samplau cyfyngedig sydd eisoes wedi'u trefnu'n esgynnol. Bydd ffiniau uchaf yr un fath yn cael eu cyfuno, felly gall nifer gwirioneddol yr sbwch fod yn llai na'r uchafswm.
- `merge` yn symud ymlaen yn dilyn y ffiniau uchaf gyda dau gylchdro. Y tu mewn i bob sbwch, mae'n amcangyfrif y cyfrif cronni ar sail dosraniad unffurf, ac yna'n cyfrifo gwahaniaethau rhwng sbwch cyfagos. Mae amser y cyfuno'n cynyddu'n llinol â nifer yr sbwch mewnbwn, ac dim ond gofod y canlyniad a neilltuir. Mae'r cyfanswm yn aros yr un fath; bydd ail-fuddsoddi sbwch yn colli cywirdeb, a gall trefn y cyfuno effeithio ar y dosraniad.
- `selectivity_eq` yn leoli'r sbwch lle mae'r gwerth trwy chwilio deuaidd. Mae sbwch un pwynt yn cyfateb i'r pwynt hwnnw yn unig; pan fydd y gwerth y tu hwnt i'r ystod, defnyddir dwysedd yr sbwch ymylol. `selectivity_range` yn amcangyfrif cyfran oruchwyl ystod gau; mae pen coll yn dynodi bod yr ystod heb ei chyfyngu.
- Defnyddiwch `lower()` a `bucket_li()` i ddarllen y gwerth lleiaf a'r sbwch. Crëir histogram gwag gyda `Histogram::default()`. Wrth adfer histogram nad yw'n wag, mae `restore` yn gwirio bod y ffiniau uchaf yn esgynnol, bod y cyfrifon yn bositif, a bod y cyfanswm heb orlifio.

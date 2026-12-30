# Histogramm co-dhòmhnachd

`equi_depth` a' dùmhlachadh shampaill nan luachan gu buidhnean òrdaichte, airson dùmhlachd puing shingilte, co-rèire raon, agus staitistig nan co-aonadh phàirtean a mheas. Tha gach buidheann a' clàradh crìoch àrd agus cunntas, agus tha an histogramm a' glèidheadh an luach as ìsle fa leth.

## Co-aonadh phàirtean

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

## Taghadh an eadar-aghaidh

- `build` a' gabhail shampaill gun òrdugh, a' toirt air falbh luachan neo-chrìochnaichte an uair sin gan òrdachadh san àite. `from_sorted` a' gabhail fàis air shampaill chrioscichte a tha mar-thà ann an òrdugh àrdachaidh. Thèid crìochan àrda co-ionann a cho-aonadh, agus faodaidh an àireamh fhìor de bhuidhnean a bhith nas lugha na an uachdar.
- `merge` a' gluasad air adhart le dà chomharra a rèir nan crìochan àrda. Taobh a-staigh gach buidheann, thathar a' measadh cunntasan cruinnichte a rèir sgaoileadh co-ionann, an uair sin a' dèanamh diofar eadar na buidhnean ri taobh a chèile. Tha an ùine aig a' cho-aonadh a' fàs gu loidhneach le àireamh nam buidhnean a-steach, agus thèil àite airson an toraidh a ghabhail a-mhàin. Tha an t-iomlan gun atharrachadh; bidh ath-bhuidheannachadh a' call mionaideachd, agus faodaidh òrdugh a' cho-aonaidh buaidh a dhèanamh air an sgaoileadh.
- `selectivity_eq` a' cleachdadh lorgaidh dà-chuibhreann gus am buidheann anns a bheil an luach a lorg. Chan eil buidheann puing shingilte a' freagairt ach ris a' phuing sin; nuair a tha e taobh a-muigh na raoin, thathar a' leantainn dùmhlachd a' bhuidhinn oirre. `selectivity_range` a' measadh co-rèire còmhdh an raoin dhùinte; nuair a tha aon cheann a dhìth, tha e a' ciallachadh nach eil crìoch ann.
- Cleachd `lower()` agus `bucket_li()` gus an luach as ìsle agus na buidhnean a leughadh. Cruthaich histogramm falamh le `Histogram::default()`. Nuair a tha histogramm neo-fhalamh a' tòradh, nì `restore` dearbhadh gu bheil na crìochan àrda ag àrdachadh, gu bheil na cunntasan deimhinneach, agus nach tèid an t-iomlan thairis air a' chuingealachadh.

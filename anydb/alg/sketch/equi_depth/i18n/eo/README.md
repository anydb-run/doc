# Egalprofunda histogramo

`equi_depth` kunpremas nombrajn specimenojn en ordigitajn ujojn por taksi unupunktan densecon, proporciojn de intervaloj kaj statistikojn de kunfanditaj fragmentoj. Ĉiu ujo registras supran limon kaj nombron; la histogramo aparte konservas la minimumon.

## Kunfandi fragmentojn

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

## Elektu interfacon

- `build` ricevas neordigitajn specimenojn, forigas nefiniajn valorojn kaj poste ilin surloke ordigas. `from_sorted` uzas jam kreske ordigitajn finiajn specimenojn. Samaj supraj limoj estas kunfandataj, do la efektiva nombro de ujoj povas esti malpli ol la maksimuma limo.
- `merge` progresigas du kursorojn laŭ la supraj limoj. En ĉiu ujo ĝi taksas la kumulativan nombron laŭ unuforma distribuo, poste kalkulas la diferencojn inter najbaraj ujoj. La kunfanda tempo kreskas lineare kun la nombro de eniraj ujoj; oni asignas spacon nur por la rezulto. La totalo restas senŝanĝa, sed nova uja dividado perdas precizecon, kaj la ordo de kunfando povas influi la distribuon.
- `selectivity_eq` per duona serĉo determinas, en kiu ujo troviĝas la nombro. Unupunkta ujo kongruas nur kun tiu punkto; kiam la valoro estas ekster la intervalo, oni uzas la densecon de la randa ujo. `selectivity_range` taksas la kovratecon de fermita intervalo; mankanta flanko indikas senlimecon.
- Uzu `lower()` kaj `bucket_li()` por legi la minimumon kaj ujojn. Malplenan histogramon oni kreas per `Histogram::default()`. Restarigante ne-malplenan histogramon, `restore` kontrolas, ĉu la supraj limoj kreskas, ĉu la nombroj estas pozitivaj kaj ĉu la totalo ne superfluas.

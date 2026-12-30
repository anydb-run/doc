# Histogramo de ordataj ŝlosiloj

`ord_histogram` traktas ordregeblajn ŝlosilojn. Unuordo donas la frekvon, la originalan pozicion kaj la korelacian koeficienton de la ŝlosila ordo de ĉiu ŝlosilo, kaj subtenas la konstruon de histogramoj kun diversaj nambroj da korboj. Taŭgas por bajtojlingoj, entjeroj kaj miksitaj ŝlosiloj.

## Uzado

Samaj ŝlosiloj ĉiam troviĝas en la sama korbo. Eĉ se varmpunkto transsaltas la celan korbobordon, ĝia frekvenco plene konserviĝas.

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

## Metodo de takso

- `Ranked::new` ordigas laŭ ŝlosiloj; ŝlosiloj kun sama rango prenas la mezan rangon. En la sama bufero la frekvencoj kompresiĝas, kaj kovariantoj akumuliĝas laŭ grupoj. La korelacia koeficiento de malplena specimeno kaj konstantoj estas konvencie unu.
- `histogram` adaptas la celon laŭ restantaj linionombroj kaj korbojnombro; ĉiu korbo tenas almenaŭ unu malsaman ŝlosilon. Ĉiu korbo registras la ŝlosilojn kaj frekvencojn ĉe ambaŭ randoj, la kumulajn linionombrojn kaj la nombron de malsamaj valoroj ene de la korbo.
- `selectivity_eq` trovas la korbon per dividada serĉo. La frekvencoj de korborandoj estas ekzaktaj; la spacoj inter korboj donas nulojn. Aliaj ŝlosiloj ene de korbo uzas la mezan frekvencaron post forigo de la du randoj, kio povas konduki al supertaksado de neekzistantaj ŝlosiloj.
- `selectivity_range` distingas malfermitajn kaj fermitajn intervalojn per `Bound`; du dividaj serĉoj sufiĉas por solvi. Tuta korbo kaj konataj randoj kalkulatas laŭ realaj linionombroj. Se ŝlosiloj havas nur sekvon, la distanco ene de korbo ne estas inferebla; unu nekonata rando prenas la mezan internan rangon, kaj du malsamaj randoj ene de la sama korbo taksiĝas laŭ la atendata spano de uniforma pozicio. Skosaj aŭ etaj intervaloj postulas pli da korboj aŭ ekzaktajn nombrojn.

## Memoro kaj komplekseco

La specimena ordo daŭras O(n log n); post la ordo la korbobrandado estas lineara laŭ la nombro da malsamaj ŝlosiloj. La histogramo kopias nur limaj ŝlosiloj; interiro daŭras O(log b), kie b estas la korbojnombro. `into_counts` transdonas la ordan buferon. `retain_frequent` elektas antaŭ ol ordigi, kaj konservas antaŭparton laŭ frekvenca malkresko, kaj ŝlosiloj kun sama frekvenco laŭ kresko. Ambaŭ konservas la originan kapablecon; longdaŭra teno de malgrandaj rezultoj eblas malpligrandigi laŭ bezono.

## Agregataj frekvencoj

Se ekzistas strikte kreskantaj pozitivaj entjervaraj frekvencoj laŭ ŝlosiloj, `Histogram::from_counts` rekta konstruas la histogramon. Daŭro kreskas lineare laŭ la nombro da malsamaj ŝlosiloj, sen disvolvi laŭ pezoj. Mallertaj, duplikataj ŝlosiloj, nulaj pezoj aŭ supra limo de sumo ĉiuj donas `None`.

`compact_counts` enloke kunfuzas la pezojn de najbaraj ŝlosiloj al la plej granda ŝlosilo de la grupo, taŭga por limi la stokovolumon de intervala statistiko. Se la kapacito estas pli ol unu, la plej malgranda kaj la plej granda ŝlosiloj konserviĝas; la totala pezo restas senŝanĝa. La revena valoro estas la maksimuma kumulativa linieraro enkondukita per ĉi-tura kunfuzado. Pluraj kompresiĝoj postulas kumuladon de la kumulativa erara superrando. Postkunfuzitaj pezoj ne uzeblas kiel ekzaktaj frekvencoj de sola ŝlosilo.

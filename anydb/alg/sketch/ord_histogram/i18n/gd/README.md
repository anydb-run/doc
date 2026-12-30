# Histogram de chlàran òrdaichte

`ord_histogram` a' làimhseachadh clàran a ghabhas òrdachadh. Le aon òrdachadh, gheibhear tricead gach clàir, a shuidheachadh tùsail, agus co-ghaol òrduigh nan clàran; tha e a' toirt taic do bhith a' togail histogram le àireamh eadar-dhealaichte de bhinnichean. Tha e freagarrach airson sreathan bhìod, slàna-àireamhan, agus clàran co-dhèanta.

## Cleachdadh

Bidh an aon chlàr an-còmhnaidh anns an aon bhinn. Fiù 's ma chrosaidh puing teth suidheachadh nam binnichean targaid, cumaidh e an tricead gu tur.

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

## Dòighean tuairmseachaidh

- `Ranked::new` a' òrdachadh a rèir nan clàran, agus a' gabhail cuibheas nan rangan airson clàran co-ionann. Tha triceadan air an comharrachadh anns an aon bhùth-choimeas, agus cuirtear co-chaochladh ris a rèir buidhne. Airson sampall falamh no luach cunbhalach, gabhar ri co-ghaol de aon a rèir a' chùmhnaint.
- `histogram` a' dèanamh atharrachadh air an t-amar a rèir àireamh nan loidhnichean a tha air fhàgail agus àireamh nam binnichean, le co-dhiù aon chlàr eadar-dhealaichte anns gach binn. Clàraichidh gach binn na clàran agus triceadan aig an dà cheann, an àireamh loidhnichean cruinnichte, agus àireamh nan luachan eadar-dhealaichte taobh a-staigh a' bhinn.
- Tha `selectivity_eq` a' lorg a' chiste le dà-rèim. Tha tricead nan crìoch aig gach ciste mionaideach, agus thilleas fàidh eadar cisteanna neoni. Tha iuchraich eile anns a' chiste a' cleachdadh a' mheadhain tricead às deidh na dà chrìoch a dhiùraicheadh, agus 's dòcha gun measadh ro àrd a bhith ann airson iuchrach nach eil ann.
- Tha `selectivity_range` a' sgaradh eadar eadar-ama fosgailte agus dùinte tro `Bound`, agus faodar a fhuasgladh le dhà dhà-rèim. Thathar a' tomhas ciste slàn agus crìoch aithnichte le àireamh fhìor shreathan. Nuair nach eil ach òrdugh aig iuchraich, chan urrainn astar taobh a-staigh an chiste a dhearbhadh; ghabhaidh raon meadhanach ann an crìoch neo-aithnichte, agus nuair a tha dà chrìoch eadar-dhealaichte anns an aon chiste, thèid an t-astar a thomhas a-rèir suidheachaidh aon-chothromach. Bu chòir barrachd cisteanna a chur ris airson eadar-ama tàilte no àraid, no cunntas mionaideach a chumail.

## Cuimhne agus iom-fhillteachd

Tha òrdachadh an t-seampaid a' gabhail O(n log n), agus às deidh an òrdachaidh, thèid cisteanna a roinn gu sreathach a-rèir àireamh nan iuchrach eadar-dhealaichte. Chan eil an dealbh-chumha a' copadh ach iuchraich crìoch, agus tha ceist a' gabhail O(log b), far a bheil b na àireamh cisteanna. Tha `into_counts` a' seul buafar an òrdachaidh. Tha `retain_frequent` a' taghadh an toiseach an uairsin a' h-òrdachadh, a' cumail ro-ràtha a-rèir tricead tuiteamach, iuchraich co-ionann tricead a' sìor-dhìreadh. Tha an dà chumail a' cumail an t-ùill as tùsail, agus nuair a chumaidh tu toradh beag airson ùine mhòr, faodar an ùill a lùghdachadh aig fèin-riaghard.

## Triceadan air an cruinneachadh

Nuair a tha triceadan slàn-àireamh dearbhte a' sìor-dhìreadh gu deimhinneach anns na h-iuchraich, cleachd `Histogram::from_counts` gus dealbh-chumha a chruthachadh gu dìreach. Tha an ùine a' fàs gu sreathach le àireamh nan iuchrach eadar-dhealaichte, chan eil e ga leudachadh a-rèir cuideim. Thilleas `None` airson mì-òrdugh, iuchraich dualach, cuideam naidhe, no iomlan a' teàrdadh thar na crìche.

Tha `compact_counts` a' cruinneachadh cuideim nan iuchrach ri taobh a chèile ris an iuchrach as motha sa bhuidhne, anns an àite fhèin, a tha freagarrach airson stòradh cunntas ann an raon cuingeachail. Nuair a tha an ùill nas motha na aon, chumaidh e an iuchrach as lugha agus as motha, agus chan eil an t-suim cuideim ag atharrachadh. Is e an luach a thillear an mearachd as motha cruinneachail aig àireamh sreathan a chaidh a thogail leis an aonachadh seo. Airson barrachd aonachaidhean, feumaidh tu crìoch as àirde na mearachd a chruinneachadh. Chan urrainn cuideam air a chruinneachadh a chleachdadh mar thricead mionaideach airson aon iuchrach.

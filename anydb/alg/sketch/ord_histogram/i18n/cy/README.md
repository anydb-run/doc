# Histogram allweddi trefnus

Mae `ord_histogram` yn trin allweddi y gellir eu trefnu. Mewn un daith drefnu, mae'n cael amlder pob allweddi, ei safle gwreiddiol a chyfernod perthynas y safle â threfn yr allweddi, ac mae'n cefnogi creu histogramau â nifer wahanol o fwcedi. Mae'n addas ar gyfer byteddi, cyfanrifau ac allweddi cyfansawdd.

## Defnydd

Mae allweddi unig unig bob amser yn cael eu rhoi i'r un bwced. Hyd yn oed os yw allweddi poblogaidd yn croesi safle'r bwcedi targed, mae eu hamlder yn cael ei gadw'n gyfan gwbl.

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

## Dulliau amcangyfrif

- Mae `Ranked::new` yn trefnu yn ôl allweddi, ac yn gymesur rheng cyfartalog ar gyfer allweddi cyfartal. Mae'n cywasgu amlderion yn yr un byffer ac yn cronni cydamrywiant yn grwpiau. Ar gyfer samplau gwag a chysonion, rhoddir cyfernod perthynas o un yn ôl y cydnabod.
- Mae `histogram` yn addasu'r targed yn ôl nifer y rhesi sy'n weddill a nifer y bwcedi, gan sicrhau bod pob bwced yn cadw o leiaf un allweddi wahanol. Mae pob bwced yn cofnodi allweddi ac amlder ar y ddau derfyn, nifer casgladwy o resau, a nifer y gwerthoedd gwahanol y tu mewn i'r bwced.
- Mae `selectivity_eq` yn defnyddio chwilio deuaidd i leoli bwced. Mae amlder terfynau'r bwced yn uniongyrchol, ac mae bylchau rhwng bwcedi'n dychwelyd sero. Defnyddir cyfartaledd amlder ar ôl tynnu'r ddau derfyn ar gyfer allweddi eraill y tu mewn i fwced, sy'n gallu oramcangyfrif allweddi nad ydynt yn bodoli.
- Mae `selectivity_range` yn gwahaniaethu rhwng cyfyngiadau agored a chau drwy `Bound`, ac mae angen ddwy ddaith chwilio deuaidd i'w ddatrys. Cyfrifir bwcedi cyfan a therfynau hysbys yn ôl nifer y resau gwirioneddol. Pan fo gan allweddi drefn yn unig, ni ellir ddamcaniaethu pellteroedd y tu mewn i fwced; ar gyfer un ffin anhysbys, defnyddir y rheng ganol y tu mewn; ac os yw dau derfyn gwahanol yn yr un bwced, cyfrifir y bwlch disgwyliedig ar ddyletundeb safle unffurf. Dylid cynyddu nifer y bwcedi ar gyfer cyfaint gogwyddiedig neu gyfyngiadau cul, neu gadw cyfrifon manwl.

## Cof a chymhlethdod

Mae trefnu'r sampl yn cymryd O(n log n), ac ar ôl trefnu, rhennir y bwcedi'n llinol yn ôl nifer yr allweddi gwahanol. Dim ond allweddi'r terfynau y mae'r histogram yn eu copïo, ac mae ymholiadau'n cymryd O(log b), lle mae b yn nifer y bwcedi. Mae `into_counts` yn trosglwyddo'r byffer trefnu. Mae `retain_frequent` yn dewis yn gyntaf ac yna'n trefnu, gan gadw'r rhagflas yn ôl amlder mewn trefn ostyngol ac allweddi â'r un amlder mewn trefn esgynnol. Mae'r ddau yn cadw'r gallwedd wreiddiol; os yw canlyniadau bach yn cael eu cadw am gyfnod hir, gellir lleihau'r gallwedd pan fo angen.

## Amlderion wedi'u casglu

Pan fo amlderion cyfanrifau positif yn cynyddu'n llym yn ôl allweddi eisoes ar gael, defnyddir `Histogram::from_counts` i adeiladu'r histogram yn uniongyrchol. Mae'r amser yn cynyddu'n llinol â nifer yr allweddi gwahanol, heb ehangu yn ôl pwysau. Os yw'r trefn yn anhrefnus, os oes allweddi ailadroddus, os yw pwysau'n sero, neu os yw'r cyfanswm yn fwy na'r terfyn, dychwelir `None`.

Mae `compact_counts` yn uno pwysau allweddi cyfagos i'r allweddi fwyaf yn y grŵp yn y lle, sy'n addas ar gyfer storio ystadegau â chynhwysedd cyfyngedig. Pan fo'r gallwedd yn fwy na un, cadwir y allweddi lleiaf a'r fwyaf, a chadwir y cyfanswm pwysau heb newid. Y gwerth a ddychwelir yw'r camgymeriad uchaf casgladwy mewn nifer y resau a achoswyd gan y cyfuniad hwn; mae angen cronni terfyn uchaf y camgymeriadau ar draws sawl crynhoi. Ni ellir defnyddio'r pwysau wedi'u crynhoi fel amlder manwl ar gyfer un allweddi.

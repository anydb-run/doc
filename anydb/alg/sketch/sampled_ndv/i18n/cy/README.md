# Cyfrif gwrthdwblygu llifo

Derbynir hashiau 64-bit wedi'u dosbarthu'n gyfartalog gan `sampled_ndv`, ac mae'n cadw samplau hyd y terfyn cynhwysedd. Mae'n addas ar gyfer cyfrif nifer ymwelwyr, allweddau mynegai neu fathau digwyddiad mewn cyfranau.

## Defnydd

Mae gan ddau gyfran rai allweddau cyffredin. Ar ôl cyfuno, caiff pob hash ei gyfrif unwaith yn unig.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Manwldeb a chyfuno

Cyn i'r cynhwysedd gael ei drysu am y tro cyntaf, mae'r canlyniad yn hafal i nifer yr hashiau gwahanol. Mae gwrthdrawodau hash yn cyfuno allweddau gwahanol. Ar ôl trylwad y terfyn, mae'r gofyniad am sero cynnil yn isaf yn codi'n raddol; defnyddir y nifer cadw luosiedig â gwrthdro'r gyfradd samplu i amcangyfrif y nifer sail. Pan fo'r cynhwysedd yn fach iawn, gall y sampl fod yn wag, ac efallai y bydd y canlyniad yn sero hefyd. Peidiwch â mewnbwn niferoedd cynyddol yn uniongyrchol.

Mae cyfranau yn rhannu'r un cynhwysedd, codi allwedd, algorithm hash a heli. Mae `merge` yn cymryd amod samplu mwy llym ac wedyn gwrthdwblygu. Nid yw cyfuno'r un sampl dro ar ôl dro yn darllen cyfrif dyblyg.

Cadwch y cyflwr gyda `mask()` a `sample()`, nid yw dilyniant yr iteradu'n sefydlog. Mae `Sketch::restore` yn gwrthod mask isafol ddisgyrchol, hashiau dyblyg, hashiau nad ydynt yn bodloni'r amod samplu a snapshot sy'n mynd ymlaen yn ôl y cynhwysedd. Mae'r galwyr yn gyfrifol am gofnodi'r algorithm, y heli a'r cynhwysedd.

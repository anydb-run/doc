# Jimartina dûrketina herikbar

`sampled_ndv` hêşên 64-bitî yên bi belavbûna yekreng werdigire û li gorî sînorê kapasîteyê nimûneyan diparêze. Ji bo statîstîka temaşevanan, mifteyên indeksê an cureyên bûyeran li ser parçeyan guncaw e.

## Awayê bikaranînê

Di du parçeyan de hin mifteyên wekhev hene. Piştî yekkirinê, her hêş tenê carekê tê jimartin.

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

## Rastî û yekkirin

Pêşî ku kapasîte were derbaskirin, encam bi hejmara hêşên cuda re wekhev e. Pêkveçûna hêşan mifteyên cuda yek dike. Piştî derbaskirina sînorê, merca sifirên berdewam ên di bitên nizm de hêdî hêdî tê hişkkirin û hejmara bingehîn bi zêdekirina hejmara nimûneyên parastî bi berevajîya rêjeya nimûnegirtinê tê texmîn kirin. Dema kapasîte pir biçûk be, dibe ku nimûne vala be û encam jî sifir be. Hejmarên zêdebar rasterast venivîsin.

Parçe kapasîte, kodkirina mifteyan, algorîtmaya hêşkirinê û tohumek hevpar parve dikin. `merge` merca nimûnegirtinê ya hişktir digire û paşê dûrketinê pêk tîne. Yekkirina dubare ya heman nimûneyê dê jimartinê dubare neke.

Bi `mask()` û `sample()` rewşê biparêzin; rêza dubarekirinê ne diyarkirî ye. `Sketch::restore` maskên bitên nizm ên neberdewam, hêşên dubare, hêşên ku merca nimûnegirtinê pêk nayên û snapshotên ku kapasîteyê derbas dikin red dike. Lijneya bangker berpirsiyariya tomarkirina algorîtmayê, tohum û kapasîteyê digire ser xwe.

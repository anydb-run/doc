# Histograma mifteyên rêzkirî

`ord_histogram` mifteyên rêzbar pêvaj dike. Bi rêznameke yekcarî, ji bo her mifteyê frekans, cihê wê yê orîjînal û hevkorelasyona wê bi rêza mifteen re tê destxistin; herwiha dikare li gorî hejmarên cuda yên kovanan histograma were avakirin. Ji bo rêzikên byteyan, hejmarên tam û mifteyên pêkhatî guncaw e.

## Bikaranîn

Mifteyên heman her tim di heman kovayê de ne. Tewra ger xaleke germ sînorê kovaya hedef derbas bike jî, frekansa wê bi tevahî tê parastin.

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

## Rêbazên texmînê

- `Ranked::new` mifteyan li gorî nirxê wan rêz dike û ji bo mifteyên wekhev rêza navîn digire. Frekansan di heman bufferê de kompres dike û kovaryansan li gorî komên wan kom dike. Ji bo nimûneyên vala û hejmarên sabît, hevkorelasyon li gorî peymanê wek yek tê girtin.
- `histogram` li gorî hejmara rêzên mayî û hejmara kovanan hedefê sererast dike, bi awayekî ku her kovayê herî kêm yek mifteya cuda bihêle. Her kovayê mifteyên her du aliyên xwe û frekansên wan, hejmara rêzên komkirî û hejmara nirxên cuda di hundirê kovayê de tomar dike.
- `selectivity_eq` bi rêya dabeşkirina duqatî cihê kovayan diyar dike. Frekansên li seranserên kovayan rast in, lê ji bo valahiyên di navbera kovanan de sifir vedigere. Ji bo mifteyên din ên di hundirê kovayê de, frekansa navîn a piştî rakirina her du seranserên kovayê tê bikaranîn; ev yek dibe ku mifteyên tune bi awayekî zêde texmîn bike.
- `selectivity_range` bi `Bound` navberên vekirî û girtî ji hev cuda dike û bi du dabeşkirinên duqatî encamê dide. Ji bo kovayên tam û seranserên naskirî, hesabkirin li gorî hejmara rastîn a rêzan tê kirin. Dema mifte tenê rêzekê hebe, ji bo dûrahiyên di hundirê kovayê de encam derxistin ne gengaz e; ger tenê yek sînorê nenas hebe, rêza navîn a hundirê kovayê tê girtin, û ger du sînorên cuda di heman kovayê de bin, dûrahiya bendewarî ya li gorî cihbûna yekreng tê texmîn kirin. Ji bo navberên kêşandî an teng, divê hejmara kovanan were zêdekirin an jî hejmartinên rast bên parastin.

## Bîr û alozî

Rêzkirina nimûneyê O(n log n) dem digire; piştî rêzkirinê, dabeşkirina kovanan bi hejmara mifteyên cuda re bi awayekî xêzî pêş diçe. Histogram tenê mifteyên seranser kopî dike û dema lêpirsînê O(log b) digire, ku tê de b hejmara kovanan e. `into_counts` buffera rêzkirinê radest dike. `retain_frequent` pêşî hilbijartinê dike û paşê rêz dike; pêşgirêkê li gorî frekansê bi rêza daketî û ji bo frekansên wekhev bi rêza bilindbûyî diparêze. Her du jî kapasîteya orîjînal diparêzin; dema encamên biçûk ji bo demeke dirêj tên parastin, kapasîte dikare li gorî pêdiviyê were kêmkirin.

## Frekansên berê hatine komkirin

Dema ku frekansên hejmarên tam ên erênî bi awayekî hişk zêdebûyî bin, dikare rasterast bi `Histogram::from_counts` histogram were avakirin. Dema pêvajoyê bi hejmara mifteyên cuda re bi awayekî xêzî zêde dibe û li gorî giraniyan belav nabe. Rêzek ne rêzkirî, mifteyên dubare, giraniya sifir an jî zêdebûna hejmara giştî hemû `None` vedigerînin.

`compact_counts` giraniyên mifteyên cîran di cih de bi mifteya herî mezin a di komê de yek dike; ev ji bo parastina mîqdara daneyan di statîstîkên bi sînor de guncaw e. Dema kapasîte ji yekê mezintir be, mifteyên herî biçûk û herî mezin tên parastin û giştê giraniyê naguhere. Nirxa vegerandî xeletiya herî mezin a rêzên komkirî ye ku di vê dorê ya yekbûnê de derketiye. Ji bo çend dorpêçandinan, sînorê jorîn ê xeletiyê divê bê komkirin. Piştî dorpêçandinê, giraniyên encamî nikarin wek frekansên rast ên mifteyekê bên bikaranîn.

# Histagrami fyrir raðanlega lykla

`ord_histogram` vinnur úr raðanlegum lyklum. Með einni raðun fæst tíðni hvers lykils, upphafleg staða hans og fylgnistuðull milli lykilraðar og raðstöðu, auk þess sem unnt er að búa til histagrama með mismunandi fjölda bálka. Hentar fyrir bætistranga, heiltölur og samsetta lykla.

## Notkun

Sömu lyklar falla alltaf í sama bálk. Jafnvel þótt tíð lykill fari yfir bálkmark er tíðni hans í heild varðveitt.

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

## Áætlunaraðferðir

- `Ranked::new` raðar lyklum; lyklar í jafnröð fá meðalraðstöðu. Tíðnir eru þjappaðar saman í sama búferli og samfæribreyta tekin saman hóp fyrir hóp. Fylgnistuðull tómra úrtaka og stöðugra gilda er settur í eitt samkvæmt samkomulagi.
- `histogram` aðlagar markmið út frá fjölda eftirstandandi lína og fjölda bálka, þannig að hver bálkur innihaldi að minnsta kosti einn ólíkan lykil. Hver bálkur skráir lykla og tíðni á báðum endum, safnaðan línufjölda og fjölda ólíkra gilda í bálkinum.
- `selectivity_eq` leitar að bálki með tvíundarleit. Tíðni á bálkarendum er nákvæm; bil milli bálka skila núlli. Aðrir lyklar innan bálks nota meðaltíðni án tveggja endalykla, sem getur ofmettið tíðni lykla sem eru ekki til.
- `selectivity_range` greinir lokuð og opna bil með `Bound`; tveir tvíundarleitar næra til að leysa. Heil bálkar og þekktir endapunktar eru reiknaðir út frá raunverulegum línufjölda. Þegar lyklar búa aðeins yfir raðupplýsingum er ekki hægt að álykta fjarlægðir innan bálks. Ein óþekkt takmark notar miðraðraðstöðu innan bálksins; ef tveir ólíkir takmarkar falla í sama bálk er vænturbilið á jafndreifingu reiknað. Við skeifu eða þröng bil þarf að fjölga bálkum eða varðveita nákvæma teljingu.

## Minnisnotkun og flækjustig

Raðun úrtaksins tekur O(n log n) tíma; eftir raðun er flokkan línuleg í fjölda ólíkra lykla. Histagraminn afritar aðeins endalykla og fyrirspurn tekur O(log b) tíma, þar sem b er fjöldi bálka. `into_counts` færir yfir raðunarbúferlið. `retain_frequent` velur fyrst og raðar síðan; forskeyti er varðveitt eftir lækkandi tíðni og vaxandi raðstöðu lykla með sömu tíðni. Bæðar aðferðir varðveita upphaflegu gætið; ef litlar niðurstöður eru haldnar lengi má minnka gætið eftir þörfum.

## Samþjappaðar tíðnir

Þegar fyrir liggur tíðni jákvæðra heiltalna fyrir strangt vaxandi lykla er hægt að búa til histagrama beint með `Histogram::from_counts`. Tími eykst línulega með fjölda ólíkra lykla án þess að teygja eftir vægi. Óraðan, endurteknir lyklar, núllvægi eða yfirgengur á heildarfjölda skila `None`.

`compact_counts` sameinar vægi nálægra lykla inn í stærsta lykil hvers hóps á staðnum, sem hentar geymslu þegar tölfræðigreinar eru umfangsmarkaðar. Þegar rúmmálið er meira en eitt eru minnsti og stærsti lykillinn varðveittir og heildarvægið óbreytt. Afturkallunin er hámarkssamlagður röngin á fjölda lína sem sameiningin í þessari umferð veldur. Við fleiri en eina þjöppun þarf að safna saman efri mörkum rönganna. Vægi eftir þjöppun má ekki nota sem nákvæma tíðni fyrir einstakan lykla.

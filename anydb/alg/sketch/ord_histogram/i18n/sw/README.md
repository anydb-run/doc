# Histogramu ya Ufunguo Uliongelezwa

`ord_histogram` hushughulikia ufunguo unaoeleweza kupangwa. Upangaji mmoja hutoa marudio ya kila ufunguo, mahali pa awali, na kigezo cha uhusiano cha mpangilio wa ufunguo; pia huwezesha kujenga histogramu kwa idadi tofauti ya vijiko. Inafaa kwa mifuatano ya baiti, nambari kamili, na ufunguo changamano.

## Matumizi

Ufunguo uleule daima huwekwa kwenye kijiko kilekile. Hata ikiwa eneo la marudio mengi linavuka nafasi ya kawaida ya ugauni, marudio yake bado hahifadhiwa kikamilifu.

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

## Mbinu za Kukadiria

- `Ranked::new` hupanga kwa ufunguo; ufunguo uliobadilishana nafasi huchukua wastani wa nafasi. Hupunguza marudio katika bufferi moja, kisha hujumlisha kovariansi kwa makundi. Kwa sampuli tupu na thamani zisizobadilika, kigezo cha uhusiano huchukuliwa kuwa moja kulingana na makubaliano.
- `histogram` hurekebisha lengo kulingana na idadi ya mistari iliyosalia na idadi ya vijiko; kila kijiko hihifadhi angalau ufunguo mmoja tofauti. Kila kijiko hurekodi ufunguo na marudio ya sehemu mbili za mwisho, jumla ya mistari iliyokusanywa, na idadi ya thamani tofauti ndani ya kijiko.
- `selectivity_eq` hutambua kijiko kwa kutafuta kwa mbili. Marudio ya sehemu za mwisho za kijiko huwa sahihi; nafasi kati ya vijiko hurudisha sifuri. Kwa ufunguo mwingine ndani ya kijiko, hutumia wastani wa marudio baada ya kuondoa sehemu mbili za mwisho, jambo ambalo linaweza kukadiria kupita kiasi ufunguo usiopo.
- `selectivity_range` hutumia `Bound` kutofautisha vipindi vilivyofungwa na vilivyo wazi; suluhisho linapatikana kwa utafutaji wa mbili mara mbili. Vijiko vyote na sehemu zinazojulikana hahesabiwa kwa idadi halisi ya mistari. Ufunguo unapokuwa na mpangilio pekee, haiwezekani kukisia umbali ndani ya kijiko; mpaka mmoja usiojulikana huchukua nafasi ya wastani ndani ya kijiko, na mipaka miwili tofauti ikinakaa kwenye kijiko kilekile hukadiria upanuo unaotarajiwa kwa nafasi sambamba. Vipindi vilivyo upande mmoja au vidogo vinapaswa kuongezewa idadi ya vijiko, au hesabu sahihi zihifadhiwe.

## Kumbukumbu na Uchangamfu

Upangaji wa sampuli hutumia muda wa O(n log n); baada ya upangaji, vijiko hugawanywa kwa mstari kulingana na idadi ya ufunguo tofauti. Histogramu huchukua nakala za ufunguo wa mipaka pekee, na uchunguzi hutumia muda wa O(log b), ambapo b ni idadi ya vijiko. `into_counts` huhamisha bufferi ya upangaji. `retain_frequent` huchagua kwanza kisha hupanga; inahifadhi kiini kulingana na marudio kutoka kubwa hadi ndogo, na kwa ufunguo wenye marudio sawa kulingana na mpangilio wa kupanda. Zote mbili zinahifadhi uwezo wa awali; ikiwa matokeo madogo yanahifadhiwa kwa muda mrefu, uwezo unaweza kupunguzwa kadiri inavyohitajika.

## Marudio Yaliyokusanywa

Ikiwa tayari una marudio ya nambari kamili chanya zinazoongezeka kikamilifu kwa ufunguo, tumia `Histogram::from_counts` kujenga histogramu moja kwa moja. Muda unaongezeka kwa mstari kulingana na idadi ya ufunguo tofauti, na haigawii data kulingana na uzani. Ufunguo usiopangwa, ufunguo unaojirudia, uzani wa sifuri, au jumla inayozidi uwezo—yote hurudisha `None`.

`compact_counts` hujumuisha uzani wa ufunguo ulio karibu kwenye ufunguo mkubwa zaidi wa kila kijiko, hapa ile; hii inafaa kwa kuhifadhi takwimu zenye kikomo cha eneo. Ikiwa uwezo ni zaidi ya moja, hihifadhi ufunguo mdogo zaidi na mkubwa zaidi, huku jumla ya uzani isiyobadilika. Thamani inayorudishwa ni hitilafu ya juu zaidi ya mistari iliyokusanywa iliyosababishwa na ujumuishaji huo. Ujumuishaji mara kadhaa unahitaji kukusanya kikomo cha juu cha hitilafu. Uzani wa baada ya ujumuishaji hauwezi kutumiwa kuwakilisha marudio sahihi ya ufunguo mmoja.

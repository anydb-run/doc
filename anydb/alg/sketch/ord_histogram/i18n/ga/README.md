# Histogram eochracha ordaithe

`ord_histogram` próiseáil eochraí in-ordú. Le hordú amháin, faightear minicíocht gach eochrach, a suíomh bunaidh agus comhéifeacht comhghaolta a ord eochrach, agus tacaíonn le histograms le huimhreacha éagsúla de ghubán a bhunú. Oiliúnach do shraitheacha báite, slánuimhreacha agus eochraí chomhshuimigh.

## Úsáid

Tá eochraí comhionanna i gcónaí sa ghubán céanna. Fiú má thrasnaíonn spot teann suíomh ghubáin sprioc, coimeádtar a mhinicíocht go hiomlán.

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

## Modh measúnacháin

- Ordú eochrach ag `Ranked::new`, eochraí comhionanna a ghlacann raon meánach. Comhbhrú minicíochtaí sa mhuileann chéanna, cumasc covairianca de réir ghrúpa. I gcás sampla folamh nó tairisigh, glactar le haon mar chomhéifeacht comhghaolta de réir conbháistí.
- Cuir `histogram` sprioc in ord de réir líon na línte fágtha agus líon ghubán; coimeánn gach gubán ar a laghad eochraí éagsúla amháin. Taifeadann gach gubán eochraí agus minicíochtaí ag an dá dheasc, líon línte cúitigh agus líon luachanna éagsúla laistigh den ghubán.
- Suíonn `selectivity_eq` ghubán trí lorgú déanach. Tá minicíochtaí deascaí ghubán cruinn; ceannal eatarthu a ghabhann nialas. Úsáidtear minicíocht mheánach tar éis an dá dheasc a bhaint do eochraí eile laistigh den ghubán; d'fhéadfadh sé eochraí atá gan a bheith ann a mheas thar a n-ábhas.
- Aithníonn `selectivity_range` eatraí oscailte agus dúnta trí `Bound`; dhá lorgú déanach leor chun réiteach a fháil. Ríomhtar gubáin iomlána agus deascaí aithnithe de réir líon áirithe. Nuair nach bhfuil ach ordú ag eochraí, ní féidir fad isteach sa ghubán a fheachtáil. Glacann teorainn anaithnid amháin an raon meánach istigh; nuair atá dhá theorainn éagsúla sa ghubán céanna, meastar an tairseach meánach ag suíomhanna aonfhoirmeacha. Ba chóir líon ghubán a mhéadú do thréimhreas nó eatraí cúng, nó comhaireamh cruinn a choinneáil.

## Cuimhne agus castaid

Tógann ordú sampla O(n log n), agus roinnt ghubán líneach de réir líon eochracha éagsúla tar éh ordaithe. Ní dhéanann an histogram ach eochraí teorann a chóipeáil; tógann ceist O(log b), áit a bhfuil b ná líon ghubán. Seolann `into_counts` an buafair ordaithe. Roghnaíonn `retain_frequent` sula n-ordú, coimeádann sé réimse de réir minicíocht sa tréimhse íochtáin, eochraí comh-mhinicíochta sa tréimhse ardaithe. Coinníonn an dá cheann an toilleadh bunaidh; nuair a choinnítear toradh beag fad-éagais, féadfar é a shreabhadh de réir riachtanais.

## Minicíochtaí leatromaithe

Nuair atá minicíochtaí slánuimhreacha dearfacha ag méadú go daingean de réir eochrach, tógann `Histogram::from_counts` histogram go díreach. Méadaíonn an t-ama go líneach de réir líon eochracha éagsúla; ní fhorghéaraíonn sé de réir meáchain. Ceannal, eochraí déanach, meáchan nialasach nó sáraíocht iomláine ar aon chomhuimhir, agus `None` an toradh.

Comhcheanglaíonn `compact_counts` in áit meáchain eochracha comharsanacha leis an eochair is mó sa ghrúpa; oiliúnach do stóráil amhsaisteach teoranta. Nuair atá toilleadh níos mó ná aon, coimeánn sé an eochair is lú agus an eochair is mó; ní athraíonn meáchain iomlán. Is é earráid chomhcheangailte chumhachta cúitigh is mó a dhéanann an chomhcheangal seo an toradh a fhilleann. Is gá teorainn uachtarach earráide a chumasc le comhbhrú ilchúil. Ní féidir meáchain chomhbhrúite a úsáid mar mhinicíocht chruinn do eochair amháin.

# Gako ordenatuen histograma

`ord_histogram`-ek ordena daitezkeen gakoei egiten die kasu. Ordenaketa bakarrarekin lortzen dira gako bakoitzaren maiztasuna, jatorrizko posizioa eta gako-ordenarekiko korrelazio-koefizientea; ontzi-kopuru ezberdinetara egokitutako histogramak era ditzake. Baita-byte sorta, zenbaki osoak eta gako konposatuak egoki ditu.

## Erabilera

Gako berdinak beti ontzi berean jartzen dira. Gako bero batek ontzi-helburuko posizioa zeharkatzen badu ere, bere maiztasuna osorik mantentzen da.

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

## Estimazio-metodoa

- `Ranked::new`-ek gakoen arabera ordenatzen du, eta gako berdinen kasuan batezbesteko ranga hartzen du. Maiztasunak bufer berean konprimitzen ditu, eta kovariantza taldeka metatzen du. Lagin hutsen eta konstanteen korrelazio-koefizientea, hitzarmenaren arabera, bera da.
- `histogram`-ek geratzen diren errenkaden kopuruaren eta ontzien kopuruaren arabera egokitzen du helburua; ontzi bakoitzak gutxienez gako desberdin bat gorde behar du. Ontzi bakoitzak bi muturreko gakoen eta maiztasunen, errenkada metatuen kopuruaren eta ontzi barruko balio desberdinen kopuruaren informazioa erregistratzen du.
- `selectivity_eq`-ek bilaketa binarioaren bidez kokatzen ditu ontziak. Ontzi-muturreko maiztasunak zehatzak dira, eta ontzien arteko hutsuneetarako zero itzultzen du. Ontzi barruko gako besteei bi muturrak kendutako batezbesteko maiztasuna aplikatzen zaie; horrek gako ez daudenak gehiegizko estimazioan jar ditzake.
- `selectivity_range`-ek `Bound`-en bidez bereizten ditu tartea irekita ala itxia, eta bi bilaketa binariorekin kalkula daiteke. Ontzi osoetarako eta mutur ezagunetarako benetako errenkada-kopurua erabiltzen da. Gakoek ordena besterik ez badute, ezin da ontzi barruko distantziarik ondorioztatu; muga ezezagun bakarra dagoenean barruko ranga erdikoaren parekoa hartzen da, eta bi muga desberdin ontzi berean daudenean posizio uniformeko distantzia esperoaren arabera kalkulatzen da. Banaketa asimetrikoetarako edo tarte estuetarako ontzi gehiago erabili behar dira, edo zenbaketa zehatza gorde.

## Memoria eta konplexutasuna

Laginaren ordenaketak O(n log n) denbora behar du; ordenatu ondoren, gako desberdinen kopuruaren arabera ontzi linealki banatzen da. Histogramak muturreko gakoen kopia baino ez du egiten, eta bilaketa O(log b) denboran egiten da, non b ontzien kopurua den. `into_counts`-ek ordenaketa-buferra eskuratzen du. `retain_frequent`-ek lehenik hautatzen du eta gero ordenatzen; maiztasunaren arabera beheranzko ordenan, eta maiztasun berdinekoen kasuan goranzko ordenan, aurreko prefikoa gordeaz. Biak jatorrizko edukiera mantentzen dute; emaitza txikiak luzaroan gorde behar badira, beharren arabera murriztu daiteke.

## Maiztasun aurretik metatuak

Gakoaren arabera gogor igoeraz ordenatutako zenbaki osoen maiztasunak badira, `Histogram::from_counts` erabil daiteke zuzenean histograma bat sortzeko. Denbora gako desberdinen kopuruaren arabera hazten da linealki, eta ez da pisuen arabera zabaltzen. Ordena nahasiko gakoak, gako errepikatuak, zero-pisua edo guztizko kopuruaren gaindizainua gertatuz gero, `None` itzultzen du.

`compact_counts`-ek, bere lekuan, gako ondokoen pisuak taldeko gako handienean batzen ditu; eremua mugatzen duten estatistiken biltegiratze-kopurua murrizteko egokia da. Edukiera bat baino handiagoa denean gako txikiena eta handiena gorde egiten dira, eta pisu osoa aldatu gabe geratzen da. Itzulitako balioa bat-bateko konpresioan sartutako errenkada metatuen akats gehienaren muga da. Hainbat konpresio eginez gero, akatsaren goiko muga metatu behar da. Konpresio ondorengo pisuak ezin dira gako bakar baten maiztasun zehatz gisa erabili.

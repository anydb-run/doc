# Kārtotu atslēgu histogramma

`ord_histogram` apstrādā kārtojamas atslēgas. Veicot vienu kārtošanu, tiek noteikta katras atslēgas biežums, sākotnējā pozīcija un korelācijas koeficients ar atslēgu secību; iespējams arī izveidot histogrammu ar atšķirīgu klašu skaitu. Piemērota bitem, veseliem skaitļiem un saliktām atslēgām.

## Lietošana

Vienādas atslēgas vienmēr nonāk vienā klasē. Pat ja populārā vērtība pārklājas ar mērķa klases robežu, tās biežums tiek saglabāts pilnībā.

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

## Novērtēšanas metodes

- `Ranked::new` kārto atslēgas, bet vienādām atslēgām izmanto vidējo rangu. Biežums tiek saspiests vienā buferī, bet kovariācija tiek summēta pa grupām. Tukšai izlasei un konstantēm korelācijas koeficients pēc vienošanās tiek pieņemts vienāds ar vienu.
- `histogram` pielāgo mērķi atbilstoši atlikušajām rindām un klašu skaitam, katrā klasē saglabājot vismaz vienu atšķirīgu atslēgu. Katrai klasei tiek reģistrētas abas galējās atslēgas un to biežums, kumulatīvais rindu skaits un klasē esošo atšķirīgo vērtību skaits.
- `selectivity_eq` ar bināro meklēšanu nosaka klašu pozīcijas. Klašu galējpunktu biežums tiek noteikts precīzi, bet atstarpēs starp klasēm tiek atgriezts nulls. Pārējās atslēgas klasē tiek novērtētas, izmantojot vidējo biežumu pēc abu galējpunktu izslēgšanas, tāpēc neesošas atslēgas var tikt pārvērtētas.
- `selectivity_range` ar `Bound` atšķir atvērtus un slēgtus intervālus, un rezultātu var iegūt ar divām binārās meklēšanas reizēm. Pilnas klases un zināmos galējpunktus aprēķina pēc faktiskā rindu skaita. Ja atslēgām ir tikai secība, attālumus klasē nav iespējams noteikt; ja ir viena nezināma robeža, tiek izmantots iekšējais vidējais rangs, bet, ja abas atšķirīgās robežas atrodas vienā klasē, novērtējums tiek aprēķināts kā vienmērīgi sadalītas pozīcijas sagaidāmais diapazons. Slīpā vai šaurā sadalījumā klašu skaits jāpalielina vai arī jāsaglabā precīzi skaitījumi.

## Atmiņa un sarežģītība

Izlaases kārtošana prasa O(n log n) laiku, bet pēc kārtošanas klases tiek izveidotas lineāri atbilstoši atšķirīgo atslēgu skaitam. Histogramma kopē tikai robežatslēgas, un meklēšana prasa O(log b) laiku, kur b ir klašu skaits. `into_counts` nodož kārtošanas buferi. `retain_frequent` vispirms atlasa, pēc tam kārto un saglabā prefiksu pēc biežuma dilstošā secībā, bet pie vienāda biežuma — augošā atslēgu secībā. Abas metodes saglabā sākotnējo ietilpību; ilgstoši glabājot mazu rezultātu, to var samazināt pēc vajadzības.

## Jau apkopotie biežumi

Ja jau ir pieejami stingri augoši pozitīvi veseli skaitļi, kas apzīmē atslēgu biežumus, histogrammu var tieši izveidot ar `Histogram::from_counts`. Darbības laiks pieaug lineāri atbilstoši atšķirīgo atslēgu skaitam un neizvērš datus pēc svara. Ja dati nav kārtoti, atslēgas atkārtojas, svars ir nulls vai kopējais skaits pārsniedz pārstāvju iespējas, tiek atgriezts `None`.

`compact_counts` uz vietas apvieno blakus esošu atslēgu svarus ar lielāko atslēgu grupā; tas ir piemērots uzglabāšanas apjoma ierobežošanai statistikas vajadzībām. Ja ietilpība pārsniedz vienu, tiek saglabātas mazākā un lielākā atslēga, bet kopējais svars paliek nemainīgs. Atgrieztā vērtība ir maksimālā kumulatīvā rindu skaita kļūda, ko radījusi šī apvienošanas reize. Veicot vairākas saspiešanas, kļūdas augšējā robeža jāapkopo. Pēc saspiešanas iegūto svaru nevar izmantot kā precīzu atsevišķas atslēgas biežumu.

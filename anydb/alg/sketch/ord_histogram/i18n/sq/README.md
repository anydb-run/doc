# Histogrami i çelësave të renditur

`ord_histogram` i përpunon çelësat e renditshëm. Me një renditje të vetme, përcakton frekuencën e çdo çelësi, pozicionin fillestar dhe koeficientin e korrelacionit me rendin e çelësave, si dhe mundëson krijimin e histogramit me numra të ndryshëm grumbujsh. Është i përshtatshëm për vargje byte-ash, numra të plotë dhe çelësa të ndërthurur.

## Përdorimi

Çelësat e njëjtë vendosen gjithmonë në të njëjtin grumbull. Edhe kur një pikë e nxehtë kapërcen kufirin e grumbullit të synuar, frekuenca e saj ruhet plotësisht.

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

## Metodat e vlerësimit

- `Ranked::new` i rendit çelësat, dhe për çelësat e barabartë merr rendin mesatar. Frekuencat kompresohen brenda të njëjtit tamis, ndërsa kovarianca grumbullohet sipas grupeve. Për mostrat bosh dhe konstantet, koeficienti i korrelacionit merret të jetë një sipas marrëveshjes.
- `histogram` e përshtat objektivin sipas numrit të mbetur të rreshtave dhe numrit të grumbujve, duke siguruar që çdo grumbull të mbajë të paktën një çelës të ndryshëm. Për çdo grumbull regjistrohen çelësat në të dy skajet dhe frekuencat e tyre, numri i akumuluar i rreshtave dhe numri i vlerave të ndryshme brenda grumbullit.
- `selectivity_eq` përdor kërkimin binar për të lokalizuar grumbujt. Frekuencat në skajet e grumbujve janë të sakta, ndërsa hapësirat ndërmjet grumbujve kthejnë zero. Për çelësat e tjerë brenda grumbullit përdoret frekuenca mesatare pas heqjes së dy skajeve, çka mund ta mbivlerësojë praninë e çelësave që nuk ekzistojnë.
- `selectivity_range` dallon intervalet e hapura dhe të mbyllura përmes `Bound` dhe zgjidhet me dy kërkime binare. Grumbujt e plotë dhe skajet e njohura llogariten sipas numrit real të rreshtave. Kur çelësat kanë vetëm renditje, distancat brenda grumbullit nuk mund të nxirren; për një kufi të panjohur merret rendi i mesit të brendshëm, ndërsa kur dy kufij të ndryshëm ndodhen në të njëjtin grumbull, vlerësohet sipas zgjatimit të pritur në një shpërndarje të njëtrajtshme. Për shpërndarjet e pjerrëta ose intervalet e ngushta duhet të rritet numri i grumbujve ose të ruhen numërimet e sakta.

## Memoria dhe ndërlikimi

Renditja e mostrës kërkon kohë O(n log n), ndërsa pas renditjes grumbullimi sipas numrit të çelësave të ndryshëm bëhet në kohë lineare. Histogrami kopjon vetëm çelësat e skajeve, ndaj kërkimi kërkon kohë O(log b), ku b është numri i grumbujve. `into_counts` e transferon tamisin e renditjes. `retain_frequent` zgjedh fillimisht dhe pastaj rendit, duke ruajtur prefiksin sipas frekuencave në rend rëjtës dhe, për frekuenca të barabarta, sipas rendit rritës të çelësave. Të dyja metodat e ruajnë kapacitetin fillestar; kur rezultatet e vogla ruhen për një kohë të gjatë, kapaciteti mund të zvogëlohet sipas nevojës.

## Frekuenca të agreguara

Kur disponohen tashmë frekuenca të numrave të plotë pozitivë që rriten rreptësisht sipas çelësave, histogrami mund të ndërtohet drejtpërdrejt me `Histogram::from_counts`. Koha e ekzekutimit rritet linearisht me numrin e çelësave të ndryshëm dhe s'ngrihet sipas peshave. Renditja e çrregullt, çelësat e përsëritur, peshat zero ose mbipopullimi i numrit të përgjithshëm kthejnë `None`.

`compact_counts` bashkon në vend peshat e çelësave fqinjë me çelësin më të madh të grupit, duke e bërë atë të përshtatshme për ruajtjen e statistikave me fushë të kufizuar. Kur kapaciteti është më i madh se një, ruhen çelësi më i vogël dhe më i madh, ndërsa pesha e përgjithshme mbetet e pandryshuar. Vlera e kthyer është gabimi maksimal i akumuluar i numrit të rreshtave i shkaktuar nga ky cikël bashkimi. Për kompresime të shumëfishta, kufiri i sipërm i gabimit duhet të grumbullohet. Pas kompresimit, peshat nuk mund të përdoren si frekuenca të sakta për çelësin e veçantë.

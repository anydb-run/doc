# Vlerësimi i frekuencës me rrjedhë

`freq_sketch` përdor hapësirë fikse për të vlerësuar shfaqjet e çelësave në formë baitesh. Nuk kërkohet ruajtja e çelësave origjinalë; mbështet shkruarjen e numrit të përsëritjeve në një operacion dhe mund të bashkojë copa të ndryshme me të njëjtën konfigurim.

## Përdorimi

Shembull për numërimin e shfaqjeve të të njëjtit produkt në dy copa.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Zgjedhja e parametrave

- `Sketch<W, D>` përbëhet nga D rreshta, secili me W numërues pa shenjë, dhe zë 4 × W × D baitë hapësirë numëruese. Gjerësia e rreshtit duhet të jetë fuqi e dytë më e madh se një, ndërsa numri i rreshtave duhet të jetë pozitiv. Shuma e indekseve të të gjitha rreshtave përdor jo më shumë se 64 bitë; përmasat kontrollohen kohës së kompilimit.
- `add` dhe `estimate` llogarisin vetëm një hash për çelësin. Secili rresht përdor segmente bitësh jo mbivendosese për të zgjedhur pozicionet; gjatë kërkimit merret numërimi më i vogël nga të gjitha rreshtat. Përplasjet e hash-it mund ta shtojnë rezultatin. Me numër të pandryshueshëm rreshtash, zgjerimi i gjerësisë së rreshtave zakonisht i zvogëlon përplasjet.
- `add_hash` dhe `estimate_hash` ripërdorin hashe uniforme ekzistuese. Numrat e renditura rreshtazi nuk mund të përdoren drejtpërdrejt si hashe. Të gjitha copat, kërkimet dhe përditësimet duhet të përdorin të njëjtin kodim, algoritëm hash-i dhe farë.
- `merge` i mblodh vlerat sipas pozicionit; pesha e të njëjtit çelës brenda copave mblidhet. Bashkimet e përsëritura numërojnë dyfish. Kur një pozicion arrin `u32::MAX`, rritja ndalon; frekuencat që e tejkalojnë këtë vlerë mund të nënvlerësohen. `total` grumbullon në mënyrë të pavarur peshën e përgjithshme dhe ndalon së rrituri kur arrin `u64::MAX`.

Përditësimet dhe kërkimet çdo i hyjnë D pozicioneve, ndërsa bashkimi përshkon të gjithë tabelën e numërimit.

## Ruajtja dhe rikuperimi

`write` i shton një tamasi baitësh peshën e përgjithshme, gjerësinë e numërimit dhe numrin e grupeve. Çdo tetë pozicione shënohen me një bait që tregon vendet jozero; shkruhen vetëm vlerat jozero dhe tabela e plotë kodohet me kodim little-endian me një deri në katër baitë, sipas vlerës maksimale.

`read` lexon një pamje të plotë dhe verifikon gjatësinë si dhe peshën e secilit rresht. Pas ngopjes së numëruesve, shuma e rreshtave mund të jetë më e vogël se pesha e përgjithshme. Palja që thërret përgjigjet për shënimin e kufijve të pamjeve dhe për ruajtjen e numrit të rreshtave, gjerësisë së rreshtave, kodimit të çelësave dhe algoritmit të hash-it të pandryshuara. Pas rikuperimit, përditësimet dhe bashkimet mund të vazhdojnë.

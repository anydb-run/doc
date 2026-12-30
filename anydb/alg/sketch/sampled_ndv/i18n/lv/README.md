# Plūsmas deduplikācijas skaitīšana

`sampled_ndv` pieņem vienmērīgi sadalītus 64 bitu hešus un saglabā izlasi, nepārsniedzot tās ietilpības robežu. Piemērots apmeklētāju, indeksa atslēgu vai notikumu veidu statistikas apkopošanai fragmentos.

## Lietošana

Abiem fragmentiem ir daļēji sakritīgas atslēgas. Pēc apvienošanas katrs hešs tiek ieskaitīts tikai vienu reizi.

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

## Precizitāte un apvienošana

Līdz brīdim, kad ietilpība pirmo reizi tiek pārsniegta, rezultāts atbilst atšķirīgo hešu skaitam. Hešu sadursmju gadījumā dažādas atslēgas tiek apvienotas. Pēc ietilpības pārsniegšanas pakāpeniski tiek paaugstinātas prasības zemo bitu secīgajiem nullēm, un pamatkopas lielums tiek novērtēts, reizinot saglabāto elementu skaitu ar izlases biežuma apgriezto vērtību. Ja ietilpība ir ļoti maza, izlase var būt tukša un rezultāts arī var būt nulle. Neievadiet tieši augošus secības numurus.

Fragmenti izmanto vienādu ietilpību, atslēgu kodēšanu, hešēšanas algoritmu un sākuma vērtību. `merge` izmanto stingrākus izlases nosacījumus, pēc tam veic deduplikāciju. Vienas un tās pašas izlases atkārtota apvienošana nerada dubultu skaitīšanu.

Izmantojiet `mask()` un `sample()`, lai saglabātu stāvokli; iterācijas secība nav fiksēta. `Sketch::restore` noraida nesusīdus zemo bitu maskas, dubultotus hešus, hešus, kas neatbilst izlases nosacījumiem, un momentuzņēmumus, kuros pārsniegta ietilpība. Izsaucējs ir atbildīgs par algoritma, sākuma vērtības un ietilpības reģistrēšanu.

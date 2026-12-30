# Fluxu bidezko banaketa-zenbaketa

`sampled_ndv`-k uniformeki banatutako 64 biteko hashek jasotzen ditu, eta laginak edukiera-mugara arte gordetzen ditu. Egokia da fragmentuen arabera bisitariak, indize-klabeak edo gertaera-motak zenbatzeko.

## Erabilera

Bi fragmentuk klabe berdin batzuk partekatzen dituzte. Batzean, hashe bakoitza behin bakarrik zenbatzen da.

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

## Zehaztasuna eta batzea

Edukiera lehenengo aldiz gainditu aurretik, emaitza hashe desberdinen kopuruaren berdina da. Hashe-kolizioek klabe desberdinak batzen dituzte. Edukiera gainditu ondoren, beheko bitetan jarraian dauden zeroen kopuruaren eskura behin eta berriz areagotzen da, eta mantendutako kopurua laginketa-tasaren alderantzizkoarekin biderkatuz oinarri-kopurua estimatzen da. Edukiera oso txikia denean, lagina hutsik egon daiteke, eta emaitza ere zero izan daiteke. Ez sartu zuzenean zenbaki jarraian doazenak.

Fragmentuek edukiera, klabe-kodetzea, hashe-algoritmoa eta hasiera-balio berak partekatzen dituzte. `merge`-k laginketa-baldintza zorrotzagoak hartu eta ondoren bikoiztasunak kentzen ditu. Lagin bera behin eta berriz batzeak ez du bikoiz-zenbaketa eragiten.

`mask()` eta `sample()` erabili egoera gordetzeko; iterazioaren ordena ez dago finkatuta. `Sketch::restore`-k ukatu egiten ditu beheko bitetako maskara jarraitutak ez direnak, hashe bikoitzak, laginketa-baldintzak betetzen ez dituzten hasheak eta edukiera gainditzen duten instantziak. Deitzaileak arduratu behar da algoritmoa, hasiera-balioa eta edukiera erregistratzeaz.

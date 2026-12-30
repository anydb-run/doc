# Comhaireamh éagsúl sreabhaíoch

Glacann `sampled_ndv` háisc 64 bít dáilithe go cothrom, agus coinníonn samplaí go dtí teorainn an toillead. Oiriúnach chun yisitheoirí, eochracha innéacs, nó cineálacha imeachtaí a chomhaireamh go heagsúil i gcodanna.

## Úsáid

Tá roinnt eochracha comhionaid ag dhá chodán. Tar éis an mheasctha, ní áirítear gach áisc ach uair amháin.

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

## Creisiún agus measctha

Sula sáraítear an toillead ar dtús, co-ionann an toradh le líon na háisc éagsúla. Déanann bruaite háisc eochracha éagsúla a chomhcheangal. Tar éis an toillead a shárú, méadaítear an riachtanas maidir le sraith nialas ar na bití ísle go céimseach, agus meastar an uimhríocht trí an líon coinnithe a iolrú le h-inbhéarta an ráta samplála. Nuair atá an toillead an-bheag, d'fhéadfadh na samplaí a bheith folamh, agus d'fhéadfadh an toradh a bheith nialas. Ná cuir na huimhreacha méadaitheacha isteach go díreach.

Roinneann na codanna an toillead céanna, codáigh na n-eochracha, algáraim na háisc, agus an t-síol. Glacann `merge` na coinníollacha samplála níosláinche agus ansin déanann sé na háisc a dhéanadh. Ní chomhaireofar an sampla céanna go déanach má mheascaítear é arís agus arís eile.

Úsáid `mask()` agus `sample()` chun an staid a shábháil; níl ord na h-athraithe sonraithe. Dhiúltaíonn `Sketch::restore` máisc nialas neamhleantacha, áisc dhúbailte, áisc nach sásaíonn coinníollacha an samplála, agus glac a sháraíonn an toillead. Tá an glaochóir freagrach as an algáraim, an t-síol, agus an toillead a thaifeadadh.

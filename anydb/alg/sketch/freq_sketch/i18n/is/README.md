# Áætlan tíðni í streymi

`freq_sketch` notar föst pláss til að áætla birtutíðni báitalykla. Þarf ekki að vista upprunalega lykla, styður við að skrifa endurtekningarfjölda í einu skrefi og getur einnig sameinað mismunandi brota með sömu stillingu.

## Notkun

Dæmi sýnir hvernig telja má birtutíðni sama vöru í tveimur brotum.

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

## Val á stikum

- `Sketch<W, D>` samanstendur af D röðum þar sem hver röð inniheldur W óteiknaða teljara, og tekur 4 × W × D báita af teljaraplási. Röðbreiddin verður að vera veldi tveggja stærra en eitt, en fjöldi raða verður að vera jákvæður. Samanlagður bitafjöldi allra raðavísa má ekki vera meiri en 64 bitar og stærðin er athugað á þýðingartíma.
- `add` og `estimate` reikna aðeins eina hasingu fyrir lykilinn. Í hverri röð eru notuð óskarandi bitasvið til að velja staði, og við leitina er litið á minnsta teljargildið í öllum röðum. Hasingsárekstrar geta gert niðurstöðuna of háa. Við föstan fjölda raða dregur aukin röðbreidd yfirleitt úr árekstrum.
- `add_hash` og `estimate_hash` endurnýta jafna hasingu sem þegar er til staðar. Samfelld númer má ekki beint nota sem hasingu. Öll brot, leitar- og uppfærsluaðgerðir verða að nota sömu kóðun, hasingaraðferð og fræ.
- `merge` leggur gildi saman eftir stöðum, svo vægi sama lykils í mismunandi brotum bætist saman. Endurtekin sameining leiðir til tvítalningar. Þegar einn staður nær `u32::MAX` hættir hann að aukast, og tíðni sem fer yfir það gildi gæti verið vanmetin. `total` safnar heildarvægi sjálfstætt og hættir að aukast þegar það nær `u64::MAX`.

Uppfærslur og leitar fara aðeins yfir D staði hver, en sameining fer yfir allan teljaratöfluna.

## Vista og endurheimta

`write` bætir heildarvægi, teljarabreidd og fjölda hópa við báitabuffur. Á hverjum átta stöðum er notaður einn bátur til að tákna staði sem eru ekki núll; aðeins gildi sem eru ekki núll eru skráð, og allan töfluna er kóðuð í smáendakóðun með einum til fjórum báitum eftir stærsta gildinu.

`read` les heila mynd og sannreynir lengdina og vægi hvers raðar. Eftir að teljararnir eru mettaðir geta summa raða verið lægri en heildarvægið. Kallandi ber ábyrgð á að skrá mörk myndarinnar og halda fjölda raða, röðbreidd, lyklakóðun og hasingaraðferð í samræmi. Eftir endurheimt er enn hægt að halda áfram að uppfæra og sameina.

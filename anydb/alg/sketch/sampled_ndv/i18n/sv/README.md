# Strömsbaserad avduplicering och räkning

`sampled_ndv` tar emot jämnt fördelade 64-bitars hashvärden och behåller ett stickprov upp till kapacitetsgränsen. Lämpligt för partitionsbaserad statistik över besökare, indexnycklar eller händelsetyper.

## Användning

Två partitioner delar en del av samma nycklar. Efter sammanslagning räknas varje hashvärde endast en gång.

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

## Noggrannhet och sammanslagning

Före den första gången kapacitetsgränsen överskrids motsvarar resultatet antalet unika hashvärden. Hashkollisioner slår samman olika nycklar. När gränsen överskrids höjs successivt kravet på antalet på varandra följande nollor i de lägre bitarna, och kardinaliteten uppskattas genom att multiplicera antalet behållna element med det inverterade stickprovsförhållandet. Vid mycket liten kapacitet kan stickprovet vara tomt och resultatet kan bli noll. Ange inte ökande nummer direkt.

Partitionerna delar samma kapacitet, nyckelkodning, hashalgoritm och startvärde. `merge` tillämpar strängare stickprovsvillkor innan avduplicering. Upprepad sammanslagning av samma stickprov leder inte till dubbelräkning.

Använd `mask()` och `sample()` för att spara tillståndet; iterationsordningen är inte fastställd. `Sketch::restore` avvisar diskontinuerliga masker för de lägre bitarna, upprepade hashvärden, hashvärden som inte uppfyller stickprovsvillkoren samt ögonblicksbilder som överskrider kapacitetsgränsen. Anroparen ansvarar för att registrera algoritm, startvärde och kapacitet.

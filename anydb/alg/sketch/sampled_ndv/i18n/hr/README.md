# Strujno de-duplikacijsko brojanje

`sampled_ndv` prima 64-bitne hašove s ravnomjernom raspodjelom i zadržava uzorke do gornje granice kapaciteta. Pogodno za segmentiranu statistiku posjetitelja, indeksnih ključeva ili vrsta događaja.

## Upotreba

Dva segmenta dijele dio istih ključeva. Nakon spajanja svaki se haš računa samo jednom.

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

## Preciznost i spajanje

Prije prvog prekoračenja kapaciteta rezultat je jednak broju različitih hašova. Sudar hašova spaja različite ključeve. Nakon prekoračenja kapaciteta postupno se pooštrava zahtjev za uzastopnim nulama u nižim bitovima, a kardinalnost se procjenjuje množenjem broja zadržanih uzoraka recipročno vrijednošću stope uzorkovanja. Kod vrlo malog kapaciteta uzorak može biti prazan, pa i rezultat može biti nula. Ne unosite izravno rastuće brojeve.

Segmenti zajednički koriste isti kapacitet, kodiranje ključeva, algoritam haširanja i sjeme. `merge` primjenjuje strože uvjete uzorkovanja prije uklanjanja duplikata. Višestruko spajanje istog uzorka neće dovesti do dvostrukog brojanja.

Stanje se sprema pomoću `mask()` i `sample()`, a redoslijed iteracije nije fiksiran. `Sketch::restore` odbija nepovezane maske nižih bitova, ponovljene hašove, hašove koji ne zadovoljavaju uvjete uzorkovanja te snimke koje premašuju kapacitet. Pozivatelj je odgovoran za bilježenje algoritma, sjemena i kapaciteta.

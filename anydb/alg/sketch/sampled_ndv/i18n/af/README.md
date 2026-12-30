# Stroom-onderskeie telling

`sampled_ndv` aanvaar eweredig verdeelde 64-bis-hashes en behou monsters binne die kapasiteitslimiet. Dit is geskik om besoekers, indeks-sleutels of gebeurtenistipes per fragment te tel.

## Gebruik

Die twee fragmente bevat gedeeltelik dieselfde sleutels. Ná samesmelting word elke hash net een keer getel.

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

## Akkuraatheid en samesmelting

Voordat die kapasiteit die eerste keer oorskry word, is die resultaat gelyk aan die aantal verskillende hashes. Hashkollisies sal verskillende sleutels saamvoeg. Ná oorskryding word die vereiste vir aaneenlopende laerbit-nulle geleidelik verskerp, en die grondtal word beraam deur die behoue aantal met die resiprook van die monsternemingkoers te vermenigvuldig. Wanneer die kapasiteit baie klein is, kan die monster leeg wees en kan die resultaat ook nul wees. Moenie stygend genummerde waardes direk invoer nie.

Die fragmente deel dieselfde kapasiteit, sleutelkodeerding, hashalgoritme en saad. `merge` kies die strengste monsternemingvoorwaarde en wy dan af. Herhaalde samesmelting van dieselfde monster sal nie die telling herhaal nie.

Gebruik `mask()` en `sample()` om die toestand te bewaar; die iterasievolgorde is nie vas nie. `Sketch::restore` weier nie-aaneenlopende laerbitmaskers, herhalende hashes, hashes wat nie aan die monsternemingvoorwaardes voldoen nie, en oomblikbeelde wat die kapasiteit oorskry. Die aanroeper is verantwoordelik om die algoritme, saad en kapasiteit aan te teken.

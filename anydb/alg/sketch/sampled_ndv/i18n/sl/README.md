# Štetje z odpravljanjem podvojkov v potoku

`sampled_ndv` sprejme enakomerno porazdeljene 64-bitne haše in ohrani vzorce do omejitve zmogljivosti. Primeren je za porazdeljeno statistiko obiskovalcev, indeksnih ključev ali vrst dogodkov.

## Uporaba

V dveh fragmentih je del enakih ključev. Po združitvi se vsak haš šteje le enkrat.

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

## Natančnost in združevanje

Preden se zmogljivost prvič preseže, je rezultat enak številu različnih hašev. Trki hašev združijo različne ključe. Po prekoračitvi meje se postopoma zvišuje zahteva glede zaporednih ničel na nizkih bitih, osnovno število pa se oceni tako, da se število ohranjenih vzorcev pomnoži z recipročno vrednostjo stopnje vzorčenja. Pri majhni zmogljivosti je lahko vzorec prazen, rezultat pa lahko znaša nič. Ne vnašajte neposredno naraščajočih zaporednih številk.

Fragmenti skupaj uporabljajo enako zmogljivost, kodiranje ključev, algoritem haširanja in seme. `merge` izbere strožje pogoje vzorčenja in nato odpravi podvojke. Ponovna združitev istega vzorca ne povzroči dvojnega štetja.

Stanje shranite s `mask()` in `sample()`, pri čemer iteracijski vrstni red ni določen. `Sketch::restore` zavrne prekinjene maske na nizkih bitih, ponavljajoče se haše, haše, ki ne izpolnjujejo pogojev za vzorčenje, ter posnetke, ki presegajo zmogljivost. Kličeča stran je odgovorna za beleženje algoritma, semena in zmogljivosti.

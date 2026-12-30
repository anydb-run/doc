# Sčítanie unikátnych hodnôt v prúde

`sampled_ndv` prijíma rovnomerne rozložené 64-bitové hashe a uchováva vzorky do určenej kapacity. Vhodné na štatistiky návštevníkov, kľúčov indexu alebo typov udalostí v rámci fragmentov.

## Použitie

Dva fragmenty obsahujú časť rovnakých kľúčov. Po zlúčení sa každý hash započíta iba raz.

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

## Presnosť a zlúčenie

Až do prvého prekročenia kapacity sa výsledok rovná počtu rôznych hashov. Kolízie hashov vedú k zlúčeniu rôznych kľúčov. Po prekročení kapacity sa postupne zvyšuje požiadavka na počet po sebe idúcich nul v nižších bitoch a základná množina sa odhadne vynásobením počtu uchovaných vzoriek inverznou hodnotou pravdepodobnosti vzorkovania. Pri malej kapacite môže byť vzorka prázdna a výsledok môže byť nulový. Nepoužívajte priamo rastúce poradové čísla.

Fragmenty zdieľajú rovnakú kapacitu, kódovanie kľúčov, hashovací algoritmus a seed. `merge` použije prísnejšie podmienky vzorkovania a následne vykoná deduplikáciu. Opakované zlúčenie rovnakej vzorky nespôsobí duplicitné započítanie.

Stav sa ukladá pomocou `mask()` a `sample()`, pričom poradie iterácie nie je pevné. `Sketch::restore` odmieta diskontinúalne masky nižších bitov, duplicitné hashe, hashe nespĺňajúce podmienky vzorkovania a snímky prekročujúce kapacitu. Volajúci je zodpovedný za zaznamenanie algoritmu, seedu a kapacity.

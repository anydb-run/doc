# ultra_loglog

Knihovna UltraLogLog pro odhad kardinality podporující `no_std` i `alloc`, implementující 8bitové kódování registrů a odhadovač FGRA v uzavřené formě navržený Otmarer Ertlem na VLDB 2024.

Slučování registrů vektorově urychlené pomocí [fearless_simd](https://crates.io/crates/fearless_simd), matematické výpočty bez standardní knihovny pomocí [libm](https://crates.io/crates/libm), výchozí hasheování bajtů pomocí [ihash](https://crates.io/crates/ihash).

## Změření výkonu

Níže jsou uvedeny naměřené výsledky benchmarku spuštěného v release build pro Apple Silicon.

Přenosová rychlost slučování (srovnání vektorové a skalární referenční implementace):

- `p=10` (registry o 1024 bajtech): vektorově `91.5 ns` (`11.19 GB/s`), skalárně `941.9 ns`, zrychlení `10.30x`
- `p=12` (registry o 4096 bajtech): vektorově `370.9 ns` (`11.04 GB/s`), skalárně `4150.9 ns`, zrychlení `11.19x`
- `p=14` (registry o 16384 bajtech): vektorově `1488.4 ns` (`11.01 GB/s`), skalárně `26190.1 ns`, zrychlení `17.60x`

Přenosová rychlost vložení (jednotlivé a čtyřcestně rozvinuté dávkové, 1 000 000 náhodných 64bitových hasheů):

- `p=10`: jednotlivé `1.75 ns/op` (`570.5 M/s`), dávkové `1.59 ns/op` (`630.5 M/s`)
- `p=12`: jednotlivé `2.32 ns/op` (`431.2 M/s`), dávkové `2.16 ns/op` (`463.4 M/s`)
- `p=14`: jednotlivé `3.79 ns/op` (`263.6 M/s`), dávkové `3.44 ns/op` (`290.7 M/s`)

Hodnocení přesnosti (kardinality `100000`, 256 nezávislých zkoušek):

- `p=10` (1024 B v paměti): průměrná odchylka `-0.034%`, naměřená relativní standardní chyba `2.304%`, teoretická hodnota `2.444%`, teoretická hodnota HyperLogLog se stejnou velikostí paměti `3.250%`
- `p=12` (4096 B v paměti): průměrná odchylka `-0.162%`, naměřená relativní standardní chyba `1.200%`, teoretická hodnota `1.222%`, teoretická hodnota HyperLogLog se stejnou velikostí paměti `1.625%`

## Vlastnosti

- Rozsah parametru přesnosti je omezen na `4..=20`, při překročení rozsahu nebo neshodnosti přesnosti se explicitně vrátí chyba
- Jednobajtové registry jsou kódovány jako `(k << 2) | h`, hodnota `0` značí prázdný slot, horní 6 bitů ukládají primární pořadí a spodní 2 bity sekundární historické bity
- Vložení i slučování sdílejí stejná pravidla přenosu registrů, která splňují komutativitu, asociativitu i idempotenci
- Jádro slučování je implementováno pomocí bezvětvích vektorových instrukcí a odpovídá referenční skalární implementaci bajt po bajtu
- Vestavěný serializační formát s magickým číslem, verzí, rezervovanými poli a validací platnosti registrů, podporující odhad přímo z vypůjčeného zobrazení s nulovou kopií
- Implementace v čistém safe Rustu, bez jakéhokoli `unsafe`

## Demo použití

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Vpisuje množinu klíčů s překryvem do dvou nezávislých skic.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Používá vektorové slučování registrů.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serializuje a validuje či čte pomocí vypůjčeného zobrazení s nulovou kopií.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## Dokumentace rozhraní

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: konstanty pro hranice přesnosti a délku záhlaví serializace
- `UltraLogLog`: měnitelná skica pro odhad kardinality, poskytuje `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: jen pro čtení zobrazení s nulovou kopií založené na serializovaných bajtech, poskytuje `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: funkce pro in-place slučování bajtů registrů pomocí vektorových instrukcí
- `merge_bytes_scalar`, `merge_reg_scalar`: referenční skalární slučovací funkce pro validaci ekvivalence a srovací benchmarky
- `Error`: enumerace chyb vracených při selhání validace parametrů, slučování či deserializace, implementuje `Display` i `core::error::Error`

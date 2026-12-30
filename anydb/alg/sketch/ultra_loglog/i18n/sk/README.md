# ultra_loglog

Biblioteka na odhad kardinality UltraLogLog s podporou `no_std` a `alloc`, implementujúca 8-bitové kódovanie registrov a odhadovač FGRA v uzavretom tvare, ktorý predložil Otmar Ertl na VLDB 2024.

Používa [fearless_simd](https://crates.io/crates/fearless_simd) na vektorizované zrýchlenie zlučovania registrov, [libm](https://crates.io/crates/libm) na matematické výpočty bez standardnej knižnice a [ihash](https://crates.io/crates/ihash) na predvolané hashovanie bajtov.

## Vyhodnotenie výkonu

Merané výsledky bežiacich benchmarkov v release build na Apple Silicon sú nasledovné.

Prietok zlučovania (vektorizovaná vs. skalárna referenčná implementácia):

- `p=10` (rejster 1024 B): vektorizované `91,5 ns` (`11,19 GB/s`), skalárne `941,9 ns`, zrýchlenie `10,30×`
- `p=12` (rejster 4096 B): vektorizované `370,9 ns` (`11,04 GB/s`), skalárne `4150,9 ns`, zrýchlenie `11,19×`
- `p=14` (rejster 16384 B): vektorizované `1488,4 ns` (`11,01 GB/s`), skalárne `26190,1 ns`, zrýchlenie `17,60×`

Prietok jednotlivých a 4-násobne rozvinutých batchových vkladaní (1 000 000 náhodných 64-bitových hashov):

- `p=10`: jednotlivý `1,75 ns/op` (`570,5 M/s`), batch `1,59 ns/op` (`630,5 M/s`)
- `p=12`: jednotlivý `2,32 ns/op` (`431,2 M/s`), batch `2,16 ns/op` (`463,4 M/s`)
- `p=14`: jednotlivý `3,79 ns/op` (`263,6 M/s`), batch `3,44 ns/op` (`290,7 M/s`)

Vyhodnotenie presnosti (kardinalita `100000`, 256 nezávislých skúšok):

- `p=10` (pamäť 1024 B): priemerná odchýlka `-0,034 %`, nameraná relatívna štandardná chyba `2,304 %`, teoretická hodnota `2,444 %`, teoretická hodnota HyperLogLog s rovnakou pamäťou `3,250 %`
- `p=12` (pamäť 4096 B): priemerná odchýlka `-0,162 %`, nameraná relatívna štandardná chyba `1,200 %`, teoretická hodnota `1,222 %`, teoretická hodnota HyperLogLog s rovnakou pamäťou `1,625 %`

## Vlastnosti

- Rozsah parametra presnosti je obmedzený na `4..=20`; pri presahovaní rozsahu alebo nezhode presnosti sa explicitne vráta chyba
- Jednobajtový rejster je kódovaný podľa `(k << 2) | h`; `0` označuje prázdny slot, vyšších 6 bitov sa zaznamenáva hlavný rang, nižších 2 bitov sekundárne historické bity
- Vkladanie aj zlučovanie zdieľajú rovnaké pravidlá prechodu registrov a spĺňajú komutatívny, asociatívny a idempotentný zákon
- Jadro zlučovania je implementované pomocou bezpodmienečkových vektorových inštrukcií a je bajt-pod-bajt ekvivalentné skalárnej referenčnej implementácii
- Vstavaný sérializačný formát s magickým číslom, verziou, rezervovanými poľami a kontrolou validity registrov, s podporou odhadov cez zero-copy požičaný pohľad
- Implementácia v čisto safe Ruste, bez `unsafe`

## Ukážka použitia

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Zapíšte sa prekrývajúce množiny kľúčov do dvoch nezávislých skíc.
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

  // Použite vektorizované zlučovanie registrov.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Sérializujte a overte aj čítajte cez zero-copy požičaný pohľad.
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

## Rozhranie

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: konštanty hraníc presnosti a dĺžky hlavičky sérializácie
- `UltraLogLog`: mutabilný odhadovací sketch kardinality, ponúka `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: zero-copy read-only pohľad založený na sérializovaných byte, ponúka `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: funkcia na in-place zlučovanie registrových bytov založená na vektorových inštrukciách
- `merge_bytes_scalar`, `merge_reg_scalar`: skalárne referenčné funkcie zlučovania na ekvivalenčnú kontrolu a porovnávacie benchmarky
- `Error`: chybová enum vrátená pri zlyhaní validácie parametrov, zlučovania a desericializácie, implementuje `Display` a `core::error::Error`

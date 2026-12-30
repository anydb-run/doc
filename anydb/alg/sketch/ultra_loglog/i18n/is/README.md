# ultra_loglog

UltraLogLog-ættaútreikningarskrá sem styður `no_std` og `alloc`, með framkvæmd á 8-bita skrákóðun og lokaðri FGRA-ættaútreikningaraðferð Otmar Ertls, sett fram á VLDB 2024.

Notað er [fearless_simd](https://crates.io/crates/fearless_simd) til vektorraðunar og hraðari skrátenningar, [libm](https://crates.io/crates/libm) fyrir stærðfræðiréknun án staðalskrár og [ihash](https://crates.io/crates/ihash) fyrir sjálfgefna bítaráningu.

## Afkastsprófunir

Nærri niðurstöður úr kjarnaprófunum, keyrðar í sláðri útgáfu á Apple Silicon, eru eftirfarandi.

Skrátenningaþyrla (vektorraðað og skalarvísir samanborið):

- `p=10` (1024 bít skrá): vektorraðað `91.5 ns` (`11.19 GB/s`), skalar `941.9 ns`, hraðavöxtur `10.30x`
- `p=12` (4096 bít skrá): vektorraðað `370.9 ns` (`11.04 GB/s`), skalar `4150.9 ns`, hraðavöxtur `11.19x`
- `p=14` (16384 bít skrá): vektorraðað `1488.4 ns` (`11.01 GB/s`), skalar `26190.1 ns`, hraðavöxtur `17.60x`

Þyrla einstakra og fjórgreiparslétta raftenginga (1 mln tilviljunargengdir 64-bita hasjar):

- `p=10`: einstakt `1.75 ns/op` (`570.5 M/s`), raft `1.59 ns/op` (`630.5 M/s`)
- `p=12`: einstakt `2.32 ns/op` (`431.2 M/s`), raft `2.16 ns/op` (`463.4 M/s`)
- `p=14`: einstakt `3.79 ns/op` (`263.6 M/s`), raft `3.44 ns/op` (`290.7 M/s`)

Nákvæmnisprófun (ætta `100000`, 256 sjálfstæðar prófunar):

- `p=10` (minni 1024 bít): meðaltal afvigur `-0.034%`, mældur hlutfallslegur staðalspil `2.304%`, þýðimagn `2.444%`, þýðimagn HyperLogLog við sömu minni `3.250%`
- `p=12` (minni 4096 bít): meðaltal afvigur `-0.162%`, mældur hlutfallslegur staðalspil `1.200%`, þýðimagn `1.222%`, þýðimagn HyperLogLog við sömu minni `1.625%`

## Eiginleikar

- Nákvæmnisforskeyti takmarkað við `4..=20`, skýrt villuskil skilað ef gildi fellur utan bils eða nákvæmni passar ekki
- Einbítasrá kóðuð sem `(k << 2) | h`, `0` táknar tómt pláss, efstu 6 bitin geyma aðalrangt, neðstu 2 bitin geyma hliðartíma
- Innsetning og skrátenning deila sömu skráflutningsreglum og uppfylla skiptilögmál, hliðrunarlögmál og ídæfræknislögmál
- Skrátenningarkjarni frammæltur með greiganlegum vektorstýringum, bít-fyrir-bít jafngilt skalarvísifrakvæmd
- Innbyggð raðmyndunargestált með skárbroti, útgáfu, varðveittum svæðum og skrágildskynjun, styður núll-afritunarsýn fyrir beina ættu
- Heilt örugg Rust-framkvæmd, núll `unsafe`

## Notkunardæmi

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Skrifar lykilaskrift sem skerast á tvo sjálfstæðar teikningar.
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

  // Notar vektorraða skrátenning.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Raðmyndar og sannir og les með núll-afritunarsýn.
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

## Interface lýsing

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: nákvæmnismarkgripir og lengd raðmyndunarhöfuðs (fastar)
- `UltraLogLog`: breytileg ættaútreikningarteikning, veitir `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: núll-afritunarsýn byggð á raðmyndunarbítum, veitir `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: staðbundin skrátenningurbítaskrif fall byggt á vektorstýringum
- `merge_bytes_scalar`, `merge_reg_scalar`: skalarvísir skrátenningarföll, notuð til jafngildssafnunar og samanburðarsprófunar
- `Error`: villuskrá sem skiluð er þegar gildskynjun, skrátenning eða anda-raðmyndun mistekst, framkvæmir `Display` og `core::error::Error`

# ultra_loglog

Knjižnica za ocenjevanje kardinalnosti UltraLogLog, ki podpira `no_std` in `alloc`, ter implementira 8-bitno kodiranje registrov in estimator FGRA v zaprti obliki, ki ju je Otmar Ertl predstavil na VLDB 2024.

Za vektorizirano pospeševanje združevanja registrov uporablja [fearless_simd](https://crates.io/crates/fearless_simd), za matematične izračune brez standardne knjižnice [libm](https://crates.io/crates/libm), za privzeto bajtno hasiranje pa [ihash](https://crates.io/crates/ihash).

## Meritve zmogljivosti

Spodaj so merjeni rezultati referenčnih testov, izvedenih z gradnjo za Apple Silicon.

Pretok združevanja (primerjava vektorizirane in skalarne referenčne implementacije):

- `p=10` (registratorji velikosti 1024 bajtov): vektorizirano `91.5 ns` (`11.19 GB/s`), skalarno `941.9 ns`, pospešek `10.30x`
- `p=12` (registratorji velikosti 4096 bajtov): vektorizirano `370.9 ns` (`11.04 GB/s`), skalarno `4150.9 ns`, pospešek `11.19x`
- `p=14` (registratorji velikosti 16384 bajtov): vektorizirano `1488.4 ns` (`11.01 GB/s`), skalarno `26190.1 ns`, pospešek `17.60x`

Pretok enkratnega in štiripotno razpletenega masovnega vstavljanja (1 milijon naključnih 64-bitnih hasov):

- `p=10`: enkratno `1.75 ns/op` (`570.5 M/s`), masovno `1.59 ns/op` (`630.5 M/s`)
- `p=12`: enkratno `2.32 ns/op` (`431.2 M/s`), masovno `2.16 ns/op` (`463.4 M/s`)
- `p=14`: enkratno `3.79 ns/op` (`263.6 M/s`), masovno `3.44 ns/op` (`290.7 M/s`)

Meritve natančnosti (kardinalnost `100000`, 256 neodvisnih preskusov):

- `p=10` (pomnilnik 1024 bajtov): povprečno odstopanje `-0.034%`, izmerjena relativna standardna napaka `2.304%`, teoretična vrednost `2.444%`, teoretična vrednost HyperLogLog pri enakem pomnilniku `3.250%`
- `p=12` (pomnilnik 4096 bajtov): povprečno odstopanje `-0.162%`, izmerjena relativna standardna napaka `1.200%`, teoretična vrednost `1.222%`, teoretična vrednost HyperLogLog pri enakem pomnilniku `1.625%`

## Značilnosti

- Obseg parametra natančnosti je omejen na `4..=20`; izven tega obsega ali ob neujemanju natančnosti se izrecno vrne napaka
- Enobajtni registratorji se kodirajo kot `(k << 2) | h`, pri čemer `0` pomeni prazen utor, zgornjih 6 bitov pa beleži glavni rang, spodnja 2 bita pa sekundarne zgodovinske bite
- Vstavljanje in združevanje uporabljata enaka pravila prenašanja registrov ter izpolnjujeta komutativnost, asociativnost in idempotentnost
- Jedro za združevanje je implementirano z vektorskimi navodili brez vej in je po bajtih enakovredno skalarni referenčni implementaciji
- Vgrajen je serializacijski format z magično številko, različico, rezerviranimi polji in preverjanjem veljavnosti registrov, ki omogoča neposredno ocenjevanje z izposojenim pogledom brez kopiranja podatkov
- Implementacija je v čistem varnem Rustu in ne vsebuje nobenega `unsafe`

## Primer uporabe

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // V dve neodvisni skici zapišemo množici ključev, ki se prekrivata.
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

  // Uporabimo vektorizirano združevanje registrov.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serializirajmo podatke ter z izposojenim pogledom brez kopiranja preverjajmo in berimo.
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

## Opis vmesnika

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: konstante za meje natančnosti in dolžino serializacijske glave
- `UltraLogLog`: skica za ocenjevanje spremenljive kardinalnosti, ki ponuja `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes` in `as_ref`
- `UltraLogLogRef`: berljiv pogled brez kopiranja, ustvarjen iz serializiranih bajtov, ki ponuja `from_bytes`, `precision`, `estimate`, `as_bytes` in `is_empty`
- `merge_bytes`: funkcija za združevanje bajtov registrov na mestu z uporabo vektorskih navodil
- `merge_bytes_scalar`, `merge_reg_scalar`: skalarne referenčne funkcije za združevanje, namenjene preverjanju enakovrednosti in primerjalnim meritvam
- `Error`: napačna vrednost (enum), ki se vrne ob neuspelem preverjanju parametrov, združevanju ali deserializaciji; implementira `Display` in `core::error::Error`

# ultra_loglog

Maktaba ya kadirio la kiasi cha UltraLogLog inayoshikilia `no_std` na `alloc`, inayotekeleza mbinu ya 8-bit ya kuingiza rejista na kiunduzi cha FGRA cha fomu huri kilichotawazwa na Otmar Ertl katika VLDB 2024.

Tumia [fearless_simd](https://crates.io/crates/fearless_simd) kwa kasi ya veki katika muunganisho wa rejista, tumia [libm](https://crates.io/crates/libm) ili kutoa hesabu za hesabu bila maktaba ya kawaida, na tumia [ihash](https://crates.io/crates/ihash) ili kutoa hash ya chaguo-msingi ya baiti.

## Ukaguzi wa Kasi

Matokeo halisi ya kutimiza kazi za kulinganisha katika usanzisi wa toleo la Apple Silicon ni yafuatayo.

Jeneni la kuunganisha (ulinganisho kati ya tekelezo ya veki na ya skala ya kumbukumbu):

- `p=10` (rejista za baiti 1024): veki `91.5 ns` (`11.19 GB/s`), skala `941.9 ns`, kasi `10.30x`
- `p=12` (rejista za baiti 4096): veki `370.9 ns` (`11.04 GB/s`), skala `4150.9 ns`, kasi `11.19x`
- `p=14` (rejista za baiti 16384): veki `1488.4 ns` (`11.01 GB/s`), skala `26190.1 ns`, kasi `17.60x`

Jeneni la kuingiza mara-moja na kwa kundi linalofungunywa kwa njia nne (hash za nasibu 64-bit milioni 1):

- `p=10`: mara-moja `1.75 ns/op` (`570.5 M/s`), kwa kundi `1.59 ns/op` (`630.5 M/s`)
- `p=12`: mara-moja `2.32 ns/op` (`431.2 M/s`), kwa kundi `2.16 ns/op` (`463.4 M/s`)
- `p=14`: mara-moja `3.79 ns/op` (`263.6 M/s`), kwa kundi `3.44 ns/op` (`290.7 M/s`)

Ukaguzi wa usahihi (kiasi `100000`, majaribio 256 huru):

- `p=10` (umakumbusho wa baiti 1024): tokelezo la wastani `-0.034%`, kosa la kawaida la maadili halisi `2.304%`, thamani ya kinadharia `2.444%`, thamani ya kinadharia ya HyperLogLog ya umakumbusho sawa `3.250%`
- `p=12` (umakumbusho wa baiti 4096): tokelezo la wastani `-0.162%`, kosa la kawaida la maadili halisi `1.200%`, thamani ya kinadharia `1.222%`, thamani ya kinadharia ya HyperLogLog ya umakumbusho sawa `1.625%`

## Sifa

- Mganga wa vigezo vya usahihi umethibitishwa kuwa `4..=20`, kutoka nje ya mganga au ukosefu wa usawa wa usahihi hurudishwa kosa wazi
- Rejista ya baiti-moja inaingizwa kama `(k << 2) | h`, `0` inaashiria nafasi tupu, biti 6 juu zinaandika uongo wa msingi, na biti 2 chini zinaandika historia ya tawi
- Kuingiza na kuunganisha hutumia kanuni sawa za mabadiliko ya rejista, zikikidhi sheria ya kubadilishanaji, ya kuunganisha na ya kujileta
- Kiini cha kuunganisha kimeundwa kwa maagizo ya veki visivyotoa tawi, kufana na tekelezo ya skala ya kumbukumbu kwa kila baiti
- Mfumo wa upakaji wa ndani wenye namba ya kimyeya, toleo, sehemu zilizohifadhiwa na uhakiki wa usahihi wa rejista, ukiunga mkono muonekano wa kukodiwa bila kucopy kwa kadirio moja-moja
- Tekelezo ya Rust salama kabisa, bila `unsafe` yoyote

## Mfano wa Matumizi

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Kuandika seti za vitufe zenye makutano katika ramani mbili huru.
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

  // Kutumia muunganisho wa rejista wa veki.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Kupakisha na kuhakiki na kusoma kupitia muonekano wa kukodiwa bila kucopy.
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

## Maelezo ya Kivuli

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: kizingiti vya usahihi na urefu wa kichwa cha upakaji
- `UltraLogLog`: ramani ya kadirio la kiasi inayobadilika, inayotoa `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: muonekano wa kusoma tu bila kucopy, unaoelekezwa kwenye baiti za upakaji, unaotoa `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: kazi ya kuunganisha baiti za rejista mahali-mwako kwa maagizo ya veki
- `merge_bytes_scalar`, `merge_reg_scalar`: kazi za kuunganisha za skala za kumbukumbu, zinazotumika kwa uhakiki wa kukufana na ukaguzi wa kulinganisha
- `Error`: jumla ya makosa inayorudishwa wakati uhakiki wa vigezo, muunganisho au kupakisha-kurejea hushindwa, ikitekeleza `Display` na `core::error::Error`

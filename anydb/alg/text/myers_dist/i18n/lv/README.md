# myers_dist

Atbalstoša `no_std` Myers bitu paralēlā redakcijas attāluma un Ukkonen joslas svērtā Levenshteina attāluma bibliotēka, ar iebūvētu kopīgo prefiksu un pēksufiksu atdalīšanu, kas balstīta uz [fearless_simd](https://crates.io/crates/fearless_simd).

Vienības izmaksu scenārijos tiek izmantots Myers bitu paralēlais ceļš; negatīvu vērtību nesaturošiem pielāgotiem svariem un sliekšņa nogriešanas scenārijos — Ukkonen asimetrālais joslas dinamiskais programmējums. Semantika atbilst PostgreSQL funkcijām `levenshtein` un `levenshtein_less_equal`.

## Veiktspējas novērtējums

Novērtējums veikts uz Apple M2 Max, izmantojot `bench` konfigurācijas failu (optimizācija pilnīgai saistīšanai); visu ceļu validācijas paraksti ir identiski.

- ASCII garums 16: Myers 63,12 ns, skalārais dinamiskais programmējums 250,68 ns (3,97 reizes ātrāk)
- ASCII garums 64: Myers 277.41 ns, skalārā dinamiskā programmēšana 3581.13 ns (paātrinājums 12.91 reizes)
- ASCII garums 128: Myers 857.79 ns, skalārā dinamiskā programmēšana 18604.90 ns (paātrinājums 21.69 reizes)
- ASCII garums 255: Myers 2176.60 ns, skalārā dinamiskā programmēšana 69448.55 ns (paātrinājums 31.91 reizes)
- Unicode garums 16: simbolu šķēlums 80.02 ns, virkne 122.71 ns, skalārā dinamiskā programmēšana 337.07 ns (paātrinājums 4.21 reizes)
- Unicode garums 64: simbolu šķēlums 369.12 ns, virkne 650.58 ns, skalārā dinamiskā programmēšana 4393.22 ns (paātrinājums 11.90 reizes)
- Unicode garums 128: simbolu šķēlums 1620.96 ns, virkne 1163.87 ns, skalārā dinamiskā programmēšana 18795.30 ns (paātrinājums 11.60 reizes)
- Unicode garums 255: simbolu šķēlums 3309.11 ns, virkne 4949.59 ns, skalārā dinamiskā programmēšana 72872.69 ns (paātrinājums 22.02 reizes)
- kopīgs prefikss 256 baiti (nesakritība pozīcijā 240): vektoriskais ceļš 6.69 ns, skalārais ceļš 95.93 ns (paātrinājums 14.33 reizes)

## Īpašības

- Kopīgo prefiksu un sufiksu vispirms atdala ar SIMD, UTF-8 virknes tiek sarautas līdz simbolu robežām, tādējādi samazinot pamataprēķina garumu
- Vienības izmaksai tiek izmantots Myers bitu paralēlais algoritms: īsi ievadi izmanto viena vārda ceļu, vidēji ievadi izmanto kaudzē izvietotus vairāku vārdu blokus, bet ļoti gari ievadi, ja ir iespējots `alloc`, pāriet uz kaudzes allokāciju
- Atbalsta jebkurus nenegatīvus ievietošanas, dzēšanas un aizstāšanas svarus un sliekšņa apgriešanu, ierobežo joslas platumu atbilstoši faktiskajai diagonāles nobīdei un pareizi apstrādā nulles izmaksas un asimetriskus svarus
- Tīri drošs Rust īstenojums, bez `unsafe`, un, atspējojot `alloc`, joprojām var darboties bez allokācijas kaudzes tilpuma ietvaros

## Lietošanas demonstrācija

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Baitu rediģēšanas attālums ar vienības izmaksu (Myers bitu paralēlais).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD kopīgā prefiksa un kopīgā sufiksa garums.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 virknes Unicode rediģēšanas attālums.
  let d_uni = try_edit_str("ķīniešu_testa_prefikss_甲乙丙_sufikss", "ķīniešu_testa_prefikss_甲丁丙戊_sufikss").expect("derīgs");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Svērtais Levenshteina attālums, kas saskaņots ar PostgreSQL semantiku.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Noraida negatīvus svarus.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Saskarnes apraksts

- `Cost`: nenegatīvu darbību svara struktūra, kas satur laukus `ins`, `del`, `sub` un `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: kļūdu uzskaitījums, kas ietver `NegativeCost`, `InputTooLong`, `Overflow`, un īsteno `Display` un `core::error::Error`
- `edit_bytes`: baitu šķeluma rediģēšanas attālums ar vienības izmaksu (nepieciešams iespējots `alloc`)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: rediģēšanas attālumi ar vienības izmaksu, kas var atgriezt kļūdu, un atbalsta bezallokācijas `no_std` izsaukumus
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: precīzs svērtais rediģēšanas attālums ar jebkuriem nenegatīviem svariem
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: svērtais rediģēšanas attālums ar sliekšņa apgriešanu, atgriež `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: ar vektoriskām instrukcijām aprēķina garāko kopīgo baitu prefiksa un sufiksa garumu

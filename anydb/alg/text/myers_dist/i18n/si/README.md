# myers_dist

`no_std` සඳහා සහාය දක්වන Myers බිත්තිය-සමාන්තර සංස්කරණ දුර සහ Ukkonen තීරු-පාදක බරගත Levenshtein දුර පුස්තකාලය; [fearless_simd](https://crates.io/crates/fearless_simd) මත පදනම් වූ පොදු උපසර්ග/ප්‍රතිසරග විසන්ධනය ඇතුළත්ය.

ඒකක වියදම් අවස්ථා Myers බිත්තිය-සමාන්තර මාර්ගය වෙත යාම වන අතර, ඍණ නොවන අභිරුචි බර සහ සීමා-කප්පාදු අවස්ථා Ukkonen අසමමිතික තීරු-පාදක ගතික සැලසුම වෙත යයි; අර්ථවිද්‍යාව PostgreSQL හි `levenshtein` සහ `levenshtein_less_equal` සමඟ සමාන වේ.

## කාර්යසාධන මැ

මිනුම් පරිසරය Apple M2 Max වේ; `bench` වින්‍යාස ගණයෙන් (සම්පූර්ණ සම්බන්ධනය ඉවත් කළ විට උපුංසිකරණය) මානක මිනුම් ලබා ගෙන ඇත; සියලුම මාර්ග පරීක්ෂා මුද්‍රණ ඒකාකාරීව පරිත්යාගී කර ඇත.

- ASCII දිග 16: Myers 63.12 ns, ස්කාලර ධාවනික යෝජ්‍යා 250.68 ns (වේගවර්ධන 3.97 ගුණයක්)
- ASCII දිග 64: Myers 277.41 ns, ස්කාලර ධාවනික යෝජ්‍යා 3581.13 ns (වේගවර්ධන 12.91 ගුණයක්)
- ASCII දිග 128: Myers 857.79 ns, ස්කාලර ධාවනික යෝජ්‍යා 18604.90 ns (වේගවර්ධන 21.69 ගුණයක්)
- ASCII දිග 255: Myers 2176.60 ns, ස්කාලර ධාවනික යෝජ්‍යා 69448.55 ns (වේගවර්ධන 31.91 ගුණයක්)
- Unicode දිග 16: අකුරු චීයාව 80.02 ns, මාත්‍රාව 122.71 ns, ස්කාලර ධාවනික යෝජ්‍යා 337.07 ns (වේගවර්ධන 4.21 ගුණයක්)
- Unicode දිග 64: අකුරු චීයාව 369.12 ns, මාත්‍රාව 650.58 ns, ස්කාලර ධාවනික යෝජ්‍යා 4393.22 ns (වේගවර්ධන 11.90 ගුණයක්)
- Unicode දිග 128: අකුරු චීයාව 1620.96 ns, මාත්‍රාව 1163.87 ns, ස්කාලර ධාවනික යෝජ්‍යා 18795.30 ns (වේගවර්ධන 11.60 ගුණයක්)
- Unicode දිග 255: අකුරු චීයාව 3309.11 ns, මාත්‍රාව 4949.59 ns, ස්කාලර ධාවනික යෝජ්‍යා 72872.69 ns (වේගවර්ධන 22.02 ගුණයක්)
- පොදු ප්‍රතර 256 බයිට් (ස්ථාන 240 අසමතුලිතතාව): දෛශික මාර්ගය 6.69 ns, ස්කාලර මාර්ගය 95.93 ns (වේගවර්ධන 14.33 ගුණයක්)

## විශේෂත්ව

- පොදු ප්‍රතර සහ පොදු පසුබින පළමුව SIMD ඉවත් කිරීමෙන් යුක්ත; UTF-8 මාත්‍රාව අකුරු සීමා අනුව අභිසාරී කරයි; මූලික ගණනය දිග අඩු කරයි
- ඒකක මිල Myers ඛණ්ඩ ඛණ්ඩාංක ගණිතය භාවිතයෙන්: කෙටි ආදානය තනි වාක්‍ය මාර්ගය, මධ්‍යස්ථ ආදානය ස්ටැක් පාදයේ බහු වාක්‍ය චීයාව, අති දිග ආදානය `alloc` ඉවත් කළ විට සෑකටුවේ ආයතනයට මාරු වේ
- ඕනෑම ධන නොවන ඇතුළත් කිරීම/මකා දැමීම/වෙනස් කිරීම බර සහ ඉහළ සීමා කපා යාම සහාය කරයි; සැබූ විකර්ණ විතෘෂණය අනුව බෑන්ඩ්විත සීමා; ශුන්‍ය මිල සහ අසමමිතික බර නිවැර්දිව සකසයි
- පිරිසිදු සුරක්ෂිත Rust සැලසුම, ශුන්‍ය `unsafe`, `alloc` අක්‍රිය කළ විට සුවිශේෂීව ස්ටැක් ධාරිතාව තුළ අයතන රහිතව ධාවනය

## භාවිතා ප්‍රදර්ශනය

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // ඒකක මිල බයිට් සංස්කරණ දුර (Myers ඛණ්ඩ ඛණ්ඩාංක).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD පොදු ප්‍රතර සහ පොදු පසුබින දිග.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 මාත්‍රාව Unicode සංස්කරණ දුර.
  let d_uni = try_edit_str("පරීක්ෂා_ප්‍රතර_ක1ක2ක3_පසුබින", "පරීක්ෂා_ප්‍රතර_ක1ක4ක3ක5_පසුබින").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL සහතිකයට සමාන වූ බර දැල්වි Levenshtein දුර.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // ඍණ බර ප්‍රතික්ෂේපය.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## අන්තර් මුහුණ විස්තර

- `Cost`: ධන නොවන ක්‍රියා බර ව්‍යුහය, `ins`, `del`, `sub` ක්ෂේත්‍ර සහ `UNIT`, `new`, `try_new`, `is_unit` ආවරණය කරයි
- `Error`: දෝෂ විෂේෂණය, `NegativeCost`, `InputTooLong`, `Overflow` ආවරණය කරයි; `Display` සහ `core::error::Error` ක්‍රියාත්මක කරයි
- `edit_bytes`: ඒකක මිල බයිට් චීයා සංස්කරණ දුර (`alloc` විශේෂත්වය ඉවත් කිරීම අවශ්‍ය)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: දෝෂ ආපසු ලැබිය හැකි ඒකක මිල සංස්කරණ දුර; අයතන රහිත `no_std` අමතරය සහාය
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: ඕනෑම ධන නොවන බර යටතේ නිවැර්දි බර දැල්වි සංස්කරණ දුර
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: ඉහළ සීමා කපා යාම සහිත බර දැල්වි සංස්කරණ දුර; `min(distance, max_d + 1)` ආපසු ලබා දේ
- `common_prefix_len`, `common_suffix_len`: දෛශික උපදේශ මත පදනම්ව දිගම පොදු බයිට් ප්‍රතර සහ පසුබින දිග ගණනය

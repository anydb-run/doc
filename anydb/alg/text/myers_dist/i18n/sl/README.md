# myers_dist

Knjižnica za Myersovo bitno paralelno izračunavo razdalje urejanja in Ukkonono pasovno uteženo Levenshteinovo razdaljo s podporo `no_std`, z vgrajenim skupnim odstranjevanjem predpon in sufiksov, ki temelji na [fearless_simd](https://crates.io/crates/fearless_simd).

V primerih z enotnimi stroški se uporabi bitno paralelna pot Myersa, pri nenegativnih prilagodljivih težaх in obrezovanju glede na prag pa asimetrično pasovno dinamično programiranje Ukkonona; semantika je skladna s PostgreSQL funkcijama `levenshtein` in `levenshtein_less_equal`.

## Meritve zmogljivosti

Testno okolje: Apple M2 Max; meritve s profilom `bench` (optimizacija ob omogočeni popolni povezavi), kontrolni prstni odtisi vseh poti so preverjeni in enaki.

- ASCII dolžina 16: Myers 63.12 ns, skalarno dinamično programiranje 250.68 ns (pospešitev 3.97×)
- ASCII dolžina 64: Myers 277.41 ns, skalarno dinamično programiranje 3581.13 ns (pospešitev 12.91×)
- ASCII dolžina 128: Myers 857.79 ns, skalarno dinamično programiranje 18604.90 ns (pospešitev 21.69×)
- ASCII dolžina 255: Myers 2176.60 ns, skalarno dinamično programiranje 69448.55 ns (pospešitev 31.91×)
- Unicode dolžina 16: razrez znakov 80.02 ns, niz 122.71 ns, skalarno dinamično programiranje 337.07 ns (pospešitev 4.21×)
- Unicode dolžina 64: razrez znakov 369.12 ns, niz 650.58 ns, skalarno dinamično programiranje 4393.22 ns (pospešitev 11.90×)
- Unicode dolžina 128: razrez znakov 1620.96 ns, niz 1163.87 ns, skalarno dinamično programiranje 18795.30 ns (pospešitev 11.60×)
- Unicode dolžina 255: razrez znakov 3309.11 ns, niz 4949.59 ns, skalarno dinamično programiranje 72872.69 ns (pospešitev 22.02×)
- Skupna predpona 256 bajtov (neujemanje na položaju 240): vektorska pot 6.69 ns, skalarne pot 95.93 ns (pospešitev 14.33×)

## Značilnosti

- Skupne predpone in sufiksi se najprej odstranijo z SIMD, pri nizih UTF-8 pa se odstranjevanje konča na mejah znakov, s čimer se zmanjša dolžina za osrednji izračun
- Pri enotnih stroških se uporabi bitno paralelni algoritem Myersa: kratki vhodi uporabljajo pot z eno besedo, srednji vhodi več besednih blokov na skladu, zelo dolgi vhodi pa ob omogočenem `alloc` preidejo na porabo na kupu
- Podpira poljubne nenegativne teže za vstavljanje, brisanje in zamenjavo ter obrezovanje glede na prag; pasovna širina se omeji po dejanskem diagonalnem odmiku, pravilno pa se obravnavajo tudi ničelne stroške in asimetrične teže
- Čista varna implementacija v Rustu, brez `unsafe`; tudi ob onemogočenem `alloc` deluje brez porabe, če kapaciteta sklada zadostuje

## Primer uporabe

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Razdalja urejanja bajtov z enotnimi stroški (bitno paralelni Myers).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Dolžina skupne predpone in sufiksa s SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Unicode razdalja urejanja za nize UTF-8.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Utežena Levenshteinova razdalja, skladna s semantiko PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Negativne teže so zavrnjene.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Opis vmesnika

- `Cost`: struktura nenegativnih tež operacij s polji `ins`, `del`, `sub` ter `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: nabor napak, ki zajema `NegativeCost`, `InputTooLong` in `Overflow`, implementira `Display` in `core::error::Error`
- `edit_bytes`: razdalja urejanja rezov bajtov z enotnimi stroški (zahteva omogočeno značilnost `alloc`)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: razdalja urejanja z enotnimi stroški, ki lahko vrne napako, podpira klic brez porabe v `no_std`
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: natančna utežena razdalja urejanja s poljubnimi nenegativnimi težami
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: utežena razdalja urejanja z obrezovanjem glede na prag, vrne `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: dolžina najdaljše skupne predpone in sufiksa bajtov, izračunana z vektorskimi navodili

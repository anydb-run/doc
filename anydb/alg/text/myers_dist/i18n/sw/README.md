# myers_dist

Utaratibu inayofaa kwa `no_std` wa umbali wa urekebisho wa paralleli ya biti ya Myers na umbali wa Levenshtein wenye uzani wa mzunguko wa Ukkonen, inayojumuisha kutenganisha awali na mwisho ya pamoja kinachotegemea [fearless_simd](https://crates.io/crates/fearless_simd).

Hali za gharama ya kipimo kimoja zinatumia njia ya paralleli ya biti ya Myers, na hali za uzani wa kibinafsi usio hasi pamoja na ukatili wa kikomo zinatumia programu ya mabadiliko usio linganifu wa mzunguko wa Ukkonen, ambapo maana zinahimiliana na `levenshtein` na `levenshtein_less_equal` za PostgreSQL.

## Mipimo ya Utendaji

Mazingira ya mipimo ni Apple M2 Max, yamethibitishwa kwa kutumia faili ya usanifu ya `bench` (inapogeuzwa wakati muunganiko kamili unafunguliwa), na alama za uthibitisho za njia zote zinalingana.

- ASCII urefu 16: Myers 63.12 ns, programu ya mabadiliko ya skala 250.68 ns (kasi mara 3.97)
- ASCII urefu 64: Myers 277.41 ns, programu ya mabadiliko ya skala 3581.13 ns (kasi mara 12.91)
- ASCII urefu 128: Myers 857.79 ns, programu ya mabadiliko ya skala 18604.90 ns (kasi mara 21.69)
- ASCII urefu 255: Myers 2176.60 ns, programu ya mabadiliko ya skala 69448.55 ns (kasi mara 31.91)
- Unicode urefu 16: sehemu ya herufi 80.02 ns, mstari wa herufi 122.71 ns, programu ya mabadiliko ya skala 337.07 ns (kasi mara 4.21)
- Unicode urefu 64: sehemu ya herufi 369.12 ns, mstari wa herufi 650.58 ns, programu ya mabadiliko ya skala 4393.22 ns (kasi mara 11.90)
- Unicode urefu 128: sehemu ya herufi 1620.96 ns, mstari wa herufi 1163.87 ns, programu ya mabadiliko ya skala 18795.30 ns (kasi mara 11.60)
- Unicode urefu 255: sehemu ya herufi 3309.11 ns, mstari wa herufi 4949.59 ns, programu ya mabadiliko ya skala 72872.69 ns (kasi mara 22.02)
- Awali ya pamoja ya baiti 256 (tofauti nafasi 240): njia ya vekta 6.69 ns, njia ya skala 95.93 ns (kasi mara 14.33)

## Sifa

- Awali na mwisho ya pamoja huzitenganishwa kwanza kwa SIMD, mstari wa herufi wa UTF-8 hunaamishwa kwa mipaka ya herufi, na kupunguza urefu wa mchakato mkuu
- Gharama ya kipimo kimoja hutumia algoriti ya paralleli ya biti ya Myers: ingizo fupi linatumia njia ya neno moja, ingizo la wastani linatumia sehemu nyingi za neno kwenye stack, na ingizo la urefu mkubwa linarejea kuwa kiasi cha heap pale `alloc` limekuwa wazi
- Inayofaa kwa uzani wowote usio hasi wa kuongeza, kufuta, na kubadilisha pamoja na ukatili wa kikomo, inayopunguza upana wa mzunguko kulingana na kushindulika halisi kwa mstari mwenye kina, na inasomea vizuri gharama sifuri na uzani usio linganifu
- Utekelezaji wa Rust wa usalama kamili, bila `unsafe`, na bado inaweza kufanya kazi bila kiasi ndani ya uwezo wa stack pale `alloc` imezimwa

## Mfano wa Matumizi

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Umbali wa urekebisho wa baiti wa gharama kipimo kimoja (Myers paralleli ya biti).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Urefu wa awali na mwisho ya pamoja ya SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Umbali wa urekebisho wa Unicode wa mstari wa herufi wa UTF-8.
  let d_uni = try_edit_str("awali ya majaribio ya Kichina_甲乙丙_mwisho", "awali ya majaribio ya Kichina_甲丁丙戊_mwisho").expect("thabiti");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Umbali wa Levenshtein wenye uzani unaolingana na maana ya PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Kukataa uzani hasi.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Maelezo ya Muunganiko

- `Cost`: muundo wa uzani wa vitendo usio hasi, unaojumuisha sehemu za `ins`, `del`, `sub` na `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: enum ya makosa, inayojumuisha `NegativeCost`, `InputTooLong`, `Overflow`, inayotekeleza `Display` na `core::error::Error`
- `edit_bytes`: umbali wa urekebisho wa sehemu za baiti wa gharama kipimo kimoja (inahitaji sifa ya `alloc` iliifunguliwe)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: umbali wa urekebisho wa gharama kipimo kimoja unaoweza kurejesha makosa, unaoimarisha vitendo vya `no_std` bila kiasi
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: umbali wa urekebisho wenye uzani sahihi chini ya uzani wowote usio hasi
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: umbali wa urekebisho wenye uzani wenye ukatili wa kikomo, unarejesha `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: kukokotoa urefu wa awali na mwisho wa baiti ya pamoja wenye urefu mkubwa kwa kutumia agizo la vekta

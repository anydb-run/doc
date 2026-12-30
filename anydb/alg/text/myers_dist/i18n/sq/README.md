# myers_dist

Librari i largësisë së redaktimit me Myers paralel me bitë dhe i largësisë së peshuar Levenshtein me shirit të Ukkonen-it, i cili mbështet `no_std`; përfshin heqjen e paraprakut dhe pasprapashtesës së përbashkëta të bazuar në [fearless_simd](https://crates.io/crates/fearless_simd).

Skenarët me kosto njësi ndjekin rrugën paralele me bitë të Myers-it; skenarët me pesha të personalizuara jo-negative dhe prerje me prag ndjekin programimin dinamik asimetrik me shirit të Ukkonen-it, me semantikë të njëjtë me `levenshtein` dhe `levenshtein_less_equal` të PostgreSQL-it.

## Vlerësimi i performancës

Mjedisi i vlerësimit është Apple M2 Max, me përdorim të skedarit të konfigurimit `bench` (me optimizim kur aktivizohet lidhja e plotë), të gjitha rrugët kanë gjurmë kontrolli identike.

- Gjatësi ASCII 16: Myers 63.12 ns, programim dinamik skalar 250.68 ns (shpejtim 3.97-fish)
- Gjatësi ASCII 64: Myers 277.41 ns, programim dinamik skalar 3581.13 ns (shpejtim 12.91-fish)
- Gjatësi ASCII 128: Myers 857.79 ns, programim dinamik skalar 18604.90 ns (shpejtim 21.69-fish)
- Gjatësi ASCII 255: Myers 2176.60 ns, programim dinamik skalar 69448.55 ns (shpejtim 31.91-fish)
- Gjatësi Unicode 16: prerje karakteresh 80.02 ns, varg 122.71 ns, programim dinamik skalar 337.07 ns (shpejtim 4.21-fish)
- Gjatësi Unicode 64: prerje karakteresh 369.12 ns, varg 650.58 ns, programim dinamik skalar 4393.22 ns (shpejtim 11.90-fish)
- Gjatësi Unicode 128: prerje karakteresh 1620.96 ns, varg 1163.87 ns, programim dinamik skalar 18795.30 ns (shpejtim 11.60-fish)
- Gjatësi Unicode 255: prerje karakteresh 3309.11 ns, varg 4949.59 ns, programim dinamik skalar 72872.69 ns (shpejtim 22.02-fish)
- Paraprak i përbashkët 256 bajtë (mungesë në pozicionin 240): rruga vektoriale 6.69 ns, rruga skalar 95.93 ns (shpejtim 14.33-fish)

## Karakteristikat

- Parapraket dhe pasprapashtesat e përbashkëta hiqen fillimisht me SIMD; vargut UTF-8 u përshtaten kufijtë e karaktereve, duke zvogëluar gjatësinë e llogaritjes kryesore.
- Kostot njësi përdorin algoritmin paralel me bitë të Myers-it: hyrjet e shkurtra ndjekin rrugën me një fjalë, hyrjet e mesme përdorin blloqe shumëfjalëshe në stivë, hyrjet tepër të gjata kthehen te alokimi në grumbull kur `alloc` është aktivizuar.
- Mbështet pesha kërkesore jo-negative për futje, fshirje dhe zëvendësim, si dhe prerjen me prag; kufizon gjerësinë e shiritit sipas zhvendosjes reale të diagonales dhe trajton saktë kostot zero dhe peshat asimetrike.
- Zbatim i pastër Rust-i i sigurt, pa asnjë `unsafe`; edhe kur `alloc` është çaktivizuar, mund të funksionojë pa alokim brenda kapacitetit të stivës.

## Demonstrim i përdorimit

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Largësia e redaktimit të bajteve me kosto njësi (Myers paralel me bitë).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Gjatësia e paraprakut dhe pasprapashtesës së përbashkëta me SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Largësia e redaktimit Unicode për vargu UTF-8.
  let d_uni = try_edit_str("prefikse_prova_kineze_甲乙丙_pasufikse", "prefikse_prova_kineze_甲丁丙戊_pasufikse").expect("vlefshme");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Largësia e peshuar Levenshtein që përputhet me semantikën e PostgreSQL-it.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Refuzon peshat negative.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Shpjegimi i ndërfaqes

- `Cost`: strukturë me pesha jo-negative për veprimet, që përmban fushat `ins`, `del`, `sub` dhe `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: enumerim gabimesh, që përfshin `NegativeCost`, `InputTooLong`, `Overflow`, zbaton `Display` dhe `core::error::Error`
- `edit_bytes`: largësia e redaktimit të prerjeve të bajteve me kosto njësi (kërkon aktivizimin e veçorës `alloc`)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: largësi redaktimi me kosto njësi që mund të kthejnë gabime, duke mbështetur thirrje `no_std` pa alokim
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: largësi të përpikta të peshuara të redaktimit me pesha jo-negative kërkesore
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: largësi të peshuara të redaktimit me prerje sipas pragut, që kthejnë `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: llogaritin gjatësinë e paraprakut dhe pasprapashtesës më të gjatë të përbashkëta në bajtë duke përdorur udhëzime vektoriale

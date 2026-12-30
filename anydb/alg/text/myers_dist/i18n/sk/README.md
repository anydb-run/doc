# myers_dist

Knižnica Myersovho bitovo paralelného editačného a Ukkonena pásového váženého Levenshteinovho algoritmu podporujúca `no_std`, so zabudovaným odstraňovaním spoločných prefiksov a sufiksov založeným na [fearless_simd](https://crates.io/crates/fearless_simd).

Pri jednotkových nákladoch sa používa Myersov bitovo paralelný postup, pri nezáporných vlastných váhach a orezaní podľa prahu sa používa Ukkonenov asymetrický pásový dynamický program; sémantika zostáva v súlade s PostgreSQL `levenshtein` a `levenshtein_less_equal`.

## Hodnotenie výkonu

Testovacie prostredie je Apple M2 Max; merania sa vykonali pomocou konfiguračného súboru `bench` (s optimalizáciami pri zapnutom plnom prepojení), všetky postupy prešli konzistentnou kontrolou odtlačkov.

- ASCII dĺžka 16: Myers 63,12 ns, skalárny dynamický program 250,68 ns (zrýchlenie 3,97-násobne)
- ASCII dĺžka 64: Myers 277,41 ns, skalárny dynamický program 3581,13 ns (zrýchlenie 12,91-násobne)
- ASCII dĺžka 128: Myers 857,79 ns, skalárny dynamický program 18604,90 ns (zrýchlenie 21,69-násobne)
- ASCII dĺžka 255: Myers 2176,60 ns, skalárny dynamický program 69448,55 ns (zrýchlenie 31,91-násobne)
- Unicode dĺžka 16: reznutie znakov 80,02 ns, reťazec 122,71 ns, skalárny dynamický program 337,07 ns (zrýchlenie 4,21-násobne)
- Unicode dĺžka 64: reznutie znakov 369,12 ns, reťazec 650,58 ns, skalárny dynamický program 4393,22 ns (zrýchlenie 11,90-násobne)
- Unicode dĺžka 128: reznutie znakov 1620,96 ns, reťazec 1163,87 ns, skalárny dynamický program 18795,30 ns (zrýchlenie 11,60-násobne)
- Unicode dĺžka 255: reznutie znakov 3309,11 ns, reťazec 4949,59 ns, skalárny dynamický program 72872,69 ns (zrýchlenie 22,02-násobne)
- Spoločný prefix 256 bajtov (nesúlad na pozícii 240): vektorový postup 6,69 ns, skalárny postup 95,93 ns (zrýchlenie 14,33-násobne)

## Funkcionality

- Spoločné prefiksy a sufiksy sa najprv odstraňujú pomocou SIMD; UTF-8 reťazce sa zbiehajú na hraniciach znakov, čím sa skracuje rozsah jadrového výpočtu
- Pri jednotkových nákladoch sa používa Myersov bitovo paralelný algoritmus: krátke vstupy využívajú postup na jednom slove, stredné vstupy viacero slov na zásobníku a veľmi dlhé vstupy pri zapnutom `alloc` prechádzajú na alokáciu na haldé
- Podporuje ľubovoľné nezáporné váhy vloženia, odstránenia a substitúcie aj orezanie podľa prahu; šírka pásma sa obmedzuje podľa skutočného posunu po diagonále, korektne sa spracúva nulová nákladovosť aj asymetrické váhy
- Čisto bezpečná implementácia v Ruste bez jediného `unsafe`; aj po vypnutí `alloc` funguje bez alokácie v rámci kapacity zásobníka

## Ukážka použitia

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Editačná vzdialenosť bajtových reznutí s jednotkovými nákladmi (Myersov bitovo paralelný postup).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Dĺžka spoločného prefiksu a sufiksu pomocou SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Editačná vzdialenosť Unicode znakov v UTF-8 reťazci.
  let d_uni = try_edit_str("sk_predpona_
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Vážená Levenshteinova vzdialenosť v súlade so sémantikou PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Zamietnutie záporných váh.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Popis rozhrania

- `Cost`: nezáporná štruktúra operačných váh, obsahuje polia `ins`, `del`, `sub` a `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: výčet chýb, zahŕňa `NegativeCost`, `InputTooLong`, `Overflow`, implementuje `Display` a `core::error::Error`
- `edit_bytes`: editačná vzdialenosť bajtového rezu s jednotkovými nákladmi (vyžaduje povolený feature `alloc`)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: editačné vzdialenosti s jednotkovými nákladmi, ktoré môžu vrátiť chybu; podporujú bezalokačné volania v prostredí `no_std`
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: presná vážená editačná vzdialenosť pri ľubovoľných nezáporných váhach
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: vážená editačná vzdialenosť s orezaním na prahovú hodnotu, vráti `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: výpočet dĺžky najdlhšieho spoločného bajtového prefixu a suffixu pomocou vektorových inštrukcií

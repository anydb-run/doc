# myers_dist

Knihovna pro bitově paralelní editační vzdálenost podle Myerse a pruhovou váženou Levenshteinovu vzdálenost podle Ukkonena s podporou `no_std`; obsahuje vestavěné odstraňování společných předpon a přípon na základě [fearless_simd](https://crates.io/crates/fearless_simd).

Případy s jednotkovými náklady využívají bitově paralelní postup podle Myerse, nezáporné vlastní váhy a oříznutí podle prahu využívají asymetrické pruhové dynamické programování podle Ukkonena; sémantika odpovídá funkcím PostgreSQL `levenshtein` a `levenshtein_less_equal`.

## Testování výkonu

Testovací prostředí je Apple M2 Max; měření proběhlo s konfiguračním souborem `bench` (optimalizace s úplným propojením na linkeru), kontrolní součty všech postupů odpovídají.

- ASCII délka 16: Myers 63,12 ns, skalární dynamické programování 250,68 ns (zrychlení 3,97×)
- ASCII délka 64: Myers 277,41 ns, skalární dynamické programování 3581,13 ns (zrychlení 12,91×)
- ASCII délka 128: Myers 857,79 ns, skalární dynamické programování 18604,90 ns (zrychlení 21,69×)
- ASCII délka 255: Myers 2176,60 ns, skalární dynamické programování 69448,55 ns (zrychlení 31,91×)
- Unicode délka 16: řez znaků 80,02 ns, řetězec 122,71 ns, skalární dynamické programování 337,07 ns (zrychlení 4,21×)
- Unicode délka 64: řez znaků 369,12 ns, řetězec 650,58 ns, skalární dynamické programování 4393,22 ns (zrychlení 11,90×)
- Unicode délka 128: řez znaků 1620,96 ns, řetězec 1163,87 ns, skalární dynamické programování 18795,30 ns (zrychlení 11,60×)
- Unicode délka 255: řez znaků 3309,11 ns, řetězec 4949,59 ns, skalární dynamické programování 72872,69 ns (zrychlení 22,02×)
- Společná předpona 256 B (nesoulad na pozici 240): vektorový postup 6,69 ns, skalární postup 95,93 ns (zrychlení 14,33×)

## Vlastnosti

- Společné předpony a přípony se nejprve odstraňují pomocí SIMD, UTF-8 řetězce se zúží na hranice znaků a tím se zkrátí délka výpočtů v jádru
- Jednotkové náklady používají bitově paralelní algoritmus podle Myerse: krátké vstupy procházejí jednovýsledkovým zápisem, středně dlouhé vstupy vícevýsledkovými bloky na zásobníku, velmi dlouhé vstupy při zapnutí `alloc` přechází na alokaci na haldě
- Podporuje libovolné nezáporné váhy vložení, odstranění a nahrazení i oříznutí podle prahu; šířka pruhu se omezuje podle skutečného posunu po diagonále, správně se zpracovávají nulové náklady i asymetrické váhy
- Čistě bezpečná implementace v Rustu bez `unsafe`; i po zakázání `alloc` lze běžit bez alokace v rámci kapacity zásobníku

## Ukázka použití

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Editační vzdálenost bajtů s jednotkovými náklady (bitově paralelní postup podle Myerse).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Délka společné předpony a přípony pomocí SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Unicode editační vzdálenost UTF-8 řetězců.
  let d_uni = try_edit_str("cs_test_předpona_áéí_přípona", "cs_test_předpona_áéíú_přípona").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Vážená Levenshteinova vzdálenost se sémantikou shodnou s PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Zamítá záporné váhy.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Popis rozhraní

- `Cost`: struktura nezáporných vah operací s poli `ins`, `del`, `sub` a konstantami `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: výčet chyb zahrnující `NegativeCost`, `InputTooLong`, `Overflow`, implementující `Display` a `core::error::Error`
- `edit_bytes`: editační vzdálenost řezů bajtů s jednotkovými náklady (vyžaduje zapnutou funkci `alloc`)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: editační vzdálenosti s jednotkovými náklady, které mohou vrátit chybu; podporují volání bez alokace v režimu `no_std`
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: přesná vážená editační vzdálenost pro libovolné nezáporné váhy
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: vážená editační vzdálenost s oříznutím podle prahu, vrací `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: výpočet délky nejdelší společné bajtové předpony a přípony pomocí vektorových instrukcí

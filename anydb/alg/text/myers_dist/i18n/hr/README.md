# myers_dist

Knjižnica za Myersovu bitno paralelnu udaljenost uređivanja i Ukkonenov pojasni ponderiranu Levenshteinovu udaljenost s podrškom za `no_std`, ugrađeno uklanjanje zajedničkih prefiksa i sufiksa na temelju [fearless_simd](https://crates.io/crates/fearless_simd).

Scenariji s jediničnim troškom koriste Myersov bitno paralelni put, dok scenariji s nenegativnim prilagodljivim težinama i odrezivanjem praga koriste Ukkonenov asimetrični pojasni algoritam dinamičkog programiranja, uz semantičku usklađenost s PostgreSQLovim `levenshtein` i `levenshtein_less_equal`.

## Procjena performansi

Okruženje procjene: Apple M2 Max, s `bench` konfiguracijskim profilom (optimizirano uz puno povezivanje), mjereno u praksi – svi putovi daju identične otiske provjere.

- ASCII duljina 16: Myers 63.12 ns, skalarno dinamičko programiranje 250.68 ns (ubrzanje 3.97 puta)
- ASCII duljina 64: Myers 277.41 ns, skalarno dinamičko programiranje 3581.13 ns (ubrzanje 12.91 puta)
- ASCII duljina 128: Myers 857.79 ns, skalarno dinamičko programiranje 18604.90 ns (ubrzanje 21.69 puta)
- ASCII duljina 255: Myers 2176.60 ns, skalarno dinamičko programiranje 69448.55 ns (ubrzanje 31.91 puta)
- Unicode duljina 16: presjek znakova 80.02 ns, niz 122.71 ns, skalarno dinamičko programiranje 337.07 ns (ubrzanje 4.21 puta)
- Unicode duljina 64: presjek znakova 369.12 ns, niz 650.58 ns, skalarno dinamičko programiranje 4393.22 ns (ubrzanje 11.90 puta)
- Unicode duljina 128: presjek znakova 1620.96 ns, niz 1163.87 ns, skalarno dinamičko programiranje 18795.30 ns (ubrzanje 11.60 puta)
- Unicode duljina 255: presjek znakova 3309.11 ns, niz 4949.59 ns, skalarno dinamičko programiranje 72872.69 ns (ubrzanje 22.02 puta)
- Zajednički prefiks 256 bajtova (nesklad na poziciji 240): vektorski put 6.69 ns, skalarski put 95.93 ns (ubrzanje 14.33 puta)

## Značajke

- Zajednički prefiks i sufiks prvo se uklanjaju putem SIMD-a, UTF-8 nizi konvergiraju prema granicama znakova, čime se smanjuje duljina središnjeg računanja
- Jedinični trošak koristi Myersov bitno paralelni algoritam: kratki ulazi koriste jednorijedni put, srednji ulazi višerijedne blokove na stogu, a izuzetno dugi ulazi se prijavljuju na dodelu iz slaba pri aktiviranoj `alloc` značajci
- Podrška za poljubite nenegativne težine umetanja, brisanja i zamjene te odrezivanje praga, s ograničenjem širine trake prema stvarnom dijagonalnom pomaku i ispravnim tretiranjem nul-trošaka i asimetričnih težina
- Čisto sigurna Rust implementacija, nula `unsafe`, a pri onemogućenom `alloc`-u i dalje funkcionira bez dodjele unutar kapaciteta stoga

## Primjeri korištenja

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Jedinični trošak – udaljenost uređivanja bajtova (Myers bitno paralelni).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD dužina zajedničkog prefiksa i zajedničkog sufiksa.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Unicode udaljenost uređivanja za UTF-8 niz.
  let d_uni = try_edit_str("cjk_testni_prefiks_甲乙丙_sufiks", "cjk_testni_prefiks_甲丁丙戊_sufiks").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Ponderirana Levenshteinova udaljenost uskladena s PostgreSQL semantikom.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Odbacivanje negativnih težina.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Opis sučelja

- `Cost`: struktura nenegativnih operativnih težina, sadrži polja `ins`, `del`, `sub` te `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: enum grešaka, pokriva `NegativeCost`, `InputTooLong`, `Overflow`; implementira `Display` i `core::error::Error`
- `edit_bytes`: jedinični trošak – udaljenost uređivanja bajtnog presjeka (zahtijeva aktiviranu `alloc` značajku)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: udaljenosti uređivanja s jediničnim troškom koje mogu vratiti grešku; podržavaju pozive bez dodjele u `no_std` režimu
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: točne ponderirane udaljenosti uređivanja za poljubite nenegativne težine
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: ponderirane udaljenosti uređivanja s odrezivanjem praga, vraćaju `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: izračun dužina najduljeg zajedničkog bajtnog prefiksa i sufiksa pomoću vektorskih instrukcija

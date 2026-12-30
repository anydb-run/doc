# myers_dist

Bibliotek for Myers bitparallell redigeringsavstand og Ukkonen-båndvektet Levenshtein-avstand med `no_std`-støtte, med innebygd felles prefix- og suffix-stripping basert på [fearless_simd](https://crates.io/crates/fearless_simd).

Enhetskostnadstilfeller bruker Myers bitparallel sti, mens ikke-negative brukerddefinede vekter og terskelavkapping bruker Ukkonen asymmetrisk båndbasert dynamisk programmering; semantikk er i tråd med PostgreSQL `levenshtein` og `levenshtein_less_equal`.

## Ytelsestesting

Testmiljø: Apple M2 Max, målt med `bench`-profil (optimalisering ved fullstendig kobling), alle stier gir konsistente valideringsfingeraftrykk.

- ASCII-lengde 16: Myers 63.12 ns, skalar dynamisk programmering 250.68 ns (3.97× raskere)
- ASCII-lengde 64: Myers 277.41 ns, skalar dynamisk programmering 3581.13 ns (12.91× raskere)
- ASCII-lengde 128: Myers 857.79 ns, skalar dynamisk programmering 18604.90 ns (21.69× raskere)
- ASCII-lengde 255: Myers 2176.60 ns, skalar dynamisk programmering 69448.55 ns (31.91× raskere)
- Unicode-lengde 16: karakter-slicing 80.02 ns, streng 122.71 ns, skalar dynamisk programmering 337.07 ns (4.21× raskere)
- Unicode-lengde 64: karakter-slicing 369.12 ns, streng 650.58 ns, skalar dynamisk programmering 4393.22 ns (11.90× raskere)
- Unicode-lengde 128: karakter-slicing 1620.96 ns, streng 1163.87 ns, skalar dynamisk programmering 18795.30 ns (11.60× raskere)
- Unicode-lengde 255: karakter-slicing 3309.11 ns, streng 4949.59 ns, skalar dynamisk programmering 72872.69 ns (22.02× raskere)
- Felles prefiks 256 byte (mismatch ved posisjon 240): vektorsti 6.69 ns, skalar sti 95.93 ns (14.33× raskere)

## Egenskaper

- Felles prefiks og suffiks strippes først med SIMD, UTF-8-strenge konvergeres ved karaktergrenser, noe som reduserer lengden på kjerneberegningsdelen
- Enhetskostnad bruker Myers bitparallell algoritme: korte innganger bruker enkeltordssti, mellomstore innganger bruker stakkbaserte flerordsblokker, ekstra lange innganger faller tilbake til heap-allokering når `alloc` er aktivert
- Støtter vilkårlige ikke-negative insetting-, sletting- og substitutionsvekter og terskelavkapping, båndbredde begrenses av faktisk diagonalforflytning, korrekt håndtering av nullkostnad og asymmetriske vekter
- Rent, sikker Rust-implementasjon, null `unsafe`, kjører uten allokering innenfor stakkens kapasitet når `alloc` er deaktivert

## Bruksdemo

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Enhetskostnads byte-redigeringsavstand (Myers bitparallell).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD-felles prefiks- og sufficklengde.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8-strengs Unicode-redigeringsavstand.
  let d_uni = try_edit_str("kinesisk_testprefiks_甲乙丙_suffiks", "kinesisk_testprefiks_甲丁丙戊_suffiks").expect("gyldig");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Vektet Levenshtein-avstand i tråd med PostgreSQL-semantikk.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Negative vekter avvises.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Grensesnittbeskrivelse

- `Cost`: struktur for ikke-negative operasjonsvekter, inneholder feltene `ins`, `del`, `sub` samt `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: feil-enum som dekker `NegativeCost`, `InputTooLong`, `Overflow`, implementerer `Display` og `core::error::Error`
- `edit_bytes`: enhetskostnads byte-slicing redigeringsavstand (krever at `alloc`-feature er aktivert)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: enhetskostnads redigeringsavstand som kan returnere feil, støtter allokering-fri `no_std`-kalling
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: presis vektet redigeringsavstand for vilkårlige ikke-negative vekter
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: vektet redigeringsavstand med terskelavkapping, returnerer `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: beregner lengden på lengst felles byte-prefiks og suffiks basert på vektorinstruksjoner

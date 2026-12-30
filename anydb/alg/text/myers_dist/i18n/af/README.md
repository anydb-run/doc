# myers_dist

Ondersteun `no_std`-kompatibele Myers-bitparallelle redigerafstand- en Ukkonen-gestrepte geweegde Levenshtein-afstandbiblioteke, met ingeboude gedeelde voor- en agtersuffiksvlakking gebaseer op [fearless_simd](https://crates.io/crates/fearless_simd).

Gevalle met eenheidskoste gebruik die Myers-bitparallelle pad; gevalle met nie-negatiewe pasgemaakte gewigte en drempelafsnyping gebruik Ukkonen se asimmetriese gestrepte dinamiese programmering. Die semantiek stem ooreen met PostgreSQL se `levenshtein` en `levenshtein_less_equal`.

## Prestasie-evaluering

Die evalueringomgewing is ’n Apple M2 Max, met metings wat die `bench`-konfiguursie gebruik (optimalisering wanneer volledige skakeling aangeskakel is). Al die paaie se vingerafdrukke is konsekwent.

- ASCII-lengte 16: Myers 63.12 ns, skalêre dinamiese programmering 250.68 ns (3.97× versnelling)
- ASCII-lengte 64: Myers 277.41 ns, skalêre dinamiese programmering 3581.13 ns (12.91× versnelling)
- ASCII-lengte 128: Myers 857.79 ns, skalêre dinamiese programmering 18604.90 ns (21.69× versnelling)
- ASCII-lengte 255: Myers 2176.60 ns, skalêre dinamiese programmering 69448.55 ns (31.91× versnelling)
- Unicode-lengte 16: karakteropsnyding 80.02 ns, string 122.71 ns, skalêre dinamiese programmering 337.07 ns (4.21× versnelling)
- Unicode-lengte 64: karakteropsnyding 369.12 ns, string 650.58 ns, skalêre dinamiese programmering 4393.22 ns (11.90× versnelling)
- Unicode-lengte 128: karakteropsnyding 1620.96 ns, string 1163.87 ns, skalêre dinamiese programmering 18795.30 ns (11.60× versnelling)
- Unicode-lengte 255: karakteropsnyding 3309.11 ns, string 4949.59 ns, skalêre dinamiese programmering 72872.69 ns (22.02× versnelling)
- Gedeelde voorvoegsel van 256 grepe (mismatch by posisie 240): vektorpad 6.69 ns, skalêre pad 95.93 ns (14.33× versnelling)

## Kenmerke

- Gedeelde voor- en agtersuffikse word eers met SIMD afgeskil; UTF-8-strings word by karaktergrense saamgetrek om die kernberekeningslengte te verminder.
- Eenheidskoste gebruik die Myers-bitparallelle algoritme: kort invoer gebruik die enkelwoordpad, medium invoer gebruik gestapelde veelwoordblokke, en buitengewoon lang invoer val terug op hooptoewysing wanneer `alloc` aangeskakel is.
- Ondersteun enige nie-negatiewe inskrywings-, verwyderings- en vervangingsgewigte asook drempelafsnyping. Die bandwydte word volgens die werklike diagonale verskuiwing beperk, en nulkoste en asimmetriese gewigte word korrek hanteer.
- ’n Volledig veilige Rust-implementering sonder enige `unsafe`. Selfs wanneer `alloc` gedeaktiveer is, kan dit binne die stapelkapasiteit sonder toewysing loop.

## Gebruiksdemonstrasie

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Eenheidskoste-greepredigerafstand (Myers-bitparallel).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD-gedeelde voor- en agtersuffikslengtes.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8-string-Unicode-redigerafstand.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Geweegde Levenshtein-afstand wat met PostgreSQL-semantiek ooreenstem.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Weier negatiewe gewigte.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Invoerbeskrywing

- `Cost`: ’n struktuur vir nie-negatiewe operasiegewigte, met die velde `ins`, `del` en `sub`, asook `UNIT`, `new`, `try_new` en `is_unit`.
- `Error`: ’n fout-enumerasie wat `NegativeCost`, `InputTooLong` en `Overflow` insluit, en `Display` en `core::error::Error` implementeer.
- `edit_bytes`: Eenheidskoste-greepopsnyding-redigerafstand (vereis dat die `alloc`-kenmerk aangeskakel word).
- `try_edit_bytes`, `try_edit_chars` en `try_edit_str`: Eenheidskoste-redigerafstandfunksies wat ’n fout kan teruggee en `no_std`-aanroepe sonder toewysing ondersteun.
- `try_distance_bytes`, `try_distance_chars` en `try_distance_str`: Presiese geweegde redigerafstande met enige nie-negatiewe gewigte.
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal` en `try_distance_str_less_equal`: Geweegde redigerafstande met drempelafsnyping wat `min(distance, max_d + 1)` teruggee.
- `common_prefix_len` en `common_suffix_len`: Bereken die langste gedeelde greepvoorvoegsel- en -agtersuffikslengtes met behulp van vektorinstruksies.

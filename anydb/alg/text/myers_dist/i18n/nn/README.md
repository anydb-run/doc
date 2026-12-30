# myers_dist

Eit bibliotek for bitparallell Myers-redigeringsavstand og båndbasert vektet Ukkonen-Levenshtein-avstand som støttar `no_std`, med innebygd fjerning av felles prefiks og suffiks basert på [fearless_simd](https://crates.io/crates/fearless_simd).

Scenarioar med einheitskostnad brukar den bitparalelle Myers-løypa; scenarioar med ikkje-negative tilpassa vekter og terskelavskjering brukar Ukkonen sin asymmetriske båndbaserte dynamiske programmering. Semantikken er i samsvar med `levenshtein` og `levenshtein_less_equal` i PostgreSQL.

## Prestasjonstesting

Testmiljøet er Apple M2 Max, med målingar frå `bench`-profilen (optimalisering ved full lenking). Alle løyper har vorte verifiserte med identiske fingeravtrykk.

- ASCII-lengd 16: Myers 63,12 ns, skalar dynamisk programmering 250,68 ns (3,97 gonger raskare)
- ASCII-lengd 64: Myers 277,41 ns, skalar dynamisk programmering 3581,13 ns (12,91 gonger raskare)
- ASCII-lengd 128: Myers 857,79 ns, skalar dynamisk programmering 18604,90 ns (21,69 gonger raskare)
- ASCII-lengd 255: Myers 2176,60 ns, skalar dynamisk programmering 69448,55 ns (31,91 gonger raskare)
- Unicode-lengd 16: teiknsnitt 80,02 ns, streng 122,71 ns, skalar dynamisk programmering 337,07 ns (4,21 gonger raskare)
- Unicode-lengd 64: teiknsnitt 369,12 ns, streng 650,58 ns, skalar dynamisk programmering 4393,22 ns (11,90 gonger raskare)
- Unicode-lengd 128: teiknsnitt 1620,96 ns, streng 1163,87 ns, skalar dynamisk programmering 18795,30 ns (11,60 gonger raskare)
- Unicode-lengd 255: teiknsnitt 3309,11 ns, streng 4949,59 ns, skalar dynamisk programmering 72872,69 ns (22,02 gonger raskare)
- Felles prefiks på 256 byte (avvik ved posisjon 240): vektorløype 6,69 ns, skalar løype 95,93 ns (14,33 gonger raskare)

## Funksjonalitet

- Felles prefiks og felles suffiks blir først fjerna med SIMD; UTF-8-strengar konvergerer ved teikngrenser, noko som reduserer lengda på den sentrale utrekninga
- Einheitskostnad brukar den bitparalelle Myers-algoritmen: korte inndata brukar ein enkeltordsløype, mellomstore inndata brukar fleirordsblokkar på stabelen, og svært lange inndata fell tilbake til haugallokering når `alloc` er aktivert
- Støttar vilkårlege ikkje-negative vekter for innsetting, sletting og erstatting, samt terskelavskjering; båndbreidda avgrensast ut frå den faktiske diagonalavvikelsen, og nullkostnad og asymmetriske vekter blir handsama korrekt
- Rent trygg Rust-implementering utan `unsafe`; når `alloc` er deaktivert, kan koden framleis køyre utan allokering innanfor stabelkapasiteten

## Bruksemne

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Einheitskostnad for byte-redigeringsavstand (Myers, bitparallell).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Lengd på felles prefiks og suffiks med SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Unicode-redigeringsavstand for UTF-8-strengar.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Vektet Levenshtein-avstand i samsvar med PostgreSQL-semantikken.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Avviser negative vekter.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Grensesnittskildring

- `Cost`: Struktur for ikkje-negative operasjonsvekter med felta `ins`, `del` og `sub`, samt `UNIT`, `new`, `try_new` og `is_unit`
- `Error`: Feilenummerering som omfattar `NegativeCost`, `InputTooLong` og `Overflow`, med implementasjonar av `Display` og `core::error::Error`
- `edit_bytes`: Byte-redigeringsavstand med einheitskostnad (krev at `alloc`-funksjonaliteten er aktivert)
- `try_edit_bytes`, `try_edit_chars` og `try_edit_str`: Einheitskostnads-redigeringsavstand som kan returnere feil, støttar allokeringsfrie `no_std`-kall
- `try_distance_bytes`, `try_distance_chars` og `try_distance_str`: Nøyaktig vektet redigeringsavstand med vilkårlege ikkje-negative vekter
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal` og `try_distance_str_less_equal`: Vektet redigeringsavstand med terskelavskjering, returnerer `min(distance, max_d + 1)`
- `common_prefix_len` og `common_suffix_len`: Reknar ut lengda på den lengste felles byteprefiksen og -suffiksen ved hjelp av vektorinstruksjonar

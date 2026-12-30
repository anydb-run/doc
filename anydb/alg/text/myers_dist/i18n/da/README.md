# myers_dist

Bibliotek for Myers-baseret bitparallel redigeringsafstand og Ukkonen-baseret båndformet vægtet Levenshtein-afstand med `no_std`-understøttelse, med indbygget fælles præfiks- og suffiksafskring baseret på [fearless_simd](https://crates.io/crates/fearless_simd).

Ved enhedsomkostninger anvendes den bitparallele Myers-vej; ved ikke-negative brugerdefinerede vægte og afkortning via tærskelværdi anvendes Ukkonens asymmetriske båndformede dynamiske programmering. Semantikken er identisk med PostgreSQLs `levenshtein` og `levenshtein_less_equal`.

## Ydeevneevaluering

Evalueringen er udført på en Apple M2 Max med `bench`-profilen (optimeret med fuld LTO aktiveret). Alle veje har gennemgået kontrol med identiske fingeraftryk.

- ASCII-længde 16: Myers 63,12 ns, skalar dynamisk programmering 250,68 ns (3,97 gange hurtigere)
- ASCII-længde 64: Myers 277,41 ns, skalar dynamisk programmering 3581,13 ns (12,91 gange hurtigere)
- ASCII-længde 128: Myers 857,79 ns, skalar dynamisk programmering 18604,90 ns (21,69 gange hurtigere)
- ASCII-længde 255: Myers 2176,60 ns, skalar dynamisk programmering 69448,55 ns (31,91 gange hurtigere)
- Unicode-længde 16: tegnsnit 80,02 ns, streng 122,71 ns, skalar dynamisk programmering 337,07 ns (4,21 gange hurtigere)
- Unicode-længde 64: tegnsnit 369,12 ns, streng 650,58 ns, skalar dynamisk programmering 4393,22 ns (11,90 gange hurtigere)
- Unicode-længde 128: tegnsnit 1620,96 ns, streng 1163,87 ns, skalar dynamisk programmering 18795,30 ns (11,60 gange hurtigere)
- Unicode-længde 255: tegnsnit 3309,11 ns, streng 4949,59 ns, skalar dynamisk programmering 72872,69 ns (22,02 gange hurtigere)
- Fælles præfikse på 256 bytes (mismatch ved position 240): vektorvej 6,69 ns, skalar vej 95,93 ns (14,33 gange hurtigere)

## Funktioner

- Fælles præfikser og suffikser afskilles først ved hjælp af SIMD; UTF-8-strenge konvergerer ved tegngrænser, hvilket reducerer længden af den centrale beregning
- Ved enhedsomkostninger anvendes den bitparallele Myers-algoritme: korte input behandles via en enkelt-tekst-vej, mellemstore input via flere tekstblokke på stakken, og meget lange input falder tilbage til heap-allokering, når `alloc` er aktiveret
- Understøtter vilkårlige ikke-negative vægte for indsættelse, sletning og erstatning samt afkortning via tærskelværdi. Båndbredden begrænses ud fra den faktiske diagonale forskydning, og nulomkostninger samt asymmetriske vægte håndteres korrekt
- Ren og sikker Rust-implementering uden `unsafe`. Selv når `alloc` er deaktiveret, kan den køre uden allokering inden for stakkens kapacitet

## Brugsdemo

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Byte-redigeringsafstand med enhedsomkostninger (Myers, bitparallelt).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Længde på SIMD-delte præfikser og suffikser.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Unicode-redigeringsafstand for UTF-8-strenge.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Vægtet Levenshtein-afstand med semantik, der matcher PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Afviser negative vægte.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Grænsefladebeskrivelse

- `Cost`: Struktur for ikke-negative operationsvægte med felterne `ins`, `del` og `sub` samt `UNIT`, `new`, `try_new` og `is_unit`
- `Error`: Fejl-enum med `NegativeCost`, `InputTooLong` og `Overflow`. Implementerer `Display` og `core::error::Error`
- `edit_bytes`: Byte-slice-redigeringsafstand med enhedsomkostninger (kræver aktivering af `alloc`-featuret)
- `try_edit_bytes`, `try_edit_chars` og `try_edit_str`: Redigeringsafstande med enhedsomkostninger, der kan returnere fejl, og understøtter allokeringfrie kald i `no_std`
- `try_distance_bytes`, `try_distance_chars` og `try_distance_str`: Præcis vægtet redigeringsafstand med vilkårlige ikke-negative vægte
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal` og `try_distance_str_less_equal`: Vægtet redigeringsafstand med afkortning via tærskelværdi; returnerer `min(distance, max_d + 1)`
- `common_prefix_len` og `common_suffix_len`: Beregner længden af den længste fælles byte-præfikse og -suffiks ved hjælp af vektorinstruktioner

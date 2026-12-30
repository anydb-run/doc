# myers_dist

Bibliotek för `no_std` med Myers bitparallell redigeringsdistans och Ukkonens bandade viktade Levenshtein-distans, med inbyggd borttagning av gemensamt prefix och suffix baserad på [fearless_simd](https://crates.io/crates/fearless_simd).

Enhetskostnadsscenarier använder Myers bitparallella sökvägen, scenarier med icke-negativa anpassade vikter och tröskelavskärning använder Ukkonens asymmetriska bandade dynamiska programmering; semantiken är konsistent med PostgreSQLs `levenshtein` respektive `levenshtein_less_equal`.

## Prestandamätning

Testmiljön är Apple M2 Max; mätningar gjorda med `bench`-profilen (optimerad med fullständig länktidsoptimering), alla sökvägar verifierade med konsistenta fingeravtryck.

- ASCII längd 16: Myers 63,12 ns, skalär dynamisk programmering 250,68 ns (3,97-faldig acceleration)
- ASCII längd 64: Myers 277,41 ns, skalär dynamisk programmering 3581,13 ns (12,91-faldig acceleration)
- ASCII längd 128: Myers 857,79 ns, skalär dynamisk programmering 18604,90 ns (21,69-faldig acceleration)
- ASCII längd 255: Myers 2176,60 ns, skalär dynamisk programmering 69448,55 ns (31,91-faldig acceleration)
- Unicode längd 16: teckensegment 80,02 ns, sträng 122,71 ns, skalär dynamisk programmering 337,07 ns (4,21-faldig acceleration)
- Unicode längd 64: teckensegment 369,12 ns, sträng 650,58 ns, skalär dynamisk programmering 4393,22 ns (11,90-faldig acceleration)
- Unicode längd 128: teckensegment 1620,96 ns, sträng 1163,87 ns, skalär dynamisk programmering 18795,30 ns (11,60-faldig acceleration)
- Unicode längd 255: teckensegment 3309,11 ns, sträng 4949,59 ns, skalär dynamisk programmering 72872,69 ns (22,02-faldig acceleration)
- Gemensamt prefix 256 byte (missmatch vid position 240): vektorväg 6,69 ns, skalär väg 95,93 ns (14,33-faldig acceleration)

## Egenskaper

- Gemensamt prefix och suffix tas bort först via SIMD; UTF-8-strängar konvergerar vid teckengräns och kärnberäkningslängden minskar
- Enhetskostnad använder Myers bitparallella algoritm: korta inmatningar går via enordnads sökväg, medelstora inmatningar via flerordnadsblock på stacken, mycket långa inmatningar faller tillbaka på hopptilldelning när `alloc` är aktiverat
- Stödjer godtyckliga icke-negativa insättning-, raderings- och ersättningsvikter samt tröskelavskärning; bandbredden begränsas enligt faktisk diagonal offset och nollkostnad respektive asymmetriska vikter hanteras korrekt
- Ren säker Rust-implementering, noll `unsafe`; körs fortfarande utan minnestilldelning inom stackkapacitet när `alloc` är inaktiverat

## Användningsdemonstration

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Byte-redigeringsdistans med enhetskostnad (Myers bitparallell).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD-längd av gemensamt prefix och suffix.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Unicode-redigeringsdistans för UTF-8-sträng.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("giltig");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Viktad Levenshtein-distans anpassad till PostgreSQLs semantik.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Avvisar negativa vikter.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## API-beskrivning

- `Cost`: struktur med icke-negativa operationsvikter, innehåller fälten `ins`, `del`, `sub` samt `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: felenumeration, omfattar `NegativeCost`, `InputTooLong`, `Overflow`; implementerar `Display` och `core::error::Error`
- `edit_bytes`: byte-segmentredigeringsdistans med enhetskostnad (kräver aktiverad `alloc`-funktion)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: enhetskostnadsredigeringsdistans som kan returnera fel; stöder minnestilldelningsfria `no_std`-anrop
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: exakt viktad redigeringsdistans vid godtyckliga icke-negativa vikter
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: viktad redigeringsdistans med tröskelavskärning, returnerar `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: beräknar längden av längst gemensamt byteprefix respektive suffix via vektorinstruktioner

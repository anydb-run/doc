# myers_dist

Bibliotheko de Myers bitparallela redakta distanco kaj Ukkonen benda peza Levenshtein-distanco, kiu subtenas `no_std`, kun enkonstruita komuna antaŭsekva kaj postsekva forigo bazita sur [fearless_simd](https://crates.io/crates/fearless_simd).

Unuopa-peca scenoj uzas la Myers bitparalelan vojon; scenoj kun nenegativaj uzadefinataj pezoj kaj sojltrompo uzas Ukkonen neasimetrian bandan dinamikan programadon, kun semantiko kongrua al `levenshtein` kaj `levenshtein_less_equal` en PostgreSQL.

## Perfomectoj

La pruftesta medio estas Apple M2 Max; uzante la `bench` agordan dosieron (optimigita ĉe plena ligado), ĉiuj vojoj donis konformajn kontrolsumojn.

- ASCII longeco 16: Myers 63.12 ns, skalaro dinamika programado 250.68 ns (akcelerado ×3.97)
- ASCII longeco 64: Myers 277.41 ns, skalaro dinamika programado 3581.13 ns (akcelerado ×12.91)
- ASCII longeco 128: Myers 857.79 ns, skalaro dinamika programado 18604.90 ns (akcelerado ×21.69)
- ASCII longeco 255: Myers 2176.60 ns, skalaro dinamika programado 69448.55 ns (akcelerado ×31.91)
- Unicode longeco 16: karakteroj-tranĉo 80.02 ns, stringo 122.71 ns, skalaro dinamika programado 337.07 ns (akcelerado ×4.21)
- Unicode longeco 64: karakteroj-tranĉo 369.12 ns, stringo 650.58 ns, skalaro dinamika programado 4393.22 ns (akcelerado ×11.90)
- Unicode longeco 128: karakteroj-tranĉo 1620.96 ns, stringo 1163.87 ns, skalaro dinamika programado 18795.30 ns (akcelerado ×11.60)
- Unicode longeco 255: karakteroj-tranĉo 3309.11 ns, stringo 4949.59 ns, skalaro dinamika programado 72872.69 ns (akcelerado ×22.02)
- Komuna antaŭsekvo 256 bajtoj (nedepreno ĉe pozicio 240): vektora vojo 6.69 ns, skala vojo 95.93 ns (akcelerado ×14.33)

## Ecoj

- Komuna antaŭsekvo kaj komuna postsekvo unue foriĝas per SIMD; UTF-8 stringoj konverĝas ĉe karakteraj randoj, reduktante la longecon de la kerna kalkulo
- Unuopa pezo uzas la Myers bitparalelan algoritmon: kortaj enigoj iras la unu-vortan vojon, mezlongaj enigoj iras la plurvortajn blokojn sur la stacko, superlongaj enigoj revenas al heap-aloke kiam `alloc` estas ebligita
- Subtenas arbitrajn nenegativajn enspezajn, forigajn kaj anstataŭajn pezojn kaj sojltrompon; limigas larĝon laŭ realaj diagonaj deŝovoj, pritraktante nulpezojn kaj neasimetriajn pezojn ĝuste
- Pura sekura Rust-implementaĵo, nula `unsafe`; eblas funkcii sen alokado ene de stack-kapacito eĉ kiam `alloc` estas malŝaltita

## Uzodekstremplo

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Unuopa-peca bajta redakta distanco (Myers bitparallela).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD komuna antaŭsekva kaj postsekva longeco.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 stringa Unicode redakta distanco.
  let d_uni = try_edit_str("Ĉina-testo-antaŭsekvo_Ĵi-Ét-Béng_postsekvo", "Ĉina-testo-antaŭsekvo_Ĵi-Ding-Béng-Wù_postsekvo").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Peza Levenshtein-distanco kongrua al la semantiko de PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Recuzi negativajn pezojn.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Interfaca priskribo

- `Cost`: nenegativa operacia peza strukturo, enhavante la kampojn `ins`, `del`, `sub` kaj la metodojn `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: erara enumeracio, kovrante `NegativeCost`, `InputTooLong`, `Overflow`, implikante `Display` kaj `core::error::Error`
- `edit_bytes`: unuopa-peca bajta tranĉa redakta distanco (postulas ebligon de la `alloc` eco)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: erarebla unuopa-peca redakta distanco, subtenante sen-aloĝan `no_std` vokon
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: preciza peza redakta distanco sub arbitraj nenegativaj pezoj
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: peza redakta distanco kun sojltrompo, revenuanta `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: kalkulanta la longecon de la plej longa komuna bajta antaŭsekvo kaj postsekvo per vektoraj instrukcioj

# myers_dist

Llyfrgell fwrdd golygu paralel-bitau Myers a fwrdd Levenshtein wedi'i phwysoli Ukkonen sy'n cefnogi `no_std`, gyda thynnu rhagflaenoriaid a chanlyniadau cydweithredol yn seiliedig ar [fearless_simd](https://crates.io/crates/fearless_simd).

Mewn senarios â choст uned, dilynnir llwybr paralel-bitau Myers; mewn senarios â phwysau addasadwy an-negyddol a thorri ar y trothwy, dilynnir rhaglennu dinamig band anghymesur Ukkonen. Mae'r ystyr yn gyson â `levenshtein` a `levenshtein_less_equal` yn PostgreSQL.

## Gwerthusiad Perfformiad

Yr amgylchedd gwerthusiad yw Apple M2 Max, gan ddefnyddio'r ffeil gosodiadau `bench` (gan optimeiddio pan mae cysylltu llawn wedi'i alluogi); profwyd pob llwybr a chadarnhawyd bod eu hapysgrifau yn gyson.

- Hyd ASCII 16: Myers 63.12 ns, rhaglennu dinamig sgalar 250.68 ns (cyflymiad 3.97 gwaith)
- Hyd ASCII 64: Myers 277.41 ns, rhaglennu dinamig sgalar 3581.13 ns (cyflymiad 12.91 gwaith)
- Hyd ASCII 128: Myers 857.79 ns, rhaglennu dinamig sgalar 18604.90 ns (cyflymiad 21.69 gwaith)
- Hyd ASCII 255: Myers 2176.60 ns, rhaglennu dinamig sgalar 69448.55 ns (cyflymiad 31.91 gwaith)
- Hyd Unicode 16: darn o gymeriadau 80.02 ns, llythrennyn 122.71 ns, rhaglennu dinamig sgalar 337.07 ns (cyflymiad 4.21 gwaith)
- Hyd Unicode 64: darn o gymeriadau 369.12 ns, llythrennyn 650.58 ns, rhaglennu dinamig sgalar 4393.22 ns (cyflymiad 11.90 gwaith)
- Hyd Unicode 128: darn o gymeriadau 1620.96 ns, llythrennyn 1163.87 ns, rhaglennu dinamig sgalar 18795.30 ns (cyflymiad 11.60 gwaith)
- Hyd Unicode 255: darn o gymeriadau 3309.11 ns, llythrennyn 4949.59 ns, rhaglennu dinamig sgalar 72872.69 ns (cyflymiad 22.02 gwaith)
- Rhagflaen gydweithredol 256 beit (anghydweddiad ar safle 240): llwybr fector 6.69 ns, llwybr sgalar 95.93 ns (cyflymiad 14.33 gwaith)

## Nodweddion

- Tynnir y rhagflaen a'r canlyniad cydweithredol yn gyntaf gan SIMD; mae llythrennynnau UTF-8 yn cydgyfeirio ar ffiniau cymeriadau, gan leihau hyd y cyfrifiad craidd.
- Ar gyfer cost uned, defnyddir algorithm paralel-bitau Myers: mewnbynnau byrion yn dilyn llwybr un gair, mewnbynnau canolig yn defnyddio blociau aml-gair ar y stac, ac mewnbynnau hynod hir yn dychwelyd i ddyfarniad y pile pan fydd `alloc` wedi'i alluogi.
- Cefnogir unrhyw bwysau mewnosod, dileu a newid an-negyddol, ynghyd â thorri ar y trothwy; cyfyngir y band yn ôl y gollyngiad diagonol go iawn, a thrin cost sero a phwysau anghymesur yn gywir.
- Gweithrediad Rust hollol ddiogel, heb unrhyw `unsafe`; hyd yn oed pan fydd `alloc` wedi'i analluogi, gall weithredu heb ddyfarniad o fewn cyfanswm y stac.

## Dangos Defnydd

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Fwrdd golygu beit â chost uned (Myers paralel-bitau).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Hyd y rhagflaen a'r canlyniad cydweithredol SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Fwrdd golygu Unicode ar gyfer llythrennynnau UTF-8.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Fwrdd Levenshtein wedi'i phwysoli sy'n cyd-fynd ag ystyr PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Gwrthod pwysau negyddol.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Esboniad Rhyngwyneb

- `Cost`: strwythur pwysau gweithrediadau an-negyddol, sy'n cynnwys y meysydd `ins`, `del`, `sub`, ynghyd ag `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: enwm gwallau, sy'n cwmpasu `NegativeCost`, `InputTooLong`, `Overflow`, ac yn gweithredu `Display` a `core::error::Error`
- `edit_bytes`: fwrdd golygu darn beit â chost uned (mae angen alluogi nodwedd `alloc`)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: fwrddau golygu â chost uned sy'n gallu dychwelyd gwallau, ac sy'n cefnogi galwadau `no_std` heb ddyfarniad
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: fwrddau golygu manwl wedi'u pwysoli dan unrhyw bwysau an-negyddol
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: fwrddau golygu wedi'u pwysoli â thorri ar y trothwy, gan ddychwelyd `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: cyfrifir hyd y rhagflaen a'r canlyniad beit hiraf sy'n cael eu rhannu gan ddefnyddio gorchmynion fector

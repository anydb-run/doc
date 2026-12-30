# myers_dist

Leabharlann a tha a' toirt taic do `no_std` airson astar deasachaidh bit-cho-shìnte Myers agus astar Levenshtein cuideamichte stiallach Ukkonen, le sgaothadh ro-ràidh is sufix chaochlaideach togte stèidhichte air [fearless_simd](https://crates.io/crates/fearless_simd).

Ann an suidheachaidhean le cosgais aonaid, thèid slighe bit-cho-shìnte Myers a ghabhail; ann an suidheachaidhean le cuideaman sònraichte neo-àicheil agus gearradh crìoch, thèid prògramadh dinimigeach stiallach neo-choomharraichte Ukkonen a ghabhail, le seòmas co-ionann ri `levenshtein` agus `levenshtein_less_equal` ann am PostgreSQL.

## Dearbhadh coileanaidh

Chaidh na deuchainnean a dhèanamh air Apple M2 Max le fìle-suidhichidh `bench` (le àirteachadh airson ceangal iomlan), agus chaidh dearbhadh gu bheil na lùban-sgrìobhaidh air na slighean uile co-ionann.

- Faid ASCII 16: Myers 63.12 ns, prògramadh dinimigeach scalarach 250.68 ns (luathachadh 3.97 uair)
- Faid ASCII 64: Myers 277.41 ns, prògramadh dinimigeach scalarach 3581.13 ns (luathachadh 12.91 uair)
- Faid ASCII 128: Myers 857.79 ns, prògramadh dinimigeach scalarach 18604.90 ns (luathachadh 21.69 uair)
- Faid ASCII 255: Myers 2176.60 ns, prògramadh dinimigeach scalarach 69448.55 ns (luathachadh 31.91 uair)
- Faid Unicode 16: gearradh-charactar 80.02 ns, sreang 122.71 ns, prògramadh dinimigeach scalarach 337.07 ns (luathachadh 4.21 uair)
- Faid Unicode 64: gearradh-charactar 369.12 ns, sreang 650.58 ns, prògramadh dinimigeach scalarach 4393.22 ns (luathachadh 11.90 uair)
- Faid Unicode 128: gearradh-charactar 1620.96 ns, sreang 1163.87 ns, prògramadh dinimigeach scalarach 18795.30 ns (luathachadh 11.60 uair)
- Faid Unicode 255: gearradh-charactar 3309.11 ns, sreang 4949.59 ns, prògramadh dinimigeach scalarach 72872.69 ns (luathachadh 22.02 uair)
- Ro-ràdh chaochlaideach 256 bait (mì-cho-fhreagairt aig suidheachadh 240): slighe bheactar 6.69 ns, slighe scalarach 95.93 ns (luathachadh 14.33 uair)

## Feartan

- Thèid ro-ràdh chaochlaideach agus sufix chaochlaideach a sgaothadh le SIMD an toiseach; thèid sreangan UTF-8 a cho-chruinneachadh aig crìochan charactar gus fad a' chomhputaidh mheadhanaich a lùghdachadh
- Airson cosgais aonaid, cleachdar algairim bit-cho-shìnte Myers: airson ion-chur goirid, slighe aon fhacail; airson ion-chur meadhanach, blocaichean ioma-fhacail air a' mbonn; airson ion-chur fada, tilleadh gu sgaradh air a' chreach nuair a tha `alloc` fosgailte
- Taic airson cuideaman sguabadh, toirt air falbh agus iomlaid sam bith neo-àicheil agus gearradh crìoch, cuingeachadh leud-banna a rèir sgurp diaganaile fìor, làimhseachadh ceart air cosgais neoni agus cuideaman neo-choomharraichte
- Cruthachadh Rust tèaraint fialaidh, gun `unsafe`; fiù 's nuair a tha `alloc` air dheth, faodar a ruith gun sgaradh taobh a-staigh comas a' mbonn

## Dealbhamaid chleachdaidh

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Astar deasachaidh bait le cosgais aonaid (Myers bit-cho-shìnte).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Faid ro-ràidh chaochlaideach agus sufix chaochlaideach SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Astar deasachaidh Unicode airson sreangan UTF-8.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Astar Levenshtein cuideamichte a tha a' co-fhreagairt ri seòmas PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Cuiridh e casg air cuideaman àicheil.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Mìneachadh nan eadar-aghaidhean

- `Cost`: structar cuideaman obrachaidh neo-àicheil, a' gabhail a-steach raointean `ins`, `del`, `sub` is `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: enum mhearachdan a tha a' gabhail a-steach `NegativeCost`, `InputTooLong`, `Overflow`, a tha a' cur an gnìomh `Display` is `core::error::Error`
- `edit_bytes`: astar deasachaidh gearraidh-bheit le cosgais aonaid (feumar am feart `alloc` a chur air)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: astaran deasachaidh le cosgais aonaid a dh'fhaodas mearachd a thilleadh, a tha a' toirt taic do ghairmean `no_std` gun sgaradh
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: astar deasachaidh cuideamichte mionaideach fo chuideaman neo-àicheil sam bith
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: astar deasachaidh cuideamichte le gearradh crìoch, a' tilleadh `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: fad an ro-ràidh is an sufix chaochlaideach as fhaide, air an àireamhachadh le stiùiridhean bheactair

# myers_dist

Taisce atá ag tacú le `no_std` le haghaidh dháileadh eagarthóireachta bit-pharaleal Myers agus dháileadh Levenshtein mheáite ribeach Ukkonen, le baint roghainneach chomhchéannaí agus comhshuíomh ionsuite bunaithe ar [fearless_simd](https://crates.io/crates/fearless_simd).

I gcásanna a bhfuil costas aonaid i gceist, roghnaítear conair bit-pharaleal Myers; i gcásanna a bhfuil meáin shaincheaptha neamhdhiúltacha agus gearradh le tairseach i gceist, roghnaítear claochlú dinimiciúil ribeach neamhshiméadrach Ukkonen. Tá an t-semantraíocht comhsheasmhach le `levenshtein` agus `levenshtein_less_equal` in PostgreSQL.

## Meastóireacht ar fheidhmíocht

Rinneadh an mheastóireacht ar Apple M2 Max, ag úsáid an chomhad cumraíochta `bench` (le feabhsúchán nuair a bhíonn nascadh iomlán cumasaithe). Bhí méadrachtaí comhsheasmhacha ag gach conair.

- Fad ASCII 16: Myers 63.12 ns, claochlú dinimiciúil scálaithe 250.68 ns (méadú 3.97 uair)
- Fad ASCII 64: Myers 277.41 ns, claochlú dinimiciúil scálaithe 3581.13 ns (méadú 12.91 uair)
- Fad ASCII 128: Myers 857.79 ns, claochlú dinimiciúil scálaithe 18604.90 ns (méadú 21.69 uair)
- Fad ASCII 255: Myers 2176.60 ns, claochlú dinimiciúil scálaithe 69448.55 ns (méadú 31.91 uair)
- Fad Unicode 16: sleamhnán carachtar 80.02 ns, string 122.71 ns, claochlú dinimiciúil scálaithe 337.07 ns (méadú 4.21 uair)
- Fad Unicode 64: sleamhnán carachtar 369.12 ns, string 650.58 ns, claochlú dinimiciúil scálaithe 4393.22 ns (méadú 11.90 uair)
- Fad Unicode 128: sleamhnán carachtar 1620.96 ns, string 1163.87 ns, claochlú dinimiciúil scálaithe 18795.30 ns (méadú 11.60 uair)
- Fad Unicode 255: sleamhnán carachtar 3309.11 ns, string 4949.59 ns, claochlú dinimiciúil scálaithe 72872.69 ns (méadú 22.02 uair)
- Comhchéannaí 256 bait (mí-oiriúnú ag suíomh 240): conair veicteora 6.69 ns, conair scálaithe 95.93 ns (méadú 14.33 uair)

## Gnéithe

- Baintear comhchéannaí agus comhshuíomh ar dtús le SIMD; comhaontaítear stringeanna UTF-8 ag teorainneacha carachtar chun fad na ríomhanna lárnacha a laghdú.
- Úsáidtear algartam bit-pharaleal Myers le haghaidh costais aonaid: roghnaítear conair aonfhocail do theaghmaí ghearra, bloic ilfhocail ar an stack do theaghmaí mheánfhaid, agus téann teaghmaí thar fhóir ar ais go n-aisíocadh ar an gcarn nuair a bhíonn `alloc` cumasaithe.
- Tacaítear le meáin neamhdhiúltacha aonchineála le haghaidh ionsáite, scriosta agus ionadaithe, chomh maith le gearradh le tairseach; srianar an leathainbhanda de réir an tsochair fíor-dhiagonal agus déantar cóireáil cheart ar chostais nialasacha agus ar mheáin neamhshiméadracha.
- Cur síos Rust glanshábháilte, gan aon `unsafe`; fiú nuair a bhíonn `alloc` díchumasaithe, féadfar é a rith gan aon aisíocadh laistigh de chomhéadan an stac.

## Léirithe úsáide

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Dáileadh eagarthóireachta bait le costas aonaid (Myers bit-pharaleal).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Fad comhchéannaí agus comhshuíomhanna SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Dáileadh eagarthóireachta Unicode do stringeanna UTF-8.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Dáileadh Levenshtein meáite a chomhchuibhíonn le semantraí PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Diúltaítear do mheáin dhiúltacha.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Míniú ar na comhéadain

- `Cost`: struchtúr meán neamhdhiúltach don oibríocht, lena n-áirítear na réimsí `ins`, `del`, `sub`, chomh maith le `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: eilímint earráide, lena n-áirítear `NegativeCost`, `InputTooLong`, `Overflow`; léiríonn sí `Display` agus `core::error::Error`
- `edit_bytes`: dáileadh eagarthóireachta sleamhnán bait le costas aonaid (teastaíonn gné `alloc` a bheith cumasaithe)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: dáileadh eagarthóireachta le costas aonaid a d'fhéadfadh earráid a thabhairt ar ais; tacaíonn siad le glaoiteachtaí `no_std` gan aisíocadh
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: dáileadh eagarthóireachta mheáite beacht faoi mheáin neamhdhiúltacha aonchineála
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: dáileadh eagarthóireachta mheáite le gearradh le tairseach; tugann siad ar ais `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: fad an chomhchéannaí agus an chomhshuímh is faide (bait), ríofa le horduithe veicteora

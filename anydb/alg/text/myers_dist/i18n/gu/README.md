# myers_dist

`no_std` ને સપોર્ટ કરતી Myers બિટ-પેરેલેલ એડિટિંગ ડિસ્ટન્સ અને Ukkonen બેન્ડ-આધારિત વેઇટેડ Levenshtein ડિસ્ટન્સ લાઇબ્રેરી, જેમાં [fearless_simd](https://crates.io/crates/fearless_simd) પર આધારિત શેર્ડ પ્રીફિક્સ-સફિક્સ સ્ટ્રિપિંગ અંતર્નિર્મિત છે.

યુનિટ-કોસ્ટ સ્થિતિઓમાં Myers બિટ-પેરેલેલ પાથ અપનાવવામાં આવે છે, બિન-નેગેટિવ કસ્ટમ વેઇટ્સ અને થ્રેશોલ્ડ ટ્રંકેશનની સ્થિતિઓમાં Ukkonen અસમમિત બેન્ડ ડાયનેમિક પ્રોગ્રામિંગ વપરાય છે; સેમેન્ટિક્સ PostgreSQL ના `levenshtein` અને `levenshtein_less_equal` સાથે સુસંગત છે.

## પ્રદર્શન મૂલ્યાંકન

મૂલ્યાંકન વાતાવરણ Apple M2 Max છે; `bench` કૉન્ફિગરેશન ફાઇલનો ઉપયોગ કરીને (સંપૂર્ણ લિંકિંગ સક્ષમ કરતી વખતે ઑપ્ટિમાઇઝેશન સાથે) વાસ્તવિક પરીક્ષણ કરવામાં આવ્યું છે, તમામ પાથના વેરિફિકેશન ફિંગરપ્રિન્ટ્સ સુસંગત છે.

- ASCII લંબાઈ 16: Myers 63.12 ns, સ્કેલર ડાયનેમિક પ્રોગ્રામિંગ 250.68 ns (3.97 ગણો વેગવધારો)
- ASCII લંબાઈ 64: Myers 277.41 ns, સ્કેલર ડાયનેમિક પ્રોગ્રામિંગ 3581.13 ns (12.91 ગણો વેગવધારો)
- ASCII લંબાઈ 128: Myers 857.79 ns, સ્કેલર ડાયનેમિક પ્રોગ્રામિંગ 18604.90 ns (21.69 ગણો વેગવધારો)
- ASCII લંબાઈ 255: Myers 2176.60 ns, સ્કેલર ડાયનેમિક પ્રોગ્રામિંગ 69448.55 ns (31.91 ગણો વેગવધારો)
- Unicode લંબાઈ 16: કેરેક્ટર સ્લાઇસ 80.02 ns, સ્ટ્રિંગ 122.71 ns, સ્કેલર ડાયનેમિક પ્રોગ્રામિંગ 337.07 ns (4.21 ગણો વેગવધારો)
- Unicode લંબાઈ 64: કેરેક્ટર સ્લાઇસ 369.12 ns, સ્ટ્રિંગ 650.58 ns, સ્કેલર ડાયનેમિક પ્રોગ્રામિંગ 4393.22 ns (11.90 ગણો વેગવધારો)
- Unicode લંબાઈ 128: કેરેક્ટર સ્લાઇસ 1620.96 ns, સ્ટ્રિંગ 1163.87 ns, સ્કેલર ડાયનેમિક પ્રોગ્રામિંગ 18795.30 ns (11.60 ગણો વેગવધારો)
- Unicode લંબાઈ 255: કેરેક્ટર સ્લાઇસ 3309.11 ns, સ્ટ્રિંગ 4949.59 ns, સ્કેલર ડાયનેમિક પ્રોગ્રામિંગ 72872.69 ns (22.02 ગણો વેગવધારો)
- શેર્ડ પ્રીફિક્સ 256 બાઇટ (સ્થાન 240 પર અમેચ): વેક્ટર પાથ 6.69 ns, સ્કેલર પાથ 95.93 ns (14.33 ગણો વેગવધારો)

## સુવિધાઓ

- શેર્ડ પ્રીફિક્સ અને શેર્ડ સફિક્સ પહેલાં SIMD દ્વારા સ્ટ્રિપ કરવામાં આવે છે, UTF-8 સ્ટ્રિંગ્સને કેરેક્ટર બાઉન્ડ્રી પર કન્વર્જ કરવામાં આવે છે, જેથી મુખ્ય ગણતરીની લંબાઈ ઘટે છે
- યુનિટ-કોસ્ટ માટે Myers બિટ-પેરેલેલ એલ્ગોરિધમ વપરાય છે: ટૂંકા ઇનપુટ માટે સિંગલ-વર્ડ પાથ, મધ્યમ ઇનપુટ માટે સ્ટેક પરના મલ્ટિવર્ડ બ્લોક્સ, અતિ-લાંબા ઇનપુટ માટે `alloc` સક્ષમ હોય ત્યારે હીપ-એલોકેશન તરફ રિગ્રેડ
- કોઈપણ બિન-નેગેટિવ ઇન્સર્શન, ડિલીશન અને સબ્સ્ટિટ્યુશન વેઇટ્સ તથા થ્રેશોલ્ડ ટ્રંકેશનને સપોર્ટ કરે છે; વાસ્તવિક ડાયેગોનલ ઑફસેટ અનુસાર બેન્ડવિડ્થ મર્યાદિત કરે છે, શૂન્ય-કોસ્ટ અને અસમમિત વેઇટ્સને યોગ્ય રીતે સંભાળે છે
- પૂર્ણપણે સલામત Rust અમલીકરણ, કોઈ `unsafe` નથી; `alloc` અક્ષમ હોય ત્યારે પણ સ્ટેક ક્ષમતાની અંદર બિન-એલોકેશન પ્રક્રિયા ચાલી શકે છે

## ઉપયોગનું પ્રદર્શન

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // યુનિટ-કોસ્ટ બાઇટ એડિટિંગ ડિસ્ટન્સ (Myers બિટ-પેરેલેલ).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD શેર્ડ પ્રીફિક્સ અને શેર્ડ સફિક્સની લંબાઈ.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 સ્ટ્રિંગનું Unicode એડિટિંગ ડિસ્ટન્સ.
  let d_uni = try_edit_str("ચાઇનિઝ_ટેસ્ટ_પ્રીફિક્સ_અ_બ_ક_સફિક્સ", "ચાઇનિઝ_ટેસ્ટ_પ્રીફિક્સ_અ_દ_ક_એ_સફિક્સ").expect("વૈધ");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // PostgreSQL સેમેન્ટિક્સ સાથે સુસંગત વેઇટેડ Levenshtein ડિસ્ટન્સ.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // નેગેટિવ વેઇટ્સને નકારી નાખે છે.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## ઇન્ટરફેસ વિવરણ

- `Cost`: બિન-નેગેટિવ ઓપરેશન વેઇટ્સ સ્ટ્રક્ચર, જેમાં `ins`, `del`, `sub` ફિલ્ડ્સ તથા `UNIT`, `new`, `try_new`, `is_unit` સામેલ છે
- `Error`: એરર એન્યુમરેશન, જે `NegativeCost`, `InputTooLong`, `Overflow`ને આવરી લે છે; `Display` અને `core::error::Error` અમલીકૃત કરે છે
- `edit_bytes`: યુનિટ-કોસ્ટ બાઇટ સ્લાઇસ એડિટિંગ ડિસ્ટન્સ (`alloc` ફીચર સક્ષમ કરવું જરૂરી છે)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: એરર પાછું આપી શકતી યુનિટ-કોસ્ટ એડિટિંગ ડિસ્ટન્સ; બિન-એલોકેશન `no_std` કૉલ્સને સપોર્ટ કરે છે
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: કોઈપણ બિન-નેગેટિવ વેઇટ્સ હેઠળનું ચોક્કસ વેઇટેડ એડિટિંગ ડિસ્ટન્સ
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: થ્રેશોલ્ડ ટ્રંકેશન સાથેનું વેઇટેડ એડિટિંગ ડિસ્ટન્સ, જે `min(distance, max_d + 1)` પાછું આપે છે
- `common_prefix_len`, `common_suffix_len`: વેક્ટર ઇન્સ્ટ્રક્શન આધારિત સૌથી લાંબા શેર્ડ બાઇટ પ્રીફિક્સ અને સફિક્સની લંબાઈની ગણતરી

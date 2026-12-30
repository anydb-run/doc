# ordkey

ගබඩා මෝටරය, අභිලක්ෂණ ස්තරය සහ වස්තු මූලදත්ත සඳහා පිළිවෙල ආරක්ෂණ ඒකාකාර ඒකික ටවුප්ල් යතුර කේතන ලේඛනය; `no_std` සහ ශුද්ධ ආරක්ෂිත Rust සඳහා සහය දක්වන අතර [fearless_simd](https://crates.io/crates/fearless_simd) උරුවෙන් ශුන්‍ය බයිට් පරීක්ෂණය සහ බිට් අපවර්තනය ඉක්මන් කරයි.

ඒකිකතාව, පූර්වභාග අනෙකාමතාව සහ දැඩි පිළිවෙල ආරක්ෂණ සමරූපතාවය සපුරාලයි; ඕනෑම ටවුප්ල් සංයෝජනයක් ඒකාකාරව, ප්‍රතිවර්තනීයව විකේතනය කළ හැක, උත්ප්‍රේරක අවමුක්තී හෝ කපනි ඊඟු නොමැත.

## විශේෂාංග

- නියත පළල සංඛ්‍යාත්මක සම්පූර්ණ පිළිවෙල ඉරිම: අලකුණු රහිත පූර්ණාංක, ලකුණු-බිට් ප්‍රතිලෝමිත ලකුණු සහිත පූර්ණාංක, IEEE-754 සම්පූර්ණ පිළිවෙල ප්‍රපතල සංඛ්‍යා සහ භෞතික අගයන් ආවරණය කරයි; එක්සමඟ බිට් අපවර්තනය මත පදනම් වූ දැඩි අවරෝහණ විචල්‍යය ද සහය දක්වයි
- විචල්‍ය දිග බයිට් ශුන්‍ය-පිනිවිදීම කේතන: ආරෝහණ පිළිවෙල `0x00` එක `0x00 0xFF` ලෙස පිනිවිදින අතර `0x00 0x00` මගින් අවසන් කරයි, සාමාන්‍ය ශුන්‍ය බයිට් රහිත ආදානවලට බයිට් 2ක පමණ වියදමක් එකතු වන අතර, අවරෝහණ පිළිවෙල එහි නිවැරදි බිට් ප්‍රතිවර්තනයයි
- නිවැරදි පූර්වභාග ඉහළ සීමාව: `prefix_end` සහ `bytes_prefix_bounds` අවම ප්‍රතිවිරෝධී ඉහළ සීමාව ගණනය කරයි, සම්පූර්ණ `0xFF` ආදානය නිරාවරණයෙන් `None` ප්‍රතිදානය කරයි, නිර්වාඉයුමෙන් වටා යාම වළක්වා
- දැඩි විධි විකේතනය: `KeyCursor` සහ බයිට් විකේතනයකු ඉන්ධන, අවද් පිනිවිදීම, අවද් භෞතික අගයන් සහ අවසාන කුඩු බයිට් ප්‍රතික්ෂා කරයි
- ශුන්‍ය `unsafe` ක්‍රියාත්මකය, `no_std` සහ `alloc` පරිසරයක ධාවනය කළ හැක

## භාවිතය ප්‍රදර්ශනය

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // සංයුක්ත වස්තු පරිණාම ටවුප්ල් කේතනය: (දේශ ලකුණ, බල්ක අංක, වස්තු යතුර, අවරෝහණ කාල මුද්‍රණය).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // නිවැරදි අර්ධ-විවෘත පූර්වභාග පරාසය ගණනය කරයි, අවමුක්තී මුලුමුසු කිරීම සහ පනිවිසි මෙවීම සඳහා සහය දක්වයි.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## අතුරුමුහුණත විස්තරය

- `KeyEncoder`: දාම ටවුප්ල් කේතනයකු, මූලික ප්‍රවර්තවල ආරෝහණ සහ අවරෝහණ විචල්‍ය, අවසන් බයිට් ස්ත්‍රිං සහ අවසන් නොවූ පූර්වභාග ලිවීම සඳහා සහය දක්වයි
- `KeySink`: කේතනයකගේ ප්‍රතිදාන ආරක්ෂණය, ප්‍රාථමික ක්‍රියාත්මකය `Vec<u8>`
- `KeyCursor`: ශුන්‍ය පිපිරුම් ක්‍රමානුකූල විකේතනයකු, `finish` අවසාන අවශේෂිත බයිට් නොමැති බව දැඩිව පරීක්ෂා කරයි
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: ස්වාධීන බයිට් ඛණ්ඩ කේතන/විකේතන ශෛලි
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: නිවැරදි අර්ධ-විවෘත පූර්වභාග ඉහළ සීමාව, තැනින්තැන වර්ධනය, සෘජු පසුපිරි සහ පරාස ගණනය ශෛලි
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: නියත දිග ස්ටැක් අනුභාග ශුන්‍ය ප්‍රකාශ කේතන/විකේතන ශෛලි
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: දෛශික බයිට් පරීක්ෂණය සහ බිට් අපවර්තනය සඳහා සහාය ශෛලි
- `Error`: කේතන සහ විකේතන දෝෂ එකලුස, `Display` සහ `core::error::Error` ක්‍රියාත්මකයි

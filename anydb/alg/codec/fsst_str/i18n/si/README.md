# fsst_str

FSST ස්ථිතික සංකේත තාලක ඇල්ගොරිතමය මත පදනම් වූ කෙටි පෙළ සම්පීඩන පුස්තකාලයක්; එක් එක් ස්වාධීන විසම්පීඩනය සහ no_std පරිසර සඳහා සහාය සපයයි.

URL, ගොනු මාර්ග, කුලීකරු යතුරු සහ ලග් ක්ෂේත්‍ර වැනි නැවත යාවත්මන වීමේ අනුපාතය ඉහළ කෙටි පෙළ සඳහා සුදුසුය.

[fearless_simd](https://crates.io/crates/fearless_simd) භාවිතයෙන් විසංකේතිත බයිට් ස්කෑන් කර, විසංකේතිත දත්ත තුඩුවලදී ශාඛා රහිත සංකේත පිටපත් කිරීමේ මාර්ගය භාවිතා කරයි.

${ ./bench.md }

## විශේෂාංග

- එක් කෙටි පෙළක් අහඹු ලෙස විසම්පීඩනය කිරීම; සම්පූර්ණ දත්ත තුඩුවක් විසම්පීඩනය කිරීම අවශ්‍ය නැත
- ස්ථිතික සංකේත තාලකය සඳහා බහු-චක්‍ර පුනරාවර්තී පුහුණුව; ලාභය අනුව ඉහළ සංඛ්‍යාතයේ කෙටි පෙළ තෝරාගැනීම
- නියතික සංයුක්ත සංකේත තාලක අනුක්‍රමණය සහ දැඩි ආකෘති පරීක්ෂාව; ක්ෂතිගත ආදානයකට දෝෂයක් ආපසු ලබා දීම, කඩා වැටීමක් සිදු නොකර
- විසංකේතිත ස්කෑන් සඳහා ප්‍රවාහනීය ආරක්ෂිත SIMD භාවිතා කරයි; ඩිෆෝල්ට්වශයෙන් ක්‍රියාකාරී කාලීන නිර්දේශ කට්ටල හඳුනාගැනීම සක්‍රිය වන අතර, ඩිෆෝල්ට් විශේෂාංග අක්‍රිය කිරීමෙන් පසු no_std පරිසරවල භාවිතා කළ හැක
- ආරක්ෂිත නොවන කේතය නොමැත, අතිරේක ක්‍රියාකාරී කාලීන රඳකඩ නොමැත

## භාවිතා නිරූපණය

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // නියැදිවලින් ස්ථිතික සංකේත තාලකය පුහුණු කිරීම
  let compressor = Compressor::train(&sample_li);
  // සංකේත තාලකය අනුක්‍රමණය කර ප්‍රති-අනුක්‍රමණය දැඩි ලෙස පරීක්ෂා කිරීම
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // ආදාන බෆරය නැවත භාවිතා කර සම්පීඩනය සහ විසම්පීඩනය කිරීම
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## අතුරුමුහුණත් විස්තර

### Compressor

- `train`: නියැදි ස්ලයිස් භාරගෙන බහු-චක්‍ර පුනරාවර්තී පුහුණුව සිදු කර සම්පීඩකය ගොඩනඟයි
- `compress`: ආදාන බෆරය හිස් කළ පසු සම්පීඩිත බයිට් ප්‍රවාහය ලියයි; පුනරාවර්තී භාවිතයට පහසුය
- `compress_vec`: සම්පීඩනය කර නව වෙන්කරගත් බයිට් ඇරේ එකක් ආපසු ලබා දෙයි
- `decompressor`: එකම සංකේත තාලකය බෙදාගන්නා ස්වාධීන විසම්පීඩකයක් නිර්මාණය කරයි
- `symbol_count`: වත්මන් සංකේත තාලකයේ ඇතුළත් කර ඇති සංකේත සංඛ්‍යාව ආපසු ලබා දෙයි

### Decompressor

- `to_bytes`: සංකේත තාලකය නියතික බයිට් අනුක්‍රමයක් ලෙස අපනයනය කරයි
- `from_bytes`: මැජික් අංකය, සංස්කරණය, දිග සහ පාර්ශ්ව දත්ත සීමා පරීක්ෂා කළ පසු සංකේත තාලකය බාගත කරයි
- `decompress`: ආදාන බෆරය හිස් කළ පසු එක් ස්වාධීන විසම්පීඩනයක් සිදු කරයි
- `decompress_vec`: විසම්පීඩනය කර නව වෙන්කරගත් බයිට් ඇරේ එකක් ආපසු ලබා දෙයි
- `symbol_count`: වත්මන් සංකේත තාලකයේ ඇතුළත් කර ඇති සංකේත සංඛ්‍යාව ආපසු ලබා දෙයි

### Error

- `InvalidFormat`: මැජික් අංකය, සංස්කරණය හෝ අග බයිට් සැකැස්ම නීත්‍යනුකූල නොවේ
- `Truncated`: තාලක මෙටාදත්ත, තාලක පාර්ශ්ව දත්ත හෝ විසංකේතිත බයිට් ප්‍රවාහය කපා දමා ඇත
- `InvalidSymbolCode`: සම්පීඩිත ප්‍රවාහය වත්මන් සංකේත තාලකයේ පරාසයෙන් පිටත කේතනයක් යොමු කරයි
- `InvalidTable`: අනුක්‍රමණය කළ සංකේත තාලකය නීත්‍යනුකූල නොවන සංකේත දිගක් ප්‍රකාශ කරයි

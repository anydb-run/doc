# fsst_str

FSST تۇراقلىق سىمۋوللار جەدۋىلى ئالگورىزىمىغا ئاساسلانغان قىسقا سۆزلىك ماتېرىياللارنى سىقىش كۇتۇپخانىسى بولۇپ، بىر دانىلىق مۇستەقىل ئېچىش ۋە ئۆلچەملىك كۇتۇپخانا يوق مۇھىتقا قوللايدۇ.

URL، ھۆججەت يولى، تەمىنلىگۈچى ئاچقۇچى ۋە خاتىرە مەيدانلىرىغا ئوخشاش تەكرارلىنىش نىسبىتى يۇقىرى قىسقا تېكىستلەرگە ماس كېلىدۇ.

[fearless_simd](https://crates.io/crates/fearless_simd) نىڭ ياردىمىدە قاچىلانغان بايتلارنى تەكشۈرۈپ، قاچىلانمىغان سانلىق مەلۇمات بۆلەكلىرىدە تارماقسىز سىمۋول كۆچۈرۈش يولىنى ئىجرا قىلىدۇ.

${ ./bench.md }

## ئالاھىدىلىكلىرى

- بىر دانىلىق قىسقا سۆزنى ئىختىيارىي ئېچىشقا بولىدۇ، پۈتكۈل سانلىق مەلۇمات بۆلىكىنى ئېچىش ھاجەتسىز
- تۇراقلىق سىمۋوللار جەدۋىلىنى كۆپ قېتىملىق تەكرارلاش ئارقىلىق تەربىيەلەپ، پايدىسىغا قاراپ يۇقىرى تەكرارلىنىدىغان قىسقا سۆزلەرنى سۈزۈپ چىقىدۇ
- بەلگىلىك ۋە يىغىنچاق سىمۋوللار جەدۋىلىنى سېرېياللاشتۇرۇش ۋە قەتئىي فورمات تەكشۈرۈش ئارقىلىق، بۇزۇلغان كىرگۈزۈلمە ھالاكەت پەيدا قىلماستىن خاتالىق قايتۇرىدۇ
- قاچىلانغان بايتلارنى تەكشۈرۈش يوللانما بىخەتەر SIMD نى ئىشلىتىدۇ؛ كۆڭۈلدىكىدە مەزگىللىك بۇيرۇق توپلىمىنى بايقاش ئاچىلىدۇ، كۆڭۈلدىكى ئالاھىدىلىكلەرنى ئۆچۈرگەندىن كېيىن ئۆلچەملىك كۇتۇپخانا يوق مۇھىتتا ئىشلىتىشكە بولىدۇ
- بىخەتەر ئەمەس كود يوق، قوشۇمچە مەزگىللىك بېقىندىمۇ يوق

## ئىشلىتىش مىسالى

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

  // نمۇنىلەردىن تۇراقلىق سىمۋوللار جەدۋىلىنى تەربىيەلەش
  let compressor = Compressor::train(&sample_li);
  // سىمۋوللار جەدۋىلىنى سېرېياللاشتۇرۇش ۋە ئەكەس سېرېياللاشتۇرۇشنى قەتئىي تەكشۈرۈش
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // چىقىرىش بوفېرىنى قايتا ئىشلىتىپ سىقىش ۋە ئېچىشنى ئىجرا قىلىش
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

## ئارايۈز چۈشەندۈرۈشى

### Compressor

- `train`：نمۇنا كېسىمىنى قوبۇل قىلىپ، كۆپ قېتىملىق تەكرارلاش ئارقىلىق تەربىيەلەش ۋە سىقىش قورالىنى قۇرۇش
- `compress`：چىقىرىش بوفېرىنى بوشىتىپ، سىقىلغان بايت ئېقىمىنى يېزىش؛ قايتا ئىشلىتىشكە قولايلىق
- `compress_vec`：سىقىپ، يېڭى ئاجرىتىلغان بايت قاتارىنى قايتۇرۇش
- `decompressor`：ھەمبەھىر بىر سىمبول جەدۋىلىنى ئورتاق ئىشلىتىدىغان مۇستەقىل قويغۈچى ھاسىل قىلىدۇ
- `symbol_count`：ھازىرقى سىمبول جەدۋىلىدە تىزىلغان سىمبول سانىنى قايتۇرىدۇ

### Decompressor

- `to_bytes`：سىمبول جەدۋىلىنى بېكىتىلگەن بېيت قاتارى سۈپىتىدە سىرتقا چىقىرىدۇ
- `from_bytes`：سىھىرلىك سان، نۇسخا، ئۇزۇنلۇق ۋە يۈك چېگرا تەكشۈرۈلگەندىن كېيىن سىمبول جەدۋىلىنى يۈكلەيدۇ
- `decompress`：چىقىرىش بۇففېرىنى تازىلىغاندىن كېيىن بىردىنبىر مۇستەقىل قويۇشنى ئىجرا قىلىدۇ
- `decompress_vec`：قويۇپ يېڭى تەقسىپ قىلىنغان بېيت مەڭگۈزىنى قايتۇرىدۇ
- `symbol_count`：ھازىرقى سىمبول جەدۋىلىدە تىزىلغان سىمبول سانىنى قايتۇرىدۇ

### Error

- `InvalidFormat`：سىھىرلىك سان، نۇسخا ياكى يېتەك بېيت لايىھىسى قانۇنىي ئەمەس
- `Truncated`：جەدۋەل مېتا سانلىق مەلۇماتى، جەدۋەل يۈكى ياكى قەچۈرۈش بېيت ئارقىمى يېشىلغان
- `InvalidSymbolCode`：قىسىلغان ئارقىمى ھازىرقى سىمبول جەدۋىلى دائىرىسىدىن چىققان كودنى باغلايدۇ
- `InvalidTable`：تەرتىپلەنگەن سىمبول جەدۋىلى قانۇنىي بولمىغان سىمبول ئۇزۇنلۇقىنى ئېلان قىلىدۇ

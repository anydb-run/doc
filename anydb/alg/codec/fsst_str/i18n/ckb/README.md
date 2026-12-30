# fsst_str

کتێبخانەیەکی پڕۆسکردنی ڕیزپیتە کورتەکان لەسەر بنەمای ڕوومەڵەی هێمای ستاتیک FSST، پشتگیری لێخستنەوەی سەربەخۆی تاکە-ڕیز و کاردان لە مۆدیڵی بێ ڕاستەوخۆی ستاندارد.

گونجاوە بۆ ڕیزپیتە کورتەکانی ڕووبەشەوە وەک URL، ڕێڕەوی فایڵ، کلیلەکانی تەنتی و فێڵدەکانی ڕۆژنامەی کە ڕێژەی دووبارەبوونەوەیان بەرزە.

بە یارمەتی [fearless_simd](https://crates.io/crates/fearless_simd) بەیتەکانی ئیسکەیپ دەپەڕێنێتەوە، لەو بەشانەی داتاکە کە ئیسکەیپیان نییە ڕێڕەوی کۆپیکردنی هێمای بێ-شوێن (branchless) دەگرێتەوە.

${ ./bench.md }

## تایبەتمەندییەکان

- لێخستنەوەی سەربەخۆی ڕیزپیتە کورتە تاکە-ڕیز، پێویست بە لێخستنەوەی داتای تەواو نییە
- چوونەژوورەوەی زۆر-دووبارە بۆ ڕوومەڵەی هێمای ستاتیک، هەڵبژاردنی ڕیزپیتە بەرز-دووبارەکان بەپێی بۆنە
- ڕیزکردنەوەی دیارمەندی ڕوومەڵەی هێمای ستوور لەگەڵ ڕوونکردنەوەی قەبارەی قورسی، داتای شکاوەکە هەڵە دەگەڕێنێتەوە نەک دابەزاندن
- پەڕینەسەر ئیسکەیپ بە SIMD-ی ڕێکپێکراو و سەلامەت دەکڕێت، بە بنەڕەت دۆزینەوەی کۆمەڵەی ڕیچوونەکان لە کاتی کارکردندا دەکرێتەوە، دوای داخستنەوەی تایبەتمەندییە بنەڕەتییەکان لە مۆدیڵی بێ ڕاستەوخۆی ستاندارددا بەکاردێت
- کۆدی بێ-سەلامەتی نییە، پەیمانگای ڕاستەوخۆیی زیادەیەک نییە

## نموونەی بەکارهێنان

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

  // لە نمونەکانەوە ڕوومەڵەی هێمای ستاتیک دەسەنگێرێت
  let compressor = Compressor::train(&sample_li);
  // ڕوومەڵەی هێما ڕیزکراوە و بە ڕوونکردنەوەی قورسەوە ڕیزگەڕانەوە دەکات
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // بۆفری دەرکردن بۆ پڕۆسکردن و لێخستنەوە دووبارە بەکاردەهێنێت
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

## ڕوونکردنەوەی ڕووبەشەوە

### Compressor

- `train`: بڕگەی نمونەکان وەردەگرێت، چوونەژوورەوەی زۆر-دووبارە دەکاتەوە و پڕۆسکەر دروستدەکات
- `compress`: بۆفری دەرکردن دەشکێنێت و پاشان بەیتەکانی پڕۆسکراو دەنووسێت، بۆ دووبارە بەکارهێنان
- `compress_vec`: پڕۆس دەکات و ڕیزبەری بەیتەکی نوێ دەگەڕێنێتەوە
- `decompressor`: لێخسەرەوەی سەربەخۆیەکی تەواو دروستدەکات کە هەمان ڕوومەڵەی هێما بەکاردەهێنێت
- `symbol_count`: ژمارەی هێمای ڕوومەڵەی ئێستا دەگەڕێنێتەوە

### Decompressor

- `to_bytes`: ڕوومەڵەی هێما دەخەڕێتەوە بۆ ڕیزبەری بەیتە دیارمەندەکان
- `from_bytes`: دوای ڕوونکردنەوەی مۆ، ژمێر، قەبارە و سنوورەکانی بارگاوی، ڕوومەڵەی هێما دەلەوێت
- `decompress`: بۆفری دەرکردن دەشکێنێت و پاشان لێخستنەوەی سەربەخۆی تاکە-ڕیز دەکاتەوە
- `decompress_vec`: لێخستنەوە دەکات و ڕیزبەری بەیتەکی نوێ دەگەڕێنێتەوە
- `symbol_count`: ژمارەی هێمای ڕوومەڵەی ئێستا دەگەڕێنێتەوە

### Error

- `InvalidFormat`: مۆ، ژمێر یان ڕیزبەرایەتی بەیتەکانی کۆنەیی نایاساکییە
- `Truncated`: مێتاداتای ڕوومەڵە، بارگای ڕوومەڵە یان ڕیزبەرایەتی بەیتەکانی ئیسکەیپ کورتە
- `InvalidSymbolCode`: ڕیزبەرایەتی پڕۆسکراو کۆدی هێمایەک تێکەڵ دەکات کە لە سنووری ڕوومەڵەی هێمای ئێستایەوە دەرە
- `InvalidTable`: ڕوومەڵەی هێمای ڕیزکراوە قەبارەی هێمایەکی نایاساکییە ڕادەست دەکات

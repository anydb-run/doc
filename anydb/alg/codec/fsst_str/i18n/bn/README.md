# fsst_str

FSST স্থির সিম্বল টেবিল অ্যালগরিদমের ভিত্তিতে তৈরি ছোট স্ট্রিং কমপ্রেসন লাইব্রেরি, একক স্বতন্ত্র ডিকমপ্রেশন ও no_std পরিবেশ সমর্থিত।

URL, ফাইল পথ, টেন্যান্ট কী ও লগ ফিল্ডের মতো উচ্চ পুনরাবৃত্তিসমৃদ্ধ ছোট টেক্সটের জন্য উপযুক্ত।

[fearless_simd](https://crates.io/crates/fearless_simd) ব্যবহার করে এসকেপ বাইট স্ক্যান করা হয়; এসকেপ-মুক্ত ডেটা ব্লকে ব্রাঞ্চলেস সিম্বল কপি পথে অগ্রসর হয়।

${ ./bench.md }

## বৈশিষ্ট্য

- একক ছোট স্ট্রিংয়ের র‍্যান্ডম ডিকমপ্রেশন, পুরো ডেটা ব্লক ডিকমপ্রেশনের প্রয়োজন নেই
- একাধিক পর্বের ইটারেটিভ ট্রেনিংয়ে স্থির সিম্বল টেবিল তৈরি, উপকারিতা অনুযায়ী উচ্চ-ফ্রিকোয়েন্সি ছোট স্ট্রিং নির্বাচন
- নির্দিষ্ট ও সংকোচিত সিম্বল টেবিল সিরিয়ালাইজেশন এবং কঠোর ফরম্যাট নিরীক্ষা; ক্ষতিগ্রস্ত ইনপুটে এরর প্রত্যাবর্তন করে, ক্র্যাশ অনুঘটন করে না
- এসকেপ স্ক্যানিংয়ে পোর্টেবল নিরাপদ SIMD ব্যবহৃত হয়; ডিফল্টভাবে রানটাইম ইনস্ট্রাকশন সেট ডিটেকশন সক্রিয়, ডিফল্ট ফিচার বন্ধ করলে no_std পরিবেশে ব্যবহারযোগ্য
- শূন্য অ নিরাপদ কোড, শূন্য অতিরিক্ত রানটাইম নির্ভরতা

## ব্যবহারের প্রদর্শন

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

  // নমুনা থেকে স্থির সিম্বল টেবিল ট্রেন করা হয়
  let compressor = Compressor::train(&sample_li);
  // সিম্বল টেবিল সিরিয়ালাইজ করে ডি-সিরিয়ালাইজেশনে কঠোর নিরীক্ষা করা হয়
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // আউটপুট বালফের পুনর্ব্যবহার করে কমপ্রেসন ও ডিকমপ্রেশন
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

## ইন্টারফেস বর্ণনা

### Compressor

- `train`: নমুনা স্লাইস গ্রহণ করে একাধিক পর্বের ইটারেটিভ ট্রেনিং চালিয়ে কমপ্রেসার তৈরি করে
- `compress`: আউটপুট বালফ মুছে কমপ্রেসড বাইট স্ট্রিম লেখে, চক্রীয় পুনর্ব্যবহারের সুবিধার্থে
- `compress_vec`: কমপ্রেস করে নতুনভাবে বরাদ্দকৃত বাইট অ্যারে প্রত্যাবর্তন করে
- `decompressor`: একই সিম্বল টেবিল শেয়ার করা স্বতন্ত্র ডিকমপ্রেশর তৈরি করে
- `symbol_count`: বর্তমান সিম্বল টেবিলে অন্তর্ভুক্ত সিম্বলের সংখ্যা প্রত্যাবর্তন করে

### Decompressor

- `to_bytes`: সিম্বল টেবিলকে নির্দিষ্ট বাইট ক্রমে রপ্তানি করে
- `from_bytes`: ম্যাজিক নম্বর, সংস্করণ, দৈর্ঘ্য ও পেইলোউড সীমানা যাচাই করে সিম্বল টেবিল লোড করে
- `decompress`: আউটপুট বালফ মুছে একক স্বতন্ত্র ডিকমপ্রেশন পরিচালনা করে
- `decompress_vec`: ডিকমপ্রেশন করে নতুনভাবে বরাদ্দকৃত বাইট অ্যারে প্রত্যাবর্তন করে
- `symbol_count`: বর্তমান সিম্বল টেবিলে অন্তর্ভুক্ত সিম্বলের সংখ্যা প্রত্যাবর্তন করে

### Error

- `InvalidFormat`: ম্যাজিক নম্বর, সংস্করণ বা টেইল বাইট বিন্যাস অবৈধ
- `Truncated`: টেবিল মেটাডেটা, টেবিল পেইলোউড বা এসকেপ বাইট স্ট্রিম ছোট করা হয়েছে
- `InvalidSymbolCode`: কমপ্রেসড স্ট্রিম বর্তমান সিম্বল টেবিলের সীমার বাইরের কোডের ইঙ্গিত দিয়েছে
- `InvalidTable`: সিরিয়ালাইজড সিম্বল টেবিল অবৈধ সিম্বল দৈর্ঘ্য ঘোষণা করেছে

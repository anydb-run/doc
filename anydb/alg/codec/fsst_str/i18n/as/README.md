# fsst_str

FSST স্টেটিক চিহ্ন টেবিল এলগ'ৰিথমত আধাৰিত চুটি ষ্ট্ৰিং সংকোচন লাইব্ৰেৰী, যি একক স্বতন্ত্ৰ আন-কম্প্ৰেশ্বন আৰু স্টেণ্ডাৰ্ড লাইব্ৰেৰী-বিহীন পৰিৱেশ সাপৰ্ট কৰে।

URL, ফাইল পথ, টেনেন্ট চাবী আৰু লগ খণ্ডৰ দৰে পুনৰাবৃত্তি বেছি চুটি টেক্সতৰ বাবে উপযুক্ত।

[fearless_simd](https://crates.io/crates/fearless_simd) সহায়ত ইছপ বাইট ছকান কৰা হয়; ইছপ-বিহীন ডাটা ব্লকত শাখা-বিহীন চিহ্ন কপি পথ গৃহীত হয়।

${ ./bench.md }

## বৈশিষ্ট্য

- চুটি ষ্ট্ৰিংৰ যিকোনো এটাৰ স্ৰাউণ্ডি আন-কম্প্ৰেশ্বন, গোটেই ডাটা ব্লক আন-কম্প্ৰেছ কৰাৰ প্ৰয়োজন নাই
- বহু পৰ্যায়ৰ পুনৰাবৃত্তি প্ৰশিক্ষণেৰে স্টেটিক চিহ্ন টেবিল গঠন, লাভ অনুসৰি উচ্চ-প্ৰাৱৰণ চুটি ষ্ট্ৰিং বাছনি
- নিৰ্ণয়তমক সন্কুচত চিহ্ন টেবিল ৰিচিতকৰণ আৰু কঠোৰ ফৰ্মেট পৰীক্ষা, ক্ষতিগ্ৰস্ত ইনপুটত ত্ৰুটি ফৰকট, ক্ৰাশ উৎসাহিত নহয়
- ইছপ ছকানত পৰিবহনযোগ্য সুৰক্ষিত SIMD ব্যৱহাৰ, মূৰ্তিপ্ৰাতি ৰানটাইম ইণ্ড'ষ্ট ছেট চিনাক্তকৰণ সচল; ঔপবলক বৈশিষ্ট্য বন্ধ কৰিলে স্টেণ্ডাৰ্ড লাইব্ৰেৰী-বিহীন পৰিৱেশত ব্যৱহাৰ সম্ভৱ
- শূন্য অসুৰক্ষিত কোড, শূন্য অতিৰিক্ত ৰানটাইম নিৰ্ভৰশীলতা

## ব্যৱহাৰ প্ৰদৰ্শন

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

  // স্যাম্পলৰ পৰা স্টেটিক চিহ্ন টেবিল প্ৰশিক্ষণ
  let compressor = Compressor::train(&sample_li);
  // চিহ্ন টেবিল ৰিচিতকৰণ আৰু কঠোৰ প্ৰত্যৱৰ্তক ৰিচিতকৰণ পৰীক্ষা
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // আউটপুট বাফাৰ পুনৰব্যৱহাৰ কৰি সংকোচন আৰু আন-কম্প্ৰেশ্বন কাৰ্যকৰী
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

## ইণ্টাৰফেচ বিৱৰণ

### Compressor

- `train`: স্যাম্পল চলাই গ্ৰহণ কৰে, বহু পৰ্যায়ৰ পুনৰাবৃত্তি প্ৰশিক্ষণ কাৰ্যকৰী কৰি কমপ্ৰেছৰ গঠন কৰে
- `compress`: আউটপুট বাফাৰ পৰিষ্কাৰ কৰি সংকৃত বাইট স্টিম লিখে, পুনৰাবৃত্তি পুনৰব্যৱহাৰৰ সুবিধাজনক
- `compress_vec`: সংকোচন কৰি নতুনকৈ বৰণ কৰা বাইট এৰে চি লিগত কৰে
- `decompressor`: এটাই চিহ্ন টেবিল ভাগ কৰা স্বতন্ত্ৰ ডিকম্প্ৰেছৰ উৎপন্ন কৰে
- `symbol_count`: বৰ্তমান চিহ্ন টেবিলত অন্তৰ্ভুক্ত চিহ্ন সংখ্যা লিগত কৰে

### Decompressor

- `to_bytes`: চিহ্ন টেবিলক নিৰ্ণয়তমক বাইট ক্ৰমলৈ পৰিবাহিত কৰে
- `from_bytes`: মেজিক নাম্বাৰ, সংস্কৰণ, দৈৰ্ঘ্য আৰু পে'ল'ড সীমা পৰীক্ষা কৰি চিহ্ন টেবিল ল'ড কৰে
- `decompress`: আউটপুট বাফাৰ পৰিষ্কাৰ কৰি একক স্বতন্ত্ৰ আন-কম্প্ৰেশ্বন কাৰ্যকৰী কৰে
- `decompress_vec`: আন-কম্প্ৰেশ্বন কৰি নতুনকৈ বৰণ কৰা বাইট এৰে চি লিগত কৰে
- `symbol_count`: বৰ্তমান চিহ্ন টেবিলত অন্তৰ্ভুক্ত চিহ্ন সংখ্যা লিগত কৰে

### Error

- `InvalidFormat`: মেজিক নাম্বাৰ, সংস্কৰণ বা টেৰ বাইট লে আউট পোনাৰ নাল
- `Truncated`: টেবিল মেটাডাটা, টেবিল পে'ল'ড বা ইছপ বাইট স্টিম ট্ৰাঞ্চ কাটি যোৱা
- `InvalidSymbolCode`: সংকৃত স্টিমে বৰ্তমান চিহ্ন টেবিলৰ সীমাৰ বাহিৰাৰ কোডত প্ৰতিপাল কৰিছে
- `InvalidTable`: ৰিচিতকৃত চিহ্ন টেবিলে অসতৰ চিহ্ন দৈৰ্ঘ্য প্ৰকট কৰিছে

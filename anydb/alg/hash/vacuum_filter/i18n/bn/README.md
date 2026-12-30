# vacuum_filter

গতিশীল Vacuum Filter, উচ্চ লোড লেখা, অনুসন্ধান ও মুছে ফেলা সমর্থন করে, `no_std` এবং পোর্টেবল ভেক্টরাইজেশন দৃশ্যপটের জন্য।

Wang ও Zhou (VLDB)-এর Alternate Range ঠিকানাকরণ ও প্রতিসম ইনভলুশন ম্যাপিং-এর উপর ভিত্তি করে, স্থানীয়তা বজায় রেখে উচ্চ স্লট ব্যবহারযোগ্যতা সমর্থন করে। অপসারণ শৃঙ্খল সীমা অতিক্রম করলে উল্টো ক্রমে সম্পূর্ণ প্রতিস্থাপন পুনরুদ্ধার করা হয় এবং `Error::Full` প্রত্যাহার করা হয়, ফলে লেখা কী হারিয়ে যায় না।

`Vf8` ও `Vf16` ভিন্ন ফিংগারপ্রিন্ট প্রস্থ প্রদান করে, উভয়ের মধ্যে শূন্য `unsafe` ভেক্টর বাক্স মিলন কোর অন্তর্নিহিত; `no_std` পরিবেশে স্বয়ংক্রিয়ভাবে লক্ষ্য প্ল্যাটফর্ম বেসলাইন ব্যাকএন্ড ব্যবহার করা হয়।

${ ./bench.md }

## ব্যবহার

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // একটি কী মুছে ফেলা হয়, বাকি লেখা কীগুলো পৌঁছানোর উপযোগী থাকে।
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // ব্যাচ অনুসন্ধান পূর্ব-হ্যাশমূলক মান পুনরায় ব্যবহার করে এবং মিশ্রিত ভেক্টর মিলন গ্রহণ করে।
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 ভুল ধনাত্মক হার কমায়, ইন্টারফেস Vf8-এর সাথে প্রতিসম থাকে।
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## ইন্টারফেস

`Vf8` ও `Vf16` প্রতিসম পদ্ধতি সেট প্রকাশ করে:

- `with_capacity(item_n)`: লক্ষ্য ধারণক্ষমতার অনুসারে বাক্স অ্যারে বরাদ্দ করে, শূন্য ও ন্যূনতম ধারণক্ষমতা সীমানা স্বয়ংক্রিয়ভাবে সামলানো হয়।
- `insert_hash(hash)` / `insert_key(key)`: পূর্ব-হ্যাশমূলক মান বা মূল কী লেখা হয়; অপসারণ সীমা অতিক্রম করলে সম্পূর্ণ পুনরুদ্ধার করা হয় এবং `Error::Full` প্রত্যাহার করা হয়।
- `contains_hash(hash)` / `contains_key(key)`: প্রধান ও পদবর্তী বাক্সের ফিংগারপ্রিন্ট স্লটে সমান্তরাল মিলন।
- `contains_batch(hash_li, out)`: ইনপুট ও আউটপুট স্লাইসের সাধারণ প্রত্যায়ের দ্বারা ব্যাচ অনুসন্ধান।
- `delete_hash(hash)` / `delete_key(key)`: একটি মিলিত ফিংগারপ্রিন্ট অনুলিপি অপসারণ করা হয়, মুছে ফেলা সফল কিনা তা প্রত্যাহার করা হয়।
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: বর্তমান অবস্থা ও ফিংগারপ্রিন্ট সংরক্ষণ খরচ পড়া যায়।
- `clear()`: সকল স্লট খালি করা হয় এবং বরাদ্দকৃত মেমরি সংরক্ষণ করা হয়।

## ত্রুটি প্রকার

- `Error::Full`: অপসারণ সীমা পৌঁছানোর পরে আরও লেখা সম্ভব নয়, সম্পূর্ণ পুনরুদ্ধার সম্পন্ন হয়েছে।
- `Error::CapacityOverflow`: ধারণক্ষমতা গণনা ঠিকানায়োগ্য মেমরি সীমানা অতিক্রম করেছে।

## বৈশিষ্ট্য ও নির্ভরতা

নির্ধারিতভাবে `std` বৈশিষ্ট্য সক্রিয় থাকে যা রানটাইম ভেক্টর নির্দেশনা ভাগ সক্রিয় করে; নিদর্শন বৈশিষ্ট্য নিষ্ক্রিয় করলে কেবল `alloc`-এর উপর নির্ভর করে।

- [ihash](https://crates.io/crates/ihash): মূল কী হ্যাশ গণনা।
- [fearless_simd](https://crates.io/crates/fearless_simd): নিরাপদ পোর্টেবল ভেক্টর মিলন।

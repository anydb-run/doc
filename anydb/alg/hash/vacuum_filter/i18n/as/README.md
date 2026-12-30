# vacuum_filter

ডাইনামিক Vacuum Filter, উচ্চ লোডত লেখা, কুৱাৰী আৰু মচা সমৰ্থন কৰে; ই `no_std` আৰু পৰিবহণযোগ্য ভেক্টৰাইজেচন পৰিপ্ৰেক্ষিতৰ বাবে উপযুক্ত।

Wang & Zhou (VLDB)-ৰ Alternate Range এড্ৰেছিং আৰু সমমিত ইনভলুটিভ মেপিংৰ ওপৰত ভিত্তি কৰি, ই স্থানীয়তা বজাই ৰাখি উচ্চ স্লট ব্যৱহাৰৰ হাৰ সমৰ্থন কৰে। বহিষ্কৰণ শৃংখলৰ সীমা অতিক্ৰম হ'লে সকলো প্ৰতিস্থাপন বিপৰীত ক্ৰমত ৰোলবেক কৰি `Error::Full` ঘূৰাই দিয়া হয়, যাতে ইতিমধ্যে লিখা কীসমূহ নোহোৱা নহয়।

`Vf8` আৰু `Vf16`-ৰ বেলেগ বেলেগ ফিঙ্গাৰপ্ৰিন্ট প্ৰস্থ উপলব্ধ; দুয়োটাতে শূন্য `unsafe`-ৰ ভেক্টৰ-বাষ্কেট মিলন কাৰ্নেল অন্তৰ্নিহিত। `no_std` পৰিৱেশত লক্ষ্য প্লেটফৰ্মৰ বেছলাইন বেকএণ্ড স্বয়ংক্ৰিয়ভাৱে ব্যৱহাৰ কৰা হয়।

${ ./bench.md }

## ব্যৱহাৰ

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // এটা কী মচি পেলায়; বাকী লিখা কীসমূহ অতিথ প্ৰাপ্য হৈ থাকে।
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // বাল্ক কুৱাৰীত পূৰ্ব-হেছ মান পুনৰ ব্যৱহাৰ কৰি ইণ্টাৰলেভড ভেক্টৰ মিলন সম্পন্ন কৰা হয়।
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16-এ ভুল-ধনাত্মকতাৰ হাৰ হ্ৰাস কৰে; ইয়াৰ ইণ্টাৰফেচ Vf8-ৰ সৈতে সমমিত।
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

## ইণ্টাৰফেচ

`Vf8` আৰু `Vf16`-এ সমমিত পদ্ধতিৰ এটা সমষ্টি প্ৰকাশ কৰায়:

- `with_capacity(item_n)`: লক্ষ্য ধাৰণক্ষমতা অনুসৰি বাষ্কেট সজ্জা বণ্টন কৰে আৰু শূন্য ধাৰণক্ষমতা আৰু অতি কম ধাৰণক্ষমতাৰ সীমা স্বয়ংক্ৰিয়ভাৱে পৰিচালনা কৰে।
- `insert_hash(hash)` / `insert_key(key)`: পূৰ্ব-হেছ মান বা মূল কী লিখে; বহিষ্কৰণৰ সীমা অতিক্ৰম হ'লে সম্পূৰ্ণ ৰোলবেক কৰি `Error::Full` ঘূৰাই দিয়ে।
- `contains_hash(hash)` / `contains_key(key)`: প্ৰধান বাষ্কেট আৰু সংৰক্ষিত বাষ্কেটৰ ফিঙ্গাৰপ্ৰিন্ট স্লটসমূহ সমান্তৰালভাৱে মিলায়।
- `contains_batch(hash_li, out)`：ইনপুট আৰু আউটপুট স্লাইচৰ সাধাৰণ পূৰ্বসূচী অনুসৰি এক্ৰমে অনুসন্ধান কৰে।
- `delete_hash(hash)` / `delete_key(key)`：মিল থকা এটা ফিঙ্গাৰপ্ৰিণ্টৰ প্ৰতিলিপি আঁতৰায়, আৰু সফলভাৱে আঁতৰোৱা হৈছিল নে নাই সেয়া ঘূৰাই দিয়ে।
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`：বৰ্তমান অৱস্থা আৰু ফিঙ্গাৰপ্ৰিণ্ট সংৰক্ষণৰ খৰচ পঢ়ে।
- `clear()`：সকলো ছ্লট খালী কৰি আগতে বণ্টন কৰা মেমৰি সংৰক্ষণ কৰে।

## ত্ৰুটিৰ প্ৰকাৰ

- `Error::Full`：বহিষ্কৰণৰ সীমা পূৰ্ণ হোৱা বাবে আৰু ইনচেৰ্ট কৰিব নোৱাৰি; সকলো ৰোলবেক সম্পূৰ্ণ।
- `Error::CapacityOverflow`：ক্ষমতা গণনায় ঠিকনাযোগ্য মেমৰিৰ পৰিসৰ অতিক্ৰম কৰিছে।

## বৈশিষ্ট্য আৰু নিৰ্ভৰশীলতা

ডিফল্টভাৱে `std` বৈশিষ্ট্য সক্ৰিয় কৰি ৰানটাইম ভেক্টৰ ইনষ্ট্ৰিউচন ডিস্পাটচিং চালু কৰা হয়; ডিফল্ট বৈশিষ্ট্য বন্ধ কৰিলে কেৱল `alloc`-ৰ ওপৰত নিৰ্ভৰ কৰে।

- [ihash](https://crates.io/crates/ihash)：মূল কী হেছ গণনা।
- [fearless_simd](https://crates.io/crates/fearless_simd)：নিৰাপদ আৰু পৰিবহণযোগ্য ভেক্টৰ মিল।

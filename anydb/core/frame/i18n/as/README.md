# anydb_frame

অনুকূলীয় কম্প্ৰেছন ফ্ৰেমসমূহে ৰেকৰ্ড, পেজ আৰু স্পিল ফাইলৰ বাবে CRC32 অখণ্ডতা পৰীক্ষাসহ LZ4 এনকোডিং প্ৰদান কৰে।

ছোট পেলোড আৰু অ-কম্প্ৰেছনযোগ্য পেলোডসমূহ যেনে-তেনে সঞ্চয় কৰা হয়; কম্প্ৰেছনে প্ৰকৃততে উপকাৰ দিলেহে এটা ফ্ৰেম যোগ কৰা হয়। ফ্ৰেম হেডাৰত মূল দৈৰ্ঘ্য আৰু IEEE CRC-32 ৰেকৰ্ড কৰা হয়। আনপেক কৰাৰ সময়ত মেজিক নম্বৰ, সংস্কৰণ, দৈৰ্ঘ্য আৰু চেকছাম সকলো পৰীক্ষা কৰা হয়, যাৰ ফলত ট্ৰাংকেচন আৰু ক্ষতি শনাক্ত হয়। ডিকম্প্ৰেছ কৰা আউটপুটৰ ডিফল্ট সৰ্বাধিক আকাৰ 64 MiB।

## ব্যৱহাৰ

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

উচ্চ-আৱৃত্তিৰ কলৰ বাবে একে বাফাৰ পুনৰ ব্যৱহাৰ কৰক:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## ইণ্টাৰফেচ

- `Frame::pack_adaptive`: ছোট পেলোড আৰু অ-কম্প্ৰেছনযোগ্য পেলোডসমূহ যেনে-তেনে ঘূৰাই দিয়া হয়; ফ্ৰেম মেজিক নম্বৰেৰে আৰম্ভ হোৱা ৰাৱ পেলোডসমূহ সদায় ফ্ৰেম কৰা হয়, যাতে দুয়োটা ৰূপ পৃথক কৰিব পৰা যায়।
- `Frame::pack_adaptive_into`: কলাৰৰ বাফাৰত লিখে আৰু পৃথক `scratch`-ৰ জৰিয়তে কম্প্ৰেছন বাফাৰ পুনৰ ব্যৱহাৰ কৰে; একে আকাৰৰ ডেটা বাৰে বাৰে কম্প্ৰেছ কৰাৰ সময়ত ই বাফাৰটো আকৌ শূন্য নকৰে।
- `Frame::unpack`: ফ্ৰেমবিহীন ইনপুট পোনপটীয়াকৈ বৰোকা কৰা হয়; ফ্ৰেমযুক্ত ইনপুট ডিকম্প্ৰেছ কৰি মালিকানাধীন বাইট হিচাপে ঘূৰাই দিয়া হয়।

# anydb_frame

অ্যাডাপটিভ কম্প্রেশন ফ্রেম, যা রেকর্ড, পেজ এবং স্পিল ফাইলের জন্য CRC32 ইন্টিগ্রিটি চেকসহ LZ4 এনকোডিং প্রদান করে।

ছোট পেলোড এবং কম্প্রেসযোগ্য নয় এমন পেলোডগুলো যেমন-তেমনভাবে সংরক্ষণ করা হয়; কম্প্রেশনে বাস্তবে সুবিধা হলেই শুধু একটি ফ্রেম যোগ করা হয়। ফ্রেম হেডারে মূল দৈর্ঘ্য এবং IEEE CRC-32 রেকর্ড করা থাকে। আনপ্যাক করার সময় ম্যাজিক নম্বর, সংস্করণ, দৈর্ঘ্য এবং চেকসম—সবই যাচাই করা হয়, যা ট্রাঙ্কেশন ও ক্ষতিগ্রস্ততা শনাক্ত করে। ডিকম্প্রেসড আউটপুটের ডিফল্ট সর্বোচ্চ সীমা 64 MiB।

## ব্যবহার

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

উচ্চ-ফ্রিকোয়েন্সির কলের ক্ষেত্রে একই বাফার পুনঃব্যবহার করুন:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## ইন্টারফেস

- `Frame::pack_adaptive`: ছোট পেলোড এবং কম্প্রেসযোগ্য নয় এমন পেলোডগুলো যেমন-তেমনভাবে ফেরত দেওয়া হয়; ফ্রেমের ম্যাজিক নম্বর দিয়ে শুরু হওয়া raw পেলোডগুলো সবসময় ফ্রেমযুক্ত করা হয়, যাতে দুটি রূপকে পার্থক্য করা যায়।
- `Frame::pack_adaptive_into`: কলারের বাফারে লেখে এবং পৃথক `scratch` মাধ্যমে কম্প্রেশন বাফার পুনঃব্যবহার করে; একই আকারের ডেটা বারবার কম্প্রেস করলে আর বাফারটি শূন্য করে না।
- `Frame::unpack`: ফ্রেমহীন ইনপুট সরাসরি বোরো করা হয়; ফ্রেমযুক্ত ইনপুট ডিকম্প্রেস করে মালিকানাধীন বাইট হিসেবে ফেরত দেওয়া হয়।

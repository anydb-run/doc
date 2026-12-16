# anydb_frame

فریمەکانی پەستانی گونجاو، کە کۆدکردنی LZ4 لەگەڵ پشکنینەکانی تەواوی CRC32 بۆ ڕیکۆردەکان، پەڕەکان و فایلەکانی spill دابین دەکەن.

بارگە کورتەکان و بارگەکانی ناپەستاندراو بە شێوەی خۆیان هەڵدەگیرێن؛ تەنها کاتێک فریمێک زیاد دەکرێت کە پەستاندن بەڕاستی سوودێکی بهێنێت. سەری فریم درێژیی ڕەسەن و IEEE CRC-32 تۆمار دەکات. لە کاتی هەڵوەشاندنەوە، ژمارەی جادویی، وەشان، درێژی و checksum هەموویان دەپشکنرێن، کە کورتبوونەوە و خراپبوون دەدۆزێتەوە. زۆرترین سنووری بنەڕەتی بۆ دەرچوونی هەڵوەشێنراو 64 MiBە.

## بەکارهێنان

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

بۆ بانگکردنی بەفڕکانسی بەرز، هەمان buffer دووبارە بەکاربهێنەنەوە:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## ڕووکار

- `Frame::pack_adaptive`: بارگە کورتەکان و بارگەکانی ناپەستاندراو بە شێوەی خۆیان دەگەڕێندرێنەوە؛ بارگە ڕاستەوخۆکانی کە بە ژمارەی جادویی فریم دەست پێ دەکەن هەمیشە فریم دەکرێن، بۆ دڵنیابوون لەوەی کە هەردوو شێوەکە لێک جیا بکرێنەوە.
- `Frame::pack_adaptive_into`: دەنووسێتە ناو bufferی بانگکەرەوە و bufferی پەستاندنی لە ڕێگەی `scratch`ێکی جیا دووبارە بەکاربهێنێنەوە؛ کاتێک هەمان قەبارە بەردەوام پەستاندەکرێت، چیتر bufferەکە سفر ناکاتەوە.
- `Frame::unpack`: هاتنی نافریمکراو ڕاستەوخە وەک قەرز وەردەگرن؛ هاتنی فریمکراو هەڵدەوەشێندرێتەوە و وەک بایتی خاوەندارێتی دەگەڕێندرێتەوە.

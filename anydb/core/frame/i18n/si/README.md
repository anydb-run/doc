# anydb_frame

අනුවර්තීය සම්පීඩන ෆ්‍රේම්, වාර්තා, පිටු සහ ස්පිල් ගොනු සඳහා CRC32 අඛණ්ඩතා පරීක්ෂණ සහිත LZ4 කේතනය සපයයි.

කෙටි පේය සහ සම්පීඩනය කළ නොහැකි පේය මුල් තත්ත්වයෙන්ම ගබඩා කෙරේ; සම්පීඩනයෙන් සැබෑ ප්‍රයෝජනයක් ලැබෙන විට පමණක් ෆ්‍රේමයක් එක් කෙරේ. ෆ්‍රේම් ශීර්ෂය මුල් දිග සහ IEEE CRC-32 අගය සටහන් කරයි. විසුටු කිරීමේදී මැජික් අංකය, අනුවාදය, දිග සහ චෙක්සම් සියල්ලම සත්‍යාපනය කරනු ලබන අතර, කෙටි වීම හා දූෂණය හඳුනාගනී. විසුටු කළ ප්‍රතිදානය සඳහා උපරිම පෙරනිමි අගය 64 MiB වේ.

## භාවිතය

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

අධි-සංඛ්‍යාත කැඳවීම් සඳහා එකම බුෆරය නැවත භාවිත කරන්න:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## අතුරුමුහුණත

- `Frame::pack_adaptive`: කෙටි පේය සහ සම්පීඩනය කළ නොහැකි පේය මුල් තත්ත්වයෙන්ම ආපසු ලබා දේ; ෆ්‍රේම් මැජික් අංකයකින් ආරම්භ වන මූල පේය සැමවිටම ෆ්‍රේම් කෙරෙන බැවින්, ඒ ආකාර දෙක වෙන්කර හඳුනාගත හැකිය.
- `Frame::pack_adaptive_into`: කැඳවුම්කරුගේ බුෆරයට ලිවන අතර වෙනම `scratch` බුෆරයක් ඔස්සේ සම්පීඩන බුෆරය නැවත භාවිත කරයි; එකම ප්‍රමාණයක් නැවත නැවත සම්පීඩනය කරන විට එය තවදුරටත් බුෆරය ශුන්‍ය කිරීම නවත්වයි.
- `Frame::unpack`: ෆ්‍රේම් නොකළ ආදානය කෙළින්ම ණයට ගනී; ෆ්‍රේම් කළ ආදානය විසුටු කර ස්වාධීන බයට් ලෙස ආපසු ලබා දේ.

# blob_pack

ಅಪಾರ ಸಂಖ್ಯೆಯ ಚಿಕ್ಕ ಕಡತಗಳ ವಸ್ತು ಶೇವಕೆ ಮತ್ತು ಕೀಲಿ-ಮೌಲ್ಯ ಲಾಕ್‌ಗಳಿಗಾಗಿ ಪರಿವರ್ತನೆ-ಸಾಧ್ಯವಿಲ್ಲದ ಪ್ಯಾಕಿಂಗ್‌ಡ್ ವಾಲಮ್ ಗ್ರಂಥಾಲಯ; ಶುದ್ಧ ಸುರಕ್ಷಿತ Rust ಅನುಷ್ಠಾನ ಮತ್ತು `no_std` ಬೆಂಬಲದೊಂದಿಗೆ. [ptr_mph](https://crates.io/crates/ptr_mph) ಮತ್ತು [eliasfano](https://crates.io/crates/eliasfano) ಗಳು ಸಂಪೀಘಮಾನ ಕುರಿತ-ಏಕೀಕರಣ ನಿರ್ಮಿಸಲು ಬಳಸಲಾಗಿದೆ; ದ್ವಿ-ವರ್ಗದ CRC32C ಮೂಲಕ ಏಕ-ಸುತ್ತು ವ್ಯಾಪ್ತಿ ಓದುವಿಕೆಯ ಸಮಗ್ರತೆ ಮತ್ತು ಶೂನ್ಯ ಸುಳ್ಳು-ನಕಲು ಖಚಿತಪಡಿಸಲಾಗಿದೆ.

ನೂರು ಸಾವಿರಗಳಷ್ಟು ಚಿಕ್ಕ ಕಡತಗಳನ್ನು ಸಮವಾದ ಗಡಿಗಳ ಪ್ರಕಾರ ಒಂದೇ ಓದು-ಮಾತ್ರ ಪ್ಯಾಕಿಂಗ್‌ಡ್ ವಾಲಮ್‌ಗಳಾಗಿ ಒಂದುಗೂಪಿಸಿ, ಕಡತ-ಮಂಡಲಿಯ ಅಪಾರ inode ವೆಚ್ಚವನ್ನು ನಿವಾರಿಸಿ, ಶುದ್ಧ ಸ್ಥಿತಿ-ರಹಿತ ಸ್ಥಳ-ವಿಸ್ತರಣೆ ಮರುಬಳಕೆ ವಾಲಮ್-ಆಯ್ಕೆ ಯೋಜಕನನ್ನು ಒದಗಿಸುತ್ತದೆ.

## ಲಕ್ಷಣಗಳು

- ಸಮ-ಸೇರ್ಪಡೆ ಬರಹ: `PackBuilder` 64 ಬೈಟ್ ನಿಂದ 64 KiB ವರಕ್ತ-ಶಕ್ತಿ ಸಮವಾಗುವಿಕೆಯನ್ನು ಬೆಂಬಲಿಸುತ್ತದೆ; ಪ್ರತಿ ದಾಖಲೆಗೆ ಸಂಖ್ಯೆ, ಉದ್ದ ಮತ್ತು CRC32C ಪರಿಶೀಲನೆ ಶಿರಸ್ಸನ್ನು ಆವರಿಸುತ್ತದೆ
- ಸಂಪೀಘಮಾನ ಕುರಿತ-ಏಕೀಕರಣ: [ptr_mph](https://crates.io/crates/ptr_mph) ನಿವಾಸ-ಸಮರ್ಪಕ ಹ್ಯಾಶ್ ಮತ್ತು [eliasfano](https://crates.io/crates/eliasfano) ಏಕಮಾನ ಸ್ಥಳಾಂತರ ಕೋಡಿಂಗ್‌ಗಳನ್ನು ಮರುಬಳಕೆ ಮಾಡಿ, 48 ಬೈಟ್ `PackTrailer` ದ್ವಿ-ವರ್ಗದ slicing-by-8 CRC32C ಪರಿಶೀಲನೆಯೊಂದಿಗೆ ಕಲಬೆನಕಿಸಲಾಗಿದೆ
- ಏಕ-ಸುತ್ತು ವ್ಯಾಪ್ತಿ ಓದುವಿಕೆಯಲ್ಲಿ ಶೂನ್ಯ ಸುಳ್ಳು-ನಕಲು: `PackIndexRef::locate` ಮತ್ತು ವೆಕ್ಟರ್-ಬಳಸಿದ ದಂಡ-ಏಕೀಕರಣ ಅಂತರಾಮುಖ `locate_batch` ಏಕರೂಪ ಸಮಯದಲ್ಲಿ ಕಾಣ್ವೊಂಡಿ ವ್ಯಾಪ್ತಿ ಓದುವಿಕೆ ಅಂತರಗಳನ್ನು ನೀಡುತ್ತವೆ; `decode_needle_record` ಸಂಖ್ಯೆ, ಉದ್ದ ಮತ್ತು CRC32C ಅನ್ನು ಕಟ್ಟುನಿಟ್ಟಾಗಿ ಪರಿಶೀಲಿಸುತ್ತದೆ, ಅಸ್ತಿತ್ವದಲ್ಲಿಲ್ಲದ ಕೀಲಿ ಸುಳ್ಳು-ನಕಲು ಹಿಂತಿರುಗಿಸುವುದಿಲ್ಲ
- ಶೂನ್ಯ-ನಕಲು ಪೂರ್ಣ-ವಾಲಮ್ ದೃಷ್ಠಿ: `PackView` ಸಂಖ್ಯೆಯಿಂದ ಓದುವಿಕೆ ಮತ್ತು ಕ್ರಮಾನುಗತ ಪರಿಶೀಲನೆ ಪುನರಾವರ್ತಕನನ್ನು ಒದಗಿಸುತ್ತದೆ
- ನಿರ್ಧಾರಕ ಮರುಬಳಕೆ ಯೋಜನೆ: `CompactionPicker` ಪ್ರಜೀವಿ-ರೇಟ್ ಏರಿಕೆ, ಮರುಬಳಕೆ-ಸಾಧ್ಯ ಬೈಟ್ ಇಳಿಕೆ ಮತ್ತು ವಾಲಮ್-ಸಂಖ್ಯೆ ಏರಿಕೆ ಅನುಕ್ರಮದಲ್ಲಿ IO ಬಜೆಟ್‌ನೊಳಗೆ ವಾಲಮ್ ಆಯ್ಕೆ ಮಾಡುತ್ತದೆ
- ಶೂನ್ಯ `unsafe` ಅನುಷ್ಠಾನ, `no_std` ಮತ್ತು `alloc` ಬೆಂಬಲ

## ಬಳಕೆ ಪ್ರದರ್ಶನ

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 ಬೈಟ್ ಸಮವಾಗುವಿಕೆಯಲ್ಲಿ ಚಿಕ್ಕ ವಸ್ತುಗಳನ್ನು ಪ್ಯಾಕ್ ಮಾಡು.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // ಸ್ಮಾರಕ ಶೂನ್ಯ-ನಕಲು ಪೂರ್ಣ-ವಾಲಮ್ ದೃಷ್ಠಿ ಪರ್ಯವೇಕ್ಷಣೆ.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // ಕುರಿತ-ಬ್ಲಾಕ್ ಮತ್ತು ಏಕೀಕರಣ ಆಧಾರಿತ ದೂರದ ಏಕ-ಸುತ್ತು ವ್ಯಾಪ್ತಿ ಓದುವಿಕೆ ಸಿಮ್ಯುಲೇಷನ್.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // ನಿರ್ಧಾರಕವಾಗಿ ಮರುಬಳಕೆ-ಸಂಪೀಕರಣಕ್ಕಾಗಿ ಪ್ಯಾಕಿಂಗ್‌ಡ್ ವಾಲಮ್ ಆಯ್ಕೆ ಮಾಡು.
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## ಅಂತರಾಮುಖ ವಿವರಣೆ

- `PackBuilder`: ಚಿಕ್ಕ ವಸ್ತುಗಳನ್ನು ಸೇರಿಸಿ ಪ್ರಮಾಣ, ಕುರಿತ-ಏಕೀಕರಣ ಮತ್ತು ಕುರಿತ-ಬ್ಲಾಕ್‌ಗಳನ್ನು ಒಳಗೊಂಡ ಪರಿವರ್ತನೆ-ಸಾಧ್ಯವಿಲ್ಲದ ಬೈಟ್-ಕ್ರಮವನ್ನು ಉತ್ಪಾದಿಸುತ್ತದೆ
- `PackTrailer`: 48 ಬೈಟ್ ಥರ-ದಾಳು ಕುರಿತ-ಬ್ಲಾಕ್ ಎನ್-ಕೋಡ್/ಡಿ-ಕೋಡ್, ಮ್ಯಾಜಿಕ್ ಸಂಖ್ಯೆ, ಸಂಪರ್ಕೆ, ಸಂರ್ವ-ಬೀಟ್, ಸಮವಾಗುವಿಕೆ ಮತ್ತು CRC32C ಪರಿಶೀಲನೆ
- `PackIndexRef`: ಕೇವಲ ಕುರಿತ-ಬ್ಲಾಕ್ ಮತ್ತು ಕುರಿತ-ಏಕೀಕರಣವನ್ನು ಟೂಕು-ಮಾಡುವ ಶೂನ್ಯ-ನಕಲು ದೃಷ್ಠಿ, `locate` ಮತ್ತು `span_at_phys` ಒದಗಿಸುತ್ತದೆ
- `PackView` ಮತ್ತು `PackIter`: ಪೂರ್ಣ ಪ್ಯಾಕಿಂಗ್‌ಡ್ ವಾಲಮ್‌ನ ಶೂನ್ಯ-ನಕಲು ದೃಷ್ಠಿ ಮತ್ತು ಕ್ರಮಾನುಗತ ಪರಿಶೀಲನೆ ಪುನರಾವರ್ತಕನ
- `decode_needle_record`: ಏಕ-ದಾಖಲೆ ದೂರದ ವ್ಯಾಪ್ತಿ ಓದುವಿಕೆಯಿಂದ ಹಿಂತಿರಿದ ಸಂಖ್ಯೆ, ಉದ್ದ ಮತ್ತು CRC32C ಪರಿಶೀಲನೆ
- `CompactionPicker`, `CompactionPolicy` ಮತ್ತು `PackStat`: ಸ್ಥಿತಿ-ರಹಿತ ಮರುಬಳಕೆ ವಾಲಮ್-ಆಯ್ಕೆ ಯೋಜಕನ
- `Error`: ನಿರ್ಮಾಣ, ವಿಶ್ಲೇಷಣೆ ಮತ್ತು ಪರಿಶೀಲನೆ ದೋಷ ಪೂರ್ಣಾಂಗ, `Display` ಮತ್ತು `core::error::Error` ಅನುಷ್ಠಾನ

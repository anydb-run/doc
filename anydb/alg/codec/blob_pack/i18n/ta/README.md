# blob_pack

பெருமளவு சிறிய கோப்புகளின் object storage மற்றும் key-value log-களுக்கான immutable packed volume நூலகம்; தூய safe Rust உருவாக்கம், `no_std` ஆதரவுடன். [ptr_mph](https://crates.io/crates/ptr_mph) மற்றும் [eliasfano](https://crates.io/crates/eliasfano) இணைத்து compact trailing index உருவாக்குகிறது; dual CRC32C மூலம் single range read-ன் முழுமையையும் zero false positive-யும் உறுதிப்படுத்துகிறது.

ஆயிரக்கணக்கான சிறிய கோப்புகளை alignment boundary-யில் இணைத்து read-only packed volume ஆக மாற்றுகிறது; கீழ் file system-ன் பெருமளவு inode overhead-ஐ நீக்கி, pure stateless space amplification reclamation volume picker-ஐ வழங்குகிறது.

## அம்சங்கள்

- Aligned append write: `PackBuilder` 64 bytes முதல் 64 KiB வரையிலான power-of-2 alignment-ஐ ஆதரிக்கிறது; ஒவ்வொரு record-க்கும் sequence number, length, CRC32C checksum header ஆகியவற்றை மூலம் அமைக்கிறது.
- Compact trailing index: [ptr_mph](https://crates.io/crates/ptr_mph) minimum perfect hash மற்றும் [eliasfano](https://crates.io/crates/eliasfano) monotonic offset encoding-ஐ மறுபயன்படுத்துகிறது; 48-byte `PackTrailer`-உடன் dual slicing-by-8 CRC32C check இணைக்கப்படுகிறது.
- Single range read zero false positive: `PackIndexRef::locate` மற்றும் vectorized batch interface `locate_batch` constant time-ல் candidate range read interval-ஐ வழங்குகிறது; `decode_needle_record` sequence number, length, CRC32C-ஐ கடுமையாக சரிபார்த்து, இருக்காத key-க்கு false positive திரும்பாது.
- Zero-copy full volume view: `PackView` sequence number அடிப்படையில் read மற்றும் sequential verification iterator-ஐ வழங்குகிறது.
- Deterministic reclamation planning: `CompactionPicker` survival rate ascending, reclaimable bytes descending, volume number ascending அடிப்படையில் IO budget-க்குள் volume-களைத் தேர்ந்தெடுக்கிறது.
- Zero `unsafe` implementation, `no_std` + `alloc` ஆதரவு.

## பயன்பாட்டு காட்சி

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64-byte alignment-ல் சிறிய objects-ஐ pack செய்கிறது.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // நினைவக zero-copy முழு-வால்யூம் பார்வைக்கான விசாரணை.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Trailing block மற்றும் index அடிப்படையில் remote single range read-ஐ simulate செய்கிறது.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Deterministic manner-ல் reclamation compaction-க்கு தேர்ந்த packed volume-களைத் தேர்வு செய்கிறது.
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

## இடைமுக விளக்கம்

- `PackBuilder`: சிறிய objects-ஐ append செய்து, body, trailing index, trailing block ஆகியவற்றைக் கொண்ட immutable byte sequence உருவாக்குகிறது.
- `PackTrailer`: 48-byte fixed trailing block encode/decode; magic number, version, reserved bits, alignment, CRC32C சரிபார்த்தல்.
- `PackIndexRef`: trailing block மற்றும் trailing index-ஐ மட்டுமே borrow செய்யும் zero-copy view; `locate` மற்றும் `span_at_phys` வழங்குகிறது.
- `PackView` மற்றும் `PackIter`: முழு packed volume-ன் zero-copy view மற்றும் sequential verification iterator.
- `decode_needle_record`: single remote range read திரும்பும் record-ன் sequence number, length, CRC32C-ஐ சரிபார்த்தல்.
- `CompactionPicker`, `CompactionPolicy` மற்றும் `PackStat`: stateless reclamation volume picker planner.
- `Error`: build, parse, verification error enum; `Display` மற்றும் `core::error::Error` implementation.

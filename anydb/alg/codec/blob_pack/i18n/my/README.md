# blob_pack

အသေးစားဖိုင်ပေါင်းများစွာပါ object storage နှင့် key-value log အတွက် immutable packed volume library ဖြစ်ပြီး၊ pure safe Rust ဖြင့်ရေးဆွဲကာ `no_std` ကိုလည်းကူညီပေးသည်။ [ptr_mph](https://crates.io/crates/ptr_mph) နှင့် [eliasfano](https://crates.io/crates/eliasfano) ကိုပေါင်းစပ်၍ compact trailing index တည်ဆောက်ကာ၊ dual CRC32C ဖြင့် single range read ၏ data integrity နှင့် false positive မပါရှိမှုကိုသေချာစေသည်။

ဖိုင်ပေါင်းတစ်သိန်းချီကို alignment boundary အလိုက် read-only packed volume အဖြစ်ပေါင်းစပ်ပြီး၊ bottom-level filesystem မှ inode overhead ကိုဖယ်ရှားကာ၊ pure stateless space amplification reclamation volume picker တင်ပို့သည်။

## လက္ခဏာများ

- Alignment append write — `PackBuilder` သည် 64 ဘိုင်ဗစ်မှ 64 KiB ဖြစ်သော power-of-two alignment ကိုကူညီပေးပြီး၊ entry တစ်ခုချင်းစီအတွက် sequence number, length, CRC32C checksum header တို့ကိုပါဝင်စေသည်
- Compact trailing index — [ptr_mph](https://crates.io/crates/ptr_mph) minimal perfect hash နှင့် [eliasfano](https://crates.io/crates/eliasfano) monotonic offset encoding ကိုပြန်သုံးပြီး၊ 48 ဘိုင်ဗစ် `PackTrailer` dual slicing-by-8 CRC32C checksum ဖြင့်တွဲဖက်သည်
- Single range read zero false positive — `PackIndexRef::locate` နှင့် vectorized batch interface `locate_batch` သည် constant time မှာ candidate range read span ကိုပေးပြီး၊ `decode_needle_record` သည် sequence number, length, CRC32C ကိုတိကျစွာစစ်ဆေးကာ၊ မရှိသော key အတွက် false positive မပြန်သွားပေ
- Zero-copy full volume view — `PackView` သည် sequence number ဖြင့်ဖတ်ခွင့်နှင့် sequential validation iterator ကိုပေးသည်
- Deterministic reclamation planning — `CompactionPicker` သည် IO budget အတွင်း survival rate အပေါ်မှအောက်၊ reclaimable bytes အောက်မှပေါ်၊ volume number အပေါ်မှအောက် အလိုက် volume ကိုရွေးချယ်သည်
- `unsafe` မပါသော implementation၊ `no_std` နှင့် `alloc` ကိုကူညီပေးသည်

## နမူနာအသုံးပြုပုံ

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 ဘိုင်ဗစ် alignment ဖြင့်အသေးစား object များကို pack လုပ်သည်။
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Memory မှ zero-copy full volume view ဖြင့် query လုပ်ခြင်း။
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Trailing block နှင့် index ပေါ်မူတည်၍ remote single range read ကို simulate လုပ်သည်။
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Deterministic ဖြင့် reclaim ထုတ်စရာ compacted volume ကိုရွေးချယ်သည်။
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

## Interface ရှင်းလင်းချက်

- `PackBuilder` — အသေးစား object များကို append လုပ်ကာ content, trailing index, trailing block ပါသော immutable byte sequence ကို generate လုပ်သည်
- `PackTrailer` — 48 ဘိုင်ဗစ် fixed trailing block encode/decode၊ magic number, version, reserved bits, alignment နှင့် CRC32C ကိုစစ်ဆေးသည်
- `PackIndexRef` — trailing block နှင့် trailing index ကို borrow လုပ်သော zero-copy view၊ `locate` နှင့် `span_at_phys` ကိုပေးသည်
- `PackView` နှင့် `PackIter` — full packed volume ၏ zero-copy view နှင့် sequential validation iterator
- `decode_needle_record` — remote single range read မှပြန်လာသော sequence number, length, CRC32C ကိုတစ်ခုချင်းစီစစ်ဆေးသည်
- `CompactionPicker`၊ `CompactionPolicy` နှင့် `PackStat` — stateless reclamation volume picker
- `Error` — build, parse, validation error enum၊ `Display` နှင့် `core::error::Error` ကို implement လုပ်သည်

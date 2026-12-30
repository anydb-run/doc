# blob_pack

ਵੱਡੀ ਮਾਤਰਾ ਵਿੱਚ ਛੋਟੀਆਂ ਫਾਈਲਾਂ ਲਈ ਆਬਜੈਕਟ ਸਟੋਰੇਜ ਅਤੇ ਕੀ-ਮੁੱਲ ਲੌਗਾਂ ਲਈ ਅਪਰਿਵਰਤਨੀਯ ਪੈਕ ਵਾਲਿਊਮ ਲਾਇਬ੍ਰੇਰੀ, ਸ਼ੁੱਧ ਸੁਰੱਖਿਅਤ Rust ਅਮਲੀਕਰਣ ਜੋ `no_std` ਦਾ ਸਹਿਕਾਰ ਦਿੰਦਾ ਹੈ। [ptr_mph](https://crates.io/crates/ptr_mph) ਅਤੇ [eliasfano](https://crates.io/crates/eliasfano) ਦੇ ਮੇਲ ਤੋਂ ਸੰਕੁਲ ਤ੍ਰਿਮੁਖ ਇੰਡੈਕਸ ਬਣਾਇਆ ਜਾਂਦਾ ਹੈ, ਡਬਲ CRC32C ਰਾਹੀਂ ਇਕੱਲੇ ਰੇਂਜ ਪਾਠ ਦੀ ਪੂਰਤਾ ਅਤੇ ਜ਼ੀਰੋ ਗਲਤੀਆਂ ਯਕਿਨੀ ਬਣਾਈ ਜਾਂਦੀ ਹੈ।

ਹਜ਼ਾਰਾਂ ਛੋਟੀਆਂ ਫਾਈਲਾਂ ਨੂੰ ਸਰਵਰਹਿਤਾ ਸੀਮਾਵਾਂ 'ਤੇ ਰੀਡ-ਓਨਲੀ ਪੈਕ ਵਾਲਿਊਮਾਂ ਵਿੱਚ ਮਿਲਾਇਆ ਜਾਂਦਾ ਹੈ, ਨੀਵੇਂ ਫਾਈਲ ਸਿਸਟਮ ਦੀ ਬਹੁਤ ਜ਼ਿਆਦਾ inode ਖਰਾਚ ਹਟਾਈ ਜਾਂਦੀ ਹੈ, ਅਤੇ ਸ਼ੁੱਧ ਬੇਅੰਕ ਸਪੇਸ ਐਮਪਲੀਫਿਕੇਸ਼ਨ ਰਿਕਵੇਰੀ ਵਾਲਿਊਮ ਚੋਣ ਪੱਲਾਨਰ ਪ੍ਰਦਾਨ ਕੀਤਾ ਜਾਂਦਾ ਹੈ।

## ਵਿਸ਼ੇਸ਼ਤਾਵਾਂ

- ਸਰਵਰਹਿਤਾ-ਆਧਾਰਿਤ ਘੋਟੇ ਲਿਖਾਈ: `PackBuilder` 64 ਬਾਈਟ ਤੋਂ 64 KiB ਤੱਕ ਪਾਵਰ-ਆਫ਼-ਟੂ ਸਰਵਰਹਿਤਾ ਦਾ ਸਹਿਕਾਰ ਦਿੰਦਾ ਹੈ, ਹਰ ਐਂਟਰੀ ਲਈ ਕ੍ਰਮ ਨੰਬਰ, ਲੰਬਾਈ ਅਤੇ CRC32C ਵੈਰੀਫੀਕੇਸ਼ਨ ਹੈੱਡਰ ਦਾ ਆਧਾਰਨ
- ਸੰਕੁਲ ਤ੍ਰਿਮੁਖ ਇੰਡੈਕਸ: [ptr_mph](https://crates.io/crates/ptr_mph) ਮਿਨੀਮਲ ਪਰਫੈਕਟ ਹੈਸ਼ਿੰਗ ਅਤੇ [eliasfano](https://crates.io/crates/eliasfano) ਮੋਨੋਟੋਨਿਕ ਆਫ਼ਸੈਟ ਐਨਕੋਡਿੰਗ ਦੁਬਾਰਾ ਵਰਤੀ ਜਾਂਦੀ ਹੈ, 48 ਬਾਈਟ `PackTrailer` ਡਬਲ ਸਲਾਈਸਿੰਗ-ਬਾਈ-8 CRC32C ਵੈਰੀਫੀਕੇਸ਼ਨ ਦੇ ਨਾਲ
- ਇਕੱਲੇ ਰੇਂਜ ਪਾਠ ਜ਼ੀਰੋ ਗਲਤੀਆਂ: `PackIndexRef::locate` ਅਤੇ ਵੈਕਟਰਾਈਜ਼ਡ ਬੈਚ ਇੰਟਰਫ਼ੇਸ `locate_batch` ਸਥਿਰ ਸਮੇਂ ਵਿੱਚ ਉਮੀਦਵਾਰ ਰੇਂਜ ਪਾਠ ਇੰਟਰਵਾਲ ਦਿੰਦੇ ਹਨ, `decode_needle_record` ਨੰਬਰ, ਲੰਬਾਈ ਅਤੇ CRC32C ਨੂੰ ਕਟਹਿਣਾ ਜਾਂਚਦਾ ਹੈ, ਮੌਜੂਦ ਨਾ ਹੋਣ ਵਾਲੇ ਕੀ ਗਲਤੀ ਨਾਲ ਪਾਜ਼ਿਟਿਵ ਨਾ ਦਿੰਦੇ
- ਜ਼ੀਰੋ-ਕਾਪੀ ਫੁੱਲ ਵਾਲਿਊਮ ਵਿਊ: `PackView` ਨੰਬਰ ਅਨੁਸਾਰ ਪਾਠ ਅਤੇ ਕ੍ਰਮਵਾਰ ਵੈਰੀਫਾਈਡ ਇਟਰੇਟਰ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ
- ਨਿਸ਼ਚਿਤ ਰਿਕਵੇਰੀ ਪਲਾਨਿੰਗ: `CompactionPicker` ਲਾਈਵਨੈਸ਼ ਰੇਟ ਅਪਗ੍ਰਹੀ, ਰਿਕਵੇਰੇਬਲ ਬਾਈਟਸ ਡਾਅਨਗ੍ਰਹੀ ਅਤੇ ਵਾਲਿਊਮ ਨੰਬਰ ਅਪਗ੍ਰਹੀ ਕ੍ਰਮ ਵਿੱਚ IO ਬਜਟ ਦੇ ਅੰਦਰ ਵਾਲਿਊਮ ਚੁਣਦਾ ਹੈ
- ਜ਼ੀਰੋ `unsafe` ਅਮਲੀਕਰਣ, `no_std` ਅਤੇ `alloc` ਦਾ ਸਹਿਕਾਰ

## ਵਰਤੋਂ ਦਾ ਨਮੂਨਾ

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 ਬਾਈਟ ਸਰਵਰਹਿਤਾ 'ਤੇ ਛੋਟੇ ਆਬਜੈਕਟ ਪੈਕ ਕਰੋ।
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // ਮੈਮੋਰੀ ਜ਼ੀਰੋ-ਕਾਪੀ ਫੁੱਲ ਵਾਲਿਊਮ ਵਿਊ ਪੁੱਛਗਿੱਛ।
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // ਤ੍ਰਿਮੁਖ ਬਲਾਕ ਅਤੇ ਇੰਡੈਕਸ ਰਾਹੀਂ ਦੂਰੇ ਇਕੱਲੇ ਰੇਂਜ ਪਾਠ ਸਿਮੂਲੇਸ਼ਨ।
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // ਨਿਸ਼ਚਿਤ ਢੰਗ ਨਾਲ ਰਿਕਵੇਰੀ ਕੰਪੈਕਸ਼ਨ ਲਈ ਪੈਕ ਵਾਲਿਊਮ ਚੁਣੋ।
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

## ਇੰਟਰਫ਼ੇਸ ਵੇਰਵੇ

- `PackBuilder`: ਛੋਟੇ ਆਬਜੈਕਟ ਘੋਟੇ ਅਤੇ ਮੁੱਖ ਡਾਟਾ, ਤ੍ਰਿਮੁਖ ਇੰਡੈਕਸ ਅਤੇ ਤ੍ਰਿਮੁਖ ਬਲਾਕ ਵਾਲੀ ਅਪਰਿਵਰਤਨੀਯ ਬਾਈਟ ਲੜੀ ਬਣਾਉਣਾ
- `PackTrailer`: 48 ਬਾਈਟ ਤਿਕਾਈ ਤ੍ਰਿਮੁਖ ਬਲਾਕ ਐਨਕੋਡਿੰਗ/ਡੀਕੋਡਿੰਗ, ਮੈਜਿਕ ਨੰਬਰ, ਵਰਜਨ, ਰਿਜ਼ਰਵਡ ਬਿਟ, ਸਰਵਰਹਿਤਾ ਅਤੇ CRC32C ਦੀ ਜਾਂਚ
- `PackIndexRef`: ਸਿਰਫ਼ ਤ੍ਰਿਮੁਖ ਬਲਾਕ ਅਤੇ ਤ੍ਰਿਮੁਖ ਇੰਡੈਕਸ ਨੂੰ ਬੋਰੋ ਕਰਨ ਵਾਲਾ ਜ਼ੀਰੋ-ਕਾਪੀ ਵਿਊ, `locate` ਅਤੇ `span_at_phys` ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ
- `PackView` ਅਤੇ `PackIter`: ਪੂਰੀ ਪੈਕ ਵਾਲਿਊਮ ਦਾ ਜ਼ੀਰੋ-ਕਾਪੀ ਵਿਊ ਅਤੇ ਕ੍ਰਮਵਾਰ ਵੈਰੀਫਾਈਡ ਇਟਰੇਟਰ
- `decode_needle_record`: ਇਕੱਲੇ ਦੂਰੇ ਰੇਂਜ ਪਾਠ ਵਾਲੇ ਨੰਬਰ, ਲੰਬਾਈ ਅਤੇ CRC32C ਦੀ ਜਾਂਚ
- `CompactionPicker`, `CompactionPolicy` ਅਤੇ `PackStat`: ਬੇਅੰਕ ਰਿਕਵੇਰੀ ਵਾਲਿਊਮ ਚੋਣ ਪੱਲਾਨਰ
- `Error`: ਬਣਾਉਣ, ਪੜ੍ਹਨ ਅਤੇ ਜਾਂਚ ਦੀ ਗਲਤੀਆਂ ਦੀ ਗਿਣਤੀ, `Display` ਅਤੇ `core::error::Error` ਅਮਲੀਕਰਣ

# blob_pack

ඉතා බහුලයක් කුඩා ගොනු වස්තු සංරක්ෂණය හා key-value ලොග් සඳහා අපරිවර්තනීය packaging vol library, pure safe Rust implementation, `no_std` සහාය. [ptr_mph](https://crates.io/crates/ptr_mph) සහ [eliasfano](https://crates.io/crates/eliasfano) ඒකාභිවෛදී tail-located index නිර්මාණය, ද්විත්ව CRC32C මගින් single range read integrity හා zero false-positive සහතිකය.

හාස්තුකල්ලක් කුඩා ගොනු alignment boundary අනුව read-only packaging vol බවට ඒකාභිවෛදී, base file system හි mass inode overhead ඉවත් කරන අතර pure stateless space amplification compaction vol selection planner ද ලබා දේ.

## ලක්ෂණ

- Alignment append write: `PackBuilder` 64 bytes – 64 KiB power-of-two alignment සහාය, item-by-item sequence, length, CRC32C checksum header ඇතුළත් කිරීම
- Compact tail-located index: [ptr_mph](https://crates.io/crates/ptr_mph) minimal perfect hash සහ [eliasfano](https://crates.io/crates/eliasfano) monotonic offset encoding ඒකාභිවෛදී, 48-byte `PackTrailer` ද්විත්ව slicing-by-8 CRC32C checksum සමඟ
- Single range read zero false-positive: `PackIndexRef::locate` සහ vectorized batch interface `locate_batch` constant time වල candidate range read interval දෙන අතර, `decode_needle_record` sequence, length, CRC32C ක්‍රමවත් checksum කරයි; අස්ථිති key එකක් false-positive ආපසු නොකරයි
- Zero-copy full vol view: `PackView` sequence-based read සහ sequential checksum iterator ලබා දේ
- Deterministic compaction planning: `CompactionPicker` survival rate ascending, reclaimable bytes descending, vol number ascending අනුව IO budget තුළ vol තෝරා ගනී
- Zero `unsafe` implementation, `no_std` + `alloc` සහාය

## භාවිතා ඉපාඩම

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64-byte alignment අනුව කුඩා objects packaging.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // මතකයේ ශූන්ය-කොපි පූර්ණ vol දර්ශනයෙන් විමසීම.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Trailer block සහ index පදනම් කරගෙන remote single range read simulation.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Deterministic ආකාරයෙන් reclaim compaction සඳහා packaging vol තෝරා ගැනීම.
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

## Interface විවරණය

- `PackBuilder`: කුඩා objects append කර body, tail-located index, trailer block ඇතුළත් immutable byte sequence ජනනය
- `PackTrailer`：48-බයිට නියත trailer block enc/dec; magic number, version, reserved bits, alignment සහ CRC32C පරීක්ෂා කරයි
- `PackIndexRef`: trailer block සහ tail-located index ඉතාම borrow කරන zero-copy view, `locate` සහ `span_at_phys` ලබා දේ
- `PackView` සහ `PackIter`: complete packaging vol zero-copy view සහ sequential checksum iterator
- `decode_needle_record`: single remote range read ආපසු දෙන sequence, length, CRC32C checksum
- `CompactionPicker`, `CompactionPolicy` සහ `PackStat`: stateless compaction vol selection planner
- `Error`: construction, parsing, checksum error enum, `Display` සහ `core::error::Error` implement

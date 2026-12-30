# blob_pack

Isang library ng immutable pack volume para sa mass-scale na object storage ng maliliit na file at key-value log, na ganap na isinulat sa ligtas na Rust at sumusuporta sa `no_std`. Pinagsasama ang [ptr_mph](https://crates.io/crates/ptr_mph) at [eliasfano](https://crates.io/crates/eliasfano) para bumuo ng siksik na tail index, na tinitiyak ng dobleng CRC32C ang integridad at zero false positives sa bawat single range read.

Pinagsasama ang libu-libong maliliit na file ayon sa alignment boundary para maging read-only na pack volume, inaalis ang malaking overhead ng inode sa underlying file system, at naglalarawan ng isang stateless na space-amplification recycling pack picker.

## Mga katangian

- Aligned append write: Sumusuporta ang `PackBuilder` sa power-of-two alignment mula 64 bytes hanggang 64 KiB, isa-isang nag-e-encapsulate ng sequence number, haba, at CRC32C checksum header
- Siksik na tail index: Muling ginagamit ang minimal perfect hashing ng [ptr_mph](https://crates.io/crates/ptr_mph) at monotonic offset encoding ng [eliasfano](https://crates.io/crates/eliasfano), kasama ang dobleng slicing-by-8 CRC32C validation sa 48-byte na `PackTrailer`
- Zero false positives sa single range read: Agad na ibinibigay ng `PackIndexRef::locate` at ng vectorized batch interface na `locate_batch` ang mga kandidatong range-read interval sa constant time; mahigpit na binibigyan ng validation ng `decode_needle_record` ang sequence number, haba, at CRC32C, kaya hindi nagbabalik ng false positive ang mga key na hindi umiiral
- Zero-copy na view ng buong pack: Nagbibigay ang `PackView` ng pagbasa ayon sa sequence number at sequential validation iterator
- Deterministic na recycling plan: Pinipili ng `CompactionPicker` ang mga pack ayon sa ascending survival rate, descending reclaimable bytes, at ascending pack number sa loob ng IO budget
- Zero `unsafe` na implementasyon, sumusuporta sa `no_std` na may `alloc`

## Paggamit demo

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // I-pack ang maliliit na object na may 64-byte alignment.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // I-query ang buong pack gamit ang zero-copy in-memory view.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // I-simulate ang isang remote single range read gamit ang tail block at index.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Piliin nang deterministic ang mga pack na kailangang i-reclaim at i-compact.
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

## Paglalarawan ng interface

- `PackBuilder`: Nag-a-append ng maliliit na object at bumubuo ng isang immutable na byte sequence na naglalaman ng body, tail index, at tail block
- `PackTrailer`: 48-byte fixed tail block encoding at decoding, nagve-verify ng magic number, bersyon, reserved bits, alignment, at CRC32C
- `PackIndexRef`: Isang zero-copy view na humihiram lamang sa tail block at tail index, nagbibigay ng `locate` at `span_at_phys`
- `PackView` at `PackIter`: Isang zero-copy view ng kumpletong pack at sequential validation iterator
- `decode_needle_record`: Nagve-verify ng sequence number, haba, at CRC32C na ibinalik ng isang single remote range read
- `CompactionPicker`, `CompactionPolicy`, at `PackStat`: Stateless na recycling pack picker
- `Error`: Error enum para sa pagbuo, parsing, at validation, na nagpapatupad ng `Display` at `core::error::Error`

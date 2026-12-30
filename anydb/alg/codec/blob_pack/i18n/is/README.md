# blob_pack

Óbreytanlegt safn af pakkuðum rölum fyrir hlutaskipan fjölmargra lítilra skjala og lykil-gildisfrumskrá, hreint öruggt Rust-höfuðverk sem styður `no_std`. Setur saman [ptr_mph](https://crates.io/crates/ptr_mph) og [eliasfano](https://crates.io/crates/eliasfano) til að mynda þéttan eftirlaginn vísir, með tvöfaldum CRC32C sem tryggir heildastand og núllrangvísun við eitt svæðisles.

Sameinir tíusþúsundir lítilra skjala á samstilltum mörkum í aðeins-læs pakkaðar röllur, eyðir fjölmiklum inode-úrgjöldum undirliggjandi skjalakerfis og veitir hreint stöðulaust svæðisaukningu-endurnýtingar rölavalkerfi.

## Eiginleikar

- Samstillt viðbótarrit: `PackBuilder` styður veldisamstillingu frá 64 byrjum til 64 KiB og pakkar númerun, lengd og CRC32C góðskurýjunarhöfuð fyrir hverja skrá
- Þéttur eftirlaginn vísir: Endurnýtar [ptr_mph](https://crates.io/crates/ptr_mph) lágmarksfullkomna heit og [eliasfano](https://crates.io/crates/eliasfano) eintæka skautskrun, með 48 byrja `PackTrailer` tvöföldum slicing-by-8 CRC32C góðskurýjun
- Núllrangvísun við eitt svæðisles: `PackIndexRef::locate` og vektoruð bætta viðmót `locate_batch` gefa möguleg svæðislesbil í fastri tíma, `decode_needle_record` rýnir númerun, lengd og CRC32C strau, skrá sem ekki er til skilar aldrei rangvísun
- Núllskrefa allra ralla sýn: `PackView` veitir skráningu eftir númerun og raðgagnaskrefa itölvunar
- Skilgreind endurnýtingaráæfing: `CompactionPicker` velur röllur eftir vaxandi lifundarhlutfall, minnkandi endurnýjanlegum byrjum og vaxandi rölunúmer innan IO-bjarg
- Núll `unsafe` höfuðverk, styður `no_std` ásamt `alloc`

## Notkunarhöfuðverk

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Pakka lágmarkshlutakjör við 64 byrja samstillingu.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Núllskrefa allra ralla sýn í minni.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Herma fjarlægðarsvæðisles byggð á lofst og vísir.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Skilgreint vel pakkaðar röllur til endurnýtingarsamþjötnunar.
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

## Viðmótskýring

- `PackBuilder`: Bætir við lágmarkshlutakjör og myndar óbreytanlega byrjaraðröfn sem inniheldur lykdæmi, eftirlaginn vísir og lofst
- `PackTrailer`: 48 byrja fastur lofst-afkóðun og innkóðun, rýnir lykilnúmer, útgáfu, varðberandi staka, samstillingu og CRC32C
- `PackIndexRef`: Núllskrefa sýn sem aðeins lánar lofst og eftirlaginn vísir, veitir `locate` og `span_at_phys`
- `PackView` og `PackIter`: Núllskrefa sýn og raðgagnaskrefa itölvunar fyrir alger pakkaða röll
- `decode_needle_record`: Rýnir númerun, lengd og CRC32C sem eitt fjarstæðisvæðisles skilar
- `CompactionPicker`, `CompactionPolicy` og `PackStat`: Stöðulaust endurnýtingar rölavalkerfi
- `Error`: Höfuðvarks-, skrun- og góðskurýjunar villu-afgreining, kemur í gegn `Display` og `core::error::Error`

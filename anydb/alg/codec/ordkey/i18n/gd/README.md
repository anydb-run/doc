# ordkey

Leabharlann còdachaidh chlàran-taobhail bheurla-dhà, a' cumail òrdugh, airson einnseanan stòraidh, sreathan clàr-innse agus meata-shònraichean nithean; a' toirt taic do `no_std` agus Rust làn-àrd-ìre, agus a' cleachdadh [fearless_simd](https://crates.io/crates/fearless_simd) gus sgrùdadh neoni-baidse agus inbhir-bhìts a luathachadh.

A' coileanadh aon-ri-aonachd, dìth ro-lèirsinn agus isomorfachd làn-ghleidhidh òrduigh; faodar co-chur sam bith de chlàran-taobhail a mhì-chòdachadh gu h-aon-ri-aon agus gun chunnart, gun sgaradairean heuristigeach no tuairmseachadh gearraidh.

## Feartan

- Mapa làn-òrduigh àireamhan le leud seasmhach: a' còmhdach shlànu-àireamhan gun chomharra, shlànu-àireamhan le comharra le comharra-soidhne air a thionndadh, àireamhan-deàrnaichte IEEE-754 le làn-òrdugh, agus luachan buailteach; a' toirt taic cuideachd do chleachdadh làn-ìsleachaidh le inbhir-bhìts
- Còdachadh bhìosan le leud caochlaideach gun neoni: ann an òrdugh àrd-ghluasadach, thèid `0x00` a thionndadh gu `0x00 0xFF` agus crìochnachadh le `0x00 0x00`; airson a-steach àbhaisteach gun neoni-bhìosan, chan eil ach 2 bhìos a bharrachd air an cleachdadh; ann an òrdugh ìsleachaidh, 's e an co-phàirt-chomplaim bhìtsach mionaideach a th' ann
- Uachdar-roimhe mionaideach: bidh `prefix_end` agus `bytes_prefix_bounds` a' tomhas an uachdair as lugha a tha eas-chòrdail; ma tha an a-steach làn de `0xFF`, thèid `None` a thilleadh gu soilleir, gus cuairteachadh sàmhach a sheachnadh
- Mì-chòdachadh fo stiùiridh teann: bidh `KeyCursor` agus am mì-chòdaiche bhìosan a' diùltadh gearradh, mì-chòdachadh mì-laghail, luachan buailteach mì-laghail agus bhìosan aig an deireadh
- Co-dhùnadh gun `unsafe`, a' ruith ann an àrainneachd `no_std` le `alloc`

## Demo cleachdaidh

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Còdaich clàr-taobhail dreach nithe co-dhèanta: (clàr-innse raoin, àireamh-bhùth, iuchair-nithe, prìomh-àm ìsleachaidh).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // Tomhais raon ro-lèirsinn fosgailte gu mionaideach, a'
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## Mìneachadh air an Eadar-aghaidh

- `KeyEncoder`: eanacair thrì-phàirteach slabhraidh, a' toirt taic do dhiofarachaidhean àrd- is ìsleachaidh air seòrsaichean bunaiteach, sgrìobhadh sreathan-bhith crìochnaichte is ro-lèinte gun chrìochnachadh
- `KeySink`: abstrachadh toraidh an eanacair, 's e `Vec<u8>` an cur an gnìomh àbhaisteach
- `KeyCursor`: deacodair sreathach gun leth-bhreac, nì `finish` dearbhadh teann nach eil bhithean còmhnaidh air an deireadh
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: gnìomhan eanacachaidh is deacodachaidh neo-eisimeileach airson raointean bith
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: gnìomhan airson crìoch mionaideach leth-fhosgailte ro-lèinte, meudachadh in-situ, an ath-ìre dhìreach is àireamhachadh raointean
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: gnìomhan eanacachaidh is deacodachaidh gun leasachadh-cuimhne airson arrayan stac le fad seasmhach
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: gnìomhan cuideachaidh airson sgrùdadh bith vectorach is inbhertachadh bit ri bit
- `Error`: enum mearachdan eanacachaidh is deacodachaidh, a' cur an gnìomh `Display` is `core::error::Error`

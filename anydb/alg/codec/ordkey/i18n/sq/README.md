# ordkey

Bibliotekë kodimi me çelësa tuplash, bijektive dhe që ruan rendin, e drejtuar ndaj motorëve të ruajtjes, shtresës së indekseve dhe metadhave të objekteve; mbështet `no_std` dhe Rust të pastër e të sigurt, duke përdorur [fearless_simd](https://crates.io/crates/fearless_simd) për të përshpejtuar skanimin e byte zero dhe invertimin bit për bit.

Plotëson injektivitetin, vetinë e pa-parafiksi dhe izomorfizmin që ruan rreptësisht rendin; çdo bashkim tuplash dekodohet në mënyrë unike dhe të kthyeshme, pa ndarës heuristikë apo hamendësime prerjeje.

## Karakteristika

- Mapim me rend të plotë për numra me gjerësi fikse: mbulon numrat e plotë pa shenjë, numrat e plotë me shenjë me invertim të bitit të shenjës, numrat me presje lundruese me rend të plotë sipas IEEE-754 dhe vlerat booliane; mbështet gjithashtu variante rreptësisht zbritëse me invertim bit për bit
- Kodim i byte me gjatësi të ndryshueshme me shmangje zero: në rend rritës, `0x00` shmangët si `0x00 0xFF` dhe përfundon me `0x00 0x00`; hyrjet e zakonshme pa byte zero shtojnë vetëm 2 byte shtesë, ndërsa rendi zbritës përdor plotësimin saktë komplementar bit për bit
- Kufi i sipërm i saktë i parafiksit: `prefix_end` dhe `bytes_prefix_bounds` llogarisin kufirin minimal të sipërm nëndështues; hyrjet e plota `0xFF` kthejnë qartësisht `None`, duke shmangur mbështjelljen e heshtur
- Dekodim me specifikim të rreptë: `KeyCursor` dhe dekoduesi i byte refuzojnë prerjen, shmangjet e pavlefshme, vlerat booliane të pavlefshme dhe byte-t e papastër në fund
- Implementim pa asnjë `unsafe`, i cili ekzekutohet në mjedise `no_std` me `alloc`

## Shembull përdorimi

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Kodim i tupleje të përbërë për versionin e objektit: (etiketa e domenit, numri i kovës, çelësi i objektit, vulë kohore në rend zbritës).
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

  // Llogaritja e intervalit të saktë gjysmë të hapur të parafiksit, për të mbështetur skanimin me kapërcim pas shkrirjes së ndarësve.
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

## Përshkrimi i ndërfaqes

- `KeyEncoder`: kodues zinxhiror tuplash; mbështet variante rritëse dhe zbritëse për llojet bazë, shkrimin e vargjeve përfundimtare të byte dhe parafikseve të pafundimtare
- `KeySink`: abstraksion i daljes së koduesit; implementimi parazgjedhor `Vec<u8>`
- `KeyCursor`: dekodues rendor pa kopjim; `finish` kontrollon rreptësisht mungesën e byte të mbetur në fund
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: funksione të pavarura për kodimin dhe dekodimin e fushave byte
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: funksione për kufin e saktë gjysmë të hapur të parafiksit, rritjen në vend, pasuesin e drejtpërdrejtë dhe llogaritjen e intervalit
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: funksione kodimi dhe dekodimi për vargjë me gjatësi fikse në stak pa alokim
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: funksione ndihmëse për skanimin vektorial të byte dhe invertimin bit për bit
- `Error`: enumerim i gabimeve të kodimit dhe dekodimit; implementon `Display` dhe `core::error::Error`

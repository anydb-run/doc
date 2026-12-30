# ordkey

Llyfrgell godio allweddi twpel sy'n sicrhau trefn, wedi'i anelu at beiriannau storio, haenau mynegai a metaddata gwrthrychau, sy'n cefnogi `no_std` a Rust ddiogel yn llwyr, gan ddefnyddio [fearless_simd](https://crates.io/crates/fearless_simd) i gyflymu sganio bythau sero a gwrthdroi bitiau.

Mae'n bodloni unigrywedd, diffyg rhagflaenwyr ac isomorfiaeth cadarnhaol trefn llym; gellir dadgodio unrhyw bentyrra twpel yn unigryw ac yn ôl, heb ddefnyddio gwahanwyr heuristig na dyfyniadau torri.

## Nodweddion

- Mapiad trefl-lawn gwerthoedd lled cyson: yn cwmpasu cyfanrifau diarwydd, cyfanrifau arwyddol â'r bit arwydd wedi'i droi, realiau trefl-lawn IEEE-754 a gwerthoedd booleanaidd, ac yn cefnogi amrywiad ostyngol llym trwy wrthyrru bit-wrth-bit hefyd
- Codio byd hyblyg trwy ddeglud sero: yn y drefn esgynnol, mae `0x00` yn cael ei ddeglud fel `0x00 0xFF` ac mae'r cwricwlwm yn cael ei orffen â `0x00 0x00`; mewn mewnbarn arferol heb bys sero, dim ond 2 byd ychwanegol yw'r gost, ac mae'r drefn ostyngol yn ei gwmplwm bit-wrth-bit union
- Uchafswm rhagosod manwl: mae `prefix_end` a `bytes_prefix_bounds` yn cyfrifo'r uchafswm gwrthdaro lleiaf; os yw'r mewnbarn yn llawn o `0xFF`, mae'n dychwelyd `None` yn glir i osgoi troelliad tawel
- Dadcodiadau rheoledig llym: mae `KeyCursor` a daddodwyr byd yn gwrthod torri, ddegludiadau anghyfreithlon, gwerthoedd booleanaidd anghyfreithlon a bys gwastraff ar y diwedd
- Gweithrediad heb unrhyw `unsafe`, yn gallu rhedeg mewn amgylchedd `no_std` gyda `alloc`

## Arddangos defnydd

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Codio tŵpl fersiwn gwrthrych cyfunol: (label parth, rhif bwced, allwedd wrthrych, stamp amser ostyngol).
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

  // Cyfrifo cyfyng rhagosod hanner-agored manwl, i gefnogi sganio neidio trwy gasglu gwahanwyr.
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

## Cymwysterau'r rhyngwyneb

- `KeyEncoder`: codwr tŵll cadwynol, yn cefnogi amrywiadau esgynnol ac ostyngol o fathau sylfaenol, ymdrechion byd gorffenedig a sgrifennu rhagosodion heb eu gorffen
- `KeySink`: abstrawith allbwn y codwr, gyda gweithrediad rhagosodedig `Vec<u8>`
- `KeyCursor`: daddodwr drefnol heb gopiaw, mae `finish` yn gwirio'n llym nad oes bys gweddillol ar y diwedd
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: ffwythiannau codio a dadcodio meysydd byd annibynnol
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: ffwythiannau ar gyfer uchafswm rhagosod hanner-agored manwl, cynyddu ar y llefan, dilynnydd uniongyrchol a chyfrifo cyfyngau
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: ffwythiannau codio a dadcodio heb neidio ar gyfer araeau stack hyd ffiniedig
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: ffwythiannau cymorth ar gyfer sganio byd wedi'i fectorio a gwrthyrru bit-wrth-bit
- `Error`: enum gwallau codio a dadcodio, yn gweithredynu `Display` a `core::error::Error`

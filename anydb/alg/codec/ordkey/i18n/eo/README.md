# ordkey

Biblioteko por ordoprezerva bijekcia enkodado de tuplaj ŝlosiloj, celita al konservaj motoroj, indikstatoj kaj objekta metadato; subtenas `no_std` kaj tute sekuran Ruston, kaj uzas [fearless_simd](https://crates.io/crates/fearless_simd) por akceli nulbajtan skanadon kaj bitan inversigon.

Plenumas injekciecon, senprefiksecon kaj strikte ordoprezervan izomorfecon; ajna kunmetita tuplo povas esti unike kaj inverse malkodita, sen heŭristikaj delimitiloj aŭ truncad-supozoj.

## Ecoj

- Plenorda bildigo de fikslargaj nombroj: kovras sensignajn entjerojn, signobitan inversigitajn signitajn entjerojn, plenordajn IEEE-754-flospunktojn kaj buleajn valorojn, kaj samtempe subtenas strikte malkreskajn variantojn per bita inversigo
- Nul-ekskapa enkodado de variolargaj bajtoj: en kreskanta ordo `0x00` estas eskapita kiel `0x00 0xFF` kaj la sekvenco finiĝas per `0x00 0x00`; ordinara enigo sen nulbajtoj aldonas nur 2 bajtojn de kromkosto, kaj en malkreskanta ordo ĝi estas la preciza bita komplemento
- Preciza supra limo de prefikso: `prefix_end` kaj `bytes_prefix_bounds` kalkulas la minimuman reciproke ekskluzivan supran limon; enigo tute el `0xFF` eksplicite redonas `None`, evitante silentan subfluan revenon
- Strikte normigita malkodado: `KeyCursor` kaj la bajta malkodilo rifuzas truncadon, malvalidajn eskapojn, malvalidajn buleajn valorojn kaj postajn malpurajn bajtojn
- Realigo sen `unsafe`, funkcianta en medio kun `no_std` kaj `alloc`

## Ekzemplo de uzo

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Enkodu tuplon de versiaj informoj pri kompleksa objekto: (domajna etikedo, uja numero, objekta ŝlosilo, malkreskanta tempomarko).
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

  // Kalkulu precizan duonmalferman prefiksan intervalon por subteni saltan skanadon post kunfaldado de delimitiloj.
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

## Priskribo de la interfaĉo

- `KeyEncoder`: ĉenigebla tupla enkodilo, kiu subtenas kreskantajn kaj malkreskantajn variantojn de bazaj tipoj, skribadon de finitaj bajtserioj kaj nefinitaj prefiksoj
- `KeySink`: abstraktaĵo por la eliro de la enkodilo; defaŭlta realigo `Vec<u8>`
- `KeyCursor`: senkopieca sinsekva malkodilo, kies `finish` strikte kontrolas, ke nenaj postaj bajtoj restas
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: sendependaj funkcioj por enkodado kaj malkodado de bajtaj kampoj
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: funkcioj por preciza duonmalferma supra limo de prefikso, plialtigado surloke, rektaj postuloj kaj intervalkalkulo
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: funkcioj por senaloka enkodado kaj malkodado de fikslargaj stakaj vektoroj
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: helpaj funkcioj por vektorigita bajta skanado kaj bita inversigo
- `Error`: enumeracio de enkodaj kaj malkodaj eraroj, kiu realigas `Display` kaj `core::error::Error`

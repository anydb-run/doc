# ordkey

Uzglabāšanas dzinējiem, indeksēšanas slānim un objektu metadatiem paredzēta secību saglabājoša bijektīva kāršu atslēgu kodēšanas bibliotēka, kas atbalsta `no_std` un tīru drošu Rust, ar [fearless_simd](https://crates.io/crates/fearless_simd) paātrinot nulles baitu skenēšanu un bitu invertēšanu.

Atbilst injektivitātei, prefiksu neesamībai un stingri secību saglabājošai izomorfijai; jebkura kāršu savienošana ir unikāli atgriezeniski atšifrējama, bez heiristiskiem atdalītājiem vai saīsināšanas minējumiem.

## Iespējas

- Fiksēta platuma skaitlisko vērtību pilnīgas secības kartēšana: aptver neatzīmētos veselos skaitļus, ar zīmes bitu invertētus atzīmētos veselos skaitļus, IEEE-754 pilnībā sakārtotus peldošā komata skaitļus un Būla vērtības, vienlaikus atbalstot bitu invertētas stingri dilstošas variācijas
- Mainīga garuma baitu nulles aizbēgšanas kodējums: augšupejošā secībā `0x00` tiek aizbēgts kā `0x00 0xFF` un noslēgts ar `0x00 0x00`; parastai ievadei bez nulles baitiem pievieno tikai 2 baitu papildu izmaksas, bet dilstošā secībā tas ir tās precīzais bitu papildinājums
- Precīza prefiksa augšējā robeža: `prefix_end` un `bytes_prefix_bounds` aprēķina minimālo savstarpēji izslēdzošo augšējo robežu; ievade ar visiem `0xFF` skaidri atgriež `None`, izvairoties no klusas cikliskas atgriešanās
- Stingri normatīva atšifrēšana: `KeyCursor` un baitu atšifrētājs noraida saīsinātu ievadi, nelikumīgas aizbēgšanas, nelikumīgas Būla vērtības un beigu netīros baitus
- Realizācija bez `unsafe`, kas var darboties vidē ar `no_std` un `alloc`

## Lietošanas demonstrācija

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Kodē salikta objekta versijas kāršu: (domēna marķieris, spaiņa numurs, objekta atslēga, dilstošs laika zīmogs).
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

  // Aprēķina precīzu pusatvērtu prefiksa intervālu, atbalstot atdalītāju salocīšanu un lēcienveida skenēšanu.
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

## Saskarnes apraksts

- `KeyEncoder`: ķēdes tipa kāršu kodētājs, kas atbalsta pamattipu augšupejošas un dilstošas variācijas, beigu baitu virkņu un nebeigtā prefiksa ierakstīšanu
- `KeySink`: kodētāja izvades abstrakcija, noklusējuma realizācija `Vec<u8>`
- `KeyCursor`: secīgs atšifrētājs bez kopēšanas; `finish` stingri pārbauda, ka beigās nav atlikušo baitu
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: neatkarīgas baitu lauku kodēšanas un atšifrēšanas funkcijas
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: funkcijas precīzas pusatvērtas prefiksa augšējās robežas, palielināšanas uz vietas, tiešā pēcteča un intervāla aprēķināšanai
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: fiksēta garuma steka masīvu kodēšanas un atšifrēšanas funkcijas bez atmiņas piešķiršanas
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: vektorizētas baitu skenēšanas un bitu invertēšanas palīgfunkcijas
- `Error`: kodēšanas un atšifrēšanas kļūdu uzskaitījums, kas realizē `Display` un `core::error::Error`

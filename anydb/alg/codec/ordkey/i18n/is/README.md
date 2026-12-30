# ordkey

Röðvarðveittur tvíeintaks fuglalyklakóðunarbúnaður, ætlaður geymsluvéllum, vísitöflulögum og lýsigögnum hluta. Styður `no_std` og hreint öruggt Rust og notar [fearless_simd](https://crates.io/crates/fearless_simd) til að hraða núllbaitskönnun og bitavandvendingu.

Eintakur, forgangslaust og strangt röðvarðveislulík; sérhver fuglasamruni má afkóða einstaklega og afturkræfandi, án heurískra skiljasta eða skerðingargiska.

## Eiginleikar

- Fastbreiddarheildarröðunartölumótun: nær yfir ómerktar heiltölur, heiltölur með snúið fyrirmerki, IEEE-754-fljótutölur í fullri röð og booleg gildi, auk stranga lækkandi afbrigða með bitavandvendingu
- Breytileg bitakóðun með núllhliðrun: í vaxandi röð er `0x00` hliðrað í `0x00 0xFF` og endað með `0x00 0x00`; venjulegt inntak án núllbaits eykur aðeins um tvö bait, lækkandi röðin er nákvæmt bitavandvenda tvístak hennar
- Nákvæm efri mörk forgangs: `prefix_end` og `bytes_prefix_bounds` reikna minnstu ósamkvæmu efri mörkin; inntak sem er allt `0xFF` skilar skýrt `None` til að koma í veg fyrir hljóðlausa yfirferð
- Strangur staðlaður afkóðun: `KeyCursor` og bitaafkóðarinn hafna skerðingu, ólöglegri hliðrun, ógildum boolegum gildum og óþarfa bitum í lok
- Útfærsla án `unsafe`, keyrjanleg í `no_std`-umhverfi með `alloc`

## Notkunardæmi

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Kóða fugla útgáfu samsettra hluta: (sviðsmerki, hólfnúmer, lykill hlutar, lækkandi tímamerkj).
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

  // Reikna nákvæmt hálfsleitt forgangssvið sem styður skiljastaþjöppun og stökkskönnun.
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

## Umskiptalýsing

- `KeyEncoder`: keðjuvænn fuglakóðari; styður vaxandi og lækkandi afbrigði grunngerða, lokaðar bitaraðir og skrifa á ólokaða forganga
- `KeySink`: óhlutbundið úttaka kóðarans, sjálfgefin útfærsla er `Vec<u8>`
- `KeyCursor`: afkóðari án eintöku í röð, `finish` sannreynir stranglega að engir bitar standi eftir í lok
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: sjálfstæð föll fyrir kóðun og afkóðun bitasviða
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: föll fyrir nákvæm hálfsleit efri mörk forgangs, aukning á staðnum, beinn eftirmaður og bilareikning
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: föll fyrir kóðun og afkóðun fastra staflarölista án minnisúthlutunar
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: aðstoðarföll fyrir flettaða bitskönnun og bitavandvendingu
- `Error`: rangatengi fyrir kóðunar- og afkóðunarskekkjur, útfærir `Display` og `core::error::Error`

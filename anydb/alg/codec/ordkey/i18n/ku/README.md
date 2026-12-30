# ordkey

Pirtûka kodkirina serekeyên tuple-yî yên biyektîf û rêzik-parêz ji bo motorên hilanînê, qatên îndeksê û metadaneya objektan; piştgiriya `no_std` û Rust a ewle-yî saf dide, bi [fearless_simd](https://crates.io/crates/fearless_simd) lêgerîna bîta serê-sifir û veguhertina bît-bi-bît lezgahandî dike.

Şertên yek-tuyî, bê-pêşgirtî û homomorfîya rêzik-parêz a diroş pêk tîne; her yekîtiya tuple-an bi awayekî yekane û ber-vedanî decodekirinê, bê parvekerên heurîstîk an texmînkirina qutbûnê.

## Taybetmendî

- Nexşeya rêza-tam ya nirxên dirêjî-fîkî: pakkirina tam-jiyên bê-nîşan, tam-jiyên bi-nîşan bi veguhertina bîta nîşanê, xal-vegoşeyên IEEE-754 yên tam-rêzkirî û nirxên bûlî, bi hev re guhêra xwarin-a diroş a veguhertina bît-bi-bît jî piştgirî dide
- Kodkirina bez-guhertina bîta serê-sifir ji bo bîta dirêjî-guherbar: rêza bilind `0x00` wekî `0x00 0xFF` dipîşande û bi `0x00 0x00` dawî dibe, têxistina asayî ya bê bîta serê-sifir tenê 2 bîta lêker zêde dike, rêza xwarin wekî koma bît-bi-bît a rast a wê ye
- Sînorê jorîn ê pêşbendiyê yê rast: `prefix_end` û `bytes_prefix_bounds` sînorê jorîn ê herî biçûk yê bêtêkiliyê dihînin, têxistina tam `0xFF` bi awayekî aşkere `None` vedigere, ji geravbûna bêdeng dûr dikeve
- Decodkirina diroş a rêzî: `KeyCursor` û decoder-a bîta ser-vedan qutbûn, pîşandana neasayî, nirxê bûlî neasayî û bîta kirî di dawî red dike
- Bijartina bê `unsafe`, dikare di hawirdûra `no_std` bi `alloc` de bixebite

## Nîşandana bikaranînê

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Kodkirina tuple-yê versiona objektê tevlihev: (nîşeya qadê, hejmara balixê, serekeya objektê, timestamp-a rêza xwarin).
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

  // Hesabkirina navbera nîv-vekirî ya pêşbendiyê, ji bo piştgirîkirina valakirina parveker û lêgerîna rûniştkirî.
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

## Ravekirina Interfîsê

- `KeyEncoder`: encoder-a zencîrî ya tuple-yî, guhêra rêza bilind û xwarin-a typên bingehîn, rêze-biyarên dawî û nivîsandina pêşbendiyên nedawî piştgirî dike
- `KeySink`: abstraksiyona derketina encoder-ê, bijartina default `Vec<u8>`
- `KeyCursor`: decoder-a rêzkirî ya bê-kopyekirinê, `finish` bi diroşî kontrol dike ku bîta mayî di dawî tune be
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: fonksiyonên serbixwe yên kodkirin û decodkirina qadên bîta ser-vedan
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: fonksiyonên sînorê jorîn ê nîv-vekirî yê pêşbendiyê, zêdebûna li cihê xwe, paşve-guhêra rasterast û hesabkirina navbera
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: fonksiyonên kodkirin û decodkirina array-a stêk-a dirêjî-fîkî ya bê-alokirinê
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: fonksiyonên alîkar ên lêgerîna vektorîk a bîta ser-vedan û veguhertina bît-bi-bît
- `Error`: enum-ê xeletiyên kodkirin û decodkirinê, `Display` û `core::error::Error` pêk dîne

# tier_codec

Egymagos tárolómotorokhoz készült, rétegzett tömörítő-dekódoló könyvtár. A bemeneti jellemzők és a tárolási réteg alapján nyers tárolást, LZ4 vagy Zstd tömörítést választ.

## Főbb jellemzők

- A `LocalTierCodec` csak azon a szálon használható, amely létrehozta. A `with_local_tier_codec` első kölcsönzéskor a heapen hoz létre egy igazított kódolót-dekódolót, amelyet ugyanaz a szál később újra felhasznál, a szál kilépésekor pedig felszabadítja. Beágyazott kölcsönzés esetén `CodecBusy`-t ad vissza. A nyers képkockák dekódolásához nem kell inicializálni a kódolót-dekódolót.
- Mágikus szám és nagy entrópiájú gyors szűrés: Automatikusan felismeri és közvetlenül bypass-olja az olyan már tömörített mágikus számokat, mint a JPEG, PNG, WebP, MP4, HEIC, GZIP és ZSTD; nagy bemeneteknél mintavételezéssel alkalmaz FearlessSIMD-alapú statisztikus eloszlást, és támogatja az inherited_high_entropy áttételt az ismételt vizsgálatok elkerülésére.
- Eredményesség és biztonsági korlátok: Amennyiben a tömörítési arány kevesebb, mint 3.125%, vagy a bemenet túl kicsi, automatikusan visszatér a Raw módra; szigorúan ellenőrzi a dekódolási felső határt és a dekódolási ablakot a dekódolási bombák megelőzésére.

## Használati példa

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec
    .decode_ref(enc.codec, &enc.payload, enc.raw_len, None)
    .unwrap();
  assert_eq!(dec, input);
}
```

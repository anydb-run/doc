# tier_codec

Višeslojna biblioteka za komprimiranje i dekomprimiranje namijenjena jednojezgrenom mehanizmu pohrane. Ovisno o karakteristikama ulaza i sloju pohrane odabire pohranu bez promjena, kompresiju LZ4 ili Zstd.

## Ključne značajke

- `LocalTierCodec` može se upotrebljavati samo u niti u kojoj je stvoren. `with_local_tier_codec` pri prvom posuđivanju na hrpi stvara poravnat kodek koji se zatim ponovno upotrebljava u istoj niti, a oslobađa se po završetku niti. Ugniježđeno posuđivanje vraća `CodecBusy`. Dekodiranje sirovih okvira ne zahtijeva inicijalizaciju kodeka.
- Potpisne oznake i brzi odabir visoke entropije: automatski prepoznaje već komprimirane potpisne oznake poput JPEG-a, PNG-a, WebP-a, MP4-a, HEIC-a, GZIP-a i ZSTD-a te ih izravno zaobilazi; za velike ulazne blokove uzorkuje statističku raspodjelu pomoću FearlessSIMD-a te podržava proziran prijenos inherited_high_entropy kako bi se izbjeglo ponovno ispitivanje.
- Korist i sigurnosne ograde: ako stopa kompresije nije barem približno 3,125 % ili je ulaz premalen, automatski se vraća na Raw; strogo se provjeravaju gornje granice dekompresije i prozor dekodiranja kako bi se spriječili napadi bombaške dekompresije.

## Primjer uporabe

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

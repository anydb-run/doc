# tier_codec

Ŝtupara komprim-dekomprim-biblioteko por unukerna stokmaŝino. Laŭ la eniraj ecoj kaj la stokŝtupo, ĝi elektas senŝanĝan konservadon, LZ4-komprimon aŭ Zstd-komprimon.

## Ĉefaj trajtoj

- `LocalTierCodec` povas esti uzata nur en la fadeno, kiu kreis ĝin. Kiam `with_local_tier_codec` unuafoje pruntedonas ĝin, ĝi kreas sur la stako alineitan kodilon; en la sama fadeno ĝi poste reuzas ĝin, kaj liberigas ĝin kiam la fadeno finiĝas. Nestita prunto redonas `CodecBusy`. Dekomprimado de krudaj kadroj ne bezonas inicialigi kodilon.
- Maginombroj kaj rapide preselekto de alta entropio: aŭtomate rekonas la jam komprimajn maginombrojn de JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD kaj aliaj formatoj kaj rekte ilin preterpasas; por grandaj enigaĵoj prelevas specimenojn per FearlessSIMD por statistika distribuo; subtenas la transdonon de inherited_high_entropy por eviti ripetajn esplorojn.
- Profito kaj sekurecaj gardrajloj: kiam la kompresproporcio estas malpli ol proksimume 3.125% aŭ la enigaĵo estas tro malgranda, aŭtomate revenas al Raw; strikte kontrolas la supran limon de dekompresado kaj la dekodan fenestron por preventi dekompres-bombojn.

## Ekzemplo de uzo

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

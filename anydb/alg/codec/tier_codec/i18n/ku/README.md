# tier_codec

Pirtûkxaneya kodkirin û vekodkirina kompresyona qatî ji bo motora depokirina yek-navokî. Li gorî taybetmendiyên têketinê û qata depokirinê, parastina wekî ku ye, kompresyona LZ4 an Zstd tê hilbijartin.

## Taybetmendiyên bingehîn

- `LocalTierCodec` tenê di têla ku wê diafirîne de dikare were bikaranîn. `with_local_tier_codec` di carê yekem de ku tê deynkirin, li ser heapê codecê hevahengkirî diafirîne, di heman têlê de ji bo carên paşîn tê dubare bikaranîn, û dema têl derdikeve tê berdan. Deynkirina navxweyî `CodecBusy` vedigerîne. Vekodkirina çarçoveyên orîjînal pêdivî bi destpêkirina codecê nîne.
- Nîşan û hilbijartina bilez a entropiya bilind: nîşanên pêşkomkirî yên wekî JPEG, PNG, WebP, MP4, HEIC, GZIP û ZSTD bi awayekî xweber têne naskirin û rasterast têne derbaskirin; ji bo parçeyên mezin ên têketinê belavbûna statîstîkî ya FearlessSIMD tê bikaranîn, û piştgirî dide derbaskirina inherited_high_entropy da ku lêkolîna dubare neyê kirin.
- Fejde û parastinên ewlehiyê: heke rêjeya kompresyonê ji nêzîkî 3.125% kêmtir be an têketin pir biçûk be, xweber vedigere Raw; sînorên herî bilind ên vekirinê û pencereya şîfrevekirinê bi tundî tên kontrolkirin da ku bombeyên vekirinê bên pêşîlêgirtin.

## Nîşandana bikaranînê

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

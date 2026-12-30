# tier_codec

තනි-හරය ගබඩා එන්ජිම සඳහා වන ස්තරගත සම්පීඩන-විකේතන පුස්තකාලයකි. ආදාන ලක්ෂණ සහ ගබඩා ස්තරය අනුව මුල් පිටපත ලෙස සුරැකීම, LZ4 හෝ Zstd සම්පීඩනය තෝරාගනී.

## මූලික ලක්ෂණ

- `LocalTierCodec` භාවිත කළ හැක්කේ එය නිර්මාණය කළ තන්තුව මත පමණි. `with_local_tier_codec` පළමු වරට ණයට ගන්නා විට ගොඩ තුළ පෙළගැස්වූ සංකේතක-විකේතකයක් නිර්මාණය කරයි; එම තන්තුවේ පසුව නැවත භාවිත කරන අතර, තන්තුව නික්මෙන විට මුදාහරියි. කැදලි ණය ගැනීම් `CodecBusy` ලෙස ආපසු ලබා දෙයි. අමු රාමු විකේතනය සඳහා සංකේතක-විකේතකය ආරම්භ කිරීම අවශ්‍ය නොවේ.
- Magic number සහ high-entropy quick screening: JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD යනාදි compression magic numbers automatic ලෙස හඳුනාගෙන direct bypass කරයි; භරික input සඳහා FearlessSIMD statistical distribution sampling භාවිතා කරයි; inherited_high_entropy pass-through සහාය කර duplicate probing වළක්වයි.
- Benefits සහ security guardrails: compression ratio ~3.125% ට අඩු නම් හෝ input ප්‍රමාණය ඉතා කුඩා නම් automatic ලෙස Raw වෙත fallback; decompression ceiling සහ decode window strict validate කර decompression bomb වළක්වයි.

## භාවිතා ප්‍රදර්ශනය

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

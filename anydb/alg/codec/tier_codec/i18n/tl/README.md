# tier_codec

Isang layered compression/decompression library para sa single-core storage engine. Pinipili nito ang walang pagbabago, LZ4, o Zstd compression batay sa mga katangian ng input at sa storage layer.

## Mga pangunahing feature

- Ang `LocalTierCodec` ay maaari lamang gamitin sa thread kung saan ito nilikha. Sa unang paghiram gamit ang `with_local_tier_codec`, lumilikha ito ng isang naka-align na codec sa heap; muling ginagamit ito sa mga susunod na paghiram sa parehong thread, at pinapakawalan ito kapag umalis na ang thread. Ang magkakapatong na paghiram ay nagbabalik ng `CodecBusy`. Hindi kailangan ng paunang pag-set up ng codec para sa pag-decode ng mga raw frame.
- Magic number at high-entropy quick screening: Awtomatikong kinikilala ang mga compressed magic number tulad ng JPEG, PNG, WebP, MP4, HEIC, GZIP, at ZSTD, at direktang binabypass; para sa malalaking input, kumukuha ng sample gamit ang FearlessSIMD statistical distribution, at sinusuportahan ang pagpapasa ng inherited_high_entropy upang maiwasan ang paulit-ulit na pagsusuri.
- Benepisyo at safety guard: Awtomatikong babalik sa Raw kung ang compression ratio ay wala pang humigit-kumulang 3.125% o kung masyadong maliit ang input; mahigpit na tinitiyak ang decompression limit at decoding window upang maiwasan ang decompression bomb.

## Halimbawa ng paggamit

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

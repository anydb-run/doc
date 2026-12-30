# tier_codec

Leabharlann leudachaidh is dhì-leudachaidh ìreichte airson einnsean stòraidh aon-chridhe gun ghlas, le bypass magic-number nan meadhanan, sgrùdadh luath entropy FearlessSIMD, dìon an aghaidh bhomaichean dì-leudachaidh agus leigeil seachad co-obrachail sliseanan-ama air an cumail a-steach.

## Prìomh fheartan

- Staid ath-chleachdaidh a-staigh a' chridhe: tha LocalTierCodec air a chomharrachadh gu soilleir mar nach urrainn a chur thar snàithleanan, agus bidh e a' cumail a' chlàr-hais compressaidh lz4_flex agus an codec mzstd glan-Rust airson ath-chle
- Sgrùdadh luath airson magic numbers agus entropy àrd: aithnighear magic numbers airson cruthan co-phacaidh (JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD) gu fèin-obrachail agus an seachnadh gu dìreach; airson clàra-mhòra, cleachd FearlessSIMD gus sgrùdadh staitistigeil a dhèanamh air an sgaoileadh, agus taic airson inherited_high_entropy a ghluasad gus sgrùdadh dùbailte a sheachnadh.
- Buannachdan agus sgrìonaidhean sàbhailteachd: ma tha an ìre co-phacaidh nas lugha na mu 3.125% no ma tha an t-ionadachadh ro bheag, tilleadh gu Raw gu fèin-obrachail; dearbhadh teann air crìochan an dì-phacaidh agus uinneag an dì-chòdachaidh gus bomaichean dì-phacaidh a chasg.
- Sgiobachadh buidhne co-obrachail: solair eadar-aghaidh asincronach buidhne Sans-I/O, agus brosnachadh fèin-obrachail co-rutain gus smachd a leigeil seachad a rèir buidseat ùine.
- Liosta sgaoilte nan seann chleachdaidhean: tha an seann lz4_frame fhathast air a chleachdadh gu neo-eisimeileach le worker/deploy, kv/format, sql/exec agus sql/trigger; thèid a ghluasad a-steach do tier_codec a rèir sgeulachd gach cuid agus an uair sin a sgaoileadh gu h-iomlan.

## Demo cleachdaidh

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec.decode(enc.codec, &enc.payload, enc.raw_len).unwrap();
  assert_eq!(dec, input);
}
```

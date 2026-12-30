# tier_codec

Maktaba ya uwekaji na utoleaji wa msongamano wa tabaka kwa injini ya hifadhi ya kiini kimoja. Kulingana na sifa za ingizo na tabaka la hifadhi, huchagua kuhifadhi kama ilivyo, au msongamano wa LZ4 au Zstd.

## Sifa kuu

- `LocalTierCodec` inaweza kutumika tu kwenye uti uliouitengeneza. Mara ya kwanza `with_local_tier_codec` inapokopa, huunda kwenye lundo msimbaji-na-mtenganuzi uliolinganishwa; uti huo huo huutumia tena baadaye, na huachiliwa uti unapotoka. Ukopaji wa ndani hurejesha `CodecBusy`. Utengano wa fremu mbichi hauhitaji kuanzisha msimbaji-na-mtenganuzi.
- Namba za utambulisho na uchaguzi wa haraka wa entropi ya juu: hutambua kiotomatiki namba za utambulisho za faili zilizokodishwa tayari kama JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD na kuzipita moja kwa moja, kwa ingizo kubwa hutumia sampuli za usambazaji wa takwimu wa FearlessSIMD, na huunga mkono kutuma inherited_high_entropy ili kuepuka utafutaji mara kwa mara.
- Manufaa na kinga za usalama: kiwango cha ukodishaji kikiwa chini ya takriban 3.125% au ingizo likiwa dogo mno, hudumuza kiotomatiki hadi Raw; hukagua kwa ukikuu kikomo cha juu cha kufungua na dirisha la ukodishaji-duburu ili kuzuia mabomu ya kufungua.

## Onyesho la matumizi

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

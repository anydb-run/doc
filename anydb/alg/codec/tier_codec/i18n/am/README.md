# tier_codec

ለአንድ-ኮር የማከማቻ ኢንጂን የተዘጋጀ የብዙ-ንብርብር የማጠቃለያና ማጥለቂያ ላይብረሪ። በመግቢያ ባህሪያትና በማከማቻ ንብርብር መሠረት ሳታለቀ ማስቀመጥ፣ LZ4 ወይም Zstd ማጠቃለያን ይመርጣል።

## ዋና ባህሪያት

- `LocalTierCodec` በዚሁ ትሬድ ላይ ብቻ ሊጠቀምባቸው ይችላል። `with_local_tier_codec` ለመጀመሪያ ጊዜ ሲያግኝ፣ በሂፕ ላይ ተስተካክሎ የተዘጋጀ የማጠቃለያና ማጥለቂያ መሣሪያን ይፈጥራል፤ በዚያው ትሬድ ውስጥ በኋላ ደጋግሞ ይጠቀምበታል፣ ትሬዱ ሲወጣም ያስወግደዋል። የተወሳሰበ ማግኘት `CodecBusy`ን ይመልሳል። የመነሻ ፍሬምን ለማጥለቅ የማጠቃለያና ማጥለቂያ መሣሪያን መጀመር አያስፈልግም።
- የማጂክ-ነርና ከፍተኛ ኢንትሮፒ ፈጣን ማጣሪያ፦ JPEG፣ PNG፣ WebP፣ MP4፣ HEIC፣ GZIP፣ ZSTD ወዘተ የተቀበሉ ማጂክ-ነሮችን በራሱ በመለየት በቀጥታ ያሸግራል፤ ለትላልቅ የእታወቅ ክፍሎች ደግሞ FearlessSIMDን በመጠቀም የመደበኛነት ስርጭትን ይመረምራል፤ ደጋግሞ ምርመራን ለመከላከል inherited_high_entropyን በ�
- ጥቅምና የአክቶ መጠበቂያ፡ የመጠቀም ልዩነት ከ 3.125% በታች ከሆነ ወይም መግባቱ በጣም ትንሽ ከሆነ ወደ Raw በራስ-ራስ ይመለሳል፤ የመፍጠን ላይኮቹንና የመፍታት መስኮቶችን በጥብቅ በማረጋገጥ የመፍጠን ባንባ ይከላከላል።

## ጥቅም ምሳሌ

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

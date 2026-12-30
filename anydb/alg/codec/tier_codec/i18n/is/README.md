# tier_codec

Lagað þjöppunar- og afþjöppunarsafn fyrir einkjarna geymsluvélar. Byggt á inntakseinkennum og geymslulagi velur það óbreytta vistun, LZ4- eða Zstd-þjöppun.

## Aðaleiginleikar

- Það má aðeins nota `LocalTierCodec` á þeim þræði sem stofnaði það. Þegar `with_local_tier_codec` er fengið að láni í fyrsta sinn býr það til samstilltan kóðara á hrúgunni, endurnýtir hann síðan á sama þræði og losar hann þegar þráðurinn hættir. Innbyggt lán skilar `CodecBusy`. Það þarf ekki að frumstilla kóðara til að afkóða upprunaleg ramma.
- Markauð- og háentropíuhraðsíun: Greinir sjálfkrafa þjöppuð markauð (JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD o.s.frv.) og leiðir beint um þau; tekur úrtak með FearlessSIMD-tölfræðidreifingum fyrir stórar inntakur og styður miðlun inherited_high_entropy til að forðast endurteknar athuganir.
- Ávinningur og öryggisviðmið: Ef þjöppunarbótin er undir u.þ. 3,125% eða inntakan of lítil, er sjálfkrafa farið aftur í Raw; strangur skrefgátur á afkóðunarmörkum og afkóðunarglugga koma í veg fyrir afkóðunarbombur.

## Notkunardæmi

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

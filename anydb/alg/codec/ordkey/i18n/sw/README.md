# ordkey

Maktaba ya uwekaji kwenye msimbo wa ufunguo wa tupeli yenye mpangilio unaohifadhiwa na uwiano wa kipekee, ili ya injini za uhifadhi, tabaka la fahirisi na metadeta ya vitu; inategemea `no_std` na Rust salama kabisa, huku ikitumia [fearless_simd](https://crates.io/crates/fearless_simd) kuongeza kasi ya ukaguzi wa baiti sifuri na kugeuza biti.

Inatimiza sifa ya uwekaji kwenye mfumo mmoja (injektiviti), kutokuwa na kiambishi cha awali (prefix-freeness) na uhusiano wa kimuundo unaoendeleza mpangilio kwa usahihi (isomorphism ya mpangilio); muunganisho wowote wa tupeli unaweza kufasiriwa kwa njia ya kipekee na ya kurudishwa, bila kutumia alama za kugawanya za makisio wala ukadiriaji wa kukata.

## Sifa

- Uwekaji kwenye mfumo wa mpangilio kamili wa thamani zenye upana thabiti: inahusisha nambari kamili zisizo na ishara, nambari kamili zenye ishara zilizogeuzwa bit ya ishara, nambari za nukta-sababu za IEEE-754 zenye mpangilio kamili na thamani za kibooli; pia inategemea toleo la mpangilio uliopungua kwa kugeuza biti kwa ukali
- Uwekaji kwenye msimbo wa baiti zenye urefu unaobadilika usiotoi mageuzi ya sifuri: katika mpangilio unaokua, `0x00` hugeuzwa kuwa `0x00 0xFF` na kumalizwa kwa `0x00 0x00`; ingizo la kawaida lisilo na baiti sifuri huongeza gharama ya baiti 2 tu, huku katika mpangilio unaopungua likitoa kamilisho cha biti kilicholingana kabisa
- Kikomo cha juu cha kiambishi cha usahihi: `prefix_end` na `bytes_prefix_bounds` huhesabu kikomo cha juu kidogo kabisa kisichokutana; ingizo lenye `0xFF` zote hurejesha `None` waziwazi, ili kuepuka kuzunguka kimya
- Ufasiri ulio na kanuni thabiti: `KeyCursor` na kifasiri cha baiti hukataa ukataji, mageuzi yasiyowezekana, thamani za kibooli zisizowezekana na baiti zilizobaki mwishoni
- Utekelezaji usiotumia `unsafe` kabisa, unaoendesheka katika mazingira ya `no_std` pamoja na `alloc`

## Onyesho la matumizi

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Uwekaji kwenye msimbo wa tupeli ya toleo la kitu kilichoungan
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // Kokotoa ukingo sahihi nusu-iliyofunguliwa wa awali, kushikilia kuruka na kukagua kwa kujikusanya kwa kigurusho.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## Maelezo ya Kiingizio

- `KeyEncoder`: kichamanyo cha tupple kichaini, kinachoshikilia toleo la mpangilio wa kutoka chini hadi juu na kutoka juu hadi chini kwa aina msingi, uandikaji wa mnyororo wa baiti uliomalizika na awali isiyomalizika
- `KeySink`: ufano wa matokeo ya kichamanyo, utekelezaji chaguo-msingi `Vec<u8>`
- `KeyCursor`: kifichua cha mpangilio bila nukuu, `finish` inahakiki kwa makini kwamba hakuna baiti zilizobaki mwishoni
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: vifungo vya pekee vya uchamanyaji na ufichuaji wa sehemu za baiti
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: vifungo vya mpaka juu sahihi wa awali nusu-iliyofunguliwa, kuongeza mahali pale, mfuasi wa moja kwa moja na ukokotoaji wa ukingo
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: vifungo vya uchamanyaji na ufichuaji vya safu ya stack yenye urefu uliowekwa bila mpangilio wa nafasi
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: vifungo vya msaidizi vya ukaguzi wa baiti kwa vekta na kugeuzia kwa biti
- `Error`: orodha ya makosa ya uchamanyaji na ufichuaji, inayotekeleza `Display` na `core::error::Error`

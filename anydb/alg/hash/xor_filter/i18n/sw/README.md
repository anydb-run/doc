# xor_filter

Kichujio sanifu cha Binary Fuse, kinachotumika katika tabaka la uchujaji wa sehemu za SST za LSM.

Wakati wa kuandika, vifungo vinahashwa hadi `u64` kujenga jedwali; kusoma linajibu tu "hilo halipo" au "linaweza kuwepo", bila makosa ya kutofautisha. Idhamu ya biti 8 kwa vifungo milioni 1 ni takriban 9 bits/kifungo, kiwango cha maonyesho ya uwongo takriban 0.4%, na tathmini ya kumbukumbu mara 3 kwa kila utafuta.

Haitegemei `std`, inatumia `alloc` pekee. Kichujio hakiielezi wenyewe: kielelezo, idadi ya vifungo, na kambi ya idhamu ndiyo maelezo yote; nambari ya ujasiri, kichwa, mpangilio wa baiti na ukaguzi wa jumla hushughulikiwa na nafasi ya ukurasa wa SST ya nje. Mwasilishi anaweza kuboruta idhamu kwenye sehemu za kumbukumbu bila kuhitaji kufungua kichujio kote.

## Kasi

Vifungo milioni 1, michunguzo 100,000, Apple M2 Max, uundaji wa toleo rasmi. Jedwali la kasi linatumia kasi ya matokeo, kipimo ni operesheni milioni kwa sekunde, kubwa zaidi ni bora zaidi; jedwali la kumbukumbu bado ni ndogo zaidi ni bora zaidi. Njia ya pre-hash hupokea `u64` iliyotayari kukokotwa na tabaka la juu, njia ya ihash key inaanza kukokotoa hash kutoka kifungo asilia.

<!-- BENCH:BEGIN -->

![Mlinganisho wa Kasi](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Uteuzi | Kukokota M keys/s | Kufanana M query/s | Kutofanana M query/s |
| --- | ---: | ---: | ---: |
| xor_filter (hasa ya awali) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ufunguo wa ihash) | 27.12 | 474.63 | 474.41 |
| xor_filter (mwonekano wa akiba) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Uteuzi | bits/kifungo | Kiwango cha maonyesho ya uwongo | Kumbukumbu |
| --- | ---: | ---: | ---: |
| xor_filter (hasa ya awali) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Kulinganisha kuongezewa kwa kasi kwa vekta katika majukwaa mbalimbali

Kwa kupima moja kwa moja kwenye Apple M2 Max kwa kutumia `cargo +nightly bench -p xor_filter --bench simd` (ufunguo 262144, uchunguzi mara 100000, matokeo ya njia zote za vekta na za skalari yalikuwa sawa kabisa):

- `FastLocalBloom` ilipokamilika: skalari 197.35 M uchunguzi/s, vekta 368.69 M uchunguzi/s, vikundi 405.07 M uchunguzi/s
- `FastLocalBloom` iliposhindwa kukamilika: skalari 72.76 M uchunguzi/s, vekta 379.43 M uchunguzi/s, vikundi 429.46 M uchunguzi/s
- `Ribbon` ya biti 7 ilipokamilika: skalari 22.09 M uchunguzi/s, vekta 93.79 M uchunguzi/s, vikundi 110.89 M uchunguzi/s
- `Ribbon` ya biti 7 iliposhindwa kukamilika: skalari 22.57 M uchunguzi/s, vekta 93.92 M uchunguzi/s, vikundi 112.53 M uchunguzi/s
- `Ribbon` ya biti 8 ilipokamilika: skalari 26.56 M uchunguzi/s, vekta 175.78 M uchunguzi/s, vikundi 247.82 M uchunguzi/s
- `Ribbon` ya biti 8 iliposhindwa kukamilika: skalari 26.70 M uchunguzi/s, vekta 175.50 M uchunguzi/s, vikundi 253.93 M uchunguzi/s
- `Bf8` kwa uchunguzi wa vikundi: ilipokamilika 1046.87 M uchunguzi/s, iliposhindwa kukamilika 982.24 M uchunguzi/s

"Pre-hash" inamaanisha ingizo tayari ni `u64` ya `ihash::hash64`, kichujio hufanya mzunguko wa biti mara moja kulingana na seed, haikokotoi tena hash kamili. Ulinganisha na `xorf`, `xorfilter-rs`, angalia mstari huu, wote watatu wanapima kichujio pekee. "ihash key" inaongeza gharama ya hash ya kila kifungo, inawakilisha muda kamili kutoka kamba za kifungo asilia hadi kuingia kwenye kichujio.

Njia ya utafuta kila kifungo ina tathmini ya idhamu mara 3, XOR mara 3, ulinganisho mmoja, bila mabadiliko. Utazamaji wa kundi wa njia 4 husanya kusoma 12 kwa mpangilio wa kugusanyika, sehemu ndogo katika L1 ni sauri takriban 10% kuliko utafuta wa mfululuo.

Wakati wa kukokota, kambi ya idhamu huandikishwa kwa sifuri, nafasi zisizogawanywa zinabaki 0, hupunguza kujaza kambi nzima mara moja. Jaribio la kushindwa kwa kukokota hupita mara 1000, kila mara kurejesha kambi ya hesabu, alama ya upakaji wa nafasi na kambi ya idhamu pekee, hujigawa upya.

Wakati wa kukokota sehemu, vifungo 4K ni takriban 11 bits/kifungo, vifungo 32K takriban 9.75 bits/kifungo, vifungo 64K takriban 9.5 bits/kifungo, vifungo 1M takriban 9.0 bits/kifungo; kasi ya utafuta kutoka 4K hadi 64K haibadiliki sana. Uhifadhi wa mstari unaweza kuchukua vifungo 64K; wakati wa kuhifadhi kwa nafasi 4 KiB chukua vifungo 32K, dirisha la kupima 3 KiB linafika nafasi hadi 2, 64K daima hufika nafasi 2.

Ulinganisho ni [xorf 0.13](https://crates.io/crates/xorf) na [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 na `xorfilter-rs` hutumia jina moja la kutoka, `fusefilter` 0.1.0 haiwezi kukusanywa kwenye nightly ya sasa, zote mbili hazijawekwa kwenye viwango vya kufanya kazi.

`./bench.sh` itaendesha Criterion, kusoma `target/criterion`, kutengeneza SVG na kubadilisha jedwali na picha zilizopo hapo juu. Ikishindwa kupakia, hushikilia faili `i18n/zh/bench.svg` la ndani.

## Matumizi

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

Kifungo kimoja lazima kutumia kazi ya kukokotoa hash moja wakati wa kuandika na utafuta. Kikosi cha vifungo daima hutumia `ihash::hash64`. Ikiwa tabaka la juu limetayari kukokotoa hash hii, tumia kikosi cha pre-hash kuchukua upya, kuepuka kukokotoa hash ya pili.

## Vikosi

### Kukokota

- `Bf8::from_keys(&keys)`: inapokea vifungo asilia, ndani hutumia `ihash::hash64` kukokotoa hash, kupanga, na kuondoa mara kwa mara.
- `Bf8::try_from_hashes(&hash_li)`: inapokea hash za mpangilio wowote, ndani inapanga na kuondoa mara kwa mara, inafaa kwa hali ambapo tabaka la juu tayari limetayari hash.
- `Bf8::from_sorted_hashes(&hashes)`: inahitaji kuongezeka kwa uasiri, hupunguza kupanga na kukopea, inafaa kwa hash zilizopangwa tayari katika awamu ya kukokota SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: inarejesha kichujio chenye haki kutoka kielelezo na idhamu za mtawala. Mtawala lazima angalie crc32 ya nje na urefu kwanza.
- `Scratch::with_capacity(key_n)` inahifadhi nafasi ya kutumika tena. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` hutumia upya nafasi moja na ile ya kutumika tena, kizuia kugawa kambi ya peeling kwa kila sehemu. Nafasi ya kutumika tena haiwaziandikishwi kwa mfululuo, kambi ya kukokota pekee takriban 26 B/kifungo, na buharia ya hash takriban 34 B/kifungo.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (au `with_key_count_and_bits`): jengaji wa kichujio cha Bloom cha vikundi vilivyoandaliwa kwa baiti 64, ulioundwa kwa ajili ya ujenzi wa mpangilio mmoja wa mtiririko; `push_hash` huweka biti moja kwa moja bila kuhifadhi orodha kamili ya hashi, `finish()` hurudisha `None` ikiwa hakuna ingizo, na `byte_len_for_keys` inaweza kutumiwa kukadiria mapema idadi ya baiti za kutengeneza.

### Utazamaji

- `contains(hash)`: inatafuta `u64` iliyotayari kukokotwa hash, haitakokotoa hash tena.
- `contains_key(key)`: inatafuta kifungo asilia, ndani hutumia `ihash::hash64` kukokotoa hash.
- `contains_keys(keys, out)`: inatafuta kwa kundi vifungo asilia, kila kifungo hukokotwa hash mara moja tu, njia 4 zikigusanyika.
- `contains_batch(hashes, out)`: inatafuta kwa kundi vyanzo vya pre-hash, matokeo yandikishwa kwenye `out`.
- `contains_batch_vec(hashes)`: inatafuta kwa kundi vyanzo vya pre-hash, inarudisha `Vec<bool>` iliyogawanywa upya.

Kikosi cha kundi kinashughulikia tu sehemu ya mwanzo ya kawaida ya `keys` na `out`, vinyegezo vinavyozidi vinabaki kama walivyo.

### Kuboruta na Kujenga Tena

- `as_ref()`: kuboruta kichujio bila kukopea.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: inarejesha mtazamo kutoka kielelezo na kipande cha idhamu kwenye kumbukumbu ya muda, inahakiki muundo na urefu pekee.
- `Filter::from_parts` inapokea `Vec`, `Ref::from_parts` inapokea kipande; ya kwanza inamiliki idhamu, ya pili inaboruta.
- `desc()` inarudisha `Desc`, `fingerprint_li()` inarudisha kambi ya idhamu asilia.

`Bf8`, `Bf16`, `Bf32`, `Bf64` ni majina mengine ya urefu wa idhamu nne. Kwa sasa hutumia `Bf8`; ikiwa unahitaji kiwango cha maonyesho ya uwongo cha chini zaidi tumia `Bf16`, takriban 18 bits/kifungo, kiwango cha maonyesho ya uwongo takriban 0.0015%.

### Kupima kwa Nafasi

Kambi ya idhamu ya SST inaweza kuhifadhiwa kwenye nafasi tupu 4 KiB zisizo mstari. Katika hali hii, hutengenezi `Ref`, tumia `Desc` moja kwa moja kupima:

- `Desc::probe::<T>(hash)` inarudisha `Probe { fingerprint, index_li }`, namba tatu zinakuwa kwenye sehemu tatu zilizofanana, dirisha ni `3 * seg_len`.
- Tabaka la uhifadhi linatumia `index * size_of::<T>()` kubadilisha kuwa nafasi ya baiti, kisha kugawa kwa `slot_bytes` kupata namba ya nafasi na nafasi ndani ya nafasi, hupakia nafasi zinazolingana na dirisha pekee (32K kwa kawaida 1 hadi 2, 64K hadi 3), baada ya kukagua crc ya nafasi, inasoma idhamu tatu na kuzikokotoa XOR.
- `Desc::fingerprint_len()` inarudisha jumla ya idhamu, inatumika kukagua eneo la ufikivu wa nafasi.

Kwa Bf8, sehemu ya vifungo 32K ina `seg_len` 1024, dirisha 3 KiB, hufika nafasi hadi 2 za 4 KiB; sehemu ya vifungo 64K dirisha 6 KiB, daima hufika nafasi 2 (Bf16 dirisha 12 KiB, hufika nafasi 3).

### Taarifa za Ziada

- `len()`: idadi ya hash zilizowekwa.
- `is_empty()`: kichujio ni tupu au la.
- `bits_per_key()`: idadi ya biti za idhamu zinazotumiwa kwa kila kifungo.
- `bytes()`: idadi ya baiti za kambi ya idhamu, isiyojumuisha kichwa na ukaguzi wa jumla wa nje.

## Muundo Uliopo Nje

Kichujio hakandiki kichwa, wala hakandiki nambari ya ujasiri. Nafasi ya ukurasa wa SST ya nje inashughulikia aina, namba ya sehemu, urefu na crc32, kwa hivyo idhamu moja inaweza kuwekwa kwenye ukurasa wa SST, kumbukumbu ya muda au mmap, haitajihitaji kufungua tena.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: idadi ya hash zilizowekwa
- Kambi ya idhamu: elementi `seg_count_len + 2 * seg_len`, urefu wa biti 8, 16, 32 au 64
- Mpangilio wa baiti na uukweli: hushughulikiwa na tabaka la nje, kuandika na kusoma lazima viwe sawa

Urefu wa kambi ya idhamu unamuliwa na kielelezo. `seg_len` ni nguvu ya 2 isizo chini ya 4, kikubwa 1048576; `seg_count_len` ni mara namba kamili ya `seg_len`.

Kichujio tupu `n` ni 0, kambi ya idhamu ni tupu, bado inaweza kutafutishwa.

## Kushindwa kwa Kukokota na Kuvunja

Kukokota kwa Binary Fuse kinaweza kushindwa kwa vyanzo vikali, kinarudisha `Error::BuildFailed`, hautawahi panic. Ikiwa kukokota sehemu kimeshindwa, gawanya sehemu katika nusu mbili na kujenga upya; ikiwa bado imeshindwa, sehemu hiyo haitengyi kichujio, njia ya kusoma inatafuta kurasa za data moja kwa moja. Haimpukii hadi Bloom.

Unyotoshaji wa maudhui ya idhamu hauwezi kugunduliwa kwa kukagua muundo. Mwasilishi lazima akwae crc32 ya nje kwanza, kisha aite `Ref::from_parts`; kutorudisha ukaguzi kunaweza kuona kifungo kinachopo kama kisioko. Kutokuwa na ukarabani wa muundo hurudisha `Error::InvalidLayout` au `Error::LengthMismatch`.

Utekelezaji hutegemea [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) na [ihash](https://crates.io/crates/ihash), ambazo zote zinaweza kutumiwa katika `no_std`. Kipengele cha `std` kinapowashwa, `FastLocalBloom`, `FastBloom` na `Ribbon` huwezesha moja kwa moja kuongezewa kwa kasi kwa vekta katika majukwaa mbalimbali kupitia `fearless_simd`; kikiwa hakijawashwa, zinarejea kwenye utekelezaji wa skalari.

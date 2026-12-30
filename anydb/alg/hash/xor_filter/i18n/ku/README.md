# xor_filter

Fîltreya Binary Fuse ya statîk, ji bo qata fîltera parçeyên SST yên LSM.

Di dema nivîsînê de, key'ên bi `u64` hash dikin da ku tablo ava bikin; xwendin tenê bersivê dide: "erê tune ye" an "dibe heye", negatîfê neheq tune ye. Fingerprint 8-bit ji bo 1 mîyon key nêzîkî 9 bits/key e, rêjeya lêka erênî nêzîkî 0.4% e, 3 dîtinên bîranînê di her pirsê de.

Ne girêdayî `std` e, tenê `alloc` bikartîne. Fîltre xwe-rahîna xwe nade: descryptor, hejmara key'ê, rêzika fingerprint hemû nêrîna wê ye; hejmara jado, serêsa, rêza baytan û kontrol-komê ji hêla bargehê SST ya derve tê berpirsîdar kirin. Alîyê xwendinê dikare rasterast fingerprint ji blokên cache bixebitîne, bêyî ku hemû fîltre kod bike.

## Karbidesti

1 mîyon key, 100 hezar pirs, Apple M2 Max, çêkirina release. Tabloya lezgîn bi lezgînî tê diyarkirin, yekeye ji mîyon operasyonê di çirke de, zêdetir baştir e; tabloya bîranînê kêm baştir e. Rêya pê-hash `u64` dide ku alîyê jorhîn jixwe hesibandiye, rêya ihash key ji keya xav dest pê dike.

<!-- BENCH:BEGIN -->

![Berawirdkirina karbidesti](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Rêbaza çêkirinê | Çêkirin M key/s | Lêk M pirs/s | Nê lêk M pirs/s |
| --- | ---: | ---: | ---: |
| xor_filter（pêş-hash） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（dîmena cache） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Rêbaza çêkirinê | bits/key | Rêjeya lêka erênî | Bîranîn |
| --- | ---: | ---: | ---: |
| xor_filter（pêş-hash） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Berawindana lezvekirina vektorî ya çend-platformî

Bi `cargo +nightly bench -p xor_filter --bench simd` li ser Apple M2 Max hat pîvandin (262144 mifte, 100 hezar pirsîn; encamên hemû rêyên vektorî û skaler bi temamî yek in):

- `FastLocalBloom` lihevhatin: skaler 197.35 M query/s, vektorî 368.69 M query/s, komî 405.07 M query/s
- `FastLocalBloom` ne-lihevhatin: skaler 72.76 M query/s, vektorî 379.43 M query/s, komî 429.46 M query/s
- `Ribbon` 7 bit lihevhatin: skaler 22.09 M query/s, vektorî 93.79 M query/s, komî 110.89 M query/s
- `Ribbon` 7 bit ne-lihevhatin: skaler 22.57 M query/s, vektorî 93.92 M query/s, komî 112.53 M query/s
- `Ribbon` 8 bit lihevhatin: skaler 26.56 M query/s, vektorî 175.78 M query/s, komî 247.82 M query/s
- `Ribbon` 8 bit ne-lihevhatin: skaler 26.70 M query/s, vektorî 175.50 M query/s, komî 253.93 M query/s
- `Bf8` lêkolîna komî: lihevhatin 1046.87 M query/s, ne-lihevhatin 982.24 M query/s

"Pê-hash" tê wê wateyê ku nûner jixwe `u64` ya `ihash::hash64` e, fîltre tenê careke guhertina bitan li gorî seed dike, hashê temam nayê hesibandin. Dema li hember `xorf` û `xorfilter-rs` berawirdkirin, ev rê dîtine, sêyan hemû tenê fîlterê xwe test dikin. "ihash key" lêhaçîna hasha her keyê dihêle, nûner ji bayta xav a keyê bigihîje fîltre ye ji berê heta dawî.

Rêya pirsan di her keyê de 3 lêxwindina fingerprintê, 3 XOR, careke berawirdkirinê, şax tune ye. Pirsê koma 4 rêyê 12 dîtinên têr-têrkirî dike, parçeyên biçûk di L1 de ji pirsên yek-bi-yek nêzîkî 10% zûtir in.

Di dema çêkirinê de, rêzika fingerprintê bi sifir dest pê dike, slotên nehatine belavkirin 0 dimînin, careke temamkirina hemû rêzîkê tê qetandin. Heke çêkirin bête şikestin, herî zêde 1000 caran hewl dayîn, her car tenê rêzika hejmartinê, nîşana bikaranîna slot û rêzika fingerprintê tê nû kirin, nû belavkirin nayê kirin.

Di dema çêkirina parçeyê de, 4K key nêzîkî 11 bits/key e, 32K key nêzîkî 9.75 bits/key e, 64K key nêzîkî 9.5 bits/key e, 1M key nêzîkî 9.0 bits/key e; lezgîna pirsan ji 4K heta 64K bi qasî nayê guhertin. Rêzîna wekhevî dikare 64K key bigire; dema bi slotên 4 KiB tê xistandin, 32K key tê bigirin, pencereya lêgerînê 3 KiB herî zêde 2 slotan derbas dike, 64K her dem 2 slotan derbas dike.

Berawirdkirin bi [xorf 0.13](https://crates.io/crates/xorf) û [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 û `xorfilter-rs` heman navê karta bikar tînin, `fusefilter` 0.1.0 li nightly ya niha nayê derxistin, her du li berawirdkirina xweber nayên têkirin.

`./bench.sh` Criterion dixebitîne, `target/criterion` dixwîne, SVG çêdike û tablo û wêneya jorîn diguherîne. Heke barkirin bête şikestin, peyva li cih a `i18n/zh/bench.svg` tê qediya.

## Bikaranîn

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

Heman key di dema nivîsînê û pirsan de divê heman fonsksiyona hash bikar bîne. Rêya keyê sabît `ihash::hash64` bikar tîne. Heke alîyê jorhîn jixwe vê hashê kiribe, rêya pê-hash tê bikar anîn, ji bo ku careke duyemîn a hashê neyê kirin.

## Rêya xebatê

### Çêkirin

- `Bf8::from_keys(&keys)`: keyên xav qebûl dike, bi hundir `ihash::hash64` hash, rêz û dubare-çêkirin dike.
- `Bf8::try_from_hashes(&hash_li)`: hash bi her rêzê qebûl dike, bi hundir rêz û dubare-çêkirin dike, ji bo rewşa ku alîyê jorhîn jixwe hashê kiribe guncav e.
- `Bf8::from_sorted_hashes(&hashes)`: zêdebûna qatî hewaz dike, rêz û kopyakirinê qet dike, ji bo hash'ên di qonaxa çêkirina SST de jixwe rêzkirî guncav e.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: fîlterê mijûl ji descryptor û fingerprint'ê ku bixwenderê darê ve dubare avakirîn. Bixwender divê berê kontrol-komê crc32 ya derve û dirêjahiyê kontrol bike.
- `Scratch::with_capacity(key_n)` bîranîna demkî ya dubare-xebatxoz cihê dest pê dike. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` heman bîranîna demkî bikar tînin, ji bo ku li her parçeyê carek din rêzika peelingê neyê belavkirin. Bîranîna demkî nayê rêzkirin, rêzika çêkirinê bi tena xwe nêzîkî 26 B/key e, bi buffera hashê nêzîkî 34 B/key e.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (an jî `with_key_count_and_bits`): avakerê fîltreya Bloomê ya blokî û bi 64 bytean hevrêz, ji bo avakirina herikbar a yekderbasî; bi `push_hash` rasterast bitan datîne û rêzika tam a hashan nayê depokirin, `finish()` dema têketin vala be `None` vedigerîne, û dikare bi `byte_len_for_keys` hejmara byteyan a veqetandî ji berê ve texmîn bike.

### Pirs

- `contains(hash)`: pirsê `u64` ya jixwe hashkirî, careke duyemîn nayê hashkirin.
- `contains_key(key)`: pirsê keya xav, bi hundir `ihash::hash64` hash dike.
- `contains_keys(keys, out)`: pirsê koma keyên xav, her key carekê hash dike, 4-rêya têr-têrkirin.
- `contains_batch(hashes, out)`: pirsê koma qîmetên pê-hash, encam di `out` de tê nivîsîn.
- `contains_batch_vec(hashes)`: pirsê koma qîmetên pê-hash, `Vec<bool>` nû tê vegerandin.

Rêyên koma tenê pêşkeva hevbeş a `keys` û `out` digihîjin, nûnerên zêde li cih dimînin.

### Xebitandin û Dubare-avakirin

- `as_ref()`: fîlterê bê kopya dixebitîne.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: dîtina xebitandî ji descryptor û tomarkirina fingerprintê di blokên cache de dubare avakirîn, tenê nêrîna rêxistina û dirêjahiyê kontrol dike.
- `Filter::from_parts` `Vec` qebûl dike, `Ref::from_parts` tomarkirin qebûl dike; yekem fingerprint mijûl e, duyemîn dixebitîne.
- `desc()` `Desc` vedigere, `fingerprint_li()` rêzika xav a fingerprint vedigere.

`Bf8`, `Bf16`, `Bf32`, `Bf64` navgohên çar berfirehiya fingerprint in. Bi mûqê `Bf8` tê bikar anîn; heke lêka erênî ya kêmtir hewaz be, `Bf16` bikar bîne, nêzîkî 18 bits/key, rêjeya lêka erênî nêzîkî 0.0015% e.

### Lêgerîna bi slotan

Rêzika fingerprintê SST dikare di slotên 4 KiB yên ne-wekhev de were xistandin. Dema wiha `Ref` nayê avakirin, rasterast bi `Desc` lêgerîn tê kirin:

- `Desc::probe::<T>(hash)` `Probe { fingerprint, index_li }` vedigere, sê nîşan li ser sê beşên wekhev dike, pencere `3 * seg_len` e.
- Qata xistandinê bi `index * size_of::<T>()` bayta guherandin dike, dûv re dabeşî `slot_bytes` dike da ku hejmara slot û lûgava nav slotê bigire, tenê slotên pencereyê digihîjin (32K bi gelemperî 1 heta 2, 64K herî zêde 3), crc ya slotê kontrol dike dûv re sê fingerprint dibere û XOR dike.
- `Desc::fingerprint_len()` hejmara giştî ya fingerprint vedigere, ji bo kontrola rêjeya gihîştina slotan tê bikar anîn.

Bi Bf8, parçeya 32K key `seg_len` 1024 e, pencere 3 KiB e, herî zêde 2 slotên 4 KiB derbas dike; parçeya 64K key pencere 6 KiB e, her dem 2 slotan derbas dike (Bf16 pencere 12 KiB e, 3 slotan derbas dike).

### Agahiyên meta

- `len()`: hejmara hashên hatine têketin.
- `is_empty()`: ka fîltre vala ye an na.
- `bits_per_key()`: bitên fingerprintê li ser her keyê.
- `bytes()`: hejmara baytên rêzika fingerprint, serêsa derve û kontrol-komê nayê hesibandin.

## Formatê derve

Fîltre serêsa nayê nivîsîn, hejmara jado jî nayê nivîsîn. Bargehê SST ya derve kind, hejmara parçeyê, dirêjahî û crc32 berpirsî dar e, ji ber vê yekê heman fingerprint dikare di bargehê SST, cache an mmap de were xistandin, carek din kodkirin hewaz nake.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: hejmara hashên hatine têketin
- Rêzika fingerprint: `seg_count_len + 2 * seg_len` nûner, berfirehî 8, 16, 32 an 64 bit
- Rêza baytan û temamî: ji hêla derve ve tê diyar kirin, nivîsîn û xwendin divê wekhev bin

Dirêjahiya rêzika fingerprint bi descryptor ve bêkêmasî tê diyarkirin. `seg_len` hêza 2 ye ya ne ji 4 biçûktir, herî mezin 1048576; `seg_count_len` multiple ya `seg_len` e.

Fîltreya vala `n` 0 e, rêzika fingerprintê vala ye, hîn jî pirs dikare were kirin.

## Şikestina çêkirinê û xirabûn

Çêkirina Binary Fuse di bin nûnerên pir xav de dibe ku bête şikestin, `Error::BuildFailed` vedigere, panic nayê kirin. Dema parçeya çêkirinê bête şikestin, parçe bi nîvî tê veavakirin; heke dîsa bête şikestin, fîltre ji bo vê parçeyê nayê çêkirin, rêya xwendinê rasterast li bargehên daneyan lê dike. Vegerîna Bloom nayê kirin.

Xirabûna nêrîna fingerprint bi kontrola nêrîna nayê dîtin. Alîyê xwendinê divê berê crc32 ya derve kontrol bike, dûv re `Ref::from_parts` bixe kar; guhertina kontrolê dikare keyên heya wek tune bigire. Ne-hevparbûna nêrîna `Error::InvalidLayout` an `Error::LengthMismatch` vedigere.

Pêkhatina bi [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) û [ihash](https://crates.io/crates/ihash) girêdayî ye; hemû ji bo `no_std` guncaw in. Dema taybetmendiya `std` were çalak kirin, `FastLocalBloom`, `FastBloom` û `Ribbon` bi rêya `fearless_simd` xweber lezvekirina vektorî ya çend-platformî çalak dikin; dema neyê çalak kirin, vedigerin pêkhatina skaler.

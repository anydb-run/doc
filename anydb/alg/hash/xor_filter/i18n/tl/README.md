# xor_filter

Statikong Binary Fuse filter, ginagamit sa SST partition filtering layer ng LSM.

Sa pag-write, ihahash ang mga key sa `u64` upang bumuo ng table; ang pagbabasa ay sagot lamang na "diyak na wala" o "maaring nandoon," walang false negative. Ang 8-bit fingerprint sa 1,000,000 key ay humigit-kumulang 9 bits/key, false positive rate humigit-kumulang 0.4%, bawat query ay may 3 memory access.

Hindi nakadepende sa `std`, gumagamit lamang ng `alloc`. Hindi nag-self-describe ang filter: ang descriptor, bilang ng key, at fingerprint array ang buong nilalaman; ang magic number, header, byte order, at checksum ay pag-aaruga ng outer SST page slot. Ang reader ay maaaring direktang gamitin ang mga fingerprint sa cache block nang walang kailangang i-decode ang buong filter.

## Performance

1,000,000 key, 100,000 query, Apple M2 Max, release build. Ang talaan ng bilis ay sukat sa throughput, ang yunit ay libu-libong operatong bawat segundo, mas mataas ay mas maganda; ang talaan ng memory ay mas mababa ay mas maganda. Ang pre-hashed path ay tumatanggap ng `u64` na kinukumpota na ng upper layer, ang ihash key path ay nagsisimula mag-hash mula sa raw key.

<!-- BENCH:BEGIN -->

![Paghahambing ng Performance](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementation | Build M keys/s | Hit M query/s | Miss M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（paunang hash） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（naka-cache na view） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementation | bits/key | False positive rate | Memory |
| --- | ---: | ---: | ---: |
| xor_filter（paunang hash） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Paghahambing ng cross-platform vector acceleration

Sinubukan gamit ang `cargo +nightly bench -p xor_filter --bench simd` sa Apple M2 Max (262,144 na key, 100,000 query; ganap na magkatugma ang mga resulta ng lahat ng vector at scalar path):

- `FastLocalBloom` hit: scalar 197.35 M query/s, vector 368.69 M query/s, batch 405.07 M query/s
- `FastLocalBloom` miss: scalar 72.76 M query/s, vector 379.43 M query/s, batch 429.46 M query/s
- `Ribbon` 7-bit hit: scalar 22.09 M query/s, vector 93.79 M query/s, batch 110.89 M query/s
- `Ribbon` 7-bit miss: scalar 22.57 M query/s, vector 93.92 M query/s, batch 112.53 M query/s
- `Ribbon` 8-bit hit: scalar 26.56 M query/s, vector 175.78 M query/s, batch 247.82 M query/s
- `Ribbon` 8-bit miss: scalar 26.70 M query/s, vector 175.50 M query/s, batch 253.93 M query/s
- `Bf8` batch probing: hit 1046.87 M query/s, miss 982.24 M query/s

"Pre-hashed" ay ibig sabihin ang input ay `u64` na mula sa `ihash::hash64`, ang filter ay gumagawa lamang ng isang bit rotation ayon sa seed, hindi na binubuo ang buong hash. Sa paghahambing sa `xorf` at `xorfilter-rs`, tingnan ang linya na ito; lahat ay susukat lamang ang filter mismo. "ihash key" ay kasama ang hash cost bawat key, kinakatawan ang end-to-end na oras mula sa raw key bytes hanggang sa pagsapasok sa filter.

Ang query path ay may fixed na 3 fingerprint read, 3 XOR, isang comparison bawat key, walang branch. Ang 4-way batch query ay nag-i-interleave ng 12 reads; kapag nasa L1 ang maliliit na partition, humigit-kumulang 10% mas mabilis kaysa sa per-item query.

Sa build, zero-initialize ang fingerprint array; ang hindi pa-allocate na slots ay nanatiling 0, naiiwasan ang isang full array fill. Ang build failure ay may retry hanggang 1,000 beses; bawat beses ay i-reset lamang ang count array, slot occupancy flags, at fingerprint array, walang re-allocation.

Sa pag-bubuo ng partition, ang 4K key ay humigit-kumulang 11 bits/key, ang 32K key ay humigit-kumulang 9.75 bits/key, ang 64K key ay humigit-kumulang 9.5 bits/key, ang 1M key ay humigit-kumulang 9.0 bits/key; ang query throughput mula 4K hanggang 64K ay halos hindi nagbabago. Para sa contiguous storage, maaaring gumamit ng 64K key; para sa 4 KiB slot storage, gumamit ng 32K key — ang 3 KiB probe window ay sumasakop ng hanggang 2 slot, ang 64K ay laging sumasakop ng 2 slot.

Ang mga binabanggit na [xorf 0.13](https://crates.io/crates/xorf) at [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). Ang `Xorfilter` 0.2.2 at `xorfilter-rs` ay gumagamit ng parehong crate name; ang `fusefilter` 0.1.0 ay hindi ma-compile sa kasalukuyang nightly. Parehong hindi kasama sa automated benchmark.

Ang `./bench.sh` ay magpa-upas ng Criterion, magbasa ng `target/criterion`, mag-generate ng SVG, at palalitin ang nasa itaas na talaan at larawan. Kung mag-fail ang upload, panatilihin ang local na file na `i18n/zh/bench.svg`.

## Paggamit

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

Ang parehong key ay dapat gamitin ang parehong hash function sa pag-write at pag-query. Ang key interface ay nakatayo sa paggamit ng `ihash::hash64`. Kung ang upper layer ay may kinukumpota nang hash na ito, gumamit ng pre-hashed interface para i-reuse, iwasan ang pangalawang hash.

## Interface

### Build

- `Bf8::from_keys(&keys)`: tumatanggap ng raw key; internally, gumagamit ng `ihash::hash64` upang i-hash, i-sort, at i-dedupe.
- `Bf8::try_from_hashes(&hash_li)`: tumatanggap ng hash sa anumang order; internally inisort at inide-dupe, angkop sa mga scenario kung saan ang upper layer ay may nabubuo nang hash.
- `Bf8::from_sorted_hashes(&hashes)`: nangangailangan ng strictly increasing; naiiwasan ang pag-sort at pag-copy, angkop sa mga hash na naka-sort na sa SST build stage.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: bumubuo ng owned filter mula sa descriptor at fingerprint ng caller. Dapat i-verify muna ng caller ang outer crc32 at haba.
- `Scratch::with_capacity(key_n)` ay nagrereserve ng reusable na scratch space. Ang `from_keys_with`, `try_from_hashes_with`, at `from_sorted_hashes_with` ay nagre-reuse ng parehong scratch, iniiwasan ang paulit-ulit na pag-allocate ng peeling array bawat partition. Hindi iseserialize ang scratch; ang pure build array ay humigit-kumulang 26 B/key, kasama ang hash buffer ay humigit-kumulang 34 B/key.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (o `with_key_count_and_bits`): isang 64-byte-aligned, block-based na Bloom filter builder na idinisenyo para sa one-pass streaming construction; ang pagtawag sa `push_hash` ay direktang nagse-set ng mga bit nang hindi nagca-cache ng buong hash array, at ang `finish()` ay nagbabalik ng `None` kapag walang input. Ang `byte_len_for_keys` ay maaaring gamitin upantiyain nang maaga ang bilang ng bytes na ilalaan.

### Query

- `contains(hash)`: nag-query ng na-hashed na `u64`, hindi na uuulit mag-hash.
- `contains_key(key)`: nag-query ng raw key; internally, gumagamit ng `ihash::hash64` upang i-hash.
- `contains_keys(keys, out)`: batch query ng raw key; bawat key ay i-hash lamang ng isang beses, 4-way interleaving.
- `contains_batch(hashes, out)`: batch query ng pre-hashed values; ang resulta ay isinulat sa `out`.
- `contains_batch_vec(hashes)`: batch query ng pre-hashed values; bumabawi ng bagong na-allocate na `Vec<bool>`.

Ang mga batch interface ay tinutuloy lamang ang common prefix ng `keys` at `out`; ang mga nasa labas nito ay nanatiling nasa orihinal na halaga.

### Pag-borrow at Rebuild

- `as_ref()`: zero-copy na pag-borrow ng filter.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: bumubuo ng view mula sa descriptor at fingerprint slice sa cache block; i-verify lamang ang layout at haba.
- `Filter::from_parts` ay tumatanggap ng `Vec`, `Ref::from_parts` ay tumatanggap ng slice; ang una ay may-ari ng fingerprint, ang pangalawa ay nag-borrow.
- `desc()` ay bumabawi ng `Desc`, `fingerprint_li()` ay bumabawi ng raw fingerprint array.

`Bf8`, `Bf16`, `Bf32`, `Bf64` ay mga alias para sa apat na lapad ng fingerprint. Default ay `Bf8`; kung kailangan ng mas mababang false positive rate, gumamit ng `Bf16`, humigit-kumulang 18 bits/key, false positive rate humigit-kumulang 0.0015%.

### Slot-based Probing

Ang fingerprint array ng SST ay maaaring iimbak sa hindi magkakaugnay na 4 KiB na raw slots. Sa ganitong kaso, hindi na i-construct ang `Ref`; direkta nang mag-probe gamit ang `Desc`:

- `Desc::probe::<T>(hash)` ay bumabawi ng `Probe { fingerprint, index_li }`; ang tatlong index ay nasa loob ng tatlong magkasunod na segment, ang window ay `3 * seg_len`.
- Ang storage layer ay gumagamit ng `index * size_of::<T>()` upang kumuting sa byte offset, tinatawan sa `slot_bytes` para makakuha ng slot number at in-slot offset; pinaglaan lamang ang mga slot na sumasakop sa window (32K ay karaniwang 1 hanggang 2, 64K ay hanggang 3), i-verify ang slot crc bago basahin ang tatlong fingerprint at i-XOR.
- `Desc::fingerprint_len()` ay bumabawi ng kabuuang bilang ng fingerprint, ginagamit upang i-verify ang slot coverage range.

Ayon sa Bf8, ang 32K key partition ay may `seg_len` na 1024, window 3 KiB, sumasakop ng hanggang 2 na 4 KiB slot; ang 64K key partition ay may window na 6 KiB, laging sumasakop ng 2 slot (Bf16 window 12 KiB, sumasakop ng 3 slot).

### Metadata

- `len()`: ang bilang ng mga inserted na hash.
- `is_empty()`: kung empty ba ang filter.
- `bits_per_key()`: ang bilang ng fingerprint bits bawat key.
- `bytes()`: ang bilang ng bytes ng fingerprint array, walang kasama ang outer header at checksum.

## Exposed Format

Hindi sinusulat ng filter ang header, at walang magic number. Ang outer SST page slot ang may kinatawan sa kind, partition number, haba, at crc32, kaya ang parehong fingerprint ay maaaring ilagay sa SST page, cache, o mmap nang hindi na kailangang i-decode ulit.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: ang bilang ng mga inserted na hash
- Fingerprint array: `seg_count_len + 2 * seg_len` na elemento, lapad na 8, 16, 32, o 64 bits
- Byte order at integrity: tinutukoy ng outer layer, dapat magkakapareho ang pag-write at pag-read

Ang haba ng fingerprint array ay tiyak na tinutukoy ng descriptor. Ang `seg_len` ay power of 2 na hindi mas maikli sa 4, maximum ay 1,048,576; ang `seg_count_len` ay integer multiple ng `seg_len`.

Ang empty filter ay `n` na 0, ang fingerprint array ay walang laman, pero maa pa ring i-query.

## Build Failure at Corruption

Ang Binary Fuse build ay maaaring mag-fail sa extreme input, bumabawi ng `Error::BuildFailed`, hindi mag-panic. Kapag nag-fail ang partition build, hiwain ang partition sa kalahati at buuhin ulit; kung patuloy pang mag-fail, ang partition na iyon ay hindi na bubuhuan ng filter, ang read path ay direktang mag-query ng data page. Walang fallback sa Bloom.

Ang corruption ng fingerprint content ay hindi matukoy sa pamamagitan ng layout validation. Dapat i-verify muna ng reader ang outer crc32, bago tawagin ang `Ref::from_parts`; kung ilaktad ang validation, maaaring ang isang umiiral na key ay isipang walang nandoon. Ang layout mismatch ay bumabawi ng `Error::InvalidLayout` o `Error::LengthMismatch`.

Nakadepende ang implementasyon sa [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror), at [ihash](https://crates.io/crates/ihash), na lahat ay magagamit sa `no_std`. Kapag naka-enable ang `std` feature, awtomatikong ginagamit ng `FastLocalBloom`, `FastBloom`, at `Ribbon` ang cross-platform vector acceleration sa pamamagitan ng `fearless_simd`; kapag hindi naka-enable, babalik ito sa scalar implementation.

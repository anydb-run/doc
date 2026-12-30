# xor_filter

Statig Binary Fuse hidlydd, ar gyfer haen hidlo rhaniadau SST mewn LSM.

Wrth ysgrifennu, hashir allweddau i `u64` i greu tabl; darllen yn unig yn ateb "yn bendant nad ydyw yno" neu "yn gallai fod yno", heb gamnegatif. Mae brastrawst 8 pit ar 1m o allweddau yn rhoi tua 9 pit/allwedd, cyfrad camresymeg tua 0.4%, 3 mynediad atgof yr ymholiad.

Dim dibyniaeth ar `std`, dim ond `alloc`. Nid yw'r hidlydd yn selynu ei hun: disgrifiwr, nifer allweddau, a darlleniad brastrawst yw'r holl gynnwys; mae rhif maic, pen, trefn beid a swm dilysu dan ofiant slot tudalen SST allanol. Gall y darllenydd dymuno brastrawst yn uniongyrchol o floc caches heb ddatgodi'r hidlydd cyfan.

## Perfformiad

1m o allweddau, 100,000 o ymholiadau, Apple M2 Max, adeilad rhydded. Mae'r tabl cyflymder yn defnyddio trwyad; yr uned yw miliyn o weithrediadau yr eiliad, mwy yw gwell; mae'r tabl atgof yn parhau i lawr fod yn well. Mae llwybr hash blaenol yn derbyn `u64` a gyfrifwyd gan haen uwch; mae llwybr allwedd ihash yn dechrau hashio o'r allwedd wreiddiol.

<!-- BENCH:BEGIN -->

![Cymhariaeth perfformiad](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Gweithrediad | Adeiladu M allwedd/eil | Taro M ymholiad/eil | Coll M ymholiad/eil |
| --- | ---: | ---: | ---: |
| xor_filter（cyn-hasio） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（golwg storfa） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Gweithrediad | pitiau/allwedd | Cyfrad camresymeg | Atgof |
| --- | ---: | ---: | ---: |
| xor_filter（cyn-hasio） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Cymhariaeth cyflymu fector ar draws platfformau

Defnyddiwyd `cargo +nightly bench -p xor_filter --bench simd` i fesur ar Apple M2 Max (262144 allwedd, 100,000 ymholiad; canlyniadau pob llwybr fector a scalar yn union yr un fath):

- `FastLocalBloom` cyffwrdd: scalar 197.35 M ymholiad/s, fector 368.69 M ymholiad/s, swmp 405.07 M ymholiad/s
- `FastLocalBloom` heb gyffwrdd: scalar 72.76 M ymholiad/s, fector 379.43 M ymholiad/s, swmp 429.46 M ymholiad/s
- `Ribbon` 7 bit cyffwrdd: scalar 22.09 M ymholiad/s, fector 93.79 M ymholiad/s, swmp 110.89 M ymholiad/s
- `Ribbon` 7 bit heb gyffwrdd: scalar 22.57 M ymholiad/s, fector 93.92 M ymholiad/s, swmp 112.53 M ymholiad/s
- `Ribbon` 8 bit cyffwrdd: scalar 26.56 M ymholiad/s, fector 175.78 M ymholiad/s, swmp 247.82 M ymholiad/s
- `Ribbon` 8 bit heb gyffwrdd: scalar 26.70 M ymholiad/s, fector 175.50 M ymholiad/s, swmp 253.93 M ymholiad/s
- `Bf8` archwilio swmp: cyffwrdd 1046.87 M ymholiad/s, heb gyffwrdd 982.24 M ymholiad/s

Mae "hash blaenol" yn golygu bod yr mewnbwn eisoes yn `u64` o `ihash::hash64`; mae'r hidlydd yn gwneud dim ond troi pit unwaith yn ôl seed, heb gyfrifo hash cyfan. Ar gyfer cymhariaeth â `xorf` a `xorfilter-rs`, edrychwch ar y rhes hon - mae'r tri yn mesur y hidlydd ei hun yn unig. Mae "allwedd ihash" yn cynnwys cost hash pob allwedd, yn cynrychioli amser terfyn-i-derfyn o beitiau allwedd wreiddiol i fewn i'r hidlydd.

Mae llwybr ymholiad yn gwneud 3 darllen brastrawst, 3 XOR, ac un cymhariaeth yr allwedd, heb haeniad. Mae ymholiad bat 4 llwybr yn gollwng 12 darllen; mae rhaniadau bach sydd mewn L1 tua 10% yn gyntach na ymholiad unigol.

Ar adeiladu, caiff darlleniad brastrawst ei ddechrau'n sero; mae slotiau heb eu dyrannu'n cadw 0, yn osgodi llenwi'r darlleniad cyfan. Mae adael adeilad yn mwy na 1000 gwaith; pob tro'n ailosod dim ond y darlleniad cyfrif, marc defnydd slot, a'r darlleniad brastrawst, heb ail-dyrannu.

Ar adeiladu rhaniad: 4K o allweddau tua 11 pit/allwedd, 32K tua 9.75 pit/allwedd, 64K tua 9.5 pit/allwedd, 1M tua 9.0 pit/allwedd; mae trwyad ymholiad o 4K i 64K yn parhau'n agos at yr un. Gallwch ddefnyddio 64K o allweddau ar storiant parhaus; wrth storio mewn slotiau 4 KiB, defnyddiwch 32K o allweddau - mae ffenestr darganfod 3 KiB yn croesi mwy na 2 slot ar y mwyaf, mae 64K yn bendant yn croesi 2 slot.

Yr amcanau cymhariaeth yw [xorf 0.13](https://crates.io/crates/xorf) a [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). Mae `Xorfilter` 0.2.2 a `xorfilter-rs` yn defnyddio'r un enw llyfrgell; nid yw `fusefilter` 0.1.0 yn codi ar y nosonol presennol, felly nid yw'r ddwy yn rhan o'r safonellau awtomatig.

Mae `./bench.sh` yn rhedeg Criterion, yn darllen `target/criterion`, yn creu SVG ac yn amnewid y tablau a'r ddelwedd uchod. Ar fethdaliad uwchlwytho, cadwch y ffeil lleol `i18n/zh/bench.svg`.

## Defnydd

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

Rhaid i'r un allwedd ddefnyddio'r un ffwythiant hash ar ysgrifennu ac ar ymholiad. Mae rhyngwyneb allwedd yn defnyddio `ihash::hash64` yn gyson. Os yw haen uwch eisoes wedi cyfrifo'r hash hwn, dilynwch y rhyngwyneb hash blaenol i ailddefnyddio, i osgoi ail hash.

## Rhyngwyneb

### Adeiladu

- `Bf8::from_keys(&keys)`: derbyn allweddau gwaethwyr, hashio â `ihash::hash64` y tu mewn, trefnu, a lleddfu.
- `Bf8::try_from_hashes(&hash_li)`: derbyn hash mewn unrhyw drefn, trefnu a lleddfu y tu mewn, addas ar gyfer sefyllfaoedd lle mae haen uwch eisoes wedi cyfrifo'r hash.
- `Bf8::from_sorted_hashes(&hashes)`: gofyn am gynnyddol yn amlawn, yn osgodi trefnu a phori, addas ar gyfer hash eisieu trefnedig yn y cam adeiladu SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: hailadeiladu hidlydd periedig o disgrifiwr a brastrawst a berir gan y galwyr. Rhaid i'r galwyr ddilysu crc32 allanol a hyd yn gyntaf.
- `Scratch::with_capacity(key_n)`: cadw lle am storfa ddefnyddadwy. Mae `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` yn ailddefnyddio'r un storfa, yn osgodi ail-dyrannu darlleniad peeling pob rhaniad. Nid yw'r storfa yn cael ei sêfïaleiddio; mae darlleniad adeiladu pur tua 26 B/allwedd, a 34 B/allwedd gyda buffor hash.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (neu `with_key_count_and_bits`): adeiladwr hidlydd Bloom blociau wedi'u cysoni i 64 bait ar gyfer adeiladu un-lwybr llifol; mae `push_hash` yn gosod bitiau'n uniongyrchol heb storio'r array hashiau cyfan yn y gache, ac mae `finish()` yn dychwelyd `None` pan fo'r mewnbwn yn wag. Gellir defnyddio `byte_len_for_keys` i amcangyfrif nifer y meintiau i'w neilltuo ymlaen llaw.

### Ymholiad

- `contains(hash)`: ymholiad ar `u64` eisieu wedi'i hashio, heb ail hashio.
- `contains_key(key)`: ymholiad ar allwedd wreiddiol, hashio â `ihash::hash64` y tu mewn.
- `contains_keys(keys, out)`: ymholiad bat ar allweddau gwaethwyr, dim ond un hash yr allwedd, 4 llwybr gollwng.
- `contains_batch(hashes, out)`: ymholiad bat ar werthiadau hash blaenol, canlyniadau yn cael eu ysgrifennu i `out`.
- `contains_batch_vec(hashes)`: ymholiad bat ar werthiadau hash blaenol, yn dychwelyd `Vec<bool>` newydd a dyfynwyd.

Mae rhyngwynebau bat yn prosesu dim ond yr atgyrchynwedd gyffredin rhwng `keys` a `out`; mae eitemau yn mynd y tu hwnt yn cadw'u gwerth gwreiddiol.

### Dymuno a hailadeiladu

- `as_ref()`: dymunu'r hidlydd heb bori.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: hailadeiladu golygfa o disgrifiwr a tranche brastrawst o floc caches, dim ond dilysu cyfluniad a hyd.
- Mae `Filter::from_parts` yn derbyn `Vec`, mae `Ref::from_parts` yn derbyn tranche; mae'r cyntaf yn berio'r brastrawst, mae'r olaf yn dymuno.
- Mae `desc()` yn dychwelyd `Desc`, mae `fingerprint_li()` yn dychwelyd y darlleniad brastrawst gwreiddiol.

Mae `Bf8`, `Bf16`, `Bf32`, `Bf64` yn enwau amgrwg i wledigeddau brastrawst pedwar math. Defnyddiwch `Bf8` yn ddiofyn; ar gyfer cyfrad camresymeg is, defnyddiwch `Bf16`, tua 18 pit/allwedd, cyfrad camresymeg tua 0.0015%.

### Darganfod slot

Gall darlleniad brastrawst SST gael ei storio mewn slotiau gwaeth 4 KiB an-ynysoddl. Ar y cyfer, peidio â chreu `Ref`; defnyddiwch `Desc` i darganfod yn uniongyrchol:

- `Desc::probe::<T>(hash)` yn dychwelyd `Probe { fingerprint, index_li }`, mae'r tri chyfeirnod yn disgyn mewn tair segment parhaus, mae'r ffenestr yn `3 * seg_len`.
- Mae haen storio yn defnyddio `index * size_of::<T>()` i drosi i gollwng beit, yna rhannu â `slot_bytes` i gael rhif slot a chollwng o fewn slot, yn llwytho dim ond slotiau sy'n amlygu'r ffenestr (32K fel arfer 1 i 2, 64K mwy na 3 ar y mwyaf), yn dilysu crc slot cyn darllen tair brastrawst a XOR.
- Mae `Desc::fingerprint_len()` yn dychwelyd cyfanswm nifer brastrawst, ar gyfer dilysu ystod amlygu slot.

Yn ôl Bf8: mae `seg_len` rhaniad 32K o allweddau yn 1024, ffenestr 3 KiB, mwy na 2 slot 4 KiB ar y mwyaf; mae ffenestr rhaniad 64K o allweddau yn 6 KiB, yn bendant yn croesi 2 slot (ffenestr Bf16 12 KiB, yn croesi 3 slot).

### Gwybodaeth meta

- `len()`: nifer y hash a ychwanegwyd.
- `is_empty()`: a yw'r hidlydd yn wag.
- `bits_per_key()`: nifer o fitydd brastrawst yr allwedd.
- `bytes()`: nifer beid y darlleniad brastrawst, heb gynnwys pen a swm dilysu allanol.

## Fformat agored

Nid yw'r hidlydd yn ysgrifennu pen na rhif maic. Mae slot tudalen SST allanol yn gyfrifol am kind, rhif rhaniad, hyd a crc32; felly gall yr un brastrawst gael ei roi mewn tudalen SST, caches neu mmap, heb ddatgodi eto.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: nifer y hash a ychwanegwyd
- Darlleniad brastrawst: `seg_count_len + 2 * seg_len` o elfennau, lled o 8, 16, 32 neu 64 pit
- Trefn beid a chyflawnrwydd: penodedig gan yr haen allanol, rhaid i ysgrifennu a darllen fod yn gyson

Mae hyd y darlleniad brastrawst wedi'i bennu'n unigol gan y disgrifiwr. Mae `seg_len` yn gryfyn o 2, dim yn llai na 4, hyd at 1048576; mae `seg_count_len` yn luosrif cyfanrif o `seg_len`.

Ar gyfer hidlydd gwan, mae `n` yn 0, mae'r darlleniad brastrawst yn wag, ac mae ymholiad yn parhau i fod ar gael.

## Methu adeiladu a difrod

Gall adeiladu Binary Fuse fethu ar fewnbwn gromus, yn dychwelyd `Error::BuildFailed`, heb bwyth. Ar fethdaliad adeiladu rhaniad, rhannwch y rhaniad mewn dau a hailadeiladu; os yw'n methu eto, peidio â chreu hidlydd ar gyfer y rhaniad hwnnw, mae llwybr darllen yn ymchwilio tudalennau data yn uniongyrchol. Nid yw'n gorwedd ar Bloom.

Ni ellir canfod difrod cynwys brastrawst trwy ddilysu cyfluniad yn unig. Rhaid i'r darllenydd ddilysu crc32 allanol yn gyntaf, yna alw `Ref::from_parts`; os caiff dilysu ei heidio, gall allwedd sy'n bresennol gael ei gwyro yn absennol. Mae cyfluniad ansymudol yn dychwelyd `Error::InvalidLayout` neu `Error::LengthMismatch`.

Mae'r gweithrediad yn dibynnu ar [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) a [ihash](https://crates.io/crates/ihash), ac mae pob un yn addas ar gyfer `no_std`. Pan fydd y nodwedd `std` wedi'i galluogi, mae `FastLocalBloom`, `FastBloom` a `Ribbon` yn galluogi cyflymu fector ar draws platfformau yn awtomatig drwy `fearless_simd`; os na chawn ei galluogi, maent yn dychwelyd at y llwybr scalar.

# xor_filter

Criathar Binary Fuse statach, airson a chleachdadh ann an còmhdach criathraidh sgarraidhean SST an LSM.

Nuair a sgrìobhas tu, thèid na h-iuchraichean a hashachadh gu `u64` gus clàr a thogail; nuair a leughar, chan fhreagair ach “gu cinnteach chan eil ann” no “is dòcha gu bheil ann”, gun àicheadh meallta. Meuran-lorg 8-bit aig 1 millean iuchair mu 9 bits/key, ìre dearbhaidhean meallta mu 0.4%, 3 ruigsinnean cuimhne gach ceist.

Chan eil e an eisimeil `std`, chan eil ach `alloc`. Chan eil an criathar fèin-mhìneachail: is e an tuairisgeul, an àireamh iuchraichean agus an sreath mheur-lorg a h-uile càil; tha an àireamh dhraoidheil, an ceann, òrdugh nan byte agus an t-suim dearbhaidh air an làimhseachadh le sliot duille SST a-muigh. Faodaidh an taobh leughaidh meuran-lorg a ghabhail air iasad gu dìreach bho bhloca tasgadain, gun fheum air a' chriathar gu lèir a dhì-chòdachadh.

## Coileanadh

1 millean iuchair, 100 mìle ceist, Apple M2 Max, togail release. Tha an clàr luaths a' cleachdadh tro-ghluasad, san aonad millean obrachadh gach diog, nas àirde nas fheàrr; tha an clàr cuimhne fhathast nas ìsle nas fheàrr. Bidh an t-slighe ro-hash a' gabhail `u64` a tha an ìre shuas air a thomhas mu thràth, bidh an t-slighe ihash key a' tòiseachadh a' hashachadh bhon iuchair amh.

<!-- BENCH:BEGIN -->

![Coimeas coileanaidh](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Buileachadh | Togail M iuchraichean/s | Bualadh M ceist/s | Ionndrainn M ceist/s |
| --- | ---: | ---: | ---: |
| xor_filter（ro-ghiuthas） | 40.73 | 1027.24 | 974.19 |
| xor_filter（iuchair ihash） | 27.12 | 474.63 | 474.41 |
| xor_filter（sealladh tasgaidh） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Buileachadh | bits/key | ìre dearbhaidhean meallta | cuimhne |
| --- | ---: | ---: | ---: |
| xor_filter（ro-ghiuthas） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Coimeas gunnaidh vectarach ioma-àrd-ùrlair

Rinn deuchainn fìor air Apple M2 Max le `cargo +nightly bench -p xor_filter --bench simd` (262144 iuchair, 100,000 ceist; bha toraidhean nan slighean vectarach agus scalarach uile co-ionann):

- `FastLocalBloom` buil: scalar 197.35 M query/s, vectar 368.69 M query/s, pasgan 405.07 M query/s
- `FastLocalBloom` gun bhuil: scalar 72.76 M query/s, vectar 379.43 M query/s, pasgan 429.46 M query/s
- `Ribbon` 7-bit buil: scalar 22.09 M query/s, vectar 93.79 M query/s, pasgan 110.89 M query/s
- `Ribbon` 7-bit gun bhuil: scalar 22.57 M query/s, vectar 93.92 M query/s, pasgan 112.53 M query/s
- `Ribbon` 8-bit buil: scalar 26.56 M query/s, vectar 175.78 M query/s, pasgan 247.82 M query/s
- `Ribbon` 8-bit gun bhuil: scalar 26.70 M query/s, vectar 175.50 M query/s, pasgan 253.93 M query/s
- `Bf8` rannsachadh pasganach: buil 1046.87 M query/s, gun bhuil 982.24 M query/s

Tha “ro-hash” a' ciallachadh gu bheil an cuir-a-steach mar-thà na `u64` bho `ihash::hash64`, agus nach dèan an criathar ach aon chuairt-thionndadh bit le seed, gun a bhith a' tomhas an lìon hash. Nuair a thathar a' dèanamh coimeas ri `xorf`, `xorfilter-rs`, seall air an t-sreath seo, tha an triùir a' dèanamh deuchainn air a' chriathar fhèin a-mhàin. Tha “ihash key” a' gabhail a-steach cosgais hash gach iuchair, a' riochdachadh ùine ceann-gu-ceann bho bhithtean na h-iuchrach amh a' dol a-steach don chriathar.

Tha an t-slighe ceist a' dèanamh 3 leughaidhean meur-lorg, 3 XOR agus aon choimeas stèidhichte air gach iuchair, gun gheugan. Bidh ceist bhaisteach 4-shligheach a' fighe 12 leughadh ri chèile, agus nuair a tha sgarraidhean beaga ann an L1 bidh i mu 10% nas luaithe na ceist aon-air-aon.

Aig àm togail tha an sreath mheur-lorg air a thòiseachadh le neoni, tha sliotan nach deach an sònrachadh a' fuireach 0, a' sàbhaladh aon lìonadh den t-sreath gu lèir. Ma dh'fhàillicheas an togail, thèid feuchainn a-rithist suas ri 1000 uair, agus gach uair chan ath-shuidhichear ach an t-sreath cunntais, na comharran cleachdaidh sliot agus an t-sreath mheur-lorg, gun ath-shònrachadh.

Aig àm togail sgarraidh, tha 4K iuchair mu 11 bits/key, 32K iuchair mu 9.75 bits/key, 64K iuchair mu 9.5 bits/key, 1M iuchair mu 9.0 bits/key; tha tro-ghluasad ceist bho 4K gu 64K gu ìre mhòr gun atharrachadh. Le stòradh leantainneach gheibhear 64K iuchair; le stòradh ann an sliotan 4 KiB gheibhear 32K iuchair, tha uinneag lorg 3 KiB a' dol thairis air 2 shliot aig a' char as motha, agus tha 64K an-còmhnaidh a' dol thairis air 2 shliot.

Is e na nì a thathar a' dèanamh coimeas riutha [xorf 0.13](https://crates.io/crates/xorf) agus [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). Tha `Xorfilter` 0.2.2 agus `xorfilter-rs` a' cleachdadh an aon ainm leabharlainn, chan urrainn dha `fusefilter` 0.1.0 tighinn còmhla san nightly a th' ann an-dràsta, agus cha deach an dithis a ghabhail a-steach don bheinse fhèin-ghnìomhach.

Ruithidh `./bench.sh` Criterion, leughaidh e `target/criterion`, cruthaichidh e SVG agus cuiridh e na clàran agus na dealbhan gu h-àrd na àite. Ma dh'fhàillicheas an luchdadh suas, glèidhear am faidhle ionadail `i18n/zh/bench.svg`.

## Cleachdadh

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

Feumaidh an aon iuchair an aon ghnìomh hash a chleachdadh nuair a sgrìobhar agus nuair a cheistaichear i. Tha eadar-aghaidh na h-iuchrach a' cleachdadh `ihash::hash64` gu stèidhichte. Ma tha an ìre shuas air an hash seo a thomhas mu thràth, cleach an t-eadar-aghaidh ro-hash gus a chleachdadh a-rithist, a' seachnadh dàrna hash.

## Eadar-aghaidh

### Togail

- `Bf8::from_keys(&keys)`: gabhaidh e ri iuchraichean amh, agus a-staigh cluichidh e `ihash::hash64` airson hashachadh, seòrsachadh agus toirt air falbh dhùbailtean.
- `Bf8::try_from_hashes(&hash_li)`: gabhaidh e ri hash ann an òrdugh sam bith, a-staigh seòrsaichidh e agus bheir e air falbh dùbailtean, freagarrach nuair a tha an ìre shuas air an hash a thomhas mu thràth.
- `Bf8::from_sorted_hashes(&hashes)`: feumaidh e a bhith a' sìor-dhol suas gu teann, a' sàbhaladh seòrsachaidh agus lethbhric, freagarrach airson hash a tha mar-thà ann an òrdugh aig ìre togail SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: ath-thogaidh e criathar owned bhon tuairisgeul agus na meuran-lorg a tha aig a' phàrtaidh a chanas. Feumaidh am fear a chanas crc32 a-muigh agus am fad a dhearbhadh an-toiseach.
- `Scratch::with_capacity(key_n)` glèidhidh e àite sealach a ghabhas ath-chleachdadh. Bidh `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` ag ath-chleachdadh an aon àite sealach, a' seachnadh sònrachadh a-rithist de na h-eagran peeling airson gach sgarraidh. Chan eil an t-àite sealach air a shreathachadh, tha na h-eagran togail fìor-ghlan mu 26 B/iuchair, le bufair hash mu 34 B/iuchair.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (no `with_key_count_and_bits`): togair àicse Bloom pasganach co-thaobhail 64-byte airson togail sruthach aon-sheachd; le `push_hash` cuir bit gu dìreach gun an t-sreath haisich iomlan a chumail ann an tasgadan; nuair a tha am cur-a-steach falamh, tillear `finish()` le `None`; faodar `byte_len_for_keys` a chleachdadh ro làimh gus an àireamh de bhaitan a dh'fheumar a mheasadh.

### Ceist

- `contains(hash)`: ceistaichidh e `u64` a tha air a hashachadh mar-thà, cha dèan e hash a-rithist.
- `contains_key(key)`: ceistaichidh e an iuchair amh, a-staigh cleachdaidh e `ihash::hash64` airson hashachadh.
- `contains_keys(keys, out)`: ceist bhaisteach air iuchraichean amha, chan eil gach iuchair a' faighinn ach aon hash, 4 slighe eadar-fhighte.
- `contains_batch(hashes, out)`: ceist bhaisteach air luachan ro-hash, sgrìobhar na toraidhean gu `out`.
- `contains_batch_vec(hashes)`: ceist bhaisteach air luachan ro-hash, tillidh e `Vec<bool>` ùr a chaidh a shònrachadh.

Chan eil na h-eadar-aghaidhean baiste a' làimhseachadh ach an ro-leasachan coitcheann de `keys` agus `out`, agus cumaidh na h-innealan a tha a' dol thairis air an luach tùsail.

### Iasad agus ath-thogail

- `as_ref()`: gabh air iasad an criathar gun lethbhreac.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: ath-thog sealladh bhon tuairisgeul agus an t-slicear mheur-lorg ann am bloca tasgadain, agus cha dèan e ach dearbhadh air an dreach agus air an fhad.
- Gabhaidh `Filter::from_parts` ri `Vec`, gabhaidh `Ref::from_parts` ri slicear; tha sealbh aig a' chiad fhear air na meuran-lorg, agus tha an dàrna fear gan gabhail air iasad.
- `desc()` tillidh e `Desc`, tillidh `fingerprint_li()` an t-sreath mheur-lorg amh.

'S e aliases de ceithir leudan meur-lorg a th' ann an `Bf8`, `Bf16`, `Bf32`, `Bf64`. Cleachdar `Bf8` gu bunaiteach; nuair a bhios feum air ìre dearbhaidhean meallta nas ìsle, cleach `Bf16`, mu 18 bits/key, le ìre dearbhaidhean meallta mu 0.0015%.

### Probag sliot

Faodaidh sreath mheur-lorg an SST a bhith ann an sliotan lom 4 KiB nach eil leantainneach. Aig an àm seo cha tog thu `Ref`, cleach `Desc` gu dìreach airson probag:

- `Desc::probe::<T>(hash)` tillidh e `Probe { fingerprint, index_li }`, tha na trì clàran-amais a' tuiteam ann an trì earrannan leantainneach, agus is e an uinneag `3 * seg_len`.
- Bidh an ìre stòraidh a' cleachdadh `index * size_of::<T>()` airson claonaidhean byte a thionndadh, an uair sin a' roinn le `slot_bytes` gus àireamh an t-sliot agus claonadh taobh a-staigh an t-sliot fhaighinn, a' luchdachadh dìreach na sliotan a tha a' còmhdach na h-uinneige (32K mar as trice 1 gu 2, 64K 3 aig a' char as motha), agus an dèidh crc an t-sliot a dhearbhadh a' leughadh trì meuran-lorg agus gan XOR.
- `Desc::fingerprint_len()` tillidh e àireamh iomlan nam meur-lorg, airson dearbhadh a dhèanamh air raon còmhdaich nan sliot.

Le Bf8, tha `seg_len` aig sgarraidh le 32K iuchair na 1024, an uinneag 3 KiB, a' dol thairis air 2 shliot 4 KiB aig a' char as motha; tha uinneag sgarraidh le 64K iuchair 6 KiB, an-còmhnaidh a' dol thairis air 2 shliot (uinneag Bf16 12 KiB, a' dol thairis air 3 sliot).

### Meata-dàta

- `len()`: an àireamh de hash a chaidh a chur a-steach.
- `is_empty()`: a bheil an criathar falamh.
- `bits_per_key()`: an àireamh bìosan meur-lorg a thathar a' cleachdadh gach iuchair.
- `bytes()`: àireamh byte an t-sreath mheur-lorg, gun a bhith a' gabhail a-steach an ceann a-muigh agus an t-suim dearbhaidh.

## Cruth a-muigh

Cha sgrìobh an criathar ceann, agus cha sgrìobh e àireamh dhraoidheil nas motha. Tha sliot duille SST a-muigh an urra ri kind, àireamh an sgarraidh, am fad agus crc32, agus mar sin faodar na h-aon mheuran-lorg a chur ann an duille SST, ann an tasgadan no ann am mmap, gun fheum air an dì-chòdachadh a-rithist.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: an àireamh de hash a chaidh a chur a-steach
- Sreath mheur-lorg: `seg_count_len + 2 * seg_len` eileamaid, le leud 8, 16, 32 no 64 bit
- Òrdugh byte agus iomlanachd: tha an ìre a-muigh gan co-dhùnadh, agus feumaidh sgrìobhadh agus leughadh a bhith co-ionann

Tha fad an t-sreath mheur-lorg air a dhearbhadh gu h-aon-ghnèitheach leis an tuairisgeul. Tha `seg_len` na chumhachd de 2 nach eil nas lugha na 4, aig a' char as motha 1048576; tha `seg_count_len` na iomadan iomlan de `seg_len`.

Airson criathar falamh tha `n` na 0, tha an sreath mheur-lorg falamh, agus gidheadh faodar ceist a chur.

## Fàilligeadh togail agus coirbeachd

Faodaidh togail Binary Fuse fàiligeadh air cuir-a-steach fìor-àraidh, tillidh e `Error::BuildFailed`, cha dèan e panic. Nuair a dh'fhàillicheas togail sgarraidh, thèid an sgarradh a sgoltadh na dhà leth agus ath-thogail; mura soirbheachadh e fhathast, cha toghar criathar airson na sgarraidh sin, agus nì an t-slighe leughaidh ceist dìreach air duilleagan an dàta. Cha till e gu Bloom.

Chan urrainnear coirbeachd ann an susbaint nam meur-lorg a lorg le dearbhadh an dreach. Feumaidh an taobh leughaidh crc32 a-muigh a dhearbhadh an-toiseach, an uair sin `Ref::from_parts` a ghairm; ma thèid an dearbhadh a sgiobadh, dh'fhaodadh iuchair a tha ann a bhith air a meas mar rud nach eil ann. Ma tha an dreach mì-chòrdail tillidh `Error::InvalidLayout` no `Error::LengthMismatch`.

Tha an coileanadh an urra ri [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) agus [ihash](https://crates.io/crates/ihash); faodar iad uile a chleachdadh ann an `no_std`. Nuair a chuirear an comas `std` air, cuiridh `FastLocalBloom`, `FastBloom` agus `Ribbon` gunnaidh vectarach ioma-àrd-ùrlair an gnìomh gu fèin-obrachail tro `fearless_simd`; mura tèid a chur air, tillear iad gu coileanadh scalarach.

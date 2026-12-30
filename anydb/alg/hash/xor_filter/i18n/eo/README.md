# xor_filter

Statika Binary Fuse filtrilo, uzata por la filtra tavolo de SST-partoj en LSM.

Skribado hashejas la ŝlosilojn al `u64` por konstrui la tabelon; legado respondas nur "certe ne ekzistas" aŭ "eble ekzistas", sen iuj misnegativoj. 8-bitaj indikiloj ĉe 1 miliono da ŝlosiloj okupas ĉirkaŭ 9 bitojn/ŝlosilo, misafirma-taso ĉirkaŭ 0,4%, kaj 3 memorakcesoj por ĉiu demando.

Ne dependas de `std`, uzas nur `alloc`. La filtrilo ne estas mem-priskribebla: priskribanto, ŝlosilnombro kaj indikilaro estas la tuta enhavo; magia nombro, kapo, bajto-ordo kaj kontrolsumo estas respondo de la ekstera SST-paĝa sloteto. La leganta flanko povas rekte presti la indikilojn el la kaŝbloketo, sen deŝifri la tutan filtrilon.

## Pereco

1 miliono da ŝlosiloj, 100 mil demandoj, Apple M2 Max, eldona kompilo. La rapideca tabelo estas prezentata kiel trabfluo, en unuoj de milionoj da operacoj laŭ sekundo — kian pli alta, tiun pli bona; la memortabelo plu estas kian pli malalta, tiun pli bona. La antaŭ-hasheita vojo ricevas `u64` jam kalkulitajn de la supra nivelo; la ihash-ŝlosila vojo komencas hashegi de la krudaj ŝlosilaj bajtoj.

<!-- BENCH:BEGIN -->

![Perecokomparo](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Realigo | Konstruo M ŝlosiloj/s | Trafo M demandoj/s | Mistrafo M demandoj/s |
| --- | ---: | ---: | ---: |
| xor_filter（antaŭhasho） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（kaŝmemora vido） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Realigo | bitoj/ŝlosilo | Misafirma-taso | Memo |
| --- | ---: | ---: | ---: |
| xor_filter（antaŭhasho） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Komparo de plurplatforma vektora akcelo

Reale testite per `cargo +nightly bench -p xor_filter --bench simd` sur Apple M2 Max (262144 ŝlosiloj, 100 000 serĉoj; la rezultoj de ĉiuj vektoraj kaj skalaj vojoj estas tute identaj):

- `FastLocalBloom` trafita: skale 197.35 M query/s, vektorale 368.69 M query/s, lote 405.07 M query/s
- `FastLocalBloom` ne trafita: skale 72.76 M query/s, vektorale 379.43 M query/s, lote 429.46 M query/s
- `Ribbon` 7-bit-a trafita: skale 22.09 M query/s, vektorale 93.79 M query/s, lote 110.89 M query/s
- `Ribbon` 7-bit-a ne trafita: skale 22.57 M query/s, vektorale 93.92 M query/s, lote 112.53 M query/s
- `Ribbon` 8-bit-a trafita: skale 26.56 M query/s, vektorale 175.78 M query/s, lote 247.82 M query/s
- `Ribbon` 8-bit-a ne trafita: skale 26.70 M query/s, vektorale 175.50 M query/s, lote 253.93 M query/s
- `Bf8` lota sondado: trafita 1046.87 M query/s, ne trafita 982.24 M query/s

"Antaŭ-hasheita" signifas, ke la enigo jam estas `u64` el `ihash::hash64`; la filtrilo faras nur unu bitan rotacion laŭ seed kaj ne kalkulas plenan hashon. Kiam kompare kun `xorf` kaj `xorfilter-rs`, rigardu ĉi tiun linion — tri el ili mezuras nur la filtrilon mem. "ihash ŝlosilo" enhavas la hash-koston por ĉiu ŝlosilo kaj reprezentas la tempon de la tuta ĉeno de la krudaj ŝlosilaj bajtoj ĝis la filtrilo.

La demandovajo por ĉiu ŝlosilo fiksas 3 indikilajn legojn, 3 XOR-ajn kaj unu komparon, sen iuj branĉoj. 4-voja grupdemando intermetas la 12 legojn; por malgrandaj partoj en L1, ĝi estas ĉirkaŭ 10% pli rapida ol po-unu demandoj.

Ĉe konstruo la indikilaro estas nuligita; nenomataj slotoj restas 0, kio forigas unu plenan plenigon de la tuta masivo. Konstrua malsukceso estas provata maksimume 1000 fojojn; ĉiu fojo nur restarigas la nombrilaron, la slotokupajn markojn kaj la indikilaron, sen nova memori-donigo.

Ĉe parta konstruo: 4K ŝlosiloj ĉirkaŭ 11 bitoj/ŝlosilo, 32K ŝlosiloj ĉirkaŭ 9.75 bitoj/ŝlosilo, 64K ŝlosiloj ĉirkaŭ 9.5 bitoj/ŝlosilo, 1M ŝlosiloj ĉirkaŭ 9.0 bitoj/ŝlosilo; la trabfluo de demandoj de 4K ĝis 64K estas preskaŭ senŝanĝa. Por kontinua stokado oni prenas 64K ŝlosilojn; per 4 KiB slotoj oni prenas 32K ŝlosilojn, la 3 KiB esplorfenestro kovras maksimume 2 slotojn, 64K ĉiam kovras 2 slotojn.

La komparo estas kun [xorf 0.13](https://crates.io/crates/xorf) kaj [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 kaj `xorfilter-rs` uzas la saman biblioteknomon; `fusefilter` 0.1.0 ne povas esti kompilata sur la nuna nightly; ambaŭ ne estas inkluditaj en la aŭtomataj bazlinioj.

`./bench.sh` liveras Criterion, legas `target/criterion`, generas SVG kaj anstataŭas la superajn tabelojn kaj bildojn. Se la alsendo malsukcesas, la loka dosiero `i18n/zh/bench.svg` estas konservata.

## Uzado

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

La sama ŝlosilo devas uzi la saman hashfunkcion ĉe skribado kaj demando. La ŝlosila interfaco fiksas la uzon de `ihash::hash64`. Se la supra nivelo jam kalkulis ĉi tiun hashon, uzu la antaŭ-hasheitan interfacion por reuzigi, evitante duan hashadon.

## Interfaco

### Konstruo

- `Bf8::from_keys(&keys)`: ricevas krudajn ŝlosilojn, interne hashejas per `ihash::hash64`, ordigas kaj forigas dublojn.
- `Bf8::try_from_hashes(&hash_li)`: ricevas hashojn en arbitra ordo, interne ordigas kaj forigas dublojn; konvena kiam la supra nivelo jam kalkulis la hashojn.
- `Bf8::from_sorted_hashes(&hashes)`: postulas strikte kreskan ordon, forigas la ordigon kaj kopion; konvena por hashoj jam ordinigitaj en la SST-konstrua fazo.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: rekonstruas posedatan filtrilon el priskribanto kaj indikiloj apartaj al la vokanto. La vokanto devas unue kontroli la eksteran crc32 kaj la longon.
- `Scratch::with_capacity(key_n)` rezervas reuzebleman provizoran spacon. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` reuzas la saman provizoran spacon, evitante reprovi memoron por peeling-masivo en ĉiu parto. La provizora spaco ne estas serialeja; pura konstrumasaĵo okupas ĉirkaŭ 26 B/ŝlosilo, kun hash-bufero ĉirkaŭ 34 B/ŝlosilo.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (aŭ `with_key_count_and_bits`): konstruilo de 64-bajta alineita bloka Bloom-filtro por unufoja flu-konstruado; alvoko de `push_hash` rekte metas bitojn sen kaŝmemorigi la kompletan haŝaron, `finish()` redonas `None` ĉe malplena enigaĵo, kaj `byte_len_for_keys` permesas anticipe taksi la alokecajn bajtojn.

### Demando

- `contains(hash)`: demandas jam-hasheitan `u64`, ne hashejas denove.
- `contains_key(key)`: demandas krudan ŝlosilon, interne hashejas per `ihash::hash64`.
- `contains_keys(keys, out)`: grupdemandas krudajn ŝlosilojn, ĉiu ŝlosilo estas hasheita nur unu fojon, 4-voje intermetita.
- `contains_batch(hashes, out)`: grupdemandas antaŭ-hasheitajn valorojn, rezultojn skribante en `out`.
- `contains_batch_vec(hashes)`: grupdemandas antaŭ-hasheitajn valorojn, revenigante novdonitan `Vec<bool>`.

La grupinterfacoj traktas nur la komunan antaŭparton de `keys` kaj `out`; entoj super tiu longo restas senŝanĝaj.

### Presto kaj rekonstruo

- `as_ref()`: nul-kopia presto de la filtrilo.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: rekonstruas vidon el priskribanto kaj indikilaj tranĉoj en kaŝbloketo, kontrolante nur la ĝisformaton kaj la longon.
- `Filter::from_parts` ricevas `Vec`, `Ref::from_parts` ricevas tranĉon; la unua posedas la indikilojn, la dua preston ilin.
- `desc()` revenigas `Desc`, `fingerprint_li()` revenigas la krudan indikilaron.

`Bf8`, `Bf16`, `Bf32`, `Bf64` estas kvar alivortoj por diversaj indikilaj larĝecoj. Defaŭlte oni uzas `Bf8`; se oni bezonas pli malaltan misafirmatan tason, oni uzas `Bf16`, ĉirkaŭ 18 bitoj/ŝlosilo, misafirma-taso ĉirkaŭ 0,0015%.

### Slotforma esplorado

La indikilaro de SST povas esti stokita en nerkontinuan 4 KiB brutajn slotojn. En tiu kazo oni ne konstruas `Ref`, sed rekte esploras per `Desc`:

- `Desc::probe::<T>(hash)` revenigas `Probe { fingerprint, index_li }`; la tri indicoj falas en tri kunsimplajn segmentojn, la fenestro estas `3 * seg_len`.
- La stoknivejo konvertas per `index * size_of::<T>()` al bajta ofso, dividas per `slot_bytes` por akiri la slotnombron kaj en-sloan ofson, kaj ŝarĝas nur la slotojn kovrantajn la fenestron (32K: kutime 1–2, 64K: maksimume 3); post crc-kontrolo de la slotoj, legas la tri indikilojn kaj faras XOR.
- `Desc::fingerprint_len()` revenigas la tutan indikilan nombron, uzata por kontroli la kovron de la slotoj.

Kun Bf8: parto de 32K ŝlosiloj havas `seg_len` = 1024, fenestron 3 KiB, maksimume 2 4-KiB slotojn; parto de 64K ŝlosiloj havas fenestron 6 KiB, ĉiam 2 slotojn (Bf16: fenestro 12 KiB, 3 slotojn).

### Metainformoj

- `len()`: nombro de enmetitaj hashoj.
- `is_empty()`: ĉu la filtrilo estas malplena.
- `bits_per_key()`: nombro da indikilaj bitoj por ŝlosilo.
- `bytes()`: bajtaro de la indikilaro, sen la ekstera kapo kaj kontrolsumo.

## Ekspozita formato

La filtrilo ne skribas kapon, nek magican nombron. La ekstera SST-paĝa sloteto responsas pri tipo, parta nombro, longo kaj crc32; do la samaj indikiloj povas esti metitaj en SST-paĝon, kaŝon aŭ mmap, sen neeco de denova deŝifrado.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: nombro de enmetitaj hashoj
- Indikilaro: `seg_count_len + 2 * seg_len` elementoj, larĝeco 8, 16, 32 aŭ 64 bitoj
- Bajto-ordo kaj kompleteco: decidata de la ekstera nivelo; skribo kaj lego devas kongrui

La indikilara longo estas unike determinata de la priskribanto. `seg_len` estas potenco de 2 ne malpli ol 4, maksimume 1048576; `seg_count_len` estas entera multoblo de `seg_len`.

Por malplena filtrilo `n` = 0, la indikilaro estas malplena; demandoj tamen restas eblaj.

## Konstrua malsukceso kaj difekto

La konstruo de Binary Fuse povas malsukcesi ĉe ekstremaj enigoj, revenigante `Error::BuildFailed`, sen paniko. Se la parta konstruo malsukcesas, oni dividas la parton duone kaj rekonstruas; se ĉio plu malsukcesas, tiu parto ne havos filtrilon, kaj la lega vojo demandas la datpaĝojn rekte. Oni ne reiras al Bloom.

Difekto de la indikila enhavo ne estas malkovrebla per ĝisforma kontrolo. La leganta flanko devas unue kontroli la eksteran crc32, poste voki `Ref::from_parts`; saltado de la kontrolo povas kaŭzi falan misjuĝon de ekzistanta ŝlosilo kiel ne-ekzistanta. Ĝisforma malkongruo revenigas `Error::InvalidLayout` aŭ `Error::LengthMismatch`.

La efektivigo dependas de [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) kaj [ihash](https://crates.io/crates/ihash), kiuj ĉiuj povas esti uzataj en `no_std`. Kiam la trajto `std` estas ŝaltita, `FastLocalBloom`, `FastBloom` kaj `Ribbon` aŭtomate aktivigas plurplatforman vektoran akcelon per `fearless_simd`; se ĝi ne estas ŝaltita, ili revenas al skalaj efektivigoj.

# xor_filter

Stöðugur Binary Fuse-sívari, notuður fyrir sívarlagsið á SST-hlutum í LSM.

Við ritskipun er lyklum hushað í `u64` til að reisa töflu; lestur svaraðir aðeins „ekki til staðar" eða „gæti verið til staðar", engin falsk neikvæð. 8-bita fingraför við 1 milljón lykla eru u.þ.b. 9 biti/lykill, villuleið hlutfall u.þ.b. 0,4%, þrír minni aðgangir við hverja forspurn.

Engin óháð `std`, aðeins `alloc`. Sívarinn er ekki sjálfskýrandi: lýsireitur, lykilafjöldi og fingrafartöfla er allt innihaldið; galdralíka, haus, byteskipun og prófsamansætti ber ytri SST-síðu slóð. Lesandinn getur beint lánan fingrafra úr hleðslublökkum án þess að afkóða allan sívarann.

## Aðgerð

1 milljón lykla, 100.000 forspurnir, Apple M2 Max, release-útgáfa. Hraðatöflun er táknuð með þvingu, einingin er milljón aðgerðir á sekúndu, hærra er betra; minnitöflun er samt lægra er betra. Forhush-radi tekur við `u64` sem ytri lags áðan reiknað, ihash-lykilradi byrjar á hushun frá frumlykli.

<!-- BENCH:BEGIN -->

![Samanburður aðgerða](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Gerð | Smíðu M lykla/s | Treffa M forspurnir/s | Mista M forspurnir/s |
| --- | ---: | ---: | ---: |
| xor_filter (forreiknað hash) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (skyndiminnissýn) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Gerð | biti/lykill | Villuleið hlutfall | Minni |
| --- | ---: | ---: | ---: |
| xor_filter (forreiknað hash) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Samanburður vektorhröðunar á tvöföldum vettvöngum

Prófað beint á Apple M2 Max með `cargo +nightly bench -p xor_filter --bench simd` (262144 lyklar, 100.000 fyrirspurnir; niðurstöður allra vektor- og skalarleiða eru nákvæmlega sömu):

- `FastLocalBloom`-samsvörun: skali 197.35 M query/s, vektor 368.69 M query/s, hópur 405.07 M query/s
- `FastLocalBloom`-ekki samsvörun: skali 72.76 M query/s, vektor 379.43 M query/s, hópur 429.46 M query/s
- `Ribbon` 7 bita samsvörun: skali 22.09 M query/s, vektor 93.79 M query/s, hópur 110.89 M query/s
- `Ribbon` 7 bita ekki samsvörun: skali 22.57 M query/s, vektor 93.92 M query/s, hópur 112.53 M query/s
- `Ribbon` 8 bita samsvörun: skali 26.56 M query/s, vektor 175.78 M query/s, hópur 247.82 M query/s
- `Ribbon` 8 bita ekki samsvörun: skali 26.70 M query/s, vektor 175.50 M query/s, hópur 253.93 M query/s
- `Bf8` hópskoðun: samsvörun 1046.87 M query/s, ekki samsvörun 982.24 M query/s

„Forhush" þýðir að inngangurinn er þegar `u64` frá `ihash::hash64`, sívarinn gerir aðeins eina bitasnúning eftir fræ, reiknar ekki fullan hush. Við samanburð á `xorf` og `xorfilter-rs` skoðið þessa línu, öll þrjú mæla aðeins sívarann sjálfan. „ihash-lykill" inniheldur hushkostnað fyrir hvern lykil og táknar tíma frá frumlykilbítum og inn í sívarann, frá enda og til enda.

Forspurnarradi hefur fastan þrír fingrafralestir, þrír XOR og einn samanburður fyrir hvern lykil, engin greining. 4-vega batch-forspurn krossar 12 lestir saman, smá hlutir í L1 eru um 10% hraðari en röðforspurnir.

Við smíðun er fingrafartöflun núllstillað, óúthlutaðar slóðir standast 0, sparar einni allri töflufyllingu. Endurnýting við smíðunaráfall er í mesta lagi 1000 sinnum, hver sinnum endurstillast aðeins talningartöfla, slóðarbrúksmerki og fingrafartöfla, engin endurúthlutun.

Við hlutasmiðun: 4K lyklar u.þ.b. 11 biti/lykill, 32K lyklar u.þ.b. 9,75 biti/lykill, 64K lyklar u.þ.b. 9,5 biti/lykill, 1M lyklar u.þ.b. 9,0 biti/lykill; forspurnarþvinga frá 4K til 64K breytist næstum ekki. Samfelld geymsla tekur 64K lykla; við geymslu í 4 KiB slóðum tekur 32K lykla, 3 KiB skoðunarvinda þekkur í mesta lagi 2 slóðir, 64K þekkur alltaf 2 slóðir.

Samanburðarhlutir eru [xorf 0.13](https://crates.io/crates/xorf) og [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 og `xorfilter-rs` nota sama líknafn, `fusefilter` 0.1.0 komið ekki við núverandi nightly, báðir eru ekki innifaldir í sjálfvirkjum mælingum.

`./bench.sh` keyr Criterion, les `target/criterion`, myndar SVG og skiptir út töflunni og myndinni hér að ofan. Vil á upplögun gildir, staðbundin skráin `i18n/zh/bench.svg` er geymd.

## Notkun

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

Sami lykill við rit og forspurn verður að nota sama hushfall. Lykilagjörv er föst við `ihash::hash64`. Ef ytri lags hefur þegar reiknað þetta hush, notið forhushagjörv til endurnýtingar og forðist aðra hushun.

## Agjörv

### Smíðun

- `Bf8::from_keys(&keys)`: tekur við frumlyklum, innri notar `ihash::hash64` hush, raðar og fjarlægir endurtekningar.
- `Bf8::try_from_hashes(&hash_li)`: tekur við hush í hvaða röð sem er, innri raðar og fjarlægir endurtekningar, hentugur þegar ytri lags hefur þegar reiknað hush.
- `Bf8::from_sorted_hashes(&hashes)`: krefst strauks jafnframa aukandi, sparar raðun og afrit, hentugur fyrir raðað hush úr SST-smíðatímabil.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: endurbyggir eigin sívarann úr lýsireiti og fingrafra kallarins. Kallandi verður fyrst að staðreyna ytri crc32 og lengd.
- `Scratch::with_capacity(key_n)`: úthlutar endurnýjanlegt skrifapleiti. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` endurnýta sama skrifapleiti, forðist endurtekin peilingaröð-úthlutun fyrir hvern hlut. Skrifapleiti er ekki raðrifið, hrein smíðunaröð u.þ.b. 26 B/lykill, með hush-buffur u.þ.b. 34 B/lykill.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (eða `with_key_count_and_bits`): 64-bíta stilltur blokkbúinn Bloom-smiður fyrir einferðarstreymisuppbyggingu; `push_hash` stillir bita beint án þess að geyma heilt hash-fylki, `finish()` skilar `None` þegar inntak er autt, og `byte_len_for_keys` má nota til að meta tilgreinda bítastærð fyrirfram.

### Forspurn

- `contains(hash)`: forspurnir þegar hushaða `u64`, hushar ekki aftur.
- `contains_key(key)`: forspurnir frumlykil, innri notar `ihash::hash64` hush.
- `contains_keys(keys, out)`: batch-forspurn frumlykla, hver lykill hushaður einu sinni, 4-vega krossaður.
- `contains_batch(hashes, out)`: batch-forspurn forhushgilda, niðurstöður skrifar í `out`.
- `contains_batch_vec(hashes)`: batch-forspurn forhushgilda, skilar nýtt úthluttuðu `Vec<bool>`.

Batch-agjörv vinna aðeins með sameiginlega forrit `keys` og `out`, ofanmarkaðir hlutir standast upphafleg gildi.

### Lán og endurbygging

- `as_ref()`: núllafrit lán af sívara.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: endurbyggir sýn úr lýsireiti og fingrafrahluta í hleðslublokk, staðreyndir aðeins uppdrátt og lengd.
- `Filter::from_parts` tekur `Vec`, `Ref::from_parts` tekur hlut; fyrra eiggir fingrafra, síðra lánar.
- `desc()` skilar `Desc`, `fingerprint_li()` skilar frum fingrafartöflu.

`Bf8`, `Bf16`, `Bf32`, `Bf64` eru nafngildi fyrir fjóra fingrafra breiddir. Sjálfgefin er `Bf8`; fyrir lægra villuleið hlutfall notið `Bf16`, u.þ.b. 18 biti/lykill, villuleið hlutfall u.þ.b. 0,0015%.

### Slóðaskoðun

Fingrafartöflur SST má geyma í ósamfelldum 4 KiB frumslóðum. Þá er ekki sett fram `Ref`, heldur notað `Desc` beint til skoðunar:

- `Desc::probe::<T>(hash)` skilar `Probe { fingerprint, index_li }`, þrír vísar falla innan þriggja samfelldra hluta, vinda er `3 * seg_len`.
- Geymslulagið notar `index * size_of::<T>()` til að útfæra bytaafvik, deilir svo með `slot_bytes` til að fá slóðanúmer og innan slóðar afvik, les aðeins slóðir sem þekkja yfir vinda (32K yfirleitt 1 til 2, 64K í mesta lagi 3), staðreyndir slóð crc og les þrír fingrafra og XOR.
- `Desc::fingerprint_len()` skilar heildarmagn fingrafra, notað til staðreyndar slóðarhlíðunar.

Fyrir Bf8 er `seg_len` 32K lykla hlutar 1024, vinda 3 KiB, þekkur í mesta lagi 2 af 4 KiB slóðum; 64K lykla hlutar vinda 6 KiB, þekkur alltaf 2 slóðir (Bf16 vinda 12 KiB, þekkur 3 slóðir).

### Frumupplýsingar

- `len()`: fjöldi innslitna husha.
- `is_empty()`: hvort sívarinn sé tómur.
- `bits_per_key()`: fingrafra bitar á lykil.
- `bytes()`: bytagjöld fingrafartöflu, án ytri hausa og prófsamansætti.

## Opinn möguleiki

Sívarinn skrir né haus né galdralíku. Ytri SST-síðu slóð ber kind, hlutanúmer, lengd og crc32, þannig að sömu fingrafra gefa í SST-síðu, hleðslu eða mmap án endurafkóðunar.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: fjöldi innslitna husha
- Fingrafartöfla: `seg_count_len + 2 * seg_len` hlutir, breidd 8, 16, 32 eða 64 bit
- Byteskipun og heild: ákvarðað af ytri lags, ritskipun og lestur verða að vera samræm

Lengd fingrafartöflu er eintöluð af lýsireiti. `seg_len` er 2 veldi ekki minna en 4, hámark 1048576; `seg_count_len` er heiltölumargföldun af `seg_len`.

Tómum sívara `n` er 0, fingrafartöfla er tóm, hvernig forspurnar.

## Smíðunaráfall og eyðileiðsla

Binary Fuse smíðun getur mistakist við endurta inngöngur, skilar `Error::BuildFailed`, ekki panic. Við hlutasmiðun misskiptir hlut í helminga og endurbyggir; mistakist enn, byggir hlutur ekki sívarann, lestarradi forspurnar gögnasíðu beint. Engin afturfærsla til Bloom.

Gervileiðsla fingrafra kemst ekki upp við uppdráttarstærð. Lesandi verður fyrst að staðreyna ytri crc32, síðan kalla `Ref::from_parts`; að sleppa staðreyndun getur rangt ályktað til staðar lykla sem ekki til staðar. Uppdráttarmismunur skilar `Error::InvalidLayout` eða `Error::LengthMismatch`.

Útfærslan er háð [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) og [ihash](https://crates.io/crates/ihash), sem öll styðja `no_std`. Þegar `std`-eiginleikinn er virkaður virkja `FastLocalBloom`, `FastBloom` og `Ribbon` sjálfkrafa vektorhröðun á tvöföldum vettvöngum með `fearless_simd`; annars fellið til skalarútfærslu.

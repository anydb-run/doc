# xor_filter

Statiese Binary Fuse-filter, vir gebruik deur LSM se SST-partisie-filtreerlaag.

Wanneer geskryf word, word sleutels na `u64` gehash om 'n tabel te bou; lees antwoord net “beslis nie teenwoordig nie” of “moontlik teenwoordig”, sonder vals negatiewes. 8-bis vingerafdrukke is ongeveer 9 bits/key by 1 miljoen sleutels, vals-positiewe koers ongeveer 0,4%, en 3 geheue-toegange per soektog.

Maak nie van `std` afhanklik nie, gebruik net `alloc`. Die filter is nie selfbeskrywend nie: die beskrywer, sleutelgetal en vingerafdrukskikking is die hele inhoud; magiese getal, kop, byteorde en kontrolesom word deur die buitenste SST-bladsleuf hanteer. Die leeskant kan vingerafdrukke in die kasblok direk leen, sonder om die hele filter te dekodeer.

## Prestasie

1 miljoen sleutels, 100 000 soektogte, Apple M2 Max, release-bou. Spoedtabel word as deurset voorgestel, in eenhede van miljoen bewerkings per sekonde, hoe hoër hoe beter; geheuetabel is steeds hoe laer hoe beter. Die vooraf-gehashte pad ontvang 'n `u64` wat die boonste laag reeds bereken het, die ihash key-pad begin hashing vanaf die rou sleutel.

<!-- BENCH:BEGIN -->

![Prestasievergelyking](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementering | Bou M sleutels/s | Treffer M soektogte/s | Misser M soektogte/s |
| --- | ---: | ---: | ---: |
| xor_filter（vooraf-hash） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（kas-aansig） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementering | bits/key | Vals-positiewe koers | Geheue |
| --- | ---: | ---: | ---: |
| xor_filter（vooraf-hash） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Vergelyking van platformoorskrydende vektorversnelling

Uitvoer met `cargo +nightly bench -p xor_filter --bench simd` op ’n Apple M2 Max (262 144 sleutels, 100 000 navrae; resultate van alle vektor- en skalêre paaie is volledig identies):

- `FastLocalBloom`-treffer: skalêr 197.35 M navrae/s, vektor 368.69 M navrae/s, batch 405.07 M navrae/s
- `FastLocalBloom`-mislukking: skalêr 72.76 M navrae/s, vektor 379.43 M navrae/s, batch 429.46 M navrae/s
- `Ribbon` 7-bit-treffer: skalêr 22.09 M navrae/s, vektor 93.79 M navrae/s, batch 110.89 M navrae/s
- `Ribbon` 7-bit-mislukking: skalêr 22.57 M navrae/s, vektor 93.92 M navrae/s, batch 112.53 M navrae/s
- `Ribbon` 8-bit-treffer: skalêr 26.56 M navrae/s, vektor 175.78 M navrae/s, batch 247.82 M navrae/s
- `Ribbon` 8-bit-mislukking: skalêr 26.70 M navrae/s, vektor 175.50 M navrae/s, batch 253.93 M navrae/s
- `Bf8`-batchondersoek: treffer 1046.87 M navrae/s, mislukking 982.24 M navrae/s

“Vooraf-gehash” beteken die invoer is reeds 'n `u64` van `ihash::hash64`; die filter doen net een bisrotasie volgens die seed en bereken nie weer die volledige hash nie. Kyk na hierdie ry wanneer met `xorf` en `xorfilter-rs` vergelyk word; al drie meet net die filter self. “ihash key” sluit die hashingkoste per sleutel in en verteenwoordig die end-tot-end tyd vanaf die rou sleutelbytes tot in die filter.

Die soekpad het per sleutel 'n vaste 3 vingerafdruklees, 3 XOR en een vergelyking, sonder vertakking. 4-rigting bondelsoektogte rangskik die 12 lesings ineengestrengel; klein partisies is ongeveer 10% vinniger as individuele soektogte wanneer dit in L1 is.

Tydens bou word die vingerafdrukskikking met nul geïnisialiseer; gleuwe wat nie toegewys is nie, bly 0, wat een volle skikkingvulling spaar. Bou misluk herprobeer hoogstens 1000 keer; elke keer word net die tel-skikking, gleufbesetting-merkers en vingerafdrukskikking teruggesit, sonder hertoewysing.

Tydens partisiebou is 4K sleutels ongeveer 11 bits/key, 32K sleutels ongeveer 9,75 bits/key, 64K sleutels ongeveer 9,5 bits/key, 1M sleutels ongeveer 9,0 bits/key; soekdeurset van 4K tot 64K bly basically onveranderd. Aaneenlopende berging kan 64K sleutels neem; wanneer in 4 KiB-gleuwe gestoor word, neem 32K sleutels, 'n 3 KiB-probeervenster strek oor hoogstens 2 gleuwe, en 64K strek altyd oor 2 gleuwe.

Vergelykingsobjekte is [xorf 0.13](https://crates.io/crates/xorf) en [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 en `xorfilter-rs` gebruik dieselfde biblioteeknaam; `fusefilter` 0.1.0 kan nie met die huidige nightly gebou word nie, en albei is nie by die outomatiese benchmark ingesluit nie.

`./bench.sh` voer Criterion uit, lees `target/criterion`, genereer SVG en vervang die tabel en prent hierbo. As die oplaai misluk, word die plaaslike lêer `i18n/zh/bench.svg` behou.

## Gebruik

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

Dieselfde sleutel moet tydens skryf en soek dieselfde hashfunksie gebruik. Die sleutelkoppelvlak gebruik vas `ihash::hash64`. As die boonste laag hierdie hash reeds bereken het, gebruik die vooraf-gehashte koppelvlak om dit te hergebruik en 'n tweede hash te vermy.

## Koppelvlak

### Bou

- `Bf8::from_keys(&keys)`: aanvaar rou sleutels en hash, sorteer en verwyder duplikate intern met `ihash::hash64`.
- `Bf8::try_from_hashes(&hash_li)`: aanvaar hashes in enige volgorde, sorteer en verwyder duplikate intern; geskik wanneer die boonste laag die hashes reeds bereken het.
- `Bf8::from_sorted_hashes(&hashes)`: vereis streng toenemende volgorde, spaar sortering en kopiëring, geskik vir hashes wat reeds in die SST-boufase georden is.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: herbou 'n owned-filter uit die beskrywer en vingerafdrukke wat die oproeper besit. Die oproeper moet eers die buitenste crc32 en lengte valideer.
- `Scratch::with_capacity(key_n)` reserveer herbuikbare tydelike berging. `from_keys_with`, `try_from_hashes_with` en `from_sorted_hashes_with` hergebruik dieselfde tydelike berging en vermy dat die peeling-skikking vir elke partisie hertoegewys word. Die tydelike berging word nie geserialiseer nie; die suiwer bou-skikking is ongeveer 26 B/key, en met hashbuffer ongeveer 34 B/key.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (of `with_key_count_and_bits`): ’n 64-baie-uitgeligte, blokgewyse Bloom-filterbouer wat vir stroomgebaseerde eenpass-konstruksie bedoel is; `push_hash` stel bits direk sonder om die volledige hash-tabel te kas, `finish()` gee `None` terug by leë invoer, en `byte_len_for_keys` kan vooraf gebruik word om die toewysingsgrootte in byte te skat.

### Soek

- `contains(hash)`: soek 'n reeds gehashte `u64`, en hash dit nie weer nie.
- `contains_key(key)`: soek 'n rou sleutel en hash dit intern met `ihash::hash64`.
- `contains_keys(keys, out)`: bondelsoek rou sleutels, elke sleutel word net een keer gehash, 4-rigting ineengestrengel.
- `contains_batch(hashes, out)`: bondelsoek vooraf-gehashte waarde; die resultaat word in `out` geskryf.
- `contains_batch_vec(hashes)`: bondelsoek vooraf-gehashte waarde en gee 'n nuut toegewysde `Vec<bool>` terug.

Die bondelkoppelvlak verwerk net die gemeenskaplike voorvoegsel van `keys` en `out`; inskrywings buite die voorvoegsel behou hul oorspronklike waarde.

### Leen en herbou

- `as_ref()`: leen die filter sonder kopiëring.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: herbou 'n aansig uit die beskrywer en vingerafdruk-snit in die kasblok, en valideer net uitleg en lengte.
- `Filter::from_parts` ontvang 'n `Vec`, `Ref::from_parts` ontvang 'n snit; eersgenoemde besit die vingerafdrukke, laasgenoemde leen dit.
- `desc()` gee `Desc` terug, `fingerprint_li()` gee die rou vingerafdrukskikking terug.

`Bf8`, `Bf16`, `Bf32`, `Bf64` is aliase vir vier vingerafdrukbreedtes. Die verstek is `Bf8`; gebruik `Bf16` wanneer 'n laer vals-positiewe koers nodig is, ongeveer 18 bits/key, vals-positiewe koers ongeveer 0,0015%.

### Gleufgebaseerde probe

Die SST se vingerafdrukskikking kan in nie-aaneenlopende 4 KiB-rougleuwe gestoor word. In hierdie geval word nie 'n `Ref` gebou nie; probeer direk met `Desc`:

- `Desc::probe::<T>(hash)` gee `Probe { fingerprint, index_li }` terug; die drie indekse val binne drie aaneenlopende segmente, en die venster is `3 * seg_len`.
- Die stoorlaag gebruik `index * size_of::<T>()` om die byte-offset te bereken, deel dan deur `slot_bytes` om die gleufnommer en gleuf-offset te kry, en laai net die gleuwe wat die venster dek (32K gewoonlik 1 tot 2, 64K hoogstens 3); na die gleuf-crc gevalideer is, word drie vingerafdrukke gelees en XOR toegepas.
- `Desc::fingerprint_len()` gee die totale aantal vingerafdrukke terug, vir validering van die gleufdekking.

Volgens Bf8 is die `seg_len` vir 'n 32K-sleutelpartisie 1024, die venster 3 KiB, en dit strek oor hoogstens 2 4 KiB-gleuwe; die venster vir 'n 64K-sleutelpartisie is 6 KiB en strek altyd oor 2 gleuwe (Bf16-venster 12 KiB, strek oor 3 gleuwe).

### Metainligting

- `len()`: die aantal ingevoegde hashes.
- `is_empty()`: of die filter leeg is.
- `bits_per_key()`: die aantal vingerafdruk-bisse per sleutel.
- `bytes()`: die aantal grepe in die vingerafdrukskikking, sonder die buitenste kop en kontrolesom.

## Blootgestelde formaat

Die filter skryf nie 'n kop of 'n magiese getal nie. Die buitenste SST-bladsleuf hanteer kind, partisienommer, lengte en crc32; daarom kan dieselfde vingerafdrukke in SST-bladsye, kas of mmap geplaas word sonder om weer te dekodeer.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: die aantal ingevoegde hashes
- Vingerafdrukskikking: `seg_count_len + 2 * seg_len` elemente, breedte 8, 16, 32 of 64 bis
- Byteorde en integriteit: deur die buitenste laag bepaal; skryf en lees moet ooreenstem

Die lengte van die vingerafdrukskikking word uniek deur die beskrywer bepaal. `seg_len` is 'n mag van 2 van nie minder as 4 nie, maksimum 1048576; `seg_count_len` is 'n heelgetalveelvoud van `seg_len`.

'n Leë filter het `n` gelyk aan 0 en 'n leë vingerafdrukskikking; dit kan steeds gesoek word.

## Boumislukking en korrupsie

Binary Fuse-bou kan onder uiterste invoer misluk en `Error::BuildFailed` teruggee, sonder om te panic. As partisiebou misluk, word die partisie in die helfte verdeel en herbou; as dit steeds misluk, word geen filter vir daardie partisie gebou nie, en die leespad soek direk in die databladsye. Daar word nie na Bloom teruggeval nie.

Beskadigde vingerafdrukinhoud kan nie deur uitlegvalidasie opgespoor word nie. Die leeskant moet eers die buitenste crc32 valideer en dan `Ref::from_parts` roep; om die validering oor te slaan kan 'n bestaande sleutel verkeerdelik as afwesig beskou word. 'n Uitleg wat nie ooreenstem nie, gee `Error::InvalidLayout` of `Error::LengthMismatch`.

Implementering is afhanklik van [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) en [ihash](https://crates.io/crates/ihash), wat almal in `no_std` gebruik kan word. Wanneer die `std`-kenmerk geaktiveer word, aktiveer `FastLocalBloom`, `FastBloom` en `Ribbon` outomaties kruisplatform-vektorversnelling via `fearless_simd`; wanneer dit nie geaktiveer word nie, val dit terug op 'n skalêre implementering.

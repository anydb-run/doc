# xor_filter

Statisk Binary Fuse-filter, for bruk i SST-partisjonsfilterlaget til LSM.

Ved skriving blir nøklane hasha til `u64` og tabellen bygd; ved lesing svarar han berre «finst ikkje» eller «kan finnast», og har ingen falske negativ. Eit 8-bits fingeravtrykk ved 1 million nøklar er om lag 9 bits/key, falsk positiv-rate om lag 0,4 %, og tre minnetilgangar per spørjing.

Ikkje avhengig av `std`, berre `alloc`. Filteret er ikkje sjølvskildrande: deskriptor, talet på nøklar og fingeravtrykksarrayet er alt innhaldet; magisk tal, hovud, byteorden og sjekksum blir handtert av den ytre SST-side-sloten. Lesesida kan låne fingeravtrykka direkte frå cache-blokka, utan å dekode heile filteret.

## Yting

1 million nøklar, 100 000 spørjingar, Apple M2 Max, release-bygg. Snøggleikstabellen viser gjennomstrøyming i millionar operasjonar per sekund, og høgare er betre; minnetabellen er framleis slik at lågare er betre. Førehash-stien tar imot `u64` som det øvre laget alt har rekna ut, medan ihash key-stien hashar frå rå nøklar.

<!-- BENCH:BEGIN -->

![Ytingssamanlikning](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementering | Bygging M keys/s | Treff M query/s | Bom M query/s |
| --- | ---: | ---: | ---: |
| xor_filter (førehands-hasha) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (cache-vising) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementering | bits/key | Falsk positiv-rate | Minne |
| --- | ---: | ---: | ---: |
| xor_filter (førehands-hasha) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Samanlikning av vektorakselerasjon på tvers av plattformar

Testa på Apple M2 Max med `cargo +nightly bench -p xor_filter --bench simd` (262 144 nøklar, 100 000 førespurnader; resultata frå alle vektor- og skalare stiar er heilt identiske):

- `FastLocalBloom` treff: skalar 197.35 M query/s, vektor 368.69 M query/s, batch 405.07 M query/s
- `FastLocalBloom` mistanntreff: skalar 72.76 M query/s, vektor 379.43 M query/s, batch 429.46 M query/s
- `Ribbon` 7-bitars treff: skalar 22.09 M query/s, vektor 93.79 M query/s, batch 110.89 M query/s
- `Ribbon` 7-bitars mistanntreff: skalar 22.57 M query/s, vektor 93.92 M query/s, batch 112.53 M query/s
- `Ribbon` 8-bitars treff: skalar 26.56 M query/s, vektor 175.78 M query/s, batch 247.82 M query/s
- `Ribbon` 8-bitars mistanntreff: skalar 26.70 M query/s, vektor 175.50 M query/s, batch 253.93 M query/s
- `Bf8` batchsondering: treff 1046.87 M query/s, mistanntreff 982.24 M query/s

«Førehash» tyder at inndataa alt er ein `u64` frå `ihash::hash64`; filteret gjer berre éin bitrotasjon etter seed og reknar ikkje ut heile hashen på nytt. Når du samanliknar med `xorf` og `xorfilter-rs`, sjå på denne rada; alle tre måler berre sjølve filteret. «ihash key» omfattar hash-kostnaden for kvar nøkkel og viser ende-til-ende-tida frå rå nøkkelbyte til filteret.

Spørjestien har alltid 3 fingeravtrykkslesingar, 3 XOR og éi samanlikning per nøkkel, utan forgreiningar. 4-vegs batch-spørjing flettar saman 12 lesingar og er om lag 10 % raskare enn spørjing éin for éin når små partisjonar ligg i L1.

Ved bygging blir fingeravtrykksarrayet nullinitialisert, og ikkje-tildelte slotar held fram med å vere 0, noko som sparer éi full array-fylling. Ved byggjefeil blir det prøvd på nytt opptil 1000 gonger; kvar gong blir berre teljearrayet, slot-opptaksflagg og fingeravtrykksarrayet nullstilte, utan ny tildeling.

Ved partisjonsbygging gir 4K nøklar om lag 11 bits/key, 32K nøklar om lag 9,75 bits/key, 64K nøklar om lag 9,5 bits/key og 1M nøklar om lag 9,0 bits/key; spørjegjennomstrøyminga er om lag uendra frå 4K til 64K. Kontinuerleg lagring kan ta 64K nøklar; ved lagring i 4 KiB-slotar tar ein 32K nøklar, eit 3 KiB-probevindauge spenner over maksimalt 2 slotar, og 64K spenner alltid over 2 slotar.

Samanlikningsobjekta er [xorf 0.13](https://crates.io/crates/xorf) og [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 og `xorfilter-rs` brukar same biblioteknamn; `fusefilter` 0.1.0 kan ikkje kompilerast på noverande nightly, og dei to er ikkje tekne med i den automatiske benchmarken.

`./bench.sh` køyrer Criterion, les `target/criterion`, genererer SVG og erstattar tabellane og biletet over. Viss opplastinga feilar, blir den lokale fila `i18n/zh/bench.svg` behalden.

## Bruk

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

Same nøkkel må bruke same hashfunksjon både ved skriving og spørjing. Nøkkelgrensesnittet brukar fast `ihash::hash64`. Viss det øvre laget alt har rekna ut denne hashen, går ein via førehash-grensesnittet og brukar han om att, for å unngå å hashe ein gong til.

## Grensesnitt

### Bygging

- `Bf8::from_keys(&keys)`: tar imot rå nøklar, og hashar, sorterer og fjernar duplikat internt med `ihash::hash64`.
- `Bf8::try_from_hashes(&hash_li)`: tar imot hash i vilkårleg rekkjefølgje, sorterer og fjernar duplikat internt; passar når det øvre laget alt har rekna ut hashen.
- `Bf8::from_sorted_hashes(&hashes)`: krev strengt aukande rekkjefølgje, sparer sortering og kopiering, og passar for hash som alt er ordna i SST-byggjefasen.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: byggjer opp att ein owned filter frå deskriptoren og fingeravtrykka som kallaren eig. Kallaren må først validere den ytre crc32-en og lengda.
- `Scratch::with_capacity(key_n)` førehandstildeler eit gjenbrukbart scratch-område. `from_keys_with`, `try_from_hashes_with` og `from_sorted_hashes_with` brukar same scratch-område om att, slik at peeling-arrayet ikkje blir tildelt på nytt for kvar partisjon. Scratch-området blir ikkje serialisert; rein byggje-array er om lag 26 B/key, med hash-buffer om lag 34 B/key.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (eller `with_key_count_and_bits`): ein byggjar for 64-byte-justerte, blokkvise Bloom-filter, laga for strømbasert éinpasskonstruksjon; kallar på `push_hash` set bitar direkte utan å bufre ei heilskapleg hashtabell, `finish()` returnerer `None` ved tomt inndata, og `byte_len_for_keys` kan brukast til å estimere det nødvendige talet på byte på førehand.

### Spørjing

- `contains(hash)`: spør etter ein `u64` som alt er hasha, og hashar ikkje på nytt.
- `contains_key(key)`: spør etter ein rå nøkkel og hashar internt med `ihash::hash64`.
- `contains_keys(keys, out)`: batch-spør etter rå nøklar, der kvar nøkkel berre blir hasha éin gong, 4-vegs interlært.
- `contains_batch(hashes, out)`: batch-spør etter førehasha verdiar, og skriv resultatet til `out`.
- `contains_batch_vec(hashes)`: batch-spør etter førehasha verdiar og returnerer ein nyallokert `Vec<bool>`.

Batch-grensesnittet handsamar berre den felles prefiksen til `keys` og `out`; oppføringar som går utover dette, held den opphavlege verdien.

### Låning og gjenoppbygging

- `as_ref()`: lånar filteret utan kopi.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: byggjer opp att ein vising frå deskriptoren og fingeravtrykksskiva i cache-blokka, og validerer berre oppsettet og lengda.
- `Filter::from_parts` tar imot `Vec`, `Ref::from_parts` tar imot ei skive; den første eig fingeravtrykka, den andre låner dei.
- `desc()` returnerer `Desc`, `fingerprint_li()` returnerer det rå fingeravtrykksarrayet.

`Bf8`, `Bf16`, `Bf32` og `Bf64` er alias for fire fingeravtrykksbreidder. Standard er `Bf8`; treng du lågare falsk positiv-rate, bruk `Bf16`, som er om lag 18 bits/key og har falsk positiv-rate om lag 0,0015 %.

### Slot-probing

Fingeravtrykksarrayet til SST kan liggje i usamanhengande råe 4 KiB-slotar. Då byggjer ein ikkje ein `Ref`, men probar direkte med `Desc`:

- `Desc::probe::<T>(hash)` returnerer `Probe { fingerprint, index_li }`; dei tre indeksane ligg i tre samanhengande segment, og vindauget er `3 * seg_len`.
- Lagringslaget reknar om med `index * size_of::<T>()` til byteoffset, deler så på `slot_bytes` og får slotnummer og offset i sloten, og lastar berre slotane som dekkjer vindauget (32K vanlegvis 1 til 2, 64K maksimalt 3), sjekkar slot-crc og les deretter tre fingeravtrykk og gjer XOR på dei.
- `Desc::fingerprint_len()` returnerer det totale talet på fingeravtrykk, og blir brukt til å validere slot-dekninga.

Med Bf8 har ein partisjon med 32K nøklar `seg_len` 1024, vindauge 3 KiB og spenner over maksimalt 2 slotar på 4 KiB; ein partisjon med 64K nøklar har vindauge 6 KiB og spenner alltid over 2 slotar (Bf16-vindauge 12 KiB spenner over 3 slotar).

### Metainformasjon

- `len()`: talet på innsette hash.
- `is_empty()`: om filteret er tomt.
- `bits_per_key()`: talet på fingeravtrykksbitar per nøkkel.
- `bytes()`: talet på byte i fingeravtrykksarrayet, utan ytre hovud og sjekksum.

## Eksponert format

Filteret skriv korkje hovud eller magisk tal. Den ytre SST-side-sloten har ansvaret for kind, partisjonsnummer, lengd og crc32, så same fingeravtrykk kan leggjast i SST-sider, cache eller mmap, utan å bli dekoda på nytt.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: talet på innsette hash
- Fingeravtrykksarray: `seg_count_len + 2 * seg_len` element, med breidd 8, 16, 32 eller 64 bitar
- Byteorden og integritet: blir avgjort av det ytre laget, og skriving og lesing må stemme overeins

Lengda på fingeravtrykksarrayet blir eintydig avgjord av deskriptoren. `seg_len` er ein toerpotens som ikkje er mindre enn 4, med maksimum 1048576; `seg_count_len` er eit heiltals multiplum av `seg_len`.

Eit tomt filter har `n` lik 0 og eit tomt fingeravtrykksarray, og kan framleis spørjast.

## Byggjefeil og korrupsjon

Binary Fuse-bygging kan feile ved ekstreme inndata og returnerer `Error::BuildFailed`, utan panic. Viss partisjonsbygginga feilar, blir partisjonen delt i to og bygd opp att; om det framleis feilar, blir det ikkje bygd noko filter for den partisjonen, og lesestien slår direkte opp i datasidene. Ein går ikkje tilbake til Bloom.

Skadd fingeravtrykksinnhald kan ikkje oppdagast med layout-validering. Lesesida må først validere den ytre crc32-en og deretter kalle `Ref::from_parts`; om ein hoppar over valideringa, kan ein nøkkel som finst, bli feilaktig vurdert til å ikkje finst. Uoverensstemmande layout returnerer `Error::InvalidLayout` eller `Error::LengthMismatch`.

Implementasjonen er avhengig av [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) og [ihash](https://crates.io/crates/ihash); alle kan brukast i `no_std`. Når `std`-funksjonaliteten er aktivert, aktiverer `FastLocalBloom`, `FastBloom` og `Ribbon` automatisk vektorakselerasjon på tvers av plattformar gjennom `fearless_simd`; elles fell dei tilbake på skalare implementasjonar.

# xor_filter

Statisk Binary Fuse-filter for filterlaget i SST-partisjoner i LSM.

Ved skriving hasher nøklene til `u64` for å bygge tabellen; lesing svarer kun med «finnes ikke» eller «kan finnes», ingen falske negative. 8-biters fingeravtrykk gir ca. 9 bits/nøkkel ved 1 million nøkler, en falsk positivrato på ca. 0,4 % og 3 minneaksesser per forespørsel.

Ingen avhengighet av `std`, kun `alloc`. Filtret er ikke selvbeskrivende: deskriptor, antall nøkler og fingeravtrykkssarray utgjør hele innholdet. Magisk tall, header, byteordning og kontrollsum håndteres av den ytre SST-sideseksjon. Lesesiden kan låne fingeravtrykk direkte fra cacheblokken uten å dekode hele filtret.

## Ytelse

1 million nøkler, 100 000 forespørsler, Apple M2 Max, release-bygging. Hastighetstabellen angir gjennomstrømning i millioner operasjoner per sekund, jo høyere jo bedre; minnetabellen er fortsatt lavere er bedre. Forh-hash-siden mottar allerede beregnet `u64` fra øvre laget, mens ihash-nøkkel-siden hasher fra rå nøkkelverdier.

<!-- BENCH:BEGIN -->

![Ytelsesammenligning](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementasjon | Bygge M nøkler/s | Treffer M forespørsler/s | Bom M forespørsler/s |
| --- | ---: | ---: | ---: |
| xor_filter (forhåndshashing) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (hurtigbufret visning) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementasjon | bits/nøkkel | Falsk positivrato | Minne |
| --- | ---: | ---: | ---: |
| xor_filter (forhåndshashing) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Sammenligning av plattformuavhengig vektorakselerasjon

Testet på Apple M2 Max med `cargo +nightly bench -p xor_filter --bench simd` (262 144 nøkler, 100 000 spørringer; resultatene for alle vektor- og skalarstier er nøyaktig identiske):

- `FastLocalBloom` treff: skalar 197,35 M query/s, vektor 368,69 M query/s, batch 405,07 M query/s
- `FastLocalBloom` mislunn: skalar 72,76 M query/s, vektor 379,43 M query/s, batch 429,46 M query/s
- `Ribbon` 7-bitt treff: skalar 22,09 M query/s, vektor 93,79 M query/s, batch 110,89 M query/s
- `Ribbon` 7-bitt mislunn: skalar 22,57 M query/s, vektor 93,92 M query/s, batch 112,53 M query/s
- `Ribbon` 8-bitt treff: skalar 26,56 M query/s, vektor 175,78 M query/s, batch 247,82 M query/s
- `Ribbon` 8-bitt mislunn: skalar 26,70 M query/s, vektor 175,50 M query/s, batch 253,93 M query/s
- `Bf8` batchutforsking: treff 1046,87 M query/s, mislunn 982,24 M query/s

«Forh-hash» betyr at inndataen allerede er et `u64` fra `ihash::hash64`; filtret utfører kun en bitrotasjon med seed og beregner ikke fullstendig hash. Ved sammenligning med `xorf` og `xorfilter-rs`, se denne raden – alle tre tester kun filtret selv. «Ihash-nøkkel» inkluderer hashing-kostnaden per nøkkel og representerer end-to-end tid fra rå nøkkelbytes til filtret.

Forespørselsbanen har fast 3 fingeravtrykklesninger, 3 XOR-operasjoner og én sammenligning per nøkkel, uten kondisjonale grener. 4-veis batchforespørsler interleverer 12 lesninger; små partisjoner i L1 er ca. 10 % raskere enn enkelvis forespørsler.

Ved bygging er fingeravtrykkssarray null-inialisert; ubrute slots beholdes som 0, noe som unngår en full array-fylling. Gjentatte bygging opptil 1000 ganger; hver gang nullstilles kun tellerarray, slot-besettelsesmarkører og fingeravtrykkssarray, uten ny allokering.

Ved partisjonsbygging: 4K nøkler ca. 11 bits/nøkkel, 32K nøkler ca. 9,75 bits/nøkkel, 64K nøkler ca. 9,5 bits/nøkkel, 1M nøkler ca. 9,0 bits/nøkkel; forespørselsgjennomstrømning fra 4K til 64K er stort sett uendret. Kontinuerlig lagring kan ta 64K nøkler; ved lagring i 4 KiB-slots tas 32K nøkler, 3 KiB-søkevinduet krysser maks 2 slots, 64K krysser alltid 2 slots.

Sammenligningsmål er [xorf 0.13](https://crates.io/crates/xorf) og [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 og `xorfilter-rs` bruker samme biblioteknavn; `fusefilter` 0.1.0 kan ikke kompileres på gjeldende nightly, begge er utelatt fra automatiske benchmark-tester.

`./bench.sh` kjører Criterion, leser `target/criterion`, genererer SVG og erstatter tabellen og bildet over. Ved opplastingsfeil beholdes `i18n/zh/bench.svg` lokalt.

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

Samme nøkkel må bruke samme hash-funksjon ved skriving og forespørsel. Nøkkelgrensesnittet bruker fast `ihash::hash64`. Hvis øvre laget allerede har beregnet denne hashen, bruk forh-hash-grensesnittet for gjenbruk og unngå en ny hashing.

## Grensesnitt

### Bygging

- `Bf8::from_keys(&keys)`: Mottar rå nøkler, hasher internt med `ihash::hash64`, sorterer og fjerner dupliserte.
- `Bf8::try_from_hashes(&hash_li)`: Mottar hash-verdier i vilkårlig rekkefølge, sorterer og fjerner dupliserte internt, egnet når øvre laget allerede har beregnet hash.
- `Bf8::from_sorted_hashes(&hashes)`: Krever strengt voksende rekkefølge, unngår sortering og kopiering, egnet når hash fra SST-byggfasen allerede er sortert.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: Bygger opp et eid filtre fra deskriptor og fingeravtrykk eiet av kalleren. Kalleren må først verifisere ytre crc32 og lengde.
- `Scratch::with_capacity(key_n)` reserverer gjenbruksbuffer. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` gjenbruker samme buffer og unngår gjentatt allokering av peeling-array for hver partisjon. Bufferen serialiseres ikke; rent bygg-array ca. 26 B/nøkkel, med hash-buffer ca. 34 B/nøkkel.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (eller `with_key_count_and_bits`): en Bloombasefilterbygger for strømbasert enkeltgjennomgang med 64-byte-justerte blokker; `push_hash` setter bitene direkte uten å hurtigbuffre en komplett hash-tabell, `finish()` returnerer `None` ved tomt inndata, og `byte_len_for_keys` kan brukes til å estimere antallet allokerte bytes på forhånd.

### Forespørsler

- `contains(hash)`: Forespør allerede hasjet `u64`, hasher ikke på nytt.
- `contains_key(key)`: Forespør rå nøkkel, hasher internt med `ihash::hash64`.
- `contains_keys(keys, out)`: Batchforespørsel av rå nøkler, hver nøkkel hasjes en gang, 4-veis interlevering.
- `contains_batch(hashes, out)`: Batchforespørsel av forh-hash-verdier, resultat skrives til `out`.
- `contains_batch_vec(hashes)`: Batchforespørsel av forh-hash-verdier, returnerer ny allokerende `Vec<bool>`.

Batch-grensesnittene behandler kun felles prefiks av `keys` og `out`; overskytende elementer beholdes i opprinnelig verdi.

### Låne og gjenoppbygge

- `as_ref()`: Låner filtret uten kopi.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: Bygger opp visning fra deskriptor og fingeravtrykksslice i cacheblokk, verifiserer kun layout og lengde.
- `Filter::from_parts` mottar `Vec`, `Ref::from_parts` mottar slice; den første eier fingeravtrykkene, den andre låner dem.
- `desc()` returnerer `Desc`, `fingerprint_li()` returnerer rå fingeravtrykkssarray.

`Bf8`, `Bf16`, `Bf32`, `Bf64` er alias for fire ulike fingeravtrykksbredder. Standard er `Bf8`; for lavere falsk positivrato bruk `Bf16`, ca. 18 bits/nøkkel, falsk positivrato ca. 0,0015 %.

### Slotsøk

Fingeravtrykkssarray i SST kan lagres i ikke-kontinuerlige 4 KiB rå-slots. Da bygges ikke `Ref`, men `Desc` brukes direkte for å søke:

- `Desc::probe::<T>(hash)` returnerer `Probe { fingerprint, index_li }`; de tre indeksene faller innen tre kontinuerlige segmenter, vinduet er `3 * seg_len`.
- Lagringssiden konverterer `index * size_of::<T>()` til byteforskyvning, dividerer med `slot_bytes` for å få slotnummer og innerslot-forskyvning, laster kun slots som dekker vinduet (32K vanligvis 1–2, 64K maks 3), verifiserer slot-crc og leser de tre fingeravtrykkene og XOR-er dem.
- `Desc::fingerprint_len()` returnerer totalt antall fingeravtrykk, brukt for å verifisere slotdekning.

Med Bf8 har en partisjon med 32K nøkler `seg_len` = 1024, vindu 3 KiB, krysser maks 2 4 KiB-slots; en partisjon med 64K nøkler har vindu 6 KiB, krysser alltid 2 slots (Bf16 har vindu 12 KiB, krysser 3 slots).

### Metainformasjon

- `len()`: Antall innsette hash.
- `is_empty()`: Om filtret er tomt.
- `bits_per_key()`: Antall fingeravtrykksbits per nøkkel.
- `bytes()`: Byte-størrelse på fingeravtrykkssarray, uten ytre header og kontrollsum.

## Eksponert format

Filtret skriver verken header eller magisk tall. Den ytre SST-sideseksjon håndterer kind, partisjonsnummer, lengde og crc32, slik at samme fingeravtrykk kan plasseres i SST-side, cache eller mmap uten gjentatt dekoding.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: Antall innsette hash
- Fingeravtrykkssarray: `seg_count_len + 2 * seg_len` elementer, bredde 8, 16, 32 eller 64 biter
- Byteordning og integritet: bestemmes av ytre lag, skriving og lesing må være konsistente

Fingeravtrykkssarrayens lengde er entydig bestemt av deskriptoren. `seg_len` er en 2-potens ≥ 4, maks 1048576; `seg_count_len` er et heltallsmultiplum av `seg_len`.

Tomt filtre har `n` = 0, tom fingeravtrykkssarray, kan fortsatt forespørres.

## Bygging feil og skade

Binary Fuse-bygging kan under ekstreme innganger feile, returnerer `Error::BuildFailed`, paniker ikke. Ved partisjonsbygging feil deles partisjonen på to og bygges på nytt; feiler den fortsatt, partisjonen får ikke filtre, lesebanen henter direkte fra datasiden. Faller ikke tilbake til Bloom.

Skadet fingeravtrykk-innhold kan ikke oppdages av layout-verifisering. Lesesiden må først verifisere ytre crc32, så kalle `Ref::from_parts`; å hople over verifisering kan feilaktig vurdere en eksisterende nøkkel som ikke-eksisterende. Ukonsistent layout returnerer `Error::InvalidLayout` eller `Error::LengthMismatch`.

Implementasjonen avhenger av [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) og [ihash](https://crates.io/crates/ihash), som alle kan brukes i `no_std`. Når `std`-funksjonaliteten er aktivert, aktiverer `FastLocalBloom`, `FastBloom` og `Ribbon` automatisk plattformuavhengig vektorakselerasjon via `fearless_simd`; ellers tilbakestilles de til skalarimplementasjoner.

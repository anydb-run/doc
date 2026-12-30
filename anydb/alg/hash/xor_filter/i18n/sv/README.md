# xor_filter

Statisk Binary Fuse-filter för LSM:s SST-partitionsfilterlager.

Vid skrivning hashasas nycklarna till `u64` och en tabell bygger. Vid läsning svaras antingen "finns definitivt inte" eller "kan finnas", utan falska negativa. 8-bitars fingraavtryck ger vid 1 miljon nycklar ca 9 bits/key, med en falsk-positivfrekvens på ca 0.4 %, och varje förfrågan kräver 3 minnesaccesser.

Beroende inte av `std`, använder endast `alloc`. Filtret är inte självbeskrivande: deskriptor, nyckelantal och fingraavtrycksarray utgör allt innehåll, medan magiskt tal, huvud, byteordning och kontrollsumma hanteras av det omgivande SST-sideslot. Läsänden kan direkt låna fingraavtrycken i cacheblocket utan att behöva avkoda hela filtret.

## Prestanda

1 miljon nycklar, 100 000 förfrågningar, Apple M2 Max, release-bygg. Hastighetstabellen anges som genomsnitt i miljoner operationer per sekund – högre är bättre; minnestabellen förblir lägre är bättre. Den förhasade sökvägen tar emot redan beräknade `u64`-värden från överliggande lager, medan ihash-nysckelsökvägen börjar haisha från rånyckeln.

<!-- BENCH:BEGIN -->

![Prestandajämförelse](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementering | Bygg M keys/s | Träff M query/s | Miss M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（förhashning） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（cache-vy） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementering | bits/key | Falsk-positivfrekvens | Minne |
| --- | ---: | ---: | ---: |
| xor_filter（förhashning） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Jämförelse av plattformsoberoende vektoracceleration

Testat på Apple M2 Max med `cargo +nightly bench -p xor_filter --bench simd` (262144 nycklar, 100 000 sökningar; resultaten för alla vektor- och skalära vägar är exakt desamma):

- `FastLocalBloom` träff: skalär 197,35 M sökningar/s, vektor 368,69 M sökningar/s, batch 405,07 M sökningar/s
- `FastLocalBloom` miss: skalär 72,76 M sökningar/s, vektor 379,43 M sökningar/s, batch 429,46 M sökningar/s
- `Ribbon` 7 bitar, träff: skalär 22,09 M sökningar/s, vektor 93,79 M sökningar/s, batch 110,89 M sökningar/s
- `Ribbon` 7 bitar, miss: skalär 22,57 M sökningar/s, vektor 93,92 M sökningar/s, batch 112,53 M sökningar/s
- `Ribbon` 8 bitar, träff: skalär 26,56 M sökningar/s, vektor 175,78 M sökningar/s, batch 247,82 M sökningar/s
- `Ribbon` 8 bitar, miss: skalär 26,70 M sökningar/s, vektor 175,50 M sökningar/s, batch 253,93 M sökningar/s
- `Bf8` batchsökning: träff 1046,87 M sökningar/s, miss 982,24 M sökningar/s

"Förhasat" betyder att indata redan är en `u64` från `ihash::hash64`; filtret utför endast en bitrotation enligt seed och beräknar inte ett fullständigt hasha. Vid jämförelse med `xorf` och `xorfilter-rs` – se denna rad, alla tre mäter endast filtret i sig. "ihash-nysckel" inkluderar hashakosten per nyckel och representerar den end-to-end tidsåtgång från rånyckelbyte till filtret.

Sökvägen utför per nyckel 3 fingraavtryksläsningar, 3 XOR-operationer och en jämförelse, utan grenar. 4-vägsbatchförfrågningar väver ihop 12 läsningar och är ca 10 % snabbare än sekvensiella förfrågningar när små partitioner ligger i L1.

Vid byggnation initialiseras fingraavtrycksarrayen med noll; oallokera slot förblir 0, vilket sparar en full arraypåfyllning. Vid bygfelåtgång, upp till 1000 försök, återställs varje gång enbart räknearray, slot-besättningsmarkering och fingraavtrycksarrayn, utan omallokering.

Vid partitionsbyggnation ger 4K nycklar ca 11 bits/key, 32K nycklar ca 9.75 bits/key, 64K nycklar ca 9.5 bits/key, 1M nycklar ca 9.0 bits/key; frågegenomsnitt från 4K till 64K är i princip oförändrat. Kontinuerlig lagring fungerar bäst med 64K nycklar; vid lagring i 4 KiB-slot, använd 32K nycklar, 3 KiB undersökningsfönstret kan spåna högst 2 slot, medan 64K alltid spänner över 2 slot.

Jämförelseobjekt är [xorf 0.13](https://crates.io/crates/xorf) och [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 och `xorfilter-rs` använder samma biblioteksnamn; `fusefilter` 0.1.0 kan inte kompileras med aktuell nightly, och båda exkluderas från automatiska benchmark.

`./bench.sh` kör Criterion, läser `target/criterion`, genererar SVG och byter ut tabellen och bilden ovan. Vid uploadfel bevaras lokal fil `i18n/zh/bench.svg`.

## Användning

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

Samma nyckel måste använda samma hashfunktion vid skrivning och förfrågan. Nyckelgränssnittet är fixerat till `ihash::hash64`. Om överliggande lager redan har beräknat detta hasha, använd den förhasade gränssnittet för återanvändning och undvik ett andra hasha.

## Gränssnitt

### Bygg

- `Bf8::from_keys(&keys)`: tar emot rånycklar, internalt hashasas med `ihash::hash64`, sorteras och dedupliceras.
- `Bf8::try_from_hashes(&hash_li)`: tar emot hasha i godtycklig ordning, internalt sorteras och dedupliceras, lämpat när överliggande lager redan har beräknat hasha.
- `Bf8::from_sorted_hashes(&hashes)`: kräver strikt ökande ordning, sparar sortering och kopiering, lämpat för hasha som redan är ordnade vid SST-byggnation.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: återskapar ägt filter från anropande parts deskriptor och fingraavtryck. Anroparen måste först verifiera yttre crc32 och längd.
- `Scratch::with_capacity(key_n)` reserverar återanvändbar tillfällig lagring. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` återanvänder samma tillfällig lagring och undviker att varje partition allokerar peeling-array på nytt. Tillfällig lagring serialiseras inte; rena byggarray upptar ca 26 B/key, med hasha-buffert ca 34 B/key.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (eller `with_key_count_and_bits`): en 64-byte-justerad, blockbaserad Bloom-filterbyggare avsedd för strömbaserad engångskonstruktion; `push_hash` sätter bitar direkt utan att cachelagra en komplett hash-tabell, och `finish()` returnerar `None` vid tom indata. `byte_len_for_keys` kan användas för att i förväg uppskatta det antal byte som krävs för allokering.

### Förfrågan

- `contains(hash)`: frågar ett redan hasihat `u64`, harhasar inte igen.
- `contains_key(key)`: frågar rå nyckel, internalt hashasas med `ihash::hash64`.
- `contains_keys(keys, out)`: batchfråga rå nycklar, varje nyckel hashasas en gång, 4-vägs vävt.
- `contains_batch(hashes, out)`: batchfråga förhasade värden, resultat skrivs till `out`.
- `contains_batch_vec(hashes)`: batchfråga förhasade värden, returnerar nyallokerad `Vec<bool>`.

Batchgränssnitten hanterar endast gemensamt prefix för `keys` och `out`; överskridande poster behåller ursprunglig värde.

### Låning och återuppbyggnad

- `as_ref()`: nollkopia låning av filtret.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: återskapar synpunkt från deskriptor och fingraavtryckssegment i cacheblocket, verifierar endast layout och längd.
- `Filter::from_parts` tar emot `Vec`, `Ref::from_parts` tar emot segment; förstnämnd äger fingraavtrycken, sistnämnd lånar dem.
- `desc()` returnerar `Desc`, `fingerprint_li()` returnerar rå fingraavtrycksarray.

`Bf8`, `Bf16`, `Bf32`, `Bf64` är alias för fyra olika fingraavtrycksbredder. Standard är `Bf8`; vid behov av lägre falsk-positivfrekvens, använd `Bf16`, ca 18 bits/key, falsk-positivfrekvens ca 0.0015 %.

### Slot-baserad undersökning

SST:s fingraavtrycksarray kan lagras i diskontinuerliga 4 KiB råslot. I detta fall bygger man inte `Ref`, utan undersöker direkt med `Desc`:

- `Desc::probe::<T>(hash)` returnerar `Probe { fingerprint, index_li }`, tre index faller inom tre konsekutiva segment, fönstret är `3 * seg_len`.
- Lagringslaget omvandlar med `index * size_of::<T>()` till byteavstånd, dividerar sedan med `slot_bytes` för att få slotnummer och innerslotavstånd, läser endast slot som täcker fönstret (32K vanligtvis 1 till 2, 64K högst 3), verifierar slot-crc och läser de tre fingraavtrycken och XOR.
- `Desc::fingerprint_len()` returnerar totalt antal fingraavtryck, används för att verifiera slot-täckningsområde.

Med Bf8: en partition med 32K nycklar har `seg_len` 1024, fönster 3 KiB, spänner högst över 2 st 4 KiB slot; en partition med 64K nycklar har fönster 6 KiB, spänner alltid över 2 slot (Bf16 fönster 12 KiB, spänner över 3 slot).

### Metadata

- `len()`: antal infogade hasha.
- `is_empty()`: om filtret är tomt.
- `bits_per_key()`: antal fingraavtrycksbiter per nyckel.
- `bytes()`: byteantal i fingraavtrycksarrayn, exkluderar yttre huvud och kontrollsumma.

## Exponerat format

Filtret skriver inte huvud eller magiskt tal. Det yttre SST-sideslot hanterar kind, partitionsnummer, längd och crc32, varför samma fingraavtrycksskik kan placeras i SST-sidor, cache eller mmap utan ytterligare avkodning.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: antal infogade hasha
- Fingraavtrycksarray: `seg_count_len + 2 * seg_len` element, bredd 8, 16, 32 eller 64 bitar
- Byteordning och integritet: bestäms av yttre lagret, skrivning och läsning måste vara konsekventa

Fingraavtrycksarrayns längd bestäms entydigt av deskriptorn. `seg_len` är en potens av 2 >= 4, max 1048576; `seg_count_len` är en heltalsmultipel av `seg_len`.

Tomt filter har `n` = 0, fingraavtrycksarrayn är tom, kan fortfarande förfrågas.

## Byggfel och skada

Binary Fuse-bygg kan misslyckas vid extrema indata, returnerar `Error::BuildFailed`, paniceras inte. Vid partitionsbyggfel, delas partitionen i hälften och byggs om; misslyckas fortfarande, bygger partitionen inte filter, lässökvägen går direkt till datasidor. Inget fallback till Bloom.

Fingraavtrycksinnehållsskador upptäcks inte genom layoutverifiering. Läsänden måste först verifiera yttre crc32, sedan anropa `Ref::from_parts`; om verifiering hopps, kan existerande nycklar felaktigt klassificeras som icke-existerande. Layoutinkongruens returnerar `Error::InvalidLayout` eller `Error::LengthMismatch`.

Implementationen är beroende av [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) och [ihash](https://crates.io/crates/ihash), vilka alla kan användas i `no_std`. När `std`-funktionen är aktiverad använder `FastLocalBloom`, `FastBloom` och `Ribbon` automatiskt plattformsoberoende vektoracceleration via `fearless_simd`; annars faller de tillbaka på skalär implementering.

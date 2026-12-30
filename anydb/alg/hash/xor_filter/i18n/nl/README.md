# xor_filter

Statische Binary Fuse-filter voor de SST-partitiefilterlaag in LSM.

Bij het schrijven worden sleutels gehasht naar `u64` om de tabel op te bouwen; bij het lezen wordt alleen geantwoord "zeker niet aanwezig" of "mogelijk aanwezig", zonder false negatives. 8-bit-fingerprints bij 1 miljoen sleutels komen neer op circa 9 bits/sleutel, met een vals-positieve ratio van circa 0,4%, en 3 geheugentoegangen per query.

Geen afhankelijkheid van `std`, alleen `alloc`. De filter is niet zelfbeschrijvend: descriptor, sleutelaantal en fingerprintarray vormen de volledige inhoud. Magische getallen, headers, bytevolgorde en controlesommen zijn de verantwoordelijkheid van de externe SST-pagina'slot. De leeslaag kan direct fingers uit cacheblokken lenen zonder de volledige filter te decoderen.

## Prestaties

1 miljoen sleutels, 100.000 queries, Apple M2 Max, release-build. De snelheidstabel toont doorvoer in miljoenen operaties per seconde (hoger is beter); in de geheugentabel is lager beter. Het vooraf-gehashte pad ontvangt `u64`-waarden die door de bovenlaag al zijn berekend; het ihash key-pad begint met het hashen van de ruwe sleutels.

<!-- BENCH:BEGIN -->

![Prestatievergelijking](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementatie | Bouwen M sleutels/s | Hit M query/s | Miss M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（vooraf hashen） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（cacheweergave） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementatie | bits/sleutel | Vals-positieve ratio | Geheugen |
| --- | ---: | ---: | ---: |
| xor_filter（vooraf hashen） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Vergelijking van cross-platform vectorversnelling

Gemeten op een Apple M2 Max met `cargo +nightly bench -p xor_filter --bench simd` (262144 sleutels, 100.000 queries; de resultaten van alle vector- en scalaire paden zijn volledig identiek):

- `FastLocalBloom`-treffer: scalair 197,35 M query/s, vector 368,69 M query/s, batch 405,07 M query/s
- `FastLocalBloom`-geen treffer: scalair 72,76 M query/s, vector 379,43 M query/s, batch 429,46 M query/s
- `Ribbon` 7-bit treffer: scalair 22,09 M query/s, vector 93,79 M query/s, batch 110,89 M query/s
- `Ribbon` 7-bit geen treffer: scalair 22,57 M query/s, vector 93,92 M query/s, batch 112,53 M query/s
- `Ribbon` 8-bit treffer: scalair 26,56 M query/s, vector 175,78 M query/s, batch 247,82 M query/s
- `Ribbon` 8-bit geen treffer: scalair 26,70 M query/s, vector 175,50 M query/s, batch 253,93 M query/s
- `Bf8`-batchdetectie: treffer 1046,87 M query/s, geen treffer 982,24 M query/s

"Vooraf-gehasht" betekent dat de invoer al een `u64` van `ihash::hash64` is; de filter voert alleen één bitrotatie op basis van de seed uit en berekent geen volledige hash meer. Bij vergelijking met `xorf` en `xorfilter-rs` is dit de relevante rij, alle drie testen uitsluitend de filter zelf. "ihash key" omvat de hashing-kosten per sleutel en staat voor de end-to-end-duur van de ruwe sleutelbytes tot de filter.

Het querypad voert per sleutel exact 3 fingerprint-lezingen, 3 XOR-bewerkingen en 1 vergelijking uit, zonder branch. 4-weg batchqueries wisselen 12 lezingen af en zijn bij kleine partitions in de L1-cache ongeveer 10% sneller dan per-item queries.

Bij het bouwen wordt het fingerprintarray tot nul geïnitialiseerd; niet-toegewezen slots blijven 0, waardoor een volledige arrayvul wordt bespaard. Bij mislukte bouw wordt maximaal 1000 keer opnieuw geprobeerd, waarbij telkens uitsluitend het countarray, de slotbezettingsvlaggen en het fingerprintarray worden gereset, zonder herallocatie.

Bij het bouwen van partitions: 4K sleutels geven circa 11 bits/sleutel, 32K circa 9.75 bits/sleutel, 64K circa 9.5 bits/sleutel, 1M circa 9.0 bits/sleutel; de query-doorvoer van 4K tot 64K is vrijwel constant. Bij opeenvolgende opslag is 64K sleutels haalbaar; bij opslag per 4 KiB slot is 32K sleutels de limiet, met een 3 KiB probeervenster dat maximaal over 2 slots loopt; 64K loopt altijd over 2 slots.

De vergelijkingsdoelen zijn [xorf 0.13](https://crates.io/crates/xorf) en [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 en `xorfilter-rs` delen dezelfde librarijnaam; `fusefilter` 0.1.0 kan niet gecompileerd worden op de huidige nightly. Beide zijn niet opgenomen in de automatische benchmarks.

`./bench.sh` voert Criterion uit, leest `target/criterion`, genereert een SVG en vervangt de hierbovenstaande tabellen en afbeelding. Bij een mislukte upload wordt het lokale bestand `i18n/zh/bench.svg` behouden.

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

Dezelfde sleutel moet bij zowel schrijven als queryen dezelfde hashfunctie gebruiken. Het sleutelinterface is vast gekoppeld aan `ihash::hash64`. Als de bovenlaag deze hash al heeft berekend, gebruik dan de vooraf-gehashte interface voor hergebruik en vermijd zo een tweede hashing.

## Interface

### Bouwen

- `Bf8::from_keys(&keys)`: accepteert ruwe sleutels, interne hashing met `ihash::hash64`, sorteren en deduplicatie.
- `Bf8::try_from_hashes(&hash_li)`: accepteert hashes in willekeurige volgorde, interne sortering en deduplicatie, geschikt voor situaties waarin de bovenlaag de hashes al heeft berekend.
- `Bf8::from_sorted_hashes(&hashes)`: vereist strikt stijgend, bespaart sortering en kopie, geschikt voor hashes die al gesorteerd zijn in de SST-bouwfase.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: herbouwt een owned filter uit door de aanroeper bezeten descriptor en fingerprints. De aanroeper moet eerst de externe crc32 en lengte verifiëren.
- `Scratch::with_capacity(key_n)` reserveert herbruikbare tijdelijke opslag. `from_keys_with`, `try_from_hashes_with` en `from_sorted_hashes_with` hergebruiken dezelfde tijdelijke opslag, waardoor herhaalde allocatie van peeling-arrays per partition wordt vermeden. Tijdelijke opslag wordt niet geserialiseerd; de pure bouwarrays zijn circa 26 B/sleutel, inclusief hash-buffers circa 34 B/sleutel.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (of `with_key_count_and_bits`): een 64-byte-uitgelijnde, bloksgewijze Bloom-filterbuilder voor gestroomde eenmalige constructie; `push_hash` zet bits direct zonder de volledige hasharray te cachen, en `finish()` geeft `None` terug bij lege invoer. Het benodigde aantal allocatiebytes kan vooraf worden geschat met `byte_len_for_keys`.

### Query

- `contains(hash)`: queryt een al-gehashte `u64`, geen verdere hashing.
- `contains_key(key)`: queryt een ruwe sleutel, interne hashing met `ihash::hash64`.
- `contains_keys(keys, out)`: batchquery van ruwe sleutels, elke sleutel wordt slechts één keer gehasht, 4-weg geïntervalleerd.
- `contains_batch(hashes, out)`: batchquery van vooraf-gehashte waarden, resultaat wordt naar `out` geschreven.
- `contains_batch_vec(hashes)`: batchquery van vooraf-gehashte waarden, geeft een nieuw toegewezen `Vec<bool>` terug.

Batchinterfaces verwerken alleen de gemeenschappelijke prefix van `keys` en `out`; overloop-items behouden hun oorspronkelijke waarde.

### Borrowing en herbouwen

- `as_ref()`: zero-copy borrow van de filter.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: herbouwt een view uit descriptor en fingerprint-slices uit cacheblokken, verifieert alleen layout en lengte.
- `Filter::from_parts` neemt een `Vec` aan, `Ref::from_parts` neemt een slice aan; de eerste bezit de fingerprints, de tweede leent ze.
- `desc()` geeft `Desc` terug, `fingerprint_li()` geeft het ruwe fingerprintarray terug.

`Bf8`, `Bf16`, `Bf32` en `Bf64` zijn aliassen voor de vier fingerprint-breedtes. Standaard wordt `Bf8` gebruikt; voor een lagere vals-positieve ratio wordt `Bf16` gebruikt, circa 18 bits/sleutel, vals-positieve ratio circa 0,0015%.

### Slotprobing

Het fingerprintarray van SST kan opgeslagen worden in niet-continue 4 KiB-ruwe slots. In dat geval wordt geen `Ref` geconstrueerd; er wordt direct geprobt met `Desc`:

- `Desc::probe::<T>(hash)` geeft `Probe { fingerprint, index_li }` terug; de drie indices vallen binnen drie opeenvolgende segmenten, met een venster van `3 * seg_len`.
- De opslaglaag gebruikt `index * size_of::<T>()` voor de byte-offset, deelt daarna door `slot_bytes` om het slotnummer en de intra-slot-offset te krijgen, laadt uitsluitend de slots die het venster dekken (32K doorgaans 1 tot 2, 64K maximaal 3), verifieert de slot-crc en leest vervolgens drie fingerprints die ge-XOR'd worden.
- `Desc::fingerprint_len()` geeft het totale aantal fingerprints terug, gebruikt voor het verifiëren van de slotdekking.

Voor Bf8: een partition van 32K sleutels heeft `seg_len` van 1024, venster 3 KiB, maximaal over 2 slots van 4 KiB; een partition van 64K sleutels heeft venster 6 KiB, altijd over 2 slots (Bf16 venster 12 KiB, over 3 slots).

### Metadata

- `len()`: aantal ingevoerde hashes.
- `is_empty()`: of de filter leeg is.
- `bits_per_key()`: aantal bits per sleutel voor fingerprints.
- `bytes()`: aantal bytes in het fingerprintarray, exclusief externe headers en controlesommen.

## Externe opmaak

De filter schrijft geen headers en geen magische getallen. De externe SST-pagina'slot is verantwoordelijk voor kind, partitionnummer, lengte en crc32; dezelfde fingerprints kunnen daarom in een SST-pagina, cache of mmap worden geplaatst zonder opnieuw te decoderen.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: aantal ingevoerde hashes
- Fingerprintarray: `seg_count_len + 2 * seg_len` elementen, breedte 8, 16, 32 of 64 bits
- Bytevolgorde en integriteit: bepaald door de externe laag, schrijven en lezen moeten overeenkomen

De lengte van het fingerprintarray is uniek bepaald door de descriptor. `seg_len` is een macht van 2, minimaal 4, maximaal 1048576; `seg_count_len` is een geheelvoudig veelvoud van `seg_len`.

Een lege filter heeft `n` = 0, het fingerprintarray is leeg, queryen is nog steeds mogelijk.

## Bouwfalen en corruptie

Binary Fuse-bouwen kan bij extreme invoer mislukken en `Error::BuildFailed` teruggeven, zonder panick. Bij een mislukte partition-bouw wordt de partition in tweeën gesplitst en herbouwd; mislukt dat dan wordt voor die partition geen filter gebouwd en gaat de leespada direct naar de datapagina's. Geen terugval naar Bloom.

Corruptie in de fingerprint-inhoud kan niet worden opgespord via layoutverificatie. De leeslaag moet eerst de externe crc32 verifiëren voordat `Ref::from_parts` wordt aangeroepen; overslaan van de verificatie kan leiden tot het foute oordeel dat een bestaande sleutel niet aanwezig is. Een inconsistent layout geeft `Error::InvalidLayout` of `Error::LengthMismatch` terug.

De implementatie is afhankelijk van [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) en [ihash](https://crates.io/crates/ihash), die allemaal in `no_std` gebruikt kunnen worden. Wanneer de `std`-feature is ingeschakeld, gebruiken `FastLocalBloom`, `FastBloom` en `Ribbon` via `fearless_simd` automatisch cross-platform vectorversnelling; anders wordt teruggevallen op de scalaire implementatie.

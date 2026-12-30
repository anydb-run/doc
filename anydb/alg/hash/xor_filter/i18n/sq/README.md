# xor_filter

Filter i statik Binary Fuse, i përdorur për shtresën e filtrimit të particioneve SST në LSM.

Gjatë shkruarjes, kyçet heshohen në `u64` për të ndërtuar tabelën; leximi përgjigjet vetëm "s'ekziston me siguri" ose "mund të ekzistojë", pa fals-negativë. 8 bitë gjen për 1 milion kyç rreth 9 bits/key, tasa fals-pozitive rreth 0.4%, çdo kërkesë 3 akses në memorie.

Nuk varet nga `std`, përdor vetëm `alloc`. Filteri nuk vetëpërshkruhet: deskriptori, numri i kyçeve dhe varga e gjenve përbëjnë të gjitha të dhënat; magjiku, koka, urdhrimi i byte-ve dhe kontrolli i shumës janë përgjegjësi e slllossës së jashtme të faqes SST. Ana e leximit mund t'i përdorë direkt gjenët nga blloku i kësashit pa e dekoduar të gjithë filterin.

## Performanca

1 milion kyç, 100 mijë kërkesa, Apple M2 Max, ndërtim release. Tabela e shpejtësisë përdor përpunueshmëri, njësi: milion operacione sekondor, sa më lart aq më mirë; tabela e memorisë mbetet sa më poshtë aq më mirë. Rruga e pre-hash merr `u64` të llogaritur më parë nga shtresa e sipërme, rruga e kyçit ihash fillon hash nga kyçi i papërpunuar.

<!-- BENCH:BEGIN -->

![Krahasimi i performancës](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Zbatim | Ndërtim M kyç/s | Goditje M kërkesa/s | Pa goditje M kërkesa/s |
| --- | ---: | ---: | ---: |
| xor_filter（para-hash） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（pamje e cache-it） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Zbatim | bits/key | Tasa fals-pozitive | Memori |
| --- | ---: | ---: | ---: |
| xor_filter（para-hash） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Krahasimi i përshpejtimit vektorial ndërplatformë

Duke përdorur `cargo +nightly bench -p xor_filter --bench simd` për testim real në Apple M2 Max (262144 çelësa, 100 000 kërkesa; rezultatet e të gjitha rrugëve vektoriale dhe skalarë janë plotësisht të njëjta):

- `FastLocalBloom` me goditje: skalar 197.35 M kërkesa/s, vektor 368.69 M kërkesa/s, në grupe 405.07 M kërkesa/s
- `FastLocalBloom` pa goditje: skalar 72.76 M kërkesa/s, vektor 379.43 M kërkesa/s, në grupe 429.46 M kërkesa/s
- `Ribbon` 7 bitë me goditje: skalar 22.09 M kërkesa/s, vektor 93.79 M kërkesa/s, në grupe 110.89 M kërkesa/s
- `Ribbon` 7 bitë pa goditje: skalar 22.57 M kërkesa/s, vektor 93.92 M kërkesa/s, në grupe 112.53 M kërkesa/s
- `Ribbon` 8 bitë me goditje: skalar 26.56 M kërkesa/s, vektor 175.78 M kërkesa/s, në grupe 247.82 M kërkesa/s
- `Ribbon` 8 bitë pa goditje: skalar 26.70 M kërkesa/s, vektor 175.50 M kërkesa/s, në grupe 253.93 M kërkesa/s
- `Bf8` me kërkim në grupe: me goditje 1046.87 M kërkesa/s, pa goditje 982.24 M kërkesa/s

"Pre-hash" tregon se hyrja është tashmë `u64` e `ihash::hash64`, filteri bën vetëm një rrotullim bitësh sipas seed-it, pa llogaritjen e plotë të hash-ut. Në krahasim me `xorf` dhe `xorfilter-rs`, shikoni këtë rresht; të triët maten vetëm filteri vetë. "Ihash key" përfshin koston e hash-it për çdo kyç dhe përfaqëson kohën nga fillimi deri te fundi, nga byte-et e kyçit të papërpunuar te filteri.

Rruga e kërkesës për çdo kyç ka fiks 3 lexime gjenësh, 3 XOR, një krahasim, pa degëzime. Kërkesa e grupuar me 4 rrugë zvarros 12 lexime në mënyrë të kryqëzuar; partiçionet e vogla kur janë në L1 janë rreth 10% më të shpejta se kërkesat individuale.

Gjatë ndërtimit, varga e gjenve inicializohet me zero, slllost e papërcaktuar mbetet 0, kursen një mbushje e plotë e vargës. Përsëritje pas dështimit të ndërtimit deri në 1000 herë, çdo herë vetëm rikonfiguron varga të numëruesit, shenjat e zënësisë së slllossave dhe varga e gjenve, pa rindeklarim.

Gjatë ndërtimit të partiçionit, 4K kyç rreth 11 bits/key, 32K kyç rreth 9.75 bits/key, 64K kyç rreth 9.5 bits/key, 1M kyç rreth 9.0 bits/key; përpunueshmëria e kërkesave nga 4K deri në 64K mbetet praktikisht e njëjtë. Ruajtja e vazhdueshme merr 64K kyç; ruajtja sipas slllossave 4 KiB merr 32K kyç, dritarja e prosimit 3 KiB shtrihet më shumë në 2 slllosa, 64K gjithmonë shtrihet në 2 slllosa.

Objektet e krahasimit janë [xorf 0.13](https://crates.io/crates/xorf) dhe [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 dhe `xorfilter-rs` përdorin të njëjtin emër librarysi, `fusefilter` 0.1.0 nuk kompilon në nightly aktualin, të dytët nuk përfshihen në bazën automatike.

`./bench.sh` ekzekton Criterion, lexon `target/criterion`, gjeneron SVG dhe zëvendëson tabelat dhe imazhet sipër. Në dështim të ngritjes (upload) ruaj skedarin lokal `i18n/zh/bench.svg`.

## Përdorimi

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

I njëjti kyç gjatë shkruarjes dhe kërkesës duhet të përdorë të njëjtin funksion hash. Ndërfaqja e kyçit është fikse te `ihash::hash64`. Nëse shtresa e sipërme e ka llogaritur tashmë këtë hash, përdoret ndërfaqja e pre-hash për ripërdorim, duke shmangur hash-in e dytë.

## Ndërfaqja

### Ndërtimi

- `Bf8::from_keys(&keys)`: merr kyçet e papërpunuara, brenda përdor `ihash::hash64` për hash, rendit dhe eliminon përsërditjet.
- `Bf8::try_from_hashes(&hash_li)`: merr hash në çdo renditje, brenda rendit dhe eliminon përsërditjet, e përshtatshme kur shtresa e sipërme i ka llogaritur tashmë hash-et.
- `Bf8::from_sorted_hashes(&hashes)`: kërkon rritje strikte, kursen renditjen dhe kopjimin, e përshtatshme për hash-t tashmë të renditura në fazën e ndërtimit SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: rindërtim i filterit owned nga deskriptori dhe gjenë të zotëruar nga thirrësi. Thirrësi duhet të verifikojë më parë crc32 dhe gjatësinë e jashtme.
- `Scratch::with_capacity(key_n)` rezervon hapësirë përkohore të ripërdorshme. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` ripërdorin të njëjtën hapësirë përkohore, duke shmangur rindeklarimin e vargës peeling për çdo partiçion. Hapësira përkohore nuk serializohet, varga të pastër ndërtimi rreth 26 B/kyç, me bufër hash rreth 34 B/kyç.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (ose `with_key_count_and_bits`): një ndërtues filtri Bloom me blloqe të alinuara në 64 bajte, i destinuar për ndërtim njëkalimor rrjedhës; thirrja e `push_hash` vendos direkt bitin pa ruajtur në koshë të gjithë vargun e hasheve, ndërsa `finish()` kthen `None` kur s'ka hyrje. Mund të përdorni `byte_len_for_keys` për të vlerësuar paraprakisht numrin e bajteve që duhen alokuar.

### Kërkesa

- `contains(hash)`: kërkesë për `u64` të heshuar më parë, nuk hezon sërish.
- `contains_key(key)`: kërkesë për kyç të papërpunuar, brenda përdor `ihash::hash64` për hash.
- `contains_keys(keys, out)`: kërkesa në grup për kyçet e papërpunuara, çdo kyç hezon vetëm një herë, 4 rrugë të kryqëzuara.
- `contains_batch(hashes, out)`: kërkesa në grup për vlerat e pre-hash, rezultatet shkrihen në `out`.
- `contains_batch_vec(hashes)`: kërkesa në grup për vlerat e pre-hash, kthen `Vec<bool>` të ri-alokuar.

Ndërfaqet e grupeve përpunojnë vetëm paraqitjen e përbashkët të `keys` dhe `out`, elementët që kalojnë mbi kufirin ruajnë vlerën fillestare.

### Huaxhe dhe rindërtim

- `as_ref()`: huaxhe pa kopjim i filterit.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: rindërtim i pikturës nga deskriptori dhe pjata e gjenve në bllokun e kësashit, verifikon vetëm layout-in dhe gjatësinë.
- `Filter::from_parts` merr `Vec`, `Ref::from_parts` merr pjatë; e para zotëron gjenët, e dyta i huaxon.
- `desc()` kthen `Desc`, `fingerprint_li()` kthen varga origjinale të gjenve.

`Bf8`, `Bf16`, `Bf32`, `Bf64` janë emra tjetër për katër gjerësi të gjenit. Vlera fillestare `Bf8`; për tasa më të ulët fals-pozitive përdoret `Bf16`, rreth 18 bits/key, tasa rreth 0.0015%.

### Prosim me slllosa

Varga e gjenve e SST mund të ruhet në slllosa 4 KiB jo-të vazhdueshme. Në këtë rast nuk krijohet `Ref`, përdoret direkt `Desc` për prosim:

- `Desc::probe::<T>(hash)` kthen `Probe { fingerprint, index_li }`, tre indeksët bien brenda tre segmenteve consecutive, dritarja është `3 * seg_len`.
- Shtresa e ruajtjes përdor `index * size_of::<T>()` për të llogaritur zhvendosjen në byte, pastaj e pjeshton me `slot_bytes` për të marrë numrin e slllossës dhe zhvendosjen brenda slllossës, mbush vetëm slllost që mbulohen nga dritarja (32K zakonisht 1 deri në 2, 64K maksimum 3), verifikon crc-n e slllossës pastaj lexon tre gjenët dhe bën XOR.
- `Desc::fingerprint_len()` kthen numrin total të gjenve, i përdorur për verifikimin e mbulimit të slllossave.

Sipas Bf8, partiçioni me 32K kyç ka `seg_len` 1024, dritarje 3 KiB, maksimum 2 slllosa 4 KiB; partiçioni me 64K kyç dritarje 6 KiB, gjithmonë 2 slllosa (Bf16 dritarje 12 KiB, shtrihet në 3 slllosa).

### Meta-informacion

- `len()`: numri i hash-ave të futura.
- `is_empty()`: nëse është filter i zbrazët.
- `bits_per_key()`: bitët e gjenit për çdo kyç.
- `bytes()`: numri i byte-ve të vargës së gjenve, pa kokën dhe kontrollin e shumës së jashtme.

## Format i ekspozuar

Filteri nuk shkruan kokë, as magjik. Sllloja e jashtme e faqes SST përgjigjet për kind, numrin e partiçionit, gjatësinë dhe crc32, prandaj të njëjtat gjenë mund të vendosen në faqen SST, në kësash ose mmap, pa nevojë për dekodim të saktë.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: numri i hash-ave të futura
- Varga e gjenve: `seg_count_len + 2 * seg_len` elementë, gjerësia 8, 16, 32 ose 64 bitë
- Urdhrimi i byte-ve dhe integriteti: vendoset nga jashtë, shkruarja dhe leximi duhet të jenë të njëjtë

Gjatësia e vargës së gjenve përcaktohet vetëm nga deskriptori. `seg_len` është fuqi e 2-së jo më e vogël se 4, maksimum 1048576; `seg_count_len` është shumëfish i `seg_len`.

Filteri i zbrazët ka `n` = 0, varga e gjenve e zbrazët, sërish mund të bëhen kërkesa.

## Dështim ndërtimi dhe dëmtim

Ndërtimi i Binary Fuse mund të dështojë me hyrje ekstreme, kthen `Error::BuildFailed`, nuk panikon. Kur dështon ndërtimi i partiçionit, ndaj partiçionin në dy pjesë dhe rindërto; nëse sërish dështon, ai partiçion nuk merr filter, rruga e leximit kërkon direkt faqen e të dhënave. Nuk kthehet te Bloom.

Dëmtimi i përmbajtjes së gjenve nuk zbulohet me verifikim layout-i. Ana e leximit duhet të verifikojë më parë crc32 e jashtme, pastaj të thërrajë `Ref::from_parts`; pranimi i verifikimit mund të marrë kyç ekzistues si të padhënë. Layout i papërputheshëm kthen `Error::InvalidLayout` ose `Error::LengthMismatch`.

Implementimi mbështetet te [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) dhe [ihash](https://crates.io/crates/ihash), të cilat mund të përdoren të gjitha në `no_std`. Kur aktivizohet veçoria `std`, `FastLocalBloom`, `FastBloom` dhe `Ribbon` e aktivizojnë automatikisht përshpejtimin vektorial ndërplatformë përmes `fearless_simd`; në të kundërt, kthehen te implementimi skalar.

# xor_filter

Statisks Binary Fusefiltrs, paredzēts LSM SST sadalījumu filtračijas slāņa lietošanai.

Rakstīšanas laikā atslēgas hashējas uz `u64` un veido tabula; lasīšana atbild tikai „noteikti neegzistē” vai „varētu eksistēt”, false negativu nav. 8 bitu atpazīstamības zīme ar 1 miljonu atslēgu ir aptuveni 9 bits/key, maldinājumu īpatstība aptuveni 0,4 %, katrā vaicājumā 3 atmiņas pieejas.

Nepamato uz `std`, izmanto tikai `alloc`. Filtrs nav pašaproturošs: apraksts, atslēgu skaits un atpazīstamības zīmju masīvs ir visi saturi; burtakopa, galvene, baitu secība un aprobežošanas summa ir uzticēta ārējā SST lapas slota. Lasītājs var tieši izmantot atpazīstamības zīmes no krātnes bloka, nevajag dekodot visu filtru.

## Pretdarbība

1 miljons atslēgu, 100 000 vaicājumu, Apple M2 Max, release build. Ātruma mērītājs parāda caurlaides jauda, mērvienība ir miljoni darbību sekundē, jo augstāk, jo labāk; atmiņas izmaksas joprojām ir, jo zemāk, jo labāk. Pret-hash ceļš saņem no augšējās kārtas jau aprēķināto `u64`, ihash key ceļš sāk hashēt no sākotnējās atslēgas.

<!-- BENCH:BEGIN -->

![Pretdarbības salīdzinājums](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementācija | Konstruēšana M keys/s | Hits M query/s | Miss M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（iepriekšēja jaucēšana） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（kešatmiņas skats） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementācija | bits/key | Maldinājumu īpatstība | Atmiņa |
| --- | ---: | ---: | ---: |
| xor_filter（iepriekšēja jaucēšana） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Pārplatformu vektoru paātrinājuma salīdzinājums

Veicot reālus testus ar `cargo +nightly bench -p xor_filter --bench simd` Apple M2 Max procesorā (262144 atslēgas, 100 000 vaicājumu, visu vektoru un skalāro ceļu rezultāti ir pilnīgi identiski):

- `FastLocalBloom` trāpījums: skalārais 197.35 M vaicājumu/s, vektoru 368.69 M vaicājumu/s, partiju 405.07 M vaicājumu/s
- `FastLocalBloom` netrāpījums: skalārais 72.76 M vaicājumu/s, vektoru 379.43 M vaicājumu/s, partiju 429.46 M vaicājumu/s
- `Ribbon` 7 bitu trāpījums: skalārais 22.09 M vaicājumu/s, vektoru 93.79 M vaicājumu/s, partiju 110.89 M vaicājumu/s
- `Ribbon` 7 bitu netrāpījums: skalārais 22.57 M vaicājumu/s, vektoru 93.92 M vaicājumu/s, partiju 112.53 M vaicājumu/s
- `Ribbon` 8 bitu trāpījums: skalārais 26.56 M vaicājumu/s, vektoru 175.78 M vaicājumu/s, partiju 247.82 M vaicājumu/s
- `Ribbon` 8 bitu netrāpījums: skalārais 26.70 M vaicājumu/s, vektoru 175.50 M vaicājumu/s, partiju 253.93 M vaicājumu/s
- `Bf8` partiju meklēšana: trāpījums 1046.87 M vaicājumu/s, netrāpījums 982.24 M vaicājumu/s

„Pret-hash” nozīmē, ka ievade jau ir `u64` no `ihash::hash64`, filtrs veic tikai vienu bitu rotāciju pēc seed, vairs neveic pilnīgu hashēšanu. Salīdzinot ar `xorf` un `xorfilter-rs`, skatiet šo rindi, visas trīs testes tikai pašu filtru. „ihash key” ietver hashēšanas izmaksas katrai atslēgai, kas apzīmē no sākotnējā atslēgas baitiem līdz filterim gala laika ilgumu.

Vaicājuma ceļš katrai atslēgai fiksēti veic 3 atpazīstamības zīmju lasīšanas, 3 XOR un 1 salīdzināšanu, bez atzarošanas. 4 ceļu grupēts vaicājums 12 lasīšanas sakārto mijkā, mazie sadalījumi L1 ir apmēram 10 % ātrāki nekā vaicājumi pa vienam.

Konstruēšanas laikā atpazīstamības zīmju masīvs tiek inicializēts ar nūlēm, nepiešķirtie sloti paliek 0, izvairoties no viena visā masīvā aizpildīšanas. Konstruēšanas neveiksme tiek mēģināta no jauna līdz 1000 reizēm, katrā reizē tiek atkārtoti iestatīti skaitīšanas masīvs, slotu aizpildīšanas zīmes un atpazīstamības zīmju masīvs, neveicot jaunu piešķiršanu.

Sadalījuma konstrukcijas laikā 4K atslēgām ir aptuveni 11 bits/key, 32K atslēgām aptuveni 9,75 bits/key, 64K atslēgām aptuveni 9,5 bits/key, 1M atslēgām aptuveni 9,0 bits/key; vaicājumu caurlaides jauda no 4K līdz 64K paliek gandrīz nemainīga. Tieša glabāšana var izmantot 64K atslēgas; glabājot pa 4 KiB slotiem, izmanto 32K atslēgas, 3 KiB meklēšanas loga maksimāli aptver 2 slotus, 64K vienmēr aptver 2 slotus.

Salīdzināšanas objekti ir [xorf 0.13](https://crates.io/crates/xorf) un [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 un `xorfilter-rs` izmanto vienu un to pašu bibliotēkas nosaukumu, `fusefilter` 0.1.0 nevar compilet pašreizējā nightly, abi netiek iekļauti automātiskajā benchmark.

`./bench.sh` palaiž Criterion, lasa `target/criterion`, izveido SVG un aizvieto augšējo tabulu un attēlu. Uploadēšanas neveiksmes laikā saglabā vietējo failu `i18n/zh/bench.svg`.

## Lietošana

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

Viena un ta pati atslēga rakstīšanas un vaicājuma laikā ir jāizmanto viena un ta pati hashēšanas funkcija. Atslēgas saskarnes fiksēti izmanto `ihash::hash64`. Ja augšējā kārta jau ir aprēķinājusi šo hash, izmantojiet pret-hash saskarni atkārtoti, lai izvairītos no otrās hashēšanas.

## Saskarne

### Konstruēšana

- `Bf8::from_keys(&keys)`: pieņem sākotnējās atslēgas, iekšēji hashē, sakārto un noņem atkārtojumus, izmantojot `ihash::hash64`.
- `Bf8::try_from_hashes(&hash_li)`: pieņem hashēšanas jebkurā secībā, iekšēji sakārto un noņem atkārtojumus, piemērots gadījumiem, kad augšējā kārta jau ir aprēķinājusi hash.
- `Bf8::from_sorted_hashes(&hashes)`: prasa striktā monotonu palielināšanos, atbrīvojoties no sakārtošanas un kopēšanas, piemērots SST konstrukcijas posmā jau sakārtotām hashēm.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: rebuild owned filtru no apraksta un atpazīstamības zīmēm, ko izmanto izsaucējs. Izsaucējam vispirms jāpārbauda ārējā crc32 un garums.
- `Scratch::with_capacity(key_n)` atstāj atkārtoti izmantojamu pagaidu glabājumu. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` atkārtoti izmanto vienu un to pašu pagaidu glabājumu, lai izvairītos no atkārtas peeling masīva piešķiršanas katram sadalījumam. Pagaidu glabājums nav seriālizēts, tikai konstrukcijas masīvs ir apmēram 26 B/key, ar hash buferu apmēram 34 B/key.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (vai `with_key_count_and_bits`): 64 baitu izlīdzināta bloku Bloom filtru konstruktors, kas paredzēts plūsmas apstrādei vienā gājienā; izsaucot `push_hash`, biti tiek iestatīti tieši, neuzglabājot pilnu haša masīvu kešatmiņā, `finish()` tukšas ievades gadījumā atgriež `None`, izmantojot `byte_len_for_keys`, var iepriekš aprēķināt nepieciešamo atmiņas apjomu baitos.

### Vaicājums

- `contains(hash)`: veic vaicājumu par jau hashēto `u64`, vairs neveic hashēšanu.
- `contains_key(key)`: veic vaicājumu par sākotnējo atslēgu, iekšēji hashē, izmantojot `ihash::hash64`.
- `contains_keys(keys, out)`: grupēts vaicājums par sākotnējām atslēgām, katras atslēgas hashē tikai vienu reizi, 4 ceļu mijkā sakārtojums.
- `contains_batch(hashes, out)`: grupēts vaicājums par pret-hash vērtībām, rezultāti tiek ierakstīti `out`.
- `contains_batch_vec(hashes)`: grupēts vaicājums par pret-hash vērtībām, atgriež jaunā piešķirtā `Vec<bool>`.

Grupētās saskarnes apstrādā tikai `keys` un `out` kopējo priekšroku, vienumi, kas atrodas ārā, paliek sākotnējās vērtībās.

### Izmantošana aizņēmumā un rebuildēšana

- `as_ref()`: filtrs izmantots aizņēmumā ar nulle kopēšanu.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: rebuild skatījumu no apraksta un atpazīstamības zīmju slice no krātnes bloka, pārbauda tikai izkārtojumu un garumu.
- `Filter::from_parts` pieņem `Vec`, `Ref::from_parts` pieņem slice; pirmais pieder atpazīstamības zīmes, otrais ir aizņemts.
- `desc()` atgriež `Desc`, `fingerprint_li()` atgriež sākotnējo atpazīstamības zīmju masīvu.

`Bf8`, `Bf16`, `Bf32`, `Bf64` ir četru atpazīstamības zīmju platumu sinonīmi. Pašreizējā izmantošanai `Bf8`; ja nepieciešama zemāka maldinājumu īpatstība, izmantojiet `Bf16`, apmēram 18 bits/key, maldinājumu īpatstība aptuveni 0,0015 %.

### Slotots meklēšanas ceļš

SST atpazīstamības zīmju masīvs var tikt glabāts diskontinūsās 4 KiB vienkāršos slotos. Šajā gadījumā neveido `Ref`, bet tieši veic meklēšanu, izmantojot `Desc`:

- `Desc::probe::<T>(hash)` atgriež `Probe { fingerprint, index_li }`, trīs indeksi atrodas trīs secīgos segmentos, logs ir `3 * seg_len`.
- Glabāšanas slānis izmanto `index * size_of::<T>()`, lai pārvērstu bitu nobīdi, tad dalījumā ar `slot_bytes`, lai iegūtu slota numuru un nobīdi slotā, lasa tikai slotus, kas aptver logu (32K parasti no 1 līdz 2, 64K maksimāli 3), pēc slota crc pārbaudes lasa trīs atpazīstamības zīmes un veic XOR.
- `Desc::fingerprint_len()` atgriež atpazīstamības zīmju kopskaitu, kas izmantota slota aptveruma pārbaudei.

Saskaņā ar Bf8, 32K atslēgu sadalījuma `seg_len` ir 1024, logs 3 KiB, maksimāli aptver 2 4 KiB slotus; 64K atslēgu sadalījuma logs ir 6 KiB, vienmēr aptver 2 slotus (Bf16 logs ir 12 KiB, aptver 3 slotus).

### Metainformācija

- `len()`: Insertēto hash skaits.
- `is_empty()`: Vai filtrs ir tukšs.
- `bits_per_key()`: Atpazīstamības zīmju bitu skaits katrai atslēgai.
- `bytes()`: Atpazīstamības zīmju masīva baitu skaits, neieskaitot ārējās galvenes un aprobežošanas summas.

## Atklātais formāts

Filtrs neieraksta galvene, arī neieraksta burtakopu. Ārējā SST lapas slota ir uzticēta kind, sadalījuma numurs, garums un crc32, tāpēc viens un tas pats atpazīstamības zīmes var tikt ievietotas SST lapā, krātnē vai mmap, nevajadzējot atkal dekodēt.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: Insertēto hash skaits
- Atpazīstamības zīmju masīvs: `seg_count_len + 2 * seg_len` elementi, platums ir 8, 16, 32 vai 64 biti
- Baitu secība un integritāte: nosaka ārējā slāņa, rakstīšana un lasīšana ir jābūt saskaņotam

Atpazīstamības zīmju masīva garums ir unikāli noteikts ar aprakstu. `seg_len` ir 2 pakāpiens, ne mazāks par 4, maksimāli 1048576; `seg_count_len` ir veselais dalāms ar `seg_len`.

Tukša filtra `n` ir 0, atpazīstamības zīmju masīvs ir tukšs, vaicājums joprojām ir pieejams.

## Konstruēšanas neveiksme un bojājums

Binary Fuse konstrukcija var neveiksmēties ar ekstremālu ieviešanu, atgriež `Error::BuildFailed`, neveido panic. Ja sadalījuma konstrukcija ir neveiksmīga, sadalījumu sadala divos un rebuildē; ja joprojām neveiksmējas, šim sadalījumam filtru nav būvēts, lasīšanas ceļš tieši veic datu lapas vaicājumu. Neatgriežas pie Bloom.

Atpazīstamības zīmju satura bojājumu nevar atklāt ar izkārtojuma pārbaudi. Lasīšanas gals vispirms jāpārbauda ārējā crc32, pēc tam jāizsauc `Ref::from_parts`; pārbaudes pārlaidīšana var uzskatīt eksistējošas atslēgas par neegzistējošām. Nesakārtots izkārtojums atgriež `Error::InvalidLayout` vai `Error::LengthMismatch`.

Īstenojums ir atkarīgs no [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) un [ihash](https://crates.io/crates/ihash); visus tos var izmantot `no_std` vidē. Kad ir iespējota `std` funkcionalitāte, `FastLocalBloom`, `FastBloom` un `Ribbon` ar `fearless_simd` palīdzību automātiski aktivizē pārplatformu vektoru paātrinājumu; ja tā nav iespējota, tiek izmantots skalārais īstenojums.

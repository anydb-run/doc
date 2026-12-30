# xor_filter

Filtru Binary Fuse static, utilizat pentru stratul de filtrare al partițiilor SST din LSM.

La scriere, cheile sunt hash-uite în `u64` pentru construirea tabelei; la citire, filtrul răspunde doar „cu siguranță nu există” sau „poate exista”, fără negative false. Amprentele de 8 biți oferă aproximativ 9 bits/key pentru 1 milion de chei, cu o rată de fals pozitiv de aproximativ 0.4% și 3 accesuri de memorie pe interogare.

Nu depinde de `std`, folosește doar `alloc`. Filtrul nu este autodescriptiv: descriptorul, numărul de chei și array-ul de amprente reprezintă întregul conținut; numărul magic, antetul, ordinea de octeți și suma de control sunt responsabilitatea sloturilor de pagină SST exterioare. Partea de citire poate împrumuta direct amprentele din blocul cache, fără a decoda întregul filtru.

## Performanță

1 milion de chei, 100 de mii de interogări, Apple M2 Max, build release. Tabelul de viteză folosește debitul, exprimat în milioane de operații pe secundă, iar valorile mai mari sunt mai bune; tabelul de memorie rămâne cu valori cât mai mici. Calea pre-hash primește un `u64` deja calculat de nivelul superior, iar calea ihash key pornește hash-ul de la cheia brută.

<!-- BENCH:BEGIN -->

![Comparație de performanță](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementare | Construire M keys/s | Hit M query/s | Miss M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（pre-hash） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（vizualizare din cache） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementare | bits/key | Rată de fals pozitiv | Memorie |
| --- | ---: | ---: | ---: |
| xor_filter（pre-hash） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Comparație a accelerării vectoriale multiplatformă

Testare efectivă pe Apple M2 Max cu `cargo +nightly bench -p xor_filter --bench simd` (262144 de chei, 100.000 de interogări; rezultatele pentru toate căile vectoriale și scalare sunt complet identice):

- `FastLocalBloom` — potrivire: scalar 197,35 M interogări/s, vectorial 368,69 M interogări/s, în lot 405,07 M interogări/s
- `FastLocalBloom` — nepotrivire: scalar 72,76 M interogări/s, vectorial 379,43 M interogări/s, în lot 429,46 M interogări/s
- `Ribbon` — potrivire pe 7 biți: scalar 22,09 M interogări/s, vectorial 93,79 M interogări/s, în lot 110,89 M interogări/s
- `Ribbon` — nepotrivire pe 7 biți: scalar 22,57 M interogări/s, vectorial 93,92 M interogări/s, în lot 112,53 M interogări/s
- `Ribbon` — potrivire pe 8 biți: scalar 26,56 M interogări/s, vectorial 175,78 M interogări/s, în lot 247,82 M interogări/s
- `Ribbon` — nepotrivire pe 8 biți: scalar 26,70 M interogări/s, vectorial 175,50 M interogări/s, în lot 253,93 M interogări/s
- `Bf8` — detecție în lot: potrivire 1046,87 M interogări/s, nepotrivire 982,24 M interogări/s

„Pre-hash” înseamnă că intrarea este deja `u64` din `ihash::hash64`, iar filtrul efectuează doar o rotație de biți în funcție de seed, fără a mai calcula hash-ul complet. La comparația cu `xorf` și `xorfilter-rs`, se folosește acest rând; toate trei măsoară doar filtrul în sine. „ihash key” include costul de hash pentru fiecare cheie și reprezintă timpul end-to-end de la octeții cheii brute până la intrarea în filtru.

Calea de interogare efectuează pentru fiecare cheie exact 3 citiri de amprente, 3 operații XOR și o comparație, fără ramificări. Interogarea în lot pe 4 căi intercalează cele 12 citiri, iar pentru partiții mici aflate în L1 este cu aproximativ 10% mai rapidă decât interogarea pe rând.

La construire, array-ul de amprente este inițializat cu zerouri, iar sloturile nealocate rămân 0, eliminând o umplere completă a array-ului. O construire eșuată este reîncercată de cel mult 1000 de ori; de fiecare dată se resetează doar array-ul de contoare, marcajele de ocupare a sloturilor și array-ul de amprente, fără realocare.

La construirea pe partiții, 4K chei consumă aproximativ 11 bits/key, 32K chei aproximativ 9.75 bits/key, 64K chei aproximativ 9.5 bits/key, iar 1M chei aproximativ 9.0 bits/key; debitul de interogare rămâne practic neschimbat între 4K și 64K. Stocarea contiguă permite 64K chei; la stocarea în sloturi de 4 KiB se folosesc 32K chei, o fereastră de sondare de 3 KiB se întinde pe cel mult 2 sloturi, iar 64K se întinde întotdeauna pe 2 sloturi.

Obiectele de comparație sunt [xorf 0.13](https://crates.io/crates/xorf) și [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 și `xorfilter-rs` folosesc același nume de bibliotecă, `fusefilter` 0.1.0 nu se compilează pe nightly-ul curent, așa că cele două nu sunt incluse în benchmark-ul automat.

`./bench.sh` rulează Criterion, citește `target/criterion`, generează SVG și înlocuiește tabelul și imaginea de mai sus. Dacă încărcarea eșuează, fișierul local `i18n/zh/bench.svg` este păstrat.

## Utilizare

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

Aceeași cheie trebuie să folosească aceeași funcție de hash la scriere și la interogare. Interfața pentru chei folosește întotdeauna `ihash::hash64`. Dacă nivelul superior a calculat deja acest hash, se folosește interfața pre-hash pentru a-l reutiliza și a evita un al doilea hash.

## Interfață

### Construire

- `Bf8::from_keys(&keys)`: acceptă chei brute, iar intern le hash-uiește cu `ihash::hash64`, le sortează și elimină duplicatele.
- `Bf8::try_from_hashes(&hash_li)`: acceptă hash-uri în orice ordine, le sortează și elimină duplicatele intern; potrivit când nivelul superior a calculat deja hash-urile.
- `Bf8::from_sorted_hashes(&hashes)`: cere o ordine strict crescătoare, evită sortarea și copierea; potrivit pentru hash-urile deja ordonate în etapa de construire SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: reconstruiește un filtru owned din descriptorul și amprentele deținute de apelant. Apelantul trebuie să valideze mai întâi crc32-ul exterior și lungimea.
- `Scratch::with_capacity(key_n)` rezervă un spațiu scratch reutilizabil. `from_keys_with`, `try_from_hashes_with` și `from_sorted_hashes_with` reutilizează același scratch, evitând realocarea array-ului peeling pentru fiecare partiție. Spațiul scratch nu este serializat; array-urile pure de construire ocupă aproximativ 26 B/key, iar cu bufferul de hash aproximativ 34 B/key.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (sau `with_key_count_and_bits`): constructor de filtre Bloom pe blocuri, aliniate la 64 de octeți, destinat construirii într-o singură trecere, în mod streaming; apelarea lui `push_hash` setează direct biții fără a stoca în cache tabloul complet de hash-uri, iar `finish()` returnează `None` dacă intrarea este goală; `byte_len_for_keys` poate fi folosit pentru a estima în prealabil numărul de octeți de alocat.

### Interogare

- `contains(hash)`: interoghează un `u64` deja hash-uit, fără a-l hash-ui din nou.
- `contains_key(key)`: interoghează cheia brută, hash-uind-o intern cu `ihash::hash64`.
- `contains_keys(keys, out)`: interogează în lot chei brute, fiecare cheie este hash-uită o singură dată, cu intercalare pe 4 căi.
- `contains_batch(hashes, out)`: interogează în lot valori pre-hash, iar rezultatele sunt scrise în `out`.
- `contains_batch_vec(hashes)`: interogează în lot valori pre-hash și returnează un `Vec<bool>` nou alocat.

Interfețele în lot procesează doar prefixul comun al `keys` și `out`; intrările suplimentare își păstrează valoarea originală.

### Împrumut și reconstruire

- `as_ref()`: împrumută filtrul zero-copy.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: reconstruiește o vizualizare din descriptorul și felia de amprente din blocul cache, validând doar layout-ul și lungimea.
- `Filter::from_parts` primește `Vec`, `Ref::from_parts` primește o felie; primul deține amprentele, al doilea le împrumută.
- `desc()` returnează `Desc`, `fingerprint_li()` returnează array-ul brut de amprente.

`Bf8`, `Bf16`, `Bf32` și `Bf64` sunt aliasuri pentru patru lățimi de amprentă. Implicit se folosește `Bf8`; când este nevoie de o rată de fals pozitiv mai mică, se folosește `Bf16`, cu aproximativ 18 bits/key și o rată de fals pozitiv de aproximativ 0.0015%.

### Sondare pe sloturi

Array-ul de amprente al SST poate fi stocat în sloturi brute de 4 KiB necontigue. În acest caz nu se construiește un `Ref`, ci se sondează direct cu `Desc`:

- `Desc::probe::<T>(hash)` returnează `Probe { fingerprint, index_li }`; cele trei indici cad în trei segmente consecutive, iar fereastra este `3 * seg_len`.
- Stratul de stocare calculează offsetul în octeți cu `index * size_of::<T>()`, apoi îl împarte la `slot_bytes` pentru a obține numărul slotului și offsetul din slot, încărcând doar sloturile care acoperă fereastra (de obicei 1 până la 2 pentru 32K, cel mult 3 pentru 64K), validează crc-ul slotului, apoi citește cele trei amprente și aplică XOR.
- `Desc::fingerprint_len()` returnează numărul total de amprente, folosit pentru a valida intervalul acoperit de sloturi.

Pentru Bf8, o partiție de 32K chei are `seg_len` 1024, fereastră de 3 KiB și se întinde pe cel mult 2 sloturi de 4 KiB; o partiție de 64K chei are fereastra de 6 KiB și se întinde întotdeauna pe 2 sloturi (la Bf16 fereastra este de 12 KiB și se întinde pe 3 sloturi).

### Metadate

- `len()`: numărul de hash-uri inserate.
- `is_empty()`: indică dacă filtrul este gol.
- `bits_per_key()`: numărul de biți de amprentă ocupați pe cheie.
- `bytes()`: numărul de octeți al array-ului de amprente, fără antetul exterior și suma de control.

## Format expus

Filtrul nu scrie antet și nici număr magic. Sloturile de pagină SST exterioare sunt responsabile de kind, numărul partiției, lungime și crc32, astfel încât același set de amprente poate fi pus într-o pagină SST, în cache sau în mmap, fără a fi decodat din nou.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: numărul de hash-uri inserate
- Array de amprente: `seg_count_len + 2 * seg_len` elemente, cu lățimea de 8, 16, 32 sau 64 de biți
- Ordinea de octeți și integritatea: stabilite de stratul exterior; scrierea și citirea trebuie să fie consecvente

Lungimea array-ului de amprente este determinată unic de descriptor. `seg_len` este o putere a lui 2 mai mare sau egală cu 4, cu maximum 1048576; `seg_count_len` este un multiplu întreg al lui `seg_len`.

Un filtru gol are `n` 0, array-ul de amprente este gol, iar filtrul poate fi totuși interogat.

## Eșec la construire și corupere

Construirea Binary Fuse poate eșua la intrări extreme, returnând `Error::BuildFailed`, fără panic. Dacă construirea unei partiții eșuează, partiția este împărțită în două și reconstruită; dacă eșuează și atunci, acea partiție nu primește filtru, iar calea de citire interoghează direct paginile de date. Nu se face fallback la Bloom.

Coruperea conținutului amprentelor nu poate fi detectată prin validarea layout-ului. Partea de citire trebuie să valideze mai întâi crc32-ul exterior, apoi să apeleze `Ref::from_parts`; omiterea validării poate face ca o cheie existentă să fie considerată inexistentă. Un layout inconsistent returnează `Error::InvalidLayout` sau `Error::LengthMismatch`.

Implementarea depinde de [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) și [ihash](https://crates.io/crates/ihash), toate fiind utilizabile în `no_std`. Când este activată funcționalitatea `std`, `FastLocalBloom`, `FastBloom` și `Ribbon` activează automat accelerarea vectorială multiplatformă prin `fearless_simd`; în caz contrar, revin la implementarea scalară.

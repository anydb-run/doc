# xor_filter

Statički Binary Fuse filter za sloj filtriranja SST particija u LSM.

Pri pisanju ključevi se haširaju u `u64` i izgrađuje se tabela; pri čitanju odgovara se isključivo „definitivo ne postoji" ili „moguće postoji", bez lažno negativnih. Osmobitni otisak za 1M ključeva ≈ 9 bitova/ključ, stopa lažno pozitivnih ≈ 0.4%, svaka upit zahteva 3 pristupa memoriji.

Ne zavisi o `std`, koristi samo `alloc`. Filter nije samoprepoznatljiv: deskriptor, broj ključeva i niz otisaka čine ceo sadržaj; magijski broj, zaglavlje, redosled bajtova i korekcioni kod obezbeđuje spoljašnji SST slot. Čitalac može direktno da pozajmi otiske iz keš bloka, bez dekodovanja celog filtera.

## Performanse

1M ključeva, 100K upita, Apple M2 Max, release build. Tabela brzine izražava protok u milionima operacija po sekundi — veće je bolje; tabela memorije — manje je bolje. Pre-haširana putanja prima `u64` koji viši sloj već izračunao; ihash key putanja počinje haširanjem od sirovog ključa.

<!-- BENCH:BEGIN -->

![Poređenje performansi](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementacija | Izgradnja M ključeva/s | Pogoci M upita/s | Promašaji M upita/s |
| --- | ---: | ---: | ---: |
| xor_filter（prethodno heširanje） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（keširani prikaz） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementacija | bitova/ključ | Stopa lažno pozitivnih | Memorija |
| --- | ---: | ---: | ---: |
| xor_filter（prethodno heširanje） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Poređenje vektorskog ubrzanja preko platformi

На Apple M2 Max-у мерењем помоћу `cargo +nightly bench -p xor_filter --bench simd` (262 144 кључа, 100 000 упита; резултати свих векторских и скаларних путања потпуно су идентични):

- Погодак `FastLocalBloom`: скаларно 197.35 M query/s, векторски 368.69 M query/s, пакетно 405.07 M query/s
- Промашај `FastLocalBloom`: скаларно 72.76 M query/s, векторски 379.43 M query/s, пакетно 429.46 M query/s
- Погодак `Ribbon` са 7 бита: скаларно 22.09 M query/s, векторски 93.79 M query/s, пакетно 110.89 M query/s
- Промашај `Ribbon` са 7 бита: скаларно 22.57 M query/s, векторски 93.92 M query/s, пакетно 112.53 M query/s
- Погодак `Ribbon` са 8 бита: скаларно 26.56 M query/s, векторски 175.78 M query/s, пакетно 247.82 M query/s
- Промашај `Ribbon` са 8 бита: скаларно 26.70 M query/s, векторски 175.50 M query/s, пакетно 253.93 M query/s
- Пакетно испитивање `Bf8`: погодак 1046.87 M query/s, промашај 982.24 M query/s

„Pre-haširano" znači da je ulaz već `u64` vrednost iz `ihash::hash64`; filter samo radi jednu bitnu rotaciju po seed-u, bez punog haširanja. Kod poređenja sa `xorf` i `xorfilter-rs` gledati ovaj red — sva tri mere samo sam filter. „ihash key" uključuje trošk haširanja svakog ključa i predstavlja end-to-end trajanje od sirovih bajtova ključa do prolaska kroz filter.

Putanja upita za svaki ključ vrši tačno 3 čitanja otiska, 3 XOR-a i jednu uporedbu, bez grananja. Batch od 4 upita raspoređuje 12 čitanja interleave; za male particije smeštene u L1 kešu ~10% brže od pojedinačnih upita.

Pri izgradnji niz otisaka se nultira; nealocirani slotovi ostaju 0, čime se izbegava punjenje celog niza. Ponavljanje pri neuspelu izgradnji do 1000 puta, svaki put se resetuju samo brojač, oznake zauzetosti slotova i niz otisaka — bez ponovnog dodeljivanja.

Pri izgradnji particije: 4K ključeva ≈ 11 bitova/ključ, 32K ≈ 9.75, 64K ≈ 9.5, 1M ≈ 9.0; throughput upita od 4K do 64K približno je nepromenjen. Kontinuirano skladištenje: do 64K ključeva; skladištenje u 4 KiB slotovima: do 32K ključeva, prozor od 3 KiB pokriva najviše 2 slotova, 64K uvek pokriva 2 slotova.

Poređenje: [xorf 0.13](https://crates.io/crates/xorf) i [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 i `xorfilter-rs` dele isto ime biblioteke; `fusefilter` 0.1.0 ne kompajlira na trenutnom nightly — oboje nisu uključena u automatski benchmark.

`./bench.sh` pokreće Criterion, čita `target/criterion`, generiše SVG i zamenjuje tabelu i sliku iznad. Pri neuspehu uploada zadržava se lokalni fajl `i18n/zh/bench.svg`.

## Korišćenje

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

Isti ključ pri pisanju i upitu mora koristiti istu haš funkciju. Ključni interfej fiksno koristi `ihash::hash64`. Ako viši sloj već ima izračunatu haš vrednost, koristi se pre-haširani interfej za ponovnu upotrebu, izbegava se drugo haširanje.

## Interfejs

### Izgradnja

- `Bf8::from_keys(&keys)`: prima sirove ključeve, unutrašnje hašira preko `ihash::hash64`, sortira i eliminiše duplikate.
- `Bf8::try_from_hashes(&hash_li)`: prima hash-ove u bilo kom redosledu, unutrašnje sortiranje i deduplikacija — pogodno kad je viši sloj već izračunao hash.
- `Bf8::from_sorted_hashes(&hashes)`: zahteva strogo rastući redosled, štedi sortiranje i kopiranje — pogodno za hash-ove koji su već sortirani u fazi izgradnje SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: rekonstruiše owned filter iz deskriptora i otisaka koje poseduje pozivaoc. Pozivaoc mora pre toga da proveri spoljašnji crc32 i dužinu.
- `Scratch::with_capacity(key_n)` rezerviše ponovno upotrebljiv scratch prostor. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` dele isti scratch, izbegavajući ponovno dodeljivanje peeling niza za svaku particiju. Scratch se ne serializuje; čist niz za izgradnju ≈ 26 B/ključ, sa hash buferom ≈ 34 B/ključ.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (или `with_key_count_and_bits`): конструктор Блумовог филтера у блоковима од 64 бајта, поравнатим на 64 бајта, намењен једнопролазној изградњи током стриминга; позивом `push_hash` битови се постављају директно, без кеширања комплетне табеле хашева, док `finish()` враћа `None` када улаз ништа не садржи. Број бајтова потребних за алокацију може се унапред проценити помоћу `byte_len_for_keys`.

### Upiti

- `contains(hash)`: upit za već haširani `u64`, ne hašira ponovo.
- `contains_key(key)`: upit za sirovi ključ, unutrašnje haširanje preko `ihash::hash64`.
- `contains_keys(keys, out)`: batch upit sirovih ključeva, svaki ključ se hašira samo jednom, 4-way interleave.
- `contains_batch(hashes, out)`: batch upit pre-haširanih vrednosti, rezultati se pišu u `out`.
- `contains_batch_vec(hashes)`: batch upit pre-haširanih vrednosti, vraća novo dodeljen `Vec<bool>`.

Batch interfejsi obrađuju samo zajednički prefiks `keys` i `out`; suvišni elementi ostaju nepromenjeni.

### Pozajmljivanje i rekonstrukcija

- `as_ref()`: zero-copy pozajmljivanje filtera.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: rekonstruiše pregled iz deskriptora i sekcije otisaka u keš bloku, proveri samo raspored i dužinu.
- `Filter::from_parts` prima `Vec`, `Ref::from_parts` prima slice; prvi poseduje otiske, drugi ih pozajmljuje.
- `desc()` vraća `Desc`, `fingerprint_li()` vraća sirov niz otisaka.

`Bf8`, `Bf16`, `Bf32`, `Bf64` su imena za četiri širine otiska. Podrazumevano `Bf8`; za nižu stopu lažno pozitivnih koristi se `Bf16`, ≈ 18 bitova/ključ, stopa ≈ 0.0015%.

### Slot-based probing

Niz otisaka SST može se skladištiti u diskontinuiranim 4 KiB golim slotovima. Tada se ne gradi `Ref`, već se direktno koristi `Desc` za probing:

- `Desc::probe::<T>(hash)` vraća `Probe { fingerprint, index_li }`; tri indeksa padaju u tri kontinuirana segmenta, prozor je `3 * seg_len`.
- Sloj skladištenja koristi `index * size_of::<T>()` za bajt pomeranje, zatim deli sa `slot_bytes` da dobije broj slota i pomeranje unutar slota; učitava samo slotove koji pokrivaju prozor (32K obično 1–2, 64K najviše 3), proveri crc slota i čita tri otiska sa XOR.
- `Desc::fingerprint_len()` vraća ukupan broj otisaka, koristi se za proveru obima pokrivenosti slotova.

Za Bf8, particija sa 32K ključeva ima `seg_len` 1024, prozor 3 KiB, najviše 2 4 KiB slotova; particija sa 64K ključeva prozor 6 KiB, uvek 2 slotova (Bf16 prozor 12 KiB, 3 slotova).

### Metapodaci

- `len()`: broj insertiranih hash-ova.
- `is_empty()`: da li je filter prazan.
- `bits_per_key()`: broj bitova otiska po ključu.
- `bytes()`: broj bajtova niza otisaka, bez spoljašnjeg zaglavlja i korekcionog koda.

## Izloženi format

Filter ne piše zaglavlje niti magijski broj. Spoljašnji SST slot obezbeđuje kind, broj particije, dužinu i crc32, pa isti niz otisaka može se staviti u SST stranicu, keš ili mmap — bez ponovnog dekodovanja.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: broj insertiranih hash-ova
- Niz otisaka: `seg_count_len + 2 * seg_len` elemenata, širina 8, 16, 32 ili 64 bita
- Redosled bajtova i integritet: određuje spoljašnjost, pisanje i čitanje moraju biti konzistentni

Dužina niza otisaka jedinstveno je određena deskriptorom. `seg_len` je stepen dvojke ≥ 4, maksimum 1048576; `seg_count_len` je celo brojni multiplikator `seg_len`.

Prazan filter: `n` je 0, niz otisaka je prazan, ali se i dalje može upitivati.

## Neuspela izgradnja i oštećenje

Izgradnja Binary Fuse može neuspeti kod ekstremnih ulaza, vraća `Error::BuildFailed`, ne panikuje. Pri neuspehu particije, podeli je na pola i pravi ponovo; opet neuspeh → za tu particiju se ne gradi filter, putanja čitanja direktno traži podatkovne stranice. Ne povlači se na Bloom.

Oštećenje sadržaja otisaka ne može se otkriti proverom rasporeda. Čitalac mora prvo da proveri spoljašnji crc32, pa da pozove `Ref::from_parts`; preskakanje provere može dovesti do toga da postoji ključ bude lažno procenjen kao ne postojeći. Nesejednost rasporeda vraća `Error::InvalidLayout` ili `Error::LengthMismatch`.

Имплементација зависи од [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) и [ihash](https://crates.io/crates/ihash), који се сви могу користити у `no_std` окружењу. Када је омогућена карактеристика `std`, `FastLocalBloom`, `FastBloom` и `Ribbon` преко `fearless_simd` аутоматски активирају платформски независно векторско убрзање; у супротном се враћају на скаларне имплементације.

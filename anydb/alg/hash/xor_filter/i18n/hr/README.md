# xor_filter

Statički Binary Fuse filter za sloj filtriranja SST particija u LSM-u.

Tijekom pisanja ključevi se heširaju u `u64` te se izgrađuje tablica; čitanje odgovara samo „sigurno ne postoji" ili „moguće postoji", bez lažnih negativnih. Osambitni otisak pri 1 milijun ključeva iznosi oko 9 bitova/ključ, stopa lažnih pozitivnih oko 0,4 %, po upitu 3 pristupa memoriji.

Ne ovisi o `std`, koristi samo `alloc`. Filter se ne sam opisuje: deskriptor, broj ključeva i polje otisaka čine sav sadržaj, a magijski broj, zaglavlje, redoslijed bajtova i kontrolni zbroj u domenu vanjskog utora SST stranice. Na čitačkoj strani otisci se mogu izravno posuditi iz predmemorskog bloka, bez dekodiranja cijelog filtera.

## Performanse

1 milijun ključeva, 100 000 upita, Apple M2 Max, release izgradnja. Tablica brzina izražava propusnost u milijunima operacija u sekundi, veće je bolje; za tablicu memorije i dalje vrijedi – manje je bolje. Preheširani put prima `u64` koji viši sloj već ima izračunat, ihash key put počinje heširati od sirovog ključa.

<!-- BENCH:BEGIN -->

![](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0) alt tekst: Usporedba performansi

| Implementacija | Izgradnja M ključeva/s | Pogodak M upita/s | Propust M upita/s |
| --- | ---: | ---: | ---: |
| xor_filter (prethodno hashiranje) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (prikaz predmemorije) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementacija | bitova/ključ | Stopa lažnih pozitivnih | Memorija |
| --- | ---: | ---: | ---: |
| xor_filter (prethodno hashiranje) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Usporedba vektorskog ubrzanja na više platformi

Mjerenja provedena na Apple M2 Maxu pomoću `cargo +nightly bench -p xor_filter --bench simd` (262144 ključa, 100 000 upita; rezultati svih vektorskih i skalarnih putanja potpuno su podudarni):

- `FastLocalBloom` pogodak: skalarno 197.35 M query/s, vektorski 368.69 M query/s, grupno 405.07 M query/s
- `FastLocalBloom` promašaj: skalarno 72.76 M query/s, vektorski 379.43 M query/s, grupno 429.46 M query/s
- `Ribbon` 7-bitni pogodak: skalarno 22.09 M query/s, vektorski 93.79 M query/s, grupno 110.89 M query/s
- `Ribbon` 7-bitni promašaj: skalarno 22.57 M query/s, vektorski 93.92 M query/s, grupno 112.53 M query/s
- `Ribbon` 8-bitni pogodak: skalarno 26.56 M query/s, vektorski 175.78 M query/s, grupno 247.82 M query/s
- `Ribbon` 8-bitni promašaj: skalarno 26.70 M query/s, vektorski 175.50 M query/s, grupno 253.93 M query/s
- `Bf8` grupno ispitivanje: pogodak 1046.87 M query/s, promašaj 982.24 M query/s

„Preheširano" znači da je ulaz već `u64` iz `ihash::hash64`; filter samo izvrši jednu rotaciju bitova prema seed-u, bez računanja punog hash-a. Kod usporedbi s `xorf`-om i `xorfilter-rs`-om gledajte ovaj redak; sva tri testa obuhvaćaju samo sam filter. „ihash key" uključuje trošak heširanja svakog ključa i predstavlja ukupno vrijeme od sirovih bajtova ključa do ulaska u filter.

Put upita za svaki ključ ima fiksna 3 očitavanja otiska, 3 XOR-a i jednu usporedbu, bez grananja. Četvorko batch upit isprepliće 12 očitavanja; za male particije u L1 predmemoriji to je oko 10 % brže nego upit po upit.

Tijekom izgradnje polje otisaka se inicializira nulom, nepromijenjeni utori ostaju 0, čime se štedi jedan puni popun polja. Neuspjeh izgradnje ponovno se pokušava najviše 1000 puta; svaki put resetiraju se samo polje brojača, oznake zauzetosti utora i polje otisaka, bez ponovnog dodjele.

Za izgradnju particije: 4K ključeva ≈ 11 bitova/ključ, 32K ključeva ≈ 9,75 bitova/ključ, 64K ključeva ≈ 9,5 bitova/ključ, 1M ključeva ≈ 9,0 bitova/ključ; propusnost upita od 4K do 64K ključeva ostaje praktički nepromijenjena. Uz neprekidno smještavanje može se uzeti 64K ključeva; uz smještavanje u 4 KiB utove uzima se 32K ključeva, 3 KiB prozor otkrivanja prelazi najviše 2 utora, a 64K uvijek prelazi 2 utora.

Usporedba se odnosi na [xorf 0.13](https://crates.io/crates/xorf) i [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 i `xorfilter-rs` koriste isto naziv biblioteke, a `fusefilter` 0.1.0 se ne može kompilirati na trenutačnom nightly-ju, pa oba nisu uključena u automatski benchmark.

`./bench.sh` pokreće Criterion, čita `target/criterion`, generira SVG te zamjenjuje gornju tablicu i sliku. Neuspjeli upload zadržava lokalnu datoteku `i18n/zh/bench.svg`.

## Upotreba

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

Isti ključ mora koristiti istu funkciju heširanja pri pisanju i upitu. Sučelje ključeva fiksno koristi `ihash::hash64`. Ako viši sloj već ima izračunat taj hash, koristi se preheširano sučelje za ponovnu upotrebu i izbjegavanje drugog heširanja.

## Sučelje

### Izgradnja

- `Bf8::from_keys(&keys)`: prima sirove ključeve; unutar se hešira pomoću `ihash::hash64`, sortira i uklanja duplikate.
- `Bf8::try_from_hashes(&hash_li)`: prima hash vrijednosti u bilo kojem slijedu; unutar se sortira i uklanjaju duplikati, pogodno za situacije u kojima viši sloj već ima izračunate hash.
- `Bf8::from_sorted_hashes(&hashes)`: zahtijeva strogo rastući slijed, štedi sortiranje i kopiranje, pogodno za hash već sortirane u fazi izgradnje SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: rekonstruira owned filter iz deskriptora i otisaka koje posjeduje pozivač. Pozivač mora prvo provjeriti vanjski crc32 i duljinu.
- `Scratch::with_capacity(key_n)` rezervira ponovno upotrebljivi privremeni prostor. `from_keys_with`, `try_from_hashes_with` i `from_sorted_hashes_with` ponovno koriste isti privremeni prostor, izbjegavajući ponovnu dodjelu peeling polja po particiji. Privremeni prostor se ne serializira; samo gradbeno polje iznosi oko 26 B/ključ, s hash međuspremnikom oko 34 B/ključ.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (ili `with_key_count_and_bits`): građitelj Bloomovog filtra u 64-bajtnim poravnanim blokovima, namijenjen jednoprolaznoj izgradnji tokova; pozivom `push_hash` bitovi se postavljaju izravno, bez spremanja cijelog niza hashova, a `finish()` pri praznom ulazu vraća `None`. Broj bajtova za dodjelu može se unaprijed procijeniti pomoću `byte_len_for_keys`.

### Upit

- `contains(hash)`: upit za već heširani `u64`, neće ponovno heširati.
- `contains_key(key)`: upit za sirovi ključ; unutar se hešira pomoću `ihash::hash64`.
- `contains_keys(keys, out)`: batch upit sirovih ključeva; svaki ključ se hešira samo jednom, 4-put isprepleteno.
- `contains_batch(hashes, out)`: batch upit preheširanih vrijednosti; rezultati se upisuju u `out`.
- `contains_batch_vec(hashes)`: batch upit preheširanih vrijednosti; vraća novo dodijeljeni `Vec<bool>`.

Batch sučelja obrađuju samo zajednički prefiks od `keys` i `out`; suvišne stavke zadržavaju izvorne vrijednosti.

### Posudba i rekonstrukcija

- `as_ref()`: posudba filtera bez kopiranja.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: rekonstruira pogled iz deskriptora i isječka otisaka u predmemorskom bloku; provjerava samo raspored i duljinu.
- `Filter::from_parts` prima `Vec`, `Ref::from_parts` prima isječak; prvi posjeduje otiske, drugi ih posuđuje.
- `desc()` vraća `Desc`, `fingerprint_li()` vraća sirovo polje otisaka.

`Bf8`, `Bf16`, `Bf32` i `Bf64` su pseudonimi za četiri širine otiska. Zadano se koristi `Bf8`; za nižu stopu lažnih pozitivnih koristi se `Bf16`, oko 18 bitova/ključ, stopa lažnih pozitivnih oko 0,0015 %.

### Otkrivanje putem utora

Polje otisaka u SST-u može se smjestiti u 4 KiB sirove utove koji nisu uzastopni. Tada se ne konstruira `Ref`, već se izravno koristi `Desc` za otkrivanje:

- `Desc::probe::<T>(hash)` vraća `Probe { fingerprint, index_li }`; tri indeksi padaju u tri uzastopna segmenta, prozor je `3 * seg_len`.
- Sloj pohrane koristi `index * size_of::<T>()` za izračun pomaka u bajtovima, zatim dijeli s `slot_bytes` da dobije broj utora i pomak unutar utora; učitava se samo utori koji pokrivaju prozor (32K obično 1 do 2, 64K najviše 3), provjeri se crc utora, pa se očita tri otiska i izvrši XOR.
- `Desc::fingerprint_len()` vraća ukupan broj otisaka, služi za provjeru opsega pokrivenosti utora.

Za Bf8, particija s 32K ključeva ima `seg_len` 1024, prozor 3 KiB, prelazi najviše 2 utora od 4 KiB; particija s 64K ključeva ima prozor 6 KiB i uvijek prelazi 2 utora (Bf16 prozor 12 KiB, prelazi 3 utora).

### Metapodaci

- `len()`: broj umetnutih hash vrijednosti.
- `is_empty()`: je li filter prazan.
- `bits_per_key()`: broj bitova otiska po ključu.
- `bytes()`: broj bajtova polja otisaka, bez vanjskog zaglavlja i kontrolnog zbroja.

## Otkriveni format

Filter ne piše zaglavlje ni magijski broj. Vanjski utor SST stranice odgovara za kind, broj particije, duljinu i crc32, pa se isti skup otisaka može smjestiti u SST stranicu, predmemoriju ili mmap, bez ponovnog dekodiranja.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: broj umetnutih hash vrijednosti
- Polje otisaka: `seg_count_len + 2 * seg_len` elemenata, širine 8, 16, 32 ili 64 bita
- Redoslijed bajtova i cjelovitost: određuje vanjski sloj; pisanje i čitanje moraju biti dosljedni

Duljina polja otisaka jednoznačno je određena deskriptorom. `seg_len` je potencija broja 2 ne manja od 4, maksimalno 1048576; `seg_count_len` je cjelobrojni višekratnik `seg_len`.

Prazan filter ima `n` = 0, polje otisaka je prazno, ali i dalje je upitljiv.

## Neuspjeh izgradnje i oštećenje

Izgradnja Binary Fuse filtera može neuspjeti kod ekstremnih ulaza; vraća `Error::BuildFailed`, ne panikira. Neuspjeh izgradnje particije rješava se razdvajanjem na polovine i ponovnom izgradnjom; ako i opet ne uspije, za tu particiju se ne izgrađuje filter, a put čitanja izravno upita stranicu s podacima. Nema povlačenja na Bloom.

Oštećenje sadržaja otisaka ne može se otkriti provjerom rasporeda. Čitačka strana mora prvo provjeriti vanjski crc32, a zatim pozvati `Ref::from_parts`; preskakanje provjere može dovesti do pogrešnog utvrđivanja da ključ koji postoji ne postoji. Nesklad rasporeda vraća `Error::InvalidLayout` ili `Error::LengthMismatch`.

Implementacija ovisi o [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) i [ihash](https://crates.io/crates/ihash); svi su dostupni u `no_std` okruženju. Kada je značka `std` uključena, `FastLocalBloom`, `FastBloom` i `Ribbon` putem `fearless_simd` automatski aktiviraju platformski neovisno vektorsko ubrzanje; u suprotnom se koristi skalarna implementacija.

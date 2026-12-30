# xor_filter

Statični Binary Fuse filter, namenjen filtrirni plasti particij SST v LSM.

Pri zapisu se ključi zgoščajo v `u64` in zgradi tabela; branje odgovori samo »zagotovo ne obstaja« ali »morda obstaja«, brez lažno negativnih. 8-bitni prstni odtis pri 1 milijonu ključev pomeni približno 9 bits/key, stopnja lažno pozitivnih je približno 0,4 %, vsaka poizvedba pa 3 dostope do pomnilnika.

Ne odvisen od `std`, uporablja samo `alloc`. Filter ni samoopisujoč: deskriptor, število ključev in polje prstnih odtisov so vse; magična številka, glava, vrstni red bajtov in kontrolna vsota so v domeni zunanjih SST straničnih rež. Bralna stran si lahko neposredno izposodi prstne odtise iz predpomnilniškega bloka, ne da bi dekodirala celoten filter.

## Zmogljivost

1 milijon ključev, 100.000 poizvedb, Apple M2 Max, release gradnja. Tabela hitrosti prikazuje prepustnost v milijonih operacij na sekundo; višje je bolje. Tabela pomnilnika ostaja nižje je bolje. Pot predzgoščenih vrednosti prejme `u64`, ki ga je že izračunala zgornja plast; pot ihash key začne z zgoščevanjem pri izvornem ključu.

<!-- BENCH:BEGIN -->

![Primerjava zmogljivosti](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementacija | Gradnja M keys/s | Zadetek M query/s | Zgrešitev M query/s |
| --- | ---: | ---: | ---: |
| xor_filter (predzgoščevanje) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (predpomnilniški pogled) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementacija | bits/key | Stopnja lažno pozitivnih | Pomnilnik |
| --- | ---: | ---: | ---: |
| xor_filter (predzgoščevanje) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Prekplatna primerjava vektorskega pospeševanja

Z uporabo `cargo +nightly bench -p xor_filter --bench simd` na Apple M2 Max izmerjeno (262144 ključev, 100.000 poizkov; vsi vektorski in skalarni potki dajejo popolnoma enake rezultate):

- `FastLocalBloom` zadetek: skalar 197,35 M poizkov/s, vektor 368,69 M poizkov/s, sklopno 405,07 M poizkov/s
- `FastLocalBloom` izpust: skalar 72,76 M poizkov/s, vektor 379,43 M poizkov/s, sklopno 429,46 M poizkov/s
- `Ribbon` 7-bitni zadetek: skalar 22,09 M poizkov/s, vektor 93,79 M poizkov/s, sklopno 110,89 M poizkov/s
- `Ribbon` 7-bitni izpust: skalar 22,57 M poizkov/s, vektor 93,92 M poizkov/s, sklopno 112,53 M poizkov/s
- `Ribbon` 8-bitni zadetek: skalar 26,56 M poizkov/s, vektor 175,78 M poizkov/s, sklopno 247,82 M poizkov/s
- `Ribbon` 8-bitni izpust: skalar 26,70 M poizkov/s, vektor 175,50 M poizkov/s, sklopno 253,93 M poizkov/s
- `Bf8` sklopno iskanje: zadetek 1046,87 M poizkov/s, izpust 982,24 M poizkov/s

»Predzgoščeno« pomeni, da je vhod že `u64` iz `ihash::hash64`; filter izvede samo eno bitno rotacijo glede na seed in ne izračuna celotnega zgoščevanja. Pri primerjavi z `xorf` in `xorfilter-rs` glejte to vrstico; vsi trije merijo samo filter. »ihash key« vključuje strošek zgoščevanja vsakega ključa in predstavlja end-to-end čas od bajtov izvornega ključa do vstopa v filter.

Pot poizvedbe za vsak ključ izvede natanko 3 branja prstnih odtisov, 3 XOR-e in eno primerjavo, brez vejitev. Paketna poizvedba s 4 potmi preplete 12 branj; ko je majhna particija v L1, je približno 10 % hitrejša od poizvedbe po posameznih elementih.

Pri gradnji je polje prstnih odtisov ničelno inicializirano; nedodeljene reže ostanejo 0, kar prihrani eno polnjenje celotnega polja. Ob neuspešni gradnji se ponovi največ 1000-krat; vsakič se ponastavijo samo polje števcev, oznake zasedenosti rež in polje prstnih odtisov, brez ponovnega dodeljevanja.

Pri gradnji particije pri 4K ključih približno 11 bits/key, pri 32K ključih približno 9,75 bits/key, pri 64K ključih približno 9,5 bits/key, pri 1M ključih približno 9,0 bits/key; prepustnost poizvedb se od 4K do 64K v bistvu ne spremeni. Pri neprekinjenem shranjevanju lahko uporabite 64K ključev; pri shranjevanju v 4 KiB reže uporabite 32K ključev; 3 KiB iskalno okno se razteza čez največ 2 reži, pri 64K pa vedno čez 2 reži.

Za primerjavo sta [xorf 0.13](https://crates.io/crates/xorf) in [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 in `xorfilter-rs` uporabljata isto ime knjižnice; `fusefilter` 0.1.0 se v trenutnem nightly ne prevede, zato oba nista vključena v samodejne primerjalne meritve.

`./bench.sh` zažene Criterion, prebere `target/criterion`, ustvari SVG in zamenja zgornjo tabelo in sliko. Ob neuspešnem nalaganju se ohrani lokalna datoteka `i18n/zh/bench.svg`.

## Uporaba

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

Isti ključ mora pri zapisu in poizvedbi uporabljati isto zgoščevalno funkcijo. Vmesnik za ključe vedno uporablja `ihash::hash64`. Če je zgornja plast to zgoščeno vrednost že izračunala, uporabite vmesnik za predzgoščene vrednosti in jo ponovno uporabite, da se izognete drugemu zgoščevanju.

## Vmesnik

### Gradnja

- `Bf8::from_keys(&keys)`: sprejme izvorne ključe, interno jih zgoščuje z `ihash::hash64`, razvrsti in odstrani dvojnike.
- `Bf8::try_from_hashes(&hash_li)`: sprejme zgoščene vrednosti v poljubnem vrstnem redu, interno jih razvrsti in odstrani dvojnike; primerno, ko je zgornja plast zgoščene vrednosti že izračunala.
- `Bf8::from_sorted_hashes(&hashes)`: zahteva strogo naraščajoče zgoščene vrednosti, prihrani razvrščanje in kopiranje; primerno za zgoščene vrednosti, ki so med gradnjo SST že urejene.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: iz deskriptorja in prstnih odtisov, ki so v lasti klicatelja, obnovi owned filter. Klicatelj mora najprej preveriti zunanji crc32 in dolžino.
- `Scratch::with_capacity(key_n)` rezervira ponovno uporabno začasno shrambo. `from_keys_with`, `try_from_hashes_with` in `from_sorted_hashes_with` ponovno uporabijo isto začasno shrambo, da se izognete večkratnemu dodeljevanju peeling polj za vsako particijo. Začasna shramba se ne serializira; samo gradbena polja približno 26 B/key, z vključenim medpomnilnikom za hash približno 34 B/key.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (ali `with_key_count_and_bits`): gradnik Bloomovega filtra v 64-bajtno poravnanih blokih, namenjen enopotni prenosni gradnji; klic `push_hash` neposredno postavi bit, ne predpomni pa celotnega polja hash vrednosti, `finish()` ob praznem vstopu vrne `None`, z `byte_len_for_keys` pa lahko vnaprej ocenimo število dodeljenih bajtov.

### Poizvedba

- `contains(hash)`: poizveduje po že zgoščeni vrednosti `u64` in je ne zgoščuje znova.
- `contains_key(key)`: poizveduje po izvornem ključu, interno ga zgošči z `ihash::hash64`.
- `contains_keys(keys, out)`: paketna poizvedba po izvornih ključih; vsak ključ se zgošči le enkrat, prepleteno po 4 poteh.
- `contains_batch(hashes, out)`: paketna poizvedba po predzgoščenih vrednostih; rezultati se zapišejo v `out`.
- `contains_batch_vec(hashes)`: paketna poizvedba po predzgoščenih vrednostih; vrne novo dodeljen `Vec<bool>`.

Paketni vmesniki obdelajo le skupno predpono `keys` in `out`; presežni elementi ohranijo prvotno vrednost.

### Izposoja in obnova

- `as_ref()`: izposodi filter brez kopiranja.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: iz deskriptorja in rezin prstnih odtisov v predpomnilniškem bloku obnovi pogled; preveri le postavitev in dolžino.
- `Filter::from_parts` sprejme `Vec`, `Ref::from_parts` sprejme rezino; prvi ima prstne odtise v lasti, drugi si jih izposodi.
- `desc()` vrne `Desc`, `fingerprint_li()` vrne izvorno polje prstnih odtisov.

`Bf8`, `Bf16`, `Bf32` in `Bf64` so vzdevki za štiri širine prstnih odtisov. Privzeto se uporablja `Bf8`; kadar potrebujete nižjo stopnjo lažno pozitivnih, uporabite `Bf16`, približno 18 bits/key, stopnja lažno pozitivnih približno 0,0015 %.

### Preiskovanje po režah

Polje prstnih odtisov SST je lahko shranjeno v ločenih surovih 4 KiB režah. V tem primeru ne sestavite `Ref`, ampak preiskujete neposredno z `Desc`:

- `Desc::probe::<T>(hash)` vrne `Probe { fingerprint, index_li }`; trije indeksi padejo v tri zaporedne segmente, okno je `3 * seg_len`.
- Shrambna plast z `index * size_of::<T>()` pretvori v bajtni odmik, nato deli s `slot_bytes`, da dobi številko reže in odmik znotraj reže; naloži samo reže, ki pokrivajo okno (pri 32K običajno 1 do 2, pri 64K največ 3), preveri crc reže in nato prebere tri prstne odtise ter jih XOR-a.
- `Desc::fingerprint_len()` vrne skupno število prstnih odtisov, uporablja se za preverjanje obsega pokritosti rež.

Pri Bf8 ima particija s 32K ključi `seg_len` 1024, okno 3 KiB in se razteza čez največ 2 reži po 4 KiB; particija s 64K ključi ima okno 6 KiB in vedno čez 2 reži (okno Bf16 je 12 KiB, čez 3 reži).

### Metapodatki

- `len()`: število vstavljenih zgoščenih vrednosti.
- `is_empty()`: ali je filter prazen.
- `bits_per_key()`: število bitov prstnega odtisa na ključ.
- `bytes()`: velikost polja prstnih odtisov v bajtih, brez zunanje glave in kontrolne vsote.

## Izpostavljena oblika

Filter ne zapisuje glave niti magične številke. Zunanje SST stranične reže skrbijo za kind, številko particije, dolžino in crc32, zato se isti prstni odtisi lahko vstavijo v stran SST, predpomnilnik ali mmap in jih ni treba znova dekodirati.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: število vstavljenih zgoščenih vrednosti
- Polje prstnih odtisov: `seg_count_len + 2 * seg_len` elementov, širina 8, 16, 32 ali 64 bitov
- Vrstni red bajtov in celovitost: določi zunanja plast; pisanje in branje se morata ujemati.

Dolžino polja prstnih odtisov enolično določa deskriptor. `seg_len` je potenca števila 2, ki ni manjša od 4, največ 1048576; `seg_count_len` je celoštevilski večkratnik `seg_len`.

Pri praznem filtru je `n` enak 0 in polje prstnih odtisov je prazno, vendar je poizvedba še vedno mogoča.

## Neuspešna gradnja in poškodbe

Gradnja Binary Fuse lahko pri skrajnih vhodih ne uspe in vrne `Error::BuildFailed`, ne povzroči pa panike. Če gradnja particije ne uspe, particijo prepolovite in jo znova zgradite; če še vedno ne uspe, se za to particijo filter ne zgradi in bralna pot neposredno poizveduje po podatkovnih straneh. Brez vračanja na Bloom.

Poškodbe vsebine prstnih odtisov ni mogoče odkriti s preverjanjem postavitve. Bralna stran mora najprej preveriti zunanji crc32 in nato poklicati `Ref::from_parts`; če preverjanje preskoči, lahko obstoječi ključ napačno razglasi za neobstoječega. Neskladna postavitev vrne `Error::InvalidLayout` ali `Error::LengthMismatch`.

Implementacija je odvisna od [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) in [ihash](https://crates.io/crates/ihash); vse so na voljo tudi za `no_std`. Kadar je omogočena lastnost `std`, `FastLocalBloom`, `FastBloom` in `Ribbon` prek `fearless_simd` samodejno vklopijo prekplatno vektorsko pospeševanje, kadar pa ni, se uporabi skalarna implementacija.

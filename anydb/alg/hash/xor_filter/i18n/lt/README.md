# xor_filter

Statinis „Binary Fuse" filtras, skirtas LSM „SST" skilnių filtro sluoksniui.

Rašant raktai hšiuojami į `u64` ir pagal juos kuriamas lentelė; skaitant atsakoma tik „tikrai neegzistuoja" arba „galbūt egzistuoja" – klaidingai neigiamų rezultatų nėra. 8 bitų pirmažymiai su 1 mln. raktų – apie 9 bitai/raktą, klaidingai teigiamų dažnis apie 0,4 %, kiekvienam užklausimui – 3 atminties prieigos.

Nepriklauso nuo `std`, naudoja tik `alloc`. Filtras pats apie save neinformuoja: deskriptorius, raktų skaičius ir pirmažymių masyvas – tai visas turinys; magiškas skaičius, antraštė, baitynių tvarka ir kontrolinė suma – tai išorinio „SST" puslapio langelio atsakomybė. Skaitant galima tiesiog pasiskolinti pirmažymius iš kešinio bloko, nereikia dekodinti viso filtro.

## Darbo greitis

1 mln. raktų, 100 tūz. užklausimų, Apple M2 Max, release suradimas. Greičio lentelė rodo našumą, vienetai – milijonai operacijų per sekundę, kuo didesnis, tuo geriau; atminties lentelė – kuo mažesnis, tuo geriau. Išankstinio hšavimo kelias gauna aukštesniame lygmenyje jau apskaičiuotą `u64`, ihash raktų kelias hšavimą pradeda nuo pirminio rakto.

<!-- BENCH:BEGIN -->

![Darbo greičio palyginimas](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementacija | Kurimas, mln. raktų/s | Pataikymai, mln. užklausų/s | Nepataikymai, mln. užklausų/s |
| --- | ---: | ---: | ---: |
| xor_filter (išankstinis maišymas) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (talpyklos vaizdas) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementacija | Bitai/raktas | Klaidingai teigiamų dažnis | Atmintis |
| --- | ---: | ---: | ---: |
| xor_filter (išankstinis maišymas) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Tarptinklio vektorinio pagreitino palyginimas

Naudojant `cargo +nightly bench -p xor_filter --bench simd` Apple M2 Max atlikti faktiniai matavimai (262144 raktai, 100 000 užklausų, visi vektoriai ir skaliariniai keliai davė visiškai identiškus rezultatus):

- `FastLocalBloom` pataikymai: skaliarinis 197,35 M užklausų/s, vektorinis 368,69 M užklausų/s, masinis 405,07 M užklausų/s
- `FastLocalBloom` nepataikymai: skaliarinis 72,76 M užklausų/s, vektorinis 379,43 M užklausų/s, masinis 429,46 M užklausų/s
- `Ribbon` 7 b. pataikymai: skaliarinis 22,09 M užklausų/s, vektorinis 93,79 M užklausų/s, masinis 110,89 M užklausų/s
- `Ribbon` 7 b. nepataikymai: skaliarinis 22,57 M užklausų/s, vektorinis 93,92 M užklausų/s, masinis 112,53 M užklausų/s
- `Ribbon` 8 b. pataikymai: skaliarinis 26,56 M užklausų/s, vektorinis 175,78 M užklausų/s, masinis 247,82 M užklausų/s
- `Ribbon` 8 b. nepataikymai: skaliarinis 26,70 M užklausų/s, vektorinis 175,50 M užklausų/s, masinis 253,93 M užklausų/s
- `Bf8` masinis tyrimas: pataikymai 1046,87 M užklausų/s, nepataikymai 982,24 M užklausų/s

„Išankstinis hšavimas" reiškia, kad įėjimas jau yra `ihash::hash64` `u64`, filtras atlieka tik vieną bitų rotaciją pagal sėklą, nebeapskaičiuoja pilno hšo. Palyginant su `xorf` ir `xorfilter-rs`, žiūrėti šią eilutę – visos trys tikrina tik filtrą. „ihash raktas" apima kiekvieno rakto hšavimo kainą ir atstovauja galutiniam laiko tarpui nuo pirminių rakto baitynių, įeinančių į filtrą.

Užklausos kelias: kiekvienam raktui fiksuota 3 pirmažymių skaitymo, 3 „XOR" ir viena palyginimo – be šakojimų. 4 krypčių grupinis užklausimas persipina 12 skaitymų; maži skiliniai L1 lygyje yra apie 10 % greičesni už nuoseklius užklausimus.

Kuriant pirmažymių masyvas nulizuojamas, nepriskirtos vietos lieka 0 – taupomas vienas pilnas masyvo užpildymas. Kuriant nepavykus kartojama iki 1000 kartų; kiekvieną kartą atnaujinamas tik skaičių masyvas, vietų užpildymo žymės ir pirmažymių masyvas, nebepriskiriama iš naujo.

Skilniui kuriant: 4K raktų – apie 11 bitų/raktą, 32K raktų – apie 9,75 bitų/raktą, 64K raktų – apie 9,5 bitų/raktą, 1 mln. raktų – apie 9,0 bitų/raktą; užklausų našumas nuo 4K iki 64K praktiškai nekeičiasi. Tolydinai saugant galima naudoti 64K raktų; saugant pagal 4 KiB langelius – 32K raktų, 3 KiB tiriamojo langas kerta daugiausiai 2 langelius, 64K – visada 2 langelius.

Palyginimo objektai – [xorf 0.13](https://crates.io/crates/xorf) ir [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 ir `xorfilter-rs` naudoja tą patį bibliotekos pavadinimą, `fusefilter` 0.1.0 negalima sukompiliuoti dabartiniame „nightly", abu nėra įtraukti į automatinį benchmarkingą.

`./bench.sh` paleidžia „Criterion", perskaitys `target/criterion`, sukuria SVG ir pakeičia aukščiau esančius lentelę ir vaizdą. Įkėlus nepavykus – išlaikomas `i18n/zh/bench.svg` vietinis failas.

## Naudojimas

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

Tas pats raktas rašant ir užklausiant privalo naudoti tą patį hšavimo funkciją. Raktų sąsaja fiksuotai naudoja `ihash::hash64`. Jei aukštesniame lygmenyje šis hšas jau apskaičiuotas, naudoti išankstinio hšavimo sąsają ir išvengti antro hšavimo.

## Sąsaja

### Kurimas

- `Bf8::from_keys(&keys)`: priima pirminius raktus, viduje su `ihash::hash64` hšuoja, rūšiuoja ir deduplikuoja.
- `Bf8::try_from_hashes(&hash_li)`: priima hšus bet kokia tvarka, viduje rūšiuoja ir deduplikuoja, tinka atvejams, kai aukštesniame lygmenyje hšai jau apskaičiuoti.
- `Bf8::from_sorted_hashes(&hashes)`: reikalauja griežtai didėjančios tvarkos, taupo rūšiavimą ir kopijavimą, tinka „SST" kurimo etape jau surūšuotiems hšams.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: iš naujo sukuria valdomą filtrą iš kviečiojo turimo deskriptoriaus ir pirmažymių. Kviečiantis privalo pirmiausia patikrinti išorinį `crc32` ir ilgį.
- `Scratch::with_capacity(key_n)` rezervuoja pakartotinai naudojama laikina atmintis. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` naudoja tą pačią laikinę atmintį, vengdamas kartotinai priskirti „peeling" masyvą kiekvienam skilniui. Laikina atmintis neserizuojama, grynas kurimo masyvas – apie 26 B/raktą, su hšų buferiu – apie 34 B/raktą.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (arba `with_key_count_and_bits`): 64 baitų lygiuoto blokinio Bremo filtro kūrimo modulis, skirtas srautiniam vienkartiniam kūrimui; kvietus `push_hash` bitai nustatomi tiesiogiai, pilna raktavimo masyvis nebuferiuojama, `finish()` tuščiam įvedimui grąžina `None`, o `byte_len_for_keys` leidžia iš anksto įvertinti priskiriamą baityčių skaičių.

### Užklausos

- `contains(hash)`: užklausia jau hšuotą `u64`, nebe hšuoja.
- `contains_key(key)`: užklausia pirminį raktą, viduje hšuoja su `ihash::hash64`.
- `contains_keys(keys, out)`: grupinis pirminių raktų užklausimas, kiekvienas raktas hšuojamas tik kartą, 4 krypčių persipynimas.
- `contains_batch(hashes, out)`: grupinis išankstinių hšų verčių užklausimas, rezultatai rašomi į `out`.
- `contains_batch_vec(hashes)`: grupinis išankstinių hšų verčių užklausimas, grąžina naujai priskirtą `Vec<bool>`.

Grupinės sąsajos apdoroja tik `keys` ir `out` bendrąjį priešą, peržengusius įrašus palieka be pokyčių.

### Pasiskolinimas ir atstatymas

- `as_ref()`: nulinio kopijavimo filtro pasiskolinimas.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: iš kešinio bloke esančio deskriptoriaus ir pirmažymių skilties atkuria vaizdą, tikrina tik išdėstymą ir ilgį.
- `Filter::from_parts` priima `Vec`, `Ref::from_parts` priima skiltį; pirmasis valdo pirmažymius, antrasis juos pasiskolina.
- `desc()` grąžina `Desc`, `fingerprint_li()` grąžina pirminį pirmažymių masyvą.

`Bf8`, `Bf16`, `Bf32`, `Bf64` – keturių pirmažymių plotių pakeičiamieji. Pagal nutylėjimą – `Bf8`; norint mažesnio klaidingai teigiamų dažnio – `Bf16`, apie 18 bitų/raktą, klaidingai teigiamų dažnis apie 0,0015 %.

### Langelių tyrimas

„SST" pirmažymių masyvas gali būti saugomas ne tolydinuose 4 KiB šaltų languose. Tokiu atveju nesukuriama `Ref`, tiesiogiai naudojami `Desc` tyrimui:

- `Desc::probe::<T>(hash)` grąžina `Probe { fingerprint, index_li }`, trys indeksai patenka į tris nuoseklius segmentus, langas – `3 * seg_len`.
- Saugyklos sluoksnis su `index * size_of::<T>()` apskaičiuoja baitynių poslinkį, tada padalinus iš `slot_bytes` gaunamas langelio numeris ir langelio vidinis poslinkis; kraunami tik langelius, dengiančius langą (32K – paprastai 1–2, 64K – daugiausiai 3), patikrinus langelio `crc` perskaityta trys pirmažymiai ir atliekamas „XOR".
- `Desc::fingerprint_len()` grąžina bendrą pirmažymių skaičių, naudojama langelių apdengimui patikrinti.

„Bf8" atveju 32K raktų skilniui `seg_len` – 1024, langas – 3 KiB, kerta daugiausiai 2 4 KiB langelius; 64K raktų skilniui langas – 6 KiB, visada kerta 2 langelius („Bf16" langas – 12 KiB, kerta 3 langelius).

### Metaduomenys

- `len()`: įterptų hšų skaičius.
- `is_empty()`: ar filtras tuščias.
- `bits_per_key()`: pirmažymių bitų kiekis vienam raktui.
- `bytes()`: pirmažymių masyvo baitynių skaičius, neįskaitant išorinės antraštės ir kontrolinės sumos.

## Atskleista forma

Filtras nerašo antraštės ir nerašo magiško skaičiaus. Išorinis „SST" puslapio langelis atsako už `kind`, skilnio numerį, ilgį ir `crc32`, todėl tie patys pirmažymiai gali būti įdedami į „SST" puslapį, kešą ar „mmap" be pakartotinio dekodavimo.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: įterptų hšų skaičius
- Pirmažymių masyvas: `seg_count_len + 2 * seg_len` elementų, plotis – 8, 16, 32 arba 64 bitų
- Baitynių tvarka ir vientisumas: nustato išorinis sluoksnis, rašant ir skaitant privalo sutapti

Pirmažymių masyvo ilgis viadmai nustatomas deskriptoriaus. `seg_len` – 2 laipsnis, ne mažesnis už 4, didžiausias – 1048576; `seg_count_len` – `seg_len` sveikoji kartotinis.

Tuščiam filtrui `n` lygu 0, pirmažymių masyvas tuščias, vis tiek galima užklausinėti.

## Kurimo nepavykimas ir pažeidimas

„Binary Fuse" kurimas ekstremaliomis įvestimis gali nepavykti – grąžinamas `Error::BuildFailed`, panikos nebus. Skilniui nepavykus kurti – skilnis suskaldytas perpus ir sukuriamas iš naujo; vėl nepavykus – tam skilniui filtras nenusukamas, skaitymo kelias tiesiogiai užklauso duomenų puslapį. Atgal į „Bloom" nebe grįžtama.

Pirmažymių turinio pažeidimo išdėstymo patikra nenustato. Skaitant privalo pirmiausia patikrinti išorinį `crc32`, tada kviečiama `Ref::from_parts`; patikrinimo praleidus galima klaidingai nustatyti, kad egzistuojantis raktas neegzistuoja. Išdėstymo nesutapdavus grąžinamas `Error::InvalidLayout` arba `Error::LengthMismatch`.

Įgyvendinimas priklauso nuo [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) ir [ihash](https://crates.io/crates/ihash); visi gali būti naudojami su `no_std`. Įjungus `std` funkciją, `FastLocalBloom`, `FastBloom` ir `Ribbon` per `fearless_simd` automatiškai įgalina tarptinklio vektorinį pagreitį, o neįjungus – pereina prie skaliarinio įgyvendinimo.

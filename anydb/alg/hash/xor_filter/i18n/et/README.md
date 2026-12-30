# xor_filter

Statiline Binary Fuse filter, ette nähtud LSM SST partitsiooni filtri kihile.

Kirjutamisel hahšitatakse võtmed `u64`-ks ja ehitatakse tabel; lugemine vastab ainult „ei ole kindlasti olemas" või „võib olla olemas" — valesti negatiivseid pole. 8-bitsised sõrmed 1 M võtmega annavad u ~9 bits/võti, valesti positiivse määr u 0.4 %, igal päringul 3 mälupuutet.

Ei sõltu `std`-st, kasutab ainult `alloc`-i. Filter on iseendalt mitteiseseisev: deskriptor, võtmete arv ja sõrmede maatriks on kogu sisu; maagiaarv, päis, báites järjekord ja kontrollsumma on väliskihilise SST lehekülje salve kohus. Lugeja võib otse laenata sõrmede maatriksi käibelolevast kassiblokist, ilma kogu filteri dekodeerimata.

## Täpsus

1 M võtit, 100 K päringut, Apple M2 Max, release ehitus. Kiirustabel on toodud läbipangana miljonis operatsioonis sekundis — mida suurem, seda parem; mälutabelis on jälle väiksem parem. Eelhahšistamise teed saab ülemkihi poolt juba arvutatud `u64`-i; ihash key tee hahšitab esialgsetest võtmetest.

<!-- BENCH:BEGIN -->

![](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Rakendus | Ehitus M võtit/s | Otsinguga M päringut/s | Otsinguta M päringut/s |
| --- | ---: | ---: | ---: |
| xor_filter (eelhashitud) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (puhverdusvaade) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Rakendus | bits/võti | Valesti positiivse määr | Mälu |
| --- | ---: | ---: | ---: |
| xor_filter (eelhashitud) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Platvormideüleste vektorkiirenduse võrdlus

Apple M2 Max-il tehtud mõõtmised `cargo +nightly bench -p xor_filter --bench simd` abil (262144 võtit, 100 000 päringut; kõik vektor- ja skaalateede tulemused on täiesti identsed):

- `FastLocalBloom` tabamus: skaalaline 197.35 M päringut/s, vektorpõhine 368.69 M päringut/s, partii 405.07 M päringut/s
- `FastLocalBloom` ebatäbamus: skaalaline 72.76 M päringut/s, vektorpõhine 379.43 M päringut/s, partii 429.46 M päringut/s
- `Ribbon` 7 bitti tabamus: skaalaline 22.09 M päringut/s, vektorpõhine 93.79 M päringut/s, partii 110.89 M päringut/s
- `Ribbon` 7 bitti ebatäbamus: skaalaline 22.57 M päringut/s, vektorpõhine 93.92 M päringut/s, partii 112.53 M päringut/s
- `Ribbon` 8 bitti tabamus: skaalaline 26.56 M päringut/s, vektorpõhine 175.78 M päringut/s, partii 247.82 M päringut/s
- `Ribbon` 8 bitti ebatäbamus: skaalaline 26.70 M päringut/s, vektorpõhine 175.50 M päringut/s, partii 253.93 M päringut/s
- `Bf8` partiiotsing: tabamus 1046.87 M päringut/s, ebatäbamus 982.24 M päringut/s

"Eelehahšitud" tähendab, et sisend on juba `ihash::hash64`-i `u64`; filter teeb ainult ühe seedi järgi bitide pööramise ega arvuta täis hahši. `xorf`-i ja `xorfilter-rs`-iga võrdlemisel vaadake seda rida — kõigist kolmest mõõdetakse ainult filterit ennast. „ihash key" hõlmab iga võtme hahšimiskulud ja esindab lõpptulemuslikku aega esialgsetest võtmte bittidest filterini.

Päringuteel on iga võtme kohta fikseeritult 3 sõrme lugemist, 3 XOR-i ja 1 võrdlus, harueta. 4-tee partiidpäring paigutab 12 lugemist vahelduvalt; väikese partitsiooni puhul L1-s on see umbes 10 % kiirem kui järjepidev päring.

Ehitamisel on sõrmede maatriks nullinitialiseeritud; eraldamata salve jäävad 0, säästaks täismassiivi täitmise. Ehituse ebaõnnestumisel kordub proov kuni 1000 korda, iga kord taastatakse ainult loenduri maatriks, salve hõivemärgid ja sõrmede maatriks — ümbereraldamata.

Partitsiooni ehitamisel: 4K võtit u 11 bits/võti, 32K u 9.75 bits/võti, 64K u 9.5 bits/võti, 1M u 9.0 bits/võti; päringu läbipange 4K-st 64K-ni peaaegu muutumatute. Järjestikus asus võib kasutada 64K võtit; 4 KiB salvesse asustamisel kasuta 32K võtit, 3 KiB otsimisaken hõlmab maksimaalselt 2 salvi, 64K hõlmab alati 2 salvi.

Võrdluseks on [xorf 0.13](https://crates.io/crates/xorf) ja [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 ja `xorfilter-rs` jagavad sama kasti nime; `fusefilter` 0.1.0 ei kopeeri praegusel nightly-l — mõlemat pole kaasatud automaatsesse väärtusest.

`./bench.sh` käivitab Criterioni, loeb `target/criterion`, genereerib SVG-i ja asendab ülal olevad tabelid ja pildid. Üleslaadimise ebaõnnestumisel jäetakse kohalik `i18n/zh/bench.svg` fail alles.

## Kasutamine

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

Sama võti peab kirjutamisel ja päringul kasutama sama hahšifunktsiooni. Võtme liides kasutab fikseeritult `ihash::hash64`-i. Kui ülemkiht on selle hahši juba arvutanud, kasuta eelehahšistamise liidest, et vältida teist hahšimist.

## Liides

### Ehitus

- `Bf8::from_keys(&keys)`: aktsepteerib esialgseid võtmeid; sisemiselt hahšitab `ihash::hash64`-iga, sorteerib ja dubleeringuid eemaldab.
- `Bf8::try_from_hashes(&hash_li)`: aktsepteerib hahše mistahes järjekorras; sisemiselt sorteerib ja dubleeringuid eemaldab, sobiv olukorras, kus ülemkiht on hahsed juba arvutanud.
- `Bf8::from_sorted_hashes(&hashes)`: nõuab rangelt kasvavat järjekorda, säästaks sorteerimise ja kopeerimise, sobiv olukorras, kus SST ehitusfaasis on hahsed juba järjestatud.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: taastab kutsuja omaduses olevatest deskriptorist ja sõrmedest owned filteri. Kutsuja peab esmalt kontrollima välist crc32-d ja pikkust.
- `Scratch::with_capacity(key_n)` reserveerib taaskasutatava vaheala. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` kasutavad sama vaheala, vältides korduvat peeling maatriksi eraldamist partitsiooni kaupa. Vaheala ei seerita; puhas ehitusmaatriks u 26 B/võti, hahsibuforiga u 34 B/võti.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (või `with_key_count_and_bits`): voogedastusega ühe läbiminekuga koostamiseks mõeldud 64-baidise joondusega blokkpõhine Bloomi sõeluri koostaja; `push_hash` seadib bitti otse ega talleta kogu hashide massiivi vahemällu, `finish()` tagastab tühise sisendi korral `None` ning jaotatavate baitide arvu saab eelnevalt hinnata funktsiooniga `byte_len_for_keys`.

### Päring

- `contains(hash)`: pärib juba hahšitud `u64`-i, ei hahšita uut korda.
- `contains_key(key)`: pärib esialgse võtme, sisemiselt hahšitab `ihash::hash64`-iga.
- `contains_keys(keys, out)`: pärib partii esialgseid võtmeid, iga võti hahšitatakse üks kord, 4-tee vahelduvus.
- `contains_batch(hashes, out)`: pärib eelehahšitud väärtusi, tulemused kirjutatakse `out`-i.
- `contains_batch_vec(hashes)`: pärib eelehahšitud väärtusi, tagastab uue eraldatud `Vec<bool>`.

Partiiliidesed töödlevad ainult `keys` ja `out` ühist eelmist; liigseid kirjeid jäetakse algväärtusega.

### Laenamine ja taastamine

- `as_ref()`: nullkoopia filteri laenamine.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: taastab vaate kassiblokis olevast deskriptorist ja sõrmete lõigust; kontrollib ainult paigutust ja pikkust.
- `Filter::from_parts` vastuvõt `Vec`-i, `Ref::from_parts` vastuvõt lõigu; esmine omab sõrmeid, teine laenab.
- `desc()` tagastab `Desc`-i, `fingerprint_li()` tagastab esialgse sõrmete maatriksi.

`Bf8`, `Bf16`, `Bf32`, `Bf64` on neli sõrme laiuse pseudonüümid. Vaikimisi kasutatakse `Bf8`-i; madalama valesti positiivse määra jaoks kasuta `Bf16`-t, u 18 bits/võti, valesti positiivne määr u 0.0015%.

### Salveotsimine

SST sõrmede maatriks võib asuda mitte-järjestikulistes 4 KiB toorus salves. Sellisel juhul ei konstrueeri `Ref`-i; otsi otse `Desc`-iga:

- `Desc::probe::<T>(hash)` tagastab `Probe { fingerprint, index_li }` — kolm indeksi jäävad kolme järjestikku lõiku sisse, akna suurus on `3 * seg_len`.
- Salvestuskiht teisendab `index * size_of::<T>()` báiteniheks, jagab seejärel `slot_bytes`-ga, et saada salve number ja salve sisetu nihe; laeb ainult akna katvatavaid salve (32K puhul tavaliselt 1–2, 64K puhul kuni 3), kontrollib salve crc-d ja loeb kolm sõrme ning teeb XOR-i.
- `Desc::fingerprint_len()` tagastab sõrmete koguarvu, mida kasutatakse salve katmise kontrolliks.

Bf8 puhul on 32K võtme partitsiooni `seg_len` 1024, akna suurus 3 KiB, maksimaalselt 2 4 KiB salvi; 64K võtme partitsiooni akna suurus 6 KiB, alati 2 salvi (Bf16 akna suurus 12 KiB, 3 salvi).

### Metaandmed

- `len()`: sisestatud hahside arv.
- `is_empty()`: kas filter on tühi.
- `bits_per_key()`: sõrme bite arv võtme kohta.
- `bytes()`: sõrmede maatriksi báites arv, välist päist ja kontrollsummat arvestamata.

## Avalik formaat

Filter ei kirjuta päist ega maagiaarvu. Välist kihiline SST lehekülje salve vastutab liigi, partitsiooninumbri, pikkuse ja crc32 eest, seega saab sama sõrmede andmekogukogu panna SST leheküljele, kassile või mmap-i, ilma uuesti kodeerimata.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: sisestatud hahside arv
- Sõrmede maatriks: `seg_count_len + 2 * seg_len` elementi, laius 8, 16, 32 või 64 biti
- Báites järjekord ja terviklikkus: määrab väline kiht, kirjutamine ja lugemine peavad olema ühtsed

Sõrmede maatriksi pikkus on unikaalselt määratud deskriptoriga. `seg_len` on 2 aste, mis on vähemalt 4, maksimaalselt 1048576; `seg_count_len` on `seg_len` täisarvuline kordne.

Tühja filteri `n` on 0, sõrmede maatriks on tühi; päring on endiselt võimalik.

## Ehituse ebaõnnestumine ja riknemine

Binary Fuse ehitus võib äärmuslikel sisenditel ebaõnnestuda, tagastades `Error::BuildFailed` ilma panikuudeta. Partitsiooni ehituse ebaõnnestumisel hoobata partitsioon pooleks ja ehitatakse uuesti; kui siiski ebaõnnestub, siis selle partitsiooni filteri ei looda ja lugemisteed pärib andmelehekülgi otse. Tagasilangus Bloomi ei toimimu.

Sõrmede sisu rikkenet ei saa paigutuse kontrolliga avada. Lugeja peab esmalt kontrollima välist crc32-d enne `Ref::from_parts` kutset; kontrolli äraarutamine võib olemasoleva võtme valesti puuduhaavaks märgata. Paigutuse mittesobivus tagastab `Error::InvalidLayout` või `Error::LengthMismatch`.

Implementatsioon sõltub teegidest [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) ja [ihash](https://crates.io/crates/ihash); kõiki neist saab kasutada ka `no_std` keskkonnas. Kui `std` funktsionaalsus on lubatud, aktiveerivad `FastLocalBloom`, `FastBloom` ja `Ribbon` automaatselt platvormideülese vektorkiirenduse `fearless_simd` kaudu; selle puudumisel lülitutakse skaalalisele implementatsioonile.

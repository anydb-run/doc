# xor_filter

Staatinen Binary Fuse -suodatin, tarkoitettu LSM:n SST-osaston suodatuskerrokseen.

Kirjoituksessa avaimet hašovataan `u64`-muotoon ja taulu rakennetaan; luku vastaa vain "ei ole olemassa" tai "voi olla olemassa" – vääriä negatiiveja ei ole. 8 bittinen sormenjälki 1 000 000 avaimella on noin 9 bittia/avainta, väärien positiivien osuus on noin 0,4 %, ja jokainen haku tekee 3 muistivientiä.

Ei riipu `std`:sta, käyttää vain `alloc`:ia. Suodatin ei ole itsekuvaileva: deskriptori, avaimien määrä ja sormenjälkitaulukko ovat koko sisältö; taikaluuku, otsake, bittijärjestys ja tarkistussumma ovat ulomman SST-sivutappiokeen vastuulla. Lukupää voi lainata sormenjäljet suoraan välimuistilohkosta ilman koko suodattimen dekoodausta.

## Suorituskyky

1 000 000 avainta, 100 000 hakuoperaatiota, Apple M2 Max, release-rakennus. Nopeustaulu on läpäisykykyä, yksikkö on miljoona operaatiota sekunnissa – mitä suurempi, sitä parempi; muistitaulussa on edelleen pienempi parempi. Ennakkohašauspolku saa yläkerroksesta lasketun `u64`-arvon, ihash key -polku alkaa hašata alkuperäisestä avaimesta.

<!-- BENCH:BEGIN -->

![Suorituskyvyn vertailu](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Toteutus | Rakennus M avainta/s | Osumat M kyselyä/s | Osumattomat M kyselyä/s |
| --- | ---: | ---: | ---: |
| xor_filter（esihajautus） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（välimuistinäkymä） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Toteutus | bittit/avain | Väärien positiivien osuus | Muisti |
| --- | ---: | ---: | ---: |
| xor_filter（esihajautus） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Monialainen vektorikiihdytyksen vertailu

Testattu Apple M2 Max -laitteella komennolla `cargo +nightly bench -p xor_filter --bench simd` (262144 avainta, 100 000 hakua; kaikkien vektoristen ja skalaaristen reittien tulokset ovat täysin identtiset):

- `FastLocalBloom` osuma: skalaari 197.35 M hakua/s, vektori 368.69 M hakua/s, erä 405.07 M hakua/s
- `FastLocalBloom` ohitus: skalaari 72.76 M hakua/s, vektori 379.43 M hakua/s, erä 429.46 M hakua/s
- `Ribbon` 7 bittiä, osuma: skalaari 22.09 M hakua/s, vektori 93.79 M hakua/s, erä 110.89 M hakua/s
- `Ribbon` 7 bittiä, ohitus: skalaari 22.57 M hakua/s, vektori 93.92 M hakua/s, erä 112.53 M hakua/s
- `Ribbon` 8 bittiä, osuma: skalaari 26.56 M hakua/s, vektori 175.78 M hakua/s, erä 247.82 M hakua/s
- `Ribbon` 8 bittiä, ohitus: skalaari 26.70 M hakua/s, vektori 175.50 M hakua/s, erä 253.93 M hakua/s
- `Bf8` erähaku: osuma 1046.87 M hakua/s, ohitus 982.24 M hakua/s

"Ennakkohašaus" tarkoittaa, että syöte on jo `ihash::hash64`:n `u64`-arvo; suodatin tekee vain yhden seed:n mukaisen bittikierroituksen eikä laske täyttä hašia. Vertailussa `xorf`:n ja `xorfilter-rs`:n kanssa katsotaan tätä riviä – kaikki kolme testaavat vain suodattimen itse. "ihash key" sisältää jokaisen avaimen hašauskustannuksen ja edustaa päästä päähän kulkua alkuperäisistä avaimen tavuista suodattimeen.

Hakuropolussa jokainen avain tekee täsmälleen 3 sormenjälkilukua, 3 XOR:ää ja yhden vertailun – ei haaroituksia. 4-parallelinen erähaku järjestää 12 lukua vuorotellen, ja pienet osastot, jotka ovat L1-välimuistissa, ovat noin 10 % nopeampia kuin avain kerralla -haussa.

Rakennuksessa sormenjälkitaulukko alustetaan nollilla, jaossaamattomat solukohdat pysyvät 0:ssa, jolloin kokonaisen taulun täyttö vältyy. Rakennuksen epäonnistumisen uudelleenyritys tehdään enintään 1000 kertaa, ja jokaisella kerralla resetoidaan vain laskentataulukko, solukohdan varausmerkit ja sormenjälkitaulukko – ei uudelleenallokointia.

Osaston rakennuksessa: 4K avainta noin 11 bittia/avainta, 32K avainta noin 9,75 bittia/avainta, 64K avainta noin 9,5 bittia/avainta, 1M avainta noin 9,0 bittia/avainta; haketuotanto 4K–64K välillä on lähes muuttumatonta. Jatkuvassa tallennuksessa voi käyttää 64K avainta; 4 KiB solukohdan tallennuksessa käytetään 32K avainta – 3 KiB:n tutkaisuikkuna ylittää enintään 2 solukohtaa, ja 64K ylittää aina 2 solukohtaa.

Vertailukohteena on [xorf 0.13](https://crates.io/crates/xorf) ja [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 ja `xorfilter-rs` käyttävät samaa kirjaston nimeä, ja `fusefilter` 0.1.0 ei käännny nykyisellä nightly-työvaiheella – kumpaakaan ei sisällytetty automaattisiin vertailutesteihin.

`./bench.sh` suorittaa Criterionin, lukee `target/criterion`-hakemiston, generoi SVG:n ja korvaa yllä olevan taulukon ja kuvan. Jos lataus epäonnistuu, pidetään `i18n/zh/bench.svg`-paikallinen tiedosto.

## Käyttö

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

Sama avain on käytettävä samalla hašausfunktiolla sekä kirjoituksessa että haussa. Avaimen rajapinta käyttää aina `ihash::hash64`:ää. Jos yläkerros on jo laskenut hašin, käytetään ennakkohašausrajapintaa uudelleenkäyttöön, jotta toinen hašaus vältyy.

## Rajapinta

### Rakennus

- `Bf8::from_keys(&keys)`: ottaa alkuperäiset avaimet, hašaa, lajittelee ja poistaa duplikaatit sisällä `ihash::hash64`:llä.
- `Bf8::try_from_hashes(&hash_li)`: ottaa hašit mistä tahansa järjestyksessä, lajittelee ja poistaa duplikaatit sisällä; sopii tilanteisiin, joissa yläkerros on jo laskenut hašit.
- `Bf8::from_sorted_hashes(&hashes)`: edellyttää täydellisen nousevan järjestyksen, säästää lajittelu- ja kopioinnin, sopii SST-rakennusvaiheessa jo järjestetyille hašeille.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: rakentaa omistavan suodattimen kutsujan omista deskriptorista ja sormenjäljistä. Kutsujan on ensin validoitava ulompi crc32 ja pituus.
- `Scratch::with_capacity(key_n)`: varaa uudelleenkäytettävän väliaikaisen muistin. `from_keys_with`, `try_from_hashes_with` ja `from_sorted_hashes_with` käyttävät samaa väliaikaista muistia, välttäen peeling-matriisin uudelleenallokoinnin jokaisella osastolla. Väliaikainen muisti ei serialisoida – pelkkä rakennusmatriisi on noin 26 B/avainta, hašipuskuri mukaan lukien noin 34 B/avainta.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (tai `with_key_count_and_bits`): 64 tavun kohdistuksella varustettu lohkomainen Bloomin suodattimen rakentaja, joka on tarkoitettu suoratoistoon perustuvaa yhden läpäisyn rakennusta varten; `push_hash` asettaa bitit suoraan ilman koko hash-taulukon välimuistiin tallentamista, `finish()` palauttaa tyhjällä syötteellä arvon `None`, ja allokaation tavumäärä voidaan arvioida etukäteen `byte_len_for_keys`:llä.

### Haku

- `contains(hash)`: hakee jo hašovoidun `u64`-arvon, ei hašovata uudelleen.
- `contains_key(key)`: hakee alkuperäistä avainta, hašaa sisällä `ihash::hash64`:llä.
- `contains_keys(keys, out)`: erähaussa alkuperäisiä avaimia, jokainen avain hašoitetaan vain kerran, 4-parallelinen vuorottelu.
- `contains_batch(hashes, out)`: erähaussa ennakkohašovoiduja arvoja, tulos kirjoitetaan `out`:hin.
- `contains_batch_vec(hashes)`: erähaussa ennakkohašovoiduja arvoja, palauttaa uudelleenallokoidun `Vec<bool>`.

Erärajapinnat käsittelevät vain `keys`in ja `out`in yhteisen etuosan; ylijäävät merkinnät säilyttävät alkuperäiset arvonsa.

### Lainaus ja uudelleenrakennus

- `as_ref()`: lainaa suodattimen kopioimatta.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: rakentaa näkymän välimuistilohkon deskriptorista ja sormenjälkien pallosta, validoi vain asettelun ja pituuden.
- `Filter::from_parts` vastaanottaa `Vec`-kokoelman, `Ref::from_parts` vastaanottaa palan; edellinen omistaa sormenjäljet, jälkempi lainaa.
- `desc()`: palauttaa `Desc`:n, `fingerprint_li()`: palauttaa alkuperäisen sormenjälkitaulukon.

`Bf8`, `Bf16`, `Bf32` ja `Bf64` ovat neljän sormenjälkileveyden aliakset. Oletuksena käytetään `Bf8`:ää; matalamman väärien positiivien osuuden tarpeessa käytetään `Bf16`:ta, noin 18 bittia/avainta, väärien positiivien osuus noin 0,0015 %.

### Solukohdan pohjainen tutkaisu

SST:n sormenjälkitaulukko voi olla tallennettuna epäjatkuisissa 4 KiB:n paljaissa solukohdissa. Tällöin `Ref`:iä ei rakenneta, vaan tutkaisu suoritetaan suoraan `Desc`:n avulla:

- `Desc::probe::<T>(hash)` palauttaa `Probe { fingerprint, index_li }` – kolme indeksiä sijoittuu kolmeen peräkkäiseen jaksioon, ikkuna on `3 * seg_len`.
- Tallennuskerros muuntaa `index * size_of::<T>()` tavuoffsetiksi, jakaa `slot_bytes`:illä saadakseen solukohdan numeron ja solukohdan sisäisen offsetin, ladataan vain ikkunan kattamat solukohdat (32K:llä yleensä 1–2, 64K:llä enintään 3), validoidaan solukohdan crc ja luetaan kolme sormenjälkeä ja XOR:ataan.
- `Desc::fingerprint_len()` palauttaa sormenjälkien kokonaismäärän, jota käytetään solukohdissa kattavuusalueen validointiin.

Bf8:n mukaan 32K avaimen osastolla `seg_len` on 1024, ikkuna 3 KiB, enintään 2 4 KiB:n solukohtaa; 64K avaimen osaston ikkuna on 6 KiB ja ylittää aina 2 solukohtaa (Bf16:llä ikkuna 12 KiB, ylittää 3 solukohtaa).

### Metatiedot

- `len()`: lisättyjen hašejen määrä.
- `is_empty()`: onko suodatin tyhjä.
- `bits_per_key()`: avain kohtaa käytettyjen sormenjälkibittien määrä.
- `bytes()`: sormenjälkitaulukon tavumäärä, ei sisällä ulompaa otsaketta eikä tarkistussummaa.

## Julkinen muoto

Suodatin ei kirjoita otsaketta eikä taikaluukkua. Ulompi SST-sivutappi hoitaa kindin, osastonumeron, pituuden ja crc32:n, joten sama sormenjälkijoukko voidaan sijoittaa SST-sivulle, välimuistiin tai mmap:iin ilman uudelleen dekoodausta.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: lisättyjen hašejen määrä
- Sormenjälkitaulukko: `seg_count_len + 2 * seg_len` aluetta, leveys 8, 16, 32 tai 64 bittiä
- Bittijärjestys ja eheys: ulompi kerros määrää; kirjoituksen ja lukemisen on oltava yhteensopivia.

Sormenjälkitaulukon pituus määräytyy yksiselitteisesti deskriptorista. `seg_len` on kaksijätteen luku, ei alle 4, enintään 1048576; `seg_count_len` on `seg_len`:n kokonaislukulojake.

Tyhjässä suodattimessa `n` on 0 ja sormenjälkitaulukko on tyhjä; haku toimii silti.

## Rakennuksen epäonnistuminen ja vauriot

Binary Fuse -rakennus voi epäonnistua ääritilanteen syötteiden kanssa ja palauttaa `Error::BuildFailed`:in, ei panikoi. Jos osaston rakennus epäonnistuu, osasto jaetaan kahteen puoliskoon ja rakennetaan uudelleen; jos epäonnistuu silti, osastolle ei rakenneta suodatinta ja lukupolku hakee suoraan datasivuilta. Ei palata Bloom-suodattimeen.

Sormenjälkien sisällön vaurioita ei voi havaita asettelun validoinnilla. Lukupään on ensin validoitava ulompi crc32, ennen kuin kutsutaan `Ref::from_parts`:ia; validoinnin ohittaminen voi johtaa siihen, että olemassa oleva avain tulkitaan olemattomaksi. Asetteluristiriita palauttaa `Error::InvalidLayout`:n tai `Error::LengthMismatch`:n.

Toteutus riippuu moduuleista [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) ja [ihash](https://crates.io/crates/ihash), joita kaikki tukevat `no_std`-ympäristöä. Kun `std`-ominaisuus on otettu käyttöön, `FastLocalBloom`, `FastBloom` ja `Ribbon` aktivoivat automaattisesti monialaisen vektorikiihdytyksen `fearless_simd`:n avulla; ilman ominaisuutta toteuma palautuu skalaariseen.

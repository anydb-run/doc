# ihash

AES-vaihefunktioon perustuva alustarippumaton ei-kryptografinen hajautuskirjasto, joka tukee laajennettua tulostetta ja osoitettavaa virtauskoodia.

Kuuden `x86_64`- ja `aarch64`-isännän suorittamissa testeissä täysipituisten viipaleiden läpäisykapasiteetti oli testattujen 16 algoritmin paras, ja `HashMap` oli laatutestit läpäisseiden algoritmien paras. Lisäksi 32 / 64 / 128 / 256-bittiset versiot läpäisivät kaikki ilman yhtäkään epäonnistumista [smhasher3](https://crates.io/crates/smhasher3) -kirjaston 20 tilastollista laatutestiä (ei kryptografiseen käyttöön, eikä tarjoa kryptografista törmäyskestävyyttä).

Yleiset ei-kryptografiset tiivisteet kohtaavat tyypillisesti kaksi insinööristä kompromissia:

- Hashauspöydän nopeuteen keskittyvä toteutus, jossa alustojen välillä ei taata identtisiä tuloksia.
- Vain laiteohjeistoon suunnattu toteutus, jota ei voi kääntää WebAssembly-ympäristössä tai ilman AES-laajennusta.

`ihash` tarjoaa 32 / 64 / 128 / 256-bittiset etuliiteyhtenäiset tiivistelmät, minkä pituisen streamausavainvirran sekä 8-tavuisen hakutaulutilan.

Tulostulot ovat bit-tasolla identtisiä `x86_64`:n, `x86`:n, `aarch64`:n, sisäänrakennetun skalaarisen T-taulukon varajärjestelmän ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) ja puhtaasti CPU-ohjelmistovektorin ([fearless_simd](https://docs.rs/fearless_simd)) välillä; tukee `#![no_std]`-asetusta ja C ABI -exporttia.

${ ./bench/overview.md }

## Käyttö

Koko esimerkkikoodi löytyy kohteesta [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs), suorituskomento:

```bash
cargo run -p ihash --example basic --all-features
```

```rust
use std::hash::Hasher;

#[cfg(feature = "cpu")]
use ihash::cpu;
use ihash::{
  HashMap, HashMapExt, HashSet, HashSetExt, IHasher, Stream, hash_xof, hash32, hash64, hash128,
  hash256, seed,
};

fn main() {
  let msg = b"Hello World";

  // Siemenetön oletusrajapinta (deterministinen ja bitti bitiltä yhdenmukainen x86_64:llä, aarch64:llä ja puhtaalla CPU:lla).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Extendable-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Nimenomaan siemenen API sijaitsee `ihash::seed`:n alla.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Seekattava virta-salain (oletuksena siemenetön avain tai siemennetty avainsarja).
  let mut buf_li = *b"fast non-cryptographic stream cipher";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("stream  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Stateful Hasher and standard-style HashMap / HashSet.
  let mut hasher = IHasher::new();
  hasher.write(msg);
  hasher.write_u64(12345);
  println!("hasher  = 0x{:016x}", hasher.finish());

  let mut map: HashMap<&str, usize> = HashMap::new();
  map.insert("ihash", 1);
  let mut set: HashSet<&str> = HashSet::new();
  set.insert("ihash");
  println!(
    "map/set = {:?} / {}",
    map.get("ihash"),
    set.contains("ihash")
  );

  // Optional pure-CPU SIMD fallback (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Käännösasetukset

Suositellaan käynnistämään laitteelliset AES- ja perus-SIMD-ominaisuudet hankkeen tai työtilan juurikansion `.cargo/config.toml`-tiedostossa:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Miksi se on otettava käyttöön?

- Rust kääntää oletuksena vain vähimmäisen yhteisen ohjeen perustason. Ilman `+aes`-lippua laitteellinen AES jaetaan suoritusajan funktiokohdennusjärjelyn kautta, eikä käännin pysty sisällyttämään sitä `HashMap`-haukaisylaauseisiin eikä `<= 128 B` lyhyen avaimen kausipisteisiin.
- Kun `+aes` on otettu käyttöön, `0..=128 B` voidaan sisällyttää suoraan alitunnisteen yli natiiviksi AES-ohjeeksi; kun `std` on käytössä, `x86_64` päivittää `> 128 B`-tapaukset automaattisesti suoritusajan tunnistuksen perusteella `AVX + AES`-, `AVX2 + VAES`- tai `AVX-512F + VAES`-toteutuksiin.
- Laitteen yleisyys: Intel Westmere (2010), AMD Bulldozer (2011) ja myöhemmät `x86_64`-sivut sekä pääasialliset palvelin- ja työpöytä/mobiili `aarch64`-suorittimet tukevat natiivia laite-AES:ää.
- Ympäristöt, joissa ei ole laitteellista AES:ää: `rustflags`-lippujen jättäminen pois ohjaa automaattisesti sisäänrakennettuun skalaariseen T-taulu-varaltaukseen; `RISC-V` ja `WebAssembly` eivät vaadi lisäasetuksia; puhtaan CPU-ohjelmistovectorin kiihdytystä varten ota ominaisuus `cpu` käyttöön ja kutsu `ihash::cpu`-moduulia.

## Rajapinnat

### Oletusliittymä ilman siemeniä

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, toteuttaa `std::io::Read`-rajapinnan, kun `std` on käytössä
- `IHasher`: `new()`, `finish_u128()`, toteuttaa `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (`std`-ympäristössä jokaiselle lankalle satunnainen itsenäinen siemen; `no_std`-ympäristössä palautetaan siemen `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt` ja `HashSetExt` (käytettävissä, kun `std` on otettu käyttöön; perustuvat `hashbrown`-kirjastoon, tukevat `new()`- ja `with_capacity(cap)`-menetelmiä)

### Eksplisiittisen siemenen moduuli

Kiinteän `u64`-siemenen syöttämisessä kutsuta vastaavaa funktiota moduulista `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (johdettu funktiosta `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (kahdet jälkimmäiset vaativat `std`:n)

### Puhtaan ohjelmiston varamenetelmä ja C-rajapinta

- `ihash::cpu` (vaatii ominaisuuden `cpu`): peilaa juurimodulin kaikki funktiot, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (vaatii `std`:n, jakaa juurimodulin `HashMapExt` / `HashSetExt`-laajennukset) sekä `cpu::seed`-alimoduulin ja tarjoaa `*_with_level`-, `with_level`- ja `from_root_with_level`-silmäukset vapaille funktioille, `Stream`ille, `IHasher`ille, `IBuildHasher`ille ja siemenellä varustetuille joukkorakentajille, määritäten `fearless_simd::Level`-tasot.
- `ihash::c` (vaatii ominaisuuden `c`): exporttaa C ABI -symbolit, jotka vastaavat otsikkotiedostossa [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) määriteltyjä symboleja (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` sekä vastaavat `*_seed`-alkupisteet); staattisen kirjaston voi koota komennolla `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Ominaisuuskytkimet

- `std` (oletuksena käytössä): ottaa käyttöön `HashMap` / `HashSet` -joukot, suoritusajan ohjesetin jaon, `std::io::Read`-raitauksen ja jokaiselle lankalle satunnaisen hajautustaulusiemenen. Kun poistetaan käytöstä, ympäristö on `#![no_std]`.
- `cpu`: Ottaa käyttöön `ihash::cpu` -puhtaan ohjelmiston AES + SIMD-varatoimenpide.
- `c`: Vienti `ihash::c` -vakaita C-ABI-tunnuksia.

## Laajennettu ulostulo ja osoitteellinen virta

### Etujaksojen yhteensopivuus ja satunnainen osoitus

Perinteiset hajautukset palauttavat vain kiinteän pituuden kokonaislukuja; kun tarpeessa on enemmän pseudosatuksen tavuja, suolausta ja uudelleenlaskentaa vaaditaan yleensä. `ihash` laajentaa tuloksen mielivaltaisen pituisen tavuvirtaaksi:

- Etujaksot ovat bittitarkasti identtisiä: `hash32`, `hash64`, `hash128` ja `hash256` vastaavat `hash_xof`- ja `Stream`-tuloksen ensimmäisiä 4, 8, 16 ja 32 tavua; saman syötteen eri pituisia tiivistelmäjä voidaan katkaista yhdellä kerralla ilman uudelleenlaskentaa.
- Vakioaikainen osoitus: `Stream::seek(pos)` laskee suoraan lohkonumeron perusteella mielivaltaisen tavun osoitteen avainvirren tai paikan päällä tapahtuvan XOR-purkuoperaation ilman etukäteen generoitavien tavujen ketjua.

### Käyttökohteet

- Monen parametriryhmän johtaminen yhdestä tiivistelmästä: lasketaan `hash256` tai luetaan `hash_xof` kerran ja katkaistaan sieltä useita indeksejä, painotaulukoita tai alustusvektoreita Bloom-suodattimeen.
- Palateltujen virtauksen hämärtyminen ja rinnakkaiset lukuoperaatiot: useat langat, jotka pitävät samaa 256 bittin juursolmun, osoittavat oman siirtonsa kohdalle ja suorittavat `xor_keystream`-operaatiot rinnakkain.
- Deterministinen stressitestaus ja corpusgenerointi: generoidaan `Stream`-virkauksella GB-mittakaavan uudelleenluotavia pseudosatunnaishakuja ilman kokonaisen muistilohkon ennakkovarauksia.

`Stream` on tarkoitettu nopeaan ei-kryptografiseen virtauksen hämärtykseen; kun kryptografista salausta ja hyökkäysten vastustamista vaaditaan, valitaan standardikryptografiset joukot.

## Valintavertailu

Valinnassa on suorituskyvyn lisäksi arvioitava myös tulosteen bittileveys, yhteensopivuus eri alustoilla ja tietorakenteen koko.

### Ulostulon bittileveys ja virtaava laajennus

| Algoritma | Tulon leveys        | Laajennettu tulostus | Satelliittipohjainen pääsy tulovirtaan |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256 | Tuki                 | Tuki                                   |
| gxhash    | 32 / 64 / 128       | Ei tukea             | Ei tukea                               |
| lanehash  | 64 / 128            | Ei tukea             | Ei tukea                               |
| xxh3      | 64 / 128            | Ei tukea             | Ei tukea                               |
| foldhash  | 64                  | Ei tukea             | Ei tukea                               |
| ahash     | 64                  | Ei tukea             | Ei tukea                               |
| fxhash    | 32 / 64             | Ei tukea             | Ei tukea                               |

32 / 64 bittin tulokset sopivat muistissa säilytettyihin hajautustauluihin ja palatusten jakoon; pysyvään sisältöosoitukseen, sisällönpalasten deduplikointiin ja miljardiluokan kappaleen välimuistiin suositellaan 128 / 256 bittin tuloksia.

`ihash` leikkaa ylemmän puoliskon kierrokset käännösajankauden vakion generiittä käyttäen; lyhyiden tiivistelmien kutsut tapahtuvat ilman lisäkierroksia.

### Alustojen välinen yhdenmukaisuus ja suoritusympäristö

| Algoritma | Yhteensopivuus alustojen välillä                    | Laitteistopohjainen AES-varaval... | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Laitteisto / ohjelmistototeutus / skalaari          | Tuki                               | Tuki         |
| gxhash    | Yhteensopiva saman pääversion laitteistojen välillä | Käännös epäonnistuu                | Tuki         |
| lanehash  | Yhteensopiva alustojen välillä                      | Tuki                               | Tuki         |
| xxh3      | Yhteensopiva alustojen välillä                      | Tuki                               | Tuki         |
| foldhash  | Ei taattu                                           | Tuki                               | Tuki         |
| ahash     | Ei taattu                                           | Tuki                               | Tuki         |
| fxhash    | Ei taattu                                           | Tuki                               | Tuki         |

`foldhash`, `ahash` ja `fxhash` on suunnattu yksiprosessin muistissa säilytettyihin hajautustauluihin, ja ne eivät takaa arkkitehtuuririppumattomia tiivistelmiä; pysyvän indeksin verifiointi ja alustarajojen ylittävä välimuistipalotus vaatii bittitarkasti identtisiä tuloksia.

### Tilan koko ja hash-taulukon yleiskustannus

Seuraavassa on kunkin kirjaston virtausshaashin ja taulun siemenolotilanteen rakennekoko 64 bittisessä kohteessa (yksikkö: tavu; `ahash` pehmeässä varauksessa virtausosa on 32 tavua, `x86_64`-laite-AES:illä 48 tavua; `xxh3` mukautetulla siemenellä/avaimella rakennus- ja virtausosa nousevat 216 ja 576 tavuun):

| Algoritma | Virtaustila | Siementaulukon tila |
| -------- | -------: | ---------: |
| ihash     |           8 |                   8 |
| gxhash    |          16 |                  16 |
| lanehash  |          48 |                  24 |
| xxh3      |         384 |                   0 |
| foldhash  |          48 |                   8 |
| ahash     |          32 |                  32 |
| fxhash    |           8 |                   0 |
| std       |          72 |                  16 |

`IBuildHasher` ja `IHasher` vievät kumpikin vain 8 tavua; massiivisten pienten taulujen hallinnassa metadata vie vähemmän muistia, ja kuumapolku voidaan pitää yhdessä 64 bittin yleissuuntaisessa rekisterissä.

${ ./bench/quality.md }

## Suunnitteluperiaate

`ihash` yhdistää [gxhash](https://docs.rs/gxhash)in yhden ohjeen AES-vaihefunktiossa tapahtuvaa diffuusiota, [lanehash](https://crates.io/crates/lanehash)in useammalla ajoradalla tapahtuvaa palotettua rinnakkaislaskentaa ja [foldhash](https://docs.rs/foldhash)in yhden rekisterin tilan kääriä, taaten ainakin yhden AES-tilamuunnoksen jokaisille 16 tulostavulle.

Käännösaikana kaikki kierrosvakiot ja 16 ajoradan alun avaimet generoidaan kiinnitetystä pääsiemenestä `SplitMix64`-funktion kautta ja pakataan 64 tavun yhteneväksi luku- ja tallennusvakiotauluksi `TBL`; siemenettömässä kuumapolussa `TBL` esikehittää `sv0 = F(fin_li[6])` ja esilasken XOR-avaimet `lane_sv0_li[i] = lane_li[i] ^ sv0`, poistaen jokaisessa kutsussa siemenen kehityksen.

Seuraavassa `F(x) = MixColumns(ShiftRows(SubBytes(x)))` merkitsee täyden avaimettoman AES-vaihetta, `FL(x) = ShiftRows(SubBytes(x))` merkitsee sarakeseitän ohittavaa lopputason AES-vaihetta, `+` merkitsee kahden 64 bittin ajoradan kääriytyvää vektorilaskua `u64x2::wrapping_add` ja neljän sarakkeen levyäsiemeniä `lk = [len32; 4]` (`> 2048 B` kohdalla ylemmät 32 bittiä kääritään muotoon `(len as u32) ^ ((len >> 32) as u32)`).

### Tasoittunut absorptio

| Pituusluokka   | Samanaikaiset reitit | Absorptio- ja sekoitusrakenne                                                                                                                                                                                                                                                                                                                                                                                        |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |                    1 | `16 B` ladataan kokonaisena blokkina; `8..=15 B` alo- ja lopusta kaksi 8 B-osaa; `4..=7 B` alo- ja lopusta kaksi 4 B-osaa; `1..=3 B` näytteenotto `[0, len >> 1, len - 1]`; `0 B` nollavektori; jos siemen on käytössä, laajennetaan ensin `sv = F([seed, seed] ^ c)`, lasketaan `u = F(F(b ^ sv) ^ lk)` ja lopuksi etusyrjäytys: `lo = F(u) + u`                                                                    |
| `17..=32 B`    |                    2 | Kaksi reittiä absorboi samanaikaisesti alo- ja lopun 16 B, saadaan `a = F(b0 ^ k0)` ja `c = F(b1 ^ k1)`; reitti 0 sekoitetaan ensin `lk`:n kanssa yhden `F`-kierroksen jälkeen ja yhdistetään reitin 1 kanssa: `u = F(F(a ^ lk) ^ c)`, etusyrjäytys: `lo = F(u) + u`                                                                                                                                                 |
| `33..=64 B`    |                    4 | Neljä reittiä absorboi samanaikaisesti alo- ja lopun 32 B kukin (`[ptr, ptr+16, end-32, end-16]`), saadaan `l_i = F(b_i ^ key_i)`, siirrytään 4 reitin epäsymmetriseen lopetukseen                                                                                                                                                                                                                                   |
| `65..=128 B`   |                    4 | Ensimmäisellä kierroksella neljä reittiä absorboi edellisen 64 B `head[0..4]`; toisella kierroksella reitti `i` käyttää symmetristä paikkaa `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) syöttönä yhden `F`-kierroksen absorptioon; ei lisä- AES-kierroksia, eliminoi laimien avainten ja päällekkäisten tavioiden differentiaalin kumautumisen                                                                   |
| `129..=512 B`  |                    4 | `129..=192 B` käyttää 3 nauhan pikareittiä; loput absorboitavat 64 B:nauhat vuorotellen normaalisessa järjestyksessä ja puolileveyden siirrolla `i ^ 2`; loppupää käsitellään `end - 128` ja `end - 64` kohdissa ja yhdistetään                                                                                                                                                                                      |
| `513..=2048 B` |                    8 | 128 B:n askeleella ja 64 B:n vuorottelevilla puoliryhmillä absorptio; loppupäässä `end - 128` kohdassa 32 B:n siirto `i ^ 2`; yhdistetään 4 reitiksi: `p_i = F(A_i) ^ A_{i+4}` (`A_i` on kunkin reitin absorptioiden jälkeinen tila)                                                                                                                                                                                 |
| `> 2048 B`     |                   16 | 256 B:nauhat absorboitavat vuorotellen ryhmien yli (`lo`/`hi`-puoliryhmien vaihto) ja normaalisessa järjestyksessä, luku aina osoitteen kasvavassa järjestyksessä; `x86` / `x86_64` `> 32 KiB` kohdalla etuladataa 768..1152 B L1-välimuistiin etukäteen; loppupäässä `end - 256` kohdassa ryhmien vaihto absorptioon ja kaksitasoinen taitos (`m_i = F(A_i) ^ A_{i+8}`, sitten `p_i = F(m_i) ^ m_{i+4}`) 4 reitiksi |

### Asymmetrinen lopputaso ja ylemmän puoliskon johdanto

Neljän ajoradan tila `[l0, l1, l2, l3]` syötetään asymmetriseen lopputason laajaustilaan, joka eliminoi isomorfisten sarakkeiden lineaarisen eliminoinnin ja leikkauksen erottimien:

1. Ajorata 0 suorittaa sarakeseitän ohittavan lopputason ja XOR:aa ajoradan 2 kanssa: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64`:ssa yksi `aese` ohittaa `aesmc`:n; `x86`:ssa yksi `aesenclast`).
2. Ajorata 1 läpäisee yhden `F`-kierroksen ja tekee 64 bittin vektorilaskun ajoradan 3 kanssa, sitten tavutetaan ylemmän ja alemman puoliskon: `q1 = zip_u8(F(l1) + l3)`, rikkomalla sarakkeiden linjauksen ja XOR-puuttumisen.
3. Yhdistetään molemmat haarat ja suoritetaan aritmeettinen Davies–Meyerin eteneväuloite 128 alemman bittin tulostamiseksi: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

256 bittin ylemmä puoli `hi` aktivoitaa tarpeen mukaan käännösajankauden vakion generiittä `const HI: bool` (`hash32` / `hash64` / `hash128` käännösajalta nolla lisälaskenta), johdetaan `lo`:sta, sekoitetusta tilasta `mix` (4-ajoradan lopputaso vie `q1`, `0..=16 B` vie `sv`, `17..=32 B` vie ajoradan 1 tulos `c`), pituussiemeneä `lk` ja lopputason vakioita kolmen ketjutetun AES-kierroksen läpi: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2`.

### Laajennettu tulos ja virtauskoodi

`hash_xof` ja `Stream` käyttävät `hash256`-tuloksen 32 tavua juursolmuna `root`:

- Siirrot `0..32` kopioi tai XOR:aa suoraan vastaavaa `root`-palaa, taaten bittitarkat etujaksot `hash32` / `hash64` / `hash128` / `hash256`-tuloksille.
- Tavusta 32 alkaen suoritetaan 3 kierroksen yksinkertaistettua AES-CTR:ää 16 tavun lohkoina: lohkonumero `blk = (pos - 32) / 16` muodostaa laskurin `(blk, blk.wrapping_mul(M_CTR))`, ja `root`-avaimesta sekä virtausvakiosta johdetaan 3 kierrosavainta `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`; kahden `F`-kierroksen ja yhden `FL`-kierroksen jälkeen lopullinen XOR-operaatio `rk0`:n kanssa tuottaa tuloksen.
- Laitteistoväylä laskee yhdessä 8-kanavaisella 128-bittisellä (`aarch64` NEON / `x86_64` AES-NI), 4-kanavaisella 128-bittisellä (32-bittinen `x86`) tai 4-kanavaisella leveällä vektorilla (`VAES256` käsittelee 8 lohkoo/kerralla, `VAES512` 16 lohkoo/kerralla) ja tukee suoraan mielivaltaisia offset-hyppyjä.

### Laitteellinen sovitus ja ohjelmistovarkalauskenta

- Kaksisemanttinen AES-sulautus: käännösajalla `AesMode` erottaa `PreXor` (`aarch64`:n natiivi `aese + aesmc` makrosulautus ja skalaarinen T-taulu) ja `PostXor` (`x86` / `x86_64` natiivi `aesenc` / `aesenclast`) XOR-sulautusjärjestys, joten kuumakierros ei sisälly lisä-XOR-ohjeita.
- Staattinen sisällys ja suoritusajan jaotus: `std`:n alaisella jaotellaan tarpeen mukaan `AVX-512F + VAES`-, `AVX2 + VAES`-, `AVX + AES`-, `SSE2 + AES`-, `ARMv8 AES + NEON`- tai skalaarisen T-taulun toteutuksiin; `x86` / `x86_64` käännösajalla `+aes,+sse2` otettuna, `0..=128 B` sisällytetään suoraan ja `> 128 B` päivitetään automaattisesti suoritusajan tunnistuksen perusteella laajempaan backendiin.
- Puhtaasti ohjelmistovektorit ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` käyttää 64 tavun kohdistettuja 4×1 KiB:n skalaarisia T-taulukoita ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` käyttää 4- tai 8-tieistä kaistajakoa; `> 2048 B` käsittelee 32 kaistaparia kerrallaan ja pyörittää 4×64 B:n tilaleikkauksia paikallaan 16-tieisessä tilassa poistaakseen rekisteriylivuodon; `>= 64 B` -suoratoisto käyttää 4 rinnakkaislohkota ja 3 SIMD CTR-kiertoa; [fearless_simd](https://docs.rs/fearless_simd) -pohjainen alustariippumaton kompileerausohjaus ilman alustakohtaisia ehtoja: laajien tavujen taulukotakapuolet (NEON `TBL4`, AVX-512, WASM) käyttävät täyttä S-box-taulukkoa, AVX2 / SSE4.2 käyttävät `GF((2^4)^2)`-komposiittialueen porrastaustaulukkoa, ja ilman laitteistojen tavukokoonpanoa palautetaan automaattisesti skalaariseen T-taulukkoon; tulokset ovat bit-tasolla identtiset.

### Hajautustaulun tila ja siemenen eristys

`IHasher` tiivistää virran tilan yhdeksi 8 tavun `u64`:ksi: kiinteän pituuden kokonaisluvut ja `0..=64 B` sivulliset kirjoitukset käyttävät 64×64->128 bittin käärivän kertomisen kuumapolkua; `> 64 B` sivulliset kirjoitukset palaavat pää-AES 64 bittin polkuun (128 bittin tulos `finish_u128` suorittaa yhden lisäävän käärivän kertomisen ylemmän 64 bittin luomiseksi).

Kun `std` on otettu käyttöön, `IBuildHasher::default()` suorittaa lukitukattoman kultaisen suhteen askeloinnin säiekohtaisesta `RandomState`:sta alustetuista siementä kohdista ja taittaa niistä riippumattomat kunkin taulukon siemenarvot. Näin se suojaa eri avainten ja taulukoiden välistä hash-tulvaa säilyttäen 8 tavun tilakoon (vertailutesti: [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }

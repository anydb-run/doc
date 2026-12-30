# ihash

Krossplatforma nešifrējoša haša bibliotēka, kas balstīta uz AES raunu funkcijas, ar atbalstu paplašinātajai izvadei un adresējamām straumes šifrām.

Sešu `x86_64` un `aarch64` mājinu reālos testos pilna garuma šķēles caurlaidība ieņēma 1. vietu starp 16 testētajiem algoritmiem, `HashMap` ieņēma 1. vietu starp algoritmiem, kas iziesca kvalitātes pārbaudi, un 32 / 64 / 128 / 256 bitu visi bez kļūdām iziesca 20 statistikas kvalitātes testus [smhasher3](https://crates.io/crates/smhasher3) (nekriptogrāfiskiem mērķiem, nesniedzot kriptogrāfiskus sadursmes pretestības garantijas).

Vispārīgajiem nešifrēšanas jeb vispārējiem nešifrēšanas hašiem bieži ir divas veida inženierijas kompromisi:

- Implementācijas, kas vēršas tikai uz haše tabulas ātrumu, negarantē starparhitektūru rezultātu saskaņotību.
- Implementācijas, paredzētas tikai konkrētai aparatūras instrukciju kopai, nespēj kompilēt WebAssembly vidē vai vidēs bez AES izpletnes.

`ihash` piedāvā 32 / 64 / 128 / 256 bitu prefiksa konsekventus kopsavilkumus, jebkura garuma straumēšanas atslēgas plūsmu un 8 baitu haš tabulas stāvokli.

Izejums starp `x86_64`, `x86`, `aarch64`, iebūvēto skaitlisko T-tabulu rezerves risinājumu ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) un tīri programmatūras vektoru implementāciju ar CPU ([fearless_simd](https://docs.rs/fearless_simd)) ir bitu pa bitam identisks; atbalstīti ir `#![no_std]` un C ABI eksportēšana.

${ ./bench/overview.md }

## Lietošana

Pilnīgs piemēra kods atrodams failā [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs); palaist var ar komandu:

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

  // Seedless default API (deterministic & bit-exact across x86_64, aarch64, and pure CPU).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Paplašināmas izvades jaucējfunkcija (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Explicit seed API lives under `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Seekable stream cipher (default unseeded key or seeded keystream).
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

### Kompilācijas konfigurācija

Ieteicams projekta vai darbvietas saknes kataloga `.cargo/config.toml` ieslēgt aparatūras AES un pamata SIMD iezīmes:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Kāpēc jāiespējo?

- Rust kompilācija pēc noklusējuma notiek tikai pēc zemākās kopīgās instrukciju bāzes, ja nav iespējots `+aes`, aparatūras AES jāizpilda caur darbības laika funkciju rādotāju tabelu, un kompilators nespēj to iekļaut `HashMap` pēmeļu ciklā un `<= 128 B` īsu atslēgu izsaukuma punktos.
- Iespējojot, `0..=128 B` var tieši iekļaut kā natīvās AES instrukcijas pārricē starp krate; aktivizējot `std`, `x86_64` `> 128 B` joprojām darbības laika detekcijā automātiski pārlūko līdz `AVX + AES`, `AVX2 + VAES` vai `AVX-512F + VAES`.
- Aparatūras izplatība: Intel Westmere (2010), AMD Bulldozer (2011) un vēlākās `x86_64` platformas, kā arī galvenās serveru un darbstationu/portaļu `aarch64` procesori, visas sākotnēji aprīkotas ar aparatūras AES.
- Vides bez aparatūras AES: vienkārši izlaižiet `rustflags`, un automātiski tiks izmantots iebūvētais skalārais T-tabulu rezerves risinājums, `RISC-V` un `WebAssembly` nav nepieciešama papildu konfigurācija; ja nepieciešama tīra CPU programmatūras vektoru paātrina, var aktivizēt `cpu` īpašību un izsaukt `ihash::cpu`.

## Interfeiss

### Noklusējuma saskarne bez sējas

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; ar iespējotu `std` realizē `std::io::Read`
- `IHasher`: `new()`, `finish_u128()`, īsteno `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (`std` režīmā – katrai šķēlei nejauša neatkarīga sēja, `no_std` režīmā – sējas `0` rezerves)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (ja iespējots `std`, tiek nodrošināti, pamatojoties uz `hashbrown`, un atbalsta `new()` un `with_capacity(cap)`)

### Skaidras sēklas modulis

Iesniedzot fiksētu `u64` sēju, izsauciet atbilstošās funkcijas zem `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (atvasināts no `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (pēdējās divas prasa `std`)

### Tīri programmatūras rezerve un C interfeiss

- `ihash::cpu` (nepieciešama īpašība `cpu`): atspoguļo visas saknes moduļa funkcijas, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (nepieciešama `std`, kopīgas saknes moduļa `HashMapExt` / `HashSetExt`) un `cpu::seed` apakšmodulis, un brīvo funkciju, `Stream`, `IHasher`, `IBuildHasher` un sēju kolekciju konstruktori sniedz `*_with_level`, `with_level` un `from_root_with_level` iešanas punktus ar norādītu `fearless_simd::Level`.
- `ihash::c` (nepieciešama funkcija `c`): eksportē C ABI simbolus, kas atbilst galnes failam [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) — `ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` un attiecīgos ieejas punktus ar `*_seed` pielikumu; statisko bibliotēku var izveidot, izpildot komandu `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Funkciju slēdzņi

- `std` (pēc noklusējuma ieslēgta): aktivizē `HashMap` / `HashSet`, darbības laika instrukciju kopu sadali, `std::io::Read` un katra šķēla nejaušo haša tabulas sēju. Izslēdzot, atrodas `#![no_std]` vidē.
- `cpu`: iespējo `ihash::cpu` tīri programmatisko AES + SIMD rezerves implementāciju.
- `c`: eksportē `ihash::c` stabilus C ABI simbolus.

## Paplašinātais izvads un adresējamā plūsma

### Prefiksa saskaņotība un nejauša meklēšana

Tradicionālais haša atgriež tikai fiksēta garuma veselo skaitli, un, lai iegūtu vairāk pseido nejaušus oktētus, parasti ir jāpievieno sāls un pārrēķināt. `ihash` paplašina izvadi jebkāra garuma oktētu plūsmā:

- Prefiksu bitu precīza saskaņotība: `hash32`, `hash64`, `hash128`, `hash256` attiecīgi ir bitu precīzi vienādi ar `hash_xof` un `Stream` izvades pirmajiem 4, 8, 16, 32 oktetiem – viena un tā paša ievades vairāku platuma rezekus var iegūt, vienkārši atgriezt, bez pārrēķina.
- Konstanta laika meklēšana: `Stream::seek(pos)` tieši aprēķina jebkura oktēta nobīdes atslēgas plūsmu vai vietas XOR šifrus, izmantojot bloka numuru, bez secīgas iepriekšējo oktētu ģenerēšanas.

### Lietošanas scenāriji

- Viens rezekss, daudzas parametru kopas: vienu reizi aprēķiniet `hash256` vai lasiet `hash_xof`, atdaliet bloka filtra daudzas indeksu kopas, svara tabulas vai inicializācijas vektorus.
- Šķēlu straumes maisīšana un paralēla lasīšana: daudzas šķēles tur to pašu 256 bitu saknes mezглу, `seek` līdz katras nobīdei un paralēli izpilda `xor_keystream`.
- Deterministiska slodzes testa un korpusa ģenerēšana: caur `Stream` straumējoši ģenerējiet GB apjoma reproducējamos pseido nejaušos datus, izvairoties no pilna bloka atmiņas iepriekšējās piešķiršanas.

`Stream` ir paredzēta ātrai nešifrējošai straumes maisīšanas lietojumam; šifrēšanas konfidencialitātei un uzbrukumu izturībai ir jāizmanto standarta šifrēšanas komplekts.

## Izvēles salīdzinājums

Izvēloties, papildus caurlaidei jānovērtē arī izvades bitu platums, saderība starp platformām un struktūras izmērs.

### Izvada bitu platums un plūstošā paplašinājums

| Algoritms | Izlases bītu platums | Paplašināta izlase | Izlases plūsmas nejauša adresešana |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256  | Atbalsta           | Atbalsta                           |
| gxhash    | 32 / 64 / 128        | Netiek atbalstīts  | Netiek atbalstīts                  |
| lanehash  | 64 / 128             | Netiek atbalstīts  | Netiek atbalstīts                  |
| xxh3      | 64 / 128             | Netiek atbalstīts  | Netiek atbalstīts                  |
| foldhash  | 64                   | Netiek atbalstīts  | Netiek atbalstīts                  |
| ahash     | 64                   | Netiek atbalstīts  | Netiek atbalstīts                  |
| fxhash    | 32 / 64              | Netiek atbalstīts  | Netiek atbalstīts                  |

32 / 64 bitu piemēroti atmiņas haša tabulām un šķēlu modulo operācijām; noturīgai saturu adresēšanai, saturu bloku deduplikācijai vai miljardiem objektu kešatmiņai ieteicams 128 / 256 bitu.

`ihash` ar kompilācijas laika konstantes ģenerālo veidojumiem nožogo augšējo pusdaļu raunu, īso rezeku izsaukumiem nav papildu raunu izmaksu.

### Starppatformu saskaņa un darbības vidi

| Algoritms | Platformu neatkarīga vienmērība                     | Bez aparatūras AES rezerves | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Aparatūra / programmatūras implementācija / skalārs | Atbalsta                    | Atbalsta     |
| gxhash    | Viemērīga starp vienas galvenās versijas aparatūrām | Kompilācija kļūdaina        | Atbalsta     |
| lanehash  | Platformu neatkarīga vienmērība                     | Atbalsta                    | Atbalsta     |
| xxh3      | Platformu neatkarīga vienmērība                     | Atbalsta                    | Atbalsta     |
| foldhash  | Nav garantēta                                       | Atbalsta                    | Atbalsta     |
| ahash     | Nav garantēta                                       | Atbalsta                    | Atbalsta     |
| fxhash    | Nav garantēta                                       | Atbalsta                    | Atbalsta     |

`foldhash`, `ahash` un `fxhash` ir paredzēti vienas procesa atmiņas haša tabulām, ne garantē arhitektūru starp rezeku saskaņotību; noturīgu indeksu validācijai un krossplatformas kešatmiņas šķēlu nepieciešama krossplatformas bitu saskaņotība.

### Stāvokļa apjoms un hēsu tabelas izmaksas

Zemāk norādīti dažādu bibliotēku plūsmas hešētāju un tabulas sēklas stāvokļu struktūras izmēri 64 bitu mērķī (viene: bajti; `ahash` programmatūras rezerves režīmā plūsmas stāvoklis ir 32 bajti, ieslēdzot `x86_64` aparatūras AES – 48 bajti; `xxh3` ar pielāgotu sēklu/atslēgu konstruktors un plūsmas stāvoklis atsevišķi sasniedz 216 un 576 bajtus):

| Algoritms | Plūsmas stāvoklis | Tabulas sēklas stāvoklis |
| -------- | -------: | ---------: |
| ihash     |                 8 |                        8 |
| gxhash    |                16 |                       16 |
| lanehash  |                48 |                       24 |
| xxh3      |               384 |                        0 |
| foldhash  |                48 |                        8 |
| ahash     |                32 |                       32 |
| fxhash    |                 8 |                        0 |
| std       |                72 |                       16 |

`IBuildHasher` un `IHasher` abi aizņem tikai 8 oktētus, uzturot lielu mazo tabulu kolekciju metadatu atmiņas izpildes ir zemāka, un karais ceļš var tieši palikt vienā 64 bitu vispārējā reģistrā.

${ ./bench/quality.md }

## Dizaina principi

`ihash` apvieno [gxhash](https://docs.rs/gxhash) vienas instrukcijas AES raunu funkcijas difūziju, [lanehash](https://crates.io/crates/lanehash) daudzkārtējo paralēlo joslu un [foldhash](https://docs.rs/foldhash) viena reģistra stāvokļa saklaušanu, garantējot, ka katram 16 okteti ievadei vismaz viena AES stāvokļa transformācija.

Kompilācijas laikā no fiksētas galvenās sējas caur `SplitMix64` ģenerē visas raunu konstantes un 16 ceļu sākuma atslēgas, iepakojot tās 64 oktetu saskaņotajā lasītām konstantu tabulā `TBL`; sēju ātrā ceļa gadījumā `TBL` iepriekš izvērt `sv0 = F(fin_li[6])` un iepriekš XOR atslēgu `lane_sv0_li[i] = lane_li[i] ^ sv0`, izlaižot katra izsaukuma sējas izvēršanu.

Turpmāk `F(x) = MixColumns(ShiftRows(SubBytes(x)))` apzīmē pilnu bez atslēgas AES raunu, `FL(x) = ShiftRows(SubBytes(x))` apzīmē pēdējo AES raunu bez kolonnu maisīšanas, `+` apzīmē divu 64 bitu kanālu apļojošo vektoru saskaiti `u64x2::wrapping_add`, četru kolonnu platības garuma atslēgu apzīmē kā `lk = [len32; 4]` (`> 2048 B` gadījumā augšējie 32 biti tiek saklausti kā `(len as u32) ^ ((len >> 32) as u32)`).

### Grādu absorbcija

| Garuma diapazons | Paralēlo kanalu skaits | Absorbēšanas un sajaukšanas struktūra                                                                                                                                                                                                                                                                                                                                      |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`       |                      1 | `16 B` pilna bloka ielāde, `8..=15 B` dubults 8B sākumā un beigās, `4..=7 B` dubults 4B sākumā un beigās, `1..=3 B` paraugu ņemšana `[0, len >> 1, len - 1]`, `0 B` nulles vektors; ar sēklu vispirms izplānot `sv = F([seed, seed] ^ c)`, tad aprēķināt `u = F(F(b ^ sv) ^ lk)`, visbeidzot caur feedforward ceļu izvadīt `lo = F(u) + u`                                 |
| `17..=32 B`      |                      2 | Divi paralēlie kanali absorbē sākuma un beigu 16B, iegūstot `a = F(b0 ^ k0)` un `c = F(b1 ^ k1)`; 0. kanals vispirms sajauc `lk`, pēc vienas `F` kārtas apvieno ar 1. kanalu: `u = F(F(a ^ lk) ^ c)`, feedforward izvade `lo = F(u) + u`                                                                                                                                   |
| `33..=64 B`      |                      4 | Četri paralēlie kanali absorbē sākumā un beigās pa 32B (`[ptr, ptr+16, end-32, end-16]`), iegūstot `l_i = F(b_i ^ key_i)`, pēc tam pāriet uz 4 kanalu asimetrisko finalizatoru                                                                                                                                                                                             |
| `65..=128 B`     |                      4 | Pirmajā kārtā četri kanali absorbē pirmos 64B `head[0..4]`; otrajā kārtā i. kanals ar simetrisko slotu `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) kā ievadi absorbē vienu `F` kārtu; ar nulles papildu AES kārtām iznīdina retu atslēgu un pārklāto baitu diferenciālo atceļšanu                                                                                      |
| `129..=512 B`    |                      4 | `129..=192 B` izmanto 3 joslu ātro ceļu; pārējie pēc 64B joslām absorbē ar mainīgu pozitīvo kārtību un puse-platuma slotu maiņu `i ^ 2`; beigu daļas apstrāde `end - 128` un `end - 64`, pēc tam apvienošana                                                                                                                                                               |
| `513..=2048 B`   |                      8 | Ar 128B soļu, 64B maināmo pusegrupu absorbēšana; beigu daļa `end - 128` veic 32B slotu maiņu `i ^ 2`; pēc `p_i = F(A_i) ^ A_{i+4}` (`A_i` ir katra kanala stāvoklis pēc absorbēšanas) apvienošana līdz 4 kanaliem                                                                                                                                                          |
| `> 2048 B`       |                     16 | Pēc 256B joslām mainīgi starp grupām (`lo`/`hi` pusegrupu maiņa) un pozitīvā kārtībā absorbēšana, vienmēr lasot ar augošu adreses secību; `x86` / `x86_64` pie `> 32 KiB` 768..1152 B iepriekš izlāgta L1 kešatmiņa; beigu daļa `end - 256` pēc grupas maiņas absorbēšanas divu līmeņu salocīšana (`m_i = F(A_i) ^ A_{i+8}`, tad `p_i = F(m_i) ^ m_{i+4}`) līdz 4 kanaliem |

### Asimetriskā finalizācija un augšējo bitu atvasinājums

4 ceļu stāvoklis `[l0, l1, l2, l3]` ienāk asimetriskajā finalizētājā, lai novērstu izomorfu kolonnu lineāro elimināciju un apgriešanas atšķirētājus:

1. Kanāls 0 veic pēdējo raunu bez kolonnu maisīšanas un XOR ar kanālu 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` viena `aese` instrukcija izlaiž `aesmc`, `x86` viena `aesenclast`).
2. Kanāls 1 caur vienu `F` tad 64 bitu vektoru saskaiti ar kanālu 3 un pēdējais oktētu sīkšķēršana augšējo un apakšējo pusi: `q1 = zip_u8(F(l1) + l3)`, sablāvē kolonnu saskaņotību un XOR iznīcināšanu.
3. Apvieno dubultzaru un caur aritmētisko Davies-Meyer priekšējās saites izvadi augšējos 128 bitus: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

256 bitu augšējā puse `hi` tiek nepieciešamības gadījumā aktivizēta ar kompilācijas laika konstantes ģenerālo `const HI: bool` (`hash32` / `hash64` / `hash128` kompilācijas laikā nulle izmaksu nožogošana), atvasināta no `lo`, maisīšanas stāvokļa `mix` (4 ceļu finalizācija ņem `q1`, `0..=16 B` ņem `sv`, `17..=32 B` ņem 1. ceļa izvadi `c`), garuma atslēgas `lk` un finalizācijas konstantes caur 3 sērijas AES atvasinājumu: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Paplašinātā izvade un straumes šifra

`hash_xof` un `Stream` izmanto `hash256` izvades 32 oktētus kā saknes mezглу `root`:

- Nobīde `0..32` tieši kopē vai XOR `root` atbilstošo šķēlumu, garantējot bitu saskaņotību ar `hash32` / `hash64` / `hash128` / `hash256` prefiksiem.
- No 32. baita pa 16 baitu blokiem tiek izpildīti 3 riti vienkāršotā AES-CTR: bloka numurs `blk = (pos - 32) / 16` veido skaitītāju `(blk, blk.wrapping_mul(M_CTR))`, no `root` un straumes konstantēm atvasinātas 3 rito atslēgu kopas `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, pēc 2 `F` ritām un 1 `FL` rita beigās tiek veikts XOR ar `rk0` izlaidei.
- Daudzkanālu apstrādes ceļš: 8 kanālu 128 bitu (`aarch64` NEON / `x86_64` AES-NI), 4 kanālu 128 bitu (32 bitu `x86`) vai 4 kanālu plaša vektora (`VAES256` 8 bloki vienlaicīgi, `VAES512` 16 bloki vienlaicīgi) paralēlā aprēķina, ar tiešu jebkuras nobīdes pāriesa atbalstu.

### Aparatūras adaptācija un programmatūras rezerves

- Dubultā semantikas AES apvienojums: kompilācijas laikā caur `AesMode` atšķir `PreXor` (`aarch64` natīvais `aese + aesmc` maksa apvienojums un skalārais T-tabula) un `PostXor` (`x86` / `x86_64` natīvais `aesenc` / `aesenclast`) XOR apvienojuma secību, karais cikls neievieš papildu XOR instrukcijas.
- Statiskā iekļaušana un darbības laika sadale: `std` režīmā pēc nepieciešamības sadala uz `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` vai skalāro T-tabulu; `x86` / `x86_64` kompilācijas laikā ieslēdzot `+aes,+sse2`, `0..=128 B` tieši iekļauj, `> 128 B` joprojām darbības laika detekcijā automātiski pārlūko uz platu aizmuguri.
- Tīri programmatūras vektoru implementācija ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` — 64 baitu izlīdzināta 4×1 KiB skaitliskā T-tabula ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` — 4/8 ceļu joslu sadalīšana; `> 2048 B` — katrai 32 grupu partijai divas joslas lokāli rotē 4 grupas pa 64 B stāvokļa šķēlumus, virzot 16 ceļu stāvokli, lai novērstu reģistru pārplūšanu; `>= 64 B` — straumes izvade ar 4 paralēliem blokiem un 3 SIMD CTR kārtām; pamatā izmantotā [fearless_simd](https://docs.rs/fearless_simd) bez platformas nosacījumu kompilācijas, plašo baitu tabulas meklēšanas aizmugures risinājumi (NEON `TBL4`, AVX-512, WASM) izmanto pilnu S-box tabulu, AVX2 / SSE4.2 izmanto `GF((2^4)^2)` kompleksā lauka hierarhisko tabulas meklēšanu; ja nav aparatūras baitu pārkārtošana, tiek automātiski pāriet uz skaitlisko T-tabulu, rezultāti bitu pa bitam identiski.

### Haša tabulas stāvoklis un sēju izolācija

`IHasher` saklausa straumes stāvokli vienā 8 oktetu `u64`: fiksēta garuma veseli skaitļi un `0..=64 B` šķēlumu rakstīšana izmanto 64×64->128 bitu saklaušanas reizināšanas ātro ceļu, `> 64 B` šķēlumu rakstīšana atgriežas pie galvenās AES 64 bitu ceļa (128 bitu izvades `finish_u128` vēlreiz saklausa stāvokli reizināšanā, lai iegūtu augšējos 64 bitus).

Ja iespējots `std`, `IBuildHasher::default()` no pavedienu lokālās `RandomState` inicializētas sēklas vietas bez bloķēšanas veic zelta proporcijas soli un, to sametinot, ģenerē katrai tabulai neatkarīgu sēklu, tādējādi saglabājot 8 baitu stāvokļa apjomu un vienlaikus aizsargājot pret hash plūdiem, kas aptver vairākas atslēgas un tabulas (salīdzinošs tests atrodams failā [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }

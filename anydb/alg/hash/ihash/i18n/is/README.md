# ihash

Þverpallatætigildissafn sem byggir á AES-lotufalli, ekki fyrir dulritun, með stuðningi við útvíkkað úttak og streymidulritun með beinan aðgang.

Í raunmælingum á 6 `x86_64` og `aarch64` vélum var skurðþvermæli af fullri lengd hæst meðal 16 þátttakandi högga, `HashMap` var hæst meðal þeirra högga sem náðu gæðaprófunum, og 32 / 64 / 128 / 256 bítar gátu allir gengið í gegnum 20 tölfræðileg gæðaprófunir [smhasher3](https://crates.io/crates/smhasher3) án mistök (ekki til lyktafræðilegrar notkun, engin ábending um styrk gegn hamla).

Almenn ódulritunarleg hakk standa oft frammi fyrir tveimur verkfræðilegum málamiðlunum:

- Útfærslur sem aðeins eiga eftir hasjtafluhraða, án þess að krefjast yfirarkitektúr samræmi útkomu.
- Útfærslur sem eingöngu eru hugaðar á þýðingarskipunarsett, sem ekki er hægt að samsetja í WebAssembly eða umhverfi án AES-aukahluta.

`ihash` býður upp á 32/64/128/256 bita forskytissamræmdar samantektir, streymandi lykilstreymi af hvaða lengd sem er og 8 bæta stöðu hakkatöflu.

Útflutningur er bita fyrir bita jafnt á milli `x86_64`, `x86`, `aarch64`, innbyggðra skalar T-tafla (sjá [soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) og hreinna CPU hugbúnaðarvigra (sjá [fearless_simd](https://docs.rs/fearless_simd)); stuðningur við `#![no_std]` og C ABI útflutning.

${ ./bench/overview.md }

## Notkun

Fyrir heildardæmi um kóða sjá [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs), keyrslufyrirmæli:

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

  // Sjálfgefið API án sæðis (ákveðið og bit-nákvæmt á x86_64, aarch64 og hreinu CPU).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Extendable-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Explicit seed API lives under `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Sækjanlegur straumdulkóðari (sjálfgefin ósæddur lykill eða sæddur lykilstraumur).
  let mut buf_li = *b"hröð ódulritandi straumdulritun";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("streymur  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Ástandsbundinn hassari og HashMap / HashSet í hefðbundnum stíl.
  let mut hasher = IHasher::new();
  hasher.write(msg);
  hasher.write_u64(12345);
  println!("hassari  = 0x{:016x}", hasher.finish());

  let mut map: HashMap<&str, usize> = HashMap::new();
  map.insert("ihash", 1);
  let mut set: HashSet<&str> = HashSet::new();
  set.insert("ihash");
  println!(
    "kort/sett = {:?} / {}",
    map.get("ihash"),
    set.contains("ihash")
  );

  // Valfrjáls varaleið fyrir hreinan CPU með SIMD (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Byggingarstillingar

Mælt er með að virkja hagnýta AES og grunn-SIMD eiginleika í `.cargo/config.toml` í ræturprófinu eða vinnusvæðinu:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Hvers vegna þarf að virkja það?

- Rust þýðir sjálfgefið aðeins fyrir lægsta sameiginlega skipunarsett, og án `+aes` þarf að dreifa vélbúnaðar-AES í gegnum fallbendingatöflu við keyrslu; þýðandinn getur ekki innfellt það í prófunarlykkju `HashMap` og kallsstaði fyrir stutta lykla `<= 128 B`.
- Eftir virkjun er hægt að innfellda `0..=128 B` beint yfir crate-mörk sem innfæddar AES-skipanir; þegar `std` er virkt uppfærir `x86_64` fyrir `> 128 B` sjálfkrafa í `AVX + AES`, `AVX2 + VAES` eða `AVX-512F + VAES` eftir keyrsluprófun.
- Útbreiðsla vélbúnaðar: Intel Westmere (2010), AMD Bulldozer (2011) og síðari `x86_64`, auk vinsælla netþjóna og borðtölvu/farsíma `aarch64` öreinda, búa öll yfir innbyggðum vélbúnaðar AES.
- Umhverfi án vélbúnaðar-AES: sleppið `rustflags` og þá er sjálfkrafa farið í innbyggða skalar T-töflu varúðarleið; `RISC-V` og `WebAssembly` þurfa enga frekari uppsetningu; ef þörf er á hröðun með hreinum CPU hugbúnaðarvigrum má virkja eiginleikann `cpu` og kalla á `ihash::cpu`.

## Viðmót

### Sjálfgefna viðmót án fræs

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; útfærir `std::io::Read` þegar `std` er virkt
- `IHasher`: `new()`, `finish_u128()`, útfærir `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (undir `std` er hver þráður með sitt slembna óháða fræ; undir `no_std` er fallið aftur á fræ `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (þegar `std` er virkjað eru þau veitt þvert á `hashbrown`, með stuðningi við `new()` og `with_capacity(cap)`)

### Eining fyrir skýrt sáð

Þegar fast fræ af gerðinni `u64` er gefið skal kalla á samsvarandi fall undir `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (afleitt úr `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (sá síðarnefndi tveggja þarf `std`)

### Hrein hugbúnaðarvaraleið og C-viðmót

- `ihash::cpu` (krefst eiginleikans `cpu`): speglar öll föll rótareiningarinnar, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (krefst `std`; deilir `HashMapExt` / `HashSetExt` rótareiningarinnar) og undireininguna `cpu::seed`, og býður upp á `*_with_level`, `with_level` og `from_root_with_level` innganga með tilgreindu `fearless_simd::Level` fyrir frjáls föll, `Stream`, `IHasher`, `IBuildHasher` og smíði safna með fræi.
- `ihash::c` (krefst eiginleikans `c`): flytur út C ABI-tákn sem samsvara skjalasafninu [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` og samsvarandi `*_seed` innganga); mæget framkvæma `cargo rustc -p ihash --release --features c --crate-type staticlib` til að smíða kyrrstöðuleib.

## Eiginleikar

- `std` (sjálfgefið virkt): virkjar `HashMap` / `HashSet`, dreifingu skipunarsetta við keyrslu, `std::io::Read` og slembið fræ tætitöflu fyrir hvern þráð. Þegar slökkt er er umhverfið `#![no_std]`.
- `cpu`: virkjar hreinn hugbúnaður AES + SIMD frumefningu hjá `ihash::cpu`.
- `c`: gefur út stöðuga C ABI tákn fyrir `ihash::c`.

## Stækkað úttak og aðsetanleg straumur

### Forskeytisamræmi og slembin staðsetning

Hefðbundin tætigildi skila aðeins heiltölu af fastri lengd, og þegar þörf er á fleiri gervislembnum bætum þarf oft að salta og endurreikna. `ihash` útvíkkar úttakið í bætastreymi af hvaða lengd sem er:

- Forskeyti eru bit fyrir bit jöfn: `hash32`, `hash64`, `hash128` og `hash256` eru bit fyrir bit jöfn fyrstu 4, 8, 16 og 32 bætum úttaks `hash_xof` og `Stream`; hægt er að taka þétti með margar bitabreiddir af sama inntaki í einu án endurreiknings.
- Staðsetning í stöðugum tíma: `Stream::seek(pos)` reiknar beint út lykilstreymi fyrir hvaða bætatilfærslu sem er eftir blokknúmeri, eða XOR-afkóðar á staðnum, án þess að þurfa að búa til undanfarandi bæti í röð.

### Notkunartilvik

- Margir parametrahópar leiddir af einu þétti: reiknið `hash256` einu sinni eða lesið `hash_xof` og skerið út marga hópa vísitalna fyrir Bloom-síu, þyngdartöflur eða upphafsvigra.
- Streymisruglun á sneiðum og samhliða lestur: margir þræðir halda sama 256-bita rótarnóðu og `seek` á sína eigin tilfærslu og keyra `xor_keystream` samhliða.
- Ákvarðanlegt álagspróf og gagnasöfn: með `Stream` er hægt að streyma GB-stærðum endurtakanlegum gervislembnum farmi án þess að úthluta heilum minnisblokkum fyrirfram.

`Stream` er ætlað fyrir hraða, ekki dulritunarlega streymisruglun; þegar þörf er á dulritunarlegri trúnaði og árásarþoli skal velja staðlaða dulritunarpakka.

## Samanburður valkosta

Við valið þarf auk gegnumstreymis að meta úttaksbitabreidd, samræmi milli vettvanga og stærð strúktúrsins.

### Úttaksbitabreidd og straumstækkun

| Gág      | Úttaksvidd          | Stækt úttak | Tilfærsla á sýnilegri staðsetningu í úttaksstraumi |
| -------- | ------------------- | -------- | -------------- |
| ihash    | 32 / 64 / 128 / 256 | Studd       | Studd                                              |
| gxhash   | 32 / 64 / 128       | Ekki studd  | Ekki studd                                         |
| lanehash | 64 / 128            | Ekki studd  | Ekki studd                                         |
| xxh3     | 64 / 128            | Ekki studd  | Ekki studd                                         |
| foldhash | 64                  | Ekki studd  | Ekki studd                                         |
| ahash    | 64                  | Ekki studd  | Ekki studd                                         |
| fxhash   | 32 / 64             | Ekki studd  | Ekki studd                                         |

32 / 64 bitar henta fyrir tætitöflur í minni og módulus á sneiðum; fyrir varanlega innihaldsvistfun, afritun á innihaldsblokkum eða skyndiminni fyrir milljarða hluta er mælt með 128 / 256 bitum.

`ihash` klippir niður lotur hálfleiksins með stöðugri generic-gerð á þýðingartíma, þannig að stutt þéttisköll hafa engan aukalegan lotukostnað.

### Þverpallabundin samkvæmni og keyrsluumhverfi

| Gág      | Efnir yfir plattförm                      | Engin AES örva á vélbúnaði | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash    | Vélbúnaður / mjúkværi / skalar            | Studd                      | Studd        |
| gxhash   | Efnir á milli sömu aðalútgáfu á vélbúnaði | Samruni mistak             | Studd        |
| lanehash | Efnir yfir plattförm                      | Studd                      | Studd        |
| xxh3     | Efnir yfir plattförm                      | Studd                      | Studd        |
| foldhash | Ekki tryggt                               | Studd                      | Studd        |
| ahash    | Ekki tryggt                               | Studd                      | Studd        |
| fxhash   | Ekki tryggt                               | Studd                      | Studd        |

`foldhash`, `ahash` og `fxhash` eru ætluð fyrir tætitöflur í minni eins ferlis og tryggja ekki að þéttir séu jafnir milli arkitektúra; varanleg vísitölusannprófun og skyndiminnissneiðar milli enda þurfa þverpallabit fyrir bit samræmi.

### Stærð stöðu og yfirbygging hash-töflu

Eftirfarandi sýna stærð skipa (struct) fyrir streymishashing og tölufræstöðu hvers bókasafns á 64 bita mörkunum (eining: bæti; streymisstaða `ahash` í hugbúnaðarvaraútgáfu er 32 bæti, 48 bæti með `x86_64` vélbúnaðar AES virku; með sérsniðnum fræi/lykli `xxh3` fara smiður og streymisstaða upp í 216 og 576 bæti):

| Gág      | Straumstaða | Tafla frósa staða |
| -------- | -------: | ---------: |
| ihash    |           8 |                 8 |
| gxhash   |          16 |                16 |
| lanehash |          48 |                24 |
| xxh3     |         384 |                 0 |
| foldhash |          48 |                 8 |
| ahash    |          32 |                32 |
| fxhash   |           8 |                 0 |
| std      |          72 |                16 |

`IBuildHasher` og `IHasher` eru bæði aðeins 8 bæti, sem lækkar minnisnotkun lýsigagna þegar viðhaldið er gríðarlegu magni af litlum töflum, og heita leiðin getur haldist beint í einum 64-bita almennum registri.

${ ./bench/quality.md }

## Hönnunarreglur

`ihash` sameinar dreifingu AES-lotufalls í einni skipun frá [gxhash](https://docs.rs/gxhash), fjölrása samhliða ræmur frá [lanehash](https://crates.io/crates/lanehash) og stöðusamþjöppun í einum registri frá [foldhash](https://docs.rs/foldhash), og tryggir að hver 16 bæta inntak fari í gegnum a.m.k. eina AES-stöðuumbyltingu.

Á þýðingartíma eru allar lotufastar og 16 upphafslyklar búnir til úr föstu aðalfræi með `SplitMix64` og pakkað í 64 bæta samstillta skrifvarða fastatöflu `TBL`; fyrir hraða leið án fræs er `TBL` með forútvíkkuðu `sv0 = F(fin_li[6])` og for-XOR-uðum lykli `lane_sv0_li[i] = lane_li[i] ^ sv0`, sem sparar fræútvíkkun við hvert kall.

Hér á eftir táknar `F(x) = MixColumns(ShiftRows(SubBytes(x)))` fulla AES-lotu án lykils, `FL(x) = ShiftRows(SubBytes(x))` síðustu AES-lotu án dálkablöndunar, `+` táknar hringvikna vigurviðbót tveggja 64-bita rása `u64x2::wrapping_add`, og lengdarlykill sem er útvarpaður yfir fjóra dálka er ritaður `lk = [len32; 4]` (fyrir `> 2048 B` eru efri 32 bitin felld saman í `(len as u32) ^ ((len >> 32) as u32)`).

### Stigskipt upptaka

| Lengdarstig    | Samhliða ferlar | Úthluta- og blöndunarbygging                                                                                                                                                                                                                                                                                                                 |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |               1 | `16 B` heildarblock lesa, `8..=15 B` fyrst og síðast tvö 8B, `4..=7 B` fyrst og síðast tvö 4B, `1..=3 B` sýni `[0, len >> 1, len - 1]`, `0 B` núllvektar; með frósa fyrst opna `sv = F([seed, seed] ^ c)`, reikna `u = F(F(b ^ sv) ^ lk)`, síðan út með frumvara `lo = F(u) + u`                                                             |
| `17..=32 B`    |               2 | Tveir samhliða ferlar úthluta 16B fyrst og síðast og fá `a = F(b0 ^ k0)` og `c = F(b1 ^ k1)`, ferill 0 blandar fyrst inn `lk` í einn `F` skref og sameinarst við feril 1: `u = F(F(a ^ lk) ^ c)`, frumvara út `lo = F(u) + u`                                                                                                                |
| `33..=64 B`    |               4 | Fjórir samhliða ferlar úthluta 32B fyrst og síðast á hvorum (`[ptr, ptr+16, end-32, end-16]`) og fá `l_i = F(b_i ^ key_i)`, fara í 4 ferla ósymmetísk loki                                                                                                                                                                                   |
| `65..=128 B`   |               4 | Fyrsta umferð: fjórir ferlar úthluta fyrstu 64B `head[0..4]`, önnur umferð: ferill `i` notar symmetrískur slóð `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) sem inntak og úthlutar einn `F` skref, engin auka AES umferð til að eyða einhæfa lykilstigum og endurlagðum bytubreytingum                                                    |
| `129..=512 B`  |               4 | `129..=192 B` notar 3 beina bráðaleið; aflagt eftir 64B beint skipt á réttri röð og hálfmæli slóðaskipti `i ^ 2` úthluta, enda-hluti meðhöndla `end - 128` og `end - 64` áður en sameinað                                                                                                                                                    |
| `513..=2048 B` |               8 | Með 128B skref, 64B skipt á hálfhlutum úthluta, enda-hluti við `end - 128` gerir 32B slóðaskipti `i ^ 2`, samloka eftir `p_i = F(A_i) ^ A_{i+4}` (`A_i` er staða ferla eftir úthlutun) í 4 ferla                                                                                                                                             |
| `> 2048 B`     |              16 | Eftir 256B beint skipt á á milli hluta (`lo`/`hi` skipta hálfhlutum) og réttri röð úthluta og lesa alltaf í vaxandi addressa röð; `x86` / `x86_64` við `> 32 KiB` forupphalda 768..1152 B í L1 flugmiða; enda-hluti `end - 256` skipt á hlutum og tvö stiga falda (`m_i = F(A_i) ^ A_{i+8}`, síðan `p_i = F(m_i) ^ m_{i+4}`) niður í 4 ferla |

### Ósamhverf lokun og afleiðsla hærri bita

4-rása ástand `[l0, l1, l2, l3]` fer inn í ósamhverfu lokunareininguna til að eyða línulegri eyðingu einsmóta dálka og aðgreini fyrir styttingu:

1. Rás 0 framkvæmir lokarás án dálkablandningar og XOR-aðgerð við rás 2: `q0 = FL(l0 ^ lk) ^ l2` (í `aarch64` sleppist `aesmc` við einni `aese`-skipun, en í `x86` er notað ein `aesenclast`-skipun).
2. Rás 1 fer í gegnum eina `F` lotu og síðan er gerð 64-bita vigurviðbót við rás 3 og hæðar- og lægri hálfh lutir fléttaðir saman eftir bætum: `q1 = zip_u8(F(l1) + l3)`, sem raskar dálkajöfnun og XOR-eyðingu.
3. Sameina tvær greinarnar og skila lægri 128 bitunum með reiknilegri Davies-Meyer framfærslu: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Efri 256 bita hálfan `hi` er virkjuð eftir þörfum með þýðingartíma fasta generic-gerðinni `const HI: bool` (`hash32` / `hash64` / `hash128` klippt burt án kostnaðar á þýðingartíma); hún er leidd með þremur AES-lotum í röð út frá `lo`, blönduðu ástandi `mix` (4-rása lokun tekur `q1`, `0..=16 B` tekur `sv`, `17..=32 B` tekur úttak rásar 1 `c`), lengdarlyklinum `lk` og lokunarföstum: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Útvíkkað úttak og streymidulritun

`hash_xof` og `Stream` nota 32 bæti úttaks `hash256` sem rótarnóðuna `root`:

- Fyrir tilfærslurnar `0..32` er samsvarandi sneið `root` afrituð eða XOR-uð beint, sem tryggir bit fyrir bit forskeytisamræmi við `hash32` / `hash64` / `hash128` / `hash256`.
- Frá 32. bæti eru keyrðar 3 umferðir einfölvaðs AES-CTR með 16-bíttum blokkum: blokkarnúmer `blk = (pos - 32) / 16` býr til teljara `(blk, blk.wrapping_mul(M_CTR))`, þrír hópaf hringlyklum afleiðaðir úr `root` og straumfastum `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, eftir 2 umferðir af `F` og 1 umferð af `FL` er lokaskoða með `rk0` út.
- Hvolfleiðir keyra samsíða: 8 brautir 128 bíta (`aarch64` NEON / `x86_64` AES-NI), 4 brautir 128 bíta (32-bíta `x86`) eða 4 brautir breiðra vigra (`VAES256` 8 blokkir í einu, `VAES512` 16 blokkir í einu), styður beint hreyfingu til viljaðs fráviks.

### Vélbúnaðaraðlögun og hugbúnaðarvaraleið

- Tvímerkingarleg AES-samþætting: á þýðingartíma greinir `AesMode` á milli `PreXor` (frumbyggðrar `aese + aesmc` macro-samþættingar og skalar T-töflu á `aarch64`) og `PostXor` (frumbyggðra `aesenc` / `aesenclast` á `x86` / `x86_64`) í röð XOR-samþættingar, og heita lykkjan kynnir engar aukalegar XOR-skipanir.
- Stöðug innfelling og dreifing við keyrslu: undir `std` er dreift eftir þörfum til `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` eða skalar T-töflu; þegar `+aes,+sse2` eru virk á þýðingartíma fyrir `x86` / `x86_64` er `0..=128 B` innfellt beint, en `> 128 B` er samt uppfært sjálfkrafa í breiðari bakenda eftir keyrsluprófun.
- Hrein hugbúnaðarvigrar (sjá [ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` nýtir 64-bita samræmdar 4×1 KiB skalar T-töflur (sjá [soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` nýtir 4- eða 8-rásu bandaskipting, `> 2048 B` snýr 4 hópa af 64B ástöðusnippum á staðnum með 32 hópum af tvöföldum böndum í hverri lotu til að drífa 16 rásir áfram og koma í veg fyrir skrárúmsyfirfullingu; streymisúttak `>= 64 B` nýtir 4 blokkir samhliða í 3 SIMD CTR-um; byggt á [fearless_simd](https://docs.rs/fearless_simd) með núll skilyrðisafgreiningu eftir vöxtum, breiðbíta töfluleit bakendir (NEON `TBL4`, AVX-512, WASM) nota heilar S-box töflur, AVX2 / SSE4.2 nota tornlaga töfluleit í `GF((2^4)^2)` samsettu sviði, sjálfkrafa aftur í skalar T-töflur þegar enginn vélbúnaðar bítasveifla er tiltækur, útkoma bita fyrir bita jafn.

### Ástand tætitöflu og einangrun fræs

`IHasher` þjappar streymisástandinu í eitt 8 bæta `u64`: skrif á föstum heiltölum og sneiðum `0..=64 B` fara hraða leið 64×64->128 bita samþjöppunarföldunar; skrif á sneiðum `> 64 B` falla aftur á aðal AES 64-bita leiðina (128-bita úttakið `finish_u128` gerir eina samþjöppunarföldun til viðbótar á ástandinu til að búa til efri 64 bitin).

Þegar `std` er virkjað notar `IBuildHasher::default()` fræstöðva sem eru upphafsstillingar úr þráðbundinni `RandomState` til að keyra læsilausa framvindu eftir gullhlutfalli og falga til að afleiða sjálfstæðan fræ fyrir hverja töflu, þannig að 8-bita ástöðustærð er varðveitt og jafnframt verndun gegn hash-flóðum milli lykla og talna er háð (sjá andstæðupróf í [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }

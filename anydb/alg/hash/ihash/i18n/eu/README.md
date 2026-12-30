# ihash

AES bira-funtzioetan oinarritutako plataforma-arte ez-kriptografiko hash liburutegia, irteera hedatua eta adresagarriko fluxu-mitsela onartzen duena.

6 `x86_64` eta `aarch64` ostalarietan egindako neurketa errealeetan, luzera osoko euskarri-bidezko pasabidea 16 algoritmo neurtutakoetan lehen postuan kokatzen da, `HashMap` kalitate-egiaztapenak gainditutako algoritmoetan lehen postuan dago, eta 32 / 64 / 128 / 256 bit osorik zero porrotamenduz gainditu dituzte [smhasher3](https://crates.io/crates/smhasher3) en 20 estatistika kalitate-egiaztapen konjuntua (kriptografia-helbururik, kriptografiko kolision-erresistentzia-bermarik ematen du).

Hash ez-kriptografiko orokorrek bi ingeniaritza-konpromiso mota izaten dituzte sarritan:

- Hash taula abiadan soilik oinarritutako inplementazioek ez dute egitura arteko emaitza koherentzia bermatzen.
- Hardware instrukzio multzoetarako soilik egindako inplementazioek ezin dute WebAssembly edo AES hedapenik gabeko inguruneetan konpilatu.

`ihash`-ek 32 / 64 / 128 / 256 biteko aurrizkiarekiko koherentzia duen digest-a, edozein luzeratako gako-korronte jarraitua eta 8 byteko hash-taula-egoera eskaintzen ditu.

Emaitza `x86_64`, `x86`, `aarch64`, barneko eskalar T-taula ordez ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) eta CPU software bektorial hutsa ([fearless_simd](https://docs.rs/fearless_simd)) artean bit-identikoa da; `#![no_std]` eta C ABI esportazioa onartzen du.

${ ./bench/overview.md }

## Erabilera

Kompleto adibide-kodea [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs) erreferentzian ikus daiteke, exekuzio agerra:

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

  // Extendable-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Gako esplizituko APIa `ihash::seed` pean dago.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Seekable stream cipher (default unseeded key or seeded keystream).
  let mut buf_li = *b"korronte-zifratu ez-kriptografiko azkarra";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("stream  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Egoera duen Hasher-a eta estilo estandarreko HashMap / HashSet.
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

  // Aukerako CPU hutseko SIMD ordezkoa (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Konpilazio-konfigurazioa

Proiektuaren edo lan-eremuaren erroldiruan `.cargo/config.toml`-n hardware AES eta oinarrizko SIMD ezaugarriak gaitzea gomendatzen da:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Zergatik behar da gaitu?

- Rust-ek lehenetsitakoaren arabera gutxieneko ohiko agindu-basemarekin soilik konpilatzen du; `+aes` gabe, hardware AES-ek funtzio-eragiketa taula bidez banatu behar du, eta konpiladoreak `HashMap`-en bilaketa zikloetan eta `<= 128 B` tek-lautoko deitu-puntuetan ezin du integratu.
- Gaituta, `0..=128 B` crate artean zehar zuzenean integratu daiteke AES agindu natibo gisa; `std` gaituta, `x86_64`-k `> 128 B`-rako exekuzio-unean zuzenki auto-bolbidea `AVX + AES`-ra, `AVX2 + VAES`-ra edo `AVX-512F + VAES`-ra.
- Hardware hedapena: Intel Westmere (2010), AMD Bulldozer (2011) eta ondoko `x86_64`, baita server nagusiak eta mahaia/terminal mugikorra `aarch64` prozesadoreak AES hardware jatorrizkoa dutela.
- Hardware AES gabeko inguruneetan: `rustflags` utzi eta barneko eskalar T-taula ordezkoa automatikoki erabil da; `RISC-V` eta `WebAssembly` ez dute konfiguraziorik behar; garbi CPU software bektorearen azelerazioa nahi izanez gero, `cpu` ezaugarria gaitu eta `ihash::cpu` deitu.

## Interfazea

### Seed gabeako lehenetsitako interfazea

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; `std` gaituta `std::io::Read` inplementatzen du
- `IHasher`: `new()`, `finish_u128()`, `core::hash::Hasher` betetzen du
- `IBuildHasher`: `new()`, `default()` (`std`-n hodei bakoitzeko ausarri seed independentea, `no_std`-n seed `0`-ra itzulita)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (`std` gaitutasuna aktibo dagoenean `hashbrown` oinarritzat ematen da, `new()` eta `with_capacity(cap)` eusten du)

### Hazi esplizituko modulua

`u64` seed finkoa sartzean `ihash::seed` azpiko funtzio dagokina deitu:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (`hash256(&[], seed)`-tik eratortzen da)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (azken biak `std` eskatu)

### Software hutseko backerra eta C interfazea

- `ihash::cpu` (`cpu` ezaugarria beharrezkoa): oin-moduluko funtzio guztiak, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (`std` beharrezkoa, oin-moduluko `HashMapExt` / `HashSetExt` partekatzen dituzte) eta `cpu::seed` azpimodulua islatzen ditu; aske funtzioetarako, `Stream`, `IHasher`, `IBuildHasher` eta seed-eko multzo-eraikuntzatarako `fearless_simd::Level` zehaztutako `*_with_level`, `with_level` eta `from_root_with_level` sarrera-erak ematen ditu.
- `ihash::c` (`c` ezaugarria beharrezkoa): [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) goiburuko fitxategiarekin bat datozen C ABI sinboloak esportatzen ditu (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` eta dagokien `*_seed` sarrera-puntuekin); `cargo rustc -p ihash --release --features c --crate-type staticlib` exekuta daiteke estatiko liburutegia eraiki ahal izateko.

## Ezaugarri-etengailuak

- `std` (lehenetsita gaituta): `HashMap` / `HashSet`, exekuzio-uneko agindu-tarteko banaketa, `std::io::Read` eta hodei bakoitzeko ausarri hash-taula seed gaitzen ditu; itxita, `#![no_std]` ingurunean dago.
- `cpu`: `ihash::cpu` AES software-purua + SIMD babes-errealizazioa gaitzen du.
- `c`: `ihash::c` C ABI sinbolo egonkorrak esportatzen ditu.

## Irteera hedatuak eta helbideragarria den fluxua

### Prefixu bat-batekoa eta ausarri kokapena

Tradizional hash-a luzera finkoko zenbaki osoko irteera bakarra ematen du; ausarri bit-geago nahi izanik, gatz-erreka eta berriro kalkulatzea behar da ohikoena. `ihash`-ak irtena edozein luzerako bit-fluxura hedatzen du:

- Prefixu bitu berekoa: `hash32`, `hash64`, `hash128`, `hash256` banan-banan `hash_xof` eta `Stream` irteeraren lehen 4, 8, 16, 32 bikoekin bitu bereak dira; sarrera bereko anitz-zabalera laburpena behin bakarrik ebaki daiteke, berriro kalkulatzea gabe.
- Denbora-constantekoa kokapena: `Stream::seek(pos)` bloke zenbakiaren arabera zuzenean edozein bit-desplazamenduko key-fluxua edo in-situ XOR deszifratzea kalkulatzen du, aurreko bitak sekuentziaz sortu gabe.

### Edozein erabilerarako

- Laburpen bakarrik eratorritako parametro-multzoak: `hash256` kalkulatzea edo `hash_xof` irakurtzea behin, eta bloke-filtro multzoak, pisu-taula edo abarratze bektorea banatu.
- Fragmentatuko fluxu-zorroztasuna eta irakurketa paraleloa: hodei anitzek root 256 biko berbera `seek` dute bakoitzak bere desplazamendura, eta `xor_keystream` paraleloki exekutatzen dute.
- Zehaztasun-dozik probak eta corpus sortzea: `Stream`-en bidez GB mailako erreproduzible ausarri karga fluxuz sortzen da, memoria osoa aurre-esleitu gabe.

`Stream` abiadura handiko ez-kriptografiko fluxu-zorroztasunerako da; kriptografiko giza eta erasoko kontrainaziotasuna behar bada, kriptografia estandarraren paketea aukeratu.

## Aukeraketa konparaketa

Aukeraketa egitean, throughputaz gain, irteeraren bit-zabalera, plataformen arteko koherentzia eta egituraren tamaina ere ebaluatu behar dira.

### Irteeraren bit-zabalera eta fluxu bidezko hedapena

| Algoritmoa | Irteera-bit-zabalera | Zabaldu irteera | Irteera-fluxuaren kokapen ausaria |
| -------- | ------------------- | -------- | -------------- |
| ihash      | 32 / 64 / 128 / 256  | Eusten          | Eusten                            |
| gxhash     | 32 / 64 / 128        | Ez eusten       | Ez eusten                         |
| lanehash   | 64 / 128             | Ez eusten       | Ez eusten                         |
| xxh3       | 64 / 128             | Ez eusten       | Ez eusten                         |
| foldhash   | 64                   | Ez eusten       | Ez eusten                         |
| ahash      | 64                   | Ez eusten       | Ez eusten                         |
| fxhash     | 32 / 64              | Ez eusten       | Ez eusten                         |

32 / 64 bituak memoria hash-taula eta fragmentu moduloerako egokiak dira; permasiozko eduki-bilaketarako, eduki-zati bikoizketarako edo bilioi mailako objektu-cache-erako 128 / 256 bituak gomendatzen dira.

`ihash`-k konpilazio-uneko konstante jeneralizaturak bidez goiko erdiko bira-erronka moztuta, labur laburpen deietan zero gehikuntza bira-kostua.

### Plataforma anitzeko bat-etortzea eta exekuzio-ingurunea

| Algoritmoa | Plataformer arteko bat-berdintasuna            | Hardware AES ordezka eza | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash      | Hardware / Soft / Eskalaria                    | Eusten                   | Eusten       |
| gxhash     | Bertsio nagusiko hardwareen artean bat-berdina | Konpilaketa galda        | Eusten       |
| lanehash   | Plataformer artean bat-berdina                 | Eusten                   | Eusten       |
| xxh3       | Plataformer artean bat-berdina                 | Eusten                   | Eusten       |
| foldhash   | Ez bermatua                                    | Eusten                   | Eusten       |
| ahash      | Ez bermatua                                    | Eusten                   | Eusten       |
| fxhash     | Ez bermatua                                    | Eusten                   | Eusten       |

`foldhash`, `ahash` eta `fxhash` prozesu bakarreko memoria hash-taulentzakoak dira; arkitektura arteko laburpen-batekotasuna ez da bermatzen; permasiozko index-egiaztapena eta mutur arteko cache-fragmentazioak plataforma-arte bitu bera behar dute.

### Egoeraren tamaina eta hash-taularen kostua

Behean liburu bakoitzeko estriku hash-eragileak eta taula hazi-egoera 64 bitetako helburutako egitura tamainak (unitatea: byte; `ahash` software ordezkoan estriku egoera 32 byte, `x86_64` AES hardware aktibatzean 48 byte; `xxh3` hazi/gako pertsonalizatuak eraikuntza eta estriku egoera 216 eta 576 byte):

| Algoritmoa | Fluxu-egoera | Taula-simi-egoera |
| -------- | -------: | ---------: |
| ihash      |            8 |                 8 |
| gxhash     |           16 |                16 |
| lanehash   |           48 |                24 |
| xxh3       |          384 |                 0 |
| foldhash   |           48 |                 8 |
| ahash      |           32 |                32 |
| fxhash     |            8 |                 0 |
| std        |           72 |                16 |

`IBuildHasher` eta `IHasher` bienak 8 bikoak soilik; multzo handiko taula txikiak kudeatzean metadatu memoria erabilera txikiagoa, eta bide beroa zuzenean 64 biko erregistro unibertsal batean mantendu daiteke.

${ ./bench/quality.md }

## Diseinu-printzipioa

`ihash`-k [gxhash](https://docs.rs/gxhash) agindu bakarreko AES bira-funtzio hedadura, [lanehash](https://crates.io/crates/lanehash) bide anitz paralelo zerrendak eta [foldhash](https://docs.rs/foldhash) erregistro bakarreko egoera tolestua konbinatzen ditu, 16 biko sarrera bakoitza AES egoera-aldaketa bikoia gutxienez pairatzen duela ziurtatuz.

Konpilazio-unean, seed nagusi finkoak `SplitMix64`-ren bidez bira-konstante guztiak eta 16 bide hasierako keyak sortu eta 64 bitu alinearako irakurgaia konstante taula `TBL` barruan paketatzen dira; seed gabeko bide azkarerako, `TBL` aurreztartu `sv0 = F(fin_li[6])` eta aurre-XOR key `lane_sv0_li[i] = lane_li[i] ^ sv0`, deitu bakoitzeko seed zabalpena ordezkatuz.

Behean, `F(x) = MixColumns(ShiftRows(SubBytes(x)))` AES bira osoa key gabe gisa, `FL(x) = ShiftRows(SubBytes(x))` zutabe-nahasketa gabe AMA bira AES gisa, `+` 64 biko kanal bi bira-errotako bektore-batura `u64x2::wrapping_add` gisa, eta zutabe lau broadcast luze key gisa `lk = [len32; 4]` (`> 2048 B`-n goiko 32 bituak `(len as u32) ^ ((len >> 32) as u32)` tolestea) erabiltzen dira.

### Zati-mailekua

| Luze-mailak    | Paralelo bide-zenbakia | Xurgapen eta nahasketa egitura                                                                                                                                                                                                                                                                                                                                  |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |                      1 | `16 B` bloke osoa kargatu, `8..=15 B` hasiera eta bukaeran 8B bikoitza, `4..=7 B` hasiera eta bukaeran 4B bikoitza, `1..=3 B` `[0, len >> 1, len - 1]` aukeraketa, `0 B` zero bektorea; simia badago lehen garatu `sv = F([seed, seed] ^ c)`, kalkulatu `u = F(F(b ^ sv) ^ lk)`, gero aurrerapaso-irteeratik `lo = F(u) + u`                                    |
| `17..=32 B`    |                      2 | Bide paralelo bi hasiera eta bukaerako 16B xurgatu `a = F(b0 ^ k0)` eta `c = F(b1 ^ k1)` lortzeko, 0. bidea lehen `lk` nahasten du `F` birka batez gero 1. bidearekin batzen da: `u = F(F(a ^ lk) ^ c)`, aurrerapaso-irteera `lo = F(u) + u`                                                                                                                    |
| `33..=64 B`    |                      4 | Bide paralelo lau hasiera eta bukaerako 32B xurgatu (`[ptr, ptr+16, end-32, end-16]`) `l_i = F(b_i ^ key_i)` lortzeko, 4 bide asimetrikoaren amaieraratuera sartzen da                                                                                                                                                                                          |
| `65..=128 B`   |                      4 | Lehen bira bide lau hasierako 64B `head[0..4]` xurgatu, bigarren bira `i` bidea simetriko poso `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) sarreraz `F` birka bat xurgatu, zero gehienezko AES bira eskas-gakoa eta gainjarritako byte-diferentzia ezabatzeko                                                                                               |
| `129..=512 B`  |                      4 | `129..=192 B` 3 tarte bide azkarra; gainerakoak 64B tarteetan ordena normala eta erdi-berdesko poso truku `i ^ 2` alternatuz xurgatu, amaiera-txandak `end - 128` eta `end - 64` prozesatu eta batzen du                                                                                                                                                        |
| `513..=2048 B` |                      8 | 128B urratsarekin 64B alternatza erdi-talde xurgatu, amaiera-txandak `end - 128`-n 32B poso truku `i ^ 2`, `p_i = F(A_i) ^ A_{i+4}` (`A_i` bidez bidez xurgatutako egoera) 4 bidera batzen du                                                                                                                                                                   |
| `> 2048 B`     |                     16 | 256B tarteetan talde artean (`lo`/`hi` erdi-taldak truku) eta ordena normala alternatuz xurgatu, beti helbide-igoera ordena irakurtzen da; `x86` / `x86_64` `> 32 KiB`-n 768..1152 B aurrez L1 cache iragartzen du; amaiera-txandak `end - 256` talde-trukoa xurgatu eta bi mailako tolestua (`m_i = F(A_i) ^ A_{i+8}`, gero `p_i = F(m_i) ^ m_{i+4}`) 4 bidera |

### AMA asimetrikoa eta goiko-eremutik eratorritako

Bide 4 egoera `[l0, l1, l2, l3]` AMA asimetrikoan sartzen dira, isomorfismo zutabe lineal ezabaketa eta ebaketa bereizlea ezabatuz:

1. Kanal 0 zutabe-nahasketa gabeko AMA bira exekutatzen du eta kanal 2-arekin XOR egiten du: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64`-k `aese` bakarrarekin `aesmc` ordezkatzen du, `x86`-k `aesenclast` bakarrarekin).
2. Kanal 1 `F` bira bat ondoren kanal 3-arekin 64 biko bektore-batura egiten du eta bikoien arabera goiko eta beheko eremua txertatzen du: `q1 = zip_u8(F(l1) + l3)`, zutabe-lerrokatzea eta XOR deuseztatzea hautsiz.
3. Bi adar elkartu eta Davies-Meyer aritmetiko aurrera-irteeran 128 beheko bituak: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

256 biko goiko eremua `hi` konpilazio-uneko konstante jeneralizatu `const HI: bool`-k beharrezkoan gaitzen du (`hash32` / `hash64` / `hash128` konpilazio-unean zero kostu tolestua), `lo`, nahasmen-egoera `mix` (4 bide AMA `q1`, `0..=16 B` `sv`, `17..=32 B` bide 1 irteera `c`), luze key `lk` eta AMA konstanteak 3 bira AES lotura eratorrita: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Irteera hedatua eta fluxu-mitsela

`hash_xof` eta `Stream` `hash256` irteerako 32 bikoak root gisa erabiltzen dituzte:

- Desplazamendu `0..32` zuzenean kopiatu edo `root`-ko zatia XOR, `hash32` / `hash64` / `hash128` / `hash256` bitu prefixu bat-batea bermatuz.
- bytetik aurrera, 16 byte blokeetan 3 tarte laburtutako AES-CTR exekutatzen da: bloke-zenbakia `blk = (pos - 32) / 16` zenbakatzailea `(blk, blk.wrapping_mul(M_CTR))` eraikitzen du, `root` eta fluxu-konstanteetatik eratorritako 3 multzo tarte-gakua `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, 2 tarte `F` eta 1 tarte `FL` ondoren amaiera-XOR `rk0` irteeran.
- Hardware bidea 8 bide 128 bit (`aarch64` NEON / `x86_64` AES-NI), 4 bide 128 bit (32 bit `x86`) edo 4 bide bektore zabal (`VAES256` 8 bloke bakoitzeko, `VAES512` 16 bloke bakoitzeko) kalkulu paraleloan, desplazamendu arbitrario zuzenak onartzen ditu.

### Hardware egokitzapena eta software ordezkoa

- Bi-esnatura AES fusionatzea: konpilazio-unean `AesMode`-k `PreXor` (`aarch64` natibo `aese + aesmc` macro-fusiona eta eskalar T-taula) eta `PostXor` (`x86` / `x86_64` natibo `aesenc` / `aesenclast`) XOR fusionatze-ordenak bereizten ditu; bide beroak ez du gehikuntza XOR agindurik sartzen.
- Estatikoa integratzea eta exekuzio-une banaketa: `std`-n beharrezkoan banatua `AVX-512F + VAES`-ra, `AVX2 + VAES`-ra, `AVX + AES`-ra, `SSE2 + AES`-ra, `ARMv8 AES + NEON`-ra edo eskalar T-taula; `x86` / `x86_64` konpilazio-unean `+aes,+sse2` gaituta, `0..=128 B` zuzenean integratuta, `> 128 B` exekuzio-une detekzioz zuzenki auto-bolbidea zabalduagoa atzeko aldera.
- Software bektorial hutsa ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` 64 byte-ko lerrokatutako 4×1 KiB eskalar T-taula erabiltzen da ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` 4 / 8 bideko zebra-maketa blokekatzea erabiltzen da, `> 2048 B` 32 taldekako 2 zebra-taldeka 4 taldekako 64B egoera-zatiak in-plau borrokatu eta 16 bideen egoera aurreratzeko erregistro-orainbetetzea kentzen da; `>= 64 B`-ko fluxu-emaitza 4 bloke paralelo 3 tarte SIMD CTR bidez ematen da; [fearless_simd](https://docs.rs/fearless_simd) oinarri platformatikoki baldintzatu gabeko konpilazio banaketa, zabal-byte taula-bilaketa atzealdea (NEON `TBL4`, AVX-512, WASM) taula oso S-kutxaren bidez, AVX2 / SSE4.2 `GF((2^4)^2)` ospe-metatarako torre-bilaketa, hardware byte-shuffle ez dagoenean automatikoki eskalar T-taula ordez itzul, emaitza bit-identikoa.

### Hash-taula egoera eta seed isolamendua

`IHasher`-k fluxu-egoera 8 biko `u64` bakarrera tolestua: luzera finkoko zenbaki osokoak eta `0..=64 B` zati idazketak 64×64->128 biko tolestu biderketa bide azkarraren bidez, `> 64 B` zati idazketak AES nagusiko 64 biko bidera itzultzen dira (128 biko irteera `finish_u128` egoera berriro tolestu biderketa bat goiko 64 bikoak sortzen dituzten).

`std` gaituta dagoenean, `IBuildHasher::default()` hileta-eremeko `RandomState` hasieratutako hazi-lerroa blokeorik gabeko urrezko erratiko urratsez exekutatzen du eta murriztuz taulaka hazi independenteak eratorri, 8 byte-ko egoera-tamaina mantenduz gakauen arteko / taulen arteko hash-inundazioari aurre eginez (ikergailu-probak [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs) ikus).

${ ./bench/detail.md }

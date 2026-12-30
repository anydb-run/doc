# ihash

AES raundfunktsioonil põhinev platvormidevaheline mittekrüptograafiline ressitraamatukogu, toetab laiendatud väljundit ja aadressitavat vooifreid

6 `x86_64` ja `aarch64` masina mõõtmistes saavutas täispikkusega lõigatu läbitulemus 16 katsetatud algoritmi seas esikoha, `HashMap` oli kvaliteedikontrolli läbinud algoritmide seas esimese kohal ning 32 / 64 / 128 / 256-bitsine läbis kõik 20 [smhasher3](https://crates.io/crates/smhasher3) statistilist kvaliteedikontrolli testi ühtegi vigadeta (mitükriptograafiline kasutus, ei pakuta kriptograafilist vastupanu kokkupõrgetele).

Üldotstarbelised mittekrüptograafilised räside peavad sageli tegema kahte tüüpi insenertehnilisi kompromisse:

- Ainult ritsutabeli kiirust optimeerivad lahendused ei taga arhitektuuridevahelist tulemuste sobivust.
- Ainult riistvaraliste instruktsikogudele suunatud lahendused ei kopeeri WebAssembly'is või AES-laiendusteta keskkonnas.

`ihash` pakub 32 / 64 / 128 / 256-bitiseid prefiksiga kooskõlas olevaid räsisid, suvalise pikkusega voogavat võtmevoogu ja 8-baidist räsitabeli olekut.

Väljund on bit-tasemel võrdne `x86_64`, `x86`, `aarch64`, sisseehitatud skalaarse T-tabeli varuvõimaluse ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) ja puhta CPU tarkvaravektorisatsiooni ([fearless_simd](https://docs.rs/fearless_simd)) vahel; toetab `#![no_std]` ning C ABI eksporti.

${ ./bench/overview.md }

## Kasutamine

Täielik näitekood: [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs); käivitamiskäsk:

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

  // Selge seeme API asub `ihash::seed` all.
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

### Kompileerimise seadistus

Soovitatav on lubada riistvara AES ja põhi-SIMD-omadused projekti või tööruumi juures asuvas `.cargo/config.toml`:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Miks on vaja sisse lülitada?

- Rusti vaikimisi kompilatsioon toimub ainult madalaima ühise käsustiku baasjoone järgi; kui `+aes` ei ole lubatud, peab riistvaraline AES läbima töölubal funktsiooninidude kaudu edasi lülitamist ning kompilaator ei suuda seda paigaldada `HashMap` uurimisringi ja `<= 128 B` lühivõtme väljakutsekohtadesse
- Pärast sisselülitamist saab `0..=128 B` üle krite otse paigaldada natüürsesse AES käskluseks; `std` lubamisel `x86_64` juures `> 128 B` korral jätab endiselt tööluba tuvastuse kaudu automaatselt uuemaks `AVX + AES`-iks, `AVX2 + VAES`-iks või `AVX-512F + VAES`-iks
- Riistvara levimus: Intel Westmere (2010), AMD Bulldozer (2011) ja hilisemad `x86_64` protsessorid ning peamised serveri- ja laua-/mobiilseadmete `aarch64` protsessorid sisaldavad natiivselt riistvaralist AES-i.
- Riistvaraliseta AES keskkonnas: `rustflags`-i jätmine ära toob automaatselt sisseehitatud skalaarse T-laua varuühiku; `RISC-V` ja `WebAssembly` ei vaja täiendsätteseadet; kui vaja puhta protsessoripõhise pehme vektorarvutuse kiirendust, luba omadus `cpu` ja kutsu `ihash::cpu`

## Liides

### Seemeta vaikimisi liides

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; kui `std` on lubatud, implementeerib `std::io::Read`
- `IHasher`: `new()`, `finish_u128()`, teostab `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (`std` korral iga lõimiku juhuslik sõltumatu seeme, `no_std` korral varuseeme `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (funktsionaalsus `std` lubamisel pakutakse `hashbrown`-i põhjal; toetatakse `new()` ja `with_capacity(cap)`)

### Selgesõnalise seemnega moodul

Kuna antakse fikseeritud `u64` seeme, kutsuge vastavaid funktsioone `ihash::seed` all:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (tuletatud funktsioonist `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (kaks viimast nõuavad `std`)

### Puhtalt tarkvaraline varuvariant ja C-liides

- `ihash::cpu` (nõuab omadust `cpu`): peegeldab juurmoduuli kõiki funktsioone, `Stream`-i, `IHasher`-i, `IBuildHasher`-i, `HashMap` / `HashSet` (nõuab `std`-i; jagab juurmoduuli `HashMapExt` / `HashSetExt`-i) ja `cpu::seed` alammoduuli ning pakub vabadele funktsioonidele, `Stream`-ile, `IHasher`-ile, `IBuildHasher`-ile ja seemega kogumikute konstruktoritele `fearless_simd::Level` määramise sissekäike `*_with_level`, `with_level` ja `from_root_with_level`
- `ihash::c` (nõuab funktsiooni `c`): eksportib peafailiga [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) kooskõlas olevaid C ABI sümboleid (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` ning vastavad `*_seed` sisenemispunktid); staatilise teegi koostamiseks käivitage `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Funktsioonilipud

- `std` (vaikimisi lubatud): lubab `HashMap` / `HashSet`-i, tööluba käsustiku edasi lülitamise, `std::io::Read`-i ja iga lõimiku juhusliku ressitausta seeme. Suletamisel töötab `#![no_std]` keskkonnas
- `cpu`: lubab `ihash::cpu` puhasvaraline AES + SIMD tagavararuumi.
- `c`: ekspordib `ihash::c` stabiilsed C ABI sümboolid.

## Laiendatud väljund ja adresseeritav vool

### Prefiksi kooskõla ja juhuslik ligipääs

Traditsiooniline ressit tagastab ainult kindla pikkusega täisarvu; lisapseudojuhuslike baaside saamiseks peab sageli soola lisama ja uuesti arvutama. `ihash` laiendab väljundit suvalise pikkusega baasvooiks:

- Prefiks on bittide täpsusega võrdne: `hash32`, `hash64`, `hash128`, `hash256` on bittide täpsusega võrdselt vastavalt `hash_xof` ja `Stream` väljundi esimese 4, 8, 16, 32 baasiga; sama sisendi mitme laiusega kokkuvõtteid saab korraga lõigata, ilma uuesti arvutamata
- Konstantse aja ligipääs: `Stream::seek(pos)` arvutab otseselt blokinumbriga suvalise baasinihke klahvivõi või kohapealset XOR-i dekrüpteerimist, ilma ettekülgeva baasi järjestikust genereerimist

### Rakenduslikud stsenaariumid

- Ühest kokkuvõtest mitme parameetri seaduse tuletamine: üks `hash256` arvutus või `hash_xof` lugemine, lõigake välja Bloomi filtriga mitmed indeksigrupid, kaalutabelid või inicialiseerimisvektorid
- Jagatud voo segamine ja paralleelne lugemine: mitmed lõimid hoiavad sama 256-bitsi juursõlme, `seek`-ivad iga oma nihke juurde ja teevad paralleelselt `xor_keystream`
- Determismistressitestimine ja korpusi genereerimine: `Stream` kaudu genereeritakse GB-mastaabis korduvaid pseudojuhuslikke koormusi, ilma tervikliku mälubloki eelalloonit

`Stream` on mõeldud kõrgkiiruselise mittekrüptograafilise voo segamiseks; kui vajalik krüptograafiline konfidentsiaalsus ja ründekindluse garanti, kasutage standardseid krüptograafilisi komplekte

## Valikuvõrdlus

Valiku tegemisel tuleb lisaks läbilaskevõimele hinnata ka väljundi bitilaiust, platvormideülest järjepidevust ja struktuuri suurust.

### Väljundi bitilaius ja voogedastuslaiendus

| Algoritm | Väljundlaius        | Laiendatud väljund | Väljundvoo juhuslik asukohastamine |
| -------- | ------------------- | -------- | -------------- |
| ihash    | 32 / 64 / 128 / 256 | Toetab             | Toetab                             |
| gxhash   | 32 / 64 / 128       | Toetamata          | Toetamata                          |
| lanehash | 64 / 128            | Toetamata          | Toetamata                          |
| xxh3     | 64 / 128            | Toetamata          | Toetamata                          |
| foldhash | 64                  | Toetamata          | Toetamata                          |
| ahash    | 64                  | Toetamata          | Toetamata                          |
| fxhash   | 32 / 64             | Toetamata          | Toetamata                          |

32 / 64 biti sobib mäluresstaustele ja jagatud mooduljääkide jaoks; püsiva sisu aadressimise, sisu jagati dublettide elimineerimise või miljardimastaabiliste objektide puhverdamise korral soovitatakse 128 / 256 biti

`ihash` lõikab kopeerikokkupandmise konstantidega üldistusmudega ülemise poole raundeid, lühikokkuvõtte väljakutsed ilma lisakraundeta

### Platvormideülene järjepidevus ja käituskeskkond

| Algoritm | Platvormisõltumatu                                      | Järelteelehardvara AES puudumine | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash    | Järelteelehardvara / pehme implementatsioon / skalaarne | Toetab                           | Toetab       |
| gxhash   | Toetab samade põhirenduste järelteelehardvaras          | Kogumise viga                    | Toetab       |
| lanehash | Platvormisõltumatu                                      | Toetab                           | Toetab       |
| xxh3     | Platvormisõltumatu                                      | Toetab                           | Toetab       |
| foldhash | Ei garanteerita                                         | Toetab                           | Toetab       |
| ahash    | Ei garanteerita                                         | Toetab                           | Toetab       |
| fxhash   | Ei garanteerita                                         | Toetab                           | Toetab       |

`foldhash`, `ahash` ja `fxhash` on suunatud ühe protsessi mäluresstaustele, ei garanti platvormidevahelist kokkuvõtte võrdsust; püsiva indeksi kontrollimise ja platvormidevahelise puhveri jagatise jaoks on vaja platvormidevahelist bittide täpsusega võrdsust

### Olekumaht ja räsitabeli kulud

Järgnev on teekide voogedastusräsijate ja tabeliseemne oleku struktuurisuurused 64-bitistel sihtmärkidel (ühik: baidid; `ahash`-i tarkvaralise varulahenduse korral on voogolek 32 baiti, `x86_64` riistvaralise AES-i lubamisel 48 baiti; `xxh3` kohandatud seemne/võtme korral suurenevad konstruktor ja voogolek vastavalt 216 ja 576 baidini):

| Algoritm | Voo olek | Tabeleid seemne olek |
| -------- | -------: | ---------: |
| ihash    |        8 |                    8 |
| gxhash   |       16 |                   16 |
| lanehash |       48 |                   24 |
| xxh3     |      384 |                    0 |
| foldhash |       48 |                    8 |
| ahash    |       32 |                   32 |
| fxhash   |        8 |                    0 |
| std      |       72 |                   16 |

`IBuildHasher` ja `IHasher` mõlemad hõivavad ainult 8 baasi, haldades tohutul hulka väikeseid taulette on metaandmete mälukäitlus madalam ning kuumas tees saab seda otse ühes 64-bitsi üldotstarbelises registris hoida

${ ./bench/quality.md }

## Disaini põhimõtted

`ihash` ühendab [gxhash](https://docs.rs/gxhash) ühe käskluse AES raundfunktsiooni leviku, [lanehash](https://crates.io/crates/lanehash) mitme tee paralleelsete ribade ja [foldhash](https://docs.rs/foldhash) ühe registri oleku kokkuvõtte, tagamaks, et iga 16 baasi sisend läbib vähemalt ühe AES oleku muunduse

Kopeerikokkupandmisel genereerib fikseeritud põhiseeme kaudu `SplitMix64` kõik raundkonstandid ja 16 tee algkluusid ning pakib need 64 baasi joondatud lugemisonly konstantsest lauast `TBL`; seemeta kiire tee jaoks on `TBL` ette laiendanud `sv0 = F(fin_li[6])` ja ette-XOR-i kluusi `lane_sv0_li[i] = lane_li[i] ^ sv0`, vältides iga kutsu korrata seeme laiendamist

Allpool tähistab `F(x) = MixColumns(ShiftRows(SubBytes(x)))` täielikku võtmeta AES raundi, `FL(x) = ShiftRows(SubBytes(x))` viimast AES raund ilma veerusegamiseta, `+` kahe 64-bitsi kanaali ümberlaskivat vektori liitmist `u64x2::wrapping_add` ning nelja veergu laiale jaotatud pikkusvõtit tähistatakse kui `lk = [len32; 4]` (`> 2048 B` korral volditakse ülemised 32 biti `(len as u32) ^ ((len >> 32) as u32)`-iks).

### Astmeline neelamine

| Pikkuse tase   | Paralleelsete raskede arv | Imendumise ja segamise struktuur                                                                                                                                                                                                                                                                                                                                   |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |                         1 | `16 B` terves blokkis laaditakse, `8..=15 B` esimesed ja viimased 8 B, `4..=7 B` esimesed ja viimased 4 B, `1..=3 B` valimi `[0, len >> 1, len - 1]`, `0 B` võtab nullvektori; kui seemne on olemas, laiendatakse esmalt `sv = F([seed, seed] ^ c)`, arvutatakse `u = F(F(b ^ sv) ^ lk)`, siis eeltoite väljund `lo = F(u) + u`                                    |
| `17..=32 B`    |                         2 | Kaks paralleelset rasked imendavad esimesed ja viimased 16 B, saavutades `a = F(b0 ^ k0)` ja `c = F(b1 ^ k1)`, 0. rasked segatakse esmalt `lk` ühe `F` ringi kaudu koos 1. rasked: `u = F(F(a ^ lk) ^ c)`, eeltoite väljund `lo = F(u) + u`                                                                                                                        |
| `33..=64 B`    |                         4 | Neli paralleelset rasked imendavad esimesed ja viimased 32 B (`[ptr, ptr+16, end-32, end-16]`), saavutades `l_i = F(b_i ^ key_i)`, sisenedes 4-raskelisesse asümmeetrilisse lõpetajasse                                                                                                                                                                            |
| `65..=128 B`   |                         4 | Esimesel ringil neli rasked imendavad esimesed 64 B `head[0..4]`, teisel ringil `i`. rasked kasutavad sümmeetrilisi pesasid `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) sisendina ühe `F` imendumiseks, null lisa AES roundi hõlmab hõredate võtmete ja kattuvate baitide erivastanduse                                                                        |
| `129..=512 B`  |                         4 | `129..=192 B` kasutab 3 riba kiirrada; ülejäänud imendatakse 64 B ribades vahelduva positiivse ja pool laiuse pesa vahetusega `i ^ 2`, lõpposa töödeldakse `end - 128` ja `end - 64` järel kombineeritakse                                                                                                                                                         |
| `513..=2048 B` |                         8 | 128 B sammudega, 64 B vahelduvad poolgruppi imendumine, lõpposa `end - 128`-il 32 B pesa vahetus `i ^ 2`, kombineeritakse 4 raskendele vastavalt `p_i = F(A_i) ^ A_{i+4}` (`A_i` on iga raskene imendatud oleku)                                                                                                                                                   |
| `> 2048 B`     |                        16 | 256 B ribades vahelduvad ristgrupi (`lo`/`hi` poolgruppi vahetus) ja positiivne imendumine, alati lugeb aadressi kasvavas järjekorras; `x86` / `x86_64` `> 32 KiB` korral 768..1152 B ettevalik L1 puhvriks; lõpposa `end - 256` grupi vahetuse imendumine järel kaks astme kokkupressimine (`m_i = F(A_i) ^ A_{i+8}`, siis `p_i = F(m_i) ^ m_{i+4}`) 4 raskendele |

### Asümmeetriline lõpetamine ja ülemise poole tuletamine

4 tee olek `[l0, l1, l2, l3]` siseneb asümmeetrilisse lõpetajasse, mis elimineerib sümmeetriliste veergude lineaarseid kandumaid ja lükkamise eristajaid:

1. Kana 0 teeb veerumeta viimast raundi ja XOR-ib kana 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` ühe `aese` käsklusega vältib `aesmc`-i, `x86` ühe `aesenclast` käsklusega)
2. Kana 1 ühe `F` ringi järel teeb 64-bitsi vektori liitmist kanaga 3 ja baaside kaupa vahelduvad ülemise ja alumise poole: `q1 = zip_u8(F(l1) + l3)`, hajutab veergude paigutuse ja XOR-i kandumise
3. Ühendab kaks haru ja arvutuslikuks Davies-Meyer sissevooluks annab alumise 128 bitit: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`

256-bitsi ülemine pool `hi` lubatakse kopeerikokkupandmise konstantiga üldistusmudega `const HI: bool` vajadusel (`hash32` / `hash64` / `hash128` kopeerikokkupandmisel nulli kuluga lõikamine), tuletatakse `lo`-st, segamise olekust `mix` (4-tee lõpetaja võtab `q1`, `0..=16 B` võtab `sv`, `17..=32 B` võtab tee 1 väljundi `c`), pikkuskluusist `lk` ja lõpetamise konstandist 3 järjestikuse AES ringi kaudu: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`

### Laiendatud väljund ja vooifre

`hash_xof` ja `Stream` kasutavad `hash256` väljundi 32 baasi kui juursõlme `root`:

- Nihe `0..32` kopirab või XOR-ib `root` vastava lõike, tagamaks bittide täpsusega prefiksi kooskõla `hash32` / `hash64` / `hash128` / `hash256`-ga
- Alates 32. baadist töötab 3 raund lihtsustatud AES-CTR 16-baadi blokkide kaupa: blokinumber `blk = (pos - 32) / 16` konstrueerib loenduri `(blk, blk.wrapping_mul(M_CTR))`, millest `root` ja voolu konstandid tuletavad 3 rühma raundvõtmeid `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`; pärast 2 raundit `F` ja 1 raundit `FL` annab lõpetav XOR `rk0` väljundi.
- Rieteralaine teekond arvutab paralleelselt 8-laine 128-bitsena (`aarch64` NEON / `x86_64` AES-NI), 4-laine 128-bitsena (32-bitsine `x86`) või 4-laine laia vektorina (`VAES256` 8 blokki korraga, `VAES512` 16 blokki korraga), toetades otseselt suvalisi nihkeid.

### Riistvarakohanemine ja pehme varu

- Kahe semantika AES sulandumine: kopeerikokkupandmisel eristatakse `AesMode` kaudu `PreXor` (`aarch64` natüürne `aese + aesmc` makrosulandumine ja skalaarne T-laud) ja `PostXor` (`x86` / `x86_64` natüürne `aesenc` / `aesenclast`) XOR-i sulandumise järjestust; kuum ring ei lisa lisat XOR-i käsklust
- Statische paigaldamine ja tööluba edasi lülitamine: `std` korral vajadusel edasi lülitatakse `AVX-512F + VAES`-i, `AVX2 + VAES`-i, `AVX + AES`-i, `SSE2 + AES`-i, `ARMv8 AES + NEON`-i või skalaarse T-laua; `x86` / `x86_64` kopeerikokkupandmisel `+aes,+sse2` lubamisel, `0..=128 B` paigaldatakse otse, `> 128 B` jätab endiselt tööluba tuvastuse kaudu automaatselt laiemale tagaossale
- Puhtad tarkvaravektorid ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` korral kasutatakse 64 baitide joondusega 4×1 KiB skalaarset T-tabelit ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` korral 4/8-tee ribaplokid; `> 2048 B` korral pööratakse iga 32-grupilise kahe ribaga eraldiseisvate 4×64B olekuplokide osas kohapeal 16-tee olekut, et kõrvaldada registeri ülevool; `>= 64 B` voogväljundis 4 ploki paralleelne 3-sammu SIMD CTR; [fearless_simd](https://docs.rs/fearless_simd) põhine platvormi tingimusteta kompileerimisaja jaotus – laiade baitide tabeliotsingu tagaosa (NEON `TBL4`, AVX-512, WASM) kasutab täistabeli S-boksi, AVX2 / SSE4.2 kasutab `GF((2^4)^2)` komposiitvälja tornstruktuurilist tabeliotsingut, riistvaralise baitide ümberpaigutamise puudumisel lülitatakse automaatselt tagasi skalaarsele T-tabelile; tulemused on bit-tasemel identsed.

### Ressitausta olek ja seeme isoleerimine

`IHasher` kokkuvõtab voolu oleku üheks 8-baasiliseks `u64`-iks: kindlale pikkusele täisarvule ja `0..=64 B` lõike kirjutamisel kasutatakse 64×64->128-bitsi kokkuvõtte korrutamise kiirteed, `> 64 B` lõike kirjutamisel tagastatakse põhja AES 64-bitsi tee (128-bitsi väljund `finish_u128` teeb olekule üheks korrutamise kokkuvõtte, et genereerida ülemised 64 biti)

Funktsionaalsuse `std` lubamisel teostab `IBuildHasher::default()` lukustamata kuldse suhte sammustamist lõimelokaalses `RandomState`-ist pärit seemnepamal ning liidab selle, tuletades igale tabelile sõltumatu seemne, säilitades 8-baidise oleku mahu ning kaitstes võtmevahelise/tabelivahelise rüstimisvastase hüppelöögi eest (võrdluslik test: [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }

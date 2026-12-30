# Pasaulyje greičiausia ne kriptografinė dažnių funkcijų biblioteka, tuo pačiu teikianti tarp platformų bitiniškai identišką išplėstinę išėjimą (XOF) ir adresuojamą srauto šifravimą.

Daugiaplatformė nekriptografinė hash biblioteka, pagrįsta AES rato funkcija, palaikanti išplėstinį išvedimą ir adresuojamą srautinį šifravimą.

Atliekant bandymus 6 `x86_64` ir `aarch64` hostuose, viso ilgio pjūvių pralaidumas užėmė pirmąją vietą tarp 16 testuotų algoritmų, `HashMap` – pirmąją vietą tarp kokybės patikrą praėjusių algoritmų, o 32 / 64 / 128 / 256 bitų visi be nė vieno nepavykimo praėjo [smhasher3](https://crates.io/crates/smhasher3) 20 statistinės kokybės testų rinkinių (nekriptografiniam naudojimui, kriptografinio atsparumo kolizijoms garantija neteikiama).

Bendrosios nekriptografinės maišos funkcijos dažnai susiduria su dviejų tipų inžineriniais kompromisais:

- Implementacijos, siekiančios tik maišos lentelės spartos, negarantuoja rezultatų tapatybės skirtingose architektūrose.
- Implementacijos, skirtos tik aparatinėms instrukcijų aibėms, negali būti sukompiliuotos WebAssembly aplinkoje ar aplinkoje be AES plėtinių.

`ihash` siūlo 32 / 64 / 128 / 256 bitų prefikso suderinamumo santraukas, savavališko ilgio srautinį raktų srautą ir 8 baitų maišos lentelės būseną.

Rezultatai, generuojami naudojant `x86_64`, `x86`, `aarch64`, integruotą skaliarinę T lentelės atsarginę galimybę ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) bei gryną CPU programinį vektorinį sprendimą ([fearless_simd](https://docs.rs/fearless_simd)), sutampa bitas į bitą; palaikoma `#![no_std]` ir C ABI eksportavimas.

${ ./bench/overview.md }

## Naudojimas

Visą pavyzdžio kodą rasite faile [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs). Paleidimo komanda:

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
  let msg = b"Labas pasauli";

  // Seedless default API (deterministic & bit-exact across x86_64, aarch64, and pure CPU).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Išplečiamosios išvesties maiša (XOF).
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

### Kompiliavimo konfigūracija

Rekomenduojama projekto arba darbo srities šakniniame kataloge esančiame `.cargo/config.toml` įjungti techninės įrangos AES ir bazinius SIMD požymius:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Kodėl tai būtina įjungti?

- Rust pagal nutylėjimą kompiliuojamas tik į minimalią bendrą instrukcijų bazę; be `+aes` aparatinis AES turi būti išsiunčiamas per vykdomojo laiko funkcijų rodyklų lentelę, o kompiliuotojas negali jo integruoti į `HashMap` tyrimo ciklą ir `<= 128 B` trumpų raktų kvietimo vietas.
- Įjunkus, `0..=128 B` tarp crate gali būti tiesiogiai integruota kaip natūralios AES instrukcijos; įjunkus `std`, `x86_64` `> 128 B` vis tiek automatiškai atnaujinama per vykdomojo laiko aptikimą iki `AVX + AES`, `AVX2 + VAES` arba `AVX-512F + VAES`.
- Techninės įrangos paplitimas: Intel Westmere (2010), AMD Bulldozer (2011) ir vėlesni `x86_64`, taip pat pagrindiniai serverių bei stalinių/mobiliųjų įrenginių `aarch64` procesoriai turi natyvų techninį AES.
- Aparatinio AES neturinti aplinka: palikus `rustflags` tuščius, automatiškai naudojama įmontuota skaliarinė T-lentelė atsarga; `RISC-V` ir `WebAssembly` nereikalauja papildomos konfigūracijos; grynam CPU programiniam vektoriniam įskaitui galima įjungti savybę `cpu` ir kviepti `ihash::cpu`.

## Sąsaja

### Sėklos neturintis numanysis sąsaja

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; įjungus `std`, įgyvendinta `std::io::Read`
- `IHasher`: `new()`, `finish_u128()`, įgyvendina `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (`std` – atskira atsitiktinė sėkla kiekvienai gijai, `no_std` – sėkla `0` atsargy)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (įjungus `std` teikiami remiantis `hashbrown`, palaikomi `new()` ir `with_capacity(cap)`)

### Aiškios sėklos modulis

Duodant fiksuotą `u64` sėklą, kviečiama atitinkama funkcija `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (išvesta iš `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (pastariesiems dviem reikia `std`)

### Grynos programinės įrangos atsarginis variantas ir C sąsaja

- `ihash::cpu` (reikalinga savybė `cpu`): veidrodinis šakninio modulo visų funkcijų, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (reikalinga `std`, bendrasi šakninio modulo `HashMapExt` / `HashSetExt`) ir `cpu::seed` posubmodulių kopija, o laisvoms funkcijoms, `Stream`, `IHasher`, `IBuildHasher` ir su sėkla konstruojamoms kolekcijoms teikia nurodyto `fearless_simd::Level` `*_with_level`, `with_level` ir `from_root_with_level` įėjimus.
- `ihash::c` (reikalinga funkcija `c`): eksportuoja C ABI simbolius, atitinkančius galinį failą [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` ir atitinkamus `*_seed` įėjimus). Statinei bibliotekai sukurti galima paleisti `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Funkcijų jungikliai

- `std` (numanysis įjungta): įjungia `HashMap` / `HashSet`, vykdomojo laiko instrukcijų rinkinio išsiuntimą, `std::io::Read` ir atsitiktinę hash lentelės sėklą kiekvienai gijai. Išjungus – veikia `#![no_std]` aplinkoje.
- `cpu`: įgalina `ihash::cpu` gryną programinę AES + SIMD atsarginį įgyvendinimą.
- `c`: eksportuoja `ihash::c` stabilų C ABI simbolį.

## Išplėstinė išvestis ir adresuojamas srautas

### Prefikso atitiktis ir atsitiktinis pozicionavimas

Tradicinis hash grąžina tik fiksuoto ilgio skaitmenį; kai reikia daugiau pseudoatsitiktinių baigtų, dažnai pridedama druska ir perskaičiuojama. `ihash` išplėčia išvedimą į bet kokio ilgio baigčių srautą:

- Prefikas bitas po bito atitinka: `hash32`, `hash64`, `hash128`, `hash256` atitinkamai bitas po bito atitinka `hash_xof` ir `Stream` išvedimo pirmus 4, 8, 16, 32 baigtus; to paties įvedimo skirtingo pločio išvados gali būti išskleistos per vieną žygį be perskaičiavimo.
- Pastoviuoju laiku pozicionavimas: `Stream::seek(pos)` tiesiogiai pagal bloko numerį apskaičiuoja raktų srautą bet kuriame baityje arba atlieka vietoje XOR dekodavimą, be sekinio ankstesnių baigčių generavimo.

### Tinkami scenarijai

- Kelių parametrų rinkinių išvedimas iš vienos išvados: vienkartinis `hash256` skaičiavimas arba `hash_xof` skaitymas, tada išskleidžiami keli Bulo filtro indeksų rinkiniai, svorio lentelės ar pradiniai vektoriai.
- Fragmentuotas srautinis slaptinimas ir vielaikiškumo skaitymas: keli gijos laiko tą patį 256-bitų šakninį mazgą, `seek` į atitinkamas pozicijas ir atlieka `xor_keystream` lygiagrečiai.
- Deterministinis apkrovos testavimas ir korpuso generavimas: per `Stream` srautiniu būdu generuojami GB masto atkartojami pseudoatsitiktiniai duomenų srautai, pašalinant visos bloko atminties išankstinio priskyrimo poreikį.

`Stream` skirta greitam nekriptografiniam srautiniam slaptinimui; kriptografiniam konfidencialumui ir atakų atsparumo garantijoms reikalingas standartinis kriptografinis rinkinys.

## Palyginimas

Renkantis, be pralaidumo, taip pat reikia įvertinti išvesties bitų plotį, suderinamumą tarp skirtingų platformų ir struktūros dydį.

### Išvesties bitų plotis ir srautinis išplėtimas

| Algoritmas | Išvesties plotis bitais | Išplečiama išvestis | Atsitiktinis išvesties srauto pozicionavimas |
| -------- | ------------------- | -------- | -------------- |
| ihash      | 32 / 64 / 128 / 256     | Palaikoma           | Palaikoma                                    |
| gxhash     | 32 / 64 / 128           | Nepalaikoma         | Nepalaikoma                                  |
| lanehash   | 64 / 128                | Nepalaikoma         | Nepalaikoma                                  |
| xxh3       | 64 / 128                | Nepalaikoma         | Nepalaikoma                                  |
| foldhash   | 64                      | Nepalaikoma         | Nepalaikoma                                  |
| ahash      | 64                      | Nepalaikoma         | Nepalaikoma                                  |
| fxhash     | 32 / 64                 | Nepalaikoma         | Nepalaikoma                                  |

32 / 64 bitai tinka atmintyje esančioms hash lentelėms ir fragmentų moduliavimui; nuolatiniams turinio adresavimui, turinio fragmentų deduplikavimui ar milijardų masto objektų talpykloms rekomenduojami 128 / 256 bitai.

`ihash` kompiliavimo laikos konstantiniais bendriniais supjausto aukštesnės pusės ratus; trumpų išvadų kvietimai – nulis papildomų ratų kaštų.

### Kelių platformų suderinamumas ir vykdymo aplinka

| Algoritmas | Rezultatų vienodumas tarp platformų                             | Atsarginė realizacija be aparatinės AES | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash      | Aparatinė / programinė / skaliarinė realizacija                 | Palaikoma                               | Palaikoma    |
| gxhash     | Vienoda tarp tos pačios pagrindinės versijos aparatinės įrangos | Kompiliavimas nepavyksta                | Palaikoma    |
| lanehash   | Vienoda tarp platformų                                          | Palaikoma                               | Palaikoma    |
| xxh3       | Vienoda tarp platformų                                          | Palaikoma                               | Palaikoma    |
| foldhash   | Negarantuojama                                                  | Palaikoma                               | Palaikoma    |
| ahash      | Negarantuojama                                                  | Palaikoma                               | Palaikoma    |
| fxhash     | Negarantuojama                                                  | Palaikoma                               | Palaikoma    |

`foldhash`, `ahash` ir `fxhash` skirti vieno proceso atmintyje esančioms hash lentelėms, negarantuoja skirtingų architektūrų išvadų tapatumo; nuolatinio indekso validacijai ir tarp galų talpyklų fragmentavimui būtina daugiaplatformė bitų atitiktis.

### Būsenos dydis ir maišos lentelės sąnaudos

Toliau pateikiami įvairių bibliotekų srauto maišintuvų ir lentelės sėklos būsenos struktūrų dydžiai 64 bitų tikslinėje platformoje (vienetas: baitai; `ahash` programinio atsarginio varianto atveju srauto būsena yra 32 baitai, o įjungus `x86_64` techninį AES – 48 baitai; `xxh3` su pasirinktine sėkla/raktu konstruktorius ir srauto būsena atitinkamai padidėja iki 216 ir 576 baitų):

| Algoritmas | Srautinė būsena | Lentelės pradinės reikšmės būsena |
| -------- | -------: | ---------: |
| ihash      |               8 |                                 8 |
| gxhash     |              16 |                                16 |
| lanehash   |              48 |                                24 |
| xxh3       |             384 |                                 0 |
| foldhash   |              48 |                                 8 |
| ahash      |              32 |                                32 |
| fxhash     |               8 |                                 0 |
| std        |              72 |                                16 |

Ir `IBuildHasher`, ir `IHasher` užima tik 8 baigtus; didelių mažų lentelių tvarkymui metaduotės atminties poreikis mažesnis, o karštasis kelias gali likti tiesiogiai viename 64-bitų bendrojo paskirimo registre.

${ ./bench/quality.md }

## Projektavimo principai

`ihash` derina [gxhash](https://docs.rs/gxhash) vienos instrukcijos AES rato funkcijos plitimą, [lanehash](https://crates.io/crates/lanehash) daugiakanalį lygiagretų juostavimą ir [foldhash](https://docs.rs/foldhash) vieno registro būsenos sulenkimą, garantuodama bent vieną AES būsenos transformaciją kiek 16 įvedimo baigčių.

Kompiliavimo metu visi ratų konstantos ir 16 kanalų pradiniai raktai generuojami iš fiksuotos šakninės sėklos per `SplitMix64` ir įtraukiami į 64 baigčių sužabto tik skaitymo konstantinę lentelę `TBL`; be sėklos greitam keliui `TBL` iš anksto išskleidžia `sv0 = F(fin_li[6])` ir iš anksto XOR raktus `lane_sv0_li[i] = lane_li[i] ^ sv0`, pašalindama sėklos išskleidimą kiekviename kvietime.

Žemiau `F(x) = MixColumns(ShiftRows(SubBytes(x)))` žymi visą raktų neturintį AES ratą, `FL(x) = ShiftRows(SubBytes(x))` – paskutinį AES ratą be stulpčių maišymo, `+` – dviejų 64-bitų kanalų suapvalkiojanti vektorinė sudėtis `u64x2::wrapping_add`, o keturių stulpčių platinamas ilgio raktas žymimas `lk = [len32; 4]` (`> 2048 B` aukščiausi 32 bitai sulenktami į `(len as u32) ^ ((len >> 32) as u32)`).

### Hierarchinis sugėrimas

| Ilgio intervalai | Lygiagrečiųjų kanalų skaičius | Sugerties ir maišymo struktūra                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`       |                             1 | Įkeliamas visas `16 B` blokas, `8..=15 B` imama po 8 B pradžioje ir pabaigoje, `4..=7 B` – po 4 B pradžioje ir pabaigoje, `1..=3 B` – imami mėginiai padėtyse `[0, len >> 1, len - 1]`, `0 B` – naudojamas nulinis vektorius; esant pradinei reikšmei pirmiausia apskaičiuojama `sv = F([seed, seed] ^ c)`, tada `u = F(F(b ^ sv) ^ lk)`, o tiesioginio perdavimo būdu gaunama išvestis `lo = F(u) + u`                                                                                        |
| `17..=32 B`      |                             2 | Dviem kanalais lygiagrečiai sugeriama po 16 B iš pradžios ir pabaigos, gaunant `a = F(b0 ^ k0)` ir `c = F(b1 ^ k1)`; į 0-ąjį kanalą pirmiausia įmaišomas `lk`, po vieno `F` raundo jis sujungiamas su 1-uoju kanalu: `u = F(F(a ^ lk) ^ c)`, o tiesioginio perdavimo išvestis – `lo = F(u) + u`                                                                                                                                                                                                |
| `33..=64 B`      |                             4 | Keturiais kanalais lygiagrečiai sugeriama po 32 B iš pradžios ir pabaigos (`[ptr, ptr+16, end-32, end-16]`), gaunant `l_i = F(b_i ^ key_i)`, tada pereinama į asimetrinę 4 kanalų užbaigimo funkciją                                                                                                                                                                                                                                                                                           |
| `65..=128 B`     |                             4 | Pirmajame raunde keturiais kanalais sugeriami pirmieji 64 B `head[0..4]`; antrajame `i`-asis kanalas kaip įvestį naudoja simetriškas vietas `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) ir atlieka vieną `F` sugerties raundą; be papildomų AES raundų išvengiama retųjų raktų ir persidengiančių baitų diferencialų tarpusavio panaikinimo                                                                                                                                                |
| `129..=512 B`    |                             4 | `129..=192 B` naudojamas greitasis 3 juostų apdorojimo kelias; kituose atvejuose duomenys sugeriami 64 B juostomis, pakaitomis taikant tiesioginę tvarką ir pusės pločio vietų sukeitimą `i ^ 2`; apdorojus pabaigos segmentus ties `end - 128` ir `end - 64`, viskas sujungiama                                                                                                                                                                                                               |
| `513..=2048 B`   |                             8 | 128 B žingsniu pakaitomis sugeriamos 64 B pusgrupės; pabaigos segmente ties `end - 128` atliekamas 32 B vietų sukeitimas `i ^ 2`, tada pagal `p_i = F(A_i) ^ A_{i+4}` (`A_i` yra kiekvieno kanalo būsena po sugerties) viskas sujungiama į 4 kanalus                                                                                                                                                                                                                                           |
| `> 2048 B`       |                            16 | 256 B juostomis pakaitomis atliekama tarpgrupinė sugertis (`lo`/`hi` keičia pusgrupes vietomis) ir sugertis tiesiogine tvarka, o duomenys visada skaitomi adresų didėjimo tvarka; naudojant `x86` / `x86_64`, kai dydis `> 32 KiB`, iš anksto į L1 podėlį įkeliami 768..1152 B į priekį esantys duomenys; pabaigos segmente ties `end - 256` po sugerties su sukeistomis grupėmis atliekamas dviejų pakopų suskleidimas (`m_i = F(A_i) ^ A_{i+8}`, tada `p_i = F(m_i) ^ m_{i+4}`) iki 4 kanalų |

### Asimetriškas pabaiga ir aukštesnių bitų išvedimas

4-kanalų būsena `[l0, l1, l2, l3]` eina į asimetrinį pabaiguoklį, eliminuojantį izomorfinių stulpčių tiesinę eliminaciją ir trūkinio skirtiklį:

1. 0 kanalas vykdo paskutinį ratą be stulpčių maišymo ir XOR su 2 kanalu: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` viena `aese` išvengia `aesmc`, `x86` viena `aesenclast`).
2. 1 kanalas per vieną `F` ratą po to 64-bitų vektorinė sudėtis su 3 kanalu, tada baigčių pynimas aukštos/žemos pusės: `q1 = zip_u8(F(l1) + l3)`, laužantis stulpčių išlygiavimą ir XOR atšaukimą.
3. Susieti dvi šakas ir aritmetiniu Davies-Meyer atsilankstymu išvesti žemus 128 bitus: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

256-bitų aukšči pusė `hi` pagal poreikį įjungčiama kompiliavimo laikos konstantiniu bendriniu `const HI: bool` (`hash32` / `hash64` / `hash128` kompiliavimo laikos nulis kaštų supjaustymas), išvedama iš `lo`, sumaišytos būsenos `mix` (4-kanalės pabaiga imama `q1`, `0..=16 B` imama `sv`, `17..=32 B` imama 1 kanalo išvedimas `c`), ilgio rakto `lk` ir pabaigos konstantų per 3 grandininio AES ratus: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Išplėstinis išvedimas ir srautinis šifravimas

`hash_xof` ir `Stream` naudoja `hash256` išvedimo 32 baigtis kaip šakninį mazgą `root`:

- Pozicija `0..32` tiesiogiai kopijuoja arba XOR `root` atitinkamą kirtį, garantuodama bitų atitiktį su `hash32` / `hash64` / `hash128` / `hash256`.
- Nuo 32-ojo baito, 16 baitų blokais, vykdomi 3 supaprastinto AES-CTR ratai: bloko numeris `blk = (pos - 32) / 16` sudaro skaitiklį `(blk, blk.wrapping_mul(M_CTR))`, iš `root` ir srauto konstantos išvedami 3 ratų raktų rinkiniai `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`; po 2 `F` ratų ir 1 `FL` rato galiausiai atliekamas XOR su `rk0` ir išvedamas rezultatas.
- Techninės įrangos kelias lygiagrečiai skaičiuoja 8 keliais po 128 bitus (`aarch64` NEON / `x86_64` AES-NI), 4 keliais po 128 bitus (32 bitų `x86`) arba 4 plačiųjų vektorių keliais (`VAES256` po 8 blokus vienu metu, `VAES512` po 16 blokų vienu metu) ir tiesiogiai palaiko šuolius bet kokiu poslinkiu.

### Aparatinė adaptacija ir programinė atsarga

- Dvireikšmė AES integracija: kompiliavimo metu `AesMode` atskiria `PreXor` (`aarch64` natūrali `aese + aesmc` makro integracija ir skaliarinė T-lentelė) nuo `PostXor` (`x86` / `x86_64` natūrali `aesenc` / `aesenclast`) XOR integracijos tvarkos; karštame cikle jokių papildomų XOR instrukcijų.
- Statinis inline ir vykdomojo laiko išsiuntimas: `std` išsiunčiama pagal poreikį į `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` arba skaliarinę T-lentelę; `x86` / `x86_64` kompiliavimo metu įjunkus `+aes,+sse2`, `0..=128 B` tiesiogiai integruojama, `> 128 B` vis tiek automatiškai atnaujinama per vykdomojo laiko aptikimą į platesnį galinį tašką.
- Grynieji programiniai vektoriai ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): esant `<= 128 B` taikoma 64 baitų sulygiuota 4×1 KiB skaliarinė T lentelė ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); esant `129..=2048 B` taikomi 4 / 8 kelių juostiniai blokai; esant `> 2048 B` kiekvienoje 32 grupių partijoje dvi juostos po 4 grupes po 64 B būsenos supjaustomos ir vietoje cikliškas judinamos, kad 16 kelių būsenos pašalintų registrų perpildymą; esant `>= 64 B` srauto išvestis vykdoma 4 lygiagrečiais blokais per 3 SIMD CTR ciklus; remiantis [fearless_simd](https://docs.rs/fearless_simd) dispanavimas be platformos sąlyginių kompiliavimo žymų – plataus baito lentelių paieškos galinės dalys (NEON `TBL4`, AVX-512, WASM) naudoja visas S-box lentelės, AVX2 / SSE4.2 naudoja `GF((2^4)^2)` sudėtinio lauko piramidinę lentelių paiešką; nesant aparatinio baitų persidėjimo automatiškai grįžtama prie skaliarinių T lentelių, rezultatai sutampa bitas į bitą.

### Hash lentelės būsena ir sėklų izoliacija

`IHasher` srautinę būseną suspaudžia į vieną 8 baigčių `u64`: fiksuoto ilgio skaitmenys ir `0..=64 B` kirsčių rašymai eina per 64×64→128-bitų sulenktos daugybos greitąjį kelią, `> 64 B` kirsčių rašymai grįžta į pagrindinį AES 64-bitų kelią (128-bitų išvedimas `finish_u128` būsenai dar kartą atlieka sulenktą daugybą, kad sugeneruotų aukščius 64 bitus).

Įjungus `std`, `IBuildHasher::default()` iš kiekvieno gijos vietinio `RandomState` sėklų lizdo be užraktų atlieka auksinio santykio žingsnį ir išvedžioja kiekvienai lentelei savitą sėklą, taip išlaikydamas 8 baitų būsenos dydį ir apsaugodamas nuo tarp raktų bei tarp lentelių plintančios maišos potvynio (palyginamasis testas pateiktas [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }

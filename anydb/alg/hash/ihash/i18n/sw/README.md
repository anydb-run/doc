# ihash

Maktaba ya hashi isiyo ya kriptografia ya majukwaa mbalimbali inayotegemea vitendaji vya raundi vya AES, inayoauni matokeo yaliyopanuliwa na cipher ya mtiririko inayoweza kuelekezwa.

Katika kipimo cha vituo vya halisi vya `x86_64` na `aarch64` viwili, kasi ya kupita vipande vya urefu kamili ilipata nafasi ya kwanza kati ya algoritimu 16 zilizopimwa, `HashMap` ilipata nafasi ya kwanza kati ya algoritimu zilizopita jaribu za ubora, na vigezo vya 32 / 64 / 128 / 256 vyote vilipita jaribio zote 20 za ubora wa takwimu za [smhasher3](https://crates.io/crates/smhasher3) bila kushindwa (si kwa matumizi ya kidhalilisho, hakutoi dhamana ya uwastani wa matukio ya kidhalilisho).

Hashi za matumizi ya jumla zisizo za kriptografia mara nyingi hukumbana na aina mbili za maafikiano ya kiuhandisi:

- Utekelezaji unaozingatia kasi ya jedwali la hash pekee haudhilishi matokeo yanayofanana kati ya usanifu mbalimbali.
- Utekelezaji unaolenga seti za maagizo ya vifaa pekee huwezi kupangwa (compile) katika WebAssembly au mazingira yasiyo na ugani wa AES.

`ihash` hutoa muhtasari wa biti 32 / 64 / 128 / 256 unaoendana na kiambishi awali, mtiririko wa ufunguo wa urefu wowote, na hali ya jedwali la hashi la baiti 8.

Matokeo yanalingana bit kwa bit kati ya `x86_64`, `x86`, `aarch64`, akiba ya T-table ya skala iliyojengwa ndani ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) na vekta za programu za CPU safi ([fearless_simd](https://docs.rs/fearless_simd)), na huunga mkono `#![no_std]` pamoja na uaguzi wa C ABI.

${ ./bench/overview.md }

## Matumizi

Msimbo kamili wa mfano unapatikana katika [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs), amri ya uendeshaji:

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

  // API chaguo-msingi bila mbegu (ya uhakika & biti-kwa-biti kwenye x86_64, aarch64, na CPU tupu).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Extendable-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // API ya mbegu wazi ipo chini ya `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Cipher ya mtiririko inayoweza kufikika (ufunguo chaguo-msingi bila mbegu au mtiririko wa ufunguo wenye mbegu).
  let mut buf_li = *b"cipher ya mtiririko isiyo ya kriptografia yenye kasi";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("mtiririko  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Kihasheri chenye hali na HashMap / HashSet za mtindo wa kawaida.
  let mut hasher = IHasher::new();
  hasher.write(msg);
  hasher.write_u64(12345);
  println!("kihasheri  = 0x{:016x}", hasher.finish());

  let mut map: HashMap<&str, usize> = HashMap::new();
  map.insert("ihash", 1);
  let mut set: HashSet<&str> = HashSet::new();
  set.insert("ihash");
  println!(
    "ramani/seti = {:?} / {}",
    map.get("ihash"),
    set.contains("ihash")
  );

  // Mbadala wa hiari wa SIMD ya CPU safi (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Usanidi wa ujenzi

Inaondokaniwa kuzindua sifa za hardware AES na SIMD za msingi katika `.cargo/config.toml` iliyoko katika root directory ya mradi au eneo la kazi:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Kwa nini inahitaji kuwashwa?

- Kwa chaguo-msingi Rust huunganisha tu kwa msingi wa chini kabisa wa maagizo ya kawaida; bila kuwasha `+aes`, AES ya maunzi hulazimika kupangwa kupitia jedwali la viashiria vya vitendaji wakati wa utekelezaji, na mkusanyaji hawezi kuiingiza moja kwa moja (inline) kwenye mzunguko wa uchunguzi wa `HashMap` na sehemu za wito za funguo fupi za `<= 128 B`.
- Baada ya kuwasha, `0..=128 B` inaweza kuunganishwa moja kwa moja kama maagizo asilia ya AES kuvuka crate; `x86_64` ikiwa na `std` bado husasisha kiotomatiki kwa `> 128 B` kulingana na ugunduzi wa wakati wa utekelezaji hadi `AVX + AES`, `AVX2 + VAES`, au `AVX-512F + VAES`.
- Uenezi wa maunzi：Intel Westmere（2010）、AMD Bulldozer（2011）na baadaye `x86_64`, pamoja na seva kuu na wasindikaji wa `aarch64` wa mezani/mkononi wote wana vifaa asili vya AES.
- Mazingira yasiyo na AES ya maunzi: acha `rustflags` ili kutumia kiotomatiki hifadhi ya ndani ya scalar T-table; `RISC-V` na `WebAssembly` hazihitaji usanidi wa ziada; ikiwa unahitaji uharakishaji wa vekta za programu za CPU pekee, washa kipengele `cpu` na ita `ihash::cpu`.

## Kiolesura

### Kiolesura chaguo-msingi bila mbegu

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; inapowasha `std` hutekeleza `std::io::Read`
- `IHasher`: `new()`, `finish_u128()`, inatekeleza `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (chini ya `std` ni mbegu huru nasibu kwa kila thread, chini ya `no_std` hurudi kwenye mbegu `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (wakati `std` imewashwa, hutoa kulingana na `hashbrown`, huunga mkono `new()` pamoja na `with_capacity(cap)`)

### Moduli ya mbegu iliyo wazi

Unapopitisha mbegu isiyobadilika ya `u64`, ita kitendaji husika chini ya `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)`（hutokana na `hash256(&[], seed)`）
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (zile mbili za mwisho zinahitaji `std`)

### Hifadhi ya programu-tupu na kiolesura cha C

- `ihash::cpu` (inahitaji kipengele `cpu`): huakisi vitendaji vyote vya moduli ya mzizi, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (inahitaji `std`, hushirikiana na `HashMapExt` / `HashSetExt` za moduli ya mzizi) na moduli ndogo `cpu::seed`, na hutoa viingilio `*_with_level`, `with_level`, na `from_root_with_level` vinavyobainisha `fearless_simd::Level` kwa vitendaji huru, `Stream`, `IHasher`, `IBuildHasher`, na ujenzi wa seti zenye mbegu.
- `ihash::c` (inahitaji tabaka `c`): huagiza alama za C ABI zinazolingana na faili ya kichwa [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` pamoja na viingilio vinavyolingana vya `*_seed`), unaweza kutekeleza `cargo rustc -p ihash --release --features c --crate-type staticlib` kujenga kituo cha kimiminika.

## Swichi za vipengele

- `std` (huwashwa kwa chaguo-msingi): huwasha `HashMap` / `HashSet`, ugawaji wa seti za maagizo wakati wa utekelezaji, `std::io::Read`, na mbegu nasibu za jedwali la hashi kwa kila thread. Ikizimwa, mazingira yanakuwa `#![no_std]`.
- `cpu`: Inawasha `ihash::cpu` uteuzi wa mbadala wa AES + SIMD wa programu tupu.
- `c`: Inatuma nje alama ya C ABI thabiti ya `ihash::c`.

## Pato lililopanuliwa na mtiririko unaoweza kushughulikiwa

### Ulinganifu wa kiambishi awali na uwekaji nafasi nasibu

Hashi za kitamaduni hurudisha nambari kamili za urefu maalum tu; inapohitaji baiti zaidi za uwongo-nasibu mara nyingi hulazimika kuongeza chumvi na kuhesabu upya. `ihash` hupanua matokeo kuwa mtiririko wa baiti wa urefu wowote:

- Kiambishi awali ni sawa biti kwa biti: `hash32`, `hash64`, `hash128`, `hash256` ni sawa biti kwa biti na baiti 4, 8, 16, 32 za kwanza za matokeo ya `hash_xof` na `Stream` mtawalia; muhtasari wa upana mbalimbali wa ingizo moja unaweza kukatwa kwa mara moja bila kuhesabu upya.
- Uwekaji nafasi kwa muda usiobadilika: `Stream::seek(pos)` hukokotoa moja kwa moja mtiririko wa ufunguo au usimbuaji wa XOR wa mahali popote pa baiti kwa mujibu wa nambari ya bloku, bila kuzalisha baiti zilizotangulia kwa mfuatano.

### Matukio ya matumizi

- Muhtasari mmoja kutoa vikundi vingi vya vigezo: hesabu `hash256` mara moja au soma `hash_xof`, kisha katakata vikundi vingi vya faharasa vya kichujio cha Bloom, jedwali la uzito, au vekta ya uanzishaji.
- Ufichaji wa mtiririko wa vipande na usomaji kwa samtid: thread nyingi zikishikilia nodi ya mzizi ile ile ya biti 256, kila moja `seek` hadi offset yake na kutekeleza `xor_keystream` kwa sambamba.
- Majaribio ya mzigo yanayoweza kurudiwa na uzalishaji wa korasi: kwa `Stream`, zalisha kwa mtiririko mizigo ya uwongo-nasibu ya kiwango cha GB inayoweza kurudiwa, bila kuhitaji ugawaji wa awali wa kumbukumbu kwa bloku nzima.

`Stream` inalenga hali za ufichaji wa mtiririko usio wa kriptografia wa kasi ya juu; inapohitaji usiri wa kriptografia na dhamana ya upinzani dhidi ya mashambulizi, tumia seti za kriptografia za kawaida.

## Ulinganisho wa uchaguzi

Wakati wa kuchagua, mbali na upitishaji, ni lazima pia kutathmini upana wa biti za matokeo, uthabiti kati ya majukwaa, na ukubwa wa muundo.

### Upana wa biti za pato na upanuzi wa mtiririko

| Algorithmi | Upana wa biti za matokeo | Matokeo ya kupanuka | Nafasi ya nasibu kwenye mtiririko wa matokeo |
| -------- | ------------------- | -------- | -------------- |
| ihash      | 32 / 64 / 128 / 256      | Inawezekana         | Inawezekana                                  |
| gxhash     | 32 / 64 / 128            | Haiwezekani         | Haiwezekani                                  |
| lanehash   | 64 / 128                 | Haiwezekani         | Haiwezekani                                  |
| xxh3       | 64 / 128                 | Haiwezekani         | Haiwezekani                                  |
| foldhash   | 64                       | Haiwezekani         | Haiwezekani                                  |
| ahash      | 64                       | Haiwezekani         | Haiwezekani                                  |
| fxhash     | 32 / 64                  | Haiwezekani         | Haiwezekani                                  |

Biti 32 / 64 zinafaa kwa jedwali la hashi la kumbukumbu na modulo ya vipande; kwa uelekezaji wa maudhui yanayodumu, uondoaji wa nakala za bloku za maudhui, au akiba ya vitu vya kiwango cha bilioni, inashauriwa kutumia biti 128 / 256.

`ihash` hupunguza raundi za nusu ya juu kupitia generiki za viambajengo vya wakati wa ujenzi, hivyo wito wa muhtasari mfupi hauna gharama ya ziada ya raundi.

### Ulinganifu wa majukwaa mseto na mazingira ya utekelezaji

| Algorithmi | Usawa kati ya mitandaa                    | Baki bila AES ya kimakini | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash      | Kimakini / Utekelezaji wa programu / Skaa | Inawezekana               | Inawezekana  |
| gxhash     | Usawa kati ya vifaa vya toleo kuu sawa    | Kulipuka kwa kutambua     | Inawezekana  |
| lanehash   | Usawa kati ya mitandaa                    | Inawezekana               | Inawezekana  |
| xxh3       | Usawa kati ya mitandaa                    | Inawezekana               | Inawezekana  |
| foldhash   | Haijasindikwa                             | Inawezekana               | Inawezekana  |
| ahash      | Haijasindikwa                             | Inawezekana               | Inawezekana  |
| fxhash     | Haijasindikwa                             | Inawezekana               | Inawezekana  |

`foldhash`, `ahash` na `fxhash` zinalenga jedwali la hashi la kumbukumbu la mchakato mmoja na hazihakikishi usawa wa muhtasari kuvuka usanifu; uthibitishaji wa fahirisi unaodumu na vipande vya akiba vya kuvuka vifaa huhitaji ulinganifu biti kwa biti kuvuka majukwaa.

### Ukubwa wa hali na gharama ya jedwali la hashi

Yafuatayo ni ukubwa wa muundo wa kihashi cha mtiririko na hali ya mbegu ya jedwali kwa maktaba mbalimbali chini ya lengo la biti 64（kitengo：baiti；`ahash` chini ya urejeshaji laini hali ya mtiririko ni baiti 32, wakati AES ya maunzi ya `x86_64` imewezeshwa ni baiti 48；`xxh3` wakati mbegu/funguo maalum kijenzi na hali ya mtiririko hupanda kwa mtiririko hadi baiti 216 na 576）：

| Algorithmi | Hali ya mtiririko | Hali ya mbegu ya jedwali |
| -------- | -------: | ---------: |
| ihash      |                 8 |                        8 |
| gxhash     |                16 |                       16 |
| lanehash   |                48 |                       24 |
| xxh3       |               384 |                        0 |
| foldhash   |                48 |                        8 |
| ahash      |                32 |                       32 |
| fxhash     |                 8 |                        0 |
| std        |                72 |                       16 |

`IBuildHasher` na `IHasher` zote huchukua baiti 8 pekee, hivyo matumizi ya kumbukumbu ya metadata ni ya chini zaidi wakati wa kudumisha majedwali mengi madogo, na njia moto inaweza kubaki moja kwa moja katika rejista moja ya jumla ya biti 64.

${ ./bench/quality.md }

## Kanuni za muundo

`ihash` hubunganisha usambaaji wa kitendaji cha raundi ya AES kwa maagizo moja ya [gxhash](https://docs.rs/gxhash), mistari sambamba ya njia nyingi ya [lanehash](https://crates.io/crates/lanehash), na ukunjaji wa hali ya rejista moja ya [foldhash](https://docs.rs/foldhash), kuhakikisha kila baiti 16 za ingizo hupitia angalau raundi moja ya mabadiliko ya hali ya AES.

Wakati wa ujenzi, vipengele vyote vya raundi na funguo 16 za awali huzalishwa kutoka mbegu kuu isiyobadilika kupitia `SplitMix64` na kufungwa pamoja katika jedwali la viambajengo lisilobadilika lenye mpangilio wa baiti 64 `TBL`; kwa njia ya haraka isiyo na mbegu, `TBL` hupanua mapema `sv0 = F(fin_li[6])` na ufunguo ulio tayari kwa XOR `lane_sv0_li[i] = lane_li[i] ^ sv0`, hivyo kuondoa upanuzi wa mbegu kwa kila wito.

Ifuatayo, `F(x) = MixColumns(ShiftRows(SubBytes(x)))` inawakilisha raundi kamili ya AES isiyo na ufunguo, `FL(x) = ShiftRows(SubBytes(x))` inawakilisha raundi ya mwisho ya AES bila kuchanganya safu, `+` inawakilisha jumla ya vekta inayozunguka ya njia mbili za biti 64 `u64x2::wrapping_add`, na ufunguo wa urefu unaosambazwa kwa safu nne unaandikwa `lk = [len32; 4]` (`> 2048 B` wakati biti 32 za juu hukunjwa kuwa `(len as u32) ^ ((len >> 32) as u32)`).

### Unyonyaji wa madaraja

| Ngazi ya urefu | Idadi ya njia za pamoja | Muundo wa kufyonza na kuchanganya                                                                                                                                                                                                                                                                                                                                                           |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |                       1 | Kuchaji kikamilifu cha `16 B`、`8..=15 B` kichwa na mwisho 8B mbili、`4..=7 B` kichwa na mwisho 4B mbili、`1..=3 B` ukaguzi wa sampuli `[0, len >> 1, len - 1]`、`0 B` kuchukua vekta sifuri; ikiwa kuna mbegu kwanza fumbua `sv = F([seed, seed] ^ c)`, hesabu `u = F(F(b ^ sv) ^ lk)`, kisha toa mbele matokeo `lo = F(u) + u`                                                            |
| `17..=32 B`    |                       2 | Njia mbili za pamoja kufyonza kichwa na mwisho 16B zikileta `a = F(b0 ^ k0)` na `c = F(b1 ^ k1)`, njia ya 0 kwanza ichanganye `lk` baada ya ziki moja ya `F` kisha ichanganyishe na njia ya 1: `u = F(F(a ^ lk) ^ c)`, mbele matokeo `lo = F(u) + u`                                                                                                                                        |
| `33..=64 B`    |                       4 | Njia nne za pamoja kufyonza kichwa na mwisho 32B kila moja (`[ptr, ptr+16, end-32, end-16]`) zikileta `l_i = F(b_i ^ key_i)`, zikiingia mkataba usio na ulinganifu wa njia nne                                                                                                                                                                                                              |
| `65..=128 B`   |                       4 | Ziki ya kwanza njia nne kufyonza 64B za mwanzo `head[0..4]`, ziki ya pili njia ya `i` iweke nafasi ulinganifu `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) kama vyanzo vya kufyonza ziki moja ya `F`, bila AES ya ziada ifute tofauti za ufifui kati ya ufunguo usio na utaratibu na baiti zilizojumuisha                                                                                |
| `129..=512 B`  |                       4 | `129..=192 B` kutumia njia rahisi ya mabao matatu; mengine kwa mabao ya 64B kufyonza kwa mpangilio wa kawaida na kubadilisha nafasi nusu `i ^ 2`, mwisho utatendaji `end - 128` na `end - 64` kisha kuchanganya                                                                                                                                                                             |
| `513..=2048 B` |                       8 | Kwa hatua ya 128B, 64B kufyonza kwa nusu-kundi kwa mpangilio, mwisho `end - 128` kubadilisha nafasi 32B `i ^ 2`, kuchanganya kwa `p_i = F(A_i) ^ A_{i+4}` (`A_i` ni hali ya kila njia baada ya kufyonza) hadi njia nne                                                                                                                                                                      |
| `> 2048 B`     |                      16 | Kwa mabao ya 256B kufyonza kwa kubadilisha kundi (`lo`/`hi` kubadilishana nusu-kundi) na mpangilio wa kawaida na kuwakata kwenye mwelekeo wa kuongezeka; `x86` / `x86_64` kwenye `> 32 KiB` kuchukulia 768..1152 B kwa mbele L1 cache; mwisho `end - 256` kubadilisha kufyonza baada ya kufunga kwa daraja la pili (`m_i = F(A_i) ^ A_{i+8}`, kisha `p_i = F(m_i) ^ m_{i+4}`) hadi njia nne |

### Um finalizaji usio na ulinganifu na uasili wa biti za juu

Hali ya njia 4 `[l0, l1, l2, l3]` huingia kwenye kimaliziaji kisicho na ulinganifu ili kuondoa uondoaji wa mstari wa safu zinazolingana na vitenganishi vya ukataji:

1. Njia 0 hufanya raundi ya mwisho bila kuchanganya safu na kufanya XOR na njia 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` maagizo moja ya `aese` bila `aesmc`, `x86` maagizo moja ya `aesenclast`).
2. Njia 1 baada ya raundi moja ya `F` hufanya jumla ya vekta ya biti 64 na njia 3 kisha kusuka kwa baiti nusu za juu na chini: `q1 = zip_u8(F(l1) + l3)`, ikitawanya ulinganifu wa safu na utatuzi wa XOR.
3. Kuunganisha matawi mawili na kutoa biti 128 za chini kupitia mlisho wa mbele wa kihesabu wa Davies-Meyer: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

Nusu ya juu ya biti 256 `hi` huwashwa kadri inavyohitajika na generiki ya kiambajengo cha wakati wa ujenzi `const HI: bool` (`hash32` / `hash64` / `hash128` hukatwa bila gharama wakati wa ujenzi), na hutolewa kutoka `lo`, hali mchanganyiko `mix` (kwa njia 4 za mwisho huchukua `q1`, `0..=16 B` huchukua `sv`, `17..=32 B` huchukua matokeo ya njia 1 `c`), ufunguo wa urefu `lk`, na viambajengo vya mwisho kupitia raundi 3 mfululizo za AES: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Matokeo yaliyopanuliwa na cipher ya mtiririko

`hash_xof` na `Stream` hutumia baiti 32 za matokeo ya `hash256` kama nodi ya mzizi `root`:

- Offset `0..32` hunakiliwa moja kwa moja au kufanyiwa XOR na kipande husika cha `root`, hivyo kuhakikisha ulinganifu wa kiambishi awali biti kwa biti na `hash32` / `hash64` / `hash128` / `hash256`.
- Kuanzia baite ya 32, mizunguko 3 ya AES-CTR iliyorahisishwa hufunguliwa kwa sehemu za baite 16: namba ya sehemu `blk = (pos - 32) / 16` hujenga hesabu `(blk, blk.wrapping_mul(M_CTR))`, vifunguo vya mizunguko 3 vinapatikana kutoka kwa `root` na namba za msongamano: `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, baada ya mizunguko 2 ya `F` na mzunguko 1 ya `FL`, matokeo ya mwisho huibitwa na `rk0`.
- Njia za vifaa hufanya hesabu za pamoja kwa njia 8 za vigezo 128 (`aarch64` NEON / `x86_64` AES-NI), njia 4 za vigezo 128 (vigezo 32 `x86`) au njia 4 za vekta pana (`VAES256` sehemu 8 kila mzunguko, `VAES512` sehemu 16 kila mzunguko), huunga mkono usafirishaji wowote wa nafasi moja.

### Uendanishaji wa maunzi na hifadhi ya programu

- Muunganisho wa AES wa maana mbili: wakati wa ujenzi, `AesMode` hutofautisha mpangilio wa muunganisho wa XOR kati ya `PreXor` (`aarch64` muunganisho asilia wa macro `aese + aesmc` na scalar T-table) na `PostXor` (`x86` / `x86_64` asilia `aesenc` / `aesenclast`), na mzunguko moto hauleti maagizo ya ziada ya XOR.
- Uingizaji wa moja kwa moja wa kistatik na ugawaji wa wakati wa utekelezaji: chini ya `std`, hupangwa kadri inavyohitajika hadi `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` au scalar T-table; `x86` / `x86_64` wakati wa ujenzi zikiwashwa `+aes,+sse2`, `0..=128 B` huunganishwa moja kwa moja, na `> 128 B` bado husasishwa kiotomatiki hadi mandhari pana zaidi kulingana na ugunduzi wa wakati wa utekelezaji.
- Vekta za programu safi ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` hutumia T-table ya skala ya 4×1 KiB iliyosawazishwa kwa 64 baiti ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` hutumia vipande vya mikanda ya njia 4 / 8, `> 2048 B` kwa kila kundi la 32 hutumia mikanda miwili na kuzungusha visheli vya hali 4 za 64B mahali pao ili kusukuma hali za njia 16 na kuondoa msifuko wa kumbukumbu; `>= 64 B` matokeo ya mtiririko hutumia SIMD CTR ya viungo 4 kwa siku 3 kwa pamoja; ikizingatia [fearless_simd](https://docs.rs/fearless_simd), usambazaji wa mkutano wa sharti sifuri wa jukwaa, sehemu ya nyuma ya utafutaji wa jedwali la baiti pana (NEON `TBL4`, AVX-512, WASM) hutumia S-box ya jedwali lote, AVX2 / SSE4.2 hutumia utafutaji wa jedwali la minyororo ya kikoa kilichounganishwa cha `GF((2^4)^2)`, ukikosekana mabadilisho ya baiti ya vifaa hurudi kiotomatiki kwenye T-table ya skala, matokeo yanalingana bit kwa bit.

### Hali ya jedwali la hashi na utengano wa mbegu

`IHasher` hukandamiza hali ya mtiririko kuwa `u64` moja ya baiti 8: uandikaji wa nambari kamili za urefu maalum na vipande vya `0..=64 B` hupitia njia ya haraka ya kuzidisha kwa kukunjwa ya 64×64->128, uandikaji wa vipande vya `> 64 B` hurudi kwenye njia kuu ya AES ya biti 64 (matokeo ya biti 128 `finish_u128` hufanya kuzidisha kwa kukunjwa mara moja zaidi kwenye hali ili kuzalisha biti 64 za juu).

Wakati `std` imewashwa, `IBuildHasher::default()` hutekeleza hatua ya uwiano wa dhahabu isiyo na kufulia kutoka kwenye nafasi ya mbegu iliyotengenezwa na `RandomState` ya utando, kisha hupanga na kutengeneza mbegu tofauti kwa kila jedwali, huku ikidumisha ukubwa wa hali wa 8 baiti na kuzuia mafuriko ya hashing kati ya ufunguo / kati ya majedwali (kwa jaribio la ulinganisho, tazama [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }

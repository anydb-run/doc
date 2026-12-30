# ihash

AES davr funksiyasiga asoslangan kross-platforma kriptografik bo'lmagan hash kutubxonasi, kengaytirilgan chiqish va manzilga ega oqim shifrlashini qo'llab-quvvatlaydi.

6 ta `x86_64` va `aarch64` makinalarda o‘tkazilgan amaliy testlarda to‘liq uzunlikdagi slayslar oqim qobiliyati 16 ta sinovdan o‘tgan algoritmlar orasida birinchi o‘rinda joylandi, `HashMap` esa sifat tekshiruvdan o‘tgan algoritmlar ichida birinchi o‘rinda bo‘ldi; 32 / 64 / 128 / 256 bitning barchasi yutqsiz [smhasher3](https://crates.io/crates/smhasher3) ning 20 ta statistik sifat tekshiruvini muvaffaqiyatli o‘tkazdi (kriptografiya maqsadida emas, kriptografik to‘qnashuvga chidamlilik kafolati berilmaydi).

Umumiy kriptografik bo‘lmagan xeshlar odatda ikki turdagi muhandislik kompromisslariga duch keladi:

- Faqat hash jadval tezligiga intiladigan amalga oshirishlar arxitekturadan-qarcha natijalar izchilligini kafolatlamaydi.
- Faqat apparat buyruqlar to'plamiga yo'naltirilgan amalga oshirishlar WebAssembly yoki AES kengaytmasi yo'q muhitlarda kompilyatsiya qilinmaydi.

`ihash` 32 / 64 / 128 / 256 bitli prefiksga mos xulosa, ixtiyoriy uzunlikdagi oqimli kalit oqimi va 8 baytli xesh jadvali holatini taqdim etadi.

Chiqarilgan natija `x86_64`, `x86`, `aarch64` platformalari, ichki skalyar T-table zaxira ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) va sof CPU dasturiy vektor ([fearless_simd](https://docs.rs/fearless_simd)) o‘rtasida bitma-bit teng bo‘lib, `#![no_std]` hamda C ABI eksportini qo‘llab-quvvatlaydi.

${ ./bench/overview.md }

## Foydalanish

To‘liq misol kodini [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs) da ko‘ring; ishga tushirish buyrug‘i:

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

  // Urug'siz standart API (aniqlik va bit-karara bit moslik: x86_64, aarch64 va toza CPU orasida).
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

  // Manzilga tushadigan oqim shifri (standart urug'siz kalit yoki urug'langan kalit oqimi).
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

### Kompilyatsiya konfiguratsiyasi

Loyiha yoki ish maydoni ildiz katalogidagi `.cargo/config.toml` faylida apparat AES va asosiy SIMD xususiyatlarini yoqish tavsiya etiladi:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Nega yoqish kerak?

- Rust default holatida faqat minimal umumiy buyruq asosida kompilyatsiya qiladi; `+aes` yoqilmaganida qurilmada AES runtime funksiya ko'rsatkich jadvali orqali yo'naltiriladi va kompilyator uni `HashMap` so'rov sikli hamda `<= 128 B` qisqa kalit chaqiruv nuqtalariga inline qila olmaydi.
- Yoqilgandan so'ng `0..=128 B` crate orasida to'g'ridan-to'g'ri tug'ilma AES buyruqlariga inline qilinadi; `std` yoqilganda `x86_64` uchun `> 128 B` hali ham runtime aniqlash orqali avtomatik `AVX + AES`, `AVX2 + VAES` yoki `AVX-512F + VAES` ga yangilanadi.
- Apparat tarqalishi: Intel Westmere (2010), AMD Bulldozer (2011) va undan keyingi `x86_64`, hamda asosiy server va desktop/mobil `aarch64` protsessorlarida apparat AES mahalliy sifatida mavjud.
- Qurilma AES bo'lmagan muhit: `rustflags` ni olib tashlash yetarli, ichki skalyar T-jadval zaxirasi avtomatik ishlaydi; `RISC-V` va `WebAssembly` qo'shimcha sozlashni talab qilmaydi. Toza CPU dasturiy vektor tezlashtirishi kerak bo'lsa, `cpu` xususini yoqing va `ihash::cpu` ni chaqiring.

## Interfeys

### Seed bo'lmagan default interfeys

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`, `std` yoqilganda `std::io::Read` ni amalga oshiradi
- `IHasher`: `new()`, `finish_u128()`, `core::hash::Hasher`ni amalga oshiradi
- `IBuildHasher`: `new()`, `default()` (`std` da har katalog uchun tasodifiy mustaqil seed, `no_std` da seed `0` ga qaytadi)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (`std` yoqilganda `hashbrown` asosida taqdim etiladi, `new()` hamda `with_capacity(cap)` funksiyalari qo‘llab-quvvatlanadi)

### Eksplitsit urug'li modullar

Aniqlangan `u64` seed ni o'tkazganda `ihash::seed` ostidagi mos funksiyani chaqiring:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (`hash256(&[], seed)` dan hosil qilinadi)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (oxirgi ikkitasi `std` talab qiladi)

### Sof dasturiy zaxira va C interfeysi

- `ihash::cpu` (`cpu` xusus kerak): ildiz modulning barcha funksiyalarini, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (`std` kerak, ildiz modulning `HashMapExt` / `HashSetExt` ni qo'llaydi) va `cpu::seed` modulini o'ynaydi; erkin funksiyalar, `Stream`, `IHasher`, `IBuildHasher` va seed bilan to'plam qurish uchun belgilangan `fearless_simd::Level` ning `*_with_level`, `with_level` va `from_root_with_level` kirish nuqtalarini taqdim etadi.
- `ihash::c` (`c` xususiyati talab etiladi): [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) boshqarma fayli bilan mos C ABI belgilarini eksport qiladi (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` hamda ularga mos `*_seed` kirish nuqtalari). Statik kutubxonani `cargo rustc -p ihash --release --features c --crate-type staticlib` buyrug‘i orqali qurish mumkin.

## Xususiyat o'chirgichlari

- `std` (default holatda yoqilgan): `HashMap` / `HashSet`, runtime buyruq to'plami yo'naltirishini, `std::io::Read` va har katalog tasodifiy hash jadval seedini yoqadi. O'chiqligida `#![no_std]` muhitida ishlaydi.
- `cpu`: `ihash::cpu` sof dasturiy AES + SIMD zaxira amaliyoti faollashtiriladi.
- `c`: `ihash::c` barqaror C ABI simvollari eksport qiladi.

## Kengaytirilgan chiqish va manzillanuvchi oqim

### Prefiks mosligi va tasodifiy manzil

An'anaviy hash faqat aniq uzunlikdagi butun sonni qaytadi; ko'proq mayda-tasodifiy baytlar kerak bo'lganda odatda tuz qo'shib qayta hisoblash kerak bo'ladi. `ihash` chiqishni ixtiyoriy uzunlikdagi bayt oqimiga kengaytiradi:

- Prefiks bitma-bit mos: `hash32`, `hash64`, `hash128`, `hash256` mos ravishda `hash_xof` va `Stream` chiqishining birinchi 4, 8, 16, 32 baytlari bilan bitma-bit mos; bitta kiritma uchun ko'p bit-kenglikdagi xulosalarni bir marta kesib olish mumkin, qayta hisoblash shart emas.
- Doimiy vaqtda manzil: `Stream::seek(pos)` to'g'ridan-to'g'ri blok raqami orqali ixtiyoriy bayt sillashining kalit oqimini yoki o'rinida XOR dekifrlashni hisoblaydi, oldingi baytlarni ketma-ket hosil qilish shart emas.

### Qo'llanish maydonlari

- Bitta xulosa orqali ko'p guruh parametr hosil qilish: `hash256` ni bitta hisoblash yoki `hash_xof` ni o'qish orqali Bloom filtri ko'p guruh indekslarini, og'irlik jadvalini yoki boshlang'ich vektorlarni ajratib olish.
- Bo'laklangan oqim konfuziyasi va konkurent o'qish: ko'p katalog bir xil 256-bit ildiz tuyoq `seek` ni o'z sillashiga qaratib parallel `xor_keystream` ni bajaradi.
- Deterministik stress testi va korpus hosil qilish: `Stream` orqali GB hajmdagi takrorlanadigan mayda-tasodifiy yuklarni oqim sifatida hosil qilish, butun blok xotira oldindan ajratishni bekor qiladi.

`Stream` tez kriptografik bo'lmagan oqim konfuziya maydonlariga qaratilgan; kriptografik maxfiylik va hujumga chidamlilik kafolati kerak bo'lsa standart kriptografik to'plamdan foydalaning.

## Tanlov taqqoslash

Tanlashda o‘tkazish qobiliyatidan tashqari, chiqish bit kengligi, platformalararo muvofiqlik va struktura hajmini ham baholash kerak.

### Chiqish bit kengligi va oqimli kengaytirish

| Algoritm | Chiqarish bit kengligi | Kengaytirilgan chiqarish | Chiqarish oqimi tasodifiy pozitsiyalash |
| -------- | ------------------- | -------- | -------------- |
| ihash    | 32 / 64 / 128 / 256    | Qoʻllab-quvvatlanadi     | Qoʻllab-quvvatlanadi                    |
| gxhash   | 32 / 64 / 128          | Qoʻllab-quvvatlanmaydi   | Qoʻllab-quvvatlanmaydi                  |
| lanehash | 64 / 128               | Qoʻllab-quvvatlanmaydi   | Qoʻllab-quvvatlanmaydi                  |
| xxh3     | 64 / 128               | Qoʻllab-quvvatlanmaydi   | Qoʻllab-quvvatlanmaydi                  |
| foldhash | 64                     | Qoʻllab-quvvatlanmaydi   | Qoʻllab-quvvatlanmaydi                  |
| ahash    | 64                     | Qoʻllab-quvvatlanmaydi   | Qoʻllab-quvvatlanmaydi                  |
| fxhash   | 32 / 64                | Qoʻllab-quvvatlanmaydi   | Qoʻllab-quvvatlanmaydi                  |

32 / 64 bit xotiradagi hash jadval va shard bo'yicha modulyar uchun mos; doimiy kontent manzilasi, kontent bo'laklari dublikatsiyasini yo'qotish yoki milliardlar miqdoridagi obekt keshi uchun 128 / 256 bit tavsiya etiladi.

`ihash` kompilyatsiya paytidagi doimiy umumiy orqali yuqori yarmi davrlarini kesadi; qisqa xulosa chaqiruvlarida qo'shimcha davr xarajati nol.

### Platformalararo bir xillik va ishlash muhiti

| Algoritm | Platformalararo moslik                               | Qattiq qism AES zaxirasi yoʻq | `#![no_std]`         |
| -------- | -------------------- | --------------- | ------------ |
| ihash    | Qattiq qism / dasturiy realizatsiya / skalyar        | Qoʻllab-quvvatlanadi          | Qoʻllab-quvvatlanadi |
| gxhash   | Xuddiy asosiy versiya qattiq qismlari oraligʻida mos | Kompilyatsiya xatosi          | Qoʻllab-quvvatlanadi |
| lanehash | Platformalararo mos                                  | Qoʻllab-quvvatlanadi          | Qoʻllab-quvvatlanadi |
| xxh3     | Platformalararo mos                                  | Qoʻllab-quvvatlanadi          | Qoʻllab-quvvatlanadi |
| foldhash | Kafolatlanmaydi                                      | Qoʻllab-quvvatlanadi          | Qoʻllab-quvvatlanadi |
| ahash    | Kafolatlanmaydi                                      | Qoʻllab-quvvatlanadi          | Qoʻllab-quvvatlanadi |
| fxhash   | Kafolatlanmaydi                                      | Qoʻllab-quvvatlanadi          | Qoʻllab-quvvatlanadi |

`foldhash`, `ahash` va `fxhash` yagona jarayon xotiradagi hash jadvalga qaratilgan; kross-arkitektura xulosa mosligi kafolat qilinmaydi. Doimiy indeks tekshiruv va kross-platforma kesh shardi uchun kross-platforma bitma-bit moslik talab qilinadi.

### Holat hajmi va hash-jadval xarajati

Quyida kutubxonalar oqimli xeshlagichi va jadval urug' holatining 64 bitli maqsadlarda struktura hajmi (birligi: bayt; `ahash` dasturiy zaxira rejimida oqimli holat 32 bayt, `x86_64` apparat AES yoqilganda 48 bayt; `xxh3` maxsus urug'/kalit qo'llanilganda quruvchi va oqimli holat mos ravishda 216 va 576 baytgacha ko'tariladi):

| Algoritm | Oqim holati | Jadval urugʻ holati |
| -------- | -------: | ---------: |
| ihash    |           8 |                   8 |
| gxhash   |          16 |                  16 |
| lanehash |          48 |                  24 |
| xxh3     |         384 |                   0 |
| foldhash |          48 |                   8 |
| ahash    |          32 |                  32 |
| fxhash   |           8 |                   0 |
| std      |          72 |                  16 |

`IBuildHasher` va `IHasher` ikkalasi ham faqat 8 bayt egallaydi; ko'p sonli kichik jadvalarni boshqarishda metama'lumot xotira band qilishi pastroq bo'lib, issiq yo'l to'g'ridan-to'g'ri bitta 64-bit umumiy sozlamali registrdan saqlanish mumkin.

${ ./bench/quality.md }

## Dizayn tamoyillari

`ihash` [gxhash](https://docs.rs/gxhash) ning bitta buyruqli AES davr funksiyasi diffuziyasini, [lanehash](https://crates.io/crates/lanehash) ning ko'p yo'nalishli parallel chiziqlarini va [foldhash](https://docs.rs/foldhash) ning bitta registr holat bukishini birlashtirib, har 16 bayt kiritma kamida bitta AES holat o'zgarishidan o'tishini ta'minlaydi.

Kompilyatsiya paytida aniqlangan asosiy seed orqali `SplitMix64` orqali barcha davr doimiylari va 16 yo'nalish boshlang'ich kalitlari hosil qilinadi va 64 bayt moslashgan o'qish uchun o'zgartirib bo'lmaydigan doimiy jadval `TBL` ga joylashtiriladi; seed bo'lmagan tez yo'l uchun `TBL` da `sv0 = F(fin_li[6])` va oldindan XOR kalit `lane_sv0_li[i] = lane_li[i] ^ sv0` oldindan kengaytirilgan, har bir chaqiruvda seed kengaytirish bekor qilinadi.

Quyida `F(x) = MixColumns(ShiftRows(SubBytes(x)))` to'liq kalitsiz AES davrini, `FL(x) = ShiftRows(SubBytes(x))` MixColumns'siz so'nggi AES davrini ifodalaydi; `+` ikkita 64-bit kanali uchun aylanma vektor qo'shish `u64x2::wrapping_add` ni, to'rt ustun tarqatilgan uzunlik kaliti `lk = [len32; 4]` sifatida belgilanadi (`> 2048 B` da yuqori 32 bit `(len as u32) ^ ((len >> 32) as u32)` ga bukiladi).

### Bosqichma-bosqich siqib olish

| Uzunlik darajasi | Parallel yoʻl soni | Soʻrish va aralashtirish tuzilishi                                                                                                                                                                                                                                                                                                                                                                                    |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`       |                  1 | `16 B` toʻliq blok yuklanadi, `8..=15 B` bosh va dumda ikkita 8B, `4..=7 B` bosh va dumda ikkita 4B, `1..=3 B` `[0, len >> 1, len - 1]` namunasi olinadi, `0 B` nol vektor; urugʻ boʻlsa avval `sv = F([seed, seed] ^ c)` ochiladi, `u = F(F(b ^ sv) ^ lk)` hisoblanadi, keyin oldinga oqim chiqarish orqali `lo = F(u) + u` beriladi                                                                                 |
| `17..=32 B`      |                  2 | Ikki parallel yoʻl bosh va dumdagi 16B ni soʻrab `a = F(b0 ^ k0)` va `c = F(b1 ^ k1)` olinadi, 0-yoʻl avval `lk` ni aralashtirib bitta `F` davridan keyin 1-yoʻl bilan birlashtiriladi: `u = F(F(a ^ lk) ^ c)`, oldinga oqim chiqarish `lo = F(u) + u`                                                                                                                                                                |
| `33..=64 B`      |                  4 | Toʻrt parallel yoʻl bosh va dumda 32B dan soʻradi (`[ptr, ptr+16, end-32, end-16]`), `l_i = F(b_i ^ key_i)` olinadi, keyin 4-yoʻlli asimmetrik yakunlovchiga oʻtadi                                                                                                                                                                                                                                                   |
| `65..=128 B`     |                  4 | Birinchi davrda toʻrt yoʻl oldingi 64B `head[0..4]` ni soʻradi, ikkinchi davrda `i`-yoʻl simmetrik slot `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) kiritmasi sifatida bitta `F` soʻradi, qoʻshimcha AES davri yoʻq, seyrak kalit va qavishishgan baytlar farqlarining yoʻq boʻlishi bartaraf etiladi                                                                                                             |
| `129..=512 B`    |                  4 | `129..=192 B` 3 lenta tez yoʻldan oʻtadi; qolganlari 64B lenta boʻylab almashinuvchi toʻgʻri tartib va yarim kenglik slot almashinuv `i ^ 2` orqali soʻriladi, dum qismi `end - 128` va `end - 64` qayta ishlangandan keyin birlashtiriladi                                                                                                                                                                           |
| `513..=2048 B`   |                  8 | 128B qadam bilan, 64B almashinuvchi yarim guruh soʻrishi, dum qismi `end - 128` da 32B slot almashinuv `i ^ 2` qoʻllanadi, `p_i = F(A_i) ^ A_{i+4}` (`A_i` har bir yoʻl soʻrishdan keyingi holat) boʻyicha 4 yoʻlga qisqartiriladi                                                                                                                                                                                    |
| `> 2048 B`       |                 16 | 256B lenta boʻylab almashinuvchi guruhlار orasida (`lo`/`hi` yarim guruhlar almashinadi) va toʻgʻri tartibda soʻriladi, doim manzil oshuvchi tartibda oʻqiladi; `x86` / `x86_64` da `> 32 KiB` da L1 keshni 768..1152 B oldindan olib kelish; dum qismi `end - 256` guruh almashinuv soʻrishidan keyin ikki bosqichli qisqartirish (`m_i = F(A_i) ^ A_{i+8}`, keyin `p_i = F(m_i) ^ m_{i+4}`) 4 yoʻlga qisqartiriladi |

### Asimmetrik yakuni va yuqori bitlar hosil qilish

4 yo'nalish holati `[l0, l1, l2, l3]` asimmetrik yakuniga o'tib izomorfik ustunlar chiziqli bekor qilishni va kesilish farqlovchini yo'q qiladi:

1. 0-kanal MixColumns'siz so'nggi davrni bajaradi va 2-kanal bilan XOR: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` bitta `aese` bilan `aesmc` ni bekor qiladi, `x86` bitta `aesenclast`).
2. 1-kanal bir davr `F` orqali 3-kanal bilan 64-bit vektor qo'shishdan so'ng baytlar bo'yicha yuqori va pastki yarmi to'qiladi: `q1 = zip_u8(F(l1) + l3)`, ustun moslashuvi va XOR bekor qilishni sochadi.
3. Ikkita tarmoq birlashtirilib arifmetik Davies-Meyer oldinga chiqish orqali pastki 128 bit chiqariladi: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

256-bit yuqori yarmi `hi` kompilyatsiya paytidagi doimiy umumiy `const HI: bool` talab bo'yicha yoqiladi (`hash32` / `hash64` / `hash128` kompilyatsiya paytida nol xarajat kesish); `lo`, aralash holat `mix` (4 yo'nalishli yakun `q1`, `0..=16 B` uchun `sv`, `17..=32 B` uchun 1-yo'nalish chiqishi `c`), uzunlik kaliti `lk` va yakuni doimiylari orqali 3 ketma-ket AES davrida hosil qilinadi: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Kengaytirilgan chiqish va oqim shifri

`hash_xof` va `Stream` `hash256` chiqishining 32 baytini ildiz tuyoq `root` sifatida olib keladi:

- Sillash `0..32` `root` mos kesmasini to'g'ridan-to'g'ri nusxalaydi yoki XOR qiladi, shunda `hash32` / `hash64` / `hash128` / `hash256` bilan bitma-bit prefiks mosligi ta'minlanadi.
- 32-baytdan boshlab 16 baytlik bloklar bilan 3 raund soddalashtirilgan AES-CTR ishlatiladi: blok raqami `blk = (pos - 32) / 16` hisoblanganida `(blk, blk.wrapping_mul(M_CTR))` hisoblagichi tuziladi; `root` va oqim doimiylaridan 3 guruh raund kalitlari keltirib chiqariladi: `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`; 2 raund `F` va 1 raund `FL` dan so‘ng yakuniy XOR `rk0` chiqariladi.
- Aparat yo‘li 8 ta 128 bitli kanallar (`aarch64` NEON / `x86_64` AES-NI), 4 ta 128 bitli kanallar (32 bitli `x86`) yoki 4 ta keng vektor (`VAES256` har safar 8 blok, `VAES512` har safar 16 blok) parallel hisoblash orqali amalga oshiriladi va istalgan ofsetga sakrashni bevosita qo‘llab-quvvatlaydi.

### Qurilma moslashuvi va dasturiy zaxira

- Ikki ma'noli AES birlashmasi: kompilyatsiya paytida `AesMode` orqali `PreXor` (`aarch64` tug'ilma `aese + aesmc` makro birlashmasi va skalyar T-jadval) va `PostXor` (`x86` / `x86_64` tug'ilma `aesenc` / `aesenclast`) XOR birlashmasi tartibi farqlanadi; issiq siklda qo'shimcha XOR buyruqlari kiritilmaydi.
- Statik inline va runtime yo'naltirish: `std` da talab bo'yicha `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` yoki skalyar T-jadvalga yo'naltiriladi; `x86` / `x86_64` kompilyatsiya paytida `+aes,+sse2` yoqilganda `0..=128 B` to'g'ridan-to'g'ri inline, `> 128 B` hali ham runtime aniqlash orqali avtomatik kengroq backend'ga yangilanadi.
- Sof dasturiy vektor ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` uchun 64 baytga tizilgan 4×1 KiB skalyar T-table ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) ishlatiladi; `129..=2048 B` uchun 4/8 yo‘li tasmali bloklarga ajratish qo‘llanadi; `> 2048 B` holatda har bir 32 guruhli ikki tasma to‘plami bo‘yicha 4 ta 64B holat kesmasi joyida aylanib, 16 yo‘li holat ilg‘oriladi, bu register toshib ketishini bartaraf etadi; `>= 64 B` oqimli chiqarish uchun 4 blok parallel 3 davrli SIMD CTR qo‘llanadi; [fearless_simd](https://docs.rs/fearless_simd) asosida platformaga bog‘liq shartli kompilyatsiya bo‘yicha nol taqsimot; keng baytli jadval qidirish backendlari (NEON `TBL4`, AVX-512, WASM) to‘liq jadval S-boxidan foydalanadi, AVX2 / SSE4.2 esa `GF((2^4)^2)` murakkab maydon minora jadval qidiruvidan foydalanadi; apparat bayt almashtirish imkoni bo‘lmasa, avtomatik ravishda skalyar T-table‘ga qaytadi, natijalar bitma-bit bir xil bo‘ladi.

### Hash jadval holati va seed izolatsiyasi

`IHasher` oqim holatini bitta 8 baytli `u64` ga siqadi: aniq uzunlikdagi butun sonlar va `0..=64 B` kesma yozish 64×64->128-bit bukish ko'paytirish tez yo'ldan o'tadi; `> 64 B` kesma yozish asosiy AES 64-bit yo'lga qaytadi (128-bit chiqish `finish_u128` holatga yana bitta bukish ko'paytirish orqali yuqori 64 bitni hosil qiladi).

`std` yoqilganda, `IBuildHasher::default()` tred lokal `RandomState` bilan dasturlangan urug‘ o‘rindig‘idan kilitsiz oltin nisbat qadamini bajaradi va har bir jadval uchun mustaqil urug‘ni yoyib chiqaradi; 8 baytli holat hajmini saqlab turarkan, kalitlararo/jadvallararo hash toshqinlariga qarshi turadi (taqqoslash testini [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs) da ko‘ring).

${ ./bench/detail.md }

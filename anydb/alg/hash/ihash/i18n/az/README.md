# ihash

AES dövr funksiyasına əsaslanan platformalararası kriptoloji olmayan hash kitabxanası, genişlənmiş çıxış və ünvanlanma qabilməli axın şifrəsinə dəstək verir.

6 ədəd `x86_64` və `aarch64` hostunda aparılan reallıq testlərində tam uzunluqlu kəsik emalı 16 qiymətləndirilən alqoritm arasında birinci yerdədir, `HashMap` isə keyfiyyət yoxlarından keçən alqoritmalar arasında birincidir və 32 / 64 / 128 / 256 bit hamısı [smhasher3](https://crates.io/crates/smhasher3) 20 statistik keyfiyyət testini sıfır uğursuzluqla keçdi (kriptoloji istifadə üçün nəzərdə tutulmayıb, kriptoloji toqquşmaya davamlılıq zəmanı verilmir).

Ümumi qeyri-kriptoqrafik heşlər çox vaxt iki növ mühəndis kompromisi ilə üzləşir:

- Yalnız hash cədvəlinin sürətini hədəfləyən implementasiyalar arxitekturaları arası nəticələrin uyğunluğunu təmin etmir.
- Yalnız aparat təlimatlar dəstinə yönəldilmiş implementasiyalar WebAssembly və ya AES genişlənməsi olmayan mühitlərdə kompilyasiya edilə bilmir.

`ihash` 32 / 64 / 128 / 256 bitlik prefiks uyğunluqlu xülasələr, istənilən uzunluqda axın formalı açar axını və 8 baytlıq heş cədvəli vəziyyəti təqdim edir.

Çıxış `x86_64`, `x86`, `aarch64`, daxili skalyar T-table ehtiyat rejimi ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) və saf CPU proqram vektorları ([fearless_simd](https://docs.rs/fearless_simd)) arasında bit-bit eyni olmaqdadır; `#![no_std]` və C ABI eksportu dəstəklənir.

${ ./bench/overview.md }

## İstifadə

Tam nümunə kodu [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs) səhifəsindədir, icra əmri:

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

  // Toxumsuz defolt API (x86_64, aarch64 və təmiz CPU üzrə deterministik və bit-bit dəqiq).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Extendable-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Açıq tohum API-si `ihash::seed` altında yerləşir.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Mövqeləşdirilə bilən axın şifrəsi (defolt toxumsuz açar və ya toxumlu açar axını).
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

### Kompilyasiya konfiqurasiyası

Layihə və ya iş sahəsi kök qovluğundakı `.cargo/config.toml` faylında əməliyyat AES-ı və əsas SIMD xüsusiyyətlərinin aktivləşdirilməsi tövsiyə olunur:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Niyə aktivləşdirmək lazımdır?

- Rust standart olaraq yalnız minimum ümumi əmrlər bazası üzrə kompilasiya olunur; `+aes` aktiv edilmədiyi halda donanım AES iş vaxtı funksiya göstəriciləri cədvəli ilə yönləndirilməlidir, kompilator bunu `HashMap` axtarış dövrüyünə və `<= 128 B` qısa açar çağırma nöqtələrinə daxili sıxıla bilməz.
- Aktiv edildikdə `0..=128 B` crate-alar arasında birbaşa yerli AES əmlləri kimi daxili sıxıla bilər; `std` aktiv olduğu zaman `x86_64` `> 128 B` üçün hələ də iş vaxtı aşkarlaması ilə avtomatik olaraq `AVX + AES`, `AVX2 + VAES` və ya `AVX-512F + VAES`-a yüksəldilir.
- Donanım yaygınlığı: Intel Westmere (2010), AMD Bulldozer (2011) və sonrakı `x86_64`, həmçinin əsas server və desktop/mobil `aarch64` prosessorlarının hamısı donanım AES-ə malikdir.
- Donanım AES-i olmayan mühit: `rustflags` atlandıqda quraşdırılmış skalyar T-cədvəl ehtiyat mexanizmi avtomatik işə düşür, `RISC-V` və `WebAssembly` əlavə konfiqurasiya tələb etmir; saf CPU proqram vektor sürətləndirməsi üçün `cpu` xüsusiyyətini aktivləşdirin və `ihash::cpu` çağırın.

## İnterfeys

### Dəstəsiz defolt interfeys

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; `std` aktiv olduqda `std::io::Read` tətbiq edir
- `IHasher`: `new()`, `finish_u128()`; `core::hash::Hasher` implementasiya edir
- `IBuildHasher`: `new()`, `default()` (`std` altında hər işləmə xəti üçün müstəqil təsadüfi dəstə, `no_std` altında `0` dəstəsinə düşmə)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (`std` aktiv olduqda `hashbrown` əsasında təqdim olunur; `new()` və `with_capacity(cap)` dəstəklənir)

### Açıq toxum modulu

Sərtləşmiş `u64` dəstə ötürüldükdə `ihash::seed` altındakı uyğun funksiyaları çağırın:

- `seed::hash32(data, seed)`、`seed::hash64(data, seed)`、`seed::hash128(data, seed)`、`seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`、`seed::keystream(seed)`（`hash256(&[], seed)`-dən törədilir）
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (sonuncu ikisi `std` tələb edir)

### Təmiz proqram ehtiyatı və C interfeysi

- `ihash::cpu` (`cpu` xüsusiyyəti tələb olunur): kök modulda bütün funksiyaların, `Stream`-in, `IHasher`-in, `IBuildHasher`-in, `HashMap` / `HashSet`-in (`std` tələb olunur, kök modul `HashMapExt` / `HashSetExt`-i ortaq istifadə edir) və `cpu::seed` altmodullarının əksini verir; sərbəst funksiyalar, `Stream`, `IHasher`, `IBuildHasher` və dəstəli kolleksiya qurucuları üçün müəyyən `fearless_simd::Level` parametrli `*_with_level`, `with_level` və `from_root_with_level` giriş nöqtələri təmin edir.
- `ihash::c` (`c` xüsusiyyəti tələb olunur): [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) başlıq faylı ilə uyğun C ABI simvollarını eksport edir (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` və müvafiq `*_seed` girişləri); statik kitabxana qurması üçün `cargo rustc -p ihash --release --features c --crate-type staticlib` icra oluna bilər.

## Xüsusiyyət açarları

- `std` (defolt olaraq aktivdir): `HashMap` / `HashSet`, iş vaxtı təlimat dəstləri yönləndirməsi, `std::io::Read` və hər işləmə xəti üçün təsadüfi hash cədvəl dəstəsini aktivləşdirir. Bağlandıqda `#![no_std]` mühitində işləyir.
- `cpu`: `ihash::cpu` təmiz proqram təminatlı AES + SIMD ehtiyat tətbiqini aktivləşdirir.
- `c`: `ihash::c` stabil C ABI simvollarını ixrac edir.

## Genişləndirilmiş çıxış və ünvanlana bilən axın

### Prefiks eyniliyi və təsadüfi mövqe tapma

Ənənəvi hash yalnız sabit uzunluqlu ədəd qaytarır; daha çox pseudo-təsadüfi bayt lazımdırsa adətən duz əlavə edərək yenidən hesablanmalıdır. `ihash` çıxışı ixtiyarlı uzunluqda bayt axınına genişləndirir:

- Prefiks bit-bite eyni: `hash32`, `hash64`, `hash128`, `hash256` uyğun olaraq `hash_xof` və `Stream` çıxışının ilk 4, 8, 16, 32 baytı ilə bit-bite eynidir; eyni giriş üçün çoxbitli xülasələr bir dəfə kəsilə bilər, yenidən hesablama tələb olunmur.
- Sabit müddətdə mövqe tapma: `Stream::seek(pos)` birbaşa bloq nömrəsi üzrə ixtiyarlı bayt ofsetindəki açar axını hesablayır və ya yerində XOR şifrələmə açmağı icra edir, əvvəlki baytları ardıcıl generasiya etmək tələb olunmur.

### Tətbiq sahələri

- Tək xülasədən çox qrup parametrin törədilməsi: bir hesabla `hash256` hesablan və ya `hash_xof` oxun, Bloom filtri indeksləri, çəki cədvəlləri və ya başlanğıc vektorları üçün bölmələr kəsilir.
- Parçalı axın karışdırma və paralel oxuma: çoxişləmə xətləri eyni 256 bitlik kök düyün `seek`-i öz ofsetlərinə aparıb `xor_keystream`-i paralel icra edir.
- Deterministik yükləmə testi və korpus generasiyası: `Stream` vasitəsilə GB miqyasında təkrarlanabilən pseudo-təsadüfi yükləmə axınla generasiya olunur, bütün yaddanın öncədən bölünməsi tələb olunmur.

`Stream` yüksək sürətli kriptoloji olmayan axın karışdırma səhnələrinə yönəldilib; kriptoloji gizlilik və hücumalara qarşı müqavimət garantisi tələb olunduqda standart kriptoloji dəstlər seçilməlidir.

## Seçim müqayisəsi

Seçim zamanı məhsuldarlıqdan əlavə, çıxış bit eni, platformalararası uyğunluq və strukturun ölçüsü də qiymətləndirilməlidir.

### Çıxış bit eni və axın əsaslı genişlənmə

| Alqoritm | Çıxış bit eni       | Genişlənmiş çıxış | Çıxış axının təsadüfi mövqeyi |
| -------- | ------------------- | -------- | -------------- |
| ihash    | 32 / 64 / 128 / 256 | Dəstəklənir       | Dəstəklənir                   |
| gxhash   | 32 / 64 / 128       | Dəstəklənmir      | Dəstəklənmir                  |
| lanehash | 64 / 128            | Dəstəklənmir      | Dəstəklənmir                  |
| xxh3     | 64 / 128            | Dəstəklənmir      | Dəstəklənmir                  |
| foldhash | 64                  | Dəstəklənmir      | Dəstəklənmir                  |
| ahash    | 64                  | Dəstəklənmir      | Dəstəklənmir                  |
| fxhash   | 32 / 64             | Dəstəklənmir      | Dəstəklənmir                  |

32 / 64 bit yaddaş hash cədvəlləri və parça qalıqları üçün uyğundur; davamlı məzmun ünvanlanması, məzmun parçalama və deduplikasiyası və ya milyardlar miqyasında obyektlər keshi üçün 128 / 256 bit tövsiyə olunur.

`ihash` kompilasiya zamanı sabit ümumiləşdirmə ilə yuxarı yarım bölgə dövlərini kəsəndi, qısa xülasə çağırışları üçün əlavə dövr xərcləməsi sıfırdır.

### Platformalararası uyğunluq və işləmə mühiti

| Alqoritm | Platformalararası uyğunluq                  | Donanım AES fallbackı | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash    | Donanım / proqram tətbiqi / skalyar         | Dəstəklənir           | Dəstəklənir  |
| gxhash   | Eyni ana versiya donanımları arasında uyğun | Tərcümə uğursuz       | Dəstəklənir  |
| lanehash | Platformalararası uyğun                     | Dəstəklənir           | Dəstəklənir  |
| xxh3     | Platformalararası uyğun                     | Dəstəklənir           | Dəstəklənir  |
| foldhash | Zəmanət verilmir                            | Dəstəklənir           | Dəstəklənir  |
| ahash    | Zəmanət verilmir                            | Dəstəklənir           | Dəstəklənir  |
| fxhash   | Zəmanət verilmir                            | Dəstəklənir           | Dəstəklənir  |

`foldhash`, `ahash` və `fxhash` tək proses yaddaş hash cədvəlləri üçün nəzərdə tutulub, arxivlər arası xülasə eyniliyi zəmanət vermir; davamlı indeks təxirüağaclandırması və platformalararası kesh parçaları platformalararası bit-bite eynilik tələb edir.

### Vəziyyət həcmi və hash cədvəli xərci

Aşağıda hər kitabxananın axın hasher və cədvəl toxum vəziyyəti 64 bitlik hədəf üçün strukturların ölçüsü (vahid: bayt; `ahash` proqram ehtiyatında axın vəziyyəti 32 bayt, `x86_64` donanım AES aktiv olduqda 48 bayt; `xxh3` öz toxum/açar istifadə olduqda konstruktör və axın vəziyyəti müvafiq olaraq 216 və 576 baytə çatır):

| Alqoritm | Axın vəziyyəti | Cədvəl toxumu vəziyyəti |
| -------- | -------: | ---------: |
| ihash    |              8 |                       8 |
| gxhash   |             16 |                      16 |
| lanehash |             48 |                      24 |
| xxh3     |            384 |                       0 |
| foldhash |             48 |                       8 |
| ahash    |             32 |                      32 |
| fxhash   |              8 |                       0 |
| std      |             72 |                      16 |

`IBuildHasher` və `IHasher` hər biri yalnız 8 bayt tutur; böyük sayda kiçik cədvəllərin idarə edilməsində metadata yaddaş tutumu daha azağdır və istilik yolu birbaşa tək 64 bitlik ümumi rejistrə saxlana bilər.

${ ./bench/quality.md }

## Dizayn prinsipləri

`ihash` [gxhash](https://docs.rs/gxhash) tək əmr AES dövr funksiyası yayılması, [lanehash](https://crates.io/crates/lanehash) çoxyollu paralel zolaqlar və [foldhash](https://docs.rs/foldhash) tək rejistər vəziyyət qatlanmasını birləşdirir, hər 16 bayt girişin ən azı bir AES vəziyyət çevirməsindən keçməsini təmin edir.

Kompilasiya zamanı sabit ana dəstə `SplitMix64` vasitəsilə bütün dövr sabitləri və 16 yol başlanğıc açarları generasiya olunub 64 bayt uyğunlaşdırılmış oxuma-yanlı sabit cədvəl `TBL`-də birləşdirilir; dəstəsiz tez yol üçün `TBL`-də `sv0 = F(fin_li[6])` və öncə XOR edilmiş açarlar `lane_sv0_li[i] = lane_li[i] ^ sv0` açılmış şəkildə saxlanılır, hər çağırışda dəstə açılmasını aradan qaldırır.

Aşağıda `F(x) = MixColumns(ShiftRows(SubBytes(x)))` tam açarsız AES dövrünü, `FL(x) = ShiftRows(SubBytes(x))` sütun qarışdırmasız son AES dövrünü, `+` iki 64 bitlik kanalın çevirmə vektor toplusu `u64x2::wrapping_add`-ı, dörd sütun yayılması uzunluq açarını `lk = [len32; 4]` kimi ifadə edir (`> 2048 B` olduqda yuxarı 32 bit `(len as u32) ^ ((len >> 32) as u32)` kimi qatlanır).

### Dərəcəli udulma

| Uzunluq dərəcəsi | Paralel yol sayı | Udum və qarışdırma quruluşu                                                                                                                                                                                                                                                                                                                                                  |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`       |                1 | `16 B` bütün bloq kimi yüklə, `8..=15 B` başa və sona iki 8B, `4..=7 B` başa və sona iki 4B, `1..=3 B` nümunə `[0, len >> 1, len - 1]`, `0 B` sıfır vektor; toxum mövcuddursa əvvələn `sv = F([seed, seed] ^ c)` genişləndir, `u = F(F(b ^ sv) ^ lk)` hesabla, sonra irəli axınla `lo = F(u) + u` çıxır                                                                      |
| `17..=32 B`      |                2 | İki yol paralel baş və son 16B udaraq `a = F(b0 ^ k0)` və `c = F(b1 ^ k1)` alır, 0-cı yol əvvələn `lk` ilə qatışdırılıb bir `F` dövründən sonra 1-ci yol ilə birləşdirilir: `u = F(F(a ^ lk) ^ c)`, irəli axınla `lo = F(u) + u` çıxır                                                                                                                                       |
| `33..=64 B`      |                4 | Dörd yol paralel baş və sondan müvafiq 32B udaraq (`[ptr, ptr+16, end-32, end-16]`) `l_i = F(b_i ^ key_i)` alır, 4-yollu asimmetrik tamamlamaçıya daxil olur                                                                                                                                                                                                                 |
| `65..=128 B`     |                4 | Birinci dövr dörd yol ilk 64B `head[0..4]` udum, ikinci dövr `i`-ci yol simmetrik yuva `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) giriş kimi bir `F` dövrü udum, sıfır əlavə AES dövrü seyrək açar və üst-üstə düşən bayt fərqinin neytrallaşmasını aradan qaldırır                                                                                                     |
| `129..=512 B`    |                4 | `129..=192 B` 3 zolaq sürətli yoluna keçir; qalan 64B zolaqlarla növbəli düz ardıcıllıq və yarım enli yuva dəyişimi `i ^ 2` udum, son segment `end - 128` və `end - 64` emalından sonra birləşdirilir                                                                                                                                                                        |
| `513..=2048 B`   |                8 | 128B addımla, 64B növbəli yarım qrup udum, son segment `end - 128`-də 32B yuva dəyişimi `i ^ 2`, `p_i = F(A_i) ^ A_{i+4}` (`A_i` hər yolun udumdan sonrakı vəziyyətidir) əsasən 4 yola birləşdirilir                                                                                                                                                                         |
| `> 2048 B`       |               16 | 256B zolaqlarla növbəli qruplararası (`lo`/`hi` yarım qrupların dəyişdirilməsi) və düz ardıcıllıq udum, həmişə artan ünvan ardıcıllığı ilə oxunur; `x86` / `x86_64` `> 32 KiB`-də 768..1152 B əvvəlcədən L1 keş prefetch edir; son segment `end - 256` qrup dəyişimi udumundan sonra iki səviyyəli qatlama (`m_i = F(A_i) ^ A_{i+8}`, sonra `p_i = F(m_i) ^ m_{i+4}`) 4 yola |

### Assimmetrik final və yuxarı yarım törədilməsi

4 yol vəziyyəti `[l0, l1, l2, l3]` assimmetrik finalizatora daxil olub eynidüşkən sütun xətti elementlərin aradan qaldırılması və kəsilmə fərqləndiricisi qarşısını alır:

1. Kanal 0 sütun qarışdırmasız son dövr icra edib 2-ci kanalla XOR edir: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` tək `aese` `aesmc`-ni aradan qaldırır, `x86` tək `aesenclast`).
2. Kanal 1 bir `F` dövründən keçib 3-cü kanalla 64 bitlik vektor toplusu edib bayt-bayt aşağı-yuxarı yarım bölgələrini qarışdırır: `q1 = zip_u8(F(l1) + l3)`, sütun hizalanmasını və XOR qarşısını dağıdırır.
3. İki qol birləşdirilib aritmetik Davies-Meyer irəliləməsi ilə aşağı 128 bit çıxılır: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

256 bitlik yuxarı yarım `hi` kompilasiya zamanı sabit ümumiləşdirmə `const HI: bool` ilə ehtiyac üzrə aktivləşdirilir (`hash32` / `hash64` / `hash128` kompilasiya zamanı sıfır xərclə kəsilir), `lo`, qarışdırılmış vəziyyət `mix` (4 yol finalda `q1`, `0..=16 B`-də `sv`, `17..=32 B`-də 1-ci yol çıxışı `c`), uzunluq açarı `lk` və final sabitləri 3 ardıcıl AES dövrü ilə törədilir: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Genişlənmiş çıxış və axın şifrəsi

`hash_xof` və `Stream` `hash256` çıxışının 32 baytını kök düyün `root` kimi istifadə edir:

- Ofset `0..32` birbaşa `root` uyğun kəsiyini kopyalayır və ya XOR edir, beləliklə `hash32` / `hash64` / `hash128` / `hash256` ilə bit-bite prefiks eyniliyi təmin olunur.
- 32-ci baytdan etibarən 16 bayt bloklarla 3 tur sadələşdirilmiş AES-CTR işlədilir: blok nömrəsi `blk = (pos - 32) / 16` sayğacı `(blk, blk.wrapping_mul(M_CTR))` qurur, `root` və axın sabitlərindən 3 tur açarı törədilir: `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, 2 tur `F` və 1 tur `FL`-dan sonra bitir və `rk0`-ı XOR-layaraq çıxış verir.
- Aparat yolu 8 yollu 128 bit (`aarch64` NEON / `x86_64` AES-NI), 4 yollu 128 bit (32 bit `x86`) və ya 4 yollu geniş vektor (`VAES256` hər dəfə 8 blok, `VAES512` hər dəfə 16 blok) paralel hesablamadan istifadə edir və istənilən öynəmə sıçrayışına birbaşa dəstək göstərir.

### Donanım uyğunlaşma və proqram ehtiyatı

- İki mənali AES birləşməsi: kompilasiya zamanı `AesMode` `PreXor` (`aarch64` native `aese + aesmc` makro birləşməsi və skalyar T-cədvəl) və `PostXor` (`x86` / `x86_64` native `aesenc` / `aesenclast`) XOR birləşmə ardıcıllığını fərqləndirir, istilik dövrü əlavə XOR əmri əlavə etmir.
- Statik daxili sıxılma və iş vaxtı yönləndirmə: `std` altında ehtiyac üzrə `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` və ya skalyar T-cədvələ yönləndirilir; `x86` / `x86_64` kompilasiya zamanı `+aes,+sse2` aktiv edildikdə, `0..=128 B` birbaşa daxili sıxılır, `> 128 B` hələ də iş vaxtı aşkarlaması ilə daha geniş backend-a avtomatik yüksəldilir.
- Saf proqram vektorları ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` 64 bayt düzülüşlü 4×1 KiB skalyar T-table ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) istifadə edir; `129..=2048 B` 4 / 8 yollu zolaq bloklamaya keçir; `> 2048 B` qeydiyyat yadranmasının aradan qaldırılması üçün hər partiyada 32 qruplu cüt zolaqla 4 qrup 64B vəziyyət dilimləri üzərində 16 yollu vəziyyəti yerindəcə fırladaraq irəlilədirilir; `>= 64 B` axın çıxışı 4 blok paralel 3 tur SIMD CTR-ə əsaslanır; [fearless_simd](https://docs.rs/fearless_simd) əsasında platforma şərtli kompilasiyasız paylanma, geniş bayt axtarış arxa tərəfləri (NEON `TBL4`, AVX-512, WASM) tam cədvəl S-box istifadə edir, AVX2 / SSE4.2 `GF((2^4)^2)` mürəkkəb sahə qüllə axtarışına əsaslanır, donanış bayt qarışdırması olmadıqda avtomatən skalyar T-table-ə geriyaya düşür, nəticələr bit-bit eynidir.

### Hash cədvəl vəziyyəti və dəstə izolyasiyası

`IHasher` axın vəziyyətini tək 8 baytlıq `u64`-a sıxır: sabit uzunluq tam ədədlər və `0..=64 B` kəsik yazılması 64×64->128 bit qatlanma vuruşması tez yolundan keçir, `> 64 B` kəsik yazılması əsas AES 64 bit yoluna düşür (128 bitlik çıxış `finish_u128` vəziyyətə yenidən qatlanma vuruşması edib yuxarı 64 biti törədir).

`std` aktiv olduqda `IBuildHasher::default()` ülək-yerli `RandomState` ilə başlanğıc verilmiş toxum yuvalarından qülfəsiz qızıl nisbət addımı icra edir və hər cədvəl üçün müstəqil toxumun çıxarılması məqsədilə qatlam tətbiq edir; 8 bayt vəziyyət həcmi qorunurarkən çarələrarası / cədvəllərarası heş hücumlarına qarşı müqavimət göstərilir (kontrol testlər [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs) səhifəsindədir).

${ ./bench/detail.md }

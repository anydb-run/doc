# ihash

AES tur fonksiyonlarına dayalı, platformlar arası şifreleme dışı hash kütüphanesi; genişletilmiş çıktı ve adreslenebilir akış şifresi destekler.

6 `x86_64` ve `aarch64` ana makinede yapılan ölçüm testlerinde, tam uzunluklu dilim geçirgenliği 16 test edilen algoritma arasında ilk sırada yer almış, `HashMap` kalite testlerinden geçen algoritmalar arasında ilk sırada olmuş ve 32 / 64 / 128 / 256 bit tümü sıfır hata ile [smhasher3](https://crates.io/crates/smhasher3) 20 istatistiksel kalite test setini başarıyla geçmiştir (kriptografik olmayan kullanım; kriptografik çarpışma direnci garantisi sağlanmaz).

Genel amaçlı şifrelemesiz hash fonksiyonları genellikle iki tür mühendislik ödünleşimiyle karşı karşıya kalır:

- Yalnızca özet tablosu hızını hedefleyen uygulamalar, farklı mimarilerde sonuç tutarlılığı garantisi vermez.
- Yalnızca donanım talimat setine yönelik uygulamalar, WebAssembly veya AES uzantısı olmayan ortamlarda derlenemez.

`ihash`, 32 / 64 / 128 / 256 bitlik önek tutarlı özetleri, rastgele uzunlukta akışkan anahtar akışı ve 8 baytlık hash tablosu durumu sunar.

Çıktılar `x86_64`, `x86`, `aarch64`, dahili skaler T-table yedeklemesi ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) ve saf CPU yazılım vektörü ([fearless_simd](https://docs.rs/fearless_simd)) arasında bit düzeyinde eşittir; `#![no_std]` ve C ABI dışa aktarımını destekler.

${ ./bench/overview.md }

## Kullanım

Tam örnek kod [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs) dosyasında yer alır; çalıştırma komutu:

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

  // Tohumsuz varsayılan API (x86_64, aarch64 ve saf CPU genelinde belirlenimci ve bit düzeyinde tam).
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

  // Konumlanabilir akış şifresi (varsayılan tohumsuz anahtar veya tohumlu anahtar akışı).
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

### Derleme Yapılandırması

Proje veya çalışma alanı kök dizinindeki `.cargo/config.toml` dosyasında donanım AES ve temel SIMD özelliklerinin etkinleştirilmesi önerilir:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Neden etkinleştirilmeli?

- Rust varsayılan olarak yalnızca en düşük ortak komut taban çizgisine göre derlenir; `+aes` etkinleştirilmediğinde donanımsal AES, çalışma zamanı işlev işaretçisi tablosu üzerinden dağıtılmalıdır ve derleyici bunu `HashMap` sondalama döngüsüne ile `<= 128 B` kısa anahtar çağrı noktalarına satır içi yapamaz.
- Etkinleştirildikten sonra `0..=128 B`, crate'ler arasında doğrudan yerel AES komutlarına satır içi yapılabilir; `std` etkin olduğunda `x86_64`, `> 128 B` için yine de çalışma zamanı algılamasıyla otomatik olarak `AVX + AES`, `AVX2 + VAES` veya `AVX-512F + VAES`'e yükseltir.
- Donanım yaygınlığı: Intel Westmere (2010), AMD Bulldozer (2011) ve sonrası `x86_64`, ile ana akım sunucu ve masaüstü/mobil `aarch64` işlemcileri, donanım AES ile birlikte gelir.
- Donanımsal AES olmayan ortamlar: `rustflags` atlandığında otomatik olarak yerleşik skaler T-table yedek yoluna geçilir; `RISC-V` ve `WebAssembly` için ek yapılandırma gerekmez. Saf CPU yazılım vektörü hızlandırması gerekiyorsa `cpu` özelliğini etkinleştirip `ihash::cpu` çağrılabilir.

## Arayüz

### Tohumsuz Varsayılan Arayüz

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; `std` etkinleştirildiğinde `std::io::Read` uygular.
- `IHasher`: `new()`, `finish_u128()`; `core::hash::Hasher` uygulaması
- `IBuildHasher`: `new()`, `default()` (`std` altında her iş parçacığı için rastgele bağımsız tohum, `no_std` altında `0` tohumuna geri düşer)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt` ve `HashSetExt` (`std` etkinleştirildiğinde `hashbrown` tabanlı olarak sunulur; `new()` ve `with_capacity(cap)` desteklenir)

### Açık tohum modülü

Sabit `u64` tohumu geçirirken `ihash::seed` altındaki ilgili işlevleri çağırın:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (`hash256(&[], seed)` tarafından türetilir)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (son ikisi `std` gerektirir)

### Saf yazılım yedeği ve C arayüzü

- `ihash::cpu` (`cpu` özelliği gerekir): Kök modülün tüm işlevlerini, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (`std` gerekir; kök modülün `HashMapExt` / `HashSetExt`'ini paylaşır) ile `cpu::seed` alt modülünü yansıtır ve serbest işlevler, `Stream`, `IHasher`, `IBuildHasher` ile tohumlu koleksiyon oluşturucuları için belirli `fearless_simd::Level` belirten `*_with_level`, `with_level` ve `from_root_with_level` giriş noktaları sağlar.
- `ihash::c` (`c` özelliği gereklidir): [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) başlık dosyasıyla uyumlu C ABI sembollerini dışa aktarır (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` ve bunlara karşılık gelen `*_seed` giriş noktaları); statik kütüphane oluşturmak için `cargo rustc -p ihash --release --features c --crate-type staticlib` çalıştırılabilir.

## Özellik bayrakları

- `std` (varsayılan olarak açıktır): `HashMap` / `HashSet`, çalışma zamanı komut seti dağıtımı, `std::io::Read` ve iş parçacığı başına rastgele hash tablosu tohumunu etkinleştirir. Kapatıldığında `#![no_std]` ortamına geçilir.
- `cpu`: `ihash::cpu` saf yazılım AES + SIMD yedek uygulamasını etkinleştirir
- `c`: `ihash::c` kararlı C ABI sembollerini dışa aktarır

## Genişletilmiş çıktı ve adreslenebilir akış

### Önek Tutarlılığı ve Rastgele Konumlama

Geleneksel hash yalnızca sabit uzunlukta tamsayı döndürür; daha fazla sözde rastgele bayt gerektiğinde genellikle tuz ekleyerek yeniden hesaplanması gerekir. `ihash`, çıktıyı rastgele uzunlukta bir bayt akışına genişletir:

- Bit düzeyinde eşit önekler: `hash32`, `hash64`, `hash128`, `hash256`, `hash_xof` ve `Stream` çıktısının sırasıyla ilk 4, 8, 16, 32 baytıyla bit düzeyinde eşittir; aynı girdinin farklı genişlikteki özetleri tek seferde alınabilir, yeniden hesaplamaya gerek yoktur.
- Sabit zamanda konumlama: `Stream::seek(pos)`, herhangi bir bayt ofsetinin anahtar akışını doğrudan blok numarasına göre hesaplar veya yerinde XOR ile şifre çözer; önceki baytları sırayla üretmeye gerek yoktur.

### Uygun Kullanım Senaryoları

- Tek özetten birden fazla parametre seti türetme: `hash256`'ı bir kez hesaplayarak veya `hash_xof`'u okuyarak, Bloom filtresi için birden fazla indeks seti, ağırlık tablosu veya başlatma vektörü elde edilebilir.
- Parçalı akış karıştırma ve eşzamanlı okuma: Birden fazla iş parçacığı aynı 256 bitlik kök düğümü üzerinde `seek` ile kendi ofsetlerine gidip paralel olarak `xor_keystream` çalıştırır.
- Belirleyici stres testi ve derlem üretimi: `Stream` aracılığıyla GB düzeyinde yeniden üretilebilir sözde rastgele yük akış halinde üretilir; büyük bellek ön tahsisi gerekmez.

`Stream`, yüksek hızlı şifreleme dışı akış karıştırma senaryolarına yöneliktir; kriptografik gizlilik ve saldırı direnci garantisi gerektiğinde standart kriptografi paketleri tercih edilmelidir.

## Seçim Karşılaştırması

Seçim yaparken verim (throughput) dışında; çıkış bit genişliği, platformlar arası tutarlılık ve yapı boyutu da değerlendirilmelidir.

### Çıktı bit genişliği ve akışlı genişletme

| Algoritma | Çıkış Bit Genişliği | Genişletilmiş Çıkış | Çıkış Akışı Rastgele Konumlandırma |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256 | Desteklenir         | Desteklenir                        |
| gxhash    | 32 / 64 / 128       | Desteklenmez        | Desteklenmez                       |
| lanehash  | 64 / 128            | Desteklenmez        | Desteklenmez                       |
| xxh3      | 64 / 128            | Desteklenmez        | Desteklenmez                       |
| foldhash  | 64                  | Desteklenmez        | Desteklenmez                       |
| ahash     | 64                  | Desteklenmez        | Desteklenmez                       |
| fxhash    | 32 / 64             | Desteklenmez        | Desteklenmez                       |

32 / 64 bit, bellek içi hash tabloları ve parçalama modüler işlemleri için uygundur; kalıcı içerik adresleme, içerik parçalama tekilleştirme veya milyar düzeyinde nesne önbelleği için 128 / 256 bit seçilmesi önerilir.

`ihash`, derleme zamanı sabit generics ile yüksek yarım bölge tur budaması yapar; kısa özet çağrılarında ek tur maliyeti sıfırdır.

### Platformlar arası tutarlılık ve çalışma ortamı

| Algoritma | Platformlar Arası Tutarlı                | Donanım AES Yedeği Yok | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Donanım / Yazılım / Skaler               | Desteklenir            | Desteklenir  |
| gxhash    | Aynı Ana Sürüm Donanımı Arasında Tutarlı | Derleme Hatası         | Desteklenir  |
| lanehash  | Platformlar Arası Tutarlı                | Desteklenir            | Desteklenir  |
| xxh3      | Platformlar Arası Tutarlı                | Desteklenir            | Desteklenir  |
| foldhash  | Garanti Edilmez                          | Desteklenir            | Desteklenir  |
| ahash     | Garanti Edilmez                          | Desteklenir            | Desteklenir  |
| fxhash    | Garanti Edilmez                          | Desteklenir            | Desteklenir  |

`foldhash`, `ahash` ve `fxhash` tek süreçli bellek hash tablolarına yöneliktir ve mimariler arası özet eşitliğini garanti etmez; kalıcı indeks doğrulama ve uçlar arası önbellek parçalama, platformlar arası bit düzeyinde tutarlılık gerektirir.

### Durum boyutu ve hash tablosu maliyeti

Aşağıda her kütüphenin akış hashlayıcısı ile tablo tohum durumunun 64 bit hedefteki yapı boyutları yer alır (birim: bayt; `ahash` yumuşak geri dönüşte akış durumu 32 bayt, `x86_64` donanım AES etkinleştirildiğinde 48 bayttır; `xxh3` özel tohum/anahtar kullanıldığında kurucu ile akış durumu sırasıyla 216 ve 576 bayta yükselir):

| Algoritma | Akış Durumu | Tablo Tohum Durumu |
| -------- | -------: | ---------: |
| ihash     |           8 |                  8 |
| gxhash    |          16 |                 16 |
| lanehash  |          48 |                 24 |
| xxh3      |         384 |                  0 |
| foldhash  |          48 |                  8 |
| ahash     |          32 |                 32 |
| fxhash    |           8 |                  0 |
| std       |          72 |                 16 |

`IBuildHasher` ve `IHasher` her biri yalnızca 8 bayt kaplar; çok sayıda küçük tablo yönetilirken meta veri bellek kullanımı daha düşüktür ve sıcak yol doğrudan tek bir 64 bitlik genel amaçlı yazmaçta tutulabilir.

${ ./bench/quality.md }

## Tasarım İlkeleri

`ihash`, [gxhash](https://docs.rs/gxhash)'in tek komutlu AES tur fonksiyonu difüzyonunu, [lanehash](https://crates.io/crates/lanehash)'in çok yollu paralel şerit yapısını ve [foldhash](https://docs.rs/foldhash)'in tek yazmaçlı durum katlamasını birleştirir; her 16 baytlık girdinin en az bir AES durum dönüşümünden geçmesini garanti eder.

Derleme zamanında, sabit ana tohumdan `SplitMix64` ile tüm tur sabitleri ile 16 yollu başlangıç anahtarı üretilir ve 64 bayt hizalı salt okunur sabit tablo `TBL`'e paketlenir; tohumsuz hızlı yol için `TBL`, `sv0 = F(fin_li[6])` ile ön XOR anahtarı `lane_sv0_li[i] = lane_li[i] ^ sv0`'i önceden genişletmiş olup her çağrıda tohum genişletme maliyeti ortadan kalkar.

Aşağıda `F(x) = MixColumns(ShiftRows(SubBytes(x)))` anahtarsız tam AES turunu, `FL(x) = ShiftRows(SubBytes(x))` ise sütun karışımı atlanmış son AES turunu ifade eder; `+`, iki 64 bitlik kanalın sarmalama vektör toplamı `u64x2::wrapping_add`'i belirtir; dört sütuna yayınlanan uzunluk anahtarı `lk = [len32; 4]` olarak gösterilir (`> 2048 B` olduğunda yüksek 32 bit `(len as u32) ^ ((len >> 32) as u32)` biçiminde katlanır).

### Kademeli Emme

| Uzunluk Kademesi | Paralel Kanallar | Soğurma ve Karıştırma Yapısı                                                                                                                                                                                                                                                                                                                             |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`       |                1 | `16 B` tam blok yükleme, `8..=15 B` baş/son çift 8B, `4..=7 B` baş/son çift 4B, `1..=3 B` `[0, len >> 1, len - 1]` örneklemesi, `0 B` sıfır vektörü; tohum varsa önce `sv = F([seed, seed] ^ c)` açılır, `u = F(F(b ^ sv) ^ lk)` hesaplanır, ardından geri besleme çıktısı `lo = F(u) + u`                                                               |
| `17..=32 B`      |                2 | İki kanallı paralel soğurma baş/son 16B'yi alarak `a = F(b0 ^ k0)` ve `c = F(b1 ^ k1)` elde eder, 0. kanal önce `lk`'yı karıştırıp bir `F` turundan geçirdikten sonra 1. kanalla birleştirir: `u = F(F(a ^ lk) ^ c)`, geri besleme çıktısı `lo = F(u) + u`                                                                                               |
| `33..=64 B`      |                4 | Dört kanallı paralel soğurma baş/son 32B'yi alır (`[ptr, ptr+16, end-32, end-16]`) ve `l_i = F(b_i ^ key_i)` elde eder, 4 kanallı asimetrik sonlandırıcıya girer                                                                                                                                                                                         |
| `65..=128 B`     |                4 | İlk tur dört kanallı soğurma ilk 64B `head[0..4]`'ü alır, ikinci tur `i` kanalı simetrik yuva `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) girişini bir `F` turu soğurur, ek AES turu olmaksızın seyrek anahtar ve üst üste binen bayt farkı sıfırlama                                                                                                |
| `129..=512 B`    |                4 | `129..=192 B` 3 şerit hızlı yol kullanır; gerisi 64B şeritler halinde sıralı ve yarım genişlik yuva takası `i ^ 2` ile soğurur, son bölüm `end - 128` ve `end - 64` işlendikten sonra birleştirilir                                                                                                                                                      |
| `513..=2048 B`   |                8 | 128B adım, 64B çapraz yarım grup soğurma; son bölüm `end - 128`'de 32B yuva takası `i ^ 2`, `p_i = F(A_i) ^ A_{i+4}` (`A_i` her kanalın soğurma sonrası durumu) ile 4 kanala birleştirilir                                                                                                                                                               |
| `> 2048 B`       |               16 | 256B şeritler halinde çapraz grup (`lo`/`hi` yarım grup takası) ile sıralı soğurma ve her zaman artan adres sırasıyla okuma; `x86` / `x86_64` `> 32 KiB`'de 768..1152 B L1 önbellek önceden yükleme; son bölüm `end - 256` grup takası soğurması sonrası iki kademeli katlama (`m_i = F(A_i) ^ A_{i+8}`, ardından `p_i = F(m_i) ^ m_{i+4}`) ile 4 kanala |

### Asimetrik Sonlandırma ve Yüksek Yarım Türetme

4 yollu durum `[l0, l1, l2, l3]`, izomorfik sütun lineer eliminasyonu ile kırpma ayırt edicilerini ortadan kaldırmak için asimetrik sonlandırıcıya girer:

1. kanal, sütun karışımı olmayan son turu gerçekleştirip 2. kanal ile XOR'lanır: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64`'te tek `aese` komutu `aesmc`'yi ortadan kaldırır, `x86`'da tek `aesenclast` komutu).
2. kanal bir `F` turundan sonra 3. kanal ile 64 bit vektör toplamı yapar ve bayt bazında yüksek-düşük yarım bölgeleri serpiştirir: `q1 = zip_u8(F(l1) + l3)`; sütun hizalaması ve XOR iptali dağıtılır.
3. İki dal birleştirilip aritmetik Davies-Meyer ileri beslemesiyle düşük 128 bit çıktısı üretilir: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

256 bit yüksek yarım bölge `hi`, derleme zamanı sabit generic `const HI: bool` ile ihtiyaç halinde açılır (`hash32` / `hash64` / `hash128` için derleme zamanında sıfır maliyetli budama); `lo`, karışım durumu `mix` (4 yollu sonlandırmada `q1`, `0..=16 B` için `sv`, `17..=32 B` için 1. yol çıktısı `c`), uzunluk anahtarı `lk` ile sonlandırma sabitleri üzerinden 3 ardışık AES turuyla türetilir: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Genişletilmiş Çıktı ve Akış Şifresi

`hash_xof` ve `Stream`, `hash256` çıktısının 32 baytını kök düğüm `root` olarak alır:

- `0..32` ofsetinde, `root`'un ilgili dilimi doğrudan kopyalanır veya XOR'lanır; böylece `hash32` / `hash64` / `hash128` / `hash256` ile bit düzeyinde önek tutarlılığı garanti edilir.
- bayttan itibaren 16 baytlık bloklarla 3 tur basitleştirilmiş AES-CTR çalıştırılır: blok numarası `blk = (pos - 32) / 16` ile sayaç `(blk, blk.wrapping_mul(M_CTR))` oluşturulur, `root` ve akış sabitlerinden 3 grup tur anahtarı `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY` türetilir; 2 tur `F` ve 1 tur `FL` uygulandıktan sonra sonlandırma XOR'u `rk0` çıktısı alınır.
- Donanım yolu 8 yollu 128 bit (`aarch64` NEON / `x86_64` AES-NI), 4 yollu 128 bit (32 bit `x86`) veya 4 yollu geniş vektör (`VAES256` her iterasyonda 8 blok, `VAES512` her iterasyonda 16 blok) paralel hesaplamayı kullanır; keyfi ofset sıçramasını doğrudan destekler.

### Donanım Uyumu ve Yazılım Yedeği

- Çift anlamlı AES birleştirme: Derleme zamanında `AesMode` ile `PreXor` (`aarch64` yerel `aese + aesmc` makro birleştirme ve skaler T-table) ile `PostXor` (`x86` / `x86_64` yerel `aesenc` / `aesenclast`) XOR birleştirme sırası ayrıştırılır; sıcak döngüye ek XOR komutu eklenmez.
- Statik satır içi yapma ve çalışma zamanı dağıtımı: `std` altında ihtiyaca göre `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` veya skaler T-table'e dağıtılır; `x86` / `x86_64` için derleme zamanında `+aes,+sse2` açıldığında `0..=128 B` doğrudan satır içine alınır, `> 128 B` ise yine çalışma zamanı algılamasıyla otomatik olarak daha geniş arka uca yükseltilir.
- Saf yazılım vektörü ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` için 64 bayt hizalı 4×1 KiB skaler T-table kullanılır ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` için 4/8 yollu şeritli parçalama uygulanır; `> 2048 B` için her 32 gruplu çift şerit, 4 adet 64B durum dilimini yerinde döndürerek 16 yollu durumu ilerletir ve yazmacı taşmasını önler; `>= 64 B` akış çıktısı 4 bloğun paralel 3 tur SIMD CTR kullanır; [fearless_simd](https://docs.rs/fearless_simd) tabanlı, platform koşullarına göre derleme zamanı yönlendirmesi yapılır: geniş baytlı tablo bakımı arka uçları (NEON `TBL4`, AVX-512, WASM) tam tablo S-box kullanır; AVX2 / SSE4.2 `GF((2^4)^2)` bileşik alan kule tabanlı tablo bakımı kullanır; donanımsal bayt karıştırma yoksa otomatik olarak skaler T-table'e geri dönülür ve sonuçlar bit düzeyinde tutarlıdır.

### Hash Tablosu Durumu ve Tohum İzolasyonu

`IHasher`, akış durumunu tek bir 8 baytlık `u64`'e sıkıştırır: Sabit uzunluklu tamsayı ve `0..=64 B` dilim yazma işlemleri 64×64->128 bit katlama çarpımı hızlı yolunu izler; `> 64 B` dilim yazma işlemleri ana AES 64 bitlik yoluna geri düşer (128 bitlik çıktı `finish_u128`, durum üzerinde bir katlama çarpımı daha yaparak yüksek 64 biti üretir).

`std` etkinleştirildiğinde `IBuildHasher::default()`, iş parçacığına özel `RandomState` ile başlatılan tohum yuvalarından kilit gerektirmeyen altın oran adımlaması gerçekleştirir ve her tabloya özgü bağımsız tohumlar türetir; bu sayede 8 baytlık durum boyutunu korurken anahtarlar ve tablolar arası hash selini engeller (karşılaştırmalı test için [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs) dosyasına bakın).

${ ./bench/detail.md }

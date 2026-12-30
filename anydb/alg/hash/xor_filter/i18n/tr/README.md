# xor_filter

Statik Binary Fuse filtresi, LSM'nin SST bölüm filtreleme katmanı için kullanılır.

Yazma sırasında anahtarlar `u64` olarak hashlenerek tablo oluşturulur; okuma işlemi yalnızca "kesinlikle yok" veya "muhtemelen var" sonucu döndürür, yanlış yokluk (false negative) yoktur. 8 bit parmak izi ile 1 milyon anahtarda yaklaşık 9 bits/key, yalan positif oranı yaklaşık 0.4%, her sorumama ise üç bellek erişimi gerçekleştirir.

`std`'ye dayanmaz, yalnızca `alloc` kullanılır. Filtre kendi kendisini tanımlayan (self-describing) değildir: tanımlayıcı, anahtar sayısı ve parmak izi dizisi tüm içeriktir; magic number, başlık, byte sırası ve kontrol toplamı dış SST sayfa yuvasının sorumluluğundadır. Okuma tarafı, filtrenin tamamı çözülmeden, önbellekten alınan bloktaki parmak izi doğrudan ödün olarak alınabilir.

## Performans

1 milyon anahtar, 100 bin sorumama, Apple M2 Max, release oluşturma. Hız tablosu throughput olarak gösterilir, birim saniyede milyonlarca işlemdir, ne kadar yüksekse o kadar iyidir; bellek tablosu ise yine ne kadar düşükse o kadar iyidir. Ön-hash yolu üst katman tarafından zaten hesaplanmış `u64` değerini alırken, ihash anahtarı yolu doğrudan orijinal anahtardan hashleme ile başlar.

<!-- BENCH:BEGIN -->

![Performans karşılaştırması](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Uygulama | Oluşturma M anahtar/s | Bullan M sorumama/s | Bulamama M sorumama/s |
| --- | ---: | ---: | ---: |
| xor_filter (ön hash) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash anahtarı) | 27.12 | 474.63 | 474.41 |
| xor_filter (önbellek görünümü) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Uygulama | bits/key | Yalan positif oranı | Bellek |
| --- | ---: | ---: | ---: |
| xor_filter (ön hash) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Platformlar arası vektör hızlandırma karşılaştırması

Apple M2 Max üzerinde `cargo +nightly bench -p xor_filter --bench simd` komutuyla yapılan gerçek ölçüm (262144 anahtar, 100.000 sorgu; tüm vektör ve skaler yolların sonuçları tamamen aynıdır):

- `FastLocalBloom` isabet: skaler 197,35 M sorgu/s, vektör 368,69 M sorgu/s, toplu 405,07 M sorgu/s
- `FastLocalBloom` isabetsiz: skaler 72,76 M sorgu/s, vektör 379,43 M sorgu/s, toplu 429,46 M sorgu/s
- `Ribbon` 7 bit isabet: skaler 22,09 M sorgu/s, vektör 93,79 M sorgu/s, toplu 110,89 M sorgu/s
- `Ribbon` 7 bit isabetsiz: skaler 22,57 M sorgu/s, vektör 93,92 M sorgu/s, toplu 112,53 M sorgu/s
- `Ribbon` 8 bit isabet: skaler 26,56 M sorgu/s, vektör 175,78 M sorgu/s, toplu 247,82 M sorgu/s
- `Ribbon` 8 bit isabetsiz: skaler 26,70 M sorgu/s, vektör 175,50 M sorgu/s, toplu 253,93 M sorgu/s
- `Bf8` toplu sondaj: isabet 1046,87 M sorgu/s, isabetsiz 982,24 M sorgu/s

“Ön-hash”, girdinin zaten `ihash::hash64` tarafından üretilmiş `u64` olduğu anlamına gelir; filtre yalnızca bir kez seed'e göre yer değiştirme (bit rotation) yapar ve tam hashlemeyi tekrarlamaz. `xorf` ve `xorfilter-rs` ile karşılaştırma yaparken bu satıra bakın; üçü de yalnızca filtrenin kendisini ölçer. “ihash anahtarı”, her anahtarın hash maliyetini içerir ve orijinal anahtarın byte'larının filtreye girişinden geçen tam uçtan uca süreyi temsil eder.

Soruma yolu, her anahtar için sabit olarak 3 parmak izi okuma, 3 XOR ve bir karşılaştırma yapar, branch içermez. 4 yollu toplu sorumama, 12 okumayı birlikte ileri-geri (interleaved) biçimde düzenler; küçük bölümler L1'de bulunduğunda, birer birer sorumamaktan yaklaşık %10 daha hızlıdır.

Oluşturma sırasında parmak izi dizisi sıfırla başlatılır, ayrılmamış (unallocated) yuvalar 0 olarak kalır ve dizinin tamamen doldurulması için gereken tek bir işlem kurtulur. Oluşturma başarısız olduğunda en fazla 1000 kez tekrar denenir; her seferinde yalnızca sayma dizisi, yuvanın işgal edilme işareti ve parmak izi dizisi sıfırlanır, yeniden ayrılma (allocate) yapılmaz.

Bölüm oluşturulduğunda, 4K anahtar için yaklaşık 11 bits/key, 32K anahtar için yaklaşık 9.75 bits/key, 64K anahtar için yaklaşık 9.5 bits/key, 1M anahtar için yaklaşık 9.0 bits/key kullanılır; 4K'dan 64K'ya kadar sorumama throughput'i temel olarak değişmez. Sürekli depolama için 64K anahtar alınabilir; 4 KiB yuvalarla depolandığında 32K anahtar alınır, 3 KiB kestirim (probe) penceresi en fazla 2 yuvaya yayılır, 64K ise her zaman 2 yuvaya yayılır.

Karşılaştırma için [xorf 0.13](https://crates.io/crates/xorf) ve [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs) kullanılmıştır. `Xorfilter` 0.2.2 ve `xorfilter-rs` aynı kütüphane adını kullanır, `fusefilter` 0.1.0 ise mevcut nightly sürümünde derlenemiyor; ikisi de otomatik benchmark'e dahil edilmedi.

`./bench.sh` komutu Criterion'u çalıştırır, `target/criterion` dizinini okur, SVG oluşturur ve yukarıdaki tablo ile görseli bununla değiştirir. Yükleme başarısız olduğunda `i18n/zh/bench.svg` yerel dosyası korunur.

## Kullanım

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

Aynı anahtarın yazma ve soruma işlemlerinde aynı hash fonksiyonu kullanılmalıdır. Anahtar arayüzü sabit olarak `ihash::hash64` kullanır. Eğer üst katman bu hash'i zaten hesapladıysa, ikinci bir hash oluşturmayı önlemek için ön-hash arayüzü kullanılarak tekrar kullanılır.

## Arayüz

### Oluşturma

- `Bf8::from_keys(&keys)`: Orijinal anahtarları alır, içeride `ihash::hash64` ile hashler, sıralar ve tekrarlananları (tekrarları) gider.
- `Bf8::try_from_hashes(&hash_li)`: Herhangi bir sırayla verilen hash'leri alır, içeride sıralayıp tekrarlananları gider; üst katman tarafından hash zaten hesaplanmış durumlar için uygundur.
- `Bf8::from_sorted_hashes(&hashes)`: Kesinlikle artan bir sırayı gerektirir, sıralama ile kopyalama adımlarını kurtarır; SST oluşturma aşamasında zaten sıralı olan hash'ler için uygundur.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: Çağrıciye ait tanımlayıcı ve parmak izi ile sahibi (owned) bir filtre yeniden oluşturur. Çağrıcı önce dış crc32 ile uzunluğu doğrulamalıdır.
- `Scratch::with_capacity(key_n)`, tekrar kullanılabilir bir geçici alanı (reserve) önerir. `from_keys_with`, `try_from_hashes_with` ve `from_sorted_hashes_with`, her bölüm için peeling dizisini tekrar ayırma işlemini önlemek üzere aynı geçici alanı kullanır. Geçici alan seri hale getirilmez; yalnızca oluşturma dizileri için yaklaşık 26 B/key, hash tamponu dahil edildiğinde ise yaklaşık 34 B/key yer kaplar.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (veya `with_key_count_and_bits`): akış tabanlı tek geçişli oluşturma için tasarlanmış, 64 bayt hizalı blok tabanlı bir Bloom filtresi oluşturucusu; `push_hash` çağrıldığında tam hash dizisini önbelleğe almadan doğrudan bitleri ayarlar, `finish()` boş girdide `None` döndürür, tahsis edilecek bayt sayısı `byte_len_for_keys` ile önceden tahmin edilebilir.

### Sorulama

- `contains(hash)`: Already hashlenmiş `u64` değerini sorguler, tekrar hashleme yapılmaz.
- `contains_key(key)`: Orijinal anahtarı sorguler, içeride `ihash::hash64` ile hashler.
- `contains_keys(keys, out)`: Orijinal anahtarları toplu sorguler, her anahtar yalnızca bir kez hashlenir, 4 yollu ileri-geri (interleaved) düzenleme kullanılır.
- `contains_batch(hashes, out)`: Ön-hashlenmiş değerleri toplu sorguler, sonuçlar `out` içine yazılır.
- `contains_batch_vec(hashes)`: Ön-hashlenmiş değerleri toplu sorguler, yeni ayrılmış bir `Vec<bool>` döndürür.

Toplu arayüzler yalnızca `keys` ile `out` arasındaki ortak önkısmı işler, bunlar dışında kalan girdiler mevcut değerlerini korur.

### Ödün Verme ve Yeniden Oluşturma

- `as_ref()`: Filtreni kopyasız ödün olarak (zero-copy borrow) alır.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: Önbellekten alınan blok içindeki tanımlayıcı ve parmak izi kesitiyle bir görünüm (view) yeniden oluşturur, yalnızca düzeni ve uzunluğu doğrular.
- `Filter::from_parts` `Vec` alır, `Ref::from_parts` ise kesit alır; ilkisi parmak izi sahibidir, ikincisi ödün alır.
- `desc()` `Desc` döndürür, `fingerprint_li()` ise orijinal parmak izi dizisini döndürür.

`Bf8`, `Bf16`, `Bf32` ve `Bf64`, dört farklı parmak izi genişliği için takma isimlerdir. Varsayılan olarak `Bf8` kullanılır; daha düşük yalan positif oranı gerektiğinde yaklaşık 18 bits/key ve yaklaşık 0.0015% yalan positif oranıyla `Bf16` kullanılır.

### Yuvalı Kestirim

SST'nin parmak izi dizisi, kesintisiz olmayan 4 KiB temel yuvalar (raw slots) içinde depolanabilir. Bu durumda `Ref` oluşturulmaz, doğrudan `Desc` ile kestirim yapılır:

- `Desc::probe::<T>(hash)`, `Probe { fingerprint, index_li }` döndürür; üç indeks, üç peşpeşe (consecutive) bölüme dağılarak `3 * seg_len` genişliğinde bir pencere kaplar.
- Depolama katmanı byte kaymasını `index * size_of::<T>()` ile hesaplar, ardından `slot_bytes` ile tam bölüm yaparak yuva numarasını ve yuva içi kaymayı bulur; yalnızca pencereyi kapatan yuvaları yükler (32K için genelde 1 ile 2, 64K için en fazla 3 yuva), yuvanın crc'sini doğruladıktan sonra üç parmak izini okuyup XOR yapar.
- `Desc::fingerprint_len()`, parmak izi toplam sayısını döndürür; yuva kapsamını doğrulamak için kullanılır.

Bf8 için, 32K anahtarlı bölümün `seg_len` değeri 1024, pencere 3 KiB ve en fazla 2 adet 4 KiB yuvaya yayılır; 64K anahtarlı bölümün penceresi 6 KiB olup her zaman 2 yuvaya yayılır (Bf16 için pencere 12 KiB'dir ve 3 yuvaya yayılır).

### Meta Bilgisi

- `len()`: Eklenmiş hash sayısı.
- `is_empty()`: Filtrenin boş olup olmadığını gösterir.
- `bits_per_key()`: Her anahtar için kullanılan parmak izi bit sayısı.
- `bytes()`: Parmak izi dizsinin byte sayısı; dış başlık ve kontrol toplamı dahil değildir.

## Biçim Açıklaması

Filtre başlık yazmaz ve magic number yazmaz. Dış SST sayfa yuvası, tür (kind), bölüm numarası, uzunluk ve crc32 için sorumludur; bu nedenle aynı parmak izi dizisi, SST sayfası, önbellek veya mmap'e yerleştirilebilir ve tekrar çözülmesi gerekmez.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: Eklenmiş hash sayısı
- Parmak izi dizisi: `seg_count_len + 2 * seg_len` sayısında eleman, genişliği 8, 16, 32 veya 64 bit
- Byte sırası ve bütünlük: dış katman tarafından belirlenir, yazma ile okuma işlemleri tutarlı olmalıdır.

Parmak izi dizisi uzunluğu, tanımlayıcı tarafından tek başına belirlenir. `seg_len`, 4'e eşit veya büyük, en fazla 1048576 değerinde bir ikinin kuvvetidir; `seg_count_len` ise `seg_len`'in tam katı (integer multiple)'dır.

Boş filtre için `n` değeri 0, parmak izi dizisi boştur ve yine de sorumama yapılabilir.

## Oluşturma Başarısızlığı ve Bozulma

Binary Fuse oluşturma işlemi, ekstrem girdilerde başarısız olabilir, `Error::BuildFailed` döndürür ve panic yapmaz. Bölüm oluşturma başarısız olduğunda, bölüm iki yarıya bölünerek yeniden oluşturulır; yine başarısız olursa bu bölüm için filtre oluşturulmaz, okuma yolu doğrudan veri sayfasındaki veriyi sorguler. Bloom'a dönme (fallback) yapılmaz.

Parmak izi içeriğinin bozulması, düzen doğrulaması ile tespit edilemez. Okuma tarafı önce dış crc32'yi doğrulamalıdır, ardından `Ref::from_parts` çağrılmalıdır; doğrulama atlanırsa var olan bir anahtar yanlışlıkla yok olarak değerlendirilebilir. Düzen tutarsızlığı durumunda `Error::InvalidLayout` veya `Error::LengthMismatch` döndürülür.

Uygulama [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) ve [ihash](https://crates.io/crates/ihash) kütüphanelerine bağlıdır; hepsi `no_std` ortamında kullanılabilir. `std` özelliği etkinleştirildiğinde `FastLocalBloom`, `FastBloom` ve `Ribbon`, `fearless_simd` aracılığıyla platformlar arası vektör hızlandırmayı otomatik olarak kullanır; etkinleştirilmediğinde skaler uygulamalara geri döner.

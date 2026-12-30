# ordkey

Depolama motorları, indeks katmanı ve nesne meta verileri için sıralamayı koruyan birebir eşlemeli demet anahtar kodlama kütüphanesi; `no_std` ve tamamen güvenli Rust desteği sunar, [fearless_simd](https://crates.io/crates/fearless_simd) aracılığıyla sıfır bayt tarama ve bit düzeyinde tümleyeni işlemlerini hızlandırır.

Tek değerlilik, ön ek olmama ve katı sıralama korumalı izomorfizm koşullarını karşılar; herhangi bir demet birleşimi benzersiz ve tersine çevrilebilir şekilde çözümlenir, sezgisel ayırıcılar veya kesme tahminleri içermez.

## Özellikler

- Sabit genişlikli sayısal tam sıralama eşlemesi: İşaretsiz tamsayıları, işaret biti tersine çevrilmiş işaretli tamsayıları, IEEE-754 tam sıralamalı kayan noktalı sayıları ve boolean değerleri kapsar; aynı zamanda bit düzeyinde tümleyeni uygulanan katı azalan sıra varyantlarını da destekler
- Değişken uzunluklu bayt sıfır-kaçışsız kodlama: Artan sırada `0x00` baytı `0x00 0xFF` olarak kaçışlandırılır ve `0x00 0x00` ile sonlandırılır; sıfır baytı içermeyen normal girdilerde yalnızca 2 baytlık ek yük oluşur, azalan sırada ise tam bit düzeyinde ikili tamamlayandır
- Kesin ön ek üst sınırı: `prefix_end` ve `bytes_prefix_bounds` en küçük karşılıklı dışlayıcı üst sınırı hesaplar; tümü `0xFF` olan girdiler açıkça `None` döndürerek sessiz sarmalanmayı önler
- Katı standartlara uygun çözümleme: `KeyCursor` ve bayt çözücü, kesilmiş girdileri, geçersiz kaçışları, geçersiz boolean değerleri ve sondaki atık baytları reddeder
- Sıfır `unsafe` kullanılarak uygulanmıştır ve `no_std` ile `alloc` ortamında çalışabilir

## Kullanım Örneği

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Karma nesne sürüm demetini kodlayın: (alan etiketi, yuva numarası, nesne anahtarı, azalan sıra zaman damgası).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // Ayırıcı birleştirmeyle atlanmasına olanak tanıyan kesin yarı açık ön ek aralığını hesaplayın.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## Arayüz Açıklamaları

- `KeyEncoder`: Zincirleme demet kodlayıcısı; temel türlerin artan ve azalan sıra varyantlarını, sonlandırılmış bayt dizilerini ve sonlandırılmamış ön ek yazma işlemlerini destekler
- `KeySink`: Kodlayıcı çıktısı için soyutlama; varsayılan uygulama `Vec<u8>`'dir
- `KeyCursor`: Sıfır kopyalamalı sıralı çözücü; `finish` yöntemi sondaki kalan baytların olmamasını katı bir şekilde doğrular
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: Bağımsız bayt alanı kodlama ve çözümleme işlevleri
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: Kesin yarı açık ön ek üst sınırı, yerinde artırma, doğrudan sonraki anahtar ve aralık hesaplama işlevleri
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: Sabit uzunluklu yığın dizileri için sıfır tahsisli kodlama ve çözümleme işlevleri
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: Vektörleştirilmiş bayt tarama ve bit düzeyinde tümleyeni işlemleri için yardımcı işlevler
- `Error`：Kodlama ve kod çözme hataları için enum; `Display` ve `core::error::Error` özelliklerini uygular

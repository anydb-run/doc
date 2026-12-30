# blob_pack

Kitle halinde küçük dosya nesne depolama ve anahtar-değer günlüğü için değişmez paketlenmiş cilt kütüphanesi; tamamen güvenli Rust uygulaması, `no_std` desteği. [ptr_mph](https://crates.io/crates/ptr_mph) ile [eliasfano](https://crates.io/crates/eliasfano) birleştirilerek kompakt sonda endeksi oluşturulur; tekil aralık okuma bütünlüğü ve sıfır yanlış pozitif, çift CRC32C ile garanti edilir.

On binlerce küçük dosya, hizalama sınırlarına göre salt okunur paketlenmiş ciltlere birleştirilir; altta yatan dosya sistemindeki devasa inode maliyeti ortadan kaldırılır ve tamamen durumdan bağımsız, alan genişlemesi geri kazanımı için cilt seçim planlayıcısı sağlanır.

## Özellikler

- Hizalı ek yazma: `PackBuilder`, 64 bayttan 64 KiB'ye kadar üstel güç hizalamasını destekler; her kayıt için numara, uzunluk ve CRC32C doğrulama başlığı tek tek sarılır
- Kompakt sonda endeksi: [ptr_mph](https://crates.io/crates/ptr_mph) en küçük mükemmel karma ve [eliasfano](https://crates.io/crates/eliasfano) monoton ofset kodlaması yeniden kullanılır; 48 baytlık `PackTrailer` ile çift slicing-by-8 CRC32C doğrulaması birlikte çalışır
- Tekil aralık okumada sıfır yanlış pozitif: `PackIndexRef::locate` ve vektörlü toplu arayüz `locate_batch`, sabit zamanda aday aralık okuma aralığı verir; `decode_needle_record` numara, uzunluk ve CRC32C'yi katı doğrular, var olmayan anahtarlar yanlış pozitif sonuç döndürmez
- Sıfır kopyalamalı tüm cilt görünümü: `PackView`, numaraya göre okuma ve sıralı doğrulama yineleyicisi sağlar
- Belirleyici geri kazanım planlaması: `CompactionPicker`, IO bütçesi içinde ciltleri hayatta kalma oranına göre artan, geri kazanılabilir bayta göre azalan ve cilt numarasına göre artan sırada seçer
- Sıfır `unsafe` uygulaması; `no_std` ve `alloc` desteği

## Kullanım Örneği

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 bayt hizalamaya göre küçük nesneleri paketle.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Bellekte sıfır kopyalamalı tüm cilt görünümü sorgusu.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Sonda bloğu ve endeks temelinde uzak tekil aralık okumasını simüle et.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Geri kazanılmayı bekleyen paketlenmiş ciltleri belirleyici olarak seç.
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## Arayüz Açıklaması

- `PackBuilder`: Küçük nesneleri ekler ve gövde, sonda endeksi ile sonda bloğunu içeren değişmez bayt dizisi üretir
- `PackTrailer`: 48 baytlık sabit sonda bloğu kodlama/çözme; sihirli sayı, sürüm, saklı bitler, hizalama ve CRC32C doğrulaması
- `PackIndexRef`: Yalnızca sonda bloğunu ve sonda endeksini ödünç alan sıfır kopyalamalı görünüm; `locate` ve `span_at_phys` sağlar
- `PackView` ve `PackIter`: Tam paketlenmiş cilt için sıfır kopyalamalı görünüm ve sıralı doğrulama yineleyicisi
- `decode_needle_record`: Tekil uzak aralık okuma yanıtındaki numara, uzunluk ve CRC32C doğrulaması
- `CompactionPicker`, `CompactionPolicy` ve `PackStat`: Durumdan bağımsız geri kazanım cilt planlayıcıları
- `Error`: Kurulum, ayrıştırma ve doğrulama hata sayımı; `Display` ve `core::error::Error` uygular

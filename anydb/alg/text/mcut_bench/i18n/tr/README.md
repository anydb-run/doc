# mcut_bench

Bağımsız bir referans değerlendirme aracı, aynı metin derlemine ve derleme optimizasyon ayarlarına göre [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) ile ana akım Rust bölme kütüphanelerini ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) iş hacmi, soğuk başlangıç yığın belleği ve süreç RSS kullanımı açısından karşılaştırır.

Bu araç yalnızca yerel değerlendirme ve veri toplama amacıyla kullanılır; dışa yayımlanmaz.

## Çalıştırma Yöntemi

```bash
# Tüm motorların bağımsız alt proses belleği ve performans değerlendirmesini çalıştır
cargo run --profile bench -p mcut_bench

# SVG grafik ve belge oluşturucularının tüketmesi için toplanan JSON sonuçlarını dışa aktar
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Karşılaştırmalı SVG grafiklerini üret ve Çince/İngilizce değerlendirme belgelerine yaz
./bench/bench.js --local

# Sık kullanılan basit ve geleneksel Çince ile karma test cümlelerinin Precise / Search sözcük bölme sonuçlarını yazdır
cargo run --profile bench -p mcut_bench -- --sample
```

## Değerlendirme Tasarımı

- Proses yalıtımı: Varsayılan ana kontrol modu, her motor için bağımsız bir `--worker <engine>` alt prosesi türetir; böylece kütüphanelerin dahili statik önbellekleri veya yüklü sözlüklerinin yığın bellek ve `Max RSS` değerlerini birbirini kirletmesi önlenir.
- Bellek istatistikleri: Özel `#[global_allocator]` atomik sayaçlarla yığında etkin bayt, yığın zirve değeri ve atama sayısı gerçek zamanlı olarak kaydedilir; ayrıca `libc::getrusage` aracılığıyla sistemin gerçek yüksek seviye rezidü kümesi (`Max RSS`) toplanır.
- Senaryo kapsaması: `mcut-stream` (varsayılan büyük sözlük), `mcut-sm` (küçük sözlük), `mcut-zh` ve ana akım referanslar eş zamanlı karşılaştırılır; basit Çince kısa cümleler (`zh_short`), basit Çince uzun metinler (`zh_doc`), geleneksel Çince uzun metinler (`zht_doc`), Çince arama modu (`zh_search`), Japonca uzun metinler (`ja_doc`), Tayca uzun metinler (`th_doc`) ve yedi dilli karışık uzun metinler (`mixed_doc`) kapsanır.
- Referans kapsamı: `charabia`, çevrimdışı kullanılabilir sınırlar içinde `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` özelliklerini etkinleştirir (derleme döneminde çevrimiçi olarak büyük sözlük indirmesi gerektiren `japanese` ve `korean` özellikleri hariçtir).

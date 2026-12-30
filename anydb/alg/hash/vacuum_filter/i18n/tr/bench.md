## Performans Değerlendirmesi

Değerlendirme ortamı Apple M2 Max olup, `bench` yapılandırma dosyası (tam bağlantı etkinleştirildiğinde optimizasyon) kullanılarak test edilmiştir. Yükleme oranı 0,9042; tüm ekleme ve silme işlemlerinde veri kaybı yaşanmamış ve vektör ile skaler sonuçlar tutarlı olmuştur.

- `Vf8` alan kullanımı: 1,106 B/anahtar (yaklaşık 8,85 bit/anahtar)
- `Vf8` ekleme debisi: 57,27 M işlem/s, silme debisi: 99,28 M işlem/s
- `Vf8` tekil sorgu: vektör 533,10 M işlem/s, skaler 186,83 M işlem/s (2,85 kat hızlanma)
- `Vf8` toplu sorgu: vektör 593,25 M işlem/s, skaler 209,03 M işlem/s (2,84 kat hızlanma)
- `Vf16` alan kullanımı: 2,212 B/anahtar
- `Vf16` ekleme debisi: 55,94 M işlem/s, silme debisi: 99,08 M işlem/s
- `Vf16` tekil sorgu: vektör 488,95 M işlem/s, skaler 144,43 M işlem/s (3,39 kat hızlanma)
- `Vf16` toplu sorgu: vektör 530,92 M işlem/s, skaler 171,24 M işlem/s (3,10 kat hızlanma)

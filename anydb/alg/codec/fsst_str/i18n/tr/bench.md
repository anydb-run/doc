## Performans Değerlendirmesi

Değerlendirme ortamı Apple M2 Max'tır; `bench` yapılandırma dosyası (tam bağlantı etkinleştirildiğinde optimizasyon) kullanılarak gerçekleştirilmiştir. Tüm yollar, deterministik sonuç doğrulama parmak izi tutarlılığından geçmiştir.

- Orijinal örnek bayt: 338583 B
- Kodlanmış bayt: 78088 B (sıkıştırma oranı 0.231, yaklaşık 4.33 kat küçülme)
- Serileştirilmiş sembol tablosu boyutu: 1885 B
- Sembol tablosu eğitim süresi: 1.574 ms
- Sıkıştırma işleme hızı: 573.0 MB/s
- Açma vektör yolu: 1532.9 MB/s
- Açma skaler yolu: 1210.6 MB/s (vektör hızlandırması 1.27 kat)

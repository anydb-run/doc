## Performans Değerlendirmesi

Değerlendirme ortamı Apple M2 Max'tır; `bench` yapılandırma profili (tam bağlantı durumunda optimizasyon) ile ölçüm yapılmış, 100.000 anahtar örneklemesinde vektör ve skaler sonuçların tamamı tutarlıdır.

- 8 bitlik değerler (`bits=8`): 8.2557 bit/anahtar, ek maliyet 0.03196, inşa 15.92 ms
- 8 bitlik değer tek nokta sorgusu: vektör 162.65 M op/s, skaler 21.64 M op/s (7.52x hızlandırma)
- 8 bitlik değer toplu sorgusu: vektör 184.05 M op/s, skaler 21.96 M op/s (8.38x hızlandırma)
- 32 bitlik değerler (`bits=32`): 32.6283 bit/anahtar, ek maliyet 0.01964, inşa 10.83 ms
- 32 bitlik değer tek nokta sorgusu: vektör 67.66 M op/s, skaler 20.95 M op/s (3.23x hızlandırma)
- 32 bitlik değer toplu sorgusu: vektör 85.45 M op/s, skaler 20.69 M op/s (4.13x hızlandırma)

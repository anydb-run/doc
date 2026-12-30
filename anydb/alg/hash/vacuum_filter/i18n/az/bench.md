## Performans qiymətləndirməsi

Qiymətləndirmə Apple M2 Max sistemində aparılıb, `bench` konfiqurasiya faylından (bütün linkləmə aktivləşdirildikdə optimallaşdırılmış) istifadə edilməklə real ölçmələr aparılıb; yük səviyyəsi 0.9042 olub, bütün daxil etmə və silmə əməliyyatlarında məlumat itkisi baş verməyib, vektor və skalyar nəticələr bir-biri ilə uyğun gəlib.

- `Vf8` sahə tutumu: 1.106 B/anahtar (təxminən 8.85 bit/anahtar)
- `Vf8` daxil etmə məhsuldarlığı: 57.27 M op/s, silmə məhsuldarlığı: 99.28 M op/s
- `Vf8` tək nöqtəli sorğu: vektor 533.10 M op/s, skalyar 186.83 M op/s (2.85 dəfə sürətləndirmə)
- `Vf8` toplu sorğu: vektor 593.25 M op/s, skalyar 209.03 M op/s (2.84 dəfə sürətləndirmə)
- `Vf16` sahə tutumu: 2.212 B/anahtar
- `Vf16` daxil etmə məhsuldarlığı: 55.94 M op/s, silmə məhsuldarlığı: 99.08 M op/s
- `Vf16` tək nöqtəli sorğu: vektor 488.95 M op/s, skalyar 144.43 M op/s (3.39 dəfə sürətləndirmə)
- `Vf16` toplu sorğu: vektor 530.92 M op/s, skalyar 171.24 M op/s (3.10 dəfə sürətləndirmə)

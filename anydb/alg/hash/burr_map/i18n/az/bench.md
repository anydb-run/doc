## Performans qiymətləndirməsi

Qiymətləndirmə Apple M2 Max cihazında aparılıb, `bench` konfiqurasiya faylından (bütün linkləmə aktivləşdirildikdə optimallaşdırılmış) istifadə edilməklə real sınaq keçirilib; yüz min düyməlik nümunədə vektor və skalyar nəticələrin hamısı eyni olub.

- 8 bitlik dəyər (`bits=8`): 8.2557 bits/key, əlavə xərc 0.03196, quruluş 15.92 ms
- 8 bitlik dəyər üzrə tək nöqtəli sorğu: vektor 162.65 M op/s, skalyar 21.64 M op/s (7.52 dəfə sürətlənmə)
- 8 bitlik dəyər üzrə toplu sorğu: vektor 184.05 M op/s, skalyar 21.96 M op/s (8.38 dəfə sürətlənmə)
- 32 bitlik dəyər (`bits=32`): 32.6283 bits/key, əlavə xərc 0.01964, quruluş 10.83 ms
- 32 bitlik dəyər üzrə tək nöqtəli sorğu: vektor 67.66 M op/s, skalyar 20.95 M op/s (3.23 dəfə sürətlənmə)
- 32 bitlik dəyər üzrə toplu sorğu: vektor 85.45 M op/s, skalyar 20.69 M op/s (4.13 dəfə sürətlənmə)

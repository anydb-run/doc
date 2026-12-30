## Performans qiymətləndirməsi

Qiymətləndirmə mühiti Apple M2 Max olub, `bench` konfiqurasiya faylı (tam linkləşmə zamanı optimallaşdırılmış) istifadə edilməklə real sınaq aparılmışdır; bütün yollar üçün deterministik nəticə yoxlanışında parmak izlərinin uyğunluğu təsdiqlənmişdir.

- İlkin nümunənin bayt sayı: 338583 B
- Kodlaşdırılmış bayt sayı: 78088 B (sıxılma nisbəti 0.231, təxminən 4.33 dəfə azalma)
- Serializasiya olunmuş simvollar cədvəlinin ölçüsü: 1885 B
- Simvollar cədvəlinin təlim müddəti: 1.574 ms
- Sıxma ötürmə qabiliyyəti: 573.0 MB/s
- Açma vektor yolu: 1532.9 MB/s
- Açma skalyar yolu: 1210.6 MB/s (vektor sürətləndirməsi 1.27 dəfə)

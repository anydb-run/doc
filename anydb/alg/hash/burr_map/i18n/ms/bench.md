## Penilaian Prestasi

Persekitaran penilaian ialah Apple M2 Max, diuji menggunakan fail konfigurasi `bench` (pengoptimuman semasa pautan penuh); pada sampel seratus ribu kekunci, semua hasil vektor dan skalar adalah sepadan.

- Nilai 8 bit (`bits=8`): 8.2557 bits/key, kos tambahan 0.03196, pembinaan 15.92 ms
- Carian titik tunggal nilai 8 bit: vektor 162.65 M op/s, skalar 21.64 M op/s (pecutan 7.52 kali)
- Carian kelompok nilai 8 bit: vektor 184.05 M op/s, skalar 21.96 M op/s (pecutan 8.38 kali)
- Nilai 32 bit (`bits=32`): 32.6283 bits/key, kos tambahan 0.01964, pembinaan 10.83 ms
- Carian titik tunggal nilai 32 bit: vektor 67.66 M op/s, skalar 20.95 M op/s (pecutan 3.23 kali)
- Carian kelompok nilai 32 bit: vektor 85.45 M op/s, skalar 20.69 M op/s (pecutan 4.13 kali)

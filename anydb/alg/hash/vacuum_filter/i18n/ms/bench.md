## Penilaian Prestasi

Persekitaran penilaian ialah Apple M2 Max, diuji menggunakan fail konfigurasi `bench` (dioptimumkan apabila pautan penuh diaktifkan), faktor beban 0.9042, semua penyisipan dan pemadaman tiada kehilangan serta hasil vektor dan skalar sepadan.

- `Vf8` penggunaan ruang: 1.106 B/kunci (kira-kira 8.85 bits/kunci)
- `Vf8` throughput penyisipan: 57.27 M op/s, throughput pemadaman: 99.28 M op/s
- `Vf8` kueri titik tunggal: vektor 533.10 M op/s, skalar 186.83 M op/s (pecutan 2.85 kali)
- `Vf8` kueri kelompok: vektor 593.25 M op/s, skalar 209.03 M op/s (pecutan 2.84 kali)
- `Vf16` penggunaan ruang: 2.212 B/kunci
- `Vf16` throughput penyisipan: 55.94 M op/s, throughput pemadaman: 99.08 M op/s
- `Vf16` kueri titik tunggal: vektor 488.95 M op/s, skalar 144.43 M op/s (pecutan 3.39 kali)
- `Vf16` kueri kelompok: vektor 530.92 M op/s, skalar 171.24 M op/s (pecutan 3.10 kali)

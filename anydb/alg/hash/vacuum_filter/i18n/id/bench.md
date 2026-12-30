## Evaluasi Kinerja

Lingkungan pengujian menggunakan Apple M2 Max dengan konfigurasi `bench` (optimasi saat tautan penuh diaktifkan) untuk pengujian langsung. Tingkat beban 0,9042; semua operasi penyisipan dan penghapusan berhasil tanpa kehilangan data, serta hasil vektor dan skalar konsisten.

- Ruang yang digunakan `Vf8`: 1,106 B/key (sekitar 8,85 bits/key)
- Throughput penyisipan `Vf8`: 57,27 M op/s; throughput penghapusan: 99,28 M op/s
- Kueri satu titik `Vf8`: vektor 533,10 M op/s; skalar 186,83 M op/s (percepatan 2,85 kali)
- Kueri batch `Vf8`: vektor 593,25 M op/s; skalar 209,03 M op/s (percepatan 2,84 kali)
- Ruang yang digunakan `Vf16`: 2,212 B/key
- Throughput penyisipan `Vf16`: 55,94 M op/s; throughput penghapusan: 99,08 M op/s
- Kueri satu titik `Vf16`: vektor 488,95 M op/s; skalar 144,43 M op/s (percepatan 3,39 kali)
- Kueri batch `Vf16`: vektor 530,92 M op/s; skalar 171,24 M op/s (percepatan 3,10 kali)

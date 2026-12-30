## Penilaian Kinerja

Lingkungan pengujian menggunakan Apple M2 Max, diukur secara langsung dengan konfigurasi `bench` (optimasi saat linking penuh diaktifkan); pada sampel 100.000 kunci, hasil vektor dan skalar sepenuhnya konsisten.

- Nilai 8-bit (`bits=8`): 8,2557 bit/kunci, overhead tambahan 0,03196, pembangunan 15,92 ms
- Kueri titik tunggal nilai 8-bit: vektor 162,65 M op/s, skalar 21,64 M op/s (percepatan 7,52 kali)
- Kueri batch nilai 8-bit: vektor 184,05 M op/s, skalar 21,96 M op/s (percepatan 8,38 kali)
- Nilai 32-bit (`bits=32`): 32,6283 bit/kunci, overhead tambahan 0,01964, pembangunan 10,83 ms
- Kueri titik tunggal nilai 32-bit: vektor 67,66 M op/s, skalar 20,95 M op/s (percepatan 3,23 kali)
- Kueri batch nilai 32-bit: vektor 85,45 M op/s, skalar 20,69 M op/s (percepatan 4,13 kali)

## Penilaian Kinerja

Lingkungan pengujian menggunakan Apple M2 Max, dengan konfigurasi `bench` (pengoptimalan saat tautan penuh diaktifkan). Semua jalur telah diverifikasi dengan sidik jari hasil deterministik yang konsisten.

- Ukuran sampel asli: 338583 B
- Ukuran setelah pengodean: 78088 B (rasio kompresi 0,231, menyusut sekitar 4,33 kali)
- Ukuran tabel simbol serialisasi: 1885 B
- Waktu pelatihan tabel simbol: 1,574 ms
- Throughput kompresi: 573,0 MB/s
- Jalur dekompresi vektor: 1532,9 MB/s
- Jalur dekompresi skalar: 1210,6 MB/s (akselerasi vektor 1,27 kali)

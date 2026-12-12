# anydb_fts_core

Inti segmentasi dan pencarian teks lengkap multibahasa yang terlepas dari dialek SQL dan mesin penyimpanan spesifik. Lapisan dasar menggunakan [mcut](https://crates.io/crates/mcut) untuk pemotongan kata pada teks Mandarin dan campuran, serta menggabungkan [lexf](https://crates.io/crates/lexf) untuk normalisasi bentuk kata, dan dapat digunakan kembali oleh `core/expr`, `engine/fts`, serta modul pencarian teks lengkap Valkey.

## Kemampuan utama

- Menyatukan `TsConfig` (mendukung deteksi bahasa otomatis, bahasa Mandarin Sederhana dan Tradisional, serta bahasa Inggris, Prancis, Jerman, Spanyol, Rusia, Arab, Ibrani, Jepang, dan Korea)
- Membangun dan menyerialisasi `TsVector` (mempertahankan informasi posisi kata 1-based untuk mendukung pencarian jarak frasa `<->` dan `<N>`)
- Menganalisis dan mengevaluasi `TsQuery` (pencocokan awalan, penyaringan bobot, operator Boolean dan frasa, serta penilaian relevansi `ts_rank`)

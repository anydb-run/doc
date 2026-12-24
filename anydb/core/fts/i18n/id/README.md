# anydb_fts_core

Inti tokenisasi dan kueri teks lengkap multibahasa yang terlepas dari dialek SQL dan mesin penyimpanan tertentu. Secara dasar, menggunakan [mcut](https://crates.io/crates/mcut) untuk melakukan tokenisasi teks bahasa Mandarin dan teks campuran, serta dikombinasikan dengan [lexf](https://crates.io/crates/lexf) untuk normalisasi bentuk kata, digunakan bersama oleh `core/expr`, `engine/fts`, dan modul pencarian teks lengkap Valkey.

## Fungsi inti

- `TsConfig` terpadu (mendukung deteksi bahasa otomatis, bahasa Mandarin Sederhana dan Tradisional, serta bahasa Inggris, Prancis, Jerman, Spanyol, Rusia, Arab, Ibrani, Jepang, dan Korea)
- Pembangunan dan serialisasi `TsVector` (mempertahankan informasi posisi token yang dimulai dari 1 untuk mendukung pencarian kedekatan frasa `<->` dan `<N>`)
- Parsing dan evaluasi `TsQuery` (pencocokan awalan, pemfilteran berbasis bobot, operator Boolean dan frasa, serta skor relevansi `ts_rank`)

# anydb_fts_core

Selintas inti tokenisasi dan kueri teks lengkap multibahasa yang dipisahkan dari dialek SQL dan mesin penyimpanan tertentu. Di balik layarnya, komponen ini menggunakan [mcut](https://crates.io/crates/mcut) untuk men-tokenisasi teks Mandarin dan teks campuran bahasa, dikombinasikan dengan [lexf](https://crates.io/crates/lexf) untuk normalisasi morfologis, serta digunakan bersama oleh `core/expr`, `engine/fts`, dan modul pencarian teks lengkap Valkey.

## Kemampuan Utama

- `TsConfig` terpadu (mendukung deteksi bahasa otomatis, Mandarin Sederhana/Tradisional, serta bahasa-bahasa termasuk Inggris, Prancis, Jerman, Spanyol, Rusia, Arab, Ibrani, Jepang, dan Korea)
- Pembentukan dan serialisasi `TsVector` (mempertahankan posisi istilah berbasis 1 untuk mendukung pengambilan kedekatan frasa `<->` dan `<N>`)
- Penguraian dan evaluasi `TsQuery` (pencocokan awalan, penyaringan berbasis bobot, operator Boolean dan frasa, serta penilaian relevansi `ts_rank`)

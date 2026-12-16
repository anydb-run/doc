# anydb_fts_core

Satu teras tokenisasi dan pertanyaan teks penuh berbilang bahasa yang dipisahkan daripada dialek SQL dan enjin storan tertentu. Di sebalik tabir, ia menggunakan [mcut](https://crates.io/crates/mcut) untuk menokenkan teks Cina dan teks campuran bahasa, digabungkan dengan [lexf](https://crates.io/crates/lexf) untuk penormalan morfologi, dan dikongsi oleh `core/expr`, `engine/fts`, serta modul carian teks penuh Valkey.

## Keupayaan Utama

- `TsConfig` terpadu (menyokong pengesanan bahasa automatik, Bahasa Cina Ringkas/Tradisional, serta bahasa seperti Bahasa Inggeris, Perancis, Jerman, Sepanyol, Rusia, Arab, Ibrani, Jepun, dan Korea)
- Pembinaan dan pensiriailan `TsVector` (mengekalkan kedudukan istilah berasaskan 1 untuk menyokong carian kedekatan frasa `<->` dan `<N>`)
- Penghuraian dan penilaian `TsQuery` (padanan awalan, penapisan berasaskan pemberat, operator Boolean dan frasa, serta pemarkahan kerelevanan `ts_rank`)

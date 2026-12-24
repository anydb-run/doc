# anydb_fts_core

Teras pemecahan kata dan carian teks penuh berbilang bahasa yang tidak terikat pada mana-mana dialek SQL atau enjin storan tertentu. Lapisan dasarnya menggunakan [mcut](https://crates.io/crates/mcut) untuk memecahkan teks bahasa Cina dan teks berbilang bahasa, serta menggabungkannya dengan [lexf](https://crates.io/crates/lexf) untuk melaksanakan penormalan bentuk kata, bagi dikongsi oleh modul `core/expr`, `engine/fts` dan carian teks penuh Valkey.

## Fungsi teras

- `TsConfig` yang disatukan (menyokong pengesanan bahasa secara automatik, Cina ringkas dan tradisional, serta bahasa Inggeris, Perancis, Jerman, Sepanyol, Rusia, Arab, Ibrani, Jepun dan Korea)
- Pembinaan dan penjujukan `TsVector` (mengekalkan maklumat kedudukan istilah bermula dari 1 untuk menyokong carian kedekatan frasa menggunakan `<->` dan `<N>`)
- Penafsiran dan penilaian `TsQuery` (padanan awalan, penapisan berasaskan pemberat, operator Boolean dan frasa, serta skor kaitan `ts_rank`)

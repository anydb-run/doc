# anydb_fts_core

Teras pemecahan perkataan dan pertanyaan teks penuh berbilang bahasa yang terpisah daripada dialek SQL dan enjin storan tertentu; lapisan bawah berdasarkan [mcut](https://crates.io/crates/mcut) untuk pemecahan perkataan teks Cina dan campuran, serta menggabungkan [lexf](https://crates.io/crates/lexf) untuk penggabungan bentuk perkataan, dan turut digunakan semula oleh `core/expr`, `engine/fts` serta modul carian teks penuh Valkey.

## Keupayaan utama

- Menyeragamkan `TsConfig`（menyokong pengesanan bahasa automatik、Cina ringkas dan tradisional、serta bahasa Inggeris、Perancis、Jerman、Sepanyol、Rusia、Arab、Hindi、Jepun、Korea dan lain-lain）
- Membina dan menserialkan `TsVector`（mengekalkan maklumat kedudukan perkataan berasaskan 1 untuk menyokong carian jarak frasa `<->` dan `<N>`）
- Menghurai dan menilai `TsQuery`（padanan awalan、penapisan pemberat、operator Boolean dan frasa、serta pemarkahan kerelevanan `ts_rank`）

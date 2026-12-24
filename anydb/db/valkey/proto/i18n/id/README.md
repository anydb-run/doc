# anydb_valkey_proto

Paket inti pengodean dan penguraian protokol lini AnyDB Valkey (Redis), menyediakan analisis frame RESP2/RESP3 streaming tanpa salinan, struktur metadata 451 perintah, serta penulisan respons multi-versi.

## Negosiasi protokol dan kompatibilitas default RESP2

- Koneksi klien baru dan pemanggilan skrip internal secara seragam menggunakan RESP2 sebagai protokol awal default, lalu beralih versi koneksi melalui `HELLO 2` / `HELLO 3` dan `RESET`.
- `ScriptReply` dan pengekod respons secara bawaan memiliki aturan penurunan versi RESP2 yang lengkap: nilai null, boolean, floating-point presisi ganda, pemetaan, himpunan, dorongan, serta string literal pada RESP3 secara otomatis ditulis dalam sesi RESP2 sesuai aturan Valkey 9.2 menjadi `$ -1`, `:1 / :0`, string batch, dan array datar.
- Perintah dan muatan parameter sepenuhnya dijaga aman secara biner (iris `&[u8]` mentah), tanpa konversi paksa ke UTF-8 maupun pemotongan karakter.

# anydb_valkey_lua

AnyDB Valkey(Redis) kompatibel dengan skrip Lua 5.1 dan runtime Valkey 9 Function, yang menggerakkan perintah penyimpanan melalui mesin virtual asinkron kolaboratif tanpa tumpukan/berbasis register, dengan nol thread pool dan nol pemblokiran lintas-core.

## Secara default menggunakan RESP2, dan `setresp(3)` mengaktifkan RESP3

- Selaras dengan spesifikasi Valkey upstream, setiap pemanggilan `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, dan `FCALL_RO` secara independen menginisialisasi lingkungan eksekusi skrip dengan RESP2, tanpa mewarisi atau mencemari versi protokol pada tingkat koneksi klien.
- Di dalam skrip dan Function, tabel antarmuka global `redis` dan `server` dipasangkan secara bersamaan; RESP3 dapat diaktifkan secara eksplisit melalui `redis.setresp(3)` atau `server.setresp(3)` (dapat juga memanggil `setresp(2)` kapan saja untuk kembali ke RESP2), sehingga `call` / `pcall` dan nilai kembalian selanjutnya akan menjalankan konversi tipe dua arah sesuai versi protokol terbaru.
- Dalam mode RESP3, didukung pemetaan lengkap untuk seluruh tipe khusus `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }`, dan `{ set = ... }`; saat dikembalikan ke klien, hasilnya akan dikodekan atau diturunkan versinya secara otomatis sesuai versi yang dinegosiasikan pada sesi koneksi.

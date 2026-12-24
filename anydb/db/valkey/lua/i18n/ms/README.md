# anydb_valkey_lua

AnyDB Valkey(Redis) serasi dengan skrip Lua 5.1 dan masa jalan Valkey 9 Function, memacu arahan storan berasaskan mesin maya asinkron kolaboratif tanpa tindanan/pendaftar, dengan sifar kumpulan bebenang dan sifar penyekatan merentas teras.

## Secara lalai RESP2; `setresp(3)` mengaktifkan RESP3

- Selaras dengan spesifikasi Valkey hulu, setiap panggilan `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, dan `FCALL_RO` memulakan persekitaran eksekusi skrip secara berasingan menggunakan RESP2, tanpa mewarisi atau mencemarkan versi protokol peringkat sambungan klien.
- Dalam skrip dan Function, jadual antara muka global `redis` dan `server` dipasang secara serentak. RESP3 boleh diaktifkan secara eksplisit melalui `redis.setresp(3)` atau `server.setresp(3)` (boleh juga memanggil `setresp(2)` pada bila-bila masa untuk kembali), dan `call` / `pcall` serta nilai pulangan seterusnya akan melaksanakan penukaran jenis dua hala mengikut versi protokol terkini.
- Dalam mod RESP3, pemetaan penuh jenis khas berikut disokong: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }`, dan `{ set = ... }`; apabila dikembalikan kepada klien, ia akan dikodkan secara automatik atau diturunkan taraf output mengikut versi yang dirundingkan dalam sesi sambungan.

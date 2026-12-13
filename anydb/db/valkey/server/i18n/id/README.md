# anydb_valkey_server

AnyDB Valkey(Redis) adalah server multi-core stateless yang menangani penjadwalan permintaan, transaksi `WATCH`/`MULTI`/`EXEC` terdistribusi, basis data logis jarang tak terbatas (`u64`), ACL multi-tenant, dan bus event klaster Pub/Sub.

## Kebijakan protokol tingkat koneksi dan tingkat skrip

- Port klien secara default melayani dengan RESP2, mendukung peralihan dinamis `HELLO 2` / `HELLO 3` serta penyesuaian sinkron terhadap daftar putih perintah mode langganan, respons pemblokiran, dan format frame push.
- Jalur penjadwalan Lua dan Function di sisi server (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) secara default memulai bridge host dengan RESP2 setiap kali, beralih versi protokol host saat skrip memanggil `redis.setresp(3)` / `server.setresp(3)`, dan pada akhirnya menulis respons protokol jaringan sesuai versi yang dinegosiasikan oleh koneksi itu sendiri, sehingga sepenuhnya mendukung koneksi RESP2 yang menjalankan fungsi RESP3 serta koneksi RESP3 yang menjalankan fungsi RESP2.

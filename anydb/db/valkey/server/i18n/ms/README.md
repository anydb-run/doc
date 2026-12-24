# anydb_valkey_server

AnyDB Valkey(Redis) ialah pelayan berbilang teras tanpa keadaan, memikul penjadualan permintaan, transaksi `WATCH`/`MULTI`/`EXEC` teragih, pangkalan data logik jarang dan tidak terhingga (`u64`), ACL berbilang penyewa, serta bas peristiwa kluster Pub/Sub.

## Strategi protokol peringkat sambungan dan peringkat skrip

- Port klien secara lalai menyediakan perkhidmatan luaran menggunakan RESP2, menyokong penukaran dinamik `HELLO 2` / `HELLO 3` serta penyelarasan serentak senarai putih arahan mod langganan, balasan pemblokiran, dan format bingkai dorong.
- Laluan penjadualan Lua dan Function pelayan (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) secara lalai memulakan jambatan hos dengan RESP2 bagi setiap panggilan; apabila skrip memanggil `redis.setresp(3)` / `server.setresp(3)`, versi protokol hos ditukar, dan respons protokol talian ditulis keluar mengikut versi yang dirundingkan oleh sambungan itu sendiri, menyokong sepenuhnya pelaksanaan fungsi RESP3 melalui sambungan RESP2 serta pelaksanaan fungsi RESP2 melalui sambungan RESP3.

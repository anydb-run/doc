# anydb_valkey_server

AnyDB Valkey (Redis) statesiz çok çekirdekli sunucu ucu; istek yönlendirmesi, dağıtık `WATCH`/`MULTI`/`EXEC` işlemleri, seyrek sınırsız mantıksal veritabanları (`u64`), çok kiracılı ACL ve Pub/Sub küme olay veri yolu işlevlerini üstlenir.

## Bağlantı düzeyi ve betik düzeyi protokol politikaları

- İstemci portu varsayılan olarak RESP2 ile dışa hizmet verir; `HELLO 2` / `HELLO 3` ile dinamik geçişi destekler ve abone modu komut beyaz listesini, bloklayan yanıtları ile iletim çerçevesi formatlarını senkronize şekilde uyarlar.
- Sunucu tarafı Lua ve Function yönlendirme yolları (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) varsayılan olarak her çağrıda RESP2 ile ana makine köprüsünü başlatır; betiğin `redis.setresp(3)` / `server.setresp(3)` çağırması durumunda ana makine protokol sürümü değiştirilir ve sonuçta bağlantının kendi müzakere ettiği sürüme göre hat protokolü yanıtı yazılır. Bu sayede RESP2 bağlantısının RESP3 fonksiyonlarını ve RESP3 bağlantısının RESP2 fonksiyonlarını çalıştırması tam olarak desteklenir.

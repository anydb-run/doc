# anydb_valkey_lua

AnyDB, Valkey (Redis) uyumlu Lua 5.1 betikleriyle ve Valkey 9 Function çalışma zamanı destekler; iş birliğine dayalı yığınsız/kayıt tabanlı asenkron sanal makine üzerinden depolama komutlarını yönlendirir. Sıfır iş parçacığı havuzu ve sıfır çekirdekler arası blokaj sağlar.

## Varsayılan olarak RESP2 kullanılır; `setresp(3)` ile RESP3 etkinleştirilir

- Yukarı akış Valkey spesifikasyonuna uygun olarak her `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` ve `FCALL_RO` çağrısı, betik çalışma ortamını bağımsız biçimde RESP2 ile başlatır; istemci bağlantı düzeyindeki protokol sürümünü miras almaz ya da bozmaz.
- Betikler ve Function'lar içinde `redis` ile `server` global arayüz tabloları aynı anda bağlanır; `redis.setresp(3)` veya `server.setresp(3)` ile RESP3 açıkça etkinleştirilebilir (her an `setresp(2)` çağrılarak geri dönülebilir). Ardından gelen `call` / `pcall` işlemleri ve dönüş değerleri, güncel protokol sürümüne göre çift yönlü tür dönüşümü gerçekleştirir.
- RESP3 modunda `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` ve `{ set = ... }` başta olmak üzere tüm özel tür eşlemeleri desteklenir; istemciye döndürülürken bağlantı oturumunda müzakere edilen sürüme göre otomatik kodlama ya da düşürülmüş biçimde çıktı üretir.

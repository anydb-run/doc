# anydb_valkey_server

AnyDB Valkey (Redis) — bezstāvokļa daudzkodolu serveris, kas nodrošina pieprasījumu maršrutēšanu, izkliedētus `WATCH`/`MULTI`/`EXEC` darījumus, retinātas neierobežotas loģiskās datubāzes (`u64`), vairākklientu ACL un Pub/Sub klastera notikumu bussels.

## Savienojuma līmeņa un skriptu līmeņa protokola politika

- Klienta ports pēc noklusējuma nodrošina RESP2 pakalpojumus, atbalsta `HELLO 2` / `HELLO 3` dinamisko pārslēgšanos un sinhroni pielāgo abonēšanas režīma komandu balto sarakstu, bloķētās atbildes un pārraides kadru formātu.
- Servera Lua un Function maršrutēšanas ceļi (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) pēc noklusējuma ikreiz sāk saimniekprogrammas tiltu ar RESP2; kad skriptā tiek izsaukts `redis.setresp(3)` / `server.setresp(3)`, saimniekprogrammas protokola versija tiek pārslēgta, un galu galā protokola atbilde tiek nosūtīta saskaņā ar paša savienojuma sarunāto versiju, pilnībā atbalstot RESP2 savienojuma RESP3 funkciju izpildi, kā arī RESP3 savienojuma RESP2 funkciju izpildi.

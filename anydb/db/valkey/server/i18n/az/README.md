# anydb_valkey_server

AnyDB Valkey(Redis) – vəziyyətsiz, çoxnüvəli serverdir; sorğuların idarə edilməsini, paylanmış `WATCH`/`MULTI`/`EXEC` əməliyyatlarını, seyrək sonsuz məntiqi verilənlər bazalarını (`u64`), çoxməstərli ACL-ləri və Pub/Sub klaster hadisə şinini öz üzərinə götürür.

## Bağlantı səviyyəli və skript səviyyəli protokol strategiyaları

- Müştəri portu standart olaraq RESP2 ilə xarici xidmət göstərir; `HELLO 2` / `HELLO 3` vasitəsilə dinamik keçidi dəstəkləyir və abunə rejimi əmrlərinin ağ siyahısını, bloklayıcı cavabları və push çərçivə formatlarını sinxron şəkildə uyğunlaşdırır.
- Server tərəfində Lua və Function idarəetmə yolları (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) standart olaraq hər dəfə RESP2 ilə host körpüsünü işə salır; skriptdə `redis.setresp(3)` / `server.setresp(3)` çağırıldıqda host protokol versiyası dəyişdirilir və nəticədə bağlantının öz razılaşdırılmış versiyasına uyğun protokol cavabı yazılır. Bu, RESP2 bağlantısının RESP3 funksiyalarını, RESP3 bağlantısının isə RESP2 funksiyalarını icra etməsini tam dəstəkləyir.

# anydb_valkey_lua

AnyDB Valkey(Redis) uyğunluqlu Lua 5.1 skriptləri və Valkey 9 Function iş zamanını dəstəkləyir; əməkdaşlıq əsaslı yığmasız/reyestrli asinxron virtual maşın vasitəsilə yaddaş əmrlərini idarə edir, sıfır işçi hovuzu və sıfır nüvələr arası bloklama ilə.

## Standart RESP2, `setresp(3)` isə RESP3-ü aktivləşdirir

- Yuxarı axın Valkey spesifikasiyalarına uyğun olaraq, hər bir `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, `FCALL_RO` çağırışı skriptin iş mühitini RESP2 ilə müstəqil şəkildə ilkinləşdirir; müştəri bağlantısı səviyyəsindəki protokol versiyasını nə miras alır, nə də çirkləndirir.
- Skript və Function daxilində eyni anda `redis` və `server` qlobal interfeys cədvəlləri qoşulur; `redis.setresp(3)` və ya `server.setresp(3)` vasitəsilə RESP3-ü aşkar şəkildə aktivləşdirmək mümkündür (istənilən vaxt `setresp(2)` çağıraraq RESP2-yə qayıtmaq da olar), sonrakı `call` / `pcall` və qaytarılan dəyərlər ən son protokol versiyasına uyğun ikitərəfli növ çevrilməsindən keçir.
- RESP3 rejimində `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` və `{ set = ... }` xüsusi növlərinin tam xəritələnməsi dəstəklənir; müştəriyə qaytarılarkən bağlantı sessiyasında razılaşdırılmış versiyaya uyğun olaraq avtomatik kodlaşdırılır və ya aşağı versiyaya uyğun şəkildə çıxışlanır.

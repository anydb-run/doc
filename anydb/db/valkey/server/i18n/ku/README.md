# anydb_valkey_server

AnyDB Valkey(Redis) serverê bêrewşê yê pir-hestî ye; belavkirina daxwazan, karûbarên belavkirî yên `WATCH`/`MULTI`/`EXEC`, pirtûkxaneyeke mantiqî ya tenik û bêdawî (`u64`), ACL-ên pir-xwedî û busa bûyerên koma Pub/Sub li ser xwe dikişîne.

## Stratejiyên protokola asta girêdanê û asta skriptê

- Porta xerîdar bi awayê bingehîn bi RESP2 xizmetê pêşkêş dike; guhertina dinîmîkî ya `HELLO 2` / `HELLO 3` piştgirî dike û bi awayekî hevdem lîsteya spî ya fermanên moda aboneyî, bersivên astengkirî û formata çarçoveyên şandina daneyan guncandiye.
- Rêyên birêvebirina Lua û Function-ê yên serverê (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) bi awayê bingehîn her carê pira hostê bi RESP2 dest pê dikin; dema skript `redis.setresp(3)` / `server.setresp(3)` bang dike, guhertoya protokola hostê diguherîne, û di dawiyê de li gorî guhertoya ku girêdan bi xwe danîye, bersiva protokola xetê dinivîse; bi temamî piştgirîya pêkanîna fonksiyonên RESP3 li ser girêdanên RESP2 û pêkanîna fonksiyonên RESP2 li ser girêdanên RESP3 dike.

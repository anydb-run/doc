# anydb_valkey_server

Seva isiyo na hali yenye viini vingi vya AnyDB Valkey(Redis), inayoshughulikia upangaji wa maombi, matukio ya `WATCH`/`MULTI`/`EXEC` yaliyosambazwa, maktaba za kimantiki zisizo na kikomo na zilizo katika nafasi pana (`u64`), ACL za watumiaji kadhaa, na busi ya matukio ya kundi la Pub/Sub.

## Sera za itifaki za kiwango cha muunganisho na kiwango cha skripti

- Kwa chaguo-msingi, bandari ya mteja hutoa huduma kwa RESP2, na inaunga mkono kubadilishwa kwa haraka kati ya `HELLO 2` / `HELLO 3` huku ikirekebisha pamoja orodha ya ruhusu ya amri za utaratibu wa usajili, majibu yaliyozuia, na maumbo ya fremu za utoaji.
- Njia za upangaji za Lua na Function kwenye seva (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) kwa chaguo-msingi zinaanza daraja lenye mwenyeji kwa RESP2 kila mara; skripti inapoitikia `redis.setresp(3)` / `server.setresp(3)`, toleo la itifaki ya mwenyeji hubadilishwa, na hatimaye majibu ya itifaki ya mtandao huandikwa kulingana na toleo lililokubalianwa na muunganisho mwenyewe, ikisaidia kikamilifu muunganisho wa RESP2 kutekeleza funksi za RESP3 na muunganisho wa RESP3 kutekeleza funksi za RESP2.

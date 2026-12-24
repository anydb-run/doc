# anydb_valkey_lua

AnyDB Valkey(Redis) inasiliana na skripti za Lua 5.1 na mazingira ya uendeshaji ya Valkey 9 Function; inategemea mashine bandia ya asinkroni ya ushirikiano isiyo na staki/arejista ili kuendesha amri za uhifadhi, bila hata thread pool moja wala kizuizi kati ya viini.

## Kwa chaguo-msingi, RESP2 na `setresp(3)` huiwezesha RESP3

- Kulinganisha na vigezo vya Valkey vya juu, kila mlio wa `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` na `FCALL_RO` huanzisha mazingira ya uendeshaji wa skripti kwa kujitegemea kwa kutumia RESP2, bila kurithi wala kuchafua toleo la protokoli la kiwango cha muunganisho wa mteja.
- Ndani ya skripti na Function, jedwali la viungio vya jumla vya `redis` na `server` hupachikwa kwa wakati mmoja; RESP3 inaweza kuwekwa waziwazi kwa kutumia `redis.setresp(3)` au `server.setresp(3)` (na `setresp(2)` inaweza kuitwa wakati wowote ili kurudi), kisha `call` / `pcall` zinazofuata pamoja na thamani zilizorudishwa hufanya ubadilishaji wa aina wa pande zote kulingana na toleo jipya zaidi la protokoli.
- Katika hali ya RESP3, inasaidia uendeshaji kamili wa aina maalumu kama `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` na `{ set = ... }`; zinaporudishwa kwa mteja, huziandika upya waziwazi au huzishusha kiwango kulingana na toleo lililokubaliana katika kikao cha muunganisho.

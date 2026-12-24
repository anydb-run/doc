# anydb_valkey_server

AnyDB Valkey(Redis) toestandlose, veelkernbediener wat versoekbeplanning, verspreide `WATCH`/`MULTI`/`EXEC`-transaksies, ’n dun, eindelose logiese databasis (`u64`), ACL vir meervoudige huurders en ’n Pub/Sub-klusterevenementebus bedien.

## Protokolstrategieë op verbindings- en skriptvlak

- Kliëntpoorte bedien standaard eksterne kliënte met RESP2 en ondersteun dinamiese omskakeling tussen `HELLO 2` / `HELLO 3`, terwyl die witlys van opdragte vir intyksmodus, geblokkeerde antwoorde en stootraamformate sinchronies aangepas word.
- Die bediener se Lua- en Function-beplanningspaaie (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) begin standaard elke keer met ’n RESP2-gashospitaalbrug. Wanneer ’n skript `redis.setresp(3)` / `server.setresp(3)` aanroep, skakel die gashospitaal na die ooreenstemmende protokolweergawe. Uiteindelik word die protokolantwoord oor die verbinding geskryf volgens die verbinding se eie onderhandelde weergawe, wat volle ondersteuning bied vir RESP2-verbindings wat RESP3-funksies uitvoer asook vir RESP3-verbindings wat RESP2-funksies uitvoer.

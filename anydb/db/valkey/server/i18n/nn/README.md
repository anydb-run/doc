# anydb_valkey_server

AnyDB Valkey(Redis) er ein statless fleirkjerne tenarside som bær førespørselsfordeling, distribuerte `WATCH`/`MULTI`/`EXEC`-transaksjonar, glissante uendelege logiske databasar (`u64`), fleirtenant-ACL-ar og ein Pub/Sub-klusterhendingsskinne.

## Protokollstrategiar på tilkoplings- og skriptnivå

- Klientporten tilbyr som standard tenester over RESP2 og støttar dynamisk skifte mellom `HELLO 2` / `HELLO 3`, samt synkron tilpassing av kommandokvitlistene i abonnementsmodus, blokkerande svar og push-rammeformat.
- Tenarsidas fordelingsvegar for Lua og Function (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) startar som standard kvar gong ein vertsbro over RESP2. Når skriptet kallar `redis.setresp(3)` / `server.setresp(3)`, bytst vertsprotokollversjonen, og til slutt skrivst protokollsvara ut i samsvar med den versjonen tilkoplinga sjølv har forhandla fram – med full støtte for at RESP2-tilkoplingar køyrer RESP3-funksjonar og at RESP3-tilkoplingar køyrer RESP2-funksjonar.

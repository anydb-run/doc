# anydb_valkey_server

AnyDB Valkey(Redis) er en tilstandsfri flerkjerne-tjener som håndterer forespørselsfordeling, distribuerte `WATCH`/`MULTI`/`EXEC`-transaksjoner, sparsomme logiske databaser med ubegrenset kapasitet (`u64`), flerleietakere ACL og Pub/Sub-klusterhendelsesbuss.

## Protokollstrategier på forbindelses- og skriptnivå

- Klientportene tilbyr som standard tjeneste over RESP2, med støtte for dynamisk bytte mellom `HELLO 2` / `HELLO 3`, og synkront tilpassing av hvitlisten for kommandoer i abonnementsmodus, blokkerende svar og push-rammeformat.
- Tjenerens planleggingsstier for Lua og funksjoner (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) starter som standard vertsbryggen med RESP2 for hver kjøring. Når skriptet kaller `redis.setresp(3)` / `server.setresp(3)`, byttes vertens protokollversjon, og protokollresponsene skrives til slutt ut i samsvar med forbindelsens egen forhandlede versjon, med full støtte for at RESP2-forbindelser kan utføre RESP3-funksjoner og at RESP3-forbindelser kan utføre RESP2-funksjoner.

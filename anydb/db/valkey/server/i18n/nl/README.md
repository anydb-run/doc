# anydb_valkey_server

AnyDB Valkey(Redis) stateless multi-core server; verwerkt verzoekdispatch, gedistribueerde `WATCH`/`MULTI`/`EXEC`-transacties, een ijle oneindige logische database (`u64`), multi-tenant ACL en Pub/Sub-cluster-eventbus.

## Protocolbeleid op verbindings- en scriptniveau

- Clientpoorten dienen standaard via RESP2 naar buiten toe; dynamische schakeling tussen `HELLO 2` / `HELLO 3` wordt ondersteund, met synchrone aanpassing van de commandowhitelist in abonnementsmodus, blokkerende antwoorden en het push-frameformaat.
- De server-side Lua- en Function-uitvoeringspaden (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) starten standaard per aanroep een hostbridge via RESP2. Wanneer een script `redis.setresp(3)` / `server.setresp(3)` aanroept, wordt de hostprotocolversie omgeschakeld. Uiteindelijk wordt de draadprotocolrespons geschreven volgens de door de verbinding zelf onderhandelde versie, waardoor volledig wordt ondersteund dat een RESP2-verbinding RESP3-functies uitvoert en een RESP3-verbinding RESP2-functies uitvoert.

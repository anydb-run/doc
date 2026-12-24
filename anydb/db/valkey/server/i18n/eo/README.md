# anydb_valkey_server

AnyDB Valkey(Redis) senstata plurkerna servilo, kiu traktas petan disdon, distribuitajn `WATCH`/`MULTI`/`EXEC`-transakciojn, maldensan senfinan logikan databazon (`u64`), plurtenantajn ACL-ojn kaj Pub/Sub-grupoan eventan buson.

## Protokolaj strategioj sur konekta kaj skripta nivelo

- Klientaj havenoj defaŭlte servas eksteren per RESP2, subtenante dinamikan ŝanĝon inter `HELLO 2` / `HELLO 3` kaj samtempe adaptante la abonan reĝimon, komandoblankliston, blokajn respondojn kaj formaton de puŝkadroj.
- La servila Lua- kaj Function-disdonvojo (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) defaŭlte ĉi-foje lanĉas la gastan ponton per RESP2; kiam skripto vokas `redis.setresp(3)` / `server.setresp(3)`, oni ŝanĝas la gastigan protokolverson, kaj fine la liniaj protokolorspondoj estas elskribitaj laŭ la de la konekto mem interkonsentita versio, plene subtenante RESP2-konektojn ekzeksantajn RESP3-funkciojn kaj RESP3-konektojn ekzeksantajn RESP2-funkciojn.

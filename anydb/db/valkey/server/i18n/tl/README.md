# anydb_valkey_server

Stateless multi-core server na AnyDB Valkey(Redis), nag-aasikaso sa request scheduling, distributed `WATCH`/`MULTI`/`EXEC` transactions, sparse at walang hanggan na logical database (`u64`), multi-tenant ACL, at Pub/Sub cluster event bus.

## Mga patakaran sa protocol sa antas ng koneksyon at antas ng script

- Sa default, ang port ng client ay nagsisilbi sa labas gamit ang RESP2, sumusuporta sa dynamic na paglipat ng `HELLO 2` / `HELLO 3` at sabay na ina-adapt ang command whitelist para sa subscription mode, blocking replies, at format ng push frame.
- Ang mga scheduling path sa server para sa Lua at Function (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) ay sa default bawat beses nagsisimula ang host bridge gamit ang RESP2; kapag tinawag sa script ang `redis.setresp(3)` / `server.setresp(3)`, lilipatan ang bersyon ng protocol ng host, at sa huli ay isusulat ang wire protocol response ayon sa napagkasunduang bersyon ng koneksyon mismo. Buong-ganap nitong sinasakyan ang pagpapatakbo ng RESP3 function sa RESP2 na koneksyon, at ang pagpapatakbo ng RESP2 function sa RESP3 na koneksyon.

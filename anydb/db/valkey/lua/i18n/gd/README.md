# anydb_valkey_lua

Tha AnyDB Valkey (Redis) co-chòrdail ri sgriobtaichean Lua 5.1 agus àrainneachd-ruith Valkey 9 Function; stèidhichte air inneal-fhìor-àrd-ìosal (VM) àsbhainteach, co-obrachail, gun stàck no stèidhichte air clàran, a stiùireas òrdughan stòraidh — gun phoilean-snàithleanan agus gun bhacadh thar chridheachan.

## Mar àbhaist, RESP2; agus `setresp(3)` a' comasachadh RESP3

- A rèir riaghailtean Valkey tùsail, airson gach gairm `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` no `FCALL_RO`, thèid àrainneachd-ruith na sgriobt a thòiseachadh gu neo-eisimeileach le RESP2, gun dreach protacail ìre-ceangail an neach-dèiligidh a ghabhail seachad no a thruailleadh.
- Taobh a-staigh sgriobtaichean agus Function, tha clàran-eadar-aghaidh coitcheann `redis` agus `server` air an ceangal aig an aon àm; faodar RESP3 a chomasachadh gu follaiseach le `redis.setresp(3)` no `server.setresp(3)` (agus faodar `setresp(2)` a ghairm uair sam bith airson tilleadh), agus an uair sin thèid `call` / `pcall` agus na luachan-air-ais a rùladh a rèir an dreach protacail as ùire airson tionndadh dà-thaobhach seòrsaichean.
- Ann am modh RESP3, tha mapadh iomlan air nan seòrsaichean sònraichte `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` agus `{ set = ... }` air a chumasachadh; nuair a thèid iad a thilleadh chun an neach-dèiligidh, thèid an còdachadh gu fèin-obrachail no an ìsleachadh a rèir an dreach a chaidh aontaichidh airson an t-suidheachain-cheangail.

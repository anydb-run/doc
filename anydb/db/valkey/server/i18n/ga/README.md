# anydb_valkey_server

Seirbhís ilchroí gan staid AnyDB Valkey (Redis), a láimhseálann socrú iarratas, trasdorn `WATCH`/`MULTI`/`EXEC` dáileaithe, leabharlanna loighciúla spártha gan teorainn (`u64`), ACL il-iascánach agus bus imeachtaí comhpháirteach Pub/Sub.

## Straitéisí prótacail ar leibhéal an nasc agus ar leibhéal na scripte

- Mar rogha réamhshocraithe, cuireann port an chlainte seirbhís amach trí RESP2; tacaítear le hathrú dinimiciúil idir `HELLO 2` / `HELLO 3` agus le cothromú le líonra, le liostaí bána oird modh fo-aiscribhneoireachta, le freagraí bacacha agus le formáidí frámaí seolta.
- Ar na bealaí socrúcháin Lua agus Function an fhreastalaí (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`), tosóidh an droichead óstáin de ghnáth le RESP2 gach uair; nuair a ghlaochann an script ar `redis.setresp(3)` / `server.setresp(3)`, athraítear leagan prótacail an óstáin, agus scríobhtar an freagra prótacail ar an líne de réir an leagain a chomhaontaigh an nasc féin. Tacaítear go hiomlán le naisc RESP2 feidhmeanna RESP3 a rith agus le naisc RESP3 feidhmeanna RESP2 a rith.

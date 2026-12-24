# anydb_valkey_lua

Tá rith am Lua 5.1 aonchomhghluaiseach le Valkey(Redis) agus rith am Function Valkey 9 ag AnyDB, bunaithe ar mheaisín fhíorúil asioncronach comhoibríoch gan stack/nótaí a rialaíonn orduithe stórála, gan aon fhoireann snáithíní agus gan aon bhac idir chroíthe.

## De ghnáth RESP2, agus cumasaítear RESP3 le `setresp(3)`

- Agus caighdeán uasruthaithe Valkey á leanúint, tionscnaítear timpeallacht rith scéil go neamhspleách le RESP2 do gach glaoch `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, `FCALL_RO`; ní dhéantar leagan prótacail leibhéal nasc an chliaint a oidhreachta ná a thruailliú.
- Leagtar an dá thábla idirghníomhaíochta uilíoch `redis` agus `server` go comhuaineach laistigh de scriptí agus de Function; is féidir RESP3 a chumasú go foirmiúil le `redis.setresp(3)` nó `server.setresp(3)` (agus is féidir `setresp(2)` a ghlaonnadh tráth ar bith chun filleadh ar RESP2), agus ansin déantar aistriú dhá threo ar na cineálacha ar `call` / `pcall` agus ar na luachanna ar ais de réir an leagain prótacail is déanaí.
- I mód RESP3, tacaítear le mapáil iomlán na gcineálacha speisialta `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` agus `{ set = ... }`; nuair a sheoltar iad ar ais chuig an gcliant, déantar iad a chódú go huathoibríoch nó a ísleáil de réir an leagain a comhaontaíodh i seisiún an naisc.

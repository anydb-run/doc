# anydb_valkey_proto

Pàcag cridhe còdachaidh is de-chòdachaidh pròtacal loidhne AnyDB Valkey (Redis), a' toirt seachad sgrùdadh frèam RESP2/RESP3 sruthail gun chopa, structaran meata-dàta airson 451 òrdugh, agus sgrìobhadair freagairt ioma-sgìreachd.

## Co-dhùnaidh pròtacail agus co-chòrdadh bunaiteach ri RESP2

- Tha ceanglaichean cliant ùra is gairmean sgrìobhainn taobh a-staigh a' gabhail RESP2 mar phròtacal tòiseachaidh bunaiteach, agus thathar a' tionndadh sgìreachd a' cheangail tro `HELLO 2` / `HELLO 3` is `RESET`.
- Tha `ScriptReply` is an eadar-aghaidh sgrìobhaidh freagairt a' toirt a-steach riaghailtean làn ìsleachaidh RESP2: ann an seiseanan RESP2, thathar a' sgrìobhadh gu fèin-ghluaiseach luachan falamh, buillean, àireamhan dà-shuidheachaidh, mapaichean, cruinneachaidhean, puist is sreathan le caractar fa-leth bho RESP3 mar `$ -1`, `:1 / :0`, sreathan bulk is suimean rèidh, a rèir riaghailtean Valkey 9.2.
- Tha òrdughan is luchadan paramadair air an cumail gu sàbhailte binnear (mar sheòrsa `&[u8]` tùsail), gun fhorsachadh gu UTF-8 no gearradh charactaran.

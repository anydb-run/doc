# anydb_valkey_server

AnyDB Valkey (Redis) — frithealaiche ioma-chridhe gun staid, a' giùlan stiùireadh iarrtasan, gnothaichean sgaoilte `WATCH`/`MULTI`/`EXEC`, leabhar-lògain loidsigeach sgaoilte gun chrìoch (`u64`), ACL ioma-chliant agus bus thachartasan clùinste Pub/Sub.

## Poileasaidhean pròtacail aig ìre a' cheangail agus aig ìre sgriobt

- Bidh port an neach-dèiligidh a' frithealadh a-mach le RESP2 mar àbhaist, a' toirt taic do ghluasad dinimigeach eadar `HELLO 2` / `HELLO 3` agus a' gabhail a-steach gu co-ionann ri liosta geal òrdughan ann am modh foillseachaidh, freagairtean bacadh agus cruth frèama puist.
- Slighean stiùiridh Lua agus Function an fhrithealaiche (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) a' tòiseachadh drochaid an àrd-ùrlair le RESP2 gach turas mar àbhaist; nuair a ghairmid an sgriobt `redis.setresp(3)` / `server.setresp(3)`, thèid an tionndadh pròtacail an àrd-ùrlair atharrachadh, agus aig a' cheann thall thèid am freagairt pròtacail a sgrìobhadh a rèir an tionndaidh a rèiteach an ceangail fhèin, a' toirt làn-taic do cheanglaichean RESP2 a' ruith gnìomhan RESP3 agus do cheanglaichean RESP3 a' ruith gnìomhan RESP2.

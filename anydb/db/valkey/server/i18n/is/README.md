# anydb_valkey_server

AnyDB Valkey(Redis) er ástandslaust fjölkyrnusérver, sem ber beiðniráðstöfun, dreifðar `WATCH`/`MULTI`/`EXEC` viðskiptir, þrúnntan óendanlegan rökfræðilegan gagnagrunn (`u64`), fleiri leigjendur ACL og Pub/Sub klöstraviðburðasiðu.

## Samskiptareglur á tengingar- og skriftastigi

- Viðmót viðskiptavinars veitir sem standard RESP2-þjónustu út, styður dynamíska skiptingu milli `HELLO 2` / `HELLO 3` og aðlaga jafnframt leyfislista skipana í tilskilningsham, stöðvað svör og form stýriðarsendra.
- Leiðir sérversins til að ráðstafa Lua- og Function-skriptum (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) starta sem standard í hverju skipti vertbrú með RESP2. Þegar skriptið kallar `redis.setresp(3)` / `server.setresp(3)` er samskiptaversión vertbrúarinnar skipt, og að lokum er svarið skrifuð út yfir netið í samræmi við samskiptaversión sem tengingin sjálf samþykkti. Þetta styður að fullu að RESP2-tenging keyri RESP3-fall og að RESP3-tenging keyri RESP2-fall.

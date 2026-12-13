# anydb_valkey_server

Gwasanaethwr aml-gronyn di-drefn AnyDB Valkey(Redis), sy'n ymdrin â threfnu gofynion, trafordion gwasgaredig `WATCH`/`MULTI`/`EXEC`, llyfrgelloedd rhesymegol gwasgaredig anfeidrol (`u64`), ACL aml-denant a bus digwyddiadau clwstwr Pub/Sub.

## Polisi protocol ar lefel cysylltiad a lefel sgript

- Mae porth y cleient yn gwasanaethu allanol ar RESP2 yn ddiofyn, gan gefnodi newid deinamig rhwng `HELLO 2` / `HELLO 3` a chyfateb yn gydamserol â rhestr gwyn gorchymynion modd tanysgrifio, atebion blocio a fformat ffrâm hysbysu.
- Mae llwybrau trefnu Lua a Function y gwasanaethwr (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) yn lansio'r bont host ar RESP2 bob tro yn ddiofyn; pan fydd y sgript yn galw `redis.setresp(3)` / `server.setresp(3)`, mae fersiwn protocol y host yn cael ei newid, ac yn y pen draw mae ymateb protocol y rhwydwaith yn cael ei ysgrifennu yn ôl fersiwn gytuniadol y cysylltiad ei hun, gan gefnogi'n llawn cysylltiadau RESP2 yn gweithredu ffwythiannau RESP3 a chysylltiadau RESP3 yn gweithredu ffwythiannau RESP2.

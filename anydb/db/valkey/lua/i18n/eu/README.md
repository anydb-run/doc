# anydb_valkey_lua

AnyDB Valkey(Redis) konpatiblea da Lua 5.1 scriptuekin eta Valkey 9 Function runtimearekin; kolaboratibo, stack-erik gabeko eta erregistro-oinarrituko makina birtual asinkrono baten bidez abiarazten ditu biltegiratze-komandoak, thread-pulokerik eta nukleoarteko blokeorik gabe.

## Lehenetsita RESP2; `setresp(3)`-k RESP3 aktibatzen du.

- Goien-ko Valkey espezifikazioarekin bat etorriz, `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` eta `FCALL_RO` deialdi bakoitzak bereziki RESP2 bidez hasitzen du scriptaren exekuzio-ingurunea, bezeroaren konexio-mailako protokolo-bertsiorik oinordetzan hartu edo kutsatu gabe.
- Scripten eta Function-en barruan `redis` eta `server` interfaze globalen taulak biak muntatzen dira aldi berean; `redis.setresp(3)` edo `server.setresp(3)` bidez RESP3 modu esplizitu aktiba daiteke (edo, edozein unetan, `setresp(2)` deituta RESP2-ra itzuli daiteke). Ondorengo `call` / `pcall` deialdiek eta itzulketek protokolo-bertsio berriaren arabera bi noranzkoetako mota-bihurketa egiten dute.
- RESP3 moduan, `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` eta `{ set = ... }` mota berezi guztien mapaketa onartzen da; bezeroari itzultzean, konexio-sesioan negoziatutako bertsioaren arabera automatikoki kodetu edo txikiagoa den irteera egin behar da.

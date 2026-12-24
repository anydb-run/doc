# anydb_valkey_server

AnyDB Valkey (Redis) je brezstanjski večjedrni strežnik, ki skrbi za razporejanje zahtev, porazdeljene transakcije `WATCH`/`MULTI`/`EXEC`, redke neomejene logične baze (`u64`), ACL za več najemnikov ter Pub/Sub grozdno dogodkovno vodilo.

## Protokolne politike na ravni povezave in skriptov

- Odjemaljska vrata privzeto ponujajo zunanjo storitev prek RESP2 ter podpirajo dinamični preklop med `HELLO 2` / `HELLO 3` s sinhronizirano prilagoditvijo belega seznama ukazov v naročniškem načinu, odgovora ob blokiranju in formata poslatih okvirjev.
- Poti razporejanja Lua in funkcij na strežniku (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) privzeto vsakič zagnajo gostiteljski most prek RESP2; ko skript prek `redis.setresp(3)` / `server.setresp(3)` preklopi gostiteljsko različico protokola, se končni odgovor izpiše glede na različico, dogovorjeno za posamezno povezavo, s polno podporo izvajanja funkcij RESP3 prek povezav RESP2 in funkcij RESP2 prek povezav RESP3.

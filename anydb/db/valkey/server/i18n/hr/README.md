# anydb_valkey_server

AnyDB Valkey(Redis) poslužitelj bez stanja s više jezgri, podržava raspoređivanje zahtjeva, distribuirane `WATCH`/`MULTI`/`EXEC` transakcije, rijetke beskonačne logičke baze (`u64`), ACL za više najamnika i Pub/Sub klustersku sabirnicu događaja.

## Protokolne politike na razini veze i skripte

- Klijentski port zadano pruža uslugu vanjskim klijentima putem RESP2, podržava dinamičko prebacivanje između `HELLO 2` / `HELLO 3` te sinkronizirano prilagođavanje bijele liste naredbi za pretplatnički način, blokirajućih odgovora i formata push okvira.
- Putanje raspoređivanja Lua skripti i funkcija na poslužitelju (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) zadano pri svakom pozivu pokreće most domaćina s RESP2; kada skripta pozove `redis.setresp(3)` / `server.setresp(3)`, mijenja se verzija protokola domaćina, a na kraju se odgovor kabelskog protokola ispisuje prema verziji koju je sama veza dogovorila. Time se u potpunosti podržava izvršavanje RESP3 funkcija preko RESP2 veze te izvršavanje RESP2 funkcija preko RESP3 veze.

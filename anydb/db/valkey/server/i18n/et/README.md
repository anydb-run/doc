# anydb_valkey_server

AnyDB Valkey (Redis) on staatusevaba mitmenoomne serveripool, mis toetab taotluste jaotamist, hajutatud `WATCH`/`MULTI`/`EXEC` transaktsioone, hõredaid lõputuid loogilisi andmebaase (`u64`), mitmeüürniku ACL-i ning Pub/Sub klastrisündmuste bussi.

## Ühenduse- ja skriptitaseme protokollistrateegiad

- Klientport serveerib vaikimisi väljapoole RESP2 kaudu ja toetab dünaamilist lülitamist `HELLO 2` / `HELLO 3` vahel ning sünkroonselt kohandab tellimusterežiimi käsuliste valgenimekirja, blokeerivate vastuste ja edastuskaadrite vormingut.
- Serveripoolne Lua ja Function juhtimisteed (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) käivitavad vaikimisi iga kord RESP2 abil võõrustaja silla; kui skript kutsub `redis.setresp(3)` / `server.setresp(3)`, lülitatakse võõrustaja protokolli versioon ümber ning lõpuks kirjutatakse võrguprotokolli vastus ühenduse enda läbiräägitud versiooni järgi, toetades täielikult nii RESP2 ühendusega RESP3 funktsioonide täitmist kui ka RESP3 ühendusega RESP2 funktsioonide täitmist.

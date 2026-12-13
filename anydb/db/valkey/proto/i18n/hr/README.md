# anydb_valkey_proto

AnyDB Valkey(Redis) paket za kodiranje i dekodiranje linijskog protokola; omogućuje strimiranje s nulom kopiranja okvira RESP2/RESP3, strukturu metapodataka za 451 naredbu te pisac odgovora za više verzija.

## Pregovaranje protokola i zadana kompatibilnost s RESP2-om

- Pri novim klijentskim vezama i internim pozivima skripti kao zadani početni protokol koristi se RESP2, a verzija veze mijenja se naredbama `HELLO 2` / `HELLO 3` i `RESET`.
- `ScriptReply` i koder odgovora sadrže ugrađena potpuna pravila za pad na RESP2: prazne vrijednosti, booleove, brojevi dvostruke preciznosti, mape, skupovi, poruke i doslovne niske iz RESP3-a u RESP2 sesiji automatski se zapisuju prema pravilima Valkeyja 9.2 kao `$ -1`, `:1 / :0`, bulk niske i ravni nizovi.
- Naredbe i podaci parametara uvijek ostaju binarno sigurni (izvorni `&[u8]` rezovi), bez prisilnog pretvaranja u UTF-8 ili obrezivanja znakova.

# anydb_valkey_proto

Osnovni paket za koderanje i dekoderanje linijskog protokola AnyDB Valkey(Redis); pruža strimovanje bez kopiranja za analizu RESP2/RESP3 kadrova, metastrukture za 451 komandu i pisare odgovora za više verzija.

## Pregovori o protokolu i podrazumevana kompatibilnost sa RESP2

- Nova klijentska povezivanja i interni pozivi skripti jednoliko koriste RESP2 kao podrazumni početni protokol, a verzija veze se prebacuje pomoću `HELLO 2` / `HELLO 3` i `RESET`.
- `ScriptReply` i enkoder odgovora imaju ugrađena potpuna pravila za povlačenje na RESP2: prazne vrednosti, bojeve, brojevi dvostruke preciznosti pokretnog zareza, mape, skupovi, potisnute vrednosti i doslovni nizovi znakova iz RESP3 u RESP2 sesiji se automatski zapisuju prema pravilima Valkey 9.2 kao `$ -1`, `:1 / :0`, grupisani niz znakova i ravni nizovi.
- Tereti komandi i argumenata uvek ostaju bezbedni za binarne podatke (izvorni `&[u8]` rezovi), bez prisilne konverzije u UTF-8 ili odsecanja znakova.

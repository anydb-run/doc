# anydb_valkey_server

AnyDB Valkey(Redis) egoera gabeko nukleo anitzeko zerbitzaria; eskaeren programazioa, `WATCH`/`MULTI`/`EXEC` transakzio banatuak, liburutegi logiko urrun eta infinituak (`u64`), hainbat arandako ACLak eta Pub/Sub sareko gertaeren busa kudeatzen ditu.

## Konexio-mailako eta eskuizkutu-mailako protokolo-politikak

- Bezeroen ataka, berez, RESP2 bidez aritzen da kanporantz; `HELLO 2` / `HELLO 3` bidez dinamikoki aldatzeko aukera ematen du, eta aldi berean egokitzen ditu harpidetza-moduko komandoen zerrenda onartua, erantzun blokeatzeak eta bidalketa-marken formatua.
- Zerbitzariaren Lua eta Function programazio-bideek (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`), berez, RESP2 bidezko ostatu-zubia abiarazten dute bakoitzean; eskuizkutuak `redis.setresp(3)` / `server.setresp(3)` deitzen duenean, ostatuaren protokolo-bertsioa aldatzen da, eta azkenean konexioak berariaz negoziatutako bertsioaren arabera idazten da lerroko protokoloaren erantzuna, RESP2 konexio batek RESP3 funtzioak exekutatzea eta RESP3 konexio batek RESP2 funtzioak exekutatzea erabat onartuz.

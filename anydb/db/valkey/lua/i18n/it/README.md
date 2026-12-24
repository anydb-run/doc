# anydb_valkey_lua

AnyDB Valkey (Redis) è compatibile con gli script Lua 5.1 e con il runtime Valkey 9 Function; si basa su una VM asincrona cooperativa, stackless e basata su registri, per pilotare i comandi di archiviazione, con zero thread pool e zero blocchi tra core.

## Per impostazione predefinita RESP2; `setresp(3)` abilita RESP3

- In conformità alle specifiche upstream di Valkey, ogni chiamata a `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` o `FCALL_RO` inizializza in modo indipendente l'ambiente di esecuzione dello script tramite RESP2, senza ereditare né contaminare la versione del protocollo a livello di connessione del client.
- All'interno di script e Function sono montate contemporaneamente le tabelle di interfacce globali `redis` e `server`; è possibile abilitare esplicitamente RESP3 tramite `redis.setresp(3)` o `server.setresp(3)` (oppure richiamare `setresp(2)` in qualsiasi momento per tornare indietro). Le successive chiamate `call` / `pcall` e i valori di ritorno eseguiranno la conversione bidirezionale dei tipi in base all'ultima versione del protocollo.
- In modalità RESP3 sono supportate le mappature complete dei tipi speciali: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` e `{ set = ... }`; al momento della restituzione al client, i dati vengono codificati automaticamente o declassati in base alla versione negoziata dalla sessione di connessione.

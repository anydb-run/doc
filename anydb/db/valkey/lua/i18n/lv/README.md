# anydb_valkey_lua

AnyDB Valkey (Redis) ir saderīgs ar Lua 5.1 skriptiem un Valkey 9 Function izpildlaiku, izmantojot kooperatīvu bezsteku/reģistrēta asinhrono virtuālo mašīnu glabāšanas komandu vadīšanai — bez pavedienu pulkiem un bez blokēšanas starp kodoliem.

## Pēc noklusējuma RESP2, un `setresp(3)` iespējo RESP3

- Saskaņā ar augšupstrāves Valkey specifikāciju katrs `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, `FCALL_RO` izsaukums neatkarīgi inicializē skripta izpildvides vidi ar RESP2, neņemt ne aizsārņot klienta savienojuma līmeņa protokola versiju.
- Gan skriptā, gan Function iekšienē vienlaikus tiek piesaistītas globālās saskarnes tabulas `redis` un `server`; ar `redis.setresp(3)` vai `server.setresp(3)` var skaidri iespējot RESP3 (jebkurā brīdī var izsaukt `setresp(2)`, lai atgrieztos atpakaļ), un tālākie `call` / `pcall` izsaukumi un to atgrieztās vērtības tiek abpusēji tipveidā konvertēti atbilstoši jaunākajai protokola versijai.
- RESP3 režīmā tiek atbalstīta pilnīga īpašo tipu kartēšana: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` un `{ set = ... }`; atgriežot rezultātu klientam, tas tiek automātiski kodēts vai lejupejoši pārveidots atbilstoši savienojuma sesijā sarunātajai versijai.

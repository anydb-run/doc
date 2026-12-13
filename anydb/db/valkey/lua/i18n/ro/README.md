# anydb_valkey_lua

AnyDB Valkey(Redis) este compatibil cu scripturile Lua 5.1 și cu timpul de rulare Valkey 9 Function, bazat pe o mașină virtuală asincronă colaborativă, fără stivă/înregistrări, pentru a conduce comenzile de stocare, cu zero grupuri de fire de execuție și zero blocări între nuclee.

## În mod implicit RESP2; `setresp(3)` activează RESP3

- Aliniat la specificația upstream Valkey, fiecare apel `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, `FCALL_RO` inițializează independent mediul de rulare al scriptului cu RESP2, fără a moșteni sau a contamina versiunea de protocol la nivel de conexiune a clientului.
- Scripturile și Function-urile montează simultan tabelele de interfețe globale `redis` și `server`; se poate activa explicit RESP3 prin `redis.setresp(3)` sau `server.setresp(3)` (sau se poate comuta oricând înapoi prin `setresp(2)`), iar apelurile ulterioare `call` / `pcall` și valorile returnate execută conversia bidirecțională a tipurilor conform celei mai recente versiuni de protocol.
- În modul RESP3 sunt suportate toate mapările de tipuri speciale: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` și `{ set = ... }`; la returnarea către client se efectuează codificarea automată sau retrogradarea în funcție de versiunea negociată a sesiunii de conexiune.

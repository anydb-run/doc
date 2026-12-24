# anydb_valkey_lua

Az AnyDB kompatibilis a Valkey (Redis) Lua 5.1 szkriptjeivel és a Valkey 9 Function futtatókörnyezetével; együttműködő, veremmentes/regiszteralapú aszinkron virtuális géppel hajtja végre a tárolóparancsokat, null munkafüzettel és null magokon átívelő blokkolással.

## Alapértelmezett RESP2, a `setresp(3)` pedig RESP3-t engedélyez

- A felülvizsgált Valkey-specifikáció alapján minden `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` és `FCALL_RO` hívás függetlenül RESP2-vel inicializálja a szkript futtatókörnyezetét, anélkül, hogy örökölné vagy szennyezné a klienscsatlakozás szintjén érvényes protokollverziót.
- A szkriptek és a Functionok belsőleg egyszerre csatolják a `redis` és a `server` globális interfésztáblázatát; RESP3 explicit módon a `redis.setresp(3)` vagy a `server.setresp(3)` hívással engedélyezhető (tetszőlegesen `setresp(2)`-vel visszakapcsolható), az ezt követő `call` / `pcall` hívások és visszatérési értékek pedig a legfrissebb protokollverzió szerint végeznek kétpólusú típusátalakítást.
- RESP3 módban a `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` és `{ set = ... }` speciális típusok teljes leképezése támogatott; a kliensnek való visszaküldéskor a csatlakozási munkamenetben megegyezett verzió alapján automatikusan kódolva vagy lealacsonyítva kerülnek továbbításra.

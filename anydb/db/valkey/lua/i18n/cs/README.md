# anydb_valkey_lua

AnyDB Valkey (Redis) je kompatibilní se skripty Lua 5.1 a runtimeem Valkey 9 Function; příkazy ukládání dat řídí kooperativní asynchronní virtuální stroj bez stohu/registru, s nulovým thread poolu a nulovým blokováním mezi jádry.

## Výchozí je RESP2; `setresp(3)` zapne RESP3

- V souladu se specifikací upstream Valkey se při každém volání `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` či `FCALL_RO` spouštěcí prostředí skriptu nezávisle inicializuje pomocí RESP2 – nepřebírá ani neznečišťuje protokolovou verzi na úrovni klientova spojení.
- Uvnitř skriptů i Function jsou současně namontovány globální rozhraní `redis` i `server`; RESP3 lze explicitně zapnout přes `redis.setresp(3)` nebo `server.setresp(3)` (případně kdykoli zavolat `setresp(2)` pro přepnutí zpět), následná volání `call` / `pcall` i návratové hodnoty se pak podrobí obousměrné konverzi typů dle nejnovější protokolové verze.
- V režimu RESP3 je podporováno úplné mapování speciálních typů `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` i `{ set = ... }`; při vracení hodnoty klientovi se výstup automaticky zakóduje či převede na nižší verzi dle verze dohodnuté v daném spojení.

# anydb_valkey_lua

AnyDB Valkey(Redis) lihevhatî ye bi skriptên Lua 5.1 û dema xebatandina Function a Valkey 9; fermanên depokirinê ji hêlê makîneyeke virtual a asînkron a hevkarî-bê-stack/registar ve tên meşandin; koma xetên xebatandinê sifir û astengkirina nav-kerne sifir e.

## Bi awayê standard RESP2 ye, û bi `setresp(3)` RESP3 tê çalak kirin

- Li gorî standarda Valkey ya jorîn, her bangkirina `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, `FCALL_RO` bi awayekî serbixwe hawîrdora skriptê bi RESP2 dest pê dike; guhertoya protokolê ya asta girêdana xerîdar ne mîras digire û ne jî wê qirêj dike.
- Di hundirê skript û Function de her du tabloyên navgirtî yên `redis` û `server` bi hev re tên girêdan; bi `redis.setresp(3)` an `server.setresp(3)` dikare RESP3 bi awayekî eşkere were çalak kirin (her wiha her dem `setresp(2)` were bangkirin da ku vegere), û paşê `call` / `pcall` û nirxên vegerandî li gorî guhertoya herî nû ya protokolê bi awayekî dualî tên veguherandin.
- Di moda RESP3 de hemû têkiliyên cureyên taybet ên `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` û `{ set = ... }` tên piştgirîkirin; dema ji bo xerîdar tên vegerandin, bi awayekî xweber li gorî guhertoya lihevhatî ya civîna girêdanê tên kodkirin an jî wekî derxistina daxilbûyî tên derxistin.

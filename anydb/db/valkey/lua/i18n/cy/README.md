# anydb_valkey_lua

Mae AnyDB Valkey (Redis) yn gydnaws â sgriptiau Lua 5.1 a weithredydd Function Valkey 9, wedi'i seilio ar feichin rhithwir asyncron cydweithredol di-stac/neu greigistru i arwain gorchymion storio, gyda dim poel hrenneu a dim rhwystru rhwng craichau.

## Yn ddiofyn RESP2; `setresp(3)` yn galluoglu RESP3

- Yn cyfateb i sefydliad Valkey ar y gornel, mae pob alwad i `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, `FCALL_RO` yn cynyddu amgylchedd gweithrediad y sgript yn annibynnol gyda RESP2, heb etifeddu na halogi fersiwn protocol lefel cysylltiad y cleient.
- Y tu mewn i sgriptiau a Function, caiff tablau rhyngwyneud cyffredinol `redis` a `server` eu hongian ar yr un pryd; gellir galluoglu RESP3 yn glir drwy `redis.setresp(3)` neu `server.setresp(3)` (gallir galw `setresp(2)` ar unrhyw adeg i ddychwelyd), ac mae'r `call` / `pcall` a gwerthoedd dychwelyd a ddilyn yn gweithredu trosglwyddiad mathau dwy-leiaf yn ôl y fersiwn ddiweddaraf o'r protocol.
- Yn y modd RESP3, cefnogir mapio llawn yr holl fathau arbennig `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` a `{ set = ... }`; pan ddychwyllir i'r cleient, gwned eu codi neu eu gostwng yn awtomatig yn ôl y fersiwn a gyfunodd y sesiwn gysylltiad.
